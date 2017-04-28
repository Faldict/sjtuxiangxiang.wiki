## user

api的URI形如`/user/:method`

- **login** 处理用户登录
- **logout** 处理用户退出
- **info** 获取用户的信息
- **register** 处理用户注册。POST表单：username, password, email。

## items

api的URI形如`/items/:method`

- **add** 添加一件新物品
- **list** 列出现有的所有物品
- **share** py一件物品