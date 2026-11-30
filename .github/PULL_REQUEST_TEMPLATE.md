## 变更类型 / Submission Type
- [ ] 新插件上架 / New plugin
- [ ] 插件版本更新 / Version update
- [ ] 插件软撤回 / Soft withdrawal (`withdrawn.json`)

## 插件信息 / Plugin Info
- **Plugin ID**: `...`
- **Version**: `...`
- **Tier**: `L1` / `L4` / `L3` / `runtime`
- **Source Repository**: `https://github.com/...`
- **License**: `...`

## 自检清单 / Checklist
- [ ] 已在本地通过 `reims-go plugin doctor ./dir` 零硬拦截
- [ ] 已使用 `reims-go plugin pack ./dir` 打包并核对 `SHA-256`
- [ ] 不包含任何 Apple 专有文件、OSK、真实 SMBIOS 序列号或闭源固件
- [ ] （仅 L3 / `ui:script`）源码仓库公开且 Release 产物由公开 CI 工作流构建
