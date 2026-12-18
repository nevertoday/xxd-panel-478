<div align="center">

# XXD Panel 478｜扁笔框格

**把照片主体与动势收成单色扁笔主形，嵌进浅暖底上的细线框格徽章。**

<strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 478 · 01 · 窗边侧影"><br><sub>01 · 窗边侧影</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 478 · 02 · 海边独行"><br><sub>02 · 海边独行</sub></td>
  </tr>
</table>

<p align="center"><sub>上半是原照片，下半是这个风格画出来的样子。</sub></p>

## 这是什么

一个给 AI Agent（Claude Code、Codex 等）用的 Skill。你给它一张照片，它按 Panel 478 的原始提示词画出一张 PNG 成品。

- **画成什么样：** 上半留着原照片的真实摄影风貌，里面的物件、动作和场景都还是拍摄时的样子。下半换成浅暖平底上的现代书艺网格徽章：照片的主体和动势被概括成扁笔抽象主形，用硬边单色平涂、粗细笔势和等宽细线矩形框格画出来，格线遇到主形就断开留出负空间缝隙，让刚直的格线和柔韧的笔势互相穿插，顶角格里嵌着对称星标；色相跟着照片走，整枚徽章只用同一种高调、含灰的柔和单色，和浅底拉开明度对比，显出温暖、沉静、克制的气息。整体沿中轴对称、重心均衡，收成一小簇落在下半中央一小块里，空白明显多于图文，四周页边距宽，图画和文字都不碰画边，空白处不添任何装饰。弧线中部排着取自照片具体物件、动作或地点的标题，下面配宽距英文微字陪衬，上方格里排着竖线分隔的档案编号和注释，每张另起；文字不限语种，用到中文时一律写简体，不写感悟，像随照片情绪落下的铭牌字，带着凝练的建筑书艺气息。
- **关键词：** 浅暖平底单色徽章 · 扁笔粗细抽象主形 · 遇形断线的细线框格 · 顶角对称星标 · 中央小簇与大面积留白 · 铭牌式标题与档案注释
- **能出哪些图：** 上下对照（上原图、下设计）、左右对照、只要设计图，或一套手机／平板／电脑／手表壁纸。可以多选，比例和像素随你定。
- **不是什么：** 不是滤镜，也不是套模板：每张都从你的照片重新画，一张照片一个独立任务。

## 三步用起来

**1. 安装。** Claude Code、Codex 等支持 Skills 的 Agent 都能用：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-478 --skill xxd-panel-478
```

装完重开一次 Agent 会话。也可以 `git clone` 本仓库，再把目录链接到 `~/.claude/skills/xxd-panel-478` 或 `~/.codex/skills/xxd-panel-478`。

**2. 确认 Agent 能生图。** 这个 Skill 不自带生图模型，用的是你 Agent 的生图能力，首选 GPT Image 2。

- Codex 开着内置生图时直接能用。
- Claude Code 等没有内置生图的 Agent，需要接一个 OpenAI 兼容的生图接口，五分钟配好，见[没有内置生图怎么配](#没有内置生图怎么配)。

不确定也可以直接用。不能生图时 Skill 会先停下来告诉你，不会白跑。

**3. 发照片，说一句话：**

> 用 xxd-panel-478 把这张照片做成 3:4 上下对照海报，配中文标题。

说清楚了就直接出图；没说到的（版式、比例、文字）它会问你，通常一两个问题。成品是 PNG，放在 `~/Desktop/xxd/xxd-panel-478/` 下本次任务的新文件夹里。

## 什么照片效果好

**效果好**

- 姿态、轮廓或动势清楚的单个主体：侧脸人像、蜷睡的猫、游过水面的天鹅、风里的衣角
- 线条舒展或弧度清楚的植物与器物：陶瓶里的干棕榈叶、干花、拉花咖啡杯、素色陶壶
- 结构简洁、光影轮廓清楚的空间与建筑：拱形门洞、浅色卧室窗帘、石拱桥、旋转楼梯
- 有重复起伏线条的自然纹理：沙丘脊线、缓坡梯田、水面波纹、层叠山影

**不太合适**

- 想保留写实质感、柔和渐变、多种颜色，或把下半仍留成照片的需求
- 人物众多、前景杂乱、提炼不出清晰主体与动势的拥挤场景
- 想要满版铺满、画得很大、碰触画边，或在空白处加装饰纹样的需求
- 想写长段抒情感悟、不要细线框格与星标，或让格线直接压过主形的需求

## 样张

下面每张都是这个 Skill 用一张照片生成的成品。上下对照和左右对照用的是不同的照片。

### 上下对照：上原照片，下设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 478 · 01 · 窗边侧影"><br><sub>01 · 窗边侧影</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 478 · 02 · 海边独行"><br><sub>02 · 海边独行</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 478 · 03 · 湖面游鹅"><br><sub>03 · 湖面游鹅</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 478 · 04 · 雪地红狐"><br><sub>04 · 雪地红狐</sub></td>
  </tr>
</table>

<details>
<summary>再看 14 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 478 · 05 · 草地骏马"><br><sub>05 · 草地骏马</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 478 · 06 · 风中芦苇"><br><sub>06 · 风中芦苇</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 478 · 07 · 山坡孤树"><br><sub>07 · 山坡孤树</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 478 · 08 · 静水荷叶"><br><sub>08 · 静水荷叶</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 478 · 09 · 木桌茶盏"><br><sub>09 · 木桌茶盏</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 478 · 10 · 石盘无花果"><br><sub>10 · 石盘无花果</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 478 · 11 · 亚麻草帽"><br><sub>11 · 亚麻草帽</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 478 · 12 · 墙边藤椅"><br><sub>12 · 墙边藤椅</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 478 · 13 · 窗台玻璃瓶"><br><sub>13 · 窗台玻璃瓶</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 478 · 14 · 溪上石拱桥"><br><sub>14 · 溪上石拱桥</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 478 · 15 · 湖畔木栈桥"><br><sub>15 · 湖畔木栈桥</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 478 · 16 · 山谷白瓦屋"><br><sub>16 · 山谷白瓦屋</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 478 · 17 · 海面卷浪"><br><sub>17 · 海面卷浪</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 478 · 18 · 晨雾梯田"><br><sub>18 · 晨雾梯田</sub></td>
  </tr>
</table>

</details>

### 左右对照：左原照片，右设计

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 478 · 19 · 素衣舞姿"><br><sub>19 · 素衣舞姿</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 478 · 20 · 手捧麦穗"><br><sub>20 · 手捧麦穗</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 478 · 21 · 涉水白鹭"><br><sub>21 · 涉水白鹭</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 478 · 22 · 枝头栖枭"><br><sub>22 · 枝头栖枭</sub></td>
  </tr>
</table>

<details>
<summary>再看 15 张</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 478 · 23 · 石阶狸猫"><br><sub>23 · 石阶狸猫</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 478 · 24 · 单枝马蹄莲"><br><sub>24 · 单枝马蹄莲</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 478 · 25 · 白墙龟背竹"><br><sub>25 · 白墙龟背竹</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 478 · 26 · 孤立棕榈树"><br><sub>26 · 孤立棕榈树</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 478 · 27 · 手冲咖啡流"><br><sub>27 · 手冲咖啡流</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 478 · 28 · 青梨素盘"><br><sub>28 · 青梨素盘</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 478 · 29 · 素色纸灯笼"><br><sub>29 · 素色纸灯笼</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 478 · 30 · 玻璃沙漏"><br><sub>30 · 玻璃沙漏</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 478 · 31 · 高颈陶水壶"><br><sub>31 · 高颈陶水壶</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 478 · 32 · 旋转石梯"><br><sub>32 · 旋转石梯</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 478 · 33 · 灰泥圆拱门"><br><sub>33 · 灰泥圆拱门</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 478 · 34 · 墙边木梯"><br><sub>34 · 墙边木梯</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 478 · 35 · 单桅帆船"><br><sub>35 · 单桅帆船</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 478 · 36 · 雾中缆车"><br><sub>36 · 雾中缆车</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 478 · 37 · 暮色弯月"><br><sub>37 · 暮色弯月</sub></td>
  </tr>
</table>

</details>

## 常用说法

不用记参数，直接说就行：

| 你想要 | 直接这样说 |
|---|---|
| 上下对照 | 做成 3:4 上下对照 |
| 左右对照 | 做成 16:9 左右对照，左边放原图 |
| 只要设计图 | 只要设计，不要原图，9:16 竖版 |
| 一套壁纸 | 做一套手机、平板、电脑、手表壁纸，风格连起来 |
| 一次多种比例 | 同一张做 1:1、3:4、16:9 各一张 |
| 用自己的文字 | 标题就写「让风经过这里」，一个字都别改 |
| 不要文字 | 不要任何文字 |
| 指定文字语言 | 文字用日语 |
| 整个文件夹 | 把这个文件夹里的照片都做成上下对照 |
| 沿用上次 | 沿用上次的设置 |

习惯命令行也行，参数和上面一一对应：

```text
/xxd-panel-478 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale zh-CN
/xxd-panel-478 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-478 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

全部参数见[参数参考](#参数参考)。

## 常见问题

**一定要放原照片吗？** 不用。说「只要设计图」或者做壁纸，整张都是设计。

**文字是谁写的？** 默认由生图模型看着你的照片现写，你只定语言。要用自己的字就直说，会一字不改；也可以完全不要字。看起来像事实的信息（地名、日期、数字）只用你给的或照片里看得见的，不会编。

**不满意怎么办？** 说「再来一张」。它会从原照片重新画，而不是在上一张上修改，所以每次结果都不一样。

**批量会不会串？** 不会。每张照片单独生成，不借用别的照片的颜色、文字或构图。整批只问一次设置。

**我的照片会发到哪里？** 只发给你自己的 Agent 所用的生图模型。Skill 不往别处上传，也不在输出里显示接口地址和密钥。

**和其他 Panel 是什么关系？** XXD Panel 是一组风格，一个编号一种，互不影响，可以只装你喜欢的。想让 AI 按照片推荐风格，或者一次比较几个风格，用总目录 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)。

## 原始提示词

这个风格完全由小小东写的[原始提示词](references/original-prompt/zh-CN.md)决定。Skill 只在后面追加你选的版式、尺寸和文字设置，不总结、不翻译、不改写它。

阅读译文（只供阅读，不参与出图）：[English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 没有内置生图怎么配

需要一个支持 `gpt-image-2`（或兼容模型）的 OpenAI 兼容接口和它的 API Key。下面单独建一份配置，不影响你 Codex 本身的设置：

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 或你的兼容接口
env_key = "XXD_IMAGE_API_KEY"
EOF

# 写进 ~/.zshrc 或 ~/.bashrc，让 Agent 也能读到
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=你的密钥' >> ~/.zshrc
```

重开终端和 Agent 后，在本 Skill 目录里检查一次：

```bash
python3 scripts/configured_imagegen.py probe
```

输出 `"ok":true` 就是通了；它只显示是否可用，不会打印地址和密钥。如果你的 Codex 已经通过兼容接口出图，不需要这一步。

## 参数参考

| 参数 | 取值 |
|---|---|
| `--mode` | `top-bottom` 上下对照 · `left-right` 左右对照 · `design-only` 只要设计 · `wallpaper-pack` 四端壁纸；可多选 |
| `--size` | `auto` 智能推荐 · `source` 跟随原图 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 准确像素如 `2160x3840`；可多选 |
| `--text` | `prompt` 模型按照片写 · `exact` 用你的原文（配合 `--copy "…"`） · `none` 不要文字 |
| `--locale` | 文字语言，如 `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 四张风格连贯 · `independent` 四张各自独立 |
| `--wallpaper-size` | 指定设备像素，如 `phone=1440x3200,desktop=3840x2160` |
| `--out` | 换一个输出根目录（默认 `~/Desktop/xxd/xxd-panel-478/`） |
| `--prefs` | `last` 沿用上次 · `edit` 在上次基础上改 · `new` 重新选 · `off` 这次不记住 · `clear` 清除记录 |

- 参数齐全时不再提问，缺什么只问什么。`photo.jpg` 换成文件夹路径就是批量。
- 多选会逐个生成：2 种模式 × 3 种比例 = 6 张，每张都按自己的画布重新构图，不是裁出来的。
- 对照图严格 50:50：通常模型只画设计那一半，再由脚本把原照片原样拼上，所以分界在正中、原照片不会被改。
- 文件名形如 `source-001-street-top-bottom-3x4-1152x1536.png`，全部平铺在一个任务文件夹里。
- 只记住版式、尺寸、文字方式和语言这些设置，不记照片、文案和密钥。

<!-- xxd-readme-ads:start -->
## 关于 XXD

XXD 是小小东品牌名的缩写，本项目由小小东创建并维护：[@xiaoxiaodong01](https://x.com/xiaoxiaodong01)。

## 小小东多端会员 · 699 元/年

> **广告与商业信息声明：** 以下二维码、会员与付费服务链接属于小小东的广告信息。是否扫码或购买完全自愿，不影响本项目的访问与使用。

一次年费，同时开通三项会员权益：**知识星球 + 小小东成员提示词库 + 全部 将军总指挥 Skills 会员**。三项权益合并在同一份会员中，无需分别购买。

<!-- xxd-panel-command-system:start -->

### Skills 如何协作

| 层级 | 包含内容 | 用途 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 识别可用的编号 Skills，按图片、主题和用途推荐，并组织多风格试稿与批量任务。 |
| **Soldier** | `xxd-panel-NNN` | 每个编号执行自己的原始提示词与审美，完成 General 分派的具体任务。 |

<!-- xxd-panel-command-system:end -->

### 会员权益

1. **微信一对一 AI 学习与项目答疑**
   扫描下方二维码，添加小小东微信，围绕 AI 学习、工具使用和实际项目进行一对一沟通，获得答疑与建议；代表性问题将整理为会员内容。
2. **持续更新的成员提示词库**
   [小小东成员提示词库](https://vip.xiaoxiaodong.ai/)当前约有 14 万条提示词，会持续整理和扩充。
3. **全部 将军总指挥 Skills 与使用答疑**
   一份会员覆盖全部 将军总指挥 Skills；使用过程中遇到问题，可以获得相应的使用说明与答疑。
4. **高频刚需优先处理**
   会员提出的高频、刚需提示词与 Skills 需求，会优先评估和开发。

### 如何开通

- 可在[成员网站](https://vip.xiaoxiaodong.ai/)自助开通。
- 也可以扫描下方二维码，添加小小东微信，进行一对一沟通并获得开通协助。

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="联系小小东" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 许可证

**非商用免费，商用必须单独授权。** 本项目（Skill、原始提示词、脚本和文档）采用 [PolyForm Noncommercial 1.0.0](LICENSE)，源码公开，但不属于 OSI 定义的开源软件。

- **免费：** 个人学习和兴趣创作；用自己的照片出图，自己留存或发在个人账号上分享（广告、商单、带货除外）；非商用地修改和转发，须附上 LICENSE。
- **个人商用需要授权：** 接单给客户出图、广告和带货内容、小批量周边、付费课程或社群。一般可以谈，以作者的书面确认为准。
- **机构使用必须签协议：** 公司、工作室、MCN、品牌方等的任何商业使用，包括内部使用，以及集成进 App、网站、SaaS 或 API。
- **不授权：** 转卖、改名或打包重新发布 Skill、提示词或样张。
- 小小东会员不包含商业授权。样张里的原照片版权归各自拍摄者，只作展示。

申请商用：扫码加小小东微信，注明「商用授权」。完整规则和二维码见 [商业授权说明](COMMERCIAL.md)。
