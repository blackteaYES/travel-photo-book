# 实测：岳阳楼的一天

2026-11-23 用 `travel-photo-book` v0.3.0 在宿主的 `gpt-image-2` 上跑的一组：6 幕、仅中文、12 张图（6 张原图 + 6 张书页）。

- 模型：`gpt-image-2.6-sunburst`
- 请求 `1152x1536`，网关实际输出 `1086x1448`，比例仍为 3:4
- 原图走 `/images/generations`，书页走 `/images/edits`
- 版式：6/6 通过

本目录只保留压缩后的书页（宽 720，JPEG），原图不随仓库分发。

<table>
  <tr>
    <td align="center"><img src="./01.jpg" width="220"></td>
    <td align="center"><img src="./02.jpg" width="220"></td>
    <td align="center"><img src="./03.jpg" width="220"></td>
  </tr>
  <tr>
    <td align="center"><sub>01 湖雾楼影</sub></td>
    <td align="center"><sub>02 琉璃晨光</sub></td>
    <td align="center"><sub>03 登楼望湖</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./04.jpg" width="220"></td>
    <td align="center"><img src="./05.jpg" width="220"></td>
    <td align="center"><img src="./06.jpg" width="220"></td>
  </tr>
  <tr>
    <td align="center"><sub>04 檐下正午</sub></td>
    <td align="center"><sub>05 湖上风来</sub></td>
    <td align="center"><sub>06 灯起巴陵</sub></td>
  </tr>
</table>

| 幕 | 时间 | 场景 | 主色 | 标题 | 文件 |
| --- | --- | --- | --- | --- | --- |
| 01 | 06:05 | 湖雾楼影 | 雾蓝灰 | 雾里名楼 | [01.jpg](./01.jpg) |
| 02 | 07:25 | 琉璃晨光 | 琉璃金 | 瓦上晨光 | [02.jpg](./02.jpg) |
| 03 | 09:40 | 登楼望湖 | 洞庭青 | 楼上望湖 | [03.jpg](./03.jpg) |
| 04 | 12:20 | 檐下正午 | 朱红 | 檐下正午 | [04.jpg](./04.jpg) |
| 05 | 16:35 | 湖上风来 | 芦苇黄 | 湖上风来 | [05.jpg](./05.jpg) |
| 06 | 18:45 | 灯起巴陵 | 暮紫 | 灯起巴陵 | [06.jpg](./06.jpg) |

- [scenes.yaml](./scenes.yaml)：本组的场景卡
- [01-travelbook-cn.prompt.md](./01-travelbook-cn.prompt.md)：01 幕的书页记录，可作为 prompt md 的完整样例

## 已知偏差

这组不是「全部一次通过」。版式全过，内容有三处偏差：

1. **跨幕楼体不一致。** 02 是三重檐、檐下大匾额；06 更瘦高、顶部塔尖、城墙基座、红灯笼；01 又是逆光剪影。场景卡写了「同一座楼」，画面没有落实。
2. **02 原图真实感不足。** 饱和度高、HDR 与图库感明显，檐下出现「岳阳楼」匾额文字，不满足原图阶段「无文字、手机随手拍」的要求。
3. **05 时间与光对不上。** 写的是 16:35，出图太阳偏低，接近日落。

保留这组的价值在于：它说明版式能靠提示词锁死，地标身份与真实感不能。重跑时应先用同一张原图裁不同区域，或明确接受它是「印象」而非「纪实」。
