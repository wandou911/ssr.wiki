# File Manager在线文件管理系统安装部署指南

开源地址

https://github.com/hacdias/filemanager

File Manager 基于GO的轻量级文件管理系统。指定的目录中提供文件管理界面，可用于上传，删除，预览，重命名和编辑文件。它允许创建多个用户，每个用户可以拥有自己的目录。它可以用作独立的应用程序或中间件。


文章结尾处有同类型程序 h5ai 和 owncloud一些比较~

同类程序比较 

横向对比

|比较维度	|File manager	 |H5ai	 |Owncloud|
|----|----|----|----|
|需 HTTP 服务器	  |No	  |Yes	  |Yes
|需数据库	  |No	  |No	  |Yes
|登录机制	  |Yes	  |No	  |Yes
|上传	  |Yes	  |No	  |Yes
|生成分享链接	  |Yes	  |No	  |Yes
|高级分享 (密码)	  |No	  |No	  |Yes
|多平台	  |No	  |No	  |Yes
|在线浏览	  |Yes	  |Yes	  |Yes
|轻量化	  |Yes	  |Yes	  |No
|命令行下载	  |Yes	  |No	  |No

优势对比

|维度	|第一	|第二	|第三
|----|----|----|----|
轻量化	|File  manager	|H5ai	|Owncloud
理由	|(不需要 HTTP 数据库)	|(不需要数据库)	|(均需要)
功能性	|Owncloud	|File  manager	|H5ai
理由	|(功能最全)	|(提供常用功能)	|(仅提供基本功能)
易用性	|Owncloud	|File  manager	|H5ai
理由	|(支持多平台使用)	|(单一平台 分享功能)	|(单一平台 直接下载)
搭建速度	|File  manager	|Owncloud	|H5ai
理由	|(下载后直接使用)	|(需要 lnmp)	|(需要 lnmp 和插件)


其他

seafile 好像也不错 [seafile官网](https://www.seafile.com/)

[seafile](https://github.com/haiwen/seafile)

#### 参考链接：

[File Manager在线文件管理系统安装部署指南](https://51.ruyo.net/5570.html#1)