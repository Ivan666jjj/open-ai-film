# 开放 AI 电影计划 · Open AI Film

用开源协作的方式，做一部所有人一起做、也属于所有人的电影。

我们把这几年积累的 AI 影像工具链打开：剧本、分镜、角色设定、静帧、镜头、配音、配乐、混音，每一个环节都公开规范、公开进度、公开署名。任何人都可以贡献一个镜头、一句台词、一段声音，或者只投一票。

**项目主页**：https://ivan666jjj.github.io/open-ai-film/

## 作品墙

任何人的 AI 影像都可以提交上墙，不限于本项目出品的片子：

- 只要求：署名、明确授权、一句模型自述（写“其他/自研”也可以）。
- 提交入口：[提交作品](https://github.com/Ivan666jjj/open-ai-film/issues/new?template=submit-film.yml)；合入后出现在 [作品墙](https://ivan666jjj.github.io/open-ai-film/)。
- 数据在 [`data/films.json`](data/films.json)，一条 JSON 对应一张卡片。

## 认领中

- [Issue #1：认领《滞纳金》剩余 15 张静帧（S10c–S16b）](https://github.com/Ivan666jjj/open-ai-film/issues/1)

## 第一个样本

概念片 01《滞纳金》：1997 年录像带店，40 个 setup / 96 条 5 秒镜。设定、镜表与规范见 [concept-film](concept-film/)。

首支 [30 秒预告（720P）](https://ivan666jjj.github.io/open-ai-film/media/trailer-30s.mp4) 已上线：5 个镜头 + 片尾卡，全部由现有静帧经图生视频完成。

## 怎么参与

| 角色 | 做什么 | 入口 |
|---|---|---|
| 编剧 | 故事梗概、场景、台词 | Issue 模板 `story` |
| 美术 | 静帧、角色三视图 | Issue 模板 `still` |
| 分镜 | 把剧本拆成 5 秒一镜的镜表 | Issue 模板 `shotlist` |
| 视频 | 图生视频、超分、补帧 | Issue 模板 `clip` |
| 声音 | 配音、环境音、配乐 | Issue 模板 `audio` |
| 评审 | 看片、挑穿帮、投票 | Issue 模板 `review` |
| 翻译 | 中英双语字幕与配音 | Issue 模板 `i18n` |

每个镜头至少三票通过才进片。所有评审记录公开。

## 制作流程（参考栈，可替换）

以下只是我们在短剧里验证过的搭法，**不强制**；用别的模型、别的软件、纯实拍加 AI 后期都可以。

1. **剧本与分镜**：一镜一动作 + 一微反应，5 秒一镜。
2. **静帧**：Qwen-Image 3.0 Pro，多参考图、固定 seed、统一负向词。
3. **角色一致性**：定稿三视图 + 脸特写 / 侧身双参考。
4. **图生视频**：MiniMax H3 / Wan2.2，首帧 + 运动提示。
5. **口型**：U11 / LatentSync 后置，只做正脸特写。
6. **声音**：TTS 对白、ACE-Step 配乐、合成环境音。
7. **后处理**：超分 → 24fps → 双语字幕 → 混音（−16 LUFS）。

## 路线图

- **概念片**（3–5 分钟）：验证协作管线，先把一部短片完整做出来。
- **展映**：线上影展与短片节；国内平台发布按网络视听备案流程并加 AI 标识。
- **长片**：与持证制片机构合作，由对方作为申请主体完成备案与审查——本项目不自行发起。

## 合规与边界（重要）

- **不发起众筹、不承诺院线上映、不承诺任何经济回报。** 参与是贡献与署名，不是投资。
- 所有 AI 生成内容显著标注“AI 生成”，遵守《人工智能生成合成内容标识办法》。
- 素材须原创或明确授权；人物形象须取得本人同意，不使用真实公众人物肖像。
- 内容遵守法律法规与公序良俗；历史、民族、宗教题材从严评审。

## 许可

- 代码：MIT
- 文本与影像：CC BY-SA 4.0
- 音乐、配音：按各自授权单独标注

## 相关项目

- [两个字幕组式的 AI 短剧实践：两把黑伞](https://github.com/Ivan666jjj)（私有项目，方法论已写入本仓库文档）
- [数字人文门户](https://ivan666jjj.github.io/digital-humanities/)

---

# Open AI Film

An open, collaborative film project: scripts, storyboards, character sheets, stills, shots, voice, music and final cut — all built in public, with open specs and public credits. No crowdfunding, no box-office promises. Contributions are credited, not invested.

Start here: https://ivan666jjj.github.io/open-ai-film/
