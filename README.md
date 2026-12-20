# ztncui中文版，一个自部署ZeroTier控制器------2026年12月20日

### 一分钟部署自己的私有zerotier-planet服务


# 必要条件

- 具有公网ip的服务器
- 安装 docker
- 安装 docker-compose
- 防火墙开放TCP端口 3000/3180 和UDP端口 9993      `      3180端口为planet文件在线下载入口，如不对外提供。可防火墙禁用此端口。`
# 用法

```
git clone https://github.com/DaDiaoo/ztncui

cd ztncui
请修改docker-compose.yml内的IP地址为你自己的
docker-compose up -d

```

然后浏览器访问 `http://ip:3000` 打开web控制台界面。

浏览器访问 `http://ip:3180` 打开planet文件下载页面（亦可在项目根目录的`./data/ztncui/httpfs/`里获取）。


- 用户名:admin
- 密码:ztncui666


### 私有 zerotier-planet 的优势:
- 解除官方 25 的设备连接数限制
- 提升手机客户端连接的稳定性

# 搭建完了后这看客户端的使用方法[传送](https://github.com/DaDiaoo/ztncui/blob/main/%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95.md)

-
-
-
-
-
-
-
-
-


