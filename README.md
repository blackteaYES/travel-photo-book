# travel-photo-book

把一个景点的一天，排成一组可以收藏的旅行照片书页：上半幅是宽幅旅行摄影，下半幅是一本完全打开的精装书，左页是单一主色和一张小照片，右页是标题、一枚邮票和两行诗。

这是一个可安装的 Agent Skill，不是模型，也不带额度。它负责结构分析、场景卡、提示词与质检，出图交给宿主已有的生图能力。

一套版式，三种用法。下面三套都是实测输出，不是示意图。

<table>
  <tr>
    <td align="center"><img src="./examples/sailimu/02-cn.jpg" width="255"></td>
    <td align="center"><img src="./examples/singles/001-cn.jpg" width="255"></td>
    <td align="center"><img src="./examples/yueyanglou/06.jpg" width="255"></td>
  </tr>
  <tr>
    <td align="center"><sub>赛里木湖 · 日出金湖</sub></td>
    <td align="center"><sub>单张精选 · 布达拉宫</sub></td>
    <td align="center"><sub>岳阳楼 · 灯起巴陵</sub></td>
  </tr>
</table>

## 三套实测

### 赛里木湖的一天 · 6 幕中英双语 · 12 张书页

同一个湖，从 06:10 的雾到 21:30 的银河。六幕主色依次是雾蓝灰、金橙、草绿、灰绿、紫金、深蓝；同一片湖、同一侧山脊贯穿全组。中英双语各一版，下图交替展示两种语言，版式不变。

**看点**：主色是否跟着时间走，中英双语是否只换右页文字。

<table>
  <tr>
    <td align="center"><img src="./examples/sailimu/01-cn.jpg" width="240"></td>
    <td align="center"><img src="./examples/sailimu/02-en.jpg" width="240"></td>
    <td align="center"><img src="./examples/sailimu/03-cn.jpg" width="240"></td>
  </tr>
  <tr>
    <td align="center"><sub>01 破晓湖雾 · 中文</sub></td>
    <td align="center"><sub>02 日出金湖 · EN</sub></td>
    <td align="center"><sub>03 环湖野花 · 中文</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./examples/sailimu/04-en.jpg" width="240"></td>
    <td align="center"><img src="./examples/sailimu/05-cn.jpg" width="240"></td>
    <td align="center"><img src="./examples/sailimu/06-en.jpg" width="240"></td>
  </tr>
  <tr>
    <td align="center"><sub>04 果子沟弯桥 · EN</sub></td>
    <td align="center"><sub>05 黄昏雪山 · 中文</sub></td>
    <td align="center"><sub>06 星夜毡房 · EN</sub></td>
  </tr>
</table>

05 幕左页实际取到紫色，与脚本写的「紫金」有冷暖差，按「提取一种主导色」判合格。

[系列说明、场景卡与 prompt 记录 →](./examples/sailimu/README.md)

### 单张精选 · 5 例中英双语 · 10 张书页

不串故事，一景一页。布达拉宫、维多利亚港、冈仁波齐、草原月升、秋林河流各一例，用来验证同一份版式提示词换场景后是否还站得住：建筑没有扭曲，夜景主色与暗部细节都保住了。

**看点**：建筑不变形、夜景主色不跑、暗部不糊、高纹理纸感还在。

<table>
  <tr>
    <td align="center"><img src="./examples/singles/001-cn.jpg" width="240"></td>
    <td align="center"><img src="./examples/singles/002-en.jpg" width="240"></td>
    <td align="center"><img src="./examples/singles/003-cn.jpg" width="240"></td>
  </tr>
  <tr>
    <td align="center"><sub>001 布达拉宫 · 中文</sub></td>
    <td align="center"><sub>002 维多利亚港 · EN</sub></td>
    <td align="center"><sub>003 冈仁波齐 · 中文</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./examples/singles/004-en.jpg" width="240"></td>
    <td align="center"><img src="./examples/singles/005-cn.jpg" width="240"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center"><sub>004 草原月升 · EN</sub></td>
    <td align="center"><sub>005 秋林河流 · 中文</sub></td>
    <td align="center"></td>
  </tr>
</table>

[系列说明与 prompt 记录 →](./examples/singles/README.md)

### 岳阳楼的一天 · 6 幕仅中文 · 6 张书页

版式 6/6 通过，但这组不是「全部一次通过」。看点：同一座楼在六幕里是否还是同一座楼。保留这组，是为了标出提示词锁不住的边界：

- **跨幕楼体不一致**：02 是三重檐，06 更瘦高、顶部塔尖，01 又是逆光剪影，不是同一座楼。
- **02 原图真实感不足**：饱和度高、HDR 与图库感明显，檐下出现「岳阳楼」匾额文字。
- **05 时间与光对不上**：写的是 16:35，出图太阳偏低，接近日落。

<table>
  <tr>
    <td align="center"><img src="./examples/yueyanglou/01.jpg" width="240"></td>
    <td align="center"><img src="./examples/yueyanglou/02.jpg" width="240"></td>
    <td align="center"><img src="./examples/yueyanglou/03.jpg" width="240"></td>
  </tr>
  <tr>
    <td align="center"><sub>01 湖雾楼影</sub></td>
    <td align="center"><sub>02 琉璃晨光</sub></td>
    <td align="center"><sub>03 登楼望湖</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./examples/yueyanglou/04.jpg" width="240"></td>
    <td align="center"><img src="./examples/yueyanglou/05.jpg" width="240"></td>
    <td align="center"><img src="./examples/yueyanglou/06.jpg" width="240"></td>
  </tr>
  <tr>
    <td align="center"><sub>04 檐下正午</sub></td>
    <td align="center"><sub>05 湖上风来</sub></td>
    <td align="center"><sub>06 灯起巴陵</sub></td>
  </tr>
</table>

结论：版式能靠提示词锁死，地标身份与真实感必须人工把关。[完整记录与已知偏差 →](./examples/yueyanglou/README.md)

> 三套共 17 组、45 张图，均在 `gpt-image-2.6-sunburst` 上完成；赛里木湖与单张精选为 `1152x1536`，岳阳楼实际输出 `1086x1448`，比例均为 3:4。仓库只保留 720×960 压缩书页，原图不随仓库分发。

## 能做什么

| 能做 | 说明 |
| --- | --- |
| 直接生成 | 没有照片，给一句话场景，从原图到书页一次出 |
| 单页精选 | 一张原图做一页，适合单张好照片 |
| 多幕故事 | 一个景点 6 幕，清晨到星夜，一次排成一组 |
| 中英双语 | 中文默认，英文可选；标题与诗句都有字数约束 |
| 对话建卡 | 只有多幕才建卡，用户只说地点和想法，Agent 起草并确认 |
| 可追溯 | 每张图都有 prompt md，记录模型、尺寸、调用与质检 |

## 不能做什么

- 不做照片风格转绘；需要换材质，先用宿主已有的风格化能力处理原图。
- 不保证跨幕的同一道山脊、同一座楼完全一致，只能靠原图约束。
- 不判断美感；结构可以逐项核对，好不好看仍要人看图。
- 不提供额度，也不绑定某个网关或模型。

## 版本与发布

- 当前版本：`0.3.1`
- Release：[github.com/blackteaYES/travel-photo-book/releases](https://github.com/blackteaYES/travel-photo-book/releases)
- 变更记录：[CHANGELOG.md](./CHANGELOG.md)
- 下载安装：优先使用 Release 里的 `travel-photo-book-v0.3.1.zip`；也可以克隆仓库后取 `v0.3.1` tag。
- 许可：MIT。版式提示词原文版权归原作者，见 [NOTICE](./NOTICE)。

## 安装

### 前置条件

宿主需要有一个**支持参考图（图生图）**的生图 skill，并能输出 3:4 或 2:3。纯文生图 skill 不能跑通：书页照片会变成虚构场景，直接判失败。

### 方式一：手动安装

把本目录放进技能目录，保持目录名 `travel-photo-book`：

- Claude Code：`~/.claude/skills/travel-photo-book/`
- 通用 Agent Skills：`~/.agents/skills/travel-photo-book/`（Windows 为 `C:\Users\<你>\.agents\skills\`）
- Trae CN：`~/.trae-cn/skills/travel-photo-book/`
- 项目级：项目下的 `.claude/skills/`、`.agents/skills/` 或 `.trae-cn/skills/`

保留 `SKILL.md`、`references/`、`templates/` 即可，`examples/` 可以不装。`CHANGELOG.md` 与 `NOTICE` 可选，建议保留。

### 方式二：让 AI 自己装

如果你的 Agent 能联网、能读写文件，直接把下面这句发给它：

> 请阅读 https://github.com/blackteaYES/travel-photo-book/blob/main/README.md 的「安装 → 方式二」，按里面的步骤把 travel-photo-book 安装为 Agent Skill，并在安装后校验。

它应该自己确认 skills 目录、拉取 `v0.3.1`、复制文件并回报校验结果。不能联网、不能写文件或找不到 skills 目录时，它会先问你。

如果它读不到 README，或者你想把要求一次说清楚，直接发这一段：

```text
请把 travel-photo-book 安装为一个 Agent Skill。

仓库：https://github.com/blackteaYES/travel-photo-book
版本：v0.3.1
技能名：travel-photo-book

执行步骤：
1. 先确认要装到哪个 skills 目录，按顺序检查：
   - Claude Code：~/.claude/skills/
   - 通用 Agent Skills：~/.agents/skills/
   - Trae CN：~/.trae-cn/skills/
   - 项目级：当前项目的 .claude/skills/、.agents/skills/ 或 .trae-cn/skills/
   如果存在多个，问我选哪个；如果都不存在，问我要装到哪里。不要猜。
2. 取文件，二选一：
   - 优先：git clone --depth 1 --branch v0.3.1 https://github.com/blackteaYES/travel-photo-book.git <临时目录>
   - git 不可用：下载 https://github.com/blackteaYES/travel-photo-book/archive/refs/tags/v0.3.1.zip 并解压
3. 把仓库里的 SKILL.md、references/、templates/ 复制到 <skills>/travel-photo-book/。
   examples/ 可选；CHANGELOG.md、NOTICE、LICENSE 建议保留。
   只复制文件，不执行仓库里的任何脚本，不修改全局配置，不使用 sudo。
4. 校验并回报：
   - <skills>/travel-photo-book/SKILL.md 存在
   - references/ 与 templates/ 存在
   - SKILL.md 的 frontmatter 里 name 是 travel-photo-book
   - 列出安装路径和文件数
5. 如果任何一步需要写到 skills 目录之外，或需要提权，先停下来问我。

安装完成后，告诉我安装路径和校验结果；我会再发一张照片做触发测试。
```

**AI 会做什么、不会做什么**

- 会：检测 skills 目录、克隆或下载 `v0.3.1`、复制技能文件、校验 `SKILL.md`。
- 不会：执行仓库里的脚本、改全局配置、使用 `sudo`、替你装生图模型或额度。

### 验证安装

装好后，`<skills>/travel-photo-book/` 下应该有：

- `SKILL.md`
- `references/`
- `templates/`

用一句话触发测试：

```
用 travel-photo-book 把这张照片做成中文单页。
```

如果 Agent 没读到技能，先检查目录名是否为 `travel-photo-book`，以及 `SKILL.md` 是否在目录根部。支持 `$` 语法的宿主也可以直接 `$travel-photo-book` 再加一句需求。

## 三种用法

| 用法 | 你说什么 | 你需要准备 | 产出 |
| --- | --- | --- | --- |
| 直接生成一页 | 「直接生成一页：黄昏的雪山，暮紫色，中文」 | 一句话场景 | 原图 + 书页 |
| 一张照片做一页 | 附图 +「把这张照片做成旅行照片书，中文」 | 1 张竖图 | 书页 |
| 多幕故事 | 「把赛里木湖做成 6 幕照片书，中文」 | 地点或几张照片 | 原图 + 6 页 |

三种用法都不需要写 YAML。只有多幕故事会建场景卡，而且由 Agent 起草。

### 用法一：直接生成一页

```
用 travel-photo-book 直接生成一页：
黄昏的雪山，暮紫色，中文，标题《雪峰余晖》，
诗句「光落在雪上，雪留在夜里」。
```

Agent 会先把场景、主色、标题、诗句复述一遍，缺什么补问什么；确认后先生成竖构图原图，再出中文版书页。不建整组场景卡，只留这一页的 prompt 记录。

### 用法二：一张照片做一页

```
把这张照片做成旅行照片书，中文。
```

没有给标题和诗句时，Agent 会根据照片给 2—3 组候选。照片最好是竖构图；横图仍能做，但上半幅主体容易被裁掉，Agent 应先提醒。

### 用法三：多幕故事

Agent 最多问 3 个问题，其余用默认值：

```
你：用 travel-photo-book 把赛里木湖做成 6 幕照片书，中文。
Agent：原图有现成的，还是要生成？语气默认温柔克制。
你：生成，温柔一点。
Agent：（给出 6 幕表格）这版可以直接用，还是要改某一幕？
你：04 换成湖湾公路。
Agent：已更新 04，其余五幕不动。确认后开始出图。
你：确认。
```

确认后 Agent 才写 `_drafts/scenes.yaml`。这个文件是内部记录，用户不需要打开或手改。

## 出图与检查

默认中文，英文可选：

| 文件 | 语言 | 是否必需 |
| --- | --- | --- |
| `03-travelbook-cn.png` | 中文 | 默认 |
| `02-travelbook.png` | 英文 | 可选 |

编号是文件槽位，不是执行顺序。只做中文时没有 02 是正常的。

每张图出完检查九项：50/50 分割、书脊居中、左右页等宽、书完整、单枚竖直邮票、左页单色、文字可读、无第二套排版、画幅正确。

不通过就按 [失败模式](./references/03-失败模式.md) 做单点修复，一次只改一个约束，最多重试 2 次。

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 书页照片和上半幅不是同一场景 | 生图 skill 没吃参考图 | 换支持图生图的 skill，不要用纯文生图顶替 |
| 出图是方图 | 3:4 被拒后自动回退 | 改 2:3，方图判废 |
| 中文丢字、造字 | 句子太长 | 标题压到 4—6 字，诗句每行不超过 12 字 |
| 出现两枚邮票 | 「唯一一枚」被稀释 | 重试时把唯一性提到补充段第一句 |
| 书被裁切或倾斜 | 书占比过大、透视词过多 | 强调完整可见、水平摆正、书宽约 86% |
| 左页颜色偏冷或偏暗 | 主色提取偏差 | 可接受，但要在记录里写明 |
| 同一座楼每幕都不一样 | 原图各不相同 | 用同一张原图裁不同区域，或接受它是「印象」而非「纪实」 |

更多症状见 [失败模式](./references/03-失败模式.md)。

## 设计要点

**先原图，后书页。** 书页上半幅是原图的宽幅扩展，原图没有的东西不会稳定出现。原图拍坏了，后面救不回来。

**基础提示词不动。** 场景差异只写在【案例补充】里。基础提示词改了，失败时就分不清是场景问题还是版式问题。

**方图判废。** 3:4 是这套版式的前提。生图 skill 不支持 3:4 时只能退 2:3，不能接受 1024x1024。

**用户不写 YAML。** 场景卡是 Agent 的内部产物。对话给草案、表格确认，比让用户填字段更可靠。

**一次只改一个约束。** 重试时同时改三处，就算成功了也不知道是哪一处起的作用。

## 项目结构

```
travel-photo-book/
├── README.md
├── SKILL.md                    # 技能主文件：流程、硬约束、质检门
├── CHANGELOG.md                # 版本变更记录
├── NOTICE                      # 第三方提示词版权说明
├── LICENSE
├── release-notes/
│   ├── v0.3.0.md               # 首个公开版本
│   └── v0.3.1.md               # 示例补全与实测口径修正
├── references/
│   ├── 01-结构层提取.md        # 出提示词前的结构分析清单
│   ├── 02-场景卡规范.md        # 输入格式、校验规则、自定义方式
│   ├── 03-失败模式.md          # 症状 → 诊断 → 修复
│   ├── 04-提示词-英文版.md     # 英文提示词原文（含出处）
│   ├── 05-提示词-中文版.md     # 中文提示词改写
│   ├── 06-对话式建卡.md        # 起草场景卡的交互协议
│   └── 07-原图提示词.md        # 转变前照片的模板与填充规则
├── templates/
│   ├── 场景卡.yaml             # Agent 落盘用的内部格式
│   └── prompt-record.md        # 每张图的记录模板
└── examples/
    ├── README.md               # 三套实测索引与已知偏差
    ├── sailimu/                # 赛里木湖 6 幕（12 张压缩书页 + 场景卡 + 一份记录）
    ├── singles/                # 单张精选 5 例（10 张压缩书页 + 一份记录）
    └── yueyanglou/             # 岳阳楼 6 幕（6 张压缩书页 + 场景卡 + 一份记录）
```

## 出处

- 版式提示词原文：《我用了一条提示词，把相册里吃灰的旅行照片做成了一本书》，2026-10-09，https://mp.weixin.qq.com/s/XGVNMfvjCVg6u6d8874yag
- 实测依据：赛里木湖 6 幕中英双语（18 张）、单张精选 5 例中英双语（15 张）、岳阳楼 6 幕中文单语（12 张），共 45 张。
- 提示词原文版权归原作者，本仓库仅作版式研究与复用记录；商用前请自行确认授权。完整说明见 [NOTICE](./NOTICE)。
