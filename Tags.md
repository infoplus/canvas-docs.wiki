# Tags：标签组
* 逗号分割的字符串
* 逗号分割的每一个部分，Trim前后空格之后，称为一个`标签（Tag）` 

# 单标签（Tag）格式约定
* 标签支持的字符包括：[0-9a-zA-Z汉字-_:\$#|@!]，不支持`空格`和`逗号`，逗号如有必要使用全角
  * 汉字范围：\u4e00-\u9fa5 
* `#`开头的标签，表示改标签由系统解释，界面上应对用户隐藏
* 含有`:`的标签，视为Label（参考下界解释）

# Labels：带命名空间的标签组 
* `Labels` 是一种特殊的标签，`Labels` 按逗号分割、Trim后，称为`Label`
* `Label` 是符合 `key:value` 格式的标签，key 部分也称为`命名空间`
* `key` 在 `Labels` 内不可重复 

# Label命名空间约定 
| Namespace  | Type | Explained    |
|--------|-------|--------|
| #Index       | Integer | 被标签的对象的排序号 |
| #DeptAccess  | String  | 主管部门代码   |
| #CategoryName | String  | 所属分类。如果流程的一级分类默认为第一个标签，此key含义为二级分类 | 

