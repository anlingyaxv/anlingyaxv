# 你好，我是 Evenplum 👋

白天折腾 AI 短剧，晚上折腾工具。

我的活儿说白了就一件事：**把「一个想法」变成「一条能发出去的竖屏短剧」**——写本子、定画风、拆分镜、配音混音，整条链路自己走一遍。走得多了，就把每一步踩过的坑整理成能复用的东西，顺手开源一部分。

---

## 最近在折腾什么

**竖屏短剧 / 漫剧的 AI 生产流水线。**

一条片子从零到能发，中间要过四道关，每一关都有各自的脾气：

| 关卡 | 在解决什么 | 最容易翻车的地方 |
| --- | --- | --- |
| 剧本 | 小说原文 → 分集执行稿 | 心理描写太多，拍不出来；台词一股 AI 味 |
| 视觉资产 | 定画风、出定妆、出空景 | 第 3 集的人和第 1 集不是同一张脸 |
| 分镜 | 剧本 → 九列分镜母表 → 视频提示词 | 越拍越乱，人物站位对不上 |
| 配音 | 音色锚点 → 逐句配音 → 混音 | 同一个角色两句像两个人 |

这四块我做成了一套跑在 [DeepSeek Harness](https://github.com/deepseek-ai) 上的技能，放在私有仓库里日常用。踩出来的实测数据挑了一部分公开，见下面。

---

## 公开的东西

### 🖼 [ShotFrame](https://github.com/anlingyaxv/shotframe) — 纯本地网页截图扩展

写文档、做教程、给客户看效果，天天要截图。用过的扩展要么保存时绕回自己的服务器取文件（站点一挂就 404），要么和 IDM 抢下载把 `.jpg` 改成 `.jfif`，要么整页截出来每屏顶上都重复一条吸顶导航。

烦了就自己写了一个：**截图 → 拼接 → 标注 → 导出，全在你本机浏览器里完成，一次网络请求都没有。** 断网也能截、断网也能存。

已经踩平的几个坑：飞书文档 / Notion / 语雀这类站点的内容不在 window 上滚，得自己找滚动容器；悬浮客服气泡要每屏重扫才摘得干净；导出直接写文件系统，不经过下载队列，所以永远不会和下载扩展打架。

MIT 许可，随便用。装法在 [README](https://github.com/anlingyaxv/shotframe#readme)，或者直接下 [Release](https://github.com/anlingyaxv/shotframe/releases)。

### 🎙 [voice-benchmarks](https://github.com/anlingyaxv/voice-benchmarks) — Breeze TTS 2 短剧配音实测

网上关于 TTS 的文章不少，但大多是「跑通了，效果很好」这种。真正要拿它配一整部剧，你需要知道的是：**cfg 设多少音色才不会飘、能不能变速对齐时长、instruction 写多细才不失控。**

这些没人写，我就自己量。挑几条结论：

- **cfg 2.5 比 4.0 稳得多**——同一角色两句的基频差从 1204.5 Hz 降到 22.8 Hz
- **不要变速**——0.88–1.15x 都会被听出来「不是同一个人」或「像快放」，对齐时长改用压停顿 + 补静音
- **instruction 越细，时长越失控**——删掉「重音/拖拍/顿住」这类技术词，一句从 8.80s 降到 5.20s
- **重音描述代价极高**——「咬得重」三个字，让 0.52s 变成 1.44s（+177%）
- **标点比 instruction 好用**——省略号能把 2.80s 拉到 4.32s，句号几乎无效

完整台账（含测试环境、逐条时长、H3 音频节点接口、YuE2 显存档位）：[benchmarks/verified-benchmarks.md](https://github.com/anlingyaxv/voice-benchmarks/blob/main/benchmarks/verified-benchmarks.md)

数据来自一台 RTX 5070 Ti 16GB 的机器，换硬件要重测。文档 CC BY 4.0，转载注明来源就行。

---

## 一点个人习惯

- **只信自己跑出来的数**。厂商参数和社区传闻都当参考，结论要自己量一遍。
- **先查有没有现成的**。有 167★ 的 ComfyUI 节点包，就别去搭 Python 环境。
- **硬约束写死，软偏好说清**。「必须 / 禁止」和「优先 / 一般」混着用，最后一定出问题。
- **改东西一次只改一个变量**。一口气改三处，出问题你都不知道是谁干的。

---

## 工具栈

`DeepSeek Harness` · `ComfyUI` · `MiniMax H3` · `Seedance` · `Seedream / 即梦` · `Nano Banana` · `Midjourney / Krea 2` · `Breeze TTS 2` · `YuE2`

---

## 找我

- GitHub: [Evenplum（@anlingyaxv）](https://github.com/anlingyaxv)
- 有问题直接开 Issue，比私信快

> Where possible begins.
