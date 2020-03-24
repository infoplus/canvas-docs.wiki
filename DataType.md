# Example  

## 数据图

![DataType Example ](https://github.com/infoplus/canvas-docs/blob/master/datatype-sample.png)

* 绿色边：Master-Detail关系（一对多）  
* 紫色边：Lookup关系（多对一）  

## 配置文件 

``` yaml
data:
# 数据类型1：会议室
- name: ConferenceRoom
  text: 会议室 
  # 此数据类型的字段定义 
  fields:
  - name: id
    type: ID
    text: 会议室主键 
  - name: name
    text: 会议室名称   # type不给出默认是string 
  - name: admin
    text: 会议室管理员 
    type: User 
  - name: equipment
    type: [Equipment]
  
# 数据类型2: 设备 
- name: Equipment 
  text: 设备 
  fields:
  - name: id
    type: ID 
  - name: admin 
    text: 设备管理员  
    type: User 

# 数据类型3：用户 
- name: User
  text: 用户 
  fields:
  - name: id
    type: ID 
  - name: account 
    description: 用户账号 

```