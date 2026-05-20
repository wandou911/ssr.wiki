# 🍎 一、Mac 环境准备（一次性）

## 1. 安装 Homebrew（如果没有）
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

配置环境变量 ~/.bash_profile
`eval "$(/opt/homebrew/bin/brew shellenv zsh)"`

## 2. 安装必须组件
`brew install php composer mysql redis node git`
## 3. 启动服务
```
brew services start mysql
brew services start redis
```
## 4. 检查版本
```
php -v
composer -v
node -v
mysql --version
redis-cli ping
```

Redis 返回 PONG 就 OK。

# 📦 二、下载项目
```
git clone https://github.com/cedar2025/Xboard.git
cd Xboard
```
# 📥 三、安装 PHP 依赖
`composer install`

如果报错，大概率是 PHP 扩展问题
1️⃣ composer install 报错

👉 PHP 版本不对（建议 8.1/8.2）
```
brew install php@8.2
brew link php@8.2 --force
```

# ⚙️ 四、配置环境文件
`cp .env.example .env`

修改 .env：
```
APP_URL=http://127.0.0.1:8000

DB_DATABASE=xboard
DB_USERNAME=root
DB_PASSWORD=
```
# 🧱 五、创建数据库

进入 MySQL：

`mysql -u root`

然后执行：
```
CREATE DATABASE xboard;
exit;
```
# 🔑 六、生成 key
`php artisan key:generate`
# 🧬 七、跑数据库迁移
`php artisan migrate`

如果有 seed：

`php artisan db:seed`

# 🚀 八、启动项目

`php artisan serve`

打开：

👉 http://127.0.0.1:8000