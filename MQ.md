# 概述
* 本文旨在解释数据网关的消息队列服务的设计与使用方式 

# Topics

| No. | Topic | val.action | key |Explained |
|----|-------|------------|-------|-------|    
| :white_check_mark: <td rowspan=3> user <td rowspan=4> {openid}  |  create   | 用户创建  |
| :white_check_mark: |  update/delete   | 用户更新/删除  |
| :white_check_mark: |  logout   | 用户登出，用于OIDC统一登出  |

| :white_check_mark: <td rowspan=2> post <td rowspan=4> {岗位代码} |  create   | 岗位创建 |
| :white_check_mark: | update/delete | 岗位更新/删除  |

| :white_check_mark: <td rowspan=2> dept <td rowspan=4> {部门代码} |  create   | 部门创建 |
| :white_check_mark: | update/delete | 部门更新/删除  |

| :white_check_mark: <td rowspan=2> tenant <td rowspan=2> {domain} |  create   | 租户创建 |
| :white_check_mark: | update/delete | 租户更新/删除 |

| :white_check_mark: <td rowspan=1> bus <td rowspan=2> {domain} |  invoke   | 网关接口被调用 |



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