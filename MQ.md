# 概述
* 本文旨在解释数据网关的消息队列服务的设计与使用方式 

# 消息定义
* 使用 [CloudEvent](https://github.com/cloudevents/spec/blob/v1.0.1/spec.md) 标准
* 举例：

```json
{
    "specversion" : "1.0",
    "type" : "builtin.user.created",    // 和Topic一致，一般是 命名空间.数据类型.事件 的命名规范
    "source" : "XsFvzALh6KiMJ8tLa7G3",  // URI Reference格式，目前默认使用应用的client-id
    "subject" : "202103704",            // 对应与type中类型的id，如学工号
    "id" : "A234-1234-1234",            // 消息id，source+id 需唯一
    "time" : "2018-04-05T17:31:00Z",    // 时间戳 ISO 8601 格式
    "datacontenttype" : "application/json",          // 数据内容类型，目前只支持json  
    "data" : "{\"name\":\"Alice\", \"age\":\"20\"}", // 额外数据，因消息类型而异
    "domain": "work.qtgl.com.cn",       // 消息发布者租户（来自access_token） 
    "clientid": "n7dkDbprk4JZxDCD9UyU", // 消息发布者应用（来自access_token） 
    "openid": "n7dkDbprk4JZxDCD9UyU"    // 消息发布者用户（来自access_token） 
}
```

# Topics
* 注：平台内置Topic，命名空间被省略 

| No. | Topic/Type | subject | Explained |
|----|-------|------------|-------|-------|  
| :white_check_mark: | tenant.created | {domain} | 租户创建 |
| :white_check_mark: | tenant.updated | {domain} | 租户更新 |
| :white_check_mark: | tenant.deleted | {domain} | 租户删除 | 
| :white_check_mark: | app.created | {client-id} | 应用创建 | 
| :white_check_mark: | service.invoked | {服务代码} | 网关接口被调用 | 
| :white_check_mark: | user.created/updated/deleted | {openid} | 用户创建/更新/删除 |
| :white_check_mark: | user.logout | {id-token} | 用户登出，用于OIDC后端统一登出|
| :white_check_mark: | dept.created/updated/deleted | {部门代码} | 部门创建/更新/删除 |
| :white_check_mark: | post.created/updated/deleted | {岗位代码} | 岗位创建/更新/删除 |
| :white_check_mark: | datasource.cdc | {数据源ID} | 数据源数据发生变化（binlog） | 
| :white_check_mark: | infoplus.user.task_changed | {用户账号@域名} | 用户待办发生变化 | 
| :white_check_mark: | infoplus.user.cc_changed | {用户账号@域名} | 用户抄送发生变化 | 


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