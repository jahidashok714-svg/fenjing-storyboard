# PJ Ace 标准蒸馏：Prompt 骨架 + 反 AI 感镜头语言 → 分镜 skill 导出器与拆镜层

> 蒸馏日期：2026-08-25 · 档位：标准（7/10，用户裁决三点，深度不值）
> 用户裁决：他的方法论是**操作层不是思想层**——绑定当前模型版本（Veo 3 时代起家），三个月后新模型一出就可能贬值；素材全是碎片（newsletter/访谈/推特），没有体系。只蒸馏跨版本成立的操作经验，深投入不划算。

## 来源清单

一手（PJ 本人 newsletter，pjace.beehiiv.com，按时间序）：

| # | 篇目 | 日期 | 对应蒸馏点 |
|---|------|------|-----------|
| 1 | PJ's Secret Midjourney Prompt | 2025-04-21 | 骨架原始出处（4 个完整示例） |
| 2 | Don't Miss the Veo 3 Gold Rush | 2025-05-23 | 完整工作流 13 步 + LLM 批产 + 10 代换镜头 |
| 3 | Steal our viral ad formula (Lindy 100M) | 2025-08-13 | dramatic reaction + 生成失败改设计案例 |
| 4 | 120M Views IM8 (Beckham/Sabalenka) | 2025-08-27 | JSON 骨架唯一用例 + 无台词避 AI 感 |
| 5 | Ultimate Seedance 2.0 Guide (Red Rising) | 2026-03-18 | 2x2 网格连续性 + 让图像干重活 |
| 6 | You're using Seedance 2.0 wrong (MORK/Hellgrind) | 2026-04-25 | 三块式 prompt + 反 slop 技术全库 |

二手（仅标题级，未采信为证据）：wave.co 访谈（URL 已 404）、thedaringcreatives.com NBA Finals 复盘、startupspells.com。"像摄影师思考，别像编剧思考"的精确原话出自访谈转述（二手），但其**操作化在一手骨架结构中自证**（见蒸馏物 3）。

信息环境说明：本次调研时 web_search 提供商故障、Tavily 超额，采集经浏览器直读一手源完成，一手占比 100%（证据级）。

---

## 蒸馏物 1：Prompt 骨架 + 变量替换工作流（用户评分 4/10）→ 落点 platform-formats.md

**一手证据**：

Midjourney 骨架原文（2025-04，槽位标注为分析所加）：

```
[景别] An cinematic wide shot at night on a rocky coastal cliff,
[光线] with pale blue backlighting from the North Sea moonlight,
[主体] of a Viking family wrapped in cloaks sitting around a roaring fire; a mother shares bread with her children as the father sharpens a blade beside them,
[感官] the warmth of the flames cutting through the night chill,
[情绪对] raw and familial,
[质感] filmed with wind texture and torch flicker,
[器材锚点] arri master prime lens, film grain, 70mm IMAX.
```

四个示例全部同构（close-up 猎人 = composed and tense / medium shot 部落二人 = gentle and celebratory / medium shot 马赛战士 = earthy and human）——**换地点/人物/台词，骨架槽位不动**。

他本人的工作流就是变量替换（2025-05 Veo 3 篇）："Write script → Write shot list → Tell ChatGPT to use this prompt structure for all the prompts in your shot list → Have ChatGPT give you new prompts in batches of 5 to 10 shots at a time"。单镜示例："Muted colors, somber muted lighting. A woman, SARAH (50s), sits on a couch... She speaks (melancholic, slightly trembling voice): '...'"

JSON 骨架（2025-08 IM8 篇，IKEA prompt 全文在手）：`camera_setup / key_elements / assembled_elements / negative_prompts / timeline[sequence, timestamp, action, audio]`。他注明："This was the only time we have ever used a JSON prompt"——JSON 骨架不是常态，特殊运动事件（物件逐段自组装）+ 音效逐段同步时才值得。

Seedance 2.0 三块式（2026-04 MORK 篇，导演 Malik 经 PJ 转述）：`REFERENCE DEFINITIONS（@角色/@场景 引用块）→ TECHNICAL BLOCK（灯光/器材/负面清单/风格参照）→ PROMPT（景别开场+动作+运镜+SFX）`。

**槽位实例出处对照**（platform-formats.md §八实例列逐条备份）：
- `An cinematic wide shot`（维京家庭例）→ 2025-04 Secret Midjourney Prompt 首例原文
- `Extreme Close-up` → 2025-08 IM8 篇 Aryna 开场镜 prompt 原文："An extreme close-up of a woman resembling Aryna Sabalenka, framed tightly from mid-forehead to just above the upper lip..."
- `Medium Shot on A and B` → 2026-03 Seedance 篇 Shot 1 原文 "Medium Shot on Darrow and Victra" 的角色泛化
- `Flat frontal fill lighting / No fill light, near-darkness` → 2026-04 MORK 篇 TECHNICAL BLOCK 原文："Flat frontal fill lighting directly from camera position — even, soft, shadowless... No side light, no directional key light... Near-darkness"
- `practical firelight and soft ambiance` → 2025-04 马赛战士例原文："filmed with warm firelight contrast and natural stillness" 同篇近例（火光质感短语同族）
- `Genre.ai / 100M+ 播放` 简介 → newsletter 页脚本人自述："I run the world's leading AI-native Ad Agency, Genre.ai. Over 300 million people have seen our AI ads"

**与本仓库架构的互证**（用户预判正确）：PJ 的「骨架 + 变量替换」= 本仓库的「导出器 + 通用分镜表」。分镜表每行就是变量集（景别/运镜/画面/台词/素材），导出器就是骨架。他 2025-04 手工做的事，本仓库已结构化——**蒸馏增量为槽位顺序、情绪对写法、器材锚点、LLM 批产口径**。

## 蒸馏物 2：抵消 AI 感的镜头偏好（用户评分 3/10）→ 落点 platform-formats.md

**一手证据**（跨 12 个月、跨 3 代模型验证存活）：

- **手持感**："Handheld camera"（Red Rising Ragnar 战斗序列，2026-03）；"camera shake and whip pans... mimics a real cameraman running through a village, which tricks the brain into forgetting the content is AI-generated"（MORK，2026-04）。手持从 Veo 3 时代用到 Seedance 2.0，跨版本存活。
- **器材锚点**：arri master prime lens / Shot on ARRI Alexa Mini, Kodak Vision3 250D film emulation（2025-04 → 2026-04 未变）。
- **负面词组**（MORK TECHNICAL BLOCK 原文）："No CGI look, no plastic skin, no airbrushing, no digital smoothing"。
- **皮肤质感正面词**："Natural skin with subsurface scattering, visible imperfections — pores, fine lines, uneven skin tone"。
- **风格参照**："like a behind-the-scenes wardrobe test photo from a Robert Eggers or Andrei Tarkovsky film — grounded, tactile, lived-in"（用真实电影质感锚定，不用抽象形容词）。
- **双词情绪对**代替抽象情绪：raw and familial / composed and tense / earthy and human。
- **无台词避 AI 感**（IM8 篇）："Because there were no speaking lines on camera, it was much easier to avoid the telltale 'AI look'"——on-camera 口型是最大破绽。交叉印证本仓库「台词口型给近景/特写，远景对话口型容易崩」。
- **对话留呼吸**（Hellgrind 篇）："If the dialogue is too crowded in a single prompt, the AI tends to speed up the performance, leading to 'slop-like' movements. By giving the characters room to breathe..."——台词镜时长要容纳表演呼吸，太密的台词拆镜时就要分。
- **2k 而非 4k**（Red Rising 篇）："use 2k — it keeps the film grain and Nano Banana Pro 4k is too smooth"——过度清晰反而杀电影感。

## 蒸馏物 3：「像摄影师思考」的操作化（用户评分 2/10）→ 落点 SKILL.md 拆镜工作流 Step 2

**操作化定义**（一手自证）：**prompt 里相机信息永远在动作描述之前**。证据链：
- Midjourney 骨架：景别+光线开场，主体动作在后（2025-04）
- MORK Claude pipeline 原话："This ensured every prompt included specific camera information, like lens types and lighting cues, **before** the description of the action"（2026-04）
- 他给 LLM 的指令是"describe a cinematic shot (e.g., 'Handheld, narrow grain, Mel Gibson's Apocalypto style')"——先相机语言，后剧情

**转译到拆镜层**：拆每一镜时先答摄影师三问——这个内容**用什么景别拍、机位在哪、光从哪来**——三问落地后再填"谁在干什么"。剧本思维先想"发生了什么"，摄影师思维先想"这台机器摆在哪、怎么拍这个发生"。这正是本仓库分镜表列序（景别→运镜→画面内容）的隐含逻辑，PJ 的贡献是把它显式化并给了理由：相机参数先落，动作描述只是填充。

## 附属经验（随蒸馏物 1 落 SKILL.md 踩坑区）

- **生成失败 = 改镜头设计，不是重试**："I'm usually happy if I get a good shot in 3-4 generations. If I don't get what I want after 10 generations ($30), I just change the shot."（2025-05）。案例（Lindy 篇）："We spent hours trying to make him jump through glass and ended up just having him throw the chair through the glass in the previous shot"——人穿玻璃死活生成不出，改成上一镜椅子砸穿玻璃，叙事等效。拆镜时避开已知生成不出来物理动作。
- **反应即戏剧**："Things don't feel dramatic unless there's a dramatic reaction"（Lindy 篇）——交叉印证原则 6（反应镜头不可省），不新增规则，记为佐证。
- **开场定生死**："I always say that your video lives or dies in the opening shot"（IM8 篇）——交叉印证原则 9（第一镜法则），MrBeast 同向，三方佐证。

## ⛔ 明确不蒸馏（用户裁决 0/10）

- **5 步爆款创意配方**（Hook → 反应快切情绪 → 提问 → 过顶视觉回答 → CTA，Lindy 篇）——创意生成层，不是分镜层
- norm-subvert 喜剧结构（Veo 3 Gold Rush 篇）——同上
- "stop making artsy short films" / 品牌变现策略——业务层
- 虚假 BTS 花絮病毒策略（MORK 篇）——营销层
- 团队协作/代理公司运营（Figma board、XML master edit、多导演分工）——制作管理域
- 2x2 网格、character sheet、Blender 空间图、截图连续性——**素材生产层**（属于上游图生产管线），非本 skill 拆镜域；其中「一致性靠参考图锁定」的精神已由一致性块覆盖。窗口留档：若仓库未来扩「素材生产」参考文件，MORK/Hellgrind 篇是首选回访源

## 与既有规则的关系

- 骨架法不新增拆镜规则——它作用在**导出层**（platform-formats.md），与即梦七段式/可灵 Multi-Shot/Sora 时间轴并列互通：骨架槽位是跨平台公因式，各导出器是平台特化形
- 反 AI 感词典落在导出器的风格/负面段，不改变分镜表结构
- 摄影师三问是 Step 2 的**执行顺序强调**，不是新原则；原则 6（反应镜头）、原则 9（第一镜）获一手佐证但不改写
- 情绪裁决链（Murch）不动——PJ 是操作层，无资格进裁决链

## 内在张力（保留，不和稀泥）

- **张力 1**：文字角色随版本演化自我矛盾——Veo 3/Midjourney 时代（2025）骨架详尽描述一切；Seedance 2.0 时代（2026）"let the images do the heavy lifting... basically just said: The titan fights everyone... Handheld camera"（文字极简，参考图扛一致性）。裁决：这不是矛盾是**分工迁移**——参考图系统成熟后，文字从"描述一切"退到"只说图像说不出的"（运镜/动作/台词）。骨架槽位不变，填充密度随平台参考系统能力浮动：无参考系的平台（纯文生）槽位填满，有参考系的平台槽位留白。
- **张力 2**：他的爆款层（不蒸馏）和方法层（蒸馏）同源共生——"dramatic reaction"既是创意判断也是镜头取舍。取用时已在蒸馏物里标注归属（附属经验-佐证类），防止创意层混入。
