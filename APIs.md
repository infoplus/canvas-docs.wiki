# 概述/Abstract  
* 本文档旨在介绍 **数据安全网关**（本文简称网关）的API（本文简称CanvasAPI） 
* 由于网关的API可以动态注册，本文档主要介绍一些平台内置或者常用预置的API
* 绝大部分API使用[GraphQL标准](https://graphql.org/)支持内省，可通过[GraphiQL](https://github.com/graphql/graphiql)等工具直接浏览API定义 

# 术语表/Glossary  
## 服务(Service)  
* **服务**是一个GraphQL接口，用来表示一组**数据模型**及其对应的Query/Mutation操作 
* 网关可以注册多个服务，每个服务有唯一的名字，可通过 {服务名}/{类型名} 的方式访问该服务的数据  
* builtin 是内置的 **服务**，无需注册。builtin 可省略不写 
* 每个**服务**的实现上，可以由多组GraphQL接口构成，网关负责GraphQL的[Schema拼接/Stitch](https://www.apollographql.com/docs/apollo-server/features/schema-stitching/)  
* 标题中 **服务(Service)** 中的Service 表示该术语在网关中定义的数据类型，后面不再赘述  

## 应用(CanvasApp) 
* 
## 三元组/Triple 
* 指（用户、部门、岗位）三元组，参考[InfoPlusAPI中关于三元组的介绍](https://github.com/infoplus/docs/wiki/InfoPlusAPI#general)  
## ACL(Permission)  
* 参考[ACL文档](ACL)



# 访问方式 
* 地址： {context-path}/graphql 
  * 比如 https://example.com/graph-hub/graphql 



