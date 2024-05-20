# 供应商切换快
导入导出快，一键部署所有配置
## VPS 部署
```
dockge - portainer
       - ttrss
       - miniflux
       - alist 挂载s3/r2
       - npm
       - https://github.com/anyproto/any-sync-dockercompose

       - xray 翻墙
       - tailscale
      (- 服务保活检测，推送企业微信之类的webhook)
      
idea远程开发 组件下载
```

https://github.com/moby/swarmkit

统一日志管理：Grafana Loki 和 Promtail
容器健康状态监控：
e.g.
```
volumes:
  - ./logs/nginx:/var/log/nginx
```
随便在某台机器某个目录映射一个（映射到某个外部硬盘比较好）日志，最好可以在前端低代码可直接看

密码管理 https://github.com/dani-garcia/vaultwarden
自建聊天 https://doc.voce.chat/zh-cn/