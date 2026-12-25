# DSWorks v1.4.0 发行说明

## 版本

- 完整版本：`v1.4.0-dsh-0.3.0-rc.5`
- DSWorks：`v1.4.0`
- DSH 基线：`0.3.0-rc.5`（不升级）

## 本版要点

### 品牌统一为 DSWorks

- 对外品牌、页面标题、登录/改密/提示/错误页、nginx 离线页、systemd 描述与账户插件统一为 **DSWorks**。
- 登录/改密/提示/离线页与账户插件主标志使用透明底，深色主题通过 CSS 反色，修复黑夜模式出现暖瓷白方框边框的问题；favicon 与应用图标保持方形图标画布。
- 技术标识统一为 `dsworks-*` / `DSWORKS_*`：`dsworks-auth`、`dsworks-server`、`dsworks-auth-account`、`~/.dsworks`、`~/.dsworks-auth`、`dsworks-<版本>.zip` 与 `dsworks-update-manifest.json`。
- GitHub 私有仓库改为 `buildironman/DSWorks`，公开发布仓库改为 `buildironman/ds-works`。
- 设计资产元数据、横纵向标志说明、Web App 清单与文档统一为 DSWorks。

### 账户与 DSH 设置

- 账户插件改为 DSH 设置面板的卡片布局，新增“检查更新”按钮；自动下载/自动升级开关在有更新源时可用、无更新源时仍显示但禁用。
- DSH 通用设置隐藏“数据管理”分组（官方模型 Session Log 上传与 DeepSeek 会话导入入口），并将 `newFilePreview` 设为 `false`（关闭新版文件预览）；通用设置中的开关仍可见。

### 升级兼容

- v1.3.x 更新器仍能读取旧 `dshw-update-manifest.json` 并升级到 v1.4.0；兼容清单使用旧 `product: dshw` 与旧 keyId。
- 新清单使用 `product: dsworks` 与新 keyId `dsworks-release-2026-01`，新客户端同时信任旧公钥以兼容自定义源。
- 默认新清单在最新发布仍只有 v1.3.x 旧清单时（HTTP 404）自动回退到 `dshw-update-manifest.json`；自定义源和真实错误不回退。首个 v1.4.0 发布后新清单可用，不再回退。
- v1.3.x 安装升级后保留旧目录/单元/站点名的兼容布局，但运行新代码与新品牌；新安装使用全新 `dsworks` 布局。
- 失败时仍由既有更新器回滚到旧版本、旧配置与旧凭据。

### 研发工作流

- CI、VM Gate 与 Release 使用 `dsworks-local` / `dsworks-vm` 自托管 runner 标签。
- VM Gate 与 Release 增加脱敏证据 artifact 上传，保留测试报告、结果与脱敏后的运行证据，不上传口令、私钥、镜像、磁盘或浏览器存储。
- Release 同时发布新旧两份签名更新清单，并更新部署密钥、签名密钥与公开仓库发布目标。
- 仓库加入本机常驻开发预览：从 `main` 源码组装不 minify/混淆的开发包，合并后自动刷新；不是 required check 或发布门禁，发布前由项目负责人查看确认。
- 开发预览固定测试账号，并在每次部署时重置登录凭据，便于发布前持续查看。

## 验证

- 网关测试：99（98 通过 / 1 跳过）。
- 发行测试：103（102 通过 / 1 跳过）。
- 安全测试：33（32 通过 / 1 跳过）。
- 文档检查：45 个 Markdown。
- 发行构建：59 个文件（含 `checksums.txt`），zip 约 244 KB。
- PR #31 CI run 51755968397：Node 24.x 与 26.x 通过。
- main CI run 51756168308：Node 24.x 与 26.x 通过。
- 开发预览 run 51756168333：最终预览 commit `d445fd9` 刷新成功；固定 `review` 凭据、账户检查更新/自动更新、DSH 数据管理隐藏与 `newFilePreview=false` 已在真实预览验证。
- 完整 VM 门禁（`full`，真实浏览器，隔离 VM）：17 通过 / 1 未运行（可选硬断电关闭）；覆盖 fresh、重装、正常重启、真实浏览器、进程异常、迁移、升级成功/失败回滚、旧 v1.3.0 更新器、无 sudo、卸载与清理；秘密扫描通过，发行包 SHA-256 `918f3766c14de1b14666f8786b0f7b5e276be3e4f1f201f19b7e367a4c648875`。

## 下载与校验

发行资产位于 `ds-works` GitHub Release，包括 `dsworks-<完整版本>.zip`、`dsworks-update-manifest.json`、旧 `dshw-update-manifest.json`、对应 `.sig`、`SHA256SUMS` 与 `RELEASE_NOTES.md`。新清单使用公钥 `release-key.pub.pem`；旧兼容清单使用公钥 `release-key-legacy.pub.pem`。

## 许可证

DSWorks 自有发布内容采用 MIT License。发行包中的 DSH 运行时与其他第三方 npm 依赖保留各自许可证与版权声明；详情见发行包内 `THIRD-PARTY-NOTICES.md`。
