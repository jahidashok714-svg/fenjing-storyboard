# 平台导出格式（从通用分镜表转换）

> 铁律：**台词逐字搬运，不做任何润色改写。** 导出器只做格式转换，不改变内容。

## 一、即梦 / Seedance 结构化提示词（中文平台默认格式）

七段式结构。适配即梦多镜头模式、多参考素材（图+音频）工作流：

```markdown
【生成目标】
<一段话：本场要生成什么剧情，情绪走向，几个镜头>

【参考素材职责】
图片1 用于<角色A>的五官、发型和服装。
图片2 用于<场景>的空间布局、家具和光线，不采用图中人物。
图片3 用于<道具A>的外观结构和材质。
音频1 用于<角色B>的音色和指定台词。
音频2 用于<角色A>的音色和指定台词。

【人物】
<角色A>对应 图片1，<状态描述>。
<角色B>对应 图片6，<状态描述>。
二人的外貌、服装、动作和台词不互相交换。

【道具】
<道具A>对应 图片3，<状态>，全程只有<数量>。

【场景】
<场景>参考 图片2。<站位/布局说明>

【事件脚本】
镜头一(0.0s-3.0s)|<时间>，<景别>，<运镜>：<画面动作描述>。<角色>图片X 使用 音频Y 说: {台词}
镜头二(3.0s-6.0s)|...

【保持一致】
保持<角色身份与服装>、<道具位置与数量>、<场景布局>、<站位>、以及说话人与音频的对应关系稳定。
```

**秒数规则（重要）**：每镜镜号后必须挂秒数区间 `(起始s-结束s)`，从 0.0s 起累计（镜1 时长 3s → 镜2 从 3.0s 写到 6.0s，依此类推）。来源 = 分镜表的时长列。不标秒数时平台自行分配节奏，台词长短不一时极易乱——**默认必须带秒数**。仅当用户明确说"不要秒数/多镜头模式自动分配"时才省略。

### 转换规则（通用分镜表 → 即梦）
1. 场信息 + 情绪曲线 →【生成目标】
2. 素材清单 →【参考素材职责】（每个素材一行，写明"用于什么"）
3. 人物状态（含素材对应）→【人物】；道具 →【道具】；场景+站位 →【场景】
4. 分镜表每行 →【事件脚本】一行：`镜头一(0.0s-3.0s)|夜晚，双人近景，固定机位平视：动作描述。角色 图片X 使用 音频Y 说: {台词}`
   - 镜号转中文数字：1→镜头一，2→镜头二…，后挂秒数区间（从 0.0s 累计，见上方秒数规则）
   - 无台词镜头不写"说:"部分，只写画面
5. 一致性块 →【保持一致】
6. 无参考素材的纯文生视频：省略【参考素材职责】，【人物】【道具】里描述改为纯文字描述

### 即梦平台硬约束
- 单次最多 9 张参考图、3 个参考视频（总 15s）
- 多镜头模式建议 4-8 镜/次
- 复杂提示词（300+ 字）指令遵循会下降——每镜描述控制在 2 句以内
- 敏感词会被拒（真人肖像/品牌/暴力细节），提前中性化

## 二、可灵 / Kling Multi-Shot（V3 多镜头叙事）

英文时间轴串联格式，一镜一句：

```markdown
Shot 1 ([3s]): [Wide establishing shot. 环境与站位]. Camera: static, eye-level.
Shot 2 ([3s]): [Medium close-up. 角色A动作+表情]. Camera: slow push in.
Shot 3 ([4s]): [Close-up. 角色B台词反应]. Dialogue: "台词原文" (角色B, voice ref: 音频1). Camera: static.
...
Audio: ambient <环境声> + <BGM 风格>. Dialogue lines must sync to speaker.
```

### 转换规则
1. 每镜一行 `Shot N ([时长])`，画面描述译成英文 cinematic 语言（景别/运镜用 camera-language.md 的中英对照表）
2. 台词写进 `Dialogue: "..." (角色, voice ref: 音频X)`
3. 中文台词**不翻译**，保留原文（可灵支持中文口型）；描述性文字用英文
4. 尾部统一写 Audio 行
5. 竖屏项目在开头加一行 `Format: 9:16 vertical, cinematic`
6. 每镜画面描述按 §八槽位序填充（景别+角度 → 光线 → 动作 → 情绪对 → 质感 → 器材锚点，Camera 行只是把槽位 1 的运镜部分单列）；风格/负面词引 §九词典

## 三、Sora / Veo 英文提示词

时间轴分镜格式（Sora storyboard 风格）：

```markdown
A cinematic [genre] scene, [style tags], [aspect ratio].

0-3s: [Wide shot]. [描述]. Static camera.
3-6s: [Medium close-up]. [描述]. Slow push in.
6-9s: [Close-up]. [角色] says: "台词原文" (keep original language). Camera: static.
9-12s: ...

Audio: [环境声 + BGM + 对白说明]. Consistency: [角色A wears X throughout; prop Y stays in Z position].
```

### 转换规则
1. 按镜换算时间轴（镜1 3s → 0-3s，镜2 3s → 3-6s，累计）
2. 台词保留中文原文，括注 `(keep original language)`
3. 一致性块译成 `Consistency:` 尾行——Sora/Veo 无参考素材系统，靠文字锁定一致性
4. 每镜描述 40-80 词，具体、视觉化，避免抽象形容词
5. 每镜描述按 §八槽位序填充（景别+角度 → 时间/地点 → 光线 → 动作 → 情绪对 → 质感 → 器材锚点），风格/负面词引 §九词典，负面词挂尾行

## 四、通用 JSON（程序化处理 / 自建管线）

```json
{
  "project": "作品名",
  "scene": { "id": 1, "slug": "卧室对峙", "time_of_day": "夜内", "location": "卧室", "duration_sec": 18, "previous_scene_hook": "上一场末尾状态", "emotion_curve": ["质疑", "打断", "陈述", "震惊"] },
  "assets": [
    { "slot": "图片1", "type": "character", "ref": "C01", "role": "沈让五官、发型、服装" },
    { "slot": "音频1", "type": "voice", "ref": "A01", "role": "周野音色与台词" }
  ],
  "shots": [
    {
      "id": 1,
      "duration_sec": 3,
      "shot_size": "双人近景",
      "camera_move": "固定·平视",
      "description": "沈让逼近半步攥着怀表，周野背靠栏杆",
      "dialogue": { "speaker": "沈让", "voice_ref": "音频2", "line": "你还有什么要解释的？账上少了三百万——" },
      "asset_refs": ["图片1", "图片6", "图片2", "图片3", "音频2"]
    }
  ],
  "consistency": [
    "沈让=图片1全套外观，周野=图片6全套外观，不互换",
    "牛皮纸信封×1 在周野手中；老式怀表×1 握在沈让手中",
    "周野始终背靠栏杆；说话人-音频对应锁定"
  ]
}
```

### 转换规则
1. 分镜表列名 → JSON 字典键（镜号→id、景别→shot_size、运镜→camera_move…）
2. 台词拆成 speaker/voice_ref/line 三字段
3. JSON 必须可被标准解析器解析：无注释、无尾随逗号、无 Markdown
4. 输出时不包代码块以外的任何解释文字（用户要 JSON 就只给 JSON）

## 五、导出决策速查

| 用户说 | 导出格式 |
|---|---|
| 即梦 / Seedance / 字节 / 多镜头参考图音频 | 即梦七段式 |
| 可灵 / Kling | Kling Multi-Shot 英文串 |
| Sora / Veo / 英文平台 | Sora 时间轴英文 |
| JSON / 程序 / 管线 / 表格数据 | 通用 JSON |
| **英文明细单镜 prompt（跨平台通用）/ 怎么不像 AI / 反 AI 感** | **PJ 骨架槽位（§八）+ 反 AI 感词典（§九）填充** |
| 没说平台 | 先交通用分镜表（Markdown），问一句要不要导出、导去哪 |

## 六、平台差异与坑（导出前必读）

| 平台 | 坑 | 对策 |
|---|---|---|
| 即梦/Seedance | 违禁/敏感词直接拒；参考上限 9图+3视频+音频若干；IP名/真人名高风险 | 中性化替换；素材超限按出场优先级裁剪 |
| 可灵/Kling | **一个违禁词整条拒绝**（零容忍） | 导出前全篇扫描敏感词，宁枉勿纵 |
| Veo | 反向框（negative prompt）只认名词短语，写 "no xxx" 句式会失效 | 负面约束写成名词列表：`blurry, distorted hands, text artifacts` |
| Sora | 无参考素材系统，一致性全靠文字 | Consistency 尾行必须写全（外观/服装/道具/站位逐项锁） |
| 豆包 | 时长锁定 5s/10s 档位 | 镜头时长按档位凑整 |

### 即梦 @引用语法（多模态素材引用）

即梦生态（含火山引擎 API）通用的素材引用语法，导出即梦格式时可用：

- `@图片1` ~ `@图片9`：角色参考 / 场景背景 / 首尾帧
- `@视频1` ~ `@视频3`：运镜 / 动作 / 节奏参考（总 15s）
- `@音频1` ~ `@音频3`：BGM / 音色 / 音效

写法示例：`镜头一|...：沈让 @图片1 使用 @音频2 说: {台词}`——与七段式的【参考素材职责】双保险，职责表定"谁负责什么"，@引用定"哪个镜头用哪个"。

## 七、即梦单镜 8 段 SOP（单镜精修/图生视频时用）

多镜头分镜用七段式；当某一镜要单独精修或走图生视频时，按 8 段顺序拼单镜 prompt（即梦实测最稳结构）：

```
[CHARACTER 人物外观] + [BACKGROUND 环境] + [ACTION 动作] + [SCENE 场次氛围] + [CAMERA 景别运镜] + [LIGHT 光线] + [TEXT 屏幕文字(无则省)] + [STYLE 风格]
```

要点：
- CHARACTER 段每次带完整外观描述（服装/发型/状态），不省略——平台不会跨镜记住角色
- 全 prompt 控制在 1500 字内，超长指令遵循度下降
- 敏感词先扫描后提交（可灵零容忍，即梦直接拒）

## 八、PJ 骨架槽位（跨平台公因式，源流：PJ Ace 蒸馏）

> 源流：AI 广告导演 PJ Ace（Genre.ai，100M+ 播放 AI 广告）的「一个骨架换变量」工作流。他手工做的事与本仓库「通用表→导出器」同构：骨架槽位 = 跨平台公因式，各导出器 = 平台特化形。调研存档：references/research/pjace/00-synthesis.md

**槽位顺序（英文明细单镜 prompt 内定死）**：相机信息在前，动作描述在后——"camera information like lens types and lighting cues **before** the description of the action"（PJ 原话）。AI 对先入 prompt 的元素遵循度更高。**作用域**：本序约束英文单镜/英文导出器（§二可灵/§三 Sora 的每镜描述行）；中文平台导出器（§一七段式/§七八段 SOP）以其平台实测结构为准，不套此序。

```
[景别+角度] → [时间/地点] → [光线] → [主体+动作] → [感官细节] → [双词情绪对] → [质感短语] → [器材锚点]
```

| 槽位 | 填什么 | 实例（PJ 原文） |
|---|---|---|
| 景别+角度 | 景别词 + 角度/机位 | An cinematic wide shot / Extreme Close-up / Medium Shot on A and B |
| 时间/地点 | 一句话环境 | at night on a rocky coastal cliff |
| 光线 | 光源+方向+色温 | pale blue backlighting from the North Sea moonlight / Flat frontal fill lighting, no fill light, near-darkness |
| 主体+动作 | 谁+干什么+表情；**有台词直接嵌进动作流**（见下） | a Viking family... a mother shares bread as the father sharpens a blade |
| 感官细节 | 温度/触感/声音等物理细节 | the warmth of the flames cutting through the night chill |
| 双词情绪对 | **两个具体词，禁抽象** | raw and familial / composed and tense / earthy and human |
| 质感短语 | filmed with 开头 | filmed with wind texture and torch flicker / practical firelight and soft ambiance |
| 器材锚点 | 真实器材/胶片名词收尾 | arri master prime lens, film grain, 70mm IMAX / ARRI Alexa Mini, Kodak Vision3 250D |

**台词写法**（嵌在「主体+动作」槽内）：`She speaks (melancholic, slightly trembling voice): "台词原文 (keep original language)"`——括号给语气/表演方向，中文台词不翻译（同 §三规则 2）。台词走画外音时标注 `voiceover (off-camera):`，规避 on-camera 口型破绽（§九镜头层规避）。

**英文导出三挂点**：①时长——镜首挂 `[3s]` 或走时间轴（分镜表时长列直取）；②一致性——纯文生平台（Sora）尾行挂 `Consistency:` 逐项锁（同 §三规则 3），有参考图平台的槽位按下述密度自适应留白；③负面——挂反向框/尾行（见 §九挂载说明）。

**填充密度自适应**（PJ 两阶段的演化）：参考图系统成熟的平台（即梦多参考、Seedance 2.0 图生视频）文字退到"只说图像说不出的"——运镜/动作/台词，其余槽位留白让参考图扛；纯文生平台（Sora、无参考模式）槽位填满。骨架槽位不变，密度随平台参考系统能力浮动。

**LLM 批产口径**（导出多镜时的工序）：把通用分镜表 + 本槽位表喂给 LLM，一次生成 5-10 镜的 prompt，人工只审槽位错位（台词进错槽、光线漏填）。这是 PJ 工作流（shot list → 骨架 → ChatGPT 批产）的仓库化形态。

**JSON 时间轴骨架的特殊用途**（PJ 唯一用例）：物件逐段自组装类运动事件 + 音效逐段同步时，JSON 骨架（`camera_setup / key_elements / timeline[action+audio] / negative_prompts`）比散文 prompt 稳——但仅限此场景，常态导出用通用 JSON（§四）即可。

## 九、反 AI 感词典（导出器风格/负面段直接引用）

> 源流：PJ Ace 蒸馏。跨 12 个月、3 代模型（Midjourney→Veo 3→Seedance 2.0）验证存活的反 slop 手法。教科书上没有的一手经验。

**正面质感词**（写进 STYLE/质感槽）：
- 手持感：`Handheld camera` / `camera shake` / `whip pans`——"mimics a real cameraman running through a village, which tricks the brain into forgetting the content is AI-generated"（PJ 原话）
- 皮肤质感：`Natural skin with subsurface scattering, visible imperfections — pores, fine lines, uneven skin tone`
- 质感参照用**真实电影**锚定：`like a behind-the-scenes wardrobe test photo from a Robert Eggers or Andrei Tarkovsky film — grounded, tactile, lived-in`（禁抽象形容词如 cinematic quality、stunning）
- 分辨率陷阱：`use 2k — it keeps the film grain and 4k is too smooth`——过度清晰杀电影感（图生视频参考图同理）

**负面词组**（写进 negative prompt / Veo 反向框，注意 Veo 只认名词短语；均为 MORK 篇 TECHNICAL BLOCK 原词）：
```
CGI look, plastic skin, airbrushing, digital smoothing
```

**负面词挂载与平台适配**：Veo 挂反向框、Sora 挂 Consistency 尾行（名词短语，见 §六 Veo 坑条目）；可灵并入镜尾备注行；**即梦/中文平台无负面框——转正面表达**：`no plastic skin` → `natural skin with visible pores, subsurface scattering`（§九正面词直接顶上）。

**镜头层规避**（拆镜时执行，非导出时；细则归 SKILL.md 踩坑区，此处只留索引）：
- **on-camera 口型是最大 AI 破绽**（"no speaking lines on camera → much easier to avoid the telltale AI look"，IM8 篇）→ 台词镜给近景/特写（踩坑区"台词口型"）；能靠画外音/背身规避的优先规避（写法见 §八台词写法）
- **对话留呼吸**（dialogue crowded → slop 表演，MORK 篇）→ 同踩坑区"台词密度即表演质量"，不重复
- **情绪禁抽象词**——用双词情绪对（raw and familial），不用 emotional、touching 一类空词
