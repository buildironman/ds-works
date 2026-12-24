# DSHW

DSHW 发布仓库，仅提供发行物与发布信息：

- 签名的更新清单；
- 经过压缩/混淆/编译的发行包；
- 校验和；
- 发布说明；
- 公开的安装、验证和升级说明。

DSHW 源码仓库保持私有，本仓库不发布源码。

## 当前状态

尚无正式版本发布。发布后将在此处和 GitHub Releases 提供下载与验证信息。

## 验证

发布产物按版本附带 `SHA256SUMS`、`dshw-update-manifest.json` 与签名文件。正式发布前，README 会补充当前可信公钥和验证命令。

## 许可证

DSHW 自有发布内容采用 MIT License，见 [LICENSE](LICENSE)。

发行物安装或交互的 DSH 运行时与其他第三方 npm 组件保留各自许可证；详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
