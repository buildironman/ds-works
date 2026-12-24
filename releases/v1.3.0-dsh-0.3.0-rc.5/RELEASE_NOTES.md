# DSHW v1.3.0 发行说明

## 版本

- 完整版本：`v1.3.0-dsh-0.3.0-rc.5`
- DSHW：`v1.3.0`
- DSH 基线：`0.3.0-rc.5`

## 本版要点

### DSHW 品牌与自有界面

- 登录、强制改密、统一提示/错误页与 nginx 离线页整体重新设计为 DSHW 自有视觉，支持浅色/深色、中英文和移动端。
- 页面标题、favicon 占位、systemd 描述与账户插件的运行时标签统一为 DSHW；DSH 自身 Web UI 保持上游原样。
- nginx 关闭 `server_tokens`，并继续使用 DSHW 离线页兜底。
- 当前使用 DSHW 文字字标与临时 favicon；最终 logo 资产提供后将在后续版本替换。

### DSH 基线与版本规则

- DSH 基线升级到 `0.3.0-rc.5`，保留 DSHW 的 Provider 安全补丁。
- 版本比较以 DSHW 为主序、DSH 基线为次序；禁止 DSH 基线降级，DSHW 升级不要求 DSH 升级。

### 公开包与分发

- 公开发行包仅保留运行时文件，移除测试、夹具与开发文档。
- shell 使用自解码 gzip/base64 loader，JavaScript 使用 esbuild minify；不发布明文源码。
- 源码仓库保持私有；`dsh-works` 只发布签名清单、发行包、校验和与发布说明。

### 在线升级

- 默认更新源为公开 `dsh-works` 的稳定版清单，可在安装时用 `--update-manifest-url` 覆盖，传 `off` 禁用。
- schema 2 清单使用 Ed25519 签名（`keyId: dshw-release-2026-01`），下载前验证签名并以受签名的 SHA-256 校验发行包；自动下载与自动升级默认均关闭，由用户分别开启。
- 只提示稳定版；自动下载会把验证通过的包缓存在 `~/.dshw/update-cache/`，后续升级优先复用。
- v1.2.1 用户需手动下载并执行 v1.3.0 的 `install.sh` 一次；v1.3.0 起使用账户栏的在线升级。

### 研发与发布流程

- 私有仓库提供需求 Issue、PR 模板、CI 与本机 VM 门禁；测试全部在本机自托管 runner 执行。
- `release.yml` 由 `v*` tag 触发，构建、签名并通过 deploy key 发布到 `dsh-works`；公开仓库 workflow 只负责创建 Release 和上传资产。

## 验证

- 网关测试：93 通过 / 1 跳过；发行测试：93 通过 / 1 跳过；文档检查 39 个 Markdown 文件；安全测试通过。
- 本机 VM smoke + 真实浏览器门禁：6/6 通过（全新安装、重装、真实浏览器、正常重启、进程中断恢复、清理）。
- 完整 VM 门禁（含迁移、升级成功、坏哈希、nginx/服务/verify 失败回滚、无 sudo、卸载与浏览器）：15 通过 / 1 可选硬断电未运行。
- v1.2.1 手动升级路径：先安装 v1.2.1 并完成认证，再运行 v1.3.0 安装器；目标版本完整验收通过。
- 可选硬断电场景单独运行时为 15 通过 / 1 失败：硬断电后的升级恢复仍有已知产品限制，需后续实现可恢复事务日志与开机恢复。

## 下载与校验

发行资产位于 GitHub Release，包括 `dshw-<完整版本>.zip`、`dshw-update-manifest.json`、`.sig`、`SHA256SUMS` 与 `RELEASE_NOTES.md`。`SHA256SUMS` 可用 `sha256sum -c SHA256SUMS` 校验；清单签名可用公钥 `release-key.pub.pem` 通过 OpenSSL 离线验证（命令见仓库 README）。

## 许可证

DSHW 自有发布内容采用 MIT License。发行包中的 DSH 运行时与其他第三方 npm 依赖保留各自许可证与版权声明；详情见发行包内 `THIRD-PARTY-NOTICES.md`。
