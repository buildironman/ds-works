# DSHW

DSHW 自托管工作台的公开发布仓库。这里只提供发行物与发布信息：

- 签名的更新清单 `dshw-update-manifest.json` 与 `.sig`；
- 发行包 `dshw-<版本>.zip`；
- 校验和 `SHA256SUMS`；
- 发布说明 `RELEASE_NOTES.md`；
- 安装、验证和升级入口。

DSHW 源码仓库保持私有，本仓库不发布源码。

## 下载

正式版本发布在 [GitHub Releases](https://github.com/buildironman/dsh-works/releases)。每个 `v*` tag 对应 `releases/<tag>/` 中的一组资产；发行包内 `INSTALL.md` 是安装、验收与升级的权威说明。

当前 v1.3.0 起支持在账户栏检查稳定版更新、签名验证与自动升级开关。v1.2.1 用户需要手动升级一次到 v1.3.0。

## 验证签名

更新清单由 DSHW 发布密钥 `dshw-release-2026-01` 签名，公钥见 [release-key.pub.pem](release-key.pub.pem)。签名覆盖 `dshw-update-manifest.json` 的原始字节：

```sh
sha256sum -c SHA256SUMS
base64 -d dshw-update-manifest.json.sig > /tmp/dshw-manifest.sig
openssl pkeyutl -verify -pubin \
  -inkey release-key.pub.pem -rawin \
  -in dshw-update-manifest.json -sigfile /tmp/dshw-manifest.sig
```

预期输出 `Signature Verified Successfully`。网关在下载发行包前会验证签名清单；有效签名不能替代安装前的 `SHA256SUMS` 校验。

## 安装与升级

1. 下载对应版本的 zip 并解压。
2. 阅读解压目录中的 `INSTALL.md`，按其中的域名、证书与私钥参数执行 `install.sh`。
3. 永不改动 `dsh` 上游源码；发行包会安装锁定运行时并应用 DSHW 的 Provider 安全补丁。
4. 升级前确认 `SHA256SUMS` 与签名清单；失败会回滚当前版本与配置。

## 许可证

DSHW 自有发布内容采用 MIT License，见 [LICENSE](LICENSE)。

发行物安装或交互的 DSH 运行时与其他第三方 npm 组件保留各自许可证；详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
