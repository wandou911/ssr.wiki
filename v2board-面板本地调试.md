### nginx配置文件 
1 设置document_root路径为v2board文件路径
php端口9000
```
server {
    listen       8080;
    server_name  localhost;

    root   /usr/local/var/www/v2board/public;
    index  index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
}
```
2 nginx启动和重启

```
brew services start nginx
brew services restart nginx

```

### php配置文件 
1 编辑php-fpm.conf 设置php端口9000
```
[www]
listen = 127.0.0.1:9000
```
2 编辑php.ini 添加 extension=redis.so
```
cd /usr/local/etc/php/8.4
```

3 启动和重启php命令
```
brew services start php
brew services restart php
```
### 创建数据库
数据库名 v2board


部署
1 克隆代码
```
git 
clone https://github.com/wyx2685/v2board.git
cd v2board
```

2 生成密钥
```
php artisan key:generate
```

3 初始化
```
sh init.sh
```
4 启动应用
```
php artisan serve --host=127.0.0.1 --port=8000
```
然后你可以通过访问 http://localhost:8000 来使用 v2board

5 清理缓存

```
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```



