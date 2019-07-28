## 1.什么是Telegram

Telegram是款跨平台实时通信软件，客户端开源但服务器专有。服务器本身已加密外，可选额外用户对用户加密。支持传送所有文件类型，更支持语音通话。

## 2.Telegram的优点

作为一款优秀的即时通讯工具，它具有优秀的保密性，众所周知，x信现在各种收集用户隐私，而且用户也不能随心所欲的去聊自己想聊的东西，有很多的限制，但是在Telegram上却没有，正是因为它的隐蔽性、自由性和开放性，所以被一些国家封杀，只能扶墙出去才能使用这个软件，但是当时开发人员就已经想到了会有今天的封闭性，所以提前有了一款专门属于它的代理----MTProxy

## 3.什么是MTProxy

MTProxy是一款专门属于Telegram的代理服务，用户只需要在自己国外服务器上搭建这个服务，就可以不扶墙而去使用Telegram

项目地址：https://github.com/TelegramMessenger/MTProxy

## 4.搭建MTProxy

从github上拉取源码

`git clone https://github.com/TelegramMessenger/MTProxy`

进入项目文件夹

`cd MTProxy`

编译

`make && cd objs/bin`

获取当前目录，并将这个目录记录下来

`pwd`

获取与Telegram服务器的连接

`curl -s https://core.telegram.org/getProxySecret -o proxy-secret`

获取配置文件

`curl -s https://core.telegram.org/getProxyConfig -o proxy-multi.conf`

获取秘钥，记录下来

`head -c 16 /dev/urandom | xxd -ps`

新建服务

`vim /etc/systemd/system/MTProxy.service`

编辑服务文件，将以下内容保存到文件中，有以下注意事项：

下面的目录是你上面获取的目录

下面的端口号是你自己想要设置的端口，前提这个端口需要开放

下面的秘钥是你上面获取的秘钥

```
[Unit]
Description=MTProxy
After=network.target

[Service]
Type=simple
WorkingDirectory=目录
ExecStart=目录/mtproto-proxy -u nobody -p 8888 -H 端口号 -S 秘钥 --aes-pwd proxy-secret proxy-multi.conf -M 1
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## 5.使用MTProxy

启动服务
`systemctl start MTProxy  # 启动服务`
`systemctl enable MTProxy # 将服务添加到开机启动项中`

使用，下面就是专门属于你自己的Telegram代理连接，赶快去试试吧

SERVER_NAME：你服务器的ip

PORT：你设置的端口

SECRET：你上面获取的秘钥

tg://proxy?server=SERVER_NAME&port=PORT&secret=SECRET

## 6.Tips

哪天心情好了可能会写一个自动脚本，今天就先这样，下面是我的联系方式，如果在使用过程中出现了什么问题，可以随时联系我

一键脚本已经写好，网址为：https://www.linuxstudy.cn/archives/54.html，请尽情享受吧。

#### 参考链接:

[手把手教你搭建MTProxy代理，让你在不扶墙的情况下爽快的使用Telegram](https://www.linuxstudy.cn/archives/47.html)
