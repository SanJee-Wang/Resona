# Music Agent 技术与竞品核查

核查更新于 2026-12-07。依据为官方接口、代码、模型卡、论文和产品公开页面。本轮没有运行模型、测量本项目的运行表现、登录体验竞品或完成商用依赖审查。

对应文档为[项目交接](../../readme.md)、[总体设计](../architecture/music-agent-design.md)和[MVP 实施路线](../roadmap/mvp-plan.md)。

## 1. 选型结论

- **ACE-Step 1.5 是生成适配器的首选验证对象。** REST 异步任务和源音频参数有代码依据。中文演唱、哼唱保留、局部修改、长曲结构与音质都要用真实样本验收。
- **YuE2 是谱面可编辑、重新渲染的验证对象。** 有公开模型、Python 接口和分开的权重许可。企业商用要另外确认授权。局部编辑需要同时验证目标乐段和应保留的内容。
- **Music Flamingo 保留为有许可的研究对照。** 产品设计仍需要风格、情绪、人声、乐器、旋律和结构分析。分工明确的 MIR 工具和经许可的音频语义模型共同提供证据。
- **Tunee 已公开列出哼唱转歌，Loudly 已公开演示候选比较与按反馈修改。** 差异化假设聚焦可追溯的偏好证据、主动探索和跨项目记忆带来的收益，交给对照试验验证。

## 2. 核心模型九项状态

“官方标注”描述上游材料中的具体版本。“待实测”表示本项目尚无运行证据。许可状态按代码、权重和部署用途分别登记。

### ACE-Step 1.5

| 核查项 | 截至本轮的结论 |
| --- | --- |
| 权重 | Hugging Face 主模型卡公开下载入口。选定的生成模型、语言模型和辅助权重仍需分别固定 revision。 [主模型卡](https://huggingface.co/ACE-Music/Ace-Step1.5) |
| 代码与权重许可 | 仓库代码为 MIT，主模型卡也标注 MIT。附属模型和运行依赖另列。 [代码许可](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/LICENSE) [权重卡](https://huggingface.co/ACE-Music/Ace-Step1.5) |
| 商用状态 | 仓库和主权重的 MIT 标注支持继续选型。目标部署的依赖、分发方式和上传素材权利尚待核查。 [代码许可](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/LICENSE) [权重卡](https://huggingface.co/ACE-Music/Ace-Step1.5) |
| 中文 | REST 文档列出 `vocal_language=zh`，音乐人指南列出普通话与粤语。字词可辨认程度和风格稳定性待实测。 [REST 文档](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/API.md) [音乐人指南](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/ace_step_musicians_guide.md) |
| 本地部署 | 安装文档列有本地安装和运行方式，Python 3.11 至 3.12，推荐 CUDA，也列出其他后端。 [安装文档](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/INSTALL.md) |
| 硬件 | 安装表列出 DiT-only 模式至少 4 GB 显存，LLM 加 DiT 至少 6 GB。选定变体、任务长度、offload 与并发下的占用待测。 [安装文档](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/INSTALL.md) |
| 速度 | 本项目未测。官方最低配置不能用于推算首段播放时间或等待时间。 |
| SDK 或 API | 提供 Python 和 REST 文档，REST 提交、查询和下载路由有实现。先以 REST 封装固定版本。 [Python 接口](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/INFERENCE.md) [REST 文档](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/API.md) [路由注册](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/api/route_setup.py) |
| 控制和编辑 | 文档列出 text2music、cover 和 repaint。旋律保留、歌词适配、完整歌曲和局部修改外的音频保持均待验证。 [官方教程](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/Tutorial.md) |

### YuE2

| 核查项 | 截至本轮的结论 |
| --- | --- |
| 权重 | 官方仓库 main 为 YuE2，原 YuE 保存在 `YuE-v1` 分支。公开发布 YuE2-3B、默认 YuE2-Vae 和基准用 YuE2-Vae-legacy。 [官方仓库](https://github.com/multimodal-art-projection/YuE) [3B 模型卡](https://huggingface.co/m-a-p/YuE2-3B) [默认 VAE](https://huggingface.co/m-a-p/YuE2-Vae) [旧 VAE](https://huggingface.co/m-a-p/YuE2-Vae-legacy) |
| 代码与权重许可 | 原创运行时代码和 Skill 为 Apache-2.0。3B 与两套 VAE 权重为 CC BY-NC 4.0，分开列出第三方通知。 [代码许可](https://github.com/multimodal-art-projection/YuE/blob/main/LICENSE) [权重许可](https://github.com/multimodal-art-projection/YuE/blob/main/MODEL_LICENSE) [Skill](https://github.com/multimodal-art-projection/YuE/blob/main/skills/yue2-music/SKILL.md) |
| 商用状态 | 发布方另授个人创作者在规定条件下变现产物的权限。此授权限个人创作，企业商业使用模型权重需要另行联系权利方。Cover 路径用到的 SheetSage2 单独标注 CC BY-NC 4.0。 [权重许可](https://github.com/multimodal-art-projection/YuE/blob/main/MODEL_LICENSE) [SheetSage2 模型卡](https://huggingface.co/m-a-p/SheetSage2) |
| 中文 | 模型卡标注中文和英文。产品中的中文歌词、咬字、换词和哼唱转谱待实测。 [3B 模型卡](https://huggingface.co/m-a-p/YuE2-3B) |
| 本地部署 | 官方快速开始列出 Linux、Python 3.12 和 BF16 CUDA。权重可在首次运行下载。Cover 示例另用 SheetSage2 将源录音转为 ABC 谱。 [安装和 Cover 示例](https://github.com/multimodal-art-projection/YuE) |
| 硬件 | 官方快速开始建议 24 GB NVIDIA 显存。模型卡的特定长上下文测试峰值约 14.08 GiB，需要结合具体模式和主机内存估算。 [快速开始](https://github.com/multimodal-art-projection/YuE#quick-start) [资源测试](https://huggingface.co/m-a-p/YuE2-3B) |
| 速度 | 模型卡报告 RTX 4090 24 GB 的 full 模式在 32 次暖运行中，平均约 71 秒生成约 215 秒音频。口径不含首次寻址与保存，本项目未复测。 [速度测试](https://huggingface.co/m-a-p/YuE2-3B) |
| SDK 或 API | 发布 Python `YuE2Pipeline` 和 CLI。源码的计划对象可保存 ABC、请求和产物校验记录。本轮未核验可作为产品依赖的 YuE2 官方稳定 REST 合约。 [Pipeline 源码](https://github.com/multimodal-art-projection/YuE/blob/main/src/yue2/pipeline.py) [Python 和 CLI 用法](https://github.com/multimodal-art-projection/YuE#quick-start) |
| 控制和编辑 | `cot="full"` 生成可编辑旋律与和声计划，`cot="melody"` 可用旋律谱加自由伴奏，`cot="off"` 直接根据歌词和风格生成。用 ABC 改局部谱面后重新渲染。修改范围之外的听感与波形保持仍需独立测试。 [编辑示例](https://github.com/multimodal-art-projection/YuE#edit-a-composition) [技术论文](https://arxiv.org/abs/2609.33757) |

### Music Flamingo

| 核查项 | 截至本轮的结论 |
| --- | --- |
| 权重 | NVIDIA 发布 `music-flamingo-2601-hf`，模型卡标为 8B、BF16 Safetensors。 [权重卡](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 代码与权重许可 | 自托管示例通过 Transformers 加载，上游 Transformers 为 Apache-2.0。Music Flamingo 权重适用 NVIDIA OneWay Noncommercial License。所选推理代码版本、相关 Qwen 条款及完整依赖单列核查。 [Transformers 代码许可](https://github.com/huggingface/transformers/blob/main/LICENSE) [推理示例和权重许可](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 商用状态 | NVIDIA 将该版本标为仅限非商业研究。生产语义理解需选可用于目标用途的模型或获得另行许可。 [模型许可](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 中文 | 模型卡语言标为英文。中文歌词、中文提问和中文产物的准确性待实测。 [模型卡](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 本地部署 | 模型卡提供 PyTorch 与 Transformers 自托管示例。音频和文字可作为联合输入。 [推理示例](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 硬件 | 模型卡列 Linux、NVIDIA A100 和 H100，推理测试使用 A100 80 GB。其他设备最低配置待验证。 [模型卡硬件说明](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 速度 | 官方列出 Flash Attention 2、SDPA 等优化选项。本项目没有测短片段、整首歌和并发时延。 [模型卡优化说明](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| SDK 或 API | Python 示例使用 `AutoProcessor` 和 `MusicFlamingoForConditionalGeneration`。本轮未选定托管 API。 [Python 用法](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 控制和编辑 | 输出音乐描述和问答，可分析和声、结构、音色及歌词等。模型是理解能力候选。编辑交给生成后端，分析的精准度和证据时间范围另行评估。 [模型卡](https://huggingface.co/nvidia/music-flamingo-2601-hf) [研究论文](https://arxiv.org/abs/2511.10289) |

### 其他模型的适用范围和状态

| 候选 | 权重、代码与商用状态 | 中文、本地运行、硬件和速度 | 接口和能力边界 |
| --- | --- | --- | --- |
| LAION CLAP | 仓库代码和官方代码所指向的权重仓均标 CC0-1.0。锁定具体 checkpoint 后复核。 | 有本地 Python 路径和面向音乐的权重。中文标签、中文音乐相似度、CPU 和 GPU 性能待测。 | 音频和文本向量可用于相似度、风格或乐器标签候选。分数须用领域样本校准。歌词转写、段落定位和音频编辑由专用工具处理。 [代码许可](https://github.com/LAION-AI/CLAP/blob/main/LICENSE) [权重仓](https://huggingface.co/lukewys/laion_clap) [加载接口](https://github.com/LAION-AI/CLAP/blob/main/src/laion_clap/hook.py) |
| All-In-One | 代码为 MIT，Harmonix 权重仓也标 MIT。部署前核对分离后端、具体权重文件及运行依赖。 | PyTorch 本地 CPU 或 CUDA。作者报告 RTX 4090 配指定 CPU 的 33 分钟样本约 73 秒。中文风格、短乐段和本项目时延待测。 | Python 和 CLI 输出 BPM、拍点、下拍、时间边界与主歌、副歌、桥段等标签。结果是估计，歌词、情绪与旋律转谱另行处理。 [代码许可](https://github.com/mir-aidj/all-in-one/blob/main/LICENSE) [权重仓](https://huggingface.co/taejunkim/allinone) [加载源码](https://github.com/mir-aidj/all-in-one/blob/main/src/allin1/models/loaders.py) [工具文档](https://github.com/mir-aidj/all-in-one) [论文](https://arxiv.org/abs/2307.16425) |
| HeartMuLa 和 HeartCodec | 公开 HeartMuLa-oss-3B、HeartCodec-oss。heartlib 公告标注代码及关联权重转为 Apache-2.0，实际组合和商用配置再核对。 | 发布方提供多语言生成和本地安装。中文咬字、目标显存、速度和长曲稳定性待测。 | heartlib 有从歌词和标签生成的本地示例。另有 MuLaCover 的参考音频或 MIDI 路径。在线 Studio 的换词、局部编辑不能沿用为开源 3B 的能力结论。 [heartlib](https://github.com/HeartMuLa/heartlib) [3B 模型卡](https://huggingface.co/HeartMuLa/HeartMuLa-oss-3B) [MuLaCover](https://github.com/HeartMuLa/MuLaCover) |
| HeartTranscriptor | 公开权重和 heartlib 代码标 Apache-2.0。正式组合仍需审查。 | 模型卡标多语言。中文歌词准确率、混音和分离人声的差异、硬件速度待测。 | 本地 CLI 转录歌词。上游说明训练使用分离人声，建议先分离再转录。用于歌词对齐和误差估计。 [权重卡](https://huggingface.co/HeartMuLa/HeartTranscriptor-oss) [使用说明](https://github.com/HeartMuLa/heartlib/blob/main/examples/README.md#lyrics-transcription) |
| DiffSinger | 官方源码 MIT，有公开示例 checkpoint。每个声库、声码器与训练素材的发布条款分开核对，商用范围待确认。 | 论文使用普通话数据，仓库有中文乐谱人声推理示例。本地硬件、速度和选定音库兼容待测。 | 研究代码接收乐谱条件合成歌声，可作为独立人声路径。整曲伴奏、混音及对现有混音的局部编辑由其他组件处理。 [代码许可](https://github.com/MoonInTheRiver/DiffSinger/blob/master/LICENSE) [推理示例](https://github.com/MoonInTheRiver/DiffSinger/blob/master/docs/README-SVS.md) [论文](https://arxiv.org/abs/2105.02446) |
| Demucs | 原仓库代码 MIT 并提供预训练模型。作者指向维护有限的 fork。按选定 checkpoint 核对权重和分发条款。 | 有本地 CLI。中文歌曲的分离质量、CPU 和 GPU 耗时待测。 | 常用模型估计人声、鼓、贝斯和其他伴奏。只作分析与后处理的分轨候选，评估串音、伪影和单轨误判。 [原项目与权重说明](https://github.com/facebookresearch/demucs) [维护 fork](https://github.com/adefossez/demucs) |
| Essentia | 核对库本身的授权与算法依赖。MTG 预训练模型官方标注 CC BY-NC-SA 4.0，并提供另行授权路径。 | 可通过 C++ 或 Python 本地运行，模型路径需要对应推理运行时。中文样本的标签和资源待测。 | 基础描述符、风格和情绪等模型按具体算法评估。模型分数和输出许可均逐项核对。 [库许可](https://essentia.upf.edu/licensing_information.html) [模型与权重](https://essentia.upf.edu/models.html) |

## 3. ACE-Step 接口和哼唱长度

原生 API 以 `POST /release_task` 提交，以 `POST /query_result` 查询，以 `GET /v1/audio` 下载。服务入口调用 `configure_api_routes` 注册相应路由，请求模型包含 `prompt`、`lyrics`、`seed`、`audio_duration`、`batch_size`、`reference_audio_path`、`src_audio_path` 和 `task_type`。接入前记录 commit，并对真实服务测试响应和失败路径。 [原生 API](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/API.md) [服务入口](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/api_server.py) [路由](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/api/route_setup.py) [请求模型](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/api/http/release_task_models.py)

- `reference_audio` 提供全局音色、混音和演奏风格的条件，教程说明会汇总时间维度。风格参考也可以先分析，由用户和 Agent 确认哪些特征进入 MusicSpec。 [音频条件教程](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/Tutorial.md)
- 哼唱保留路径将用户确认的片段作为 cover 的 `src_audio` 源条件。所查推理代码将 cover 的 `audio_duration` 置空，再按加载的源波形决定长度。文字路径的 API 时长参数和 20 至 40 秒原型目标不适用于这条默认等长路径。 [音频条件教程](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/Tutorial.md) [推理代码](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/acestep/inference.py)
- 等长草稿仍需验证可用的输入下限、裁切后的实际时长、旋律相对节奏和主要乐句。短哼唱延长、加歌词、无词编配及用户原音色是否被带入，分别验收，保留已确认的原录音版本。`audio_cover_strength` 是生成参数，其数值不代表旋律的保留比例。 [参数文档](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/API.md)
- Repaint 提供局部任务候选。验证时同时检查目标时间区间的变化、区间外可听变化和边界衔接。YuE2 的谱面重渲染作为另一条验证路径。 [ACE-Step 编辑教程](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/Tutorial.md) [YuE2 编辑示例](https://github.com/multimodal-art-projection/YuE#edit-a-composition)

## 4. 音乐理解保留全部分析维度

可先落地可复查的测量结果，再以适用许可的语义模型、专项工具和人工标注补全。两类结果都绑定音频版本、方法、时间区间和可回听证据。分析和用户偏好确认分别记录。

| 交接能力 | 实现候选 | 验证边界 |
| --- | --- | --- |
| 节奏、BPM、能量变化 | librosa 节拍、RMS 和频谱特征，All-In-One 交叉检查拍点与下拍。 | RMS、响度和主观情绪分开记录。用固定曲目检查半速、倍速和变拍误差。 [librosa 节奏](https://librosa.org/doc/0.11.0/beat.html) [特征](https://librosa.org/doc/0.11.0/feature.html) [结构工具](https://github.com/mir-aidj/all-in-one) |
| 风格、情绪 | 许可允许的语义问答模型，结合 CLAP 标签相似度、人审标签和用户明确描述。Music Flamingo 可作有授权的研究基线。 | 在中文与目标曲风验证标签覆盖、弱证据和冲突。标签及向量分数不直接升为确认偏好。 [CLAP](https://github.com/LAION-AI/CLAP) [Music Flamingo](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 乐器、人声特征和编曲复杂度 | 分轨辅助定位，结合语义标注、分层能量与实际试听。 | 检查同类乐器误判、混音串音、人声效果和配器随时间变化。复杂度采用明定的规则和人工校准。 [Demucs](https://github.com/facebookresearch/demucs) [Music Flamingo](https://huggingface.co/nvidia/music-flamingo-2601-hf) |
| 主旋律、和声与哼唱 | 单声部哼唱可先用 `librosa.pyin` 得到基频、发声标记和发声概率。复杂音乐使用分离后的候选、chroma 和有许可的转谱能力复核。 | pYIN 的发声概率是帧级输出，单声部估计不足以判定复杂混音主旋律。参考音乐与哼唱分别设样本。 [pYIN](https://librosa.org/doc/0.11.0/generated/librosa.pyin.html) [chroma](https://librosa.org/doc/0.11.0/feature.html) [SheetSage2](https://huggingface.co/m-a-p/SheetSage2) |
| 主歌、副歌、桥段与整曲结构 | All-In-One 提供时间边界与功能标签。结合同主题重复、人审及合规语义模型核查。 | 在不同结构和语言上测边界误差。输入短片段时允许未能判定整曲结构。 [结构分析模型及标签](https://github.com/mir-aidj/all-in-one) |
| 中文歌词和语义 | HeartTranscriptor 产生转录候选，与歌词对齐后计算约定指标。音乐语义理解另做测试。 | 重复、拖音、咬字、伴奏串音和非词音节单列。以人工复核评估遗漏和错字。 [歌词转录用法](https://github.com/HeartMuLa/heartlib/blob/main/examples/README.md#lyrics-transcription) |

完整语义输出在需求和验收中保留。研究阶段用经确认有权运行的模型建立样例和评估集。产品上线前用可用于目标场景的语义模型，或能够达到同一验收目标的专项工具组合。许可禁用某一实现时，为对应能力保留测试入口和待验证状态。

可在同一批标注样本上验证 Qwen2.5-Omni-7B 与 MIR 组合。模型卡标注 Apache-2.0 并提供音频输入示例。它需要针对音乐风格、情绪、结构、乐器、人声和中文问答分别过门槛，再决定能承担哪些语义字段。 [候选模型卡](https://huggingface.co/Qwen/Qwen2.5-Omni-7B)

### 4.1 口述与哼唱混合录音的新增验证要求

同一录音可以同时包含创作指令、口述或唱出的歌词、哼唱及后续更正。此项属于 V0.1，处理设计见[总体设计第 1.3 节](../architecture/music-agent-design.md#13-同一录音中的口述与哼唱)。2026-12-07 补查官方文档后，首选验证“整段音频理解 API、口述时间辅助与原音裁切”的组合。以下是已核查接口与待验证方案，本项目尚未调用这些 API 或运行相关模型。

| 候选与定位 | 官方提供的能力 | 本项目如何使用及验证 |
| --- | --- | --- |
| Qwen-Omni API，首选理解候选 | 当前文档使用 `qwen3.8-omni-flash`，通过 `input_audio` 接收原音频，输出文本。提供转写、意图提取及声音事件起止时间的提示词用法。JSON Mode 保证 JSON 格式，不保证字段满足 schema。 [官方接入与提示词](https://help.aliyun.com/zh/model-studio/qwen-omni) | 整段输入，要求输出制作要求、各段用途、候选时间范围与更正关联。时间范围为模型预测；本项目尚无中文口述与哼唱混合场景的准确率。程序校验字段、时间范围、归属和未决项。 |
| Qwen-ASR API，口述定位辅助 | `qwen3-asr-flash-filetrans` 通过 DashScope 异步文件转写返回句级时间戳；`enable_words=true` 可返回中文等语言的字词级结果，`begin_time/end_time` 以毫秒表示。 [HTTP API](https://help.aliyun.com/zh/model-studio/qwen-asr-api-reference) | 校对口述与否定词出现位置，辅助复核候选边界。时间戳单位不代表同等定位精度；无转写区间可能是哼唱、静音或噪声，不能直接全部取作旋律。 |
| Gemini 音频理解 API，对照候选 | 官方支持原音频问答、转写、音乐情绪分析和按时间片段分析，并展示结构化输出。 [音频理解文档](https://ai.google.dev/gemini-api/docs/audio) | 使用相同录音和输出约定，与首选候选比较意图、片段定位和前后指代。公开能力不等于已通过本项目的哼唱识别与切点验收。 |
| FFmpeg，原音裁切 | `atrim` 可按起止时间保留一段连续音频。 [滤镜文档](https://ffmpeg.org/ffmpeg-filters.html#atrim) | 在服务器上从原录音生成旋律工作副本，保存原件映射与处理参数。只执行已确定边界，不负责判断哪段是哼唱。 |

如需自行部署理解与定位组件，以下开源项目提供现成权重和推理实现。它们是不同职责的候选，不要求全部部署。

| 开源候选 | 已提供的能力 | 适用边界 |
| --- | --- | --- |
| Qwen2.5-Omni-3B，Qwen3-Omni 为另一候选 | 接收原音频进行多模态理解；Qwen3-Omni 官方另有说话、音乐和环境声混合分析示例。 [Qwen2.5-Omni](https://github.com/QwenLM/Qwen2.5-Omni) [Qwen3-Omni](https://github.com/QwenLM/Qwen3-Omni) | 自部署的整段理解候选。需要另测推理资源、中文口述、哼唱区间及前后指代，不以参数量推算质量或部署成本。 |
| Qwen3-ASR-0.6B 与 Qwen3-ForcedAligner-0.6B | 语音转写与文字音频对齐，额外加载对齐模型后输出字词级时间戳，支持中文。 [官方实现](https://github.com/QwenLM/Qwen3-ASR) | 可替换口述转写 API。对齐文字对应的发声位置，不独立判断哪段是旋律或解释“用后面那段”。 |
| YAMNet，粗定位辅助候选 | AudioSet 事件分类器，标签含 Speech、Singing、Humming；按重叠音频窗口输出类别分数。 [官方说明](https://github.com/tensorflow/models/blob/master/research/audioset/yamnet/README.md) [标签表](https://github.com/tensorflow/models/blob/master/research/audioset/yamnet/yamnet_class_map.csv) | 读取逐帧分数，作为说话和哼唱片段候选的补充证据。类别分数不代表精确切点，不负责理解歌词与指令用途；不凭单个阈值覆盖模型或用户判断。 |

具体调用先使用完整录音和任务提示请求 Omni，避免只传 ASR 文本而丢失旋律。需要口述校对时提交 ASR 作业，读取并持久化其结果。Human Understanding 综合原音、转写、片段候选与前后语境，解析“上一段不要”等更正。通过字段与时间校验后，用 FFmpeg 裁出有效旋律。边界有争议时回听或再分析相应片段，仍无法确定则请用户纠正，不盲目裁掉开头音符或尾音。

针对个人开发者的部署建议是先验证厂商 API 承担整段理解，普通云服务器承担 Web、工作流、数据保存和 FFmpeg。ASR 与 YAMNet 按复核需求评估接入，API 方式无需自行部署 Omni 权重。实际生成音乐的 GPU 或 API 依赖另行计算。比较候选时记录等待时间、成功与失败调用、音频处理与生成费用，不把开源等同于运行免费。

生成阶段将裁出的旋律音频和文字制作要求分别传入已验证的音乐生成适配器。ACE-Step 的 `src_audio` 与 cover 路径作为旋律条件候选，不能用全局风格参考参数代替。混合录音解析、旋律条件生成及短旋律发展为 demo 分开验收；官方源音频参数不能证明旋律保持已成功。 [ACE-Step 音频条件](https://github.com/ACE-Music/ACE-Step-1.5/blob/main/docs/en/Tutorial.md)

固定样本包含先说后哼、先哼后说、反复穿插、“上一段不要”的纠正、口述歌词、带词歌唱、噪声与重叠。分别记录关键要求和否定识别、分段边界、片段引用、误写歌词、实际生成源音频及旋律保持结果。方案使用已有模型推理或 API，不把基础模型微调作为前置条件；效果和资源仍需实测。

## 5. 竞品与开源实践

以下为公开边界。网站公开展示和仓库描述是当前可引用证据。没有实测在线行为、质量、长期记忆、隐藏接口或商业条款。

| 项目 | 公开证据 |
| --- | --- |
| Setloom | 开源制作工具和 Agent 指引。代码支持片段分析、转谱候选、分离和可编辑演奏数据，可配合合成器和渲染。由用户听取产物并决定接受或要求重做。 [项目说明](https://github.com/appautomaton/setloom) [工作流](https://github.com/appautomaton/setloom/blob/main/docs/workflow.md) |
| Loudly AI Co-Producer | 交接中的地址跳转至 AI Music Agent。官方演示 Rae 在同一次会话比较两个模型生成的 take、接收自然语言反馈，再混音并做母带处理。 [现产品页](https://www.loudly.com/ai-music-agent) [API 页](https://www.loudly.com/music-api) |
| Tunee | 官方列出对话、参考上传、Cover、Humming to Song、Stems、Mix、Mastering 和音乐视频。 [产品页](https://www.tunee.io/) |
| Microsoft MusicAgent | 论文与代码说明 LLM 选择音乐工具执行理解和生成任务，注册来源包含 Hugging Face、GitHub 和 Web API。 [研究代码](https://github.com/microsoft/muzic/tree/main/musicagent) [论文](https://arxiv.org/abs/2310.11954) |
| You and Orchestra | 官方列出多角色合成与批评、MIDI、stems、质量评估、A/B、选段重生成和决策记录。需要区分自动质量规则与用户审美评价。 [仓库和命令](https://github.com/shibuiwilliam/YouAndOrchestra) |
| YuE2 Music Skill | 官方 Skill 调用 YuE2 及转谱工具，交付 ABC、音频和编辑前后结果。文档示例包含换风格、和声、歌词、乐谱复核及纯器乐路径。 [Skill 源文件](https://github.com/multimodal-art-projection/YuE/blob/main/skills/yue2-music/SKILL.md) [项目发布](https://github.com/multimodal-art-projection/YuE/releases) |

Setloom 和 You and Orchestra 可用于对照编辑产物、决策记录和交互诊断。Loudly 和 Tunee 可用于对照普通用户的意图、参考、哼唱、试听和成品路径。Microsoft MusicAgent 和 YuE2 Skill 分别提供工具编排与谱面编辑参考。公开资料不足以断言对手有无跨项目、跨时间的长期审美学习。产品差异需要从使用体验和实际用户收益证明。

## 6. 交接中的应用与处理候选

| 候选 | 用途与证据状态 |
| --- | --- |
| Qwen、GPT、Claude | 都保留为文本 LLM 选项，用于意图、澄清、歌词、结构化计划及反馈解析。尚未指定型号与供应商。逐版本测中文、schema 遵从性、时延、成本及数据条款。 [Qwen](https://qwenlm.github.io/) [OpenAI API](https://openai.com/api/) [Claude API](https://platform.claude.com/docs/en/api/overview) |
| 自研 Harness、LangGraph | 自研显式 Workflow 为总体设计选项。LangGraph 有持久执行和人类参与工作流接口，迁移价值用恢复试验与维护成本验证。 [LangGraph 文档](https://docs.langchain.com/oss/python/langgraph/overview) |
| Python、FastAPI | Web API、模型适配和 Worker 的候选。应用与每个模型环境可以独立锁版本。依赖兼容和 REST 端到端执行待测。 [Python](https://docs.python.org/3/) [FastAPI](https://fastapi.tiangolo.com/) |
| React | 创作工作台、录音、试听和反馈界面。录音授权、浏览器编码格式、播放响度、恢复和导出需实机验收。 [React](https://react.dev/) |
| PostgreSQL | 项目、数据版本、任务、事件及预算的候选持久层。通过事务重复领取、锁定、重试及重启测试验证。 [PostgreSQL 文档](https://www.postgresql.org/docs/) |
| 本地文件系统、MinIO | 本地目录验证持久化、恢复及访问权限。MinIO 提供 S3 兼容对象存储，原仓库标 AGPLv3。维护和发行版本、部署及迁移路径待核查。 [MinIO 仓库](https://github.com/minio/minio) |
| Temporal | 持久任务调度备选。根据重启、失联、取消和多 Worker 证据决定何时引入，尚未验证本项目接入。 [Temporal 文档](https://docs.temporal.io/) |
| FFmpeg、Pedalboard | 音频解码、转码、响度处理和 DSP 候选。FFmpeg 需登记实际构建及组件，官方列出配置相关的 LGPL 与 GPL 区分。Pedalboard 按所选版本和插件分别核查。 [FFmpeg 法律信息](https://ffmpeg.org/legal.html) [Pedalboard 仓库](https://github.com/spotify/pedalboard) |
| librosa | 本地 Python MIR 基础库，提供节拍、特征和基频接口。参考曲目的估计质量、资源与实际播放器一致性待测。 [librosa 特征](https://librosa.org/doc/0.11.0/feature.html) [pYIN](https://librosa.org/doc/0.11.0/generated/librosa.pyin.html) |

## 7. 实施前需要补齐的运行证据

| 要验收的能力 | 要留下的证据 |
| --- | --- |
| 中文生成和自然语言修改 | 按路线图的固定场景执行，记录每次成功、失败和不可判定。短片段和完整歌曲分开，明确歌词、自然度、音乐长程结构的人工口径。 |
| 风格参考及完整分析 | 保存原片段、派生文件、特征报告和用户确认，核对分析证据如何进入实际请求。对风格、情绪、乐器、人声和结构分别评分。 |
| 录音、上传和旋律源条件 | 记录权限拒绝与替代上传、重录后的新旧版本隔离。固定哼唱集合，检查纯哼唱、带歌词、风格组合、等长边界与对照听感。返回失败计入分母。 |
| 可控生成、局部修改和长曲 | 固定模型、输入和变更目标，检查目标变化、应保留部分、重生成或实际编辑方式。分别比较 repaint、符号谱面重渲染、整首生成和延展。 |
| 产物后处理 | 用相同音频比试听与原件，检查响度、峰值、失真、歌词对齐和分轨偏差。人工试听确认混音与母带的变化。 |
| 性能和成本 | 记录机器、模型变体与 revision、并发、随机种子和片段时长。按冷启动、暖启动、排队、推理、后处理和首次可播放记录 p50、p95 与失败次数。按选定部署口径计算资源和费用。 |
| 中断和恢复 | 注入提交响应丢失、Worker 重启、下载失败、坏文件及预算耗尽。通过真实外部任务 ID、音频文件和事件检查恢复状态。 |
| 许可与数据处理 | 每项登记代码、权重、附件与依赖的版本和许可。参考音频、哼唱的传输与保存按选定部署核实。 |
| 用户价值 | 分开验证短期修改满意度和跨项目偏好记忆。产品试验中固定预算、保留相同基线，分别记录音乐技术质量、意图符合、旋律保持和用户偏好。 |

模型质量、应用行为、端到端性能和用户收益仍无本项目实测结果。发布前需完成选定依赖许可、模型 revision、媒体处理和竞品体验的对应核查。
