# SQL injection · Lab 01 · WHERE 子句隐藏数据

- 平台：PortSwigger Web Security Academy
- 难度：Apprentice

## 场景
商品分类筛选功能存在 SQL 注入，输入点为 `category` 参数。

## 根因
原始查询类似：
SELECT * FROM products WHERE category = 'Gifts' AND released = 1

输入：' or 1=1-- 
注入后：
SELECT * FROM products WHERE category = '' or 1=1-- ' AND released = 1

`or 1=1` 让条件对所有行成立，`--` 注释掉后面的 `AND released = 1`，所以显示了未发布商品。

## 复现
1. 选择任意商品分类，用 Burp 抓包。
2. 修改 `category` 参数为上述 payload。
3. 页面返回未公开发布的商品，实验通过。

## 修复
- 使用参数化查询 / 预编译语句
- 不要把用户输入直接拼接进 SQL
- 数据库账号最小权限，避免回显详细错误
