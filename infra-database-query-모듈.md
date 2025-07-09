# 1. GraphQL 도입 및 `infra-database-query` 모듈 작성 배경
사용자가 발행한 글의 경우, 다양한 형태로 사용자에게 제공됩니다. 예를 들어 리스트 조회에서는 간단한 메타데이터들만을, 상세 조회에서는 본문, 폴더 Breadcrumb 등을 포함한 전체 데이터를 조합해 제공해야 합니다.

1. 매번 포맷 별로 응답용 DTO와 엔드포인트를 만드는 건 유연하지 않고
2. 항상 전체 데이터를 내보내고, 프론트엔드에서 필요한 것들을 선택적으로 사용하는 방법의 경우,
	- 글 본문이 그 외 모든 메타데이터들보다 크기가 훨씬 클 가능성이 높고
	- 작성자 프로필의 경우, `article-query` 서비스에서 DB에 직접 접근하지 않고, gRPC를 통해 `user-service`에 요청해서 가져오고 있기 때문에
	비효율적입니다. 

이에 따라 프론트엔드에서는 필요한 데이터만을 선택적으로 요청할 수 있게 하고, 백엔드에서는 요청된 필드만을 선택적으로 조회/요청할 수 있게 하고자 GraphQL을 도입하고 `infra-database-query` 모듈을 만들었습니다.

# 2. `infra-database-query` 모듈

GraphQL을 통해 단일 엔드 포인트로 필요한 필드를 요청받을 수 있게 된 경우에도 마찬가지로 다음의 두 가지 방식으로 데이터를 제공할 수 있습니다.

1. 일단 전부 가져오고, 요청 받은대로 조합하거나,
2. 아예 요청받은 것만 선택적으로 가져오기

1번의 경우 구현이 쉽고 안정적이지만, 앞서 말한 것과 같이 

1. 불필요하게 큰 필드(글 본문)를 함께 조회해야 하거나,
2. 항상 두 번의 DB I/O가 일어나거나 (폴더 조회. JOIN 사용하지 않음)
3. 항상 gRPC로 작성자 프로필을 가져와야 하기 때문에

비효율적입니다.

따라서 2번, 선택적으로 필요한 것들만을 조회/요청하는 방식을 선택했지만, 다음과 같은 문제를 해결해야 했습니다.

1. GraphQL로 요청된 필드와 실제 DB 컬럼 간의 매핑이 필요
2. 필요한 컬럼만을 선택해 쿼리를 보낼 수 있어야 하지만, 매번 SQL을 직접 작성하기는 번거로움.
3. 쿼리 결과로 받는 Row들의 필드-컬럼을 매번 수동으로 매핑하는 방식도 유지보수에 취약하고 비효율적임.

위와 같은 문제를 해결하기 위해, 다음과 같은 구성의 `infra-database-query` 모듈을 만들었습니다.

1. `FieldSelection` & `FieldMapper`
	- `FieldSelection`: 서버가 제공해야 할 필드들을 표현하기 위한 클래스입니다.
		- 단일 필드 뿐만 아니라 nested 구조도 표현할 수 있습니다.
		- 단 `FieldSelection` 자체에 GraphQL 파싱 로직이 들어가지는 않으며, 각 컨트롤러에서 확장 함수를 두고 사용하는 방식을 선택했습니다.
	- `FieldMapper`: 필드와 DB 컬럼을 매핑하기 위한 매퍼의 인터페이스로, 각 서비스에서 구현해서 사용합니다.
2. `QuerySpec` & `QuerySpecBuilder` 
	- `QuerySpec`: SELECT할 컬럼, WHERE 조건, 정렬 조건, LIMIT 등을 포함하는 동적 쿼리 스펙 객체입니다.
		- 내용을 바탕으로 SELECT 쿼리 SQL문을 만드는 기능도 제공합니다. 
	- `QuerySpec`을 만들기 위한 빌더 클래스입니다.
3. `DatabaseClientExtensions`, `@ColumnName`
	- 단건/리스트 쿼리를 실행하고 쿼리 결과를 매핑하기 위한 `DatabaseClient`의 확장함수들을 담아놓았습니다.  
	- `@ColumnName`: DTO 필드에 붙여, 해당 필드의 DB 컬럼명을 명시합니다. 쿼리 결과를 DTO로 매핑할 때 사용됩니다


# 3. `FieldSelection` & `FieldMapper`

```kotlin
data class FieldSelection(
    val name: String,
    val children: Map<String, FieldSelection>
) {
    companion object

    fun includes(fieldName: String): Boolean = children.containsKey(fieldName)

    fun forNested(fieldName: String): FieldSelection =
        children[fieldName] ?: FieldSelection(fieldName, emptyMap())

    fun selectedFields(mapper: FieldMapper): Set<String> = mapper.map(children.keys)
}
```

중첩 구조의 필드를 담기 위한 객체입니다. 

```kotlin
interface FieldMapper {
    fun map(fields: Set<String>): Set<String>
}
```

`selectedFields()`에 위의 인터페이스를 구현하고 있는 매퍼를 전달해, 필요한 DB 컬럼을 가져옵니다.

```kotlin
object ArticleFieldMapper : FieldMapper {  
    private val graphqlToDbFieldMap = mapOf(  
        "id" to "id",  
        "author" to "author_id",  
        "folder" to "folder_id",  
        "versionId" to "version_id",  
        "createdAt" to "created_at",  
        "updatedAt" to "updated_at",  
        "summary" to "summary",  
        "thumbnail" to "thumbnail",  
        "isPublic" to "is_public",  
        "slug" to "slug",  
        "title" to "title",  
        "content" to "content",  
    )  
  
    override fun map(fields: Set<String>): Set<String> {  
        return fields.mapNotNull { graphqlToDbFieldMap[it] }.toSet()  
    }  
}

...

@Service
class QueryService(
    private val articleRepository: PublishedArticleRepository,
	//...
) { 
	suspend fun getArticleByArticleId(userId: Long?, articleId: Long, fields: FieldSelection) : EnrichedArticle {
        val articleFields = fields.selectedFields(ArticleFieldMapper)
		
		//...
	}
}
```

`FieldSelection`의 관심사는 필요한 중첩 구조의 데이터를 표현하고, DB 필드로 매핑하는 데까지만 있습니다.

GraphQL은 presentation 계층의 concern으로 생각해, `FieldSelection` 객체에 GraphQL을 파싱의 역할까지는 포함시키지 않았습니다. 따라서 GraphQL 쿼리를 파싱해 `FieldSelection` 객체를 만들기 위해서는 아래와 같은 확장함수를 컨트롤러에 추가해 사용해야합니다(이후 모듈에 포함시킬 가능성 있음). 

```kotlin
    private fun FieldSelection.Companion.fromSelectionSet(selectionSet: DataFetchingFieldSelectionSet, rootName: String) : FieldSelection {
       val top = selectionSet.immediateFields.groupBy { it.name }

       val childSelections = top.mapValues { (_, fieldList) ->
           val nestedSelectionSet = fieldList.first().selectionSet
           if (nestedSelectionSet.immediateFields.isNotEmpty()) {
               fromSelectionSet(nestedSelectionSet, fieldList.first().name)
           } else {
               FieldSelection(fieldList.first().name, emptyMap())
           }
       }

       return FieldSelection(name = rootName, children = childSelections)
   }
```

# 4. `QuerySpec` & `QuerySpecBuilder`

`QuerySpec`은 선택적 쿼리를 작성하기 위한 유틸입니다.

```kotlin
data class QuerySpec(
    val selectFields: List<String>,
    val tableName: String,
    val whereConditions: List<String>,
    val params : Map<String, Any>,
    val orderBy: List<String>,
    val limit: Int?,
) {

    fun buildSql(): String {
        val select = selectFields.joinToString(",")
        val where = if (whereConditions.isEmpty()) ""
                        else "WHERE" + whereConditions.joinToString(" AND ") { "($it)" }
        val orderBy = if (this.orderBy.isEmpty()) "" else "ORDER BY ${this.orderBy.joinToString(", ")}"
        val limit = if (limit != null) "LIMIT :limit" else ""

        return listOf(
            "SELECT $select",
            "FROM $tableName",
            where,
            orderBy,
            limit,
        ).filter {  it.isNotBlank() }.joinToString("\n")
    }

    fun toQueryParams(): Map<String, Any> {
        return buildMap {
            putAll( params )
            limit?.let { put("limit", it) }
        }
    }
}
```

`QuerySpecBuilder`는 `QuerySpec`을 만들기 위한 빌더 클래스입니다.

```kotlin
class QuerySpecBuilder(private val tableName: String) {
    private val selectFields = mutableListOf<String>()
    private val whereConditions = mutableListOf<String>()
    private val params: MutableMap<String, Any> = mutableMapOf()
    private val orderBy: MutableList<String> = mutableListOf()
    private var limit: Int? = null

    fun select(vararg fields: String) = apply {
        selectFields.addAll(fields)
    }

    fun where(vararg conditions: String) = apply {
        whereConditions.addAll(conditions)
    }

    fun bind(key: String, value: Any) = apply {
        params[key] = value
    }

    fun orderBy(vararg order: String) = apply {
        orderBy.addAll(order)
    }

    fun limit(value: Int) = apply {
        limit = value
    }

    fun build(): QuerySpec = QuerySpec(
        selectFields = selectFields,
        tableName = tableName,
        whereConditions = whereConditions.toList(),
        params = params.toMap(),
        orderBy = orderBy.toList(),
        limit = limit
    )
}
```

아래와 같은 방식으로 사용할 수 있습니다.

```kotlin
@Repository
class PublishedArticleRepositoryImpl( 
   private val databaseClient: DatabaseClient
) : PublishedArticleRepository { 
    private val tableName = "published_articles"

    override suspend fun findByArticleId(
        userId: Long?,
        articleId: Long,
        fields: Set<String>
    ): PublishedArticle? {
        val querySpec  = QuerySpecBuilder(tableName)
            .select(*fields.toTypedArray())
            .where("id = :articleId")
            .where ( isReadable(userId))
            .bind("articleId", articleId)
            .apply { if ( userId != null ) bind("userId", userId) }
            .build()
		
		return databaseClient.executeQuerySingle<PublishedArticleEntity, PublishedArticle>(querySpec) {
            it.toDomain()
		}//이건 확장함수
	}

	// ...
}
```


# 5. `DatabaseClientExtensions`
`QuerySpec`으로 만든 SQL문이나, `QuerySpec`에 담긴 bind 데이터를 `DatabaseClient`로 전달해 실행할 수 있도록 하기 위한 확장 함수들이 있습니다.

```kotlin

//QuerySpec의 params 전부를 bind합니다. non-null 필드만 허용합니다.
fun DatabaseClient.GenericExecuteSpec.bindAll(params: Map<String, Any>) : DatabaseClient.GenericExecuteSpec {
    var spec = this
    params.forEach { (key, value) ->
        spec = spec.bind(key, value)
    }
    return spec
}

//단건 조회
suspend inline fun <reified T : Any, R> DatabaseClient.executeQuerySingle(
    querySpec: QuerySpec,
    crossinline mapToDomain: (T) -> R
): R? {
    val sql = querySpec.buildSql()
    val params = querySpec.toQueryParams()

    return this.sql(sql)
        .bindAll(params)
        .map { row, meta -> mapRowToDataClass<T>(row, meta) }
        .awaitOneOrNull()
        ?.let { mapToDomain(it) }
}

//리스트 조회
suspend inline fun <reified T : Any, R> DatabaseClient.executeQueryList(
    querySpec: QuerySpec,
    crossinline mapToDomain: (T) -> R
): List<R> {
    val sql = querySpec.buildSql()
    val params = querySpec.toQueryParams()

    return this.sql(sql)
        .bindAll(params)
        .map { row, meta -> mapRowToDataClass<T>(row, meta) }
        .all()
        .map { mapToDomain(it) }
        .collectList()
        .awaitSingle()

}

```

아래는 제네릭 + 리플렉션 기반으로 쿼리 결과를 DTO로 매핑하기 위한 확장 함수입니다.

```kotlin
inline fun <reified T : Any> mapRowToDataClass(row: Row, meta: RowMetadata): T {
    val kClass = T::class
    val constructor = kClass.primaryConstructor!!
    val columnNames = meta.columnMetadatas.map { it.name }.toSet()

    val args = constructor.parameters.associateWith { param ->
        val name = param.name ?: error("Unnamed parameter not supported")
        val prop = kClass.memberProperties.find { it.name == name }
            ?: error("No property for constructor param: $name")

        val columnName = prop.findAnnotation<ColumnName>()?.value ?: name
        val type = (param.type.classifier as? KClass<*>)?.javaObjectType
            ?: error("Cannot determine Java type for $name")

        if (columnName !in columnNames) null
        else row.get(columnName, type)
    }

    return constructor.callBy(args)
}
```

런타임에 클래스 정보(생성자, 프로퍼티)가 필요하기 때문에, 클래스 정보를 전달하고자 `reified` + `inline`을 사용하고 있습니다. 

```kotlin
@Target(AnnotationTarget.PROPERTY)
@Retention(AnnotationRetention.RUNTIME)
annotation class ColumnName(val value: String)
```

컬럼명을 가져오려면 위와 같은 `@ColumnName` 커스텀 애노테이션을 DTO의 각 필드에 붙여줘야 합니다(없으면 필드명을 그대로 가져옴)

```kotlin
data class PublishedArticleEntity(
    @ColumnName("id")
    val id: Long?,

    @ColumnName("author_id")
    val authorId: Long?,

    @ColumnName("folder_id")
    val folderId: Long?,

    @ColumnName("version_id")
    val versionId: Long?,

    @ColumnName("created_at")
    val createdAt: Instant?,

    @ColumnName("updated_at")
    val updatedAt: Instant?,

    @ColumnName("summary")
    val summary: String?,

    @ColumnName("thumbnail")
    val thumbnail: String?,

    @ColumnName("is_public")
    val isPublic: Boolean?,

    @ColumnName("slug")
    val slug: String?,

    @ColumnName("title")
    val title: String?,

    @ColumnName("content")
    val content: String?
) {
    fun toDomain() = PublishedArticle.Companion.from(
        id = id,
        versionId = versionId,
        authorId = authorId,
        folderId = folderId,
        createdAt = createdAt,
        updatedAt = updatedAt,
        summary = summary,
        thumbnailUrl = thumbnail,
        isPublic = isPublic,
        slug = slug,
        title = title,
        content = content
    )
```

쿼리 결과에 없는 것들도 매핑할 수 있도록 DTO의 모든 필드는 nullable하게 둬야합니다.
