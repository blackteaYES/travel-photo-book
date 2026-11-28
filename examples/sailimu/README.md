# 实测：赛里木湖的一天

2026-11-23 用 `travel-photo-book` 跑的一组多幕故事：6 幕、中英双语、18 张图（6 张原图 + 6 张英文书页 + 6 张中文书页）。

选赛里木湖的原因是它一天里的光色跨度大——雾、金、绿、灰、紫、蓝，六幕的主色天然不重复，适合检验「从原照提取主导色」是否真的跟着原图走。

- 模型：`gpt-image-2.6-sunburst`
- 请求与实际尺寸：均为 `1152x1536`（3:4），未发生尺寸或端点回退
- 原图走 `/images/generations`，书页走 `/images/edits`，参考图均被接受
- 版式：6/6 通过；05 幕左页取到紫色而非脚本写的「紫金」，按「提取一种主导色」判合格

本目录只保留压缩后的 12 张书页（宽 720，JPEG），原图不随仓库分发。

<table>
  <tr>
    <td align="center"><img src="./01-cn.jpg" width="220"></td>
    <td align="center"><img src="./02-en.jpg" width="220"></td>
    <td align="center"><img src="./03-cn.jpg" width="220"></td>
  </tr>
  <tr>
    <td align="center"><sub>01 破晓湖雾 · 中文</sub></td>
    <td align="center"><sub>02 日出金湖 · EN</sub></td>
    <td align="center"><sub>03 环湖野花 · 中文</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./04-en.jpg" width="220"></td>
    <td align="center"><img src="./05-cn.jpg" width="220"></td>
    <td align="center"><img src="./06-en.jpg" width="220"></td>
  </tr>
  <tr>
    <td align="center"><sub>04 果子沟弯桥 · EN</sub></td>
    <td align="center"><sub>05 黄昏雪山 · 中文</sub></td>
    <td align="center"><sub>06 星夜毡房 · EN</sub></td>
  </tr>
</table>

| 幕 | 时间 | 场景 | 主色 | 英文标题 | 中文标题 | 英文书页 | 中文书页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | 06:10 | 破晓湖雾 | 雾蓝灰 | FIRST LIGHT ON WATER | 雾醒之前 | [01-en.jpg](./01-en.jpg) | [01-cn.jpg](./01-cn.jpg) |
| 02 | 07:40 | 日出金湖 | 金橙 | GOLDEN LAKE AT DAWN | 日出金湖 | [02-en.jpg](./02-en.jpg) | [02-cn.jpg](./02-cn.jpg) |
| 03 | 10:30 | 环湖野花 | 草绿 | WILD ROAD BY THE LAKE | 湖岸花路 | [03-en.jpg](./03-en.jpg) | [03-cn.jpg](./03-cn.jpg) |
| 04 | 14:00 | 果子沟弯桥 | 灰绿 | THE BRIDGE THROUGH VALLEY | 山谷弯桥 | [04-en.jpg](./04-en.jpg) | [04-cn.jpg](./04-cn.jpg) |
| 05 | 18:50 | 黄昏雪山 | 紫金 | LAST LIGHT ON SNOW | 雪峰余晖 | [05-en.jpg](./05-en.jpg) | [05-cn.jpg](./05-cn.jpg) |
| 06 | 21:30 | 星夜毡房 | 深蓝 | STARS OVER THE YURT | 湖上星河 | [06-en.jpg](./06-en.jpg) | [06-cn.jpg](./06-cn.jpg) |

- [scenes.yaml](./scenes.yaml)：本组的完整场景卡，含六幕文案、邮票元素与原图提示词
- [01-travelbook-cn.prompt.md](./01-travelbook-cn.prompt.md)：01 幕中文版的完整记录，可作为 prompt md 样例

## 质检结论

- 六幕英文版与中文版均一次通过，3:4 在网关上未被拒，`/images/edits` 正常接受参考图。
- 最稳定的是 02 日出与 06 星夜：高反差场景下书页结构与邮票插画都没有跑偏。
- 05 幕左页自动取到紫色，与脚本写的「紫金」有冷暖差；规则本身是「提取一种主导色」，判定合格。
- 中文版标题控制在 4 字，诗句两行、每行不超过 12 字，未出现乱码或英文混排。

## 连续性

- 六幕共享同一片湖与同一侧远山，山脊走向以 01 为基准。
- 毡房只在 02、06 出现，且是同一顶，位于湖的东南岸。
- 04 是唯一离开湖边的场景，但仍保留朝湖的山谷出口。
- 光色顺序固定为：冷 → 暖 → 亮 → 平 → 暖紫 → 深蓝。
