# Music Agent：可复用的开源音乐软件调查

核查日期：2026-12-07。研究目标改为：先找到已有音乐创作软件，体验其真实工作流，再把 [项目交接](../../readme.md) 中的 Human Intent & Preference-driven Agentic Systems 加入合适的软件。当前暂停继续扩展自研架构。

本轮检查了 GitHub 仓库、许可证、发行记录及关键源代码；没有安装运行、试听生成结果或租用服务器。下文的“已实现”指存在相连的实现代码，不表示已通过运行与质量验收。没有按 star 数量判断成熟度。

**先看这三个项目：Yovoice、YuE2 Studio、Sonora Studio。** 三者分别提供较完整的 Agent 交互、版本比较与反馈、云 GPU 音乐工作台。APEXFlow 适合专门研究浏览器哼唱录音到生成的路径；AI Music Studio 适合参考聊天助手操作音乐工程。

| 项目 | 已有的软件基础 | 语音、哼唱与交互的实际含义 | 对个人开发者的适配判断 |
| --- | --- | --- | --- |
| [Yovoice](https://github.com/leemysw/yovoice) | 桌面音乐工作台、聊天助手、工具调用、作品与生成记录、明确偏好记忆；另有 CLI、HTTP/MCP 服务 | 浏览器录音组件将哼唱送入 SheetSage2 转谱，再用于 YuE2；聊天助手能修改作品并发起生成。未验证同一录音中口述与哼唱自动分流 | 最接近希望建立的 Agent 使用体验。桌面产品与远程生成服务都有基础，但桌面整套工作流能否直接连接云端还要核验 |
| [YuE2 Studio](https://github.com/timoncool/YuE2-Studio) | React/Tauri、Rust 服务、SQLite、曲库、A/B 比较、偏好版本、评分、MCP；兼容 ACE-Step 路径 | 原生麦克风录 WAV、哼唱转谱、参考与作品回送。已有素材录入，不等于口述命令对话 | 最适合研究如何把用户选择变成反馈与长期记忆。原生录音依赖客户端设备，不能把整个桌面服务搬到云端后就认为用户能录音 |
| [Sonora Studio](https://github.com/barbarabax/sonora-studio) | Node/Web 工作台、曲库、音频编辑、分轨、混音与母带；已有 RunPod/Vast.ai 接入路径 | Mixer 可以录麦克风；参考音频可转谱后用于 YuE2。歌词助手和参考分析不等于完整多轮 Agent 对话 | 最值得先验证云 GPU 与网页工作台组合。云 worker 仍需部署，仓库没有提供一键可用的 RunPod 容器镜像 |
| [APEXFlow](https://github.com/FrancoCotter/APEXFlow) | React/Vite、Express、SQLite、ACE-Step 生成、曲库与参考上传 | 麦克风录音实际变成 WAV 源音频，进入 cover。快捷录音路径跳过转写并强制器乐，不会把说出的要求理解成指令 | 哼唱输入的直接参考。作者定位为本地个人 fork；云端部署和上游许可来源仍需核验 |
| [AI Music Studio](https://github.com/pierrecinema/ai-music-studio) | Windows 桌面 DAW、AI Chat、多轮工具调用、音乐生成和多轨录音 | 助手能操作工程；另有麦克风录音、歌词对齐、源音频 cover。目前查到的这些功能分别有入口 | 适合参考“对话驱动音乐编辑”。整体比网页创作页重，Windows 桌面定位与云 Web 产品有距离 |

这里区分四件事：口述指令转成文字、把哼唱作为旋律素材、上传参考歌曲、给作品添加录音轨道。四者不能互相代替。本轮在上述候选中，均未找到足以证明“同一录音中先说要求、再哼唱、再口述修改，自动理解并连续制作”已经完整可用的证据。

**1. Yovoice：优先体验 Agent 如何参与创作。**

它的聊天助手有具体的作品操作工具，可以写歌词、调整创作内容和启动生成。助手上下文会带入当前作品、选择范围、模型状态及记住的偏好；可配置 Qwen、DeepSeek、OpenAI、Anthropic 等提供商或兼容接口。这比单独给模型写一个 prompt 更接近我们要借用的应用基础。[助手说明](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/docs/ai.md)

源码中的哼唱路径可以追到实际处理：`getUserMedia / MediaRecorder` 录音 → WAV → `coverMelodyFile` → `melody.cover` → SheetSage2 转为 ABC 乐谱 → 保留旋律谱供后续 YuE2 生成。它并没有仅把录音当附件挂在界面上；转谱与旋律保持的质量仍要试听。[录音](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/web/src/features/music/use-hum-recorder.ts) · [录音回调](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/web/src/features/music/melody-score.tsx#L120-L125) · [上传调用](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/web/src/shared/lib/client.ts#L68-L73) · [转谱实现](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/internal/workbench/melody.go#L119-L170)

它已经有 `remember_preference` 和 `forget_preference`，会保存用户明确说出的长期偏好并注入后续上下文。当前所查实现主要是偏好文本的保存、去重与删除。因此我们的新增价值应放在反馈证据、偏好置信度、单曲要求与长期口味的区别、跨项目变化，以及这些信息如何影响下一次创作，而不是重新实现一遍简单“记住我喜欢什么”。[记忆工具与持久化](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/internal/workbench/assistant_agent.go) · [上下文注入](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/internal/workbench/assistant_prompt.go)

部署上有不依赖桌面窗口的 CLI 和 HTTP/MCP 远程服务，可作为云端生成候选；这不代表整套桌面 UI 已经是可公开托管的多用户网页产品。主仓库为 Apache-2.0，实际音乐引擎和权重需要分别选择，尤其这里的哼唱路径涉及 SheetSage2 与 YuE2。[远程服务](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/docs/api.md) · [CLI](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/docs/cli.md) · [代码许可](https://github.com/leemysw/yovoice/blob/adca8619fd5670e0698958fe4151ab4ad6765430/LICENSE)

**2. YuE2 Studio：优先研究现成反馈如何接入偏好学习。**

这个软件已有我们需要反复使用的产品部件：录音、作品库、同位置 A/B 试听、喜欢、评分、偏好版本，以及生成参数和作品关系。数据库保存 `generation_settings`、`replay_request`、`engine_id` 等记录，MCP 已提供生成和偏好版本选择等工具。[比较界面](https://github.com/timoncool/YuE2-Studio/blob/main/app/components/PlaylistTakeComparison.tsx) · [曲库与反馈存储](https://github.com/timoncool/YuE2-Studio/blob/main/crates/music-server/src/library.rs) · [MCP 工具](https://github.com/timoncool/YuE2-Studio/blob/main/crates/music-server/src/mcp.rs)

这些入口很适合增加“为什么更喜欢 A”“这是只针对这首歌还是长期偏好”“下次生成应改变什么”。现有选择和评分可以作为偏好学习的证据起点，但不应直接把喜欢某个成品解释成喜欢其中每个音乐特征。

录音通过 Rust `cpal + hound` 生成 WAV，使用运行客户端的麦克风。保留本地录音客户端、将生成放到云端，是需要验证的部署方向。项目还提供 OpenRouter 适配，但不能据此认为所有音乐生成与编辑能力都有现成云 API。[录音实现](https://github.com/timoncool/YuE2-Studio/blob/main/crates/music-server/src/mic.rs) · [音乐转谱请求](https://github.com/timoncool/YuE2-Studio/blob/main/app/services/transcription.ts) · [OpenRouter](https://github.com/timoncool/YuE2-Studio/blob/main/crates/music-server/src/providers/openrouter.rs)

主代码 MIT，仓库同时声明附带的 AGPL 组件和模型各自条款。它支持 ACE-Step 路径，不必因为产品名叫 YuE2 就固定使用全部 YuE2 依赖。旧的同作者 ACE-Step-Studio 已迁往此项目。[许可与项目说明](https://github.com/timoncool/YuE2-Studio#license)

**3. Sonora Studio：优先验证云 GPU 上的网页创作流程。**

它已有音乐生成、曲库、编辑、分轨、混音、母带和生成服务设置。README 给出了本地 ComfyUI、RunPod Serverless、Vast.ai 已有实例等路径，与租 GPU 的条件较吻合。不过 RunPod 路径需要自己准备 worker 和镜像、下载模型、配置持久存储，不能描述成点一下就能使用。[部署说明](https://github.com/barbarabax/sonora-studio)

麦克风录音目前查到的是 Mixer 中添加录音轨道；参考音频进入 SheetSage2 → ABC → YuE2 是另一条路径。不能把这两个入口自动合并成已完成的“口述并哼唱创作”。[Mixer 录音](https://github.com/barbarabax/sonora-studio/blob/45cc16df0b5c26f56951d97371e10f88b007917b/public/mixer-ui.mjs#L297-L320) · [音频转谱](https://github.com/barbarabax/sonora-studio/blob/45cc16df0b5c26f56951d97371e10f88b007917b/server.mjs#L2302-L2357)

可继承其网页工作台和云生成接入，再接入意图解析、对话工具与反馈记忆。其 LoRA 训练功能是可选功能，本项目不需要采用。代码为 MIT，第三方模型许可独立。[代码许可](https://github.com/barbarabax/sonora-studio/blob/main/LICENSE) · [模型说明](https://github.com/barbarabax/sonora-studio/blob/main/LICENSES-AND-RESPONSIBILITY.md)

**4. APEXFlow 与 AI Music Studio：针对性学习交互代码。**

APEXFlow 的麦克风路径最直接：录音转 WAV 后作为 source，进入 ACE-Step cover。当前快捷路径明确 `transcribe: false`，并强制器乐；另一条参考上传路径才会可选调用 Whisper 提取歌词。因此现有入口适合验证哼唱到器乐草稿，口述要求仍需独立处理。[录音与生成](https://github.com/FrancoCotter/APEXFlow/blob/cd66e50d5e429f36fa3a5961c81ef072ff59c310/components/CreatePanel.tsx#L1724-L1924) · [参考转写](https://github.com/FrancoCotter/APEXFlow/blob/cd66e50d5e429f36fa3a5961c81ef072ff59c310/server/src/routes/referenceTrack.ts#L344-L375)

APEXFlow 有 MIT LICENSE，但 README 说明其源自 fspecii/ace-step-ui，并称沿用原仓库许可；本轮在该上游完整目录树中未找到 LICENSE/COPYING。需要补清上游许可来源，不能仅靠 fork 中新增的许可证判断全部代码来源。作者将其定位为本地个人 fork，最近所查默认分支提交为 2026-08-25。[项目来源与定位](https://github.com/FrancoCotter/APEXFlow) · [LICENSE](https://github.com/FrancoCotter/APEXFlow/blob/main/LICENSE) · [上游](https://github.com/fspecii/ace-step-ui)

AI Music Studio 的 AI Chat 有多轮历史和工具循环，可以生成音频、操作 DAW 工程；麦克风和 ACE-Step source cover 也有实现。它适合学习“聊天不是只输出文字，而是真的改变作品”的组织方式。软件是 Windows 桌面 DAW，主代码 GPL-3.0，不能直接视为一个轻量云网页模板。[聊天工具循环](https://github.com/pierrecinema/ai-music-studio/blob/d1f23667d679dfdf22cd5ff9a621a971db8222ac/apps/server/api/routes/ai_chat.py#L110-L159) · [麦克风](https://github.com/pierrecinema/ai-music-studio/blob/d1f23667d679dfdf22cd5ff9a621a971db8222ac/apps/desktop/src/renderer/src/audio/engine.ts#L1144-L1186) · [源音频生成](https://github.com/pierrecinema/ai-music-studio/blob/d1f23667d679dfdf22cd5ff9a621a971db8222ac/apps/server/api/routes/music_gen.py#L1124-L1149) · [代码许可](https://github.com/pierrecinema/ai-music-studio/blob/main/LICENSE)

**其余项目的定位。**

| 项目 | 本轮判断及依据 |
| --- | --- |
| [JammingPT](https://github.com/JasperBusschers/jammingpt) | 有 Web Speech API 口述输入、录音和 Claude 驱动的 Strudel/DAW 交互；适合学习语音到交互编曲。输出路线偏代码编曲，不等于完整中文流行歌生成。代码 AGPL-3.0。[语音入口](https://github.com/JasperBusschers/jammingpt/blob/d1409cc1a269a74349de053d3611f2d629728f49/web/studio.html#L571-L600) |
| [YouAndOrchestra](https://github.com/shibuiwilliam/YouAndOrchestra) | MIT；A/B、时间标注、MIDI/WAV、迭代目录和偏好结构值得学习。官方 STATUS 明确偏好学习与 perception 尚未接入默认循环，不能当已完成的长期学习产品。[状态说明](https://github.com/shibuiwilliam/YouAndOrchestra/blob/main/docs/STATUS.md) |
| [Setloom](https://github.com/appautomaton/setloom) | AGPL-3.0-only；音频分析、转谱、分离和可编辑音乐源码工具可复用，没有现成录音聊天产品。2026-11-09 已删除 ACE-Step 生成实验。[删除记录](https://github.com/appautomaton/setloom/commit/87ef1e9f9fb67d0340c637ea6cd8033a6e28d18c) |
| [Microsoft MusicAgent](https://github.com/microsoft/muzic/tree/main/musicagent) | MIT；有 Gradio 文本聊天、音频上传和工具路由，但 muzic 仓库已归档，MusicAgent 代码和默认依赖较旧。上传只保存文件，随后依赖文字触发处理，Whisper 不是已接通的口述命令入口。[交互代码](https://github.com/microsoft/muzic/blob/main/musicagent/gradio_agent.py) |
| [ACE-Step 官方 Gradio](https://github.com/ACE-Music/ACE-Step-1.5) | 适合作为云 GPU 生成、Remix/Repaint 与结果回送的验证对照；它不是面向普通用户的完整聊天和偏好记忆产品。[结果回送](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/ui/gradio/events/results/audio_transfer.py) |

**把设计范式加进去，应接在现有工作流上。**

| 原有设计 | 优先接入现成软件的位置 |
| --- | --- |
| Human Understanding | 聊天输入、录音处理和当前作品上下文；将“要求”和“音乐素材用途”绑定起来 |
| Agent Decision | 已有助手工具调用或 MCP；让计划实际操作生成、修改、试听与比较工具 |
| Domain Harness | 保留软件已有的生成适配器、转谱、分轨、编辑和音频文件管理 |
| Evaluation | 使用既有播放器和版本比较，加入意图、旋律保持、技术质量的可回听判断 |
| Human Feedback Loop / Human Memory | 将选版本、改参数、喜欢与自然语言反馈保存为有来源的事件；检索相关偏好参与下一轮 |

这些改造以应用代码、数据库、现成模型推理和大模型 API 为主，不要求自行训练或微调模型。新能力能否达到目标，仍取决于所选软件和生成后端的实际表现。

**下一步验证顺序。**

1. 先体验 Yovoice 原有的“说要求 → 助手操作 → 试听 → 修改 → 明确记住偏好”，评估普通用户是否能顺畅完成创作。
2. 用 YuE2 Studio 体验“同一素材 → 两个版本 → 同位置比较 → 选择及评分”，确定哪些反馈交互值得继承。
3. 用 Sonora 验证租用 GPU 的生成与保存路径；如果产品最终确定为云端 Web，优先评估它作为整体底座。APEXFlow 作为哼唱 cover 的较直接对照。
4. 记录实际启动成本、维护负担、中文与哼唱表现，再选择一个主仓库。混合语音输入和长期偏好学习作为具体增量实现，不把多个完整软件强行拼在一起。

本轮没有创建云资源、下载模型、修改上述开源仓库或测量生成成本。最终底座尚未定案；现有项目交接保留为产品目标，后续方案根据试用证据调整。
