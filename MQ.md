# 概述
* 本文旨在解释数据网关的消息队列服务的设计与使用方式 

# Topics

| No. | Topic | key | action |Explained |
|----|-------|------------|-------|-------|    
| :white_check_mark: <td rowspan=2> tenant <td rowspan=2>{domain} |  create   | 租户创建 |
| :white_check_mark: | update/delete | 租户更新/删除 |
| :white_check_mark: <td rowspan=1> app <td rowspan=1>{client-id} |  create   | 应用创建 |
| :white_check_mark: <td rowspan=1> service <td rowspan=1>{服务代码} |  invoke   | 网关接口被调用 |
| :white_check_mark: <td rowspan=3> user <td rowspan=3>{openid}  |  create   | 用户创建  |
| :white_check_mark: |  update/delete   | 用户更新/删除  |
| :white_check_mark: |  logout   | 用户登出，用于OIDC统一登出  | 
| :white_check_mark: <td rowspan=2> post <td rowspan=2> {岗位代码} |  create   | 岗位创建 |
| :white_check_mark: | update/delete | 岗位更新/删除  |
| :white_check_mark: <td rowspan=2> dept <td rowspan=2> {部门代码} |  create   | 部门创建 |
| :white_check_mark: | update/delete | 部门更新/删除  |
| :white_check_mark: <td rowspan=1> datasource <td rowspan=1>{数据源id} |  change   | 数据发生变化（binlog） |


# 使用方式 
* 属于数据网关的内置功能，通过GraphQL协议进行Mutation（pub）和Subscription（sub）  
* pub接口 
```
待完善
``` 
* sub接口 
```
待完善 
```