# DSHW v1.3.1 发行说明

## 版本

- 完整版本：`v1.3.1-dsh-0.3.0-rc.5`
- DSHW：`v1.3.1`
- DSH 基线：`0.3.0-rc.5`（与 v1.3.0 相同，不升级）

## 本版要点

### 最终品牌资产接入

- DSHW 自有登录、强制改密、统一提示/错误页与 nginx 离线页换用最终「戴眼镜的夜枭与 W 形领口」主标志与 favicon。
- 页面配色采用品牌色板：午夜蓝 `#22346F`、天青 `#4BB4DE`、暖瓷白 `#FAF9F5`，浅色/深色主题与主题色同步更新。
- 账户插件图标替换为最终夜枭标识。
- 页面内联主标志与 data URI favicon，不依赖外部 CDN 或静态资源路由；nginx 离线页保持无 JavaScript 依赖。
- 网关页面 CSP 增加 `img-src data:`，其余外部资源限制不变。

### 兼容性

- 不升级 DSH 基线，不修改 DSH 自身 Web UI。
- 认证、会话、更新检查、签名校验、安装/升级与回滚协议不变。
- v1.3.0 用户可通过在线升级到 v1.3.1。

## 验证

- 网关测试：94 通过 / 1 跳过（93 通过）。
- 发行测试：95 通过 / 1 跳过（94 通过）。
- 文档检查：42 个 Markdown 文件。
- 安全检查：32 通过 / 1 跳过（31 通过），安全审计通过。
- 发行构建：57 个文件（含 `checksums.txt`），zip 约 236 KB。
- VM Gate（`test` 套件，真实浏览器）：workflow run 51623434196 成功（20m17s），覆盖全新安装、同包重装、正常重启、真实浏览器登录/改密/业务流程、进程中断恢复与清理。
- PR CI：run 51623538958 在 Node 24.x 与 26.x 上通过。

## 下载与校验

发行资产位于 GitHub Release，包括 `dshw-<完整版本>.zip`、`dshw-update-manifest.json`、`.sig`、`SHA256SUMS` 与 `RELEASE_NOTES.md`。`SHA256SUMS` 可用 `sha256sum -c SHA256SUMS` 校验；清单签名可用公钥 `release-key.pub.pem` 通过 OpenSSL 离线验证（命令见仓库 README）。

## 许可证

DSHW 自有发布内容采用 MIT License。发行包中的 DSH 运行时与其他第三方 npm 依赖保留各自许可证与版权声明；详情见发行包内 `THIRD-PARTY-NOTICES.md`。
