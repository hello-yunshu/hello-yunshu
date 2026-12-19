# Release 文案审计与整改记录（2026-12-20）

本记录对应 2026-12-20 对产品矩阵最新 Release 的只读审计及后续统一整改，标准见 [Release 文案与发布前检查标准](release-notes-standard.md)。

## 冻结 / 延后项

- **Xray_bash_onekey v3.3.6（Bash 已冻结，不改 Release/tag）**：Release manifest `candidateCommit` 与 Release target 为 `0fa7052`，但 tag `v3.3.6` 实际指向 `fc0db5a`；两者无共同祖先，`0fa7052` 不在当前 main 历史中。留待冻结解除后处理，当前只记录，不修改 tag、资产或正文。
- **Xray_bash_onekey_api api-2026.11.01.41309222045（不改 Release/tag）**：Release 正文与 `compatibility.json` 引用 `b4fb29d`，tag 实际指向 `a45d509`（同 tree、无共同祖先）；Release 内 `xray_shell_versions.json` 的 `shell_online_version` 仍为 `3.2.11`，而当前 main 与最新 Xray Release 已为 `3.3.6`。该 Release 仅作为历史合格快照保留，后续由 API 发布流程处理。
- **rill-xray-agent v0.9.0（不并发修改）**：Release 标为 Stable，但发布包内 `RELEASE_NOTES.md` 仍写 `0.9.0-rc.1` prerelease，`README.md` 仍写 0.1.0，qualification subject 的 bundle 与 0.9.0 资产不一致；当前仓库已进入 1.0.0 Zig。按约定等待 1.0.0 发布任务完成后再统一处理，本次不修改该仓库。

## 本次整改边界

- 文档改动通过 PR 提交；Release 正文只做事实修正或补充，不改 tag、不改二进制资产。
- 不触碰 luci-app-performance-manager、yun-openwrt-packages / Yun feed，以及 Xray_bash_onekey 的 Go 分支。
- Xray_bash_onekey_Nginx 当前 Release 的 `release-manifest.json` 仅删除失效的 Actions run 引用并同步 `SHA256SUMS`（元数据事实修正，不涉及二进制或 tag）；仓库生成模板同步修改，避免后续复发。
