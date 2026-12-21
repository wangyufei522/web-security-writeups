# SQL injection · Lab 03 · UNION 判断列数

- 平台：PortSwigger Web Security Academy
- 难度：Practitioner

## 场景
商品分类筛选存在 SQL 注入，查询结果会回显在响应里。

## 原理
UNION 要求两个 SELECT 返回的列数相同、数据类型兼容。
先判断原查询有几列，才能构造 UNION 查询。

## 过程
1. 抓包找到 `category` 参数。
2. 用 UNION SELECT NULL 的方式逐步增加 NULL 的数量。
3. 直到不再报错，说明列数匹配，实验通过。

## 修复
- 参数化查询
- 不拼接用户输入
  
## 注意
不要搞错了order by和union select的用法！
order by 3--
union select NULL，NULL，NULL--
