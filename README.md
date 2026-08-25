# 分镜 Fenjing-Storyboard

> 把剧本/小说/剧情梗概拆解成专业分镜脚本——镜号、景别、运镜、台词、时长、素材映射齐全，**拆一次，全平台通用**。

## 解决什么问题

AI 视频平台（即梦/Seedance、可灵/Kling、Sora、Veo）各自提示词格式不同，手工拆分镜费时费力、格式还各不相同。这个 skill 用「**中间格式 + 平台导出器**」架构解决：

1. 先把剧情拆成一张平台无关的**通用分镜表**（镜号/时长/景别/运镜/画面/台词/素材映射 + 一致性块）
2. 再按目标平台**一键导出**对应格式

## 核心特性

- ✅ **专业分镜字段**：镜号、时长、景别、运镜、画面内容、台词、参考素材映射
- ✅ **跨平台导出**：即梦七段式结构化提示词 / 可灵 Multi-Shot / Sora·Veo 英文 / 通用 JSON
- ✅ **镜头语言体系**：景别功能表、运镜情绪表、对话戏四大拆镜模板、运镜变化规则、四维相机编码、竖屏 9:16 规则（景别降档/上下纵深排列/UI 安全区）
- ✅ **短剧节奏规则包**：四层反转频率表、集尾卡点（断集场末镜停在悬念缺口最大处）、单集秒级结构、全剧位置节奏预设
- ✅ **一致性协议**：角色服装/道具数量位置/场景布局/站位/说话人-音频对应全锁定
- ✅ **连续剧情支持**："延续上一场"自动锚定前情状态，镜间入口/出口状态衔接
- ✅ **平台坑库**：可灵违禁词零容忍、Veo 反向框只认名词短语、豆包时长锁档等实测经验

## 使用手册

**新手先看 [USERGUIDE.md](USERGUIDE.md)**——从一句话剧情到发布成片的完整教程（安装→说人话→导出→即梦生成→剪映发布），含常见翻车自救表。

## 快速开始

把整个 `fenjing-storyboard/` 目录复制到你的 skills 目录：

```bash
# Claude Code
~/.claude/skills/fenjing-storyboard/

# DeepSeek Harness (DSH) 等其他 Agent
# 同样放到对应 skills 目录即可
```

然后直接说：

```
拆分镜：天台黄昏场，沈让质问合伙人周野账上少了三百万，周野平静
说出真相：那笔钱是给团队发的工资。素材：图片1沈让、图片2天台、图片6周野、
音频1周野声线、音频2沈让声线。台词：……
```

再说「导出即梦 / 导出可灵」即得对应平台提示词。

## 文件结构

```
fenjing-storyboard/
├── SKILL.md                                # 主技能文件（工作流+拆镜原则11条+分镜表规范+自检19查）
├── references/
│   ├── camera-language.md                  # 镜头语言词典（景别/运镜/对话模板/四维编码/竖屏9:16规则§十）
│   ├── duanju-rules.md                     # 短剧节奏规则包（四层反转频率/集尾卡点/全剧位置预设）
│   ├── platform-formats.md                 # 平台导出格式（即梦/可灵/Sora/Veo/JSON+坑库）
│   └── example-original.md                # 金标准案例（六镜拆解+双平台导出全文）
├── LICENSE
└── README.md
```

## 调研背书

本 skill 的架构与内容模块吸收自 GitHub 上实测验证的开源方案（2026-08 调研，193 个相关仓库横向对比）：

- [storyboard-artist](https://github.com/mwddmmde12-del/storyboard-artist) — 分镜表字段基线
- [seedance-prompt-skill](https://github.com/songguoxs/seedance-prompt-skill)（⭐2.7k）— @多模态引用语法
- [seedance2.0-prompt-skill](https://github.com/MapleShaw/seedance2.0-prompt-skill) — 相机四维编码
- [ai-shortfilm-prompts](https://github.com/jnMetaCode/ai-shortfilm-prompts) — 平台差异知识表
- [OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) — 即梦 8 段 SOP、敏感词预检
- [ai-storyboard-director-v5.2](https://github.com/62656456/ai-storyboard-director-v5.2) — 入口/出口状态连贯性链
- [Micro-Drama-Skills](https://github.com/zhaihao118/Micro-Drama-Skills) — 素材引用工程范本

另有四组方法论借鉴（非仓库，公开出版物/泄露文档/公开 newsletter/行业方法论，同样只借鉴思想未复制表达）：

- Walter Murch《In the Blink of an Eye》— 冲突裁决的牺牲顺序（拆镜原则 10）、信息完成即切（自检 15 查）；调研存档见 `references/research/murch/`
- 《How To Succeed In MrBeast Production》泄露内部手册（2024-09，公开可检索）— 第一镜法则（拆镜原则 9）与划走检查（自检 17/18 查）的注意力思维源流；调研存档见 `references/research/mrbeast/`（手册原文不随仓库分发，仅存引用与来源链接）
- PJ Ace（Genre.ai 创始人，AI 广告导演）公开 newsletter《PJ's Newsletter - AI Filmmaking》— 骨架槽位与反 AI 感词典（platform-formats.md §八/§九）、摄影师三问（SKILL.md Step 2）、生成失败改设计（踩坑区）；调研存档见 `references/research/pjace/`
- 中国短剧行业方法论主题蒸馏（2026-08，26 篇来源交叉验证：剧本超市/冯元良实训课/澎湃·听花岛专访/人民网《视听》/新闻与写作/四味毒叔等）— 集尾卡点（拆镜原则 11/自检 19 查）、四层反转频率表、竖屏 9:16 规则（camera-language.md §十）；调研存档见 `references/research/duanju/`（含综合报告 00-synthesis.md；投流/变现内容按边界全部排除）

> 以上项目各有其开源协议，本仓库未复制其代码或文档原文，仅在方法论层面（字段设计、流程顺序、平台行为知识）受其启发，并以自己的表述重新实现。感谢原作者们的公开分享。

## 声明

- 本项目为个人开源作品，与即梦/Seedance、可灵/Kling、Sora、Veo 及各平台官方**无关联、非官方**，平台名称仅用于描述兼容性
- 案例剧情（沈让×周野）为完全原创虚构，与任何真实人物、作品无关
- 使用本 skill 生成的视频内容请遵守各平台的内容规范与当地法律

## License

MIT
