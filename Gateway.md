# 概述/Abstract  
* 本文档旨在介绍**数据安全网关**（本文简称**网关**、CanvasBus）及其API（CanvasAPI） 
* 由于**网关**的API可以动态注册，CanvasAPI主要是指网关内置(builtin)或者常用预置(部署时注册)的API 
* 如无特殊说明，所有API使用[GraphQL标准](https://graphql.org/)，支持内省，即，可通过[GraphiQL](https://github.com/graphql/graphiql)等工具直接浏览真实环境中的API定义 

# 术语表/Glossary  
## 服务(Service)  
* 每个**服务**是一个GraphQL接口的访问点，用来表示一组**数据模型**及其对应的Query/Mutation操作 
* 网关可以注册多个**服务**，每个**服务**有唯一的名字 
  * 可通过 *服务名*/*类型名* 的URL路径访问该服务的GraphQL地址    
* builtin 是内置的**服务**名，无需注册。builtin 可省略不写 
* 每个**服务**的可以由多组GraphQL接口注册拼接而成，网关负责GraphQL的[Schema拼接/Stitch](https://www.apollographql.com/docs/apollo-server/features/schema-stitching/)  
* 标题中**服务(Service)**中的Service表示该术语在网关中定义的数据类型，后面不再赘述  

## 应用(CanvasApp) 
* 

## 数据提供程序/Provider  
* **Provider**是一种每**应用**一个的、自动挂载的**服务**，服务名即该应用client_id 
* 自动挂载的前提是，该应用的Provider的访问点符合如下格式：
  * http(s)://{网关所在域名}/{该应用的client_id}/provider 
* **Provider**机制可以简单认为是该应用的**无状态后台**   

## 三元组/Triple 
* 指（用户、部门、岗位）三元组，参考[InfoPlusAPI中关于三元组的介绍](https://github.com/infoplus/docs/wiki/InfoPlusAPI#general)  
## ACL(Permission)  
* 参考[ACL文档](ACL)



# 访问方式 
* CanvasAPI的访问地址： {context-path}/graphql/{服务名} 
  * 比如 http://example.com/graph-hub/graphql/builtin  
* Provider访问地址：
  * 方式1：/{context-path}/graphql/me，用于该应用自身（持有该应用的token时）的接口访问  
  * 方式2：/{context-path}/graphql/{client_id} ，用于对其他应用Provider的访问  





