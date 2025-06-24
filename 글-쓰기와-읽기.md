사용자가 작성한 글의 관리를 담당하는 **논리적** 서비스를 `article-service`라 부르고, 실제로는 CQRS 패턴에 따라 `article-command`, `article-projection`, `article-query`의 세 서브 시스템으로 구성되어 있습니다.

![Pasted image 20250624211335](https://github.com/user-attachments/assets/08c72128-de97-4692-a0ef-789e77ffbecf)

- `article-command`: 특정 버전의 글을 가리키는 도메인 모델 `VersionedArticle`을 중심으로, 게시글과 폴더의 생성/수정 명령을 처리.
- `article-projection`: `article-command`에서 글 발행 이벤트가 발생하는 경우 해당 글을 읽기 모델에 반영 
- `article-query`: 사용자에게 노출되는 읽기 API를 제공

도메인 모델에는 `article`과 `folder`의 두 애그리거트가 있고, 각 애그리거트의 루트는 `VersionedArticle`과 `Folder`입니다.

##  1. 도메인 객체: `VersionedArticle`
`article-command`의 `VersionedArticle`은 "특정 버전의 글"을 의미하며, 크게 메타데이터 필드와 현재 버전 필드를 가집니다.

### (1) 메타데이터 필드
이중 메타데이터는 불변/준불변 메타데이터와 가변 메타데이터로 또 다시 나눌 수 있습니다.

- 불변/준불변 메타데이터
	- `articleId`, `authorId`, `createdAt` : 글이 처음 생성되는 시점에 결정되며 변경되지 않음
	- `hasBeenPublished`: 글이 한 번이라도 발행되고 난 이후로는 변경되지 않음
- 가변 메타데이터
	- `folderId`, `summary`, `thumbnail`, `isPublic`, `slug` 등 사용자의 입력에 따라 변경될 수 있는 데이터

> 이 중 가변 메타데이터는 도메인 모델 상에서 `ArticleMetadata`라는 별도 엔티티로 관리되지만, DB 저장 시에는 `article_metadata` 테이블에 다른 메타데이터들과 함께 하나의 행으로 저장합니다.

### (2) `Version` 엔티티
모든 글은 현재 버전 필드(`currentVersion : Version`)를 가지고 있습니다. 

`Version` 엔티티는 제목이나 본문에 변화가 있는 경우에 새롭게 생성되며, 다음과 같은 필드들이 있습니다.

```kotlin
data class Version private constructor(
	val id: Long, //버전 아이디
	val state: VersionState,  
	  
	val articleId: Long, //연관된 글의 아이디
	val previousVersionId: Long?, //부모 버전 아이디
	  
	val title: Title?, //타이틀 VO 
	val diff: String,
	val createdAt: Instant, //생성 시점
	  
	val snapshot: Snapshot? //스냅샷으로 설정되는 경우
) 
```

#### 버전 상태
`enum class VersionState`에는 네 가지의 상태가 있습니다.

```kotlin
enum class VersionState { 
    NEW,
    ARCHIVED,
    DRAFT,
    PUBLISHED;
}
```

이 중 `NEW`는 새롭게 생성된 버전으로, DB에 저장되지 않는 임시 상태입니다. DB에의 저장되는 시점에서 버전은 항상 항상 `ARCHIVED`, `DRAFT`, `PUBLISHED` 중 하나의 상태를 가져야 합니다.

#### 상태 전이 시나리오
- `DRAFT to ARCHIVED`  
	- 초안의 글/제목 수정 후 초안 저장을 요청하는 경우
	- 초안의 글/제목 수정 후 발행을 요청하는 경우
	- 사용자가 작성 중인 글 목록에서 제거를 요청하는 경우
- `DRAFT to PUBLISED`
	- 제목, 본문을 수정하지 않고 발행을 요청하는 경우
- `PUBLISHED to ARCHIVED`
	- 다른 버전을 발행본으로 등록하는 경우
- `ARCHIVED to PUBLISHED`
	- 글 히스토리에서 선택해 발행본으로 정하는 경우

### (3) `Version`의 영속성 관리
`Version` 정보는 `PostgreSQL`에 저장된 것을 SSOT로 합니다.

```sql
TABLE version (  
      id BIGINT PRIMARY KEY,  
      article_id BIGINT NOT NULL,  
      prev_version_id BIGINT,  
      title TEXT,  
      diff TEXT NOT NULL,  
      created_at TIMESTAMP(3) NOT NULL,  
      state VARCHAR(50) NOT NULL,  
      is_base BOOLEAN NOT NULL,  
  
      CONSTRAINT fk_version_article FOREIGN KEY (article_id) REFERENCES article_metadata(id),  
      CONSTRAINT fk_version_prev_version FOREIGN KEY (prev_version_id) REFERENCES version(id)  
);  
  
TABLE snapshot (  
      version_id BIGINT PRIMARY KEY REFERENCES version(id),  
      content TEXT NOT NULL  
);
```

> `snapshot` 테이블에 대해서는 아래에서 다룹니다.

단 간편한 트리 데이터 탐색 및 조작을 위해 Neo4j에도 노드로 저장합니다.

```kotlin
@Node("VersionNode")
data class VersionNode(
    @Id @GeneratedValue
    val id: Long? = null,

    val articleId: Long,

    val versionId: Long,

    val isBase: Boolean = false,

    @Relationship(type = "NEXT", direction = Relationship.Direction.INCOMING)
    val previous: VersionNode? = null,
)
```

Neo4j는 오직 트리 탐색 및 조작을 위해 쓰이기 때문에 `diff` 필드를 저장하지 않고, 해당 노드를 식별하기 위한 데이터, 탐색을 위한 데이터, 관계 정도만 포함합니다.

> 현재 `Long`  타입 ID + `@GeneratedValue`가 Deprecated가 되어 이후 애플리케이션에서 직접 `String` 타입의 ID를 지정해주는 쪽으로 전환해야 합니다.

> 한 종류의 데이터를 이종 저장소에 저장하기 때문에 일관성을 보장하는 것이 중요합니다. 이에 대해서는 아래 **3. 이벤트**  에서 다룹니다.

### (4) `diff`
각 버전에는 `diff: String` 필드가 있습니다.  git에서 사용하는 Unified Format의 diff 데이터로, 클라이언트는 글, 버전의 아이디와 함께 `diff` 데이터를 서버에 전달해야합니다.

`DiffProcessor`는 이 `diff` 데이터를 처리하는 도메인 계층 보조 컴포넌트로, 

```kotlin
interface DiffProcessor {  
    fun calculateDiff(old: String?, new: String): String?  
    fun buildFullContent(base: String, diffChain: List<String>): String  
    fun applyDiff(content: String, diff: String): String  
    fun hasValidDelta(diff: String) : Boolean  
}
```

세부 구현은  [java-diff-utils](https://github.com/java-diff-utils/java-diff-utils) 라이브러리를 통해 이루어집니다.

> 모든 버전을 스냅샷으로 저장하는 경우, 한 두 글자만 바뀌어도 본문 전체를 저장해야 하기에 스토리지의 낭비로 이어지기에, `diff`를 저장하는 방식을 채택해 스토리지 낭비를 줄입니다.

## 2. 도메인 서비스: `ArticleContentReconstructor`

글의 모든 버전이 전체 본문을 가지고 있지는 않을 수도 있으므로, `diff`를 통해 현재 글의 전문을 복구해 제공할 수 있어야 합니다. `ArticleContentReconstructor`는 이렇게 특정 버전의 전체 본문을 만들어주는 역할을 하는 도메인 서비스입니다.

### (1) 글 재조합 전략: Snapshot & Diff chain
본문 재구성 전략은 **현재 버전에서 가장 가까운 스냅샷 버전을 찾고, 해당 글에서 현재 버전까지의 `diff`를 차례로 적용하는 방식**입니다. 

> 세부 구현으로는 PostgreSQL의 재귀 쿼리도 가능하지만, Neo4j 그래프 DB를 통해 스냅샷 버전에서 현재 버전까지의 경로를 빠르게 찾고, 해당 경로 상의 노드들의 아이디를 모아  PostgreSQL에 한 번 더 쿼리를 날려 가져오는 방식을 선택했습니다. 

### (2) 스냅샷 저장 정책
글의 initial version은 반드시 스냅샷으로 저장히지만, 글의 수정이 잦아져 버전 트리의 depth가 깊어지고 글의 길이 또한 길어지게 되는 경우,  매번 initial version에서 현재 버전까지의 `diff` 데이터를 모아 적용하는 작업에서 오버헤드가 발생합니다. 

따라서 특정 조건을 만족하는 경우, 임의의 버전을 스냅샷으로 저장할 필요가 있습니다.

```kotlin
interface SnapshotPolicy {  
    suspend fun shouldSaveAsSnapshot( article: VersionedArticle ): Boolean  
}
```

애플리케이션 계층에 위치한 `SnapshotPolicy`는 성능 최적화를 위해 특정 버전을 스냅샷으로 저장할 것인지의 여부를 결정합니다.

"가까운 스냅샷에서 현재 버전까지의 diff 체인을 통해 현재 버전의 전문을 복구한다"는 것은 도메인 로직으로 두면서, '어떤 버전을 스냅샷으로 둘 것인가'는 애플리케이션 계층의 정책에 맡김으로써, 추후 도메인 로직의 수정 없이 정책 수정만을 통해 최적화를 할 수 있도록 합니다.

> 현재 기본 구현으로는 매 5번째로 생성되는 버전을 스냅샷으로 저장합니다.

## 3. 이벤트

> 이벤트 / 메시징 전략에 대해서는 [여기](https://github.com/Frog-Slayer/code-swamp-backend/wiki/이벤트---메시징-시스템)에서 다룹니다. 여기서는 어떤 이벤트가 발생하고 어떤 처리를 해야하는지에 대해 설명합니다.

현재 `article`과 관련한 이벤트에는 세 가지가 있습니다.

| 이벤트명                         | 발행 트리거         | 결과                                                                   |
| ---------------------------- | -------------- | -------------------------------------------------------------------- |
| `ArticleVersionCreatedEvent` | 새 버전이 생성됨      | Neo4j에 `History` 노드로 저장                                              |
| `ArticlePublishedEvent`      | 이 버전을 발행본으로 지정 | `article-projection`으로 메시지 전송. 버전 트리 내에 있는 기존 발행본을 `ARCHIVED` 상태로 변경 |
| `ArticleDraftedEvent`        | 이 버전을 초안으로 저장  | NOOP                                                                 |
#### `ArticleVersionCreatedEvent`
새 버전이 생성되면 발생하는 이벤트입니다. 

현재 PostgreSQL을 SSOT로 두고는 있지만, 탐색 자체는 Neo4j를 통해서 수행하기 때문에 둘 사이의 일관성을 보장해야만 합니다. 이종 저장소 간의 데이터 일관성을 위해 버전 생성 이벤트를 따로 발행하고 다시 받는 방식으로 저장소간 eventual consistency를 추구합니다.
 
> 다만 현재 Outbox 테이블을 5초에 한 번, 주기적으로 폴링하는 방식으로 이벤트를 발행하고 있기 때문에 지연이 발생합니다. Debezium 등 CDC로의 전환이 필요.


#### `ArticlePublishedEvent`
글을 발행할 때 발생하는 이벤트입니다. 

이 이벤트의 페이로드 구성 방식으로는 다음의 두 가지가 후보로 있었는데

- 1안) Rich: 이벤트에 필요한 모든 정보(본문 전문 포함)를 담아서 보내기
- 2안) Thin: 이벤트에 필요한 최소의 정보(`articleId` & `versionId`)만 담아보내기

이 프로젝트에서는

1. `article-projection`과 `article-query`가 도메인 로직이라기보다는 최적화의 영역이므로 도메인 상태를 유지하지 않으며 
2. `article` 관련한 도메인 로직과 관련 테이블을 따로 탐색하지 않기 때문에

이벤트를 Rich하게 관리하는 방식을 택했습니다.

`article-projection` 서비스는 이 이벤트를 받으면 다음과 같은 작업을 수행합니다. 

1. 하나의 글에는 최대 하나의 발행본만이 존재해야 하므로, 기존 발행본이 있다면 제거합니다. 
2. 읽기 테이블에 Markdown 본문 전체를 저장합니다.
3. 본문에서 마크다운 문법을 제거한 후 MeiliSearch에 넣어 인덱싱합니다.
4. 추후 추천 서비스가 들어간다면 여기에서 관련 로직을 수행합니다. 

## 4. 글의 조회

현재 글의 단건 조회 방식으로는 세 가지를 제공하고 있습니다. 

- 글-버전 기반 조회
- slug 기반 조회
- 글 Id 기반 조회

#### 글-버전 기반 조회

```
/articles/{articleId}/versions/{versionId}
```

글-버전 기반 조회의 경우, 단순한 읽기보다는 **쓰기 작업과 연관된 읽기**라는 판단 아래, `article-query` 대신 `article-command`에서 제공합니다. 쓰기 작업이 authorized인 작업이기에, 특정 버전의 글을 읽는 것 또한 항상 authorization을 필요로 합니다.

#### Slug 기반 조회
```
/@username/folder1/folder2/.../folderN/slug  
```

사용자가 지정한 slug와 `/@username/folderpath` 경로를 통해 발행된 글을 읽어올 수 있습니다. 이 경로로 접근할 수 있는 글이 유일해야 하므로 특정 폴더 아래에 동일한 이름이 폴더/글은 없어야 한다는 제약이 있습니다.

#### ID 기반 조회
```
/articles/{articleId}
```

API는 제공하고 있으나 현재로서는 사용처가 없습니다.

## 5. MeiliSearch
키워드를 기반으로 한 글 검색은 MeiliSearch를 통해 이루어집니다. `WebClient`를 통해 HTTP로 요청/응답을 주고 받으며, 글 발행 이벤트가 일어나는 경우, 좀 더 나은 검색을 위해 Markdown 문법을 모두 제거한 후 인덱싱합니다. 

> 기존에는 Tomcat + JPA 환경이라 MeiliSearch로의 인덱싱 및 검색이 모두 동기적으로 이루어졌지만, Netty + Reactor + Coroutine으로 환경이 전환되고 있음에 따라 MeiliSearch와의 인터랙션도 비동기적으로 이루어지도록 전환해야합니다.

## 6. TODOs
현재 `archive` 기능, 삭제 기능, 글 목록(초안, 발행본 모두 포함)을 제공 기능하는 기능이 존재하지 않습니다.

- [ ] 삭제
	- [ ] 메타데이터 삭제
	- [ ] 버전 삭제
		- [ ] PostgreSQL 레코드 삭제
		- [ ] Neo4j 노드 삭제
	- [ ] 발행본 삭제 이벤트 발행
		- [ ] `article-projection`: 해당 글의 발행본을 삭제
- [ ] 발행본 목록 제공
	- [ ] 최신순
- [ ] 초안 목록 제공
	- [ ] `archive` 요청