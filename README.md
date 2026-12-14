# 鼠须管 · 雾凇拼音

这份 macOS 配置基于 [雾凇拼音](https://github.com/iDvel/rime-ice)，使用随系统外观切换的 Tokyo Night 双主题。候选词横排，每页 9 个，支持中英文混输和开发术语。

**[换机恢复说明](换机恢复说明.md)** · [配置与快捷键](Docs/鼠须管-自定义配置与常用快捷键速查表.md) · [146 个开发快捷码](Docs/鼠须管-dev-快捷码速查表.md)

## 换机恢复

1. 在新 Mac 安装并启用鼠须管。下载 [2026-12-14 备份包](backups/Squirrel-Backup-2026-12-14.zip) 并解压，或直接使用仓库里的 [Rime](Rime/) 目录。
2. 切到 ABC 输入源，先备份新机已有的 `~/Library/Rime/`。将本仓库的 `Rime` 文件夹放到 `~/Library/` 下，确认能找到 `~/Library/Rime/squirrel.custom.yaml`。
3. 在鼠须管菜单选择「重新部署」，再按 F4 选择「雾凇拼音」。输入 `devsql` 和 `tuiliujianquan`，检查能否选出「SQL」与「推流鉴权」。

备份基于鼠须管 1.1.2、librime 1.16.0，附带雾凇方案、基础词库、Lua 和 OpenCC 文件。个人自动学习词库、设备信息、编译缓存以及鼠须管安装程序未纳入备份。

## 常用设置

| 文件 | 内容 |
| --- | --- |
| [default.custom.yaml](Rime/default.custom.yaml) | 每页 9 个候选词 |
| [squirrel.custom.yaml](Rime/squirrel.custom.yaml) | Tokyo Night Day / Night、横排、字号、圆角、21 条应用语言规则 |
| [rime_ice.custom.yaml](Rime/rime_ice.custom.yaml) | 分号和单引号选词、逗号和句号翻页、手误纠错及扩展词库挂载 |
| [custom_phrase.txt](Rime/custom_phrase.txt) | 固定短语 |
| [dev_zh.dict.yaml](Rime/dev_zh.dict.yaml) | [中文开发词条](Rime/cn_dicts/dev_zh.dict.yaml)的加载入口 |
| [dev_terms.txt](Rime/dev_terms.txt) | 英文、混合词和 dev 快捷码 |

## 校验备份

下载 ZIP 和[对应的 SHA-256 校验文件](backups/Squirrel-Backup-2026-12-14.zip.sha256) 到同一目录，在该目录运行以下命令。

```sh
shasum -a 256 -c Squirrel-Backup-2026-12-14.zip.sha256
```

解压后，可在包含 `SHA256SUMS` 的目录运行 `shasum -a 256 -c SHA256SUMS`，核对配置文件、速查表和恢复说明。

## 来源

[雾凇拼音原始说明](Rime/README.md) · [GPL-3.0 许可证](Rime/LICENSE)
