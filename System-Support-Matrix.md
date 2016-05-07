这个 Wiki 向所有社区用户开放。一个人的精力总是有限的，希望大家共同参与到 **操作系统支持矩阵** 的维护，协助验证 Electronic WeChat 在不同 Linux 发行版下的兼容性问题。

#### 你需要

1. 经常使用该发行版，若你使用的发行版还不在矩阵中，欢迎添加。
2. 在发现问题后通过 issue 反馈，并修改这个矩阵。
3. (非常鼓励)通过 pr 直接修复问题。尤其是发行版相关的，其他人很难调试。

#### 操作系统支持矩阵

| 操作系统 | 验证版本 | 项目部署[1] |原生支持[2] | 功能支持[3] | 维护者[4] | 备注 |
|:-------:|:-------:|:---------:|:--------:|:---------:|:--------:|----|
| OS X | 10.11.3 |![](http://t.cn/RqQ0RXm)|![](http://t.cn/RqQ0RXm)|![](http://t.cn/RqQ0RXm)|[@geeeeeeeeek](https://github.com/geeeeeeeeek)||
| Ubuntu | 15.10 |![](http://t.cn/RqQ0RXm)||![](http://t.cn/RqQ0RXm)|[@geeeeeeeeek](https://github.com/geeeeeeeeek)| TBD |
| openSUSE KDE |42.1 |![](http://t.cn/RqQ0RXm)|[#160](https://github.com/geeeeeeeeek/electronic-wechat/issues/160)||[@mengzyou](https://github.com/mengzyou)||
| Arch Linux<br>([electronic-wechat-git](https://aur.archlinux.org/packages/electronic-wechat-git/)) |2016/05/07|![](http://t.cn/RqQ0RXm)||![](http://t.cn/RqQ0RXm)|[@wenLiangcan](https://aur.archlinux.org/account/wenLiangcan)|<ul><li>*验证版本* 所填写的是维护者最近打包测试的日期</li><li>*原生支持* 中 消息通知 尚未测试</li></ul>|


 - [0] 如果该项没有问题，请用 ![](http://t.cn/RqQ0RXm) 标注；否则，请用 issue 外链标注(如 [#169](https://github.com/geeeeeeeeek/electronic-wechat/issues/169) )
 - [1] 能通过可执行文件或命令行打开应用且无报错。
 - [2] 能显示并通过 dock 和托盘图标打开和关闭应用；消息通知等其他原生支持。
 - [3] Electronic WeChat 声称的某些功能是否在该发行版下失效。
 - [4] 按 [@geeeeeeeeek](https://github.com/geeeeeeeeek) 格式填写，可以有多个维护者。