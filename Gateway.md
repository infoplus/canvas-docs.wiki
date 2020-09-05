# 1.概述/Abstract  
* 本文档旨在介绍**数据安全网关**（本文简称**网关**、CanvasBus）及其数据服务（API）的访问方式  
* 由于**网关**的API可以动态注册，CanvasAPI主要是指网关内置(builtin)或者常用预置(部署时注册)的API 
* 如无特殊说明，所有API使用[GraphQL标准](https://graphql.org/)，支持内省，即，可通过[GraphiQL](https://github.com/graphql/graphiql)等工具直接浏览真实环境中的API定义 

# 2.术语表/Glossary  
## 2.1. 服务(Service)  
* 每个**服务**是一个GraphQL接口的访问点，用来表示一组 **数据模型** 及其对应的Query/Mutation操作 
* 网关可以注册多个**服务**，每个 **服务** 有唯一的名字 
  * 可通过 *服务名*/*类型名* 的URL路径访问该服务的GraphQL地址    
* builtin 是内置的 **服务** 名，无需注册。builtin 可省略不写 
* 每个**服务**的可以由多组GraphQL接口注册拼接而成，网关负责GraphQL的[Schema拼接/Stitch](https://www.apollographql.com/docs/apollo-server/features/schema-stitching/)  
* 标题中**服务(Service)**中的Service表示该术语在网关中定义的数据类型，后面不再赘述  

## 2.2. 应用(CanvasApp) 
* 基于应用网关的云原生应用架构  
### 低代码标准模式：Maker + Provider  
### 网关+自定义前端模式: Provider +（网关）+ 自定义前端  
![CanvasApp Example](https://github.com/infoplus/canvas-docs/blob/master/CanvasAppBus.png)

## 2.3. 数据提供程序/Provider  
* **Provider**是一种每 **应用** 一个的、自动挂载的 **服务**，服务名即该应用client_id 
* 自动挂载的前提是，该应用的Provider的访问点符合如下格式：
  * http(s)://{网关所在域名}/{该应用的client_id}/provider 
* **Provider**机制可以简单认为是该应用的**无状态后台**   

## 2.4. 三元组/Triple 
* 指（用户、部门、岗位）三元组，参考[InfoPlusAPI中关于三元组的介绍](https://github.com/infoplus/docs/wiki/InfoPlusAPI#general)  
## 2.5. ACL(Permission)  
* 参考[ACL文档](ACL)


# 3. 服务目录 
* 网关提供的数据服务，由内置服务、常用服务、Provider私有服务三类  
<table>
    <thead>
        <tr>
            <th>服务类型</th>
            <th>服务名</th>
            <th>描述</th>
            <th>内容</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>内置服务</td>
            <td><b>builtin</b></td>
            <td>内置类型</td>
            <td>服务、三元组、应用、ACL </td>
        </tr>
        <tr>
            <td rowspan=3>常用服务</td>
            <td><b>graphhub</b></td>
            <td>关系型数据</td>
            <td>基于数据库自动生成的Graph数据类型及其增删改查操作</td>
        </tr>
        <tr>
            <td><b>infoplus-graphql</b></td>
            <td>流程数据</td>
            <td>基于InfoPlus流程Xml自动生成的数据类型的查询</td>
        </tr>
        <tr>
            <td><b>taskapi</b> </td>
            <td>任务中心</td>
            <td>待办聚合</td>
        </tr>
        <tr>
            <td>Provider服务</td>
            <td><b>{client_id}</b></td>
            <td>应用私有数据</td>
            <td>应用自身的数据类型、或对已有数据类型操作上的补充，即应用的业务逻辑层</td>
        </tr>
    </tbody>
</table>


# 4. 访问方式 
* 4.1. 通过网关访问数据服务的地址是： /bus/graphql/{服务名} 
  * 比如 http://example.com/bus/graphql/builtin  
* 4.2. Provider访问地址：
  * 方式1：/bus/graphql/me，用于该应用自身（持有该应用的token时）的接口访问  
  * 方式2：/bus/graphql/{client_id} ，用于对其他应用Provider的访问  
* 4.3. 数据目录服务：
  * /bus/graphql 或者 /bus/graphql/catalog 

# 5. GraphQL扩展 
* 网关在GraphQL标准协议的基础上做了一些扩展，以实现更好的自动化和标准化、简化开发。
* 扩展细节参考词条[Provider](Provider) 

