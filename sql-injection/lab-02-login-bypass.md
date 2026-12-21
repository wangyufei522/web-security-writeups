# SQL injection · Lab 02 · 登录绕过

- 平台：PortSwigger Web Security Academy
- 难度：Apprentice

## 场景
登录功能存在 SQL 注入，输入点为用户名/密码。

## 根因
原始查询类似：
SELECT * FROM users WHERE username = 'wiener' AND password = 'xxx'

用户名为：' or 1=1--
注入后：
SELECT * FROM users WHERE username = '' or 1=1-- ' AND password = 'xxx'

`--` 注释掉密码校验，只剩下用户名空或1=1,1=1恒成立，登录成功，因此直接以管理员登录。

## 复现
1. 在登录页抓包。
2. 用户名填入 `' or 1=1-- `，密码随意。
3. 成功以 administrator 登录。

## 修复
- 参数化查询 / 预编译语句
- 密码哈希存储，校验逻辑放在服务端
- 不对用户输入做 SQL 拼接
