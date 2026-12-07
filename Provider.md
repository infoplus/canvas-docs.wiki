# 概述 
* 本文档定义后端服务接口（Provider）的实现标准，该标准可以使该微服务更好的集成到[数据网关](Gateway)中
* Provider必须实现[GraphQL规范](https://graphql.org/)
* 为了更好的利用[数据网关](Gateway)的功能，需实现分页、查询、默认操作等，扩展规范如下： 

| 功能名称 | 实现收益 |  实现方式 | 扩展类型/指令 |
|---------|-------|--------|---------|
| 查询    | 配置数据权限   |  [Filter参数](Filter)       | *Filter/Account/Dept  |
| 分页    | 生成分页界面 | 修改入参和返回类型 | *Connection/*Edge/Node等|
| 搜索    | 支持关键字搜索 | 实现keywords参数  | 无 |
| 排序    | 按字段排序    | 实现order参数  | 无 |
| 默认查询 | 预览数据      | 根据Query命名或注解    |  |
| 默认更新 | 修改数据    | 根据Mutation命名或注解 |  ID  |
| 默认删除 | 删除数据    | 根据Mutation命名或注解 |  ID  |
| 增量查询 | 可被增量同步 | Disabled、Timestamp字段 | Disabled/Timestamp | 
| 上传文件 | 支持文件上传 | 使用Multipart Form方式 | 无 | 
| 订阅    | 可被实时同步 | 通过[MQ](MQ)实现 |  | 
| 标准代码 | 用作代码表/下拉框 | 为字段[注解](#注解Annotation) | @code/@text | 
| 多租 | 避免租户参数影响GraphQL设计 | 使用HTTP头 | 无 | 
| 令牌参数 | 避免用户、应用参数影响GraphQL设计 | 使用URL参数 | 无 | 
| 报错 | 更友好的错误显示 | 使用错误扩展 | errors[].extensions | 


## 1.查询 
* 查询参数有两种传入方式，一是使用Query的普通参数（Argument），二是使用filter参数 
  * 作为“数据权限”控制的ACL网关目前仅支持后者 
* 网关通过参数名是“filter”来约定，而不是该参数类型
  * 参数类型上，可以自己解析的 Filter 的标量类型，也可以是形如 UserFilter 这样的强类型定义。
* 举例：
```graphql
users(filter: { name: {eq: $name } }) {
  name 
}
```

## 2.分页
* 遵循GraphQL分页规范，参考[Connection Spec](https://facebook.github.io/relay/graphql/connections.htm)和分页教程([英文](https://graphql.org/learn/pagination/) [中文](https://graphql.cn/learn/pagination/))
* 需要分页的Query增加三个可选的入参数 

| 参数名 | 类型 | 描述 |
|-------|------|-----|
| first | int   | 返回的最大条数  |
| offset | int   | 返回的第一条的偏移，0下标 |
| after | String | （可不实现）返回值node对应的游标（cursor），适用于下拉刷新 |  

* 要分页的类型需实现 Node 接口
* 增加被查询类型的Connection类型，比如对于User类型，需增加 UserConnection 类型 
* Connection类型定义举例：
```graphql
UserConnection { 
  edges: [UserEdge]
  pageInfo: PageInfo
  totalCount: Int
}
```

## 3.搜索 
* Query中存在`keyword`或`keywords`（空格分隔的多个关键字）参数，类型为String 

## 4.排序 
* Query中存在`order`参数，类型为string，格式："字段1 [desc|asc][, 字段2 ...]"

## 5.默认查询 
* 有两种方式来判定一个 `query` 是否是该类型的默认查询：
* 方式一：根据注解显式指定
  * 通过 `@defaultQuery` 注解（参考附录对于注解机制的扩展） 
* 方式二：根据命名隐式推断
  * 比如，对于类型名首字母大写，比如 `User`
    * 需实现以类型名同名或者复数的查询，首字母小写，比如 `users` 
    * 复数的方式，遵循英语规范，参考实现[js pluralize](https://github.com/blakeembrey/pluralize)

## 6.默认变更
* 实现 userMutation
* 具备 ID 字段
* 实现 UserInput 类型（可选）  

## 7.默认删除 
* 暂不支持 

## 8.增量查询
* Filter中必须支持 `Timestamp` 类型。即，支持按时间戳增量查询 
* 类型中必须含有 Disabled 类型（`boolean`）的字段且唯一，用于作为删除标记 

## 9.上传文件 
* 在实现[Serve Over HTTP](https://github.com/graphql/graphql-over-http)的基础上，额外实现[Multipart Request](https://github.com/jaydenseric/graphql-multipart-request-spec)，主要异同：
  * 两者使用同样地址、POST方法，但前者接收`application/json`请求，后者接收`multipart/form-data`请求 
  * 前者参数名为`query` `operationName` 和 `query`，后者参数名为 `operations` 和 `map`

## 10.订阅 
* 参考[MQ](MQ)中topic：`datasource.cdc`
* 更详细的解释尚待补充

## 11.多租
* 当Provider实现需要支持多租户时，需依次检查如下信息获得当前请求所属的租户ID：
  1. 通过对`access_token`[内省](https://tools.ietf.org/html/rfc7662)或对`id_token`解析后获得的[tenant参数](https://github.com/ketanyun/docs/wiki/Principal#32-%E5%AF%B9-id_token-%E7%9A%84%E5%BD%B1%E5%93%8D)。
    * 原理上，此信息为当前token的用户所在的租户、或者当前token的应用所在的租户，如过都存在，这两者相同
  2. 当前 request.headers["X-Tenant-ID"] 
  3. 通过 QueryString 参数（非GraphQL参数），参数名 `tenant`
* 判断方式：
  * 如果上述1-3的信息均不存在，则当前接口调用无法判断租户 
  * 如果上述1-3的信息存在1个或多个且相等，则此信息即为当前租户ID 
  * 如果上述1-3的信息存在多个且不相等，则此请求非法 
* 额外参考：[Multitenancy](https://github.com/ketanyun/docs/wiki/Multitenancy)

## 12.令牌参数
* 和`多租`机制类似，为了避免不同类型`access_token`含有的信息不同影响GraphQL接口设计，本节旨在GraphQL协议之外定义`用户`、`应用`的信息的表达方式。
### 用户
* 格式：通过 QueryString 传参，参数名 `openid`（优先）、`account`（由网关转化为和服务[Principal](https://github.com/ketanyun/docs/wiki/Principal)相同）
* 验证：对于用户授权的token，此参数应不传递，或与token中用户一致
### 应用
* 格式：通过 QueryString 传参，参数名 `client`
* 验证：仅服务端允许应用获取其他应用信息时才可需检测此参数 


# 附录

## 内置标量(Scalar)数据类型  
| 类型名 | 实际类型 | 解释 |
|-------|--------|------|
| Account | String | 用户名，用于快捷权限配置、界面友好显示   |
| Dept  | String   | 部门编码，用于快捷权限配置、界面友好显示 |
| Disabled | Boolean |  表示该数据被[假删除](https://en.wiktionary.org/wiki/soft_deletion) |
| Timestamp | Int | 时间戳，精确到毫秒 |
| UnixTimestamp | Int | Unix时间戳，精确到秒 |
| Tenant | String | 租户标识，和 OIDC 的 [jwt.tenant（自定义扩展）](https://github.com/ketanyun/docs/wiki/Principal#32-%E5%AF%B9-id_token-%E7%9A%84%E5%BD%B1%E5%93%8D) 一致 |
| Filter | Object/Map | 标量弱类型Filter定义 | 
| Base64 | String | Base64编码的二进制内容 |
| CreateDate | String | 创建时间，`yyyy-MM-dd HH:mm:ss`，无时区 |
| CreateTimestamp | Int | 创建时间戳，精确到毫秒 |
| CreateSource | String | 数据创建来源枚举[1] |
| UpdateDate | String | 更新时间，`yyyy-MM-dd HH:mm:ss`，无时区 |
| UpdateTimestamp | Int | 更新时间戳，精确到毫秒 |
| UpdateSource | String | 数据更新来源枚举[1] |

* [1] 数据来源枚举
  * `input`或空（默认）：界面输入
  * `import`：界面导入
  * `pull`：数据同步
  * `push`：接口调用
  *  其他：由使用方自行解释 

## 可识别的复杂数据类型（Type）
* Node接口 
* PageInfo类型 
* 类型名 + Filter类型（强类型Filter定义）
* 类型名 + Connection类型
* 类型名 + Edge类型 
* 类型名 + Input类型 

## 注解(Annotation）
* 注解不是[指令(Directive)](https://graphql.org/learn/queries/#directives)，是canvas的第三方扩展  
* 注解借用协议中字段、类型等的描述信息（description）的配置。
  * 格式：独占一行，格式同java语言注解，形如 @name(value=xxx, param=xxx, ...) 
    * 无参数时，括号可省略 
    * 仅有value时，`value=`部分可省略 
  * 格式（旧）：需独占一行、@开头、第一个空格分隔其name和value（参数值）
  * 参数值格式视具体参数而定 
* 注解大小写敏感
* 备注：未来此机制可能会被 [__AppliedDirective](https://www.graphql-java.com/documentation/v11/sdl-directives/) 机制替代，参考社区讨论：
  * https://github.com/graphql/graphql-spec/issues/300
  * https://github.com/graphql-java/graphql-java/pull/2221 
  * https://github.com/graphql/graphql-js/pull/3047 
  
 
| 注解名 | 作用域 | value类型 | 其他参数 | 解释 |
|-------|--------|------|------|------|
| @code | 字段定义 | - | - | 代码表值 |
| @text | 字段定义 | - | - |  可显示内容 |
| @name | 字段定义 | - | - |  可显示内容，但text更为优先 |
| @parent| 字段定义 | - | - |  代码表项父值 |
| @index | 字段定义 | Int | - |  代码表项排序 |
| @label | 字段/类型/操作 | String | - | 人读显示名。未给出取常规注释（当长度>10） |
| @description | 字段/类型/操作 | String | logic,validity |  人读描述。未给出取常规注释（当长度>10） |
| @tags | 类型/操作定义 | String[] | - | 参考 [Tags](https://github.com/ketanyun/docs/wiki/Tags) |
| @category | 类型定义 | String | - |  是否代码表，Enum("code") |
| @log | 操作定义 | [Expression](Expression) | level,detail,context | 记录日志的格式化串 |
| @defaultQuery | 查询定义 | - | - | 默认查询 | 
| @defaultUpdate | 变更定义 | - | - | 默认更新 | 
| @defaultDelete | 变更定义 | - | - | 默认删除 | 
| @dataFilter | Schema | String | description | 定义数据过滤器描述，可多行 | 
| @dataFilters | 操作定义 | String[] | - | 定义该操作支持哪些数据过滤器 | 
| @privilege | 操作定义 | 字段[] | - | 定义特权操作/字段，需持有 `privilege` scope | 
| @feature | 操作定义 | String | type | 标识该操作需[QLicense](https://github.com/ketanyun/docs/wiki/QLicense)授权 | 
| @reference | 字段定义 | String | key,text | 定义该字段对外部类型的引用 | 
| @internal | 字段/类型/操作 | - | - | 表明该结构/操作内部使用，不保证稳定性 | 
| @tokenType | 操作 | String | - | 授权类型，如 `u` `s` `u/s`，默认 `u/s` | 
| @netPolicy | 操作 | - | - | 允许配置网络策略（比如，对使用大模型的接口配置超时时间） | 
| @me | 操作 | - | - | 个人数据查询 | 

### `@description` 参数解释：
  * `logic`：描述参数的使用场景，如约束条件、逻辑等
  * `validity`：描述参数的有效性，比如枚举、代码表引用、外键约束等

### `@log` 参数格式解释：
  * 表达式参考[Expression文档](Expression)，如不以"="开头，视为普通字符串，否则支持$引用变量
  * `level` 参数枚举：`V`(明细)、`I`(信息)、`W`(警告)、`E`(错误)  
  * `detail` 为日志详情。相比value，value更适合体现业务含义，detail更适合技术人员调试 
  * `context` 变量上下文。枚举：`all`(含返回值)、`param`(仅参数，默认) 
  * 参考范例 

```graphql 
"""
用户
@category("code")
@tags({"内置", "人事"})
"""
type User {
    id : String!
    """
    用户账号
    @code
    @account
    """
    code: String
    "@text"
    name: String
}

type Mutation {
    // 从调用返回值的key `extensions` 中解析日志
    // 关于 GraphQL 的 extensions 扩展，参考 https://spec.graphql.org/draft/#sec-Response-Format 
    // @log(value="=${extensions.log}", level="W", context="all")
    // 从调用返回值的key `data`（用户对象）中解析日志。不建议，因为 name 不一定会返回
    // @log(value="=删除用户成功: ${data.name}", level="W", context="all")
    deleteUser(id: String!): User
}
``` 

### `@privilege` 参数格式解释：
  * 无参数视为该操作为特权操作，无论查询任何字段
  * 如果指定字段列表，仅当查询这些参数时才会视为执行特权操作 
  * 完整解释参考 [文档](https://github.com/ketanyun/docs/wiki/PrivilegeScope)

### `@feature` 注解举例：
```graphql
# 例1：listNews 需要 license，不限 license 的 feature
# @feature
listNews() : [ News ]
```
```graphql
# 例2：listNews 需要 license，且 license 包括 "news" 功能点
# @feature("news")
listNews() : [ News ]
```
```graphql
# 例3：listNews 需要 license，且 license 包括 "news" 和 "notification" 功能点 
# @feature("news")
# @feature("notification")
listNews() : [ News ]
```
```graphql
# 例4：createNews 授权最多只允许 10000 用户，需 maxUsers 功能点，网关会注入同名参数
# @feature(value="maxUsers", type="integer")
createNews(model: News, maxUsers: Int) : News 
```

### `@reference` 注解
* 格式举例：
```java
@reference(value="iam/User", key="openid", text="trueName")，key、text可选
```

## 错误扩展 
* 格式：

```json
{
  "errors":[
    {
      "message":"常规错误信息",
      "extensions":{
        "code":"错误代码",
        "prompt":"友好地错误信息",
        "detail":"详尽的技术信息",
        "exception":{
          "stacktrace":[
            "GraphQLError: Cannot query field \"__typenam\" on type \"Query\".",
            "    at Object.Field (/my_project/node_modules/graphql/validation/rules/FieldsOnCorrectTypeRule.js:48:31)",
            "    ...additional lines...",
          ]
        }
      }
    }
  ]
}
```
* 通用错误码参考 

| Code | Explained |
|------|------------|
| ACCESS_TOKEN_INVALID | access_token 无效（内省时inactive） |
| ACCESS_DENIED   | 无权限 | 
| OIDC_BC_LOGOUT | 当前会话已登出（Back-Channel 统一登出） |


