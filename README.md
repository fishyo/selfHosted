# selfHosted

自托管服务的 Docker Compose 配置集合，包含 FreshRSS、RSSHub 与 Vaultwarden。

## 目录结构

- `freshrss/`：FreshRSS 主服务、Mercury 解析服务及扩展目录（含 `xExtension-Readable-master`、`xExtension-WordHighlighter`、`xExtension-YouTube` 与 `TranslateDigest` 副本）。
- `rsshub/`：RSSHub（Chromium 镜像）与 Redis 缓存配置。
- `vaultwarden/`：Vaultwarden 服务配置与 `.env.example`。

## 使用方法

进入对应服务目录，按需复制 `.env.example` 为 `.env` 并填写强密码与版本变量，然后启动：

```bash
cd <service-dir>
docker compose config -q
docker compose up -d
```

说明：

- `freshrss/extensions/xExtension-Readable-master/compose.yml` 要求在同目录 `.env` 中显式设置 `MYSQL_ROOT_PASSWORD` 与 `MYSQL_PASSWORD`（参考 `.env.example`）。
- `freshrss/extensions/TranslateDigest/` 为独立仓库 `fishyo/xExtension-TranslateDigest` 的部署副本，见目录内 `UPSTREAM.md`。
