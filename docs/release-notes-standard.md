# Release 文案与发布前检查标准

适用范围：`hello-yunshu` 组织下所有公开发布的仓库。  
版本：v1（2026-12-20）。

本文件统一 Release 正文的事实口径和发布前检查。正文中的每一项都必须能由 tag、Release 资产、CI/qualification 记录或仓库文档核实；不能核实的项写“未知”或删除，不猜测。

## 1. 基本原则

- **身份一致**：正文中的版本、tag、commit、manifest 的 commit 字段必须指向同一个不可变身份；已发布 tag 不重写历史。
- **范围诚实**：明确区分 Stable、Prerelease、Source candidate；0 资产 prerelease 不得标为 Stable。构建或容器资格不得写成真机、硬件或目标设备资格。
- **资产可校验**：列出资产名、平台/架构、SHA-256 或签名/索引；说明校验命令和未覆盖范围，不把部分覆盖写成全量覆盖。
- **证据可长期访问**：资格和构建证据优先使用 Release 附件、repo 内记录或长期地址；不要把会被自动清理的 Actions run 链接作为唯一证据。
- **发布后只做事实修正**：Release 正文可以补充说明或修正事实，但不得借此替换二进制资产、改变校验摘要或移动 tag；确需修正元数据时单独审阅并同步 `SHA256SUMS`，同时记录原因。
- **文档同步**：README、CHANGELOG、安装命令、下载链接和已知限制必须与本次 Release 同步；不能把过期的 README/CHANGELOG 留给用户自行猜测。

## 2. 统一 Release 正文模板

````markdown
# <产品名 / 仓库名> <版本>

- 版本：<version>
- Tag：<tag>
- Commit：<完整 commit SHA>
- 发布日期：<YYYY-MM-DD>（UTC；可附北京时间）
- 状态：<Stable / Prerelease / Source candidate（non-promotable）>
- 构建来源：<仓库> @ <commit>；<workflow run / build log / 构建时间>；<长期证据链接>

## 资产与校验范围

| 资产 | 平台 / 架构 | SHA-256 / 签名 | 说明 |
|---|---|---|---|
| `<asset>` | <平台/架构> | `<sha256>` / <签名或索引> | <用途> |

校验命令：

```bash
sha256sum -c SHA256SUMS
```

覆盖说明：<哪些资产被校验/签名覆盖；哪些未覆盖；是否提供统一 SHA256SUMS>。

## 安装 / 升级

- 适用系统 / 版本 / 架构：<...>
- 依赖：<...>
- 全新安装：

```bash
<命令>
```

- 升级 / 配置保留 / 旧包迁移：<命令与说明>

## Qualification / 门禁

- 证据：<run ID / 结论 / 日期 / 长期链接>
- 覆盖范围：<构建、包检查、容器、systemd、QEMU、设备等>
- 未覆盖范围：<真机、硬件、特定组合等>

## 已知限制

- <未验证或未实现的能力、外部阻塞、实验性开关、平台限制>

## 变更摘要

- <本次实际变更；可与 CHANGELOG 对应>
````

模板中的尖括号内容必须替换为事实值；发布前删除所有占位符和注释。没有某项时写“无”或说明不适用，不要保留空章节标题。

## 3. 发布前检查清单

### 身份与可追溯性

- [ ] Tag 实际指向的 commit 与 Release 正文、`release-manifest.json` / `qualification.json` 中的 commit、Release `target_commitish` 一致。
- [ ] Tag 和 commit 可从当前仓库历史或不可变 tag 验证；发布后未改写 tag、未重写已发布历史。
- [ ] manifest / qualification 中的 workflow run ID、仓库、路径、attempt 与正文一致；引用的 Actions run 或长期证据链接可访问。
- [ ] 正文版本号、tag 名、日期与 Release 页面一致，无过期日期或错误仓库名。

### 资产与校验

- [ ] 资产名、平台、架构、大小与正文表格一致；无多余、缺失或误命名的包。
- [ ] 对可下载资产核对实际 SHA-256 与 Release digest / `SHA256SUMS` / 签名索引；记录未整包下载而仅核对摘要的资产。
- [ ] `SHA256SUMS`（或签名索引）覆盖范围明确；明确列出未覆盖的元数据、SBOM、许可证、unsigned sidecar 等。
- [ ] 关键资产缺失时（`SHA256SUMS`、qualification、manifest、签名/attestation）在正文说明原因，而不是默认为完整。
- [ ] 0 资产 prerelease 已标为 prerelease，正文说明 non-promotable，且未当作稳定版。

### 安装 / 升级与文档同步

- [ ] 安装、升级命令逐条核对：包名、文件名、路径、`opkg`/`apk` 命令、所需依赖与当前资产匹配。
- [ ] 无已废弃包名、旧路径或已删除资产引用；旧包迁移/冲突卸载说明准确。
- [ ] README 与 README.en（如有）中的最新版链接、下载链接、包名、架构和安装命令已同步。
- [ ] CHANGELOG 已加入本次版本条目；Release 正文变更摘要与 CHANGELOG 不矛盾。
- [ ] 安装/升级命令和依赖在对应系统/包管理器上实际验证，或正文明确标注未验证范围。

### 声明与限制

- [ ] Stable、Prerelease、候选版标记准确；未把未验证、未实现、实验性或外部阻塞能力写成已完成。
- [ ] Qualification 覆盖范围（Docker/QEMU/构建/设备等）与正文一致；未把构建资格写成真机或硬件资格。
- [ ] 已知限制包含未验证平台、实验开关、签名/公证状态、硬件限制和外部依赖。
- [ ] 正文无模板残留、占位符、旧版本号、旧日期或错误仓库名；Markdown 渲染正常。

### 链接与发布后操作

- [ ] 正文中所有链接返回成功状态；download 链接与实际资产名一致。
- [ ] Release 正文修改只做事实修正或补充，不改二进制资产、不改 tag；如修正元数据，已同步校验文件并记录。
- [ ] 发布前检查记录（PR、CI 或人工核对）已留存；未核实项明确标为未知。
