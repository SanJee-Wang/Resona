# Music Agent 完整技术设计

目标产品版本为 V0.1，文档修订为 r8，日期为 2026-12-07。以 [README 架构图](../../readme.md#21-整体架构)的六个节点组织设计，保留后续确认的哼唱、口述与哼唱混合输入和长期上下文记忆。本文列出的全部能力属于 V0.1。工作区目前只有交接与设计文档，以下机制、模型和接口均待实施与验证。

![Music Agent 环形架构图，Human 位于中心，外围五个环节顺时针形成反馈循环](../assets/music-agent-loop.png)

[SVG 矢量图](../assets/music-agent-loop.svg) · [高清 PNG](../assets/music-agent-loop.png)

Human 是意图、偏好与最终决策的来源。外环顺时针表示持续迭代的创作流程，Human Feedback Loop 将反馈送回 Human Understanding Layer。

六个节点也是方案的讲解顺序。实际创作中，分析、决策、生成和评估可以反复发生。工作流自动推进可确定的操作。需要表达取舍、确认创作方向或接受结果时，由用户决定。系统以意图驱动执行、偏好驱动优化、约束驱动验证。客观正确性、安全性、专业约束和明确的制作要求优先于审美偏好。

需求与设计的对应关系及逐层实现与验收安排见配套文档。[需求覆盖表](requirements-coverage.md) [实施计划](../roadmap/mvp-plan.md)

## 1. Human

用户是创作意图、个人审美与最终决策的来源。面向的主要是缺乏音乐制作经验、但有审美与创作需求的人。工作台接收文字和音频，返回创作摘要、可试听版本和评估依据，用户可以改变方向、否定全部候选、回到旧版或接受结果。

### 1.1 输入载体与内容用途

| 输入 | 表达什么 | 处理方式 |
| --- | --- | --- |
| 键入文字或口述要求 | 主题、情绪、故事、歌词、用途和修改意见 | 口述保留原音与带时间范围的转写；理解后形成意图与约束，缺失项保持未确定 |
| 参考或原型音频 | 喜欢的音乐特征，或希望继续发展的作品 | 区分风格参考、旋律素材和已有版本，不假定喜欢其全部特征 |
| 用户哼唱 | 用户已经提出的旋律 | 录音或上传，保留原始素材，进入旋律条件生成与保持检查 |

文字与音频是输入载体，制作要求、参考和旋律是内容用途。同一段录音可以同时包含口述要求、哼唱与歌词，不要求用户分开录音或补打文字。用户也可以只说要求，或只哼一段，从无歌词的旋律编配开始。创建项目允许空草稿，开始生成前至少有一种有效输入。

网页录音由用户启动并授权。录音支持回放、片段选择与重录，未提交内容标记未保存。麦克风不可用时允许上传。文件大小、时长、格式和模型输入限制属于可配置运行约束，在操作前显示；不作为永久缩小产品范围的理由。

音频原件独立保存，用途可以属于整个文件或其中的片段。参考和哼唱片段分别采用 `style_reference` 与 `melody_seed`；混合录音保留多个用途及其对应时间范围，未明确用途保持 unresolved。组合冲突在创作摘要中说明，例如喜欢参考的编曲，但明确要求沿用自己哼唱的旋律。

哼唱默认 `preserve`，要求保留主要旋律走向、相对节奏和乐句。移调、节奏调整和旋律改写的允许范围显式保存。用户也可选择 `inspire`，允许把素材作为灵感。模型不能因保留失败自动改成 inspire。哼唱音色与具体旋律不自动成为长期审美偏好。

### 1.2 用户如何参与

用户可以说出用途、感受或明确要求，也可以只说喜欢哪个版本。创作摘要用日常语言说明本次的目标、音频用途、约束和不确定项。用户可以回答“不确定”，试听后再给意见。作品是否满意由用户决定，技术与语义判据由第 5 节独立报告。

### 1.3 同一录音中的口述与哼唱

用户可以说“基于下面这段旋律生成流行风格的试听 demo”，接着哼唱，再补充“这里做副歌，鼓轻一点”。前后口述共同表达要求，中间哼唱提供旋律，全部属于一次输入。先哼后说、反复穿插和口述歌词同样支持。

1. 用户结束并提交录音后，保存完整原件。停顿不等于提交，也不要求用固定口令切换说话与哼唱。
2. Domain Harness 将完整录音交给可直接理解音频的模型，产生带原录音时间范围的转写、声音事件与分段候选，保留前后语境。需要复核口述内容和时间位置时补充调用 ASR。ASR 是语音转文字；语音活动检测只提供活动线索，不能据此认定某段一定是说话或哼唱。哼唱、歌唱、重叠和未知片段保留原音及不确定项，不把转写器猜出的文字当作可靠指令或歌词。
3. Human Understanding 结合前后语境判断内容用途。说出的歌词、唱出的歌词、创作指令和哼唱分别关联；“啦啦啦”可能是无词哼唱，也可能是用户指定歌词，不能仅凭文字决定。实际旋律使用选中片段的音频，音高或乐谱分析是可选派生结果，转写文字不能替代旋律条件。
4. 按表达顺序解析“上一段不要，用后面那段”等更正，记录被排除与被采用的片段。多段素材不默认拼接，也不把用户讲解混入生成源音频。边界、用途、否定或指代不清楚且会影响生成时，展示相应原音回听并允许改文字、边界或选段；重叠声音无法可靠拆分时请求选段或补录，不伪造分离成功。
5. 返回可纠正的创作摘要和旋律片段回放。已明确的生成要求可按原授权继续执行，不强制每次另行确认。关键未决项先澄清。MusicSpec 固定本次采用的转写、解析版本和旋律片段，送入后续生成与旋律保持检查。

上述处理由现有理解、决策和领域工具职责完成，不新增架构层。首选验证 Qwen-Omni API 对整段录音的理解与声音事件定位，以 Qwen-ASR 文件转写辅助校对口述时间，并用 FFmpeg 按有效选段生成旋律音频。Gemini 音频理解 API 和开源模型保留为对照或替换实现。官方能力依据、接口标识与边界见[混合录音实现候选](../research/mvp-feasibility.md#41-口述与哼唱混合录音的新增验证要求)。组合效果尚未实测，不要求自行微调基础模型；模型预测的时间范围不等于已验证的精确切点。

## 2. Human Understanding Layer

这一层把用户的文字、参考描述、哼唱用途、试听反馈和相关记忆转成可追溯的意图、约束与偏好假设。它接收第 4 节的音频分析报告，并向 Agent Decision Layer 提供 `IntentSpec`、`ProjectPreference`、`MusicTasteProfile`、`MemoryContext` 和待探索问题。音乐模型的底层参数由 Domain Harness Layer 的适配器处理。

### 2.1 意图理解与主动发现

Intent Understanding 提取主题、用途、情绪、歌词、语言和必须保留的内容，标注直接表达、推断、缺失项及来源。用户说“喜欢这首歌”只提供作品级证据。除非用户指出喜欢之处，鼓、人声、速度等观测特征只产生待验证假设。

口述意图读取 AudioInterpretation 的转写、原音时间范围和解析状态，并结合前后片段解释引用、否定与更正。语言描述和旋律素材保持关联。转写不确定项不当作已确认要求；引用歌词、哼唱内容和参考曲歌词不自动升级为用户指令或长期偏好。用户纠正后保留新旧版本及来源。

Active Discovery 判断哪项不确定性会影响创作，以及用户能通过回答生活化问题、试听或对照哪类结果来帮助澄清。例如用户没说清“温暖”来自唱法还是伴奏时，先标明这两个可能方向，再把需要验证的问题交给 Agent Decision Layer 选择行动。

### 2.2 偏好建模与长期记忆

Human Memory 是独立模块，贯穿创建项目、选择候选、修改与交付。`MusicTasteProfile` 是长期审美的版本化表示，不是聊天记录摘要，也不局限于用户手动点击“记住”的条目。

| 记忆层 | 内容 | 生存范围 |
| --- | --- | --- |
| 工作上下文 | 当前目标、已选版本、本轮计划、待解决冲突和任务检查点 | 按项目持久化，随轮次更新；单次决策使用的记忆另存 MemoryContext |
| 项目记忆 | 当前歌曲的要求、参考、旋律约束、临时偏好与实验结论 | 一个创作项目 |
| 长期审美 | 显性偏好、隐性假设、反感项、适用场景、不确定性和变化 | 同一用户的多个项目 |
| 经历与证据 | 原始反馈、试听比较、作品特征、修改过程与结果 | 供审美更新、解释、撤回与回溯使用 |

在用户启用长期个性化的设置下，系统可以积累隐性偏好证据，不要求每条都手动保存。显性陈述与隐性推断始终分开。隐性条目可以长期存在但保持待验证、冲突或过时状态，不能伪装成用户确认。

每次规划先按用户、当前任务、情绪与风格等条件检索相关记忆，再拼装有预算的 `MemoryContext`。当前明确要求优先于长期默认偏好。临时例外不直接改写长期档案，历史重复选择也不自动变成对某个音乐元素的因果偏好。

记忆模块支持写入、巩固、召回、冲突处理、时间衰减、用户纠正、撤回和遗忘。证据被撤回后，相关派生条目与未来上下文必须更新。历史快照解释当时决策，不绕过用户要求删除内容的设置。

具体数据结构、置信度表示、A/B 更新算法、下一轮信息收益、候选去重、上下文选择与跨项目评估，统一定义在[偏好与记忆专项设计](preference-memory.md)。该文档逐项回答交接 Task 4 的十个问题。

成对选择用保留平局的低维模型更新项目偏好。跨项目学习还要按用户设置、项目临时要求和证据准入检查，再更新长期隐性审美。

## 3. Agent Decision Layer

这一层接收意图、约束、记忆和音频证据，并输出下一步提问、`MusicSpec`、`Experiment`、`Diagnosis`、`RevisionPlan` 或 `ProductionPlan`。Music Producer Agent 负责组织专业决策，Workflow 和工具适配器负责验证及执行。

### 3.1 Planning

`MusicSpec` 将意图、歌词、语言、曲式、速度与调性要求、参考、旋律、编曲、人声、允许变更范围和相关偏好快照组成一个可检查的制作规格。用户界面以生活化创作摘要展示；专业字段由 Agent 和工具填写并标注推断来源。

初版采用一个 Music Producer Agent 加 Skills 与 Tools。Taste Modeling、Music Analysis、Creative Planning、Music Production、Music Critic、Evaluation 是逻辑职责，不强制拆成六个独立 Agent。

专业分析和生成作业可并行，由工作流调度。只有状态隔离、上下文规模、权限或执行并行确实需要时才引入独立 Agent。通用层依赖统一的领域能力描述与证据接口，音乐适配器负责音乐专用字段；当前不另建跨领域平台。

LLM 输出结构化计划和解释。程序负责解析边界、能力过滤、硬约束、版本检查、预算、提交与重试。事实来自用户事件或实际工具报告；LLM 对原因的判断必须保留为可验证假设。

### 3.2 Hypothesis Generation

`Diagnosis` 关联原始反馈、目标版本、时间区间、语义分析、MIR 特征和多个原因假设。例如副歌不足可能来自结构对比、人声表达、Hook 或伴奏遮挡，系统分别列出证据和反证。

### 3.3 Experiment Planning

初轮探索可以沿风格、情绪、人声、旋律或编曲提供多个方向。后续实验优先解决明确的不满意与高价值不确定性。候选数量、提问数量和生成预算是可配置策略，不固定全项目只能四段音频或六次提交。

`Experiment` 记录待检验假设、证据、计划变化、锁定部分、对照版本、实际变化和结果。实验前过滤不能执行或违反约束的方案，再按预计偏好收益、信息收益、多样性、时延与成本排序。问一个容易回答的问题也可以是下一步行动，无须每次都生成。

`RevisionPlan` 指定要修改的区域与元素、应保留区域、允许的连带变化、执行工具、预估成本和成功判据。可以使用局部重绘、段落替换、旋律重写、音轨处理或整段重生成；选择必须由适配器真实能力支持。

生成前只依据已验证的操作和历史特征变化估计可听差异。限额、去重、缺测回退与具体打分方法见专项设计。[偏好与记忆专项设计](preference-memory.md)

### 3.4 Reflection

反思根据实际变化和用户反馈更新假设、能力可靠性与下一步计划。无改善时保留旧版，可以换假设、换工具、扩大诊断或停止；不能只重复改写 prompt。每次修改保留完整原因、输入、执行和评估链。

单次比较中多项因素共变时，只记录候选偏好及可能原因。若证据仍不足，可以请用户澄清，或回退到满足当前要求的版本。

## 4. Domain Harness Layer

Music Harness 把经验证的计划变成音乐分析报告、原型、局部修改、完整歌曲及中间产物。它接收 `MusicSpec`、实验或制作计划、不可变音频版本及专业约束，通过领域工具、模型适配器和显式 Workflow 执行。

### 4.1 Domain Knowledge、Professional Tools 与 Domain Models

Tool Registry 统一登记可调用能力。每个工具声明 name、version、input_schema、output_schema、capabilities、resource_class、permission_scope、estimated_cost、timeout、side_effects、retry_policy 与 idempotency_support。调用记录关联项目、输入版本、工具版本、请求、结果和产物。登记在同一注册表不改变职责归属，Music Harness 负责其中的音乐工具与模型执行。

| 工具组 | 拟议工具 | 结构化输出 | 职责归属 |
| --- | --- | --- | --- |
| 用户与记忆 | parse_intent、retrieve_memory、update_preference、consolidate_memory | 意图、MemoryContext、记忆事件与新快照 | Human Understanding |
| 录音解析 | segment_audio、transcribe_speech | 原录音时间范围、声学类别、口述转写与不确定项；内容用途交理解层判断 | Domain Harness |
| 音乐分析 | analyze_reference、analyze_structure、analyze_melody、separate_stems、transcribe_lyrics | 分段分析、旋律、人声伴奏、歌词与可靠性 | Domain Harness |
| 创作决策 | compose_spec、diagnose_music、plan_experiment、plan_revision、reflect_result | 规格、诊断、假设、计划和反思 | Agent Decision |
| 生成与编辑 | generate_prototypes、edit_region、extend_song、render_full_song、synthesize_vocal | 候选、局部修改与整曲产物 | Domain Harness |
| 后处理与导出 | process_audio、mix_tracks、master_audio、export_project | 处理版本、参数链、前后质量报告和交付包 | Domain Harness，导出附评估与用户接受状态 |
| 评估 | evaluate_technical、evaluate_semantic | 分项判据与评估报告 | Evaluation，可调用领域分析工具 |
| 反馈采集 | record_preference | 反馈事件 | Human Feedback Loop，事件交理解层更新偏好 |

这些名称是服务职责，不要求每项独立部署。支持 text_to_music、melody_conditioning、style_conditioning、region_edit、extend、stems、vocal_synthesis 的能力按模型版本登记，包括支持的语言、时长、硬件与已通过测试。

音乐知识以可版本化的规则、提示模板和资料组织，包括结构、歌词与节奏相容性、编曲、混音和诊断线索。知识为计划提供依据，不能替代对实际音频的检查。

### 4.2 音乐理解与参考分析

#### 4.2.1 分析流程

1. 校验音频可解码、时长、采样率与输入用途，保留原文件。
2. 混合录音先按第 1.3 节建立转写与分段候选，由理解层确定用途；按用户指定或当前有效解析的片段派生工作副本。音乐分析与生成只使用对应音乐素材，口述要求进入意图理解。纯参考音乐可以按结构边界建立时间范围。
3. MIR 工具分析节奏、调性候选、能量、频谱、拍点与结构线索。
4. 音乐理解模型分析风格、情绪、人声、乐器、旋律与编曲特征，必要时查询特定片段。
5. 需要分轨、歌词或结构证据时，调用相应工具；音轨分离产生的失真也写入报告。
6. 合并多来源证据，保留分歧、缺失和置信信息，返回音乐分析摘要。理解层再结合用户表达提出待验证偏好假设。

#### 4.2.2 分析覆盖与证据字段

`ReferenceAnalysis` 包含风格、情绪、BPM、调式候选、乐器、人声特征、旋律特点、主歌副歌桥段、能量随时间变化、编曲复杂度和歌词识别结果。每项包含值、时间范围、方法或模型版本、证据 Artifact、可靠性与限制。

字段状态为 observed、estimated、user_reported、conflicted 或 unavailable。基础频谱和响度不是情绪或复杂度的直接真值。某个字段暂时无法测得时保持缺失，并把能力缺口写入验证清单；不从产品设计中删去这一分析目标。

Music Flamingo、CLAP、All-In-One、librosa、Essentia、Demucs 和歌词识别工具分别作为候选能力提供者。某个模型的许可或效果不适配时替换实现，不取消音乐语义理解模块。具体已核查事实与未决项见[技术研究](../research/mvp-feasibility.md)。

参考分析提供作品特征证据，用户是否喜欢这些特征由理解层结合原话和反馈判断。系统不直接复制参考歌词、旋律或录音。用户明确提供要发展的原创旋律时，按 melody_seed 的保留要求处理。

### 4.3 旋律条件、原型生成与局部编辑

文字和风格参考进入文本、音乐参数或风格条件。需要沿用用户旋律时，以真实源音频或经核验的乐谱作为条件。用户选择 `inspire` 时可放宽旋律保持判据，适配器明示实际用到的素材与条件。两种策略均需按具体模型验证。

原型长度是交接中的探索方式，不是最终交付上限。当前候选 cover 路径可能只支持源音频等长输出，这是需验证和解决的后端限制。短哼唱延展与全曲发展仍在目标范围内，不能用重复拼接或换成无关旋律宣称完成。

默认用于验证的 ACE-Step cover 路径使用 `src_audio`，与风格所用的 `reference_audio` 分开。无歌词路径生成器乐草稿，组合输入时仍按用户要求检查旋律、歌词和风格的冲突。具体接口依据和时长限制见[技术研究](../research/mvp-feasibility.md)。

局部修改是目标能力。缺少可靠局部接口时标记该能力待验证；可以向用户说明整段重生成的替代方案及影响，但不能把整曲重生成标记为精准局部编辑。

### 4.4 完整歌曲制作与后处理

用户确认原型后，Agent 生成 `ProductionPlan`，包含目标时长、主歌副歌桥段与过渡、完整歌词、旋律发展、编曲层次、人声安排、伴奏、输出格式和验收要求。

生成后端可以提供一体化整曲，也可以组合歌词、MIDI、歌声与伴奏工具。初期可以选择能力已验证的路径，但不能把一体化模型的输出未经检查就宣称已完成所有制作环节。模型能力清单决定可用流程。

全曲制作使用当前 MusicSpec、原型、旋律素材、相关长期审美和历史反馈。原型与全曲之间记录段落映射与应保留的音乐内容。延展需要检查乐句发展、重复、过渡、调性与节奏，不能只验证文件变长。

音频处理流程包含技术清理、编辑接缝、增益与声道处理、混音和母带。具备可用音轨时按人声与伴奏处理；只有立体声混音时明确处理边界，不能虚构分轨能力。处理顺序、参数、插件版本、前后音频和质量报告均持久化。

最终整曲重新运行三维评估并由用户试听。交付最终 WAV 或用户选择的可用格式、歌词、实际生成的音轨或 MIDI、制作说明和评估报告。不存在的中间产物不列为已交付。

### 4.5 Workflow、Constraints 与 Artifacts

Workflow 按工具依赖调度分析、生成、编辑、后处理与产物检查。提交前验证输入版本、硬约束、预期保留区间、模型能力和剩余预算。每一步记录工具版本、参数、实际返回和产物引用。阶段状态、异常恢复和持久化规则见第 7 节。

## 5. Evaluation Layer

评估接收候选音频、生成规格、应保留的区域、源参考和分析证据，输出带判据和来源的 `EvaluationReport`。技术可靠性、意图符合度和个人审美分开呈现。

### 5.1 Objective Quality、Intent Alignment 与 Preference Alignment

| 维度 | 检查内容 | 证据与决定者 |
| --- | --- | --- |
| Technical Evaluation | 解码、时长、采样率、声道、静音、削波、失真线索、响度、节奏稳定、歌词准确率与接缝 | 确定性音频工具、歌词识别对齐、人工复核；指标限制写入报告 |
| Semantic Evaluation | 风格、情绪、结构、主题、歌词含义、人声和编曲、旋律保持、修改意图 | 理解模型加 MIR、与规格逐项比对、用户确认不确定项 |
| Preference Evaluation | 成对选择、满意度、拒绝原因、跨项目记忆帮助程度 | 用户反馈为主，个人预测只用于排序和探索 |

每项报告包含 pass、fail、unknown 或 not_applicable、判据版本、来源与原始值。可解码不代表可交付，语义相似度也不代表个人满意。三维分别展示，不以平均分隐藏硬约束失败。

歌词准确率基于识别与对齐计算，标注歌唱识别的不确定性，抽样人工核对。pYIN 可用于哼唱基频辅助分析，不能直接作为复杂伴奏中主旋律保持的可靠裁判。

用户按候选分别确认旋律是否保留。未保留或未知的结果可以带标签试听、下载为实验草稿；完成项目、下载或喜欢编曲都不能自动清除保留失败状态。

硬技术失败不能进入已验收交付。无法验证的语义或偏好项进入待确认状态。用户可以保存草稿，但正式交付清单必须记录未满足项与明确接受的偏离。

### 5.2 修改前后与整曲验收

修改后在目标区间与区间外分别检查。检查接缝、长度、节奏、歌词、原旋律、音质及被要求保留的部分；目标区间外发生明显改变时记录违反保留约束。模型不支持逐样本保持时不得宣称未修改区域完全相同。

生成请求想改变一个元素，不证明实际只有该元素发生变化。候选产生后重新分析，记录伴随变化、控制失败与未知项。统计更新以实际可观测结果为依据，不能把 prompt 中的计划标签当成已发生的音频特征。

短片段满意只验收该片段。整曲重新检查段落发展、过渡、完整歌词、响度、音质、旋律保留和用户期望，并邀请用户试听后做决定。

## 6. Human Feedback Loop

这一层将评估、可比候选、用户试听与创作决定接回 Human Understanding Layer 和 Agent Decision Layer。输入包括候选、原始音频及检查结果。输出是带音频版本的 `Comparison`、`FeedbackEvent` 和下一轮可复查的证据。

### 6.1 试听、选择与修改意见

A/B 播放保持可比的片段、响度与顺序记录，保留原音频和当前已接受版本。用户可以偏好一方、平局、都不喜欢、跳过或解释原因。首次平局只建立标记为平局的临时参照，不记录虚假的胜者。

用户反馈可以指向整曲、某个时间段、歌词、人声、旋律或伴奏。时间定位由用户标记、结构分析和实际试听共同确定，不能凭文本臆造音频问题。

每次反馈绑定服务端比较和当前项目版本，逐候选记录旋律保留，独立保留选择、原话和时间段。旋律保持、偏好排序与最终接受使用各自的状态。

### 6.2 写入、学习与进入下一轮

服务端校验版本、候选归属和幂等键后追加反馈。更正发布新事件，撤回触发重建。反馈入口保存事件，Human Understanding 中的偏好与记忆服务按用户设置和证据资格更新模型。源事件保留原话，规范化原因、统计结果和实验假设均能追到原事件及当时的音频。

新反馈更新当前意图或项目偏好，并为后续探索提供证据。已接受版本在仍满足当前约束时作为对照。用户可以继续修改、回到可复查的历史版本、接受结果或无满意版本结束。反馈与记忆服务的事件契约见[偏好与记忆专项设计](preference-memory.md)。

## 7. 共用工程契约

前六节对应架构图的六个节点。本节汇总它们共用的运行环境、数据版本、调度、恢复和接口。

### 7.1 运行栈、技术依赖与能力验证

当前设计使用 React、Python FastAPI、PostgreSQL、文件或对象存储、独立推理服务。准确版本、运行硬件和服务供应商在能力验证中确定。初始模块可位于 `apps/web`、`services/api`、`services/worker` 及 `music_agent` 下的 human、decision、music、workflow、storage 目录；这些目录是实施建议，尚未创建。

技术候选与竞品调查统一维护在[研究记录](../research/mvp-feasibility.md)。代码、权重与依赖许可分别记录，不能把开源代码等同于所有权重可商用。核查部署、中文、硬件、时延、API、局部修改与可控性；每项注明证据层级。

ACE-Step、YuE2、HeartMuLa、DiffSinger 是不同生产能力候选；Music Flamingo 和分析工具支持理解与评估。LLM 供应商、LangGraph 或自研工作流、Temporal、存储与服务框架按实际约束选择。候选名称不等于已选定、兼容或可上线。

Setloom、Loudly、Tunee、Microsoft MusicAgent、You and Orchestra 和 YuE2 Music Skill 的比较服务于能力边界与交互设计。多 Agent、自然语言生成、A/B 或自动混音本身不作为独占创新；个性化审美与主动探索的价值需要对照实验验证。

尚未完成的运行验证以能力项和阻塞原因列出。某一模型失败时保留产品要求，评估替换、组合工具或明确的研发任务；不将“暂时未验证”改写成“产品不需要”。

### 7.2 业务对象和数据库

| 对象 | 核心字段与关系 |
| --- | --- |
| User | id、memory_policy_id、locale；所有项目与记忆按用户隔离 |
| Project | id、user_id、phase、run_status、active_version_id、revision、budget_policy |
| IntentSpec | id、project_id、version、raw_inputs、explicit_requirements、unknowns、source_events、source_interpretation_ids、source_segment_ids |
| AudioInput | id、project_id、version、kind、role、capture_source、artifact_id、segment、source_candidate_id、supersedes_id；kind 描述来源，role 可为 mixed 或 unresolved，具体片段用途由 AudioInterpretation 保存 |
| AudioInterpretation | id、project_id、audio_input_id、version、schema_version、segments、relations、tool_revisions、unresolved_items、supersedes_id；分段、转写、用途与更正关系的不可变版本 |
| AnalysisReport | id、source_artifact_id、segment、analysis_type、tool_revision、observations、uncertainties、evidence_artifacts |
| MusicSpec | id、version、intent_id、lyrics_id、structure、music_parameters、audio_input_versions、audio_interpretation_ids、selected_segment_ids、melody_policy、constraints、memory_context_id |
| ProjectVersion | id、project_id、parent_ids、spec_id、selected_artifacts、memory_context_id、causing_event_id |
| Candidate | id、project_version_id、kind、job_id、audio_artifact_id、playback_artifact_id、evaluation_id |
| Comparison | id、project_id、candidate_ids、baseline_id、display_order、project_revision、status |
| FeedbackEvent | id、user_id、project_id、comparison_id、choice、raw_text、scope_requested、melody_retention_by_candidate、created_at、supersedes_event_id、event_key |
| Diagnosis | id、source_version、feedback_ids、target_segments、evidence_ids、hypotheses |
| Experiment | id、hypothesis、baseline、planned_change、locked_fields、observed_changes、feedback_ids、outcome |
| RevisionPlan | id、diagnosis_id、experiment_id、region、operations、preservation_requirements、success_criteria |
| ProductionPlan | id、approved_prototype_id、spec_id、sections、duration、lyric_version、render_strategy、processing_chain |
| EvaluationReport | id、candidate_id、criteria_version、technical、semantic、preference、acceptance_events |
| Job | id、kind、state、request_hash、idempotency_key、attempt、lease、external_job_id、input_version、budget_reservation、error |
| GenerationRecord | job_id、provider、model_revision、seed、actual_request、runtime_config、timings、usage、output_hashes |
| Artifact | id、user_id、project_id、kind、storage_key、sha256、mime_type、size、parent_ids、producer_job_id |
| Delivery | id、project_version_id、artifact_manifest、evaluation_id、user_acceptance、unmet_requirements |

上述对象对应 PostgreSQL 中的业务表。标识、关系、状态、版本与唯一约束使用明确列；领域分析与具体模型参数使用带 schema_version 的 JSONB。记忆的事实表、推断表、快照与检索上下文以[记忆专项](preference-memory.md)为唯一规范，避免维护第二套不一致的审美状态。

ReferenceAnalysis 与 MelodyAnalysis 是 AnalysisReport 的领域类型。Prototype 是 kind 为 prototype 的 Candidate。MusicTasteProfile 和 ProjectPreference 是记忆服务的逻辑视图，其存储对象与版本规则以专项文档为准。

AudioInterpretation 的每个 segment 保存 id、start_ms、end_ms、kind、transcript、roles、status、evidence_refs。时间范围基于原录音，满足 0 ≤ start_ms < end_ms ≤ 原录音时长。kind 区分 speech、humming、singing、silence、mixed、unknown；roles 是用途列表，包含 instruction、lyrics、melody_seed、style_reference，未确定时为 unresolved。声学类别与内容用途独立，带歌词歌唱可同时关联歌词与旋律用途；不同用途只涉及片段的一部分时，分别记录子时间范围。status 记录 estimated、user_confirmed、user_corrected 或 unresolved，模型推断不能改写为用户已确认。

relations 记录口述片段指向的旋律片段、采用或排除关系，以及否定与更正的来源；“只保留节奏”等部分保留要求按目标片段进入 melody_policy，未能确定的关系进入 unresolved_items。派生旋律音频保存原件 ID、解析版本、片段 ID、原件与派生文件的时间映射及处理参数。不得用一次剪辑覆盖原件，也不得将派生文件时间戳误当作原件时间戳。

主要唯一约束包含用户与幂等键、反馈事件键、项目版本号和外部任务标识。同一比较可保留多次更正事件，但只有当前未撤回的有效选择参与同一版本的统计更新。

### 7.3 Artifact 与版本

#### 7.3.1 产物目录与存储

项目逻辑目录覆盖交接中的 intent、taste-profile、references、creative、prototypes、feedback、production、evaluation、deliverables，并增加 inputs/recordings、inputs/humming、inputs/interpretations 和 memory-contexts。混合录音原件与派生哼唱片段分别保存。音频可以保存在本地目录或 MinIO 等对象存储，数据库保存标识与校验值。

`taste-profile.json` 是该项目使用的长期档案快照，不是长期事实源。原始录音、转换副本、歌词、MIDI、音轨、分析、计划、模型请求、评估与最终音频分别版本化。只有实际产生的 Artifact 才进入清单。

文件先写临时位置，校验后原子移动，再提交元数据。对象存储使用暂存对象与完成标记。数据库和文件存储不能假设跨系统原子事务，恢复作业处理缺失或孤立产物。

#### 7.3.2 回退与输入变更

回退创建新的 ProjectVersion 和恢复事件，引用被恢复版本的音乐内容，并把 active_version_id 指向这个新版本；不删除后续历史。这样旧任务不能因回退而再次成为当前任务。恢复历史音乐不自动撤回后来获得的长期审美知识。历史回听使用当时记录；新决策默认重新检索当前有效记忆。需要复用历史快照时也必须通过当前召回策略与证据有效性检查，已撤回、停用或删除的影响不得重新启用。

上传或重录先创建待选输入，不立即使旧方案失效。用户确认采用后，激活新规格，停止旧规格的未提交任务并作废尚未回答的旧比较。运行中任务按旧输入完成后只进入历史，不覆盖当前版本。

修改转写、分段边界、用途或所选旋律也创建新的 AudioInterpretation。自动重新分析只产生候选版本，不能静默覆盖已采用解释。用户明确采用更正后，生成要求或源音频改变时激活新 MusicSpec，并沿用上述旧任务与比较失效规则；旧解析不能被在途任务重新设为当前。依赖错误转写的偏好证据按记忆纠正规则失效并重建，不因原录音未变而继续生效。

任务指纹与分析缓存同时绑定源音频、解析版本、选段、用途和处理参数。不同解释不能仅凭同一原音频哈希复用生成请求或已失效的分析结论。

新规格重新校验当前基线与输入、旋律策略及硬约束的相容性。不合格旧赢家只留作历史，不能作为满足新要求的对照；没有合格基线时重新进入原型探索。

请求、种子、环境和输出哈希用于过程复查。跨硬件重新生成不保证波形逐位相同；原始产物保存承担精确版本回放。

### 7.4 状态、调度与恢复

项目的 `phase` 与 `run_status` 分开。phase 覆盖 discovery、analysis、prototyping、refinement、production、evaluation、delivery；记忆读写贯穿各阶段。run_status 为 ready、running、awaiting_user、paused、completed、failed 或 cancelled，避免把“正在制作什么”和“是否正在运行”混成大量布尔值。

Job 状态为 queued、submitting、running、checking、succeeded、failed、cancelled 或 submission_unknown。工作流按依赖持久化每一步，支持等待用户、失败恢复和从已完成的工具结果继续。

| 事件 | 转换与处理 |
| --- | --- |
| 开始项目或新轮次 | 校验有效输入、规格版本、能力和预算；冻结决策上下文，原子创建任务 |
| 原型确认 | 创建 ProductionPlan，等待整曲规格确认后进入 production |
| 自然语言修改 | 进入诊断与实验，计划冻结后提交修改任务 |
| 任务返回 | 只写绑定版本的产物；当前版本未变才推进当前流程 |
| 反馈提交或撤回 | 持久化事件并调度偏好重建；新决策使用已提交的新记忆版本 |
| 停止或预算耗尽 | 停止新增调用、取消排队任务；运行中无法取消的任务如实显示并收尾 |
| 结束创作 | 可有满意交付，也可无满意结果；结束不代表所有评估通过 |

API 与 Worker 使用数据库事务和租约。相同幂等键与请求返回原任务，相同键不同内容返回冲突。租约到期先判断是否存在已提交外部任务，不直接重发。

已取得外部任务 ID 时继续轮询。提交后响应丢失且无法对账时进入 submission_unknown，保留预算占用并停止自动重复提交。生成成功但下载或检查失败时只重试对应步骤。坏输入、能力缺失和永久错误不盲目重试。

预算包含可调用次数、GPU 或服务费用、等待时间与存储，按任务原子预占和结算。重录、回退、重启不会重置已消耗预算。对同一后端按资源能力控制并发。

初期可用 PostgreSQL 任务表加独立 Worker；需要跨服务长事务、定时等待与复杂恢复时评估 Temporal。调度技术可变，持久化工作流和恢复语义属于固定需求。

### 7.5 业务 API

以下均为拟议项目接口。所有读写和文件下载都校验用户与项目归属。写入使用 expected_revision，产生外部调用或重复事件风险的接口另带 idempotency_key 或 event_key。

| 方法与路径 | 内容与结果 |
| --- | --- |
| `POST /api/projects` | 可选文字与初始约束，创建草稿 |
| `GET /api/projects/{id}` | 当前意图、输入、已采用与待选解析的标识及读取链接、规格、记忆引用、版本、阶段、任务与预算 |
| `POST /api/projects/{id}/audio-inputs` | 文件或现有候选二选一，kind、role、片段与来源，允许混合录音或未知用途，返回原件输入版本 |
| `POST /api/projects/{id}/analyses` | 输入版本和分析目标，返回异步作业；audio_interpretation 目标以 analyze 或 correct 区分自动解析与用户更正，后者必须携带基准解析版本和文字、边界、用途或关联变更；作业结果返回新解析版本及 JSON Artifact 读取链接 |
| `POST /api/projects/{id}/specs` | 采用的输入和解析版本、选中片段、创作要求、歌词与旋律策略，校验来源归属及关键未决项后激活新草稿规格 |
| `POST /api/projects/{id}/rounds` | 规格与实验计划，返回 comparison_id 和 job_ids |
| `POST /api/projects/{id}/feedback` | 比较选择、原话、时间段和逐候选旋律保持结果，返回事件与记忆更新作业 |
| `POST /api/projects/{id}/feedback/{event_id}/retractions` | 撤回并重建受影响偏好；更正通过 feedback 提交 supersedes_event_id |
| `POST /api/projects/{id}/diagnoses` | 目标版本与不满意内容，返回诊断及候选假设 |
| `POST /api/projects/{id}/revisions` | 已确认修改计划，返回编辑任务和派生版本 |
| `POST /api/projects/{id}/productions` | 原型、全曲规格与制作计划，返回整曲任务 |
| `POST /api/projects/{id}/evaluations` | 版本与判据，返回分项报告任务 |
| `GET /api/projects/{id}/versions` | 版本关系、生成来源与评估摘要 |
| `POST /api/projects/{id}/restores` | 创建指向历史内容的恢复版本，保留之后的历史 |
| `POST /api/projects/{id}/stop` | 停止继续调度并暂停项目 |
| `POST /api/projects/{id}/complete` | 用户选择和接受状态，允许无满意结果 |
| `POST /api/projects/{id}/exports` | 版本与格式，返回带评估状态的交付包 |
| `GET /api/jobs/{id}` | 持久化状态、产物和错误；可增加事件流 |
| `POST /api/jobs/{id}/cancel` | 取消排队任务或报告当前后端无法立即取消 |
| `GET /api/artifacts/{id}` | 经权限校验的文件流，不接受任意服务器路径 |
| `GET /api/me/taste-profile` | 长期审美、显性和隐性状态、证据及版本 |
| `PATCH /api/me/memory/policy` | 长期学习、召回和保留设置；遗忘通过专项接口提交可追踪操作 |

偏好纠正、检索、巩固和遗忘的服务契约详见[记忆专项](preference-memory.md)。用户界面不暴露数据库表或模型底层参数，展示创作意图、偏好依据、实际变化、任务状态和可理解的失败原因。

## 8. 七个创作运行阶段

下表描述用户在产品中从意图到交付的创作运行流程。各阶段可以循环调用前述六个节点。研发与验收次序统一以[实施计划](../roadmap/mvp-plan.md)为准。

| 阶段 | 用户体验 | Agent 与工具执行 | 持久化产物 |
| --- | --- | --- | --- |
| 1 意图探索 | 打字、口述、哼唱或在同一录音内混合表达，可以回答不确定 | 解析口述与音乐片段及其关系，召回相关长期记忆，发现缺失条件，提出生活化问题 | AudioInterpretation、IntentSpec、MemoryContext、待确认问题 |
| 2 参考分析 | 指定歌曲或片段，说明喜欢和不喜欢之处 | 音乐理解模型与 MIR 联合分析，区分观测、推断与用户陈述 | ReferenceAnalysis、MelodyAnalysis、偏好假设 |
| 3 审美建模 | 查看本次使用了哪些偏好并纠正 | 更新项目需求与长期档案，保存证据、不确定性和变化 | MusicTasteProfile、ProjectPreference、记忆事件 |
| 4 原型探索 | 试听多个 20 至 40 秒左右的方向并比较 | 创建 MusicSpec、生成候选、分析实际变化、选择下一次实验 | Prototype、Comparison、Experiment |
| 5 交互修改 | 用自然语言说明哪里不满意 | 诊断真实音频、提出原因假设、制定修改实验、执行并复查 | Diagnosis、RevisionPlan、修改版本与报告 |
| 6 完整制作 | 确认原型与整曲方案，试听完整歌曲 | 完整歌词、旋律、编曲、歌声、伴奏、后处理、混音与母带 | ProductionPlan、全曲版本、音轨与处理记录 |
| 7 评估交付 | 查看结果、选择接受或继续修改、下载 | 分开评估技术质量、意图符合度和个人满意度 | EvaluationReport、最终音频、交付清单 |

阶段可回退或循环。例如整曲结构不满意时回到诊断与修改，新的参考会触发分析和规格更新。短原型满意不能替代整曲验收。
