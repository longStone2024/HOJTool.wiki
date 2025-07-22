CLI 是使用 HOJTool 的一种方式，你需要在命令行中使用 `HOJToolCLI.py` 然后执行一些操作。

这些功能和 GUI 版本是完全相同的。

# 登录操作

基础命令：`HOJToolCLI.py login`

首先，你需要指定 OJ 的 URL，使用 `-url OJURL`，`--oj-url OJURL` 来指定地址。否则，默认地址为 `deeplearning.org.cn`。

通常来说，支持两种登录方式：

1. token 登录，token 包含了你的登录信息，你通常可以在浏览器的本地存储中找到它们。请注意：token 登录不会检查账户是否可用。

![token 在哪里](https://lsnas.xyz/https://raw.githubusercontent.com/longStone2024/imagels/main/Screenshot%202025-07-19%20075120.png)

同样的，这里的 token 也适用于 GUI 版本。

2. 用户名/密码登录，使用 `-u` 或 `--username` 指定用户名，使用 `-p` 或 `--password` 指定密码。

接下来，如果操作正确，你将可以使用进一步的操作。

# 提交重测 或 代码爬取操作

基础命令：`HOJToolCLI.py submitcraw`

你可以使用 `-i` 或 `--submit-id` 来指定爬取的提交 ID。

请注意：由于代码爬取是基于重测漏洞实现的，所以这是 “不惜一切代价获取代码”。例如你爬取已经死掉的 AtCoder 评测，那么 TA 的 AC 数肯定会减少的。

# 提交代码操作

基础命令：`HOJToolCLI.py submit`

由于 CLI 的限制， 你只能使用 `-f` 指令来指定一个文件提交。

随后，CLI 程序会询问你补充问题：

1. 题目ID（字符串）
2. 代码语言（字符串）
3. 是否远程测评（y/n）

# 讨论点赞系列

使用 `-i` 或者 `--discussion-id` 来指定要修改点赞的讨论ID。

## 点赞

基础命令：`HOJToolCLI.py like`

## 取消点赞

基础命令：`HOJToolCLI.py dislike`

和 HOJ 制作的点赞不同的是它没有限制次数。而如果你选择取消点赞，那么就算点赞数成为负数，对方也不会收到任何通知。 

# 举报讨论

基础命令 `HOJToolCLI.py report`

使用 `-i` 或者 `--discussion-id` 来指定讨论 ID，使用 `--report-reason` 或者 `-t` 来设置原因。

事实上，管理通常不会看举报，只是觉得这个漏洞很好玩而已。

# 题目爬取操作

> 在 `1.1.0` 加入

基础命令：`HOJToolCLI.py problemcraw`

你可以使用 `-i` 来指定题目 ID。

# 发布讨论操作

> 在 `1.2.0` 加入

基础命令：`HOJToolCLI.py post_discussion`

你可以使用 `-f` 来指定正文，虽然这样似乎有些反人类。

接下来，CLI 工具将会询问你许多问题，例如标题，介绍，头衔等。在你完成之后，你会收到提交成功的结果。

