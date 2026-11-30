# Signing Keys / 签名公钥目录

本目录保存由 `reims-go` 组织发布的 `ed25519` 公钥（用于验证插件包内的 `SHA256SUMS.sig`，对应客户端的 `official` 与 `verified` 信任徽章）。

- **严禁提交任何私钥**：私钥仅托管在受保护的维护者离线环境或组织 GitHub Actions Secrets 中。
- 公钥格式与主程序 `internal/plugin/keyring.go` 保持一致（32 字节 ed25519 公钥，hex 或 base64 编码）。
- 新增或轮换公钥时，同步更新 `Nwflower/Reims-Go` 中的 `builtinTrustedKeys`。
