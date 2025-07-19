CLI 是使用 HOJTool 的一种方式，你需要在命令行中使用 `HOJToolCLI.py` 然后执行一些操作。

这些功能和 GUI 版本是完全相同的。

# 登录操作

基础命令：`HOJToolCLI.py login`

首先，你需要指定 OJ 的 URL，使用 `-url OJURL`，`--oj-url OJURL` 来指定地址。否则，默认地址为 `deeplearning.org.cn`。

通常来说，支持两种登录方式：

1. token 登录，token 包含了你的登录信息，你通常可以在浏览器的本地存储中找到它们。请注意：token 登录不会检查账户是否可用。

![](https://lsnas.xyz/https://raw.githubusercontent.com/longStone2024/imagels/main/Screenshot%202025-07-19%20075120.png)

2. 用户名/密码登录，使用 `-u` 或 `--username` 指定用户名，使用 `-p` 或 `--password` 指定密码。

接下来，如果操作正确，你将可以使用进一步的操作。

# 代码爬取操作

基础命令：`HOJToolCLI.py submitcraw`

你可以使用 `-i` 或 `--submit-id` 来指定爬取的提交 ID。

请注意：由于代码爬取是基于重测漏洞实现的，所以这是 “不惜一切代价获取代码”。例如你爬取已经死掉的 AtCoder 评测，那么 TA 的 AC 数肯定会减少的。

