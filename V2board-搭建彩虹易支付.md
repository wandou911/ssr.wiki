### 1、购买服务器并解析域名

Cloudflare域名解析：【[点击进入](https://dash.cloudflare.com/login)】
### 2、SSH连接服务器并放行端口

SSH连接工具Finalshell：【[点击进入](https://www.hostbuf.com/t/988.html)】

放行端口（根据实际情况来放行，大部分的云平台都可以在控制台操作，Vultr需要单独放行）：
`ufw allow 需要放行的端口`

### 3、宝塔面板国际版官网：【[点击进入](https://www.aapanel.com/new/index.html)】

一键安装脚本（下面的命令适合Debian系统，其他系统的一键安装命令可查看官网）：
`wget -O install.sh http://www.aapanel.com/script/install-ubuntu_6.0_en.sh && bash install.sh aapanel`

安装插件如下：

Nginx 1.21

MySQL 5.7

PHP 7.4

### 4、添加站点

aaPanel 面板 > Website > Add site > 域名：输入解析好的域名 > 数据库：选择MySQL > PHP版本选择PHP-74> 点击提交

网站源码下载：【[点击下载](https://www.mediafire.com/file/8422z97jbj5oxtx/%25E5%25BD%25A9%25E8%2599%25B9%25E6%2598%2593%25E6%2594%25AF%25E4%25BB%2598%25E7%25BA%25AF%25E5%2587%2580%25E6%25BA%2590%25E7%25A0%2581.zip/file)】（本源码只作体验用，小伙伴如果确实有需求可以去购买一个）
aaPanel 面板 > Website > 点击文档根目录 > 把根目录下的文件删除掉 > 然后把源码上传到根目录 > 解压至根目录
### 5、安装并登录

后台登陆地址：网站域名/admin

后台登陆账号：admin 密码：123456

### 参考链接

[最新搭建彩虹易支付平台|包含源码，可以用于机场收款](https://naiyous.com/2647.html)