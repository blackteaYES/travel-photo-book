# 实测：单张精选

2026-11-23 用 `travel-photo-book` 跑的一组单页用法：5 例、中英双语、15 张图（5 张原图 + 5 张英文书页 + 5 张中文书页）。

不串故事，一景一页。用来验证同一份旅行照片书提示词换到不同地理与光线条件下是否还站得住：城市天际线、宫殿、雪峰、草原、秋林各一例。

- 模型：`gpt-image-2.6-sunburst`
- 请求与实际尺寸：均为 `1152x1536`（3:4），未发生尺寸或端点回退
- 原图走 `/images/generations`，书页走 `/images/edits`
- 版式：5/5 通过

本目录只保留压缩后的 10 张书页（宽 720，JPEG），原图不随仓库分发。

<table>
  <tr>
    <td align="center"><img src="./001-cn.jpg" width="220"></td>
    <td align="center"><img src="./002-en.jpg" width="220"></td>
    <td align="center"><img src="./003-cn.jpg" width="220"></td>
  </tr>
  <tr>
    <td align="center"><sub>001 布达拉宫 · 中文</sub></td>
    <td align="center"><sub>002 维多利亚港 · EN</sub></td>
    <td align="center"><sub>003 冈仁波齐 · 中文</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./004-en.jpg" width="220"></td>
    <td align="center"><img src="./005-cn.jpg" width="220"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center"><sub>004 草原月升 · EN</sub></td>
    <td align="center"><sub>005 秋林河流 · 中文</sub></td>
    <td align="center"></td>
  </tr>
</table>

| 编号 | 场景 | 主色 | 邮票元素 | 中文标题 | 特点 | 英文书页 | 中文书页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 001 | 布达拉宫 | 暖红 | 层叠宫墙、金顶、远山 | 宫墙与晨光 | 建筑结构复杂，考验「不扭曲建筑」 | [001-en.jpg](./001-en.jpg) | [001-cn.jpg](./001-cn.jpg) |
| 002 | 维多利亚港 | 深青 | 弧形屋顶、天际线、天星小轮 | 海港亮灯时 | 夜景高反差，考验主色提取 | [002-en.jpg](./002-en.jpg) | [002-cn.jpg](./002-cn.jpg) |
| 003 | 冈仁波齐 | 暖棕 | 雪峰、岩层线条 | 风里的神山 | 极简主体，考验留白与邮票插画 | [003-en.jpg](./003-en.jpg) | [003-cn.jpg](./003-cn.jpg) |
| 004 | 草原月升 | 深蓝 | 月亮、云带、草原线 | 草原月升 | 低照度，考验暗部细节不糊 | [004-en.jpg](./004-en.jpg) | [004-cn.jpg](./004-cn.jpg) |
| 005 | 秋林河流 | 赭金 | 河流、树木、灌丛 | 金色河湾 | 高密度纹理，考验纸张质感 | [005-en.jpg](./005-en.jpg) | [005-cn.jpg](./005-cn.jpg) |

- [001-travelbook-cn.prompt.md](./001-travelbook-cn.prompt.md)：001 布达拉宫中文版的完整记录，可作为单页 prompt md 样例

## 质检结论

- 五例一次通过，说明结构约束比场景本身更重要：建筑、夜景、雪山、暗光草原、高纹理秋林都没有把书页结构带跑。
- 相对最容易出偏差的是 001 布达拉宫：宫堡细节被适度概括，但层叠关系和金顶位置保住了，没有出现扭曲。
- 中文版五例同样一次通过，标题与两行诗没有乱码或英文混排。

## 与多幕系列的关系

提示词、模型与尺寸策略和 [赛里木湖的一天](../sailimu/README.md) 完全一致，区别只在每例的【案例补充】。单页不建整组场景卡，只保留当页的 prompt 记录。
