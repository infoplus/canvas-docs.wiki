# Canvas应用基本概念 

## 应用构成 
### 应用定义文件  
* 应用可通过配置文件（目前支持YAML格式）来定义其界面布局、功能、数据、权限  

## Content(内容)
* Content/内容，是Canvas应用页面的最小独立构成元素
* Content由一种数据类型（Model）和一种内容类型（View）构成，内容类型用于可视化，常见的类型


## Menu
### 内置菜单
```
vue://{path}
```
### 微前端应用菜单
```
// 举例：sub://microApp/pub@http://loacalhost:8080
sub://{base}/{path}@{entry}
```


