# 10.4 Nginx 配置

本节给出将 Nginx 作为 `madong-admin-go` 后端（默认约定端口 `8500`）反向代理的示例配置，重点覆盖 `/admin/`、`/install/`、`/upload/`、`/adminapi/` 与 SSE 流式接口所需的关闭缓冲和长连接超时设置。

## 路由与代理策略

| 路径 | 后端处理 | Nginx 注意事项 |
| --- | --- | --- |
| `/adminapi/*` | JSON API 与 SSE（`Timeout(0)`） | SSE 接口必须关闭缓冲；普通 JSON 接口可直接透传 |
| `/admin/*`、`/js/*`、`/css/*`、`/_app.config.js` | `shared.SPAHandler` / `AssetDirHandler` |  SPA 路由回落由后端 `index.html` 完成，无需在 Nginx 改写 URI |
| `/install/*` | `shared.SPAHandler`（安装向导 SPA） | 同上；安装 SSE 为 `GET /adminapi/install` |
| `/upload/*` | `uploadHandler`（含路径穿越与扩展名校验） | 直接代理给后端，不要绕过后端的安全校验直接暴露 `storage/app/public` |
| `/up` | 框架健康检查 | 供负载均衡与探针使用 |

> 注意：不要将 `backend/storage/app/public` 直接配置为 Nginx 静态 `root` 来替代 `/upload/`，否则会绕过 `backend/apps/admin/web.go` 中 `uploadHandler` 的 `SafeRelative` 与扩展名黑名单校验。

## 示例配置

以下为**参考示例**，请按实际域名、证书与目录替换：

```nginx
upstream madong_backend {
    server 127.0.0.1:8500;
    keepalive 32;
}

server {
    listen 80;
    server_name admin.example.com;

    client_max_body_size 50m;

    # 安装向导与后台 SPA：由后端 SPAHandler 负责文件与 index.html 回落
    location /admin/ {
        proxy_pass http://madong_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /install/ {
        proxy_pass http://madong_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 上传文件访问仍由后端 uploadHandler 校验
    location /upload/ {
        proxy_pass http://madong_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 根相对静态资源：/_app.config.js、/js/*、/css/*
    location ~ ^/(?:_app\.config\.js|js/|css/) {
        proxy_pass http://madong_backend;
        proxy_set_header Host $host;
    }

    # 健康检查
    location = /up {
        proxy_pass http://madong_backend;
        proxy_set_header Host $host;
    }

    # API 默认代理
    location /adminapi/ {
        proxy_pass http://madong_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_connect_timeout 60s;
        proxy_send_timeout 3600s;
        proxy_read_timeout 3600s;
        keepalive_timeout 3600s;
    }

    # SSE 流式接口：必须禁用缓冲，避免事件被攒到最后一起下发
    location ~ ^/adminapi/(?:install(?:/|$)|plugin/|terminal(?:/|$)) {
        proxy_pass http://madong_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        gzip off;
        proxy_connect_timeout 60s;
        proxy_send_timeout 3600s;
        proxy_read_timeout 3600s;
    }
}
```

## SSE 为什么必须关闭缓冲

`backend/core/foundation/sse/sse.go` 的 `Writer.Send` 每写一条 `id:` / `event:` / `data:` 帧都会调用 `http.Flusher.Flush()`；安装向导、插件安装与升级、Web 终端等长连接路由在 `backend/apps/install/routes.go`、`backend/apps/admin/routes.go` 中通过 `.Timeout(0)` 注册，避免框架取消长连接。

若 Nginx 保持默认的 `proxy_buffering on`，这些帧会被缓存在代理侧，浏览器侧表现为安装进度长时间不动、终端无输出或直到超时才一次性出现内容。对应配置项：

| 配置项 | 作用 |
| --- | --- |
| `proxy_buffering off` | 关闭响应缓冲，逐帧透传 SSE |
| `proxy_cache off` | 避免 SSE 响应被缓存 |
| `gzip off` | 避免压缩导致延迟输出 |
| `proxy_http_version 1.1` + `proxy_set_header Connection ""` | 配合 upstream `keepalive`，支持长连接复用 |
| `proxy_read_timeout` / `proxy_send_timeout` | 放宽长连接超时（示例为 `3600s`），避免长时间迁移或终端会话被代理断开 |
| `keepalive_timeout` | 放宽客户端空闲连接超时 |

> 提示：若使用 HTTPS，还应在 443 server 块中配置证书与 `proxy_set_header X-Forwarded-Proto https`；`go.laravel.com` 的受信任代理设置需在 `bootstrap/app.go` 中声明，才能让 `r.IP()` 与生成的 URL 反映真实访问地址。

## 相关阅读

- [10.1 部署总览](index.md)
- [10.3 前端静态资源](frontend.md)
- [10.5 进程守护与定时任务](supervisor.md)
- [11.3 部署问题](../faq/deploy.md)
