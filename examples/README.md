# 实测示例

三套实测，共 17 组、45 张图，覆盖多幕故事与单页两种用法，以及中英双语、中文单语两种语言模式。仓库只保留压缩后的书页（宽 720，JPEG），原图不随仓库分发。

示例书页均由提示词生成，不含第三方图库素材；随仓库以 MIT 分发。

<table>
  <tr>
    <td align="center"><a href="./sailimu/README.md"><img src="./sailimu/02-cn.jpg" width="220"></a></td>
    <td align="center"><a href="./singles/README.md"><img src="./singles/001-cn.jpg" width="220"></a></td>
    <td align="center"><a href="./yueyanglou/README.md"><img src="./yueyanglou/06.jpg" width="220"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>赛里木湖 · 6 幕中英双语</sub></td>
    <td align="center"><sub>单张精选 · 5 例中英双语</sub></td>
    <td align="center"><sub>岳阳楼 · 6 幕仅中文</sub></td>
  </tr>
</table>

| 系列 | 类型 | 规模 | 语言 | 书页 | 结论 |
| --- | --- | --- | --- | --- | --- |
| [赛里木湖的一天](./sailimu/README.md) | 多幕故事 | 6 幕 | 中英双语 | 12 | 全部通过 |
| [单张精选](./singles/README.md) | 独立单页 | 5 例 | 中英双语 | 10 | 全部通过 |
| [岳阳楼的一天](./yueyanglou/README.md) | 多幕故事 | 6 幕 | 仅中文 | 6 | 版式通过，含 3 处已知偏差 |

## 三套各说明什么

- **赛里木湖的一天**：多幕故事的主样本。一天里六幕的光色跨度大，用来验证「从原照提取主导色」是否跟着原图走，也是中英双语并行的完整样例。
- **单张精选**：单页用法的主样本。建筑、城市夜景、极简雪峰、低照度草原、高密度秋林各一例，用来验证同一份版式提示词换场景后是否还站得住。
- **岳阳楼的一天**：含已知偏差的对照样本。版式 6/6 通过，但跨幕楼体一致性、02 原图真实感、05 时间与光有问题，用来标出提示词锁不住的边界。

## 文件与命名

- `sailimu/01-en.jpg`、`01-cn.jpg`：赛里木湖第 01 幕的英文版与中文版书页（对应成品槽位 `02-travelbook.png`、`03-travelbook-cn.png`）。
- `singles/001-en.jpg`、`001-cn.jpg`：单张精选第 001 例的英文版与中文版书页。
- `yueyanglou/01.jpg`：岳阳楼第 01 幕，仅中文，沿用早期命名。
- 两个多幕系列各附一份 `scenes.yaml`；每套另附一份完整 prompt 记录，展示字段与质检写法。

## 共同环境

- 模型：`gpt-image-2.6-sunburst`；原图走 `/images/generations`，书页走 `/images/edits`。
- 请求尺寸：统一 `1152x1536`（3:4）；岳阳楼实际输出 `1086x1448`，比例仍为 3:4。
- 赛里木湖与单张精选未发生尺寸或端点回退；除 05 幕左页取到紫色外，版式与文案全部通过。

## 怎么读这些例子

先看系列 README 的幕次表，再打开一两张书页对照九项质检门；需要复现时看同目录的 prompt 记录。记录里的本地绝对路径已替换为占位符，模型名、尺寸、耗时与尝试次数保留原样。
