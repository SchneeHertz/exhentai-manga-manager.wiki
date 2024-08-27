#### Q: 如何设置代理服务器
A: 如果你使用Clash，确认主页的端口，一般为7890，则填`http://localhost:7890`。其他类型的代理软件，请确认是否启用了http代理或socket5代理，然后按类似格式填写


#### Q: 如何管理多个库文件夹？
A: 可以将多个文件夹通过符号链接链接到一个库文件夹下，使用mklink或者LSE都可以，参考[issue 61](https://github.com/SchneeHertz/exhentai-manga-manager/issues/61)


#### Q: 扫描时出现 `SequelizeDatabaseError: SQLITE_ERROR: no such column: hiddenBook` 错误
A: 如果你是从1.5.0 ~ 1.5.11的版本升级到1.5.13及之后的版本，会出现这个错误。解决方法二选一
  - 安装1.5.12版本，进行手动扫描应用补丁，再安装最新版本
  - 在备份元数据后关闭软件，删除 `%AppData%/exhentai-manga-manager` 文件夹中的 database.sqlite ，再进行手动扫描

参考[issue 138](https://github.com/SchneeHertz/exhentai-manga-manager/issues/138)


#### Q: 从exhentai获取元数据，可以通过画廊页的链接获取到元数据，但是批量获取元数据和搜索都失败
A: 检查设置的cookie各个字段与网页浏览器的cookie是否一致


#### Q: 打开软件后没有出现窗口，任务管理器中有进程，`%AppData%/exhentai-manga-manager` 文件夹中的 log.txt 内容包括 `Error: SQLITE_NOTADB`
A: 删除 `%AppData%/exhentai-manga-manager` 文件夹中的 metadata.sqlite , kill掉任务管理器中的相关进程，再打开软件


#### Q: 除了现有的元数据来源网站，是否可以添加更多的来源
A: 暂时没有计划

