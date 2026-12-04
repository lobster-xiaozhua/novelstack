# novelstack —— 私人小说阅读站

单用户、默认对外屏蔽的私人小说站。正文以每书独立 DEK + AES-256-GCM 分块加密落盘；
服务端只索引元数据，正文全文检索在客户端本地完成。已历经十五个阶段的迭代，
逐阶段的完整设计说明见 **[历史归档](docs/HISTORY.md)**。

## 核心安全模型

- **信封加密**：KEK（只读 secret 文件，支持 v1/v2 轮换）包装每书随机 DEK；
  DEK 以 AES-256-GCM 分块加密正文（默认 1 MiB/块），每块独立 nonce，
  AAD 绑定 `bookID + chunkIndex`，任何篡改都会导致 GCM 校验失败。
- **分层搜索**：服务端只索引书名/作者/标签/简介/章节标题；正文全文检索放在
  客户端（FTS5 + BM25），查询词与明文不离开设备。
- **凭证隔离**：浏览器 session（scope=api）、设备令牌（`nsd_`）、Legado 网关
  令牌三套凭证相互独立，撤销互不影响；数据库只存 token 的 SHA-256。
- **按需解密**：`/plain` 用章节的字节偏移只解密目标 chunk（通常是几十 KB），
  不再为取一章而解密整本书；旧数据（无字节偏移）自动回退到整本解密切片。
- **可恢复性**：加密备份包 + 一键恢复演练 + KEK 版本轮换，"能恢复才算备份"。

## 架构

```
浏览器/客户端 ──TLS──▶ Caddy(127.0.0.1:8443) ──▶ app (Go, distroless, :8080)
                                                   ├─ /api/*        书籍/章节/TTS/同步
                                                   ├─ /admin/*      只读运营控制台
                                                   ├─ /gateway/legado/*  书源网关（双层认证）
                                                   └─ /api/search/metadata ─▶ Meilisearch（仅元数据）
  客户端：Legado 书源 / KMP App / Web 阅读器 / CLI（参考实现 clientcore）
```

三个容器（app / caddy / meilisearch）在 `internal: true` 的 Docker 网络中，
仅 Caddy 的 8443 映射到本机回环；app 不直接暴露端口。TTS 引擎走独立的出网网段。

## 客户端

- **Web 阅读器**：用户端 `/` 与管理端 `/admin` 分离；Web Crypto 解密 + SW/IndexedDB 离线读。
- **Android（KMP + Compose）**：设备令牌配对、增量同步、SQLCipher + FTS5 离线库、
  设备内解密朗读、后台播放与通知栏、局域网发现与配对。
- **Legado 书源网关**：用一次性配对换取网关会话 + 书源令牌双层认证。
- **CLI（`cmd/novelclient`）**：`sync / search / cat / local`，含本地加密索引参考实现。

## 快速开始

```bash
cp .env.example .env
# 编辑 .env：设置 ADMIN_INITIAL_PASSWORD（≥8 字符）、MEILI_MASTER_KEY（≥16 字节随机串）

make kek                       # 生成 secrets/kek.v1（当前）与 kek.v2（轮换预生成）
sudo chown 65532:65532 secrets/kek.v1 secrets/kek.v2 && sudo chown -R 65532:65532 data
openssl rand -base64 24 > secrets/backup.pass && chmod 600 secrets/backup.pass
mkdir -p imports               # 批量导入目录（compose 只读挂载）

go vet ./... && go test ./...  # 单元 + 集成测试
make up                        # 访问 https://localhost:8443，控制台 /admin
```

导入 Legado 书源：

```bash
BASE=https://localhost:8443 USER=admin PASS='<口令>' bash scripts/legado-setup.sh
# 产物 deploy/legado-book-source.local.json（含凭证，已 gitignore）
# 在 Legado：书源管理 → 本地导入 → 选择该 JSON
```

> Caddy 默认只绑定 `127.0.0.1:8443`。手机访问需自建隧道（SSH/Tailscale），
> 或自行把端口映射到局域网地址——后者会扩大暴露面，不作为默认建议。

## 配置

全部配置来自环境变量，完整清单与默认值见 [.env.example](.env.example)。关键项：

| 变量 | 默认 | 说明 |
|---|---|---|
| `ADMIN_INITIAL_PASSWORD` | 空 | 首次启动创建唯一管理员；为空且 users 表为空时拒绝启动 |
| `KEK_PATH` / `KEK_VERSION` | `/run/secrets/kek_v1` / `1` | 当前 KEK 文件与版本；轮换用 `KEK_OLD_PATHS` |
| `COOKIE_SECURE` | `true` | 生产必须 true；本地 HTTP 调试才设 false |
| `SESSION_TTL_HOURS` | `24` | 浏览器会话有效期 |
| `MEILI_MASTER_KEY` / `_FILE` | 空 | 设置 `MEILI_URL` 时二选一；为空则元数据搜索降级为 SQLite LIKE |
| `MAX_UPLOAD_MB` | `20` | 单本明文上传上限 |
| `CHUNK_SIZE` | `1MiB` | 密文分块大小（64 KiB ~ 16 MiB） |
| `AUTO_BACKUP` / `BACKUP_RETAIN_DAYS` | `true` / `7` | 每日自动备份与保留天数 |
| `BACKUP_PASSPHRASE_FILE` | 空 | 备份口令文件（≥12 字符），仅内存使用 |

## 常用运维

```bash
# 端到端演示（无需 Docker）
make demo-search && make demo-tts && make demo-lifecycle

# 导入 / 备份 / 恢复演练 / KEK 轮换（子命令详见 --help）
go run . import --dir ./imports
go run . backup create
go run . restore-drill --name <备份包名>
go run . kek rotate

# 重新解析章节目录（解析规则升级后，密文不动）
# 管理端书籍页面或 POST /api/books/{id}/reparse
```

## 测试

```bash
go vet ./... && go test ./...
# 关键：章节流式扫描与整文本切分一致性、按块解密正确性、
# 分层搜索（正文不入服务端索引）、网关双层认证、备份/恢复演练/轮换
```

CI（`.github/workflows/ci.yml`）在 push 到 `main` 与所有 PR 上运行
`go vet` / `go test -race -short` / `gofmt` / Android 单测 / Docker 构建。

## 主要已知限制

- 未缓存章节无法全文搜索；客户端索引不跨设备同步。
- `/plain` 按块解密依赖章节字节偏移；升级前的旧书首次读取会走整本解密的兼容路径，
  reparse 或重传后补齐偏移。
- Web 端"离线"仅限本次会话已解密过的章节；关标签页后 DEK 失效，需联网重新换取。
- 前台同步为轮询（5 分钟），非实时长连接；这是"去掉 WebSocket"的刻意取舍。
- Android 动效未做真机验收（沙箱无模拟器），仅验证编译与单测通过。
- 更多逐阶段的已知限制见 [历史归档](docs/HISTORY.md) 各阶段末尾。

## 许可与定位

本项目是单用户私人站点，默认不对公网开放。安全边界的设计取舍、威胁模型与
逐阶段验收记录完整保存在 [docs/HISTORY.md](docs/HISTORY.md)。
