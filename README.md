# danbooru-tags-data-zh

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![最近更新](https://img.shields.io/static/v1?label=%E6%9C%80%E8%BF%91%E6%9B%B4%E6%96%B0&message=2026-12-26&color=blue)](https://github.com/amenorira/danbooru-tags-data-zh/commits/main/tags)

Danbooru 标签的中文翻译数据库，目前收录 100,771 条常用标签，译名以社区通用叫法为准，并随 Danbooru 热门新增与标签变动持续维护更新。

同一份数据同时发布在 [GitHub 仓库](https://github.com/amenorira/danbooru-tags-data-zh) 与 [HuggingFace 数据集](https://huggingface.co/datasets/ame-la/danbooru-tags-data-zh)，推送 GitHub 后由 Actions 自动同步。

## 覆盖范围

- 收录 Danbooru 常用标签（非画师图数 > 50、画师 > 100），定期补充热门新标签（全分类 > 200、非画师 > 100、元标签 > 50）并同步更名与分类调整
- 按 Danbooru 分类拆分收录：画师（artist）、作品/版权（copyright）、角色（character）、通用（general）、元标签（meta）
- 完整覆盖 [pixai-tagger-v1.0](https://huggingface.co/pixai-labs/pixai-tagger-v1.0) 的全部 30,877 个输出标签：未达收录阈值或已废弃者单独保留条目，Danbooru 已更名或合并的旧标签名则收进新主标签的 `aliases` 中，避免重复行同时保证打标结果全部可查
- 此外也补充了少量常用于打标的自定义标签（如 `three_quarter_view`），在 `notes` 中注明非 Danbooru 标签，`count` 填 0

当前收录情况：

| 分类 | 标签数 |
| --- | --- |
| 画师 artist | 24946 |
| 作品/版权 copyright | 8520 |
| 角色 character | 35742 |
| 通用 general | 30965 |
| 元标签 meta | 598 |
| **合计** | **100771** |

## 特点

相比早期一次性抓取、仅提供单一译名的词表，本项目会持续更新，并在以下方面做了补充：

- **附带中文说明（`notes`）**：为有据可查的标签附一句说明，标明作品、角色、画师或用法；查无可靠依据时留空，不写填充语
- **收录多来源别名（`aliases`）**：涵盖日文原名、英文名、社区昵称、旧译名，以及 Danbooru 已更名或合并的旧标签名
- **译名克制不硬翻**：以社区通用简体中文为准，没有通用中文名的标签（多见于画师）保留原名
- **持续维护更新**：定期跟进 Danbooru 热门新标签、更名合并、分类变更与社区反馈纠错

## 文件格式

标签按分类存放在 `tags/` 目录，均为 UTF-8（含 BOM）编码的 CSV 文件，表头统一：

```
tag,category,aliases,zh,count,notes
```

| 字段 | 说明 |
| --- | --- |
| `tag` | Danbooru 标签原名或自定义补充标签名（小写、下划线分隔） |
| `category` | 标签分类：0 通用 / 1 画师 / 3 作品 / 4 角色 / 5 元标签 |
| `aliases` | 常用别名与历史旧标签名，以 `\|` 分隔 |
| `zh` | 简体中文译名；没有通用译名的（多见于画师）保留原名 |
| `count` | 该标签录入或最近一次同步时的 Danbooru 图片数量（不实时更新）；自定义补充标签填 0 |
| `notes` | 一句话说明该标签指什么；查无可靠信息时留空 |

使用与检索提示：

- **建议同时索引 `tag` 与 `aliases`**：由于已更名或合并的旧标签（含部分打标器旧名）收在对应新主标签的 `aliases` 中，检索或翻译打标输出时建议对 `tag`、`zh` 和各个别名做一致的归一化匹配（如 Unicode NFKC 与大小写折叠）
- **以 `tag` 作为唯一标识**：不同作者可能使用相同的名字或别名，`zh` 与 `aliases` 不保证唯一，请勿仅凭名称重合合并条目；社团标签与成员个人标签也分别独立保留
- **别名去重规范**：同一条记录内的 `aliases` 已按大小写与全半角折叠去重，保留一种原始写法，且不重复收录与该条 `tag` 相同的值

## 目录

- `tags/artist.csv` — 画师标签
- `tags/copyright.csv` — 作品/版权标签
- `tags/character.csv` — 角色标签
- `tags/general.csv` — 通用标签
- `tags/meta.csv` — 元标签

## 反馈

如发现译名或注释有误、需要补充新标签或反馈其他问题，欢迎[提 issue](https://github.com/amenorira/danbooru-tags-data-zh/issues)。

## 许可

本项目采用 MIT + NO CLAUDE License（MITNC-1.0）发布，详见 [LICENSE](LICENSE)。

## 说明

数据根据 Danbooru 公开的标签信息整理，仅供社区交流与学习使用。
