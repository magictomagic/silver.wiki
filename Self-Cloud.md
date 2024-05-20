## 面向自建
+ 照片截图等云备份 google -> foldsync pro + minio
+ 整机备份 swift backup + onedrive -> swift backup + minio

## 面向白嫖
+ 图床 cloudflare r2

## 难点
ipv6和ipv4就像两个孤岛
### 大文件存储
- 开启cloudflare代理支持ipv4但会524超时
- 关闭cloudflare代理不支持ipv6挂vpn(只支持ipv4)无法访问

> 方案尝试：
> 1. 可以通过ipv4备份，速度慢，需要中转服务器(墙内/外？)且消耗服务器流量。---- 内网穿透。
> 2. 只能通过ipv6备份，速度快，可能在一些网络环境下不支持。 ---- 专门搞个dns only二级域名用来不连vpn，只直连wifi(需要支持ipv6或就在大内网下)，同时另一个二级域名开小黄云代理。

方案1：墙内，alist挂载，可无vpn任意网络环境看违禁视频。
方案2: 直接alist在本地做一次webdav转换，android挂载后直接看违禁视频。