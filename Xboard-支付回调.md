自己解析个专门做回调用的二级域名notify.example.com（不要套cdn，不用申请ssl），通知域名里就填这个回调域名 怎么实现


四、服务器 nginx 配置

新增站点：
```
server {
    listen 80;
    server_name notify.example.com;

    root /www/wwwroot/xboard/public;

    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}

```
📌 重点
这个站点：

直接指向 XBoard public

即可。


🚀 六、测试回调域名
浏览器打开：

http://notify.example.com

能打开 XBoard 就行。

检查 PHP-FPM 是否在运行

 ps -ef | grep php-fpm

重启服务

nginx -s reload
/etc/init.d/php-fpm-73 restart


查看开放端口

firewall-cmd --list-ports

支付宝回调

模拟支付宝回调
curl -X POST "https://example.com/api/v1/guest/payment/notify/alipay/dsV88X7S"

"POST /api/v1/guest/payment/notify/AlipayF2F/dsV88X7S HTTP/1.1" 200 7 "-" "Mozilla/4.0"


查看日志 
cd /www/wwwlogs

tail -n 100 example.com.log
tail -f example.com.log

grep notify /www/wwwlogs/example.com.log



firewall-cmd --zone=public --add-port=80/tcp --permanent

https://blog.litekin.org/archives/xboard-shi-yong-qian-hou-duan-fen-chi-zhu-ti-dao-zhi-zhi-fu-zhuan-tiaowen-ti-chu-li

该问题现象通常为源站为 a.aab.com 主题站 b.aab.com 通过b.aab.com epay支付成功后转跳至[a.aab.com](http://a.aab.com/)


curl -X POST https://example.com/api/v1/guest/payment/notify/alipay/test

SELECT * FROM v2_payment;


五、快速验证（一步定位）
执行：

SELECT * FROM v2_payment;

确认：
* enable = 1
* method 存在（alipay）
* uuid 有值

🚀 六、再做一个“正确回调测试”
不要用 test，用真实格式：

curl -X POST \
"http://你的域名/api/v1/guest/payment/notify/alipay/{uuid}" \
-d "out_trade_no=test&trade_status=TRADE_SUCCESS"


curl -X POST \
"http://你的域名/api/v1/guest/payment/notify/alipay/{uuid}" \
-d "out_trade_no=test&trade_status=TRADE_SUCCESS"


### 参考链接

1 [Xboard使用前后端分离主题导致支付跳转问题处理](https://blog.litekin.org/archives/xboard-shi-yong-qian-hou-duan-fen-chi-zhu-ti-dao-zhi-zhi-fu-zhuan-tiaowen-ti-chu-li)
2 [支付宝支付成功但不回调，订单显示未支付](https://github.com/cedar2025/Xboard/issues/298)