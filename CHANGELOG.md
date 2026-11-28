# Changelog

本项目的所有重要变更都记录在这里。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [0.3.1] - 2026-11-28

补丁版本。不改变技能流程与提示词，只补齐实测示例、修正实测口径。

### Added

- `examples/sailimu/`：赛里木湖 6 幕中英双语实测，12 张压缩书页、完整 `scenes.yaml`、01 幕中文版记录。
- `examples/singles/`：单张精选 5 例中英双语实测，10 张压缩书页、001 例中文版记录。
- `examples/yueyanglou/README.md`：岳阳楼实测说明独立成页；`examples/README.md` 改为三套实测索引。
- 安装新增「让 AI 自己装」：一句话指令 + 完整可复制 prompt，含 skills 目录检测、克隆/下载、校验与安全边界。

### Changed

- 修正实测口径：原「赛里木湖 11 组 33 张」拆为赛里木湖 6 组与单张精选 5 组；README、SKILL 与示例说明按系列分别记录。
- 根 README 改为图片优先：顶部三张代表作，三套实测各配完整图墙；示例索引与三个系列页同步加图墙。
- Release 包改为带 `travel-photo-book/` 顶层目录，`examples/` 的 28 张压缩书页随包分发。

## [0.3.0] - 2026-11-23

首个公开版本（First public release）。内部迭代到 0.3.0，本次是第一次对外发布。

### Added

- Agent Skill 入口 `SKILL.md`：四阶段流程、版式硬约束、文案规格、回退规则与九项质检门。
- 七份 references：结构层提取、场景卡规范、失败模式、英文提示词、中文提示词、对话式建卡、原图提示词。
- 两份 templates：场景卡 YAML、单张图 prompt 记录。
- 三种用法：直接生成一页、一张照片做一页、多幕故事。
- 对话式建卡：用户不写 YAML，Agent 起草、表格确认、确认后落盘。
- 中英双语支持：中文默认，英文可选；标题与诗句有字数约束。
- 岳阳楼 6 幕实测示例：6 张压缩书页、`scenes.yaml`、一份完整中文版 prompt 记录。
- 可追溯记录：每张图记录模型、尺寸、调用方式、尝试次数与质检结论。

### Changed

- 实测表述只保留可核对内容，不宣称未验证的通过率。

### Known issues

- **跨幕地标一致性不保证**：同一座楼、同一道山脊在不同幕可能变化；只能靠原图约束，提示词锁不住身份。
- **原图真实性可能失守**：可能出现 HDR、图库感、匾额文字，或时间与光线对不上。
- **生图 skill 必须支持参考图**：纯文生图会把书页照片变成虚构场景，直接判失败。
- **测试集未随仓库分发**：赛里木湖 6 组与单张精选 5 组共 11 组 33 张未包含在仓库或 Release 中；岳阳楼示例只保留压缩书页和一份记录。
- **示例书底留白偏小**：书宽约 89—91%，提示词写约 86%；属于可接受偏差，正式使用时按质检门复核。

### Notes

- 许可：MIT。`references/04-提示词-英文版.md` 与 `references/05-提示词-中文版.md` 的版式提示词原文版权归原作者；商用前请自行确认授权。
- 安装后保留 `SKILL.md`、`references/`、`templates/` 即可；`examples/` 可选。

[0.3.0]: https://github.com/blackteaYES/travel-photo-book/releases/tag/v0.3.0
[0.3.1]: https://github.com/blackteaYES/travel-photo-book/releases/tag/v0.3.1
