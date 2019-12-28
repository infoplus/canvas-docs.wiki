# Sample 

## 数据图

![DataType Example ](https://github.com/infoplus/canvas-docs/blob/master/datatype-sample.png)

* 绿色边：Master-Detail关系（一对多）  
* 紫色边：Lookup关系（多对一）  

## 配置文件 

``` yaml
data
# 主数据类型1：会议室
- name: data-001 
  schema 
    name: ConferenceRoom
    description: 会议室 
    fields:
    - name: id
      type: ID
      description: 会议室主键 
    - name: name
      description: 会议室名称   # type不给出默认是string 
    - name: admin
      description: 会议室管理员 
      type: User 
    - name: equipment
      type: [Equipment]
    # 会议室类型用到的子类型 
    types:
    - name: User
      description: 用户 
      fields:
      - name: id
        type: ID 
      - name: account 
        description: 用户账号 
    - name: Equipment 
      data: data-002  # 设备类型的定义来自其他数据 

# 主数据类型2: 设备 
- name: data-002
  schema
    name: Equipment 
    description: 设备 
    fields:
    - name: id
      type: ID 
    - name: admin 
      description: 设备管理员  
      type: User 
  types:
  - name: User
    data: data-001   # 用户类型已经定义过 

```