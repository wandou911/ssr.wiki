Xboard EZ Theme静态部署
宝塔面板部署（推荐）
宝塔面板是最简单的部署方式，适合新手和快速部署：

# 1、购买服务器 

vultr 消费100$ 送300$ https://www.vultr.com/?ref=9794786-9J

# 2、解析域名并放行端口，
Cloudflare官网：[点击进入](https://dash.cloudflare.com/login)

`firewall-cmd --zone=public --add-port=端口号/tcp --permanent`

## 2.1 选择记录类型 一般A记录即可
## 2.2 输入要解析的域名
比如example.com 此时只需要输入 @ 即可

或者www.example.com 此时输入 www 即可

# 3、安装宝塔面板国际版
官网地址：【[点击进入](https://www.aapanel.com/new/index.html)】
本次搭建用的是CentOS系统

`yum install -y wget && wget -O install.sh http://www.aapanel.com/script/install_6.0_en.sh && bash install.sh aapanel`

所需安装的插件:

Nginx


# 4、EZ Theme静态部署

```
git clone https://github.com/EZTHEME/EZ_THEME.git

npm run build
```

## 步骤 1：创建站点

登录宝塔面板<br>
点击 网站 → 添加站点 <br>
填写域名（如：your-domain.com）<br>
选择 PHP版本：纯静态（或任意版本）<br>
点击 提交 创建站点

## 步骤 2：上传文件

> 在网站列表中找到刚创建的站点
> 点击 根目录 进入文件管理
> 删除默认的 index.html 等文件
> 将构建后的 dist 目录中的所有文件上传到网站根目录
> 网站根目录/
> ├── index.html
> ├── flags
> ├── server
> ├── assets
> ├── theme
> └── ...
## 步骤 3: 配置Nginx
点击网站「设置」→「配置文件」
在server块中添加以下配置：
```
# API代理配置
location /api/ {
    proxy_pass http://localhost:3001;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}

# 安全配置：禁止访问server目录（重要！）
location ^~ /server/ {
    return 403;
}

# 伪静态配置（Vue Router支持）
location / {
    try_files $uri $uri/ /index.html;
}
```
点击 保存

### 步骤 4：SSL 配置（可选但推荐）

> 在网站设置中点击 SSL
> 选择 Let's Encrypt 免费证书
> 点击 申请 并等待证书颁发
> 开启 强制HTTPS

# 5、EZ Theme主题
## 开发
### 安装依赖
`npm install`
### 开发环境运行
`npm run dev`
### 生产环境构建
`npm run build`
## 自定义配置
### 主题配置

主题颜色、API和其他配置可以在 src/config 下文件中修改。


 ### 域名白名单配置
文件路径: `src/utils/baseConfig.js`

这个文件包含了授权域名的白名单列表：
```
// 授权的前端域名列表
export const AUTHORIZED_DOMAINS = [
  'localhost',
  '127.0.0.1',
  // 在此处添加您授权的其他域名
];

```

### 参考链接

1 [EZ THEME V2Board User 前端项目](https://github.com/EZTHEME/EZ_THEME)



