# 概述 
* Provider必须实现[GraphQL规范](https://graphql.org/)
* 为了更好的利用[网关](Gateway)的功能，需实现分页、查询、默认操作等要求，简述如下： 

| 功能名称 | 实现收益 |  实现方式 | 扩展类型 |
|---------|-------|--------|---------|
| 查询    | 配置数据权限   |  [Filter参数](Filter)       | Filter、Account、Dept  |
| 分页    | 生成可分页视图 | [Pagination机制](Pagination) | Connection、Edge、Node、PageInfo |
| 默认查询 | 预览数据      | 根据Query命名    |  |
| 默认更新 | 修改数据    | 根据Mutation命名 |  ID  |
| 默认删除 | 删除数据    | 暂不支持 |  ID  |
| 增量查询 | 可被增量同步 | 查询支持Disabled、Timestamp类型的参数 | Disabled、Timestamp | 
| 订阅    | 可被实时同步 | 暂不支持 |  | 


## 查询 
* 实现收益：实现“数据权限”的控制，则必须实现[Filter参数](Filter) 
* 举例：
```graphql
users(filter: { name: {eq: $name } }) {
  name 
}
```

## 分页
* 遵循GraphQL分页规范，参考[Connection Spec](https://facebook.github.io/relay/graphql/connections.htm)和[分页](https://graphql.org/learn/pagination/) 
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

## 默认查询
* 类型名首字母大写，比如 User 
* 需实现以类型名同名或者复数的查询，首字母小写，比如 users 
* 复数的方式，遵循英语规范，参考[]

## 默认变更

## 默认删除 

## 增量查询
* 

## 增量查询 

## 订阅 

# 附录

## 内置标量(Scalar)数据类型
* Account 
* Dept 
* Disabled 
* Timestamp 

## 可识别的复杂数据类型（Type）
* Node接口 
* 各种Connection类型
* 各种Edge类型 
* 各种Input类型 
* Filter类型：可使用弱类型Map定义 
