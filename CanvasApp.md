# Canvas应用基本概念 

## 应用构成 
### 应用定义文件  
* 应用可通过配置文件（YAML格式）来定义其界面布局、菜单、页面、数据、[权限](Role)  

## 页面/Page 

### 内容/Content
* Content/内容，是Canvas应用页面的最小独立构成元素
* Content由一种数据类型（Model）和一种内容类型（View）构成，内容类型用于可视化，常见的类型


## 菜单/Menu

* 菜单跳转类型：

| 类型 | Command类型 | 格式 | 举例 |
|-----|------|-----|---|
| 内置 | NAVIGATE | {page}[#{tab}] | product | 
| 内置跨应用 | NAVIGATE | {client-id}://{page}[#{tab}] | 218E9EB11370://product | 
| Vue路由 | LINK | vue://{path} | vue://product/detail | 
| 微前端应用 | LINK | sub://{path}@{entry} | sub://hr/pub@http://localhost | 
| 外链 | LINK | http(s)://{host:port/path}  | https://taskcenter.net/welcome | 
