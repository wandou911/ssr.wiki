### nignx安装配置
1 安装

`brew install nginx`

2 修改nginx配置文件/usr/local/var/www

```
location ~ \.php$ {
    root           /usr/local/var/www/php;
    fastcgi_pass   127.0.0.1:9999;
    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
    include        fastcgi_params;
}
```

说明：
root: 网页文件存放路径
fastcgi_pass： php-fpm监听的地址和端口，负责解析php

3 启动nginx

`brew services start nginx`

### php-fpm配置
1 安装
`brew install php`
2 复制配置文件
PHP 7.1.23
cd /usr/local/etc/php/8.4
cp php-fpm.conf.default php-fpm.conf 复制一份

2、配置日志文件路径
修改 php-fpm.conf
```
[global]
error_log = /usr/local/var/log/php-fpm.log
```
3、修改监听端口
需要与nginx配置的fastcgi_pass项匹配
```
[www]
listen = 127.0.0.1:9999
```

4、启动

`brew services start php`

### redis配置

1 安装redis PHP 的 Redis 扩展
`pecl install redis`

2 安装redis服务器
`brew install php-redis`

3 修改php.ini 添加

`extension=redis.so`

4 启动

`brew services start redis`


### 参考链接

[mac配置nginx和php-fpm](https://developer.aliyun.com/article/1005789)

