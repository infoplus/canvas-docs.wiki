# Abstract 
* **Filter** is a [GraphQL Query#Argument](https://graphql.org/learn/queries/#arguments) try to standardize **GraphQL Searching**  
* Inspired by [SQL WHERE CLAUSE](https://en.wikipedia.org/wiki/Where_(SQL)) & [OData $filter](https://www.odata.org/getting-started/basic-tutorial/)  
* Example: 
```graphql
users(filter: { name: {eq: $name } }) {
  name 
}
```
# Structure 
* 正规式定义 

    Filter := FilterMap   
    FilterMap := <Field, OperatorMap> 
    OperatorMap := <Operator, ParameterName>

* 类型描述  

```typescript 
filter: {
  {field}: {
     {operator} : $parameter 
  }
}
```

## Fields：字段 
* 和类型中字段名相同 

## Operators & Parameters
 
| 操作符 | 含义 | 参数 | 
|-------|------|-----|
| eq | 等于 | 同Field类型  |
| neq | 不等于 |  同Field类型  |
| like | 匹配 | String，包括%部分 |
| ieq | 大小写不敏感相等 | String |
| in  | 包括 | List | 
| nin | 不包含 | List | 
| gt  | 大于 | Number | 
| lt  | 小于 | Number | 
| gte  | 大于等于 | Number | 
| lte  | 小于等于 | Number | 

# References 