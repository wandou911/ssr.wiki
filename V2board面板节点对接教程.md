### 1、XrayR开源项目地址：【[点击进入](https://github.com/XrayR-project/XrayR)】

XrayR一键安装

`wget -N https://raw.githubusercontent.com/XrayR-project/XrayR-release/master/install.sh && bash install.sh`

* XrayR安装完成后 输入 xrayr 启动管理界面 
* 选择[11]安装bbr 
* bbr安装完成 选择7启动BBRPlus加速

配置文件路径：/etc/XrayR/config.yml

> xrayr 启动报错
> 1 panel start failed users is null
可以尝试降级到 0.8.9 或者0.9.0

`xrayr update 0.8.9`


### 2、权限组——订阅管理——节点管理的逻辑关系

权限组只是举例说明，小伙伴可以根据实际情况设置

订阅管理的配置模板
```
<style>
    .no-wrap {
        white-space:pre-wrap;;
    }
</style>

<div class="no-wrap">
✅更快的网络
✅流媒体解锁
✅享有IPLC游戏专线
✅不限制设备数
✅1000 GB 流量/月
✅500 Mpbs 限速
✅在线客服售后保障
</div>
```
### 3、SSL设置参考资料：【[点击进入](https://go-acme.github.io/lego/dns/cloudflare/)】

CLOUDFLARE_EMAIL=you@example.com 

CLOUDFLARE_API_KEY=b9841238feb177a84330febba8a83208921177bffe733 

### 4、节点配置，参考XrayR详细教程：【[点击进入](https://xrayr-project.github.io/XrayR-doc/dui-jie-v2board/v2board.html)】

放行端口

`ufw allow 需要放行的端口`

* v2board面板->节点管理->添加shadowsocks节点
输入节点名称,节点地址(域名),连接端口... 点击提交

* v2board面板->节点管理->添加vmess节点

输入节点名称,节点地址(域名),连接端口...,对接vmess+ws+tls 点击提交

TLS 编辑配置 Server Name输入 节点域名

传输协议 编辑配置 需要在传输协议配置中增加以下内容，配置ws的路径和tls的域名：
```
{
  "path": "/name",
  "headers": {
    "Host": "www.bing.com"
  }
}
```
其中"name"换成任意字符串，可用于nginx等反代分流，"Host"后面的域名更改为自己的伪装域名。

* v2board面板->节点管理->添加trojan节点
输入节点名称,节点地址(域名),连接端口... 点击提交
服务器名称指示(sni)为节点域名

### 参考链接

1 [最新V2Board 面板节点对接教程](https://naiyous.com/2617.html)

2 [v2board官网教程](https://docs.v2board.com)