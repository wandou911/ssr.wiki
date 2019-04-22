## centos下搭建SS管理端-SSRpanel（后端篇）

我们继续来搭建后端。

搭建完前端后，我们用默认的账号admin，密码123456登录，新增一个节点，然后记住节点的Node_id。

![image.png](https://www.xiaoweigod.com/ueditor/php/upload/image/20171106/1509958098914195.png)

![image.png](https://www.xiaoweigod.com/ueditor/php/upload/image/20171106/1509958123769954.png)

如图节点Node_ID为1。

接下来安装ss环境和ss服务端。

```
cd ~
yum -y update
yum -y groupinstall "Development Tools"
yum -y install wget
wget https://github.com/jedisct1/libsodium/releases/download/1.0.16/libsodium-1.0.16.tar.gz
tar xf libsodium-1.0.16.tar.gz && cd libsodium-1.0.16
./configure && make -j2 && make install
echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf
ldconfig && cd ~
git clone https://github.com/miseryCN/shadowsocksr.git
cd shadowsocksr
./initcfg.sh
```
用vi打开 usermysql.json 写入你的数据库信息和 Node ID，user为数据库用户名，password是数据库密码，db为数据库名。

![image.png](https://www.xiaoweigod.com/ueditor/php/upload/image/20171106/1509959615397869.png)

一切没问题之后，可以开始运行后端程序了。

在项目根目录（shadowsocksr）中直接执行：

python server.py
看到如下信息表上运行成功

![image.png](https://www.xiaoweigod.com/ueditor/php/upload/image/20171106/1509959714178574.png)

其他运行命令：

后台运行（无 log，ssh 窗口关闭后也继续运行） `./run.sh`

后台运行（输出 log，ssh 窗口关闭后也继续运行） `./logrun.sh`

后台运行时查看运行情况 `./tail.sh`

停止运行 `./stop.sh`

回到管理界面，把你的管理员账号激活，下载ssr使用一下吧~~

![image.png](https://www.xiaoweigod.com/ueditor/php/upload/image/20171106/1509960330715998.png)


如需对多台服务服务器进行统一管理，需要搭建远程节点，请看下一篇：
[centos下搭建SS管理端-SSRpanel（远程节点篇）](https://github.com/wandou911/ss/blob/master/ssrpanel_remote_node.md)

######参考链接：[centos下搭建SS管理端-SSRpanel（后端篇）](https://www.xiaoweigod.com/network/1379.html)
