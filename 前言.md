
基于 Kotlin Pixiv库 [PixivClient](https://github.com/cssxsh/pixiv-client) ，通过清除ServerHostName 绕过SNI审查，免代理

目前没有自动缓存清理，请使用 [#删除指令](#删除指令) 手动清理  
R18图会按照Pixiv所给信息过滤  
群聊模式使用默认账号，私聊模式Pixiv账号和QQ号关联，初次使用请先 `/pixiv` 指令登陆账号  
然后使用 `/cache recommended` 缓存系统推荐作品，然后再使用色图相关指令  
推荐使用 `/task cache recommended` 定时自动缓存

Gif图片需要由机器人自己合成，如果设备性能不足，请调整相关参数

自 `1.9.0` 起将数据库部分功能拆分  
需要 [Mirai Hibernate Plugin](https://github.com/cssxsh/mirai-hibernate-plugin) 做前置插件  
这是**必要**的  
MCL安装指令 `./mcl --update-package xyz.cssxsh.mirai:mirai-hibernate-plugin --channel stable --type plugin`

百度云上传功能需要 [Netdisk FileSync Plugin](https://github.com/gnuf0rce/Netdisk-FileSync-Plugin) 做前置插件  
但**不必要**，如果不使用上传功能请忽略

群聊默认输出最少作品信息，需要增加请使用 `/setting` 指令修改

发送模式可以使用 `/setting` 指令修改为闪照或撤销或转发  
注意, 闪照等模式 并不会降低 `机器人被封禁` 的风险。  
机器人被封禁的主要风险来自

* QQ号是新注册的
* Bot挂在服务器上，但是服务器IP被腾讯列为风险IP(腾讯通过IP确定 登录地区)
* Bot被高频使用，(另外，`高频发图再高频撤销`属于不打自招，正常用户有这个手速吗？)
* 发送大量违规链接，或者触发关键词

**使用前应该查阅的相关文档或项目**
* Mirai 用户手册 [UserManual](https://github.com/mamoe/mirai/blob/dev/docs/UserManual.md)
* 权限指令 [Permission Command](https://github.com/mamoe/mirai/blob/dev/mirai-console/docs/BuiltInCommands.md#permissioncommand)
* 在聊天环境执行指令 [Chat Command](https://github.com/project-mirai/chat-command) 
