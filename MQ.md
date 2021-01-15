# 概述
* 本文旨在解释数据网关的消息队列服务的设计与使用方式 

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

# Topics

| No. | Topic | val.action | key |Explained |
|----|-------|------------|-------|-------|    
| :white_check_mark: <td rowspan=4> user <td rowspan=4> {openid}  |  create   | 用户创建  |
| :white_check_mark: |  update   | 用户更新  |
| :white_check_mark: |  delete   | 用户删除  |
| :white_check_mark: |  logout   | 用户登出，用于OIDC统一登出  |
| :white_check_mark: <td rowspan=2> tenant |  create   | 租户创建 |
| :white_check_mark: |  update   | 租户更新 |

