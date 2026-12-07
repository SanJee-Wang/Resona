# Music Agent 项目设计交接文档

## 一、项目背景与核心设计理念

我们准备开发一个面向普通用户的 AI Music Agent。

项目的目标不是简单地调用 AI 音乐生成模型，根据用户输入的 Prompt 生成一首歌曲，而是希望构建一个真正能够参与音乐创作过程的智能体系统。

我们需要先明确一个更底层的设计理念：

**AI Agent 的发展不应该局限于 Coding，而应该逐步延伸到各种专业领域，将传统依赖人类专业知识和技能的任务，转变为由人类意图与偏好驱动的智能体工作流。**

### 1.1 从 Skill-driven 到 Intent-driven，再到 Preference-driven

我们可以将人机协作模式抽象为三个阶段：

#### Stage 1：Skill-driven（技能驱动）

传统工作模式。

人类需要学习专业知识、掌握专业技能、使用专业工具，亲自完成任务。

例如音乐制作：

- 学习乐理知识。
- 学习作曲和编曲。
- 掌握 DAW。
- 学习混音和母带处理。
- 通过专业技能完成歌曲制作。

其基本流程：

Human → Professional Skills → Tools → Artifact

#### Stage 2：Intent-driven（意图驱动）

人类不再需要亲自执行所有专业操作，而是通过自然语言描述自己的目标，由 Agent 理解需求、制定计划、调用工具并执行任务。

例如：

"帮我创作一首表达城市孤独感的中文民谣。"

Agent 自主完成：

- 音乐创作规划。
- 歌词生成。
- 作曲与编曲。
- 音乐生成。
- 质量检查。
- 最终交付。

其基本流程：

Human → Intent → Agent Planning → Execution → Artifact

#### Stage 3：Preference-driven（偏好驱动）

这是我们希望进一步探索的方向。

Intent-driven 仍然存在一个隐含前提：用户知道自己想要什么，并且能够通过自然语言准确描述。

但在很多专业任务中，这个前提并不成立。

例如：

一个没有音乐制作经验的用户，可能非常喜欢某几首歌曲，但他并不知道这些歌曲为什么好听，也无法将自己的审美转化为 BPM、调式、和弦、旋律、编曲等专业参数。

当 Agent 生成一首歌曲后，用户可能只知道：

- 这首歌好听。
- 这首歌不好听。
- 这首歌有点感觉，但还不够好。

他无法准确指出问题在哪里，也不知道应该如何修改。

因此，我们不应该要求用户预先提供完整、准确的需求。

**用户的需求不再被视为一个预先确定的输入，而是一个需要在执行过程中不断探索、理解和修正的变量。**

Agent 需要通过：

- 主动提问。
- 参考作品分析。
- 多版本生成。
- A/B 试听比较。
- 用户偏好学习。
- 实验性修改。
- 持续反馈。

逐步理解用户真正想要的结果。

其基本流程：

Human ↔ Preference Discovery ↔ Agent ↔ Artifact

### 1.2 最终形成的通用设计范式

我们将这种设计思想概括为：

**Human Intent & Preference-driven Agentic Systems**

即人类意图与偏好驱动的智能体系统。

这不是一个已经形成行业标准的技术规范，而是本项目采用的顶层设计理念。

核心原则：

1. 人类不需要掌握专业领域的全部知识。
2. 人类通过自然语言、参考作品、交互选择等方式表达意图和偏好。
3. Agent 负责理解需求、发现潜在偏好、制定专业方案。
4. Agent 负责调用专业工具和模型完成任务。
5. Agent 通过评估和实验发现当前结果的问题。
6. 人类通过反馈持续修正创作方向。
7. Agent 持续更新对人类意图和偏好的理解。

最终，人类从专业任务的直接执行者，逐渐转变为目标制定者、偏好表达者和最终决策者。

---

## 二、通用 Human Preference-driven Agent Framework

基于上述理念，我们进一步抽象出一套通用 Agent 架构：

**Human Preference-driven Agent Framework**

该架构不局限于音乐领域，未来也可以用于 Coding Agent、Design Agent、Video Agent、Writing Agent 等专业任务。

### 2.1 整体架构

```text
Human
  │
  ├── Intent
  ├── Preference
  └── Feedback
  │
  ▼
Human Understanding Layer
  │
  ├── Intent Understanding
  ├── Preference Modeling
  ├── Active Discovery
  └── Human Memory
  │
  ▼
Agent Decision Layer
  │
  ├── Planning
  ├── Hypothesis Generation
  ├── Experiment Planning
  └── Reflection
  │
  ▼
Domain Harness Layer
  │
  ├── Domain Knowledge
  ├── Professional Tools
  ├── Domain Models
  ├── Workflow
  ├── Constraints
  └── Artifacts
  │
  ▼
Evaluation Layer
  │
  ├── Objective Quality
  ├── Intent Alignment
  └── Preference Alignment
  │
  ▼
Human Feedback Loop
  │
  └──────────────→ 更新偏好模型，进入下一轮迭代
```

### 2.2 各层职责

#### A. Human Understanding Layer

负责理解人类。

包括：

- Intent Understanding：理解用户显性需求。
- Preference Modeling：建立用户偏好模型。
- Active Discovery：主动探索用户无法准确表达的需求。
- Human Memory：保存用户长期偏好及历史反馈。

这是整个架构中值得重点研究的部分。

#### B. Agent Decision Layer

负责专业决策。

包括：

- Planning：任务规划。
- Hypothesis Generation：根据反馈提出问题假设。
- Experiment Planning：制定下一轮实验方案。
- Reflection：根据实验结果反思和修订方案。

例如，用户说副歌不够好听。

Agent 不应该直接修改 Prompt，而应该先提出可能的原因，再设计有针对性的修改实验。

#### C. Domain Harness Layer

负责提供特定专业领域的执行环境。

包括：

- Domain Knowledge：领域知识。
- Professional Tools：专业工具。
- Domain Models：领域模型。
- Workflow：任务工作流。
- Constraints：专业约束。
- Artifacts：中间产物和最终产物。

这一层需要根据具体领域进行定制。

例如：

| 领域 | 专业工具 | 中间产物 |
|---|---|---|
| Coding | IDE、Git、Terminal | Spec、Code、Tests |
| Music | MIDI、DAW、音乐生成模型 | Lyrics、MIDI、Audio |
| Design | Figma、图像生成模型 | Layout、Design Tokens |
| Video | 视频编辑器、视频生成模型 | Storyboard、Clips |

#### D. Evaluation Layer

负责判断执行结果是否符合要求。

需要区分三个维度：

1. Objective Quality：客观质量。
2. Intent Alignment：是否符合用户的显性意图。
3. Preference Alignment：是否符合用户的个人偏好。

不同领域的客观质量标准不同。

例如 Coding 需要 Tests、Linter、类型检查；Music 需要音频质量、歌词准确率、音乐结构分析等。

不能为了满足用户偏好而牺牲客观正确性、安全性或专业约束。

### 2.3 三个核心设计原则

通用架构可以进一步概括为：

**Intent-driven Execution + Preference-driven Optimization + Constraint-driven Validation**

- 意图驱动执行。
- 偏好驱动优化。
- 约束驱动验证。

三者共同构成完整的 Agent 工作闭环。

---

## 三、回到 Music Agent：具体应该如何设计？

目前我们先不考虑构建通用 Agent Framework，而是以音乐创作为具体实验场景，验证上述设计理念。

### 3.1 产品定位

产品名称暂定：

**AI Music Producer / Music Agent**

目标用户：

没有音乐制作经验，但有音乐审美和创作需求的普通用户。

产品定位：

不是一个简单的 AI 歌曲生成器，而是一个能够逐步理解用户音乐审美、主动探索用户偏好，并帮助用户完成音乐创作的智能音乐制作人。

核心理念：

用户负责表达感受、试听、选择和最终决策。

Agent 负责理解、分析、规划、生成、诊断和修改。

用户不需要掌握乐理、作曲、编曲、混音等专业知识。

### 3.2 核心工作流

整体分为七个阶段。

#### Stage 1：Intent Discovery（创作意图探索）

通过自然语言对话了解用户的创作目标。

例如：

"我想写一首关于年轻人在大城市独自生活的歌曲，有点孤独，但不是特别悲伤。"

Agent 不应该一开始就要求用户填写 BPM、调式、乐器等专业参数。

而是通过生活化的问题探索：

- 想表达什么主题？
- 希望听众听完后有什么感受？
- 是希望歌曲更偏叙事，还是更偏情绪表达？
- 是否有喜欢的参考歌曲？
- 是否有不喜欢的音乐风格？

用户可以不知道答案，Agent 应该允许需求逐渐明确。

#### Stage 2：Reference Analysis（参考音乐分析）

允许用户上传自己喜欢的歌曲，或者指定歌曲片段。

使用音乐理解模型和 MIR 工具分析：

- 音乐风格。
- 情绪特征。
- BPM。
- 乐器组成。
- 人声特征。
- 旋律特点。
- 主歌、副歌、桥段结构。
- 音乐能量变化。
- 编曲复杂度。

工具和模型可以考虑：

- Music Flamingo
- CLAP
- librosa
- Essentia
- All-In-One
- Demucs

需要注意：

用户喜欢一首歌曲，不代表 Agent 可以直接认定用户喜欢该歌曲的所有音乐特征。

分析结果应当被视为待验证的偏好假设。

同时应避免直接复制参考歌曲的旋律、歌词或受保护的录音内容。

#### Stage 3：Preference Modeling（用户审美建模）

建立独立的 MusicTasteProfile。

例如：

```json
{
  "user_id": "user_001",
  "preferences": {
    "vocal": {
      "preferred": [
        "natural",
        "restrained"
      ],
      "confidence": 0.8
    },
    "emotion": {
      "preferred": [
        "nostalgic",
        "melancholic",
        "hopeful"
      ]
    },
    "arrangement": {
      "preferred": [
        "acoustic",
        "minimal",
        "gradual_build_up"
      ]
    },
    "disliked": [
      "aggressive_drums",
      "excessive_vocal_effects"
    ]
  },
  "feedback_history": []
}
```

这里的字段只是设计示例。

偏好模型需要支持：

- 显性偏好。
- 隐性偏好。
- 偏好置信度。
- 偏好来源。
- 正向与负向反馈。
- 历史变化。
- 当前歌曲的临时偏好。

长期审美偏好与单次创作需求必须分开存储。

#### Stage 4：Music Prototyping（音乐原型生成）

不建议一开始就生成完整的四分钟歌曲。

先根据 MusicSpec 生成多个 20～40 秒左右的音乐原型。

每个原型可以在音乐风格、情绪、人声、旋律、编曲等方面进行探索。

例如：

- A：安静、孤独、略带伤感。
- B：温暖、叙事感、带有希望。
- C：压抑、情绪逐渐释放。

用户试听后选择自己更喜欢的版本。

随后进行第二轮更细粒度的探索。

这里可以采用 Pairwise Preference（成对偏好比较）。

核心目标：

让用户通过试听选择表达审美，而不是通过专业术语描述审美。

#### Stage 5：Interactive Refinement（交互式修改）

用户选择原型后，进入持续修改阶段。

例如用户反馈：

"整体不错，但是副歌听起来没什么感觉。"

Agent 应该：

1. 理解用户反馈。
2. 使用音乐理解模型分析歌曲。
3. 使用 MIR 工具提取客观特征。
4. 定位可能的问题。
5. 提出多个修改假设。
6. 设计针对性的生成实验。
7. 生成新的候选版本。
8. 让用户试听和选择。

示例：

| 假设 | 修改方向 |
|---|---|
| 主歌与副歌对比不足 | 增强副歌编曲层次 |
| 旋律缺少记忆点 | 重新设计 Hook |
| 人声情绪过于平淡 | 调整演唱风格 |
| 伴奏过于复杂 | 简化乐器层次 |

这里需要特别注意：

不能只依靠 LLM 判断歌曲问题。

需要结合真实音频分析、模型能力和用户试听反馈。

另外，底层生成模型不一定支持严格的单变量控制，需要验证每次修改实际影响了哪些音乐元素。

#### Stage 6：Full Song Production（完整歌曲制作）

当用户确认音乐原型后，再进行完整歌曲制作。

主要包括：

- 完整歌词。
- 作曲与旋律。
- 编曲。
- 歌声生成。
- 伴奏生成。
- 音频后处理。
- 混音与母带处理。

Agent 将此前积累的 MusicSpec、TasteProfile 和用户反馈作为生成约束。

生成完整歌曲后，需要重新评估整体效果，不能假设短片段满意就意味着完整歌曲满意。

#### Stage 7：Evaluation & Delivery（评估与交付）

建立三个维度的评估：

| 维度 | 评估内容 |
|---|---|
| Technical Evaluation | 音质、失真、响度、歌词准确率、节奏 |
| Semantic Evaluation | 音乐风格、情绪、结构、创作意图 |
| Preference Evaluation | 是否符合用户审美、是否满意 |

前两个维度可以尽可能自动化。

最后一个维度应当由用户参与决策。

---

## 四、Music Agent 的系统架构

初步建议：

```text
                    User / Web UI
                          │
                          ▼
                 Music Producer Agent
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
      Human Understanding       Agent Decision
              │                       │
      ┌───────┼────────┐      ┌───────┼────────┐
      │       │        │      │       │        │
    Intent Preference Discovery Planning Hypothesis
    Parsing Modeling          Experiment Reflection
              │                       │
              └───────────┬───────────┘
                          │
                          ▼
                 Music Harness Layer
                          │
       ┌──────────────────┼──────────────────┐
       │                  │                  │
       ▼                  ▼                  ▼
 Music Understanding  Music Production   Evaluation
       │                  │                  │
       ▼                  ▼                  ▼
 Music Flamingo        ACE-Step           MIR Tools
 CLAP                  YuE2               Audio Analysis
 librosa               HeartMuLa          Quality Checks
 Demucs                DiffSinger
                          │
                          ▼
                  Music Artifact Store
                          │
                          ▼
                   Human Feedback
                          │
                          └────── Feedback Loop
```

### 4.1 是否需要 Multi-Agent？

第一版不建议直接构建六个独立 Agent。

可以先采用：

一个 Music Producer Agent + 一组职责明确的 Skills / Tools。

逻辑职责可以拆分为：

- Taste Modeling：用户审美建模。
- Music Analysis：音乐理解和分析。
- Creative Planning：音乐策划和创作。
- Music Production：音乐生成与编辑。
- Music Critic：问题诊断。
- Evaluation：质量评估。

但不要求这些职责必须对应六个独立 Agent。

是否需要独立 Agent，应根据状态隔离、上下文需求、任务并行性和工具权限来决定。

### 4.2 重要的 Artifact 设计

每个阶段都应该产生结构化产物，避免仅通过对话上下文传递信息。

建议：

```text
music-project/
├── intent.json
├── taste-profile.json
├── references/
│   ├── reference-a.wav
│   ├── reference-b.wav
│   └── analysis.json
├── creative/
│   ├── music-spec.json
│   └── lyrics.md
├── prototypes/
│   ├── version-a.wav
│   ├── version-b.wav
│   └── version-c.wav
├── feedback/
│   ├── preferences.jsonl
│   └── revision-plan.json
├── production/
│   ├── version-01.wav
│   └── version-02.wav
├── evaluation/
│   └── report.json
└── deliverables/
    └── final.wav
```

需要支持：

- 版本管理。
- 生成参数追踪。
- 用户反馈记录。
- 偏好模型更新。
- 失败重试。
- 局部修改。
- 历史版本回退。
- 评估报告。

---

## 五、技术选型与开源项目调研

目前可以重点研究：

| 模块 | 候选项目 |
|---|---|
| LLM | Qwen、GPT、Claude |
| Agent 编排 | LangGraph、自研 Harness |
| 音乐生成 | ACE-Step 1.5 |
| 音乐生成与编辑 | YuE2 |
| 音乐理解 | Music Flamingo |
| 音乐语义分析 | CLAP |
| 音乐结构分析 | All-In-One |
| 音频特征分析 | librosa、Essentia |
| 音轨分离 | Demucs |
| 歌词识别 | HeartTranscriptor |
| 音频处理 | FFmpeg、Pedalboard |
| 任务调度 | Temporal（按需引入） |
| 后端 | Python + FastAPI |
| 数据库 | PostgreSQL |
| 文件存储 | 本地文件系统 / MinIO |
| 前端 | React |

这些是候选技术，不代表已经完成兼容性验证。

需要逐项确认：

1. 是否有公开可用的模型权重。
2. 代码和模型权重是否采用不同许可协议。
3. 是否允许商业使用。
4. 是否支持中文。
5. 是否支持本地部署。
6. 硬件要求。
7. 推理速度。
8. 是否有 API 或 Python SDK。
9. 是否能实现我们需要的局部修改和可控生成。

特别注意：

开源代码不等于模型权重可以商用。必须单独核查模型及其依赖的许可协议。

---

## 六、竞品与开源项目调研

目前已经发现一些与本项目设计思想相似的项目：

| 项目 | 主要特点 | 借鉴方向 |
|---|---|---|
| Setloom | Agentic Music Production Harness | 音乐制作工具链和 Agent 执行环境 |
| Loudly AI Co-Producer | 对话式音乐制作、候选比较 | 用户交互和创作流程 |
| Tunee | 面向普通用户的 AI Music Agent | 产品定位和用户体验 |
| Microsoft MusicAgent | LLM + 音乐工具编排 | Tool Registry 和任务规划 |
| You and Orchestra | 多 Agent 音乐制作 | Agent 协作、质量评估 |
| YuE2 Music Skill | 音乐生成与编辑 | 音乐生产能力 |

参考资料：

- Setloom：https://github.com/appautomaton/setloom
- Loudly：https://www.loudly.com/ai-co-producer
- Tunee：https://www.tunee.io/
- MusicAgent：https://github.com/microsoft/muzic/tree/main/musicagent
- You and Orchestra：https://github.com/shibuiwilliam/YouAndOrchestra
- YuE：https://github.com/multimodal-art-projection/YuE

这些项目说明，Agentic Music Production 已经存在不少实践。

因此，我们不应该将简单的多 Agent 编排、自然语言生成音乐、A/B 试听或自动混音视为独立创新。

本项目需要重点探索的差异化方向是：

**Personalized Music Taste Modeling + Active Taste Discovery + Preference-driven Music Generation**

即通过有限的试听、对比实验和自然语言反馈，逐步发现并理解用户难以明确表达的音乐审美，并将其转化为可执行的创作决策。

这仍然是一个需要通过研究、实验和竞品验证的方向，不预设其已经形成独占性技术壁垒。

---

## 七、当前研发目标：先完成 MVP

不要一开始就构建复杂的 Multi-Agent 系统。

建议分阶段实现。

### V0.1：Reference-driven Music Generation

目标：验证音乐理解和参考驱动生成。

实现：

1. 用户输入创作意图。
2. 用户上传参考歌曲。
3. Music Understanding Model 分析参考歌曲。
4. LLM 生成 MusicSpec。
5. ACE-Step 生成歌曲。
6. 用户试听。

### V0.2：Preference-driven Generation

目标：验证用户偏好学习。

实现：

1. 生成多个候选版本。
2. 提供 A/B 试听。
3. 记录用户选择。
4. 更新 TasteProfile。
5. 根据偏好生成下一轮候选。

### V0.3：Interactive Refinement

目标：实现音乐问题诊断和交互式修改。

实现：

1. 用户通过自然语言描述不满意的地方。
2. Agent 分析音频。
3. 提出可能的问题假设。
4. 设计修改实验。
5. 通过音乐模型执行局部修改。
6. 用户再次试听和确认。

### V1.0：Personalized Music Agent

目标：形成完整的个人音乐制作 Agent。

实现：

- 长期审美档案。
- 完整歌曲制作。
- 多版本管理。
- 结构化音乐分析。
- 自动质量评估。
- 人类反馈闭环。
- 可复现的创作过程。

---

## 八、当前交接任务：先进行技术设计，不要直接编码

请先阅读并理解上述设计理念。

接下来请结合当前 Codex 工作区中的实际项目情况，完成以下任务。

### Task 1：检查现有项目

如果当前仓库已经存在代码、文档或架构设计：

- 先理解现有项目。
- 梳理现有技术栈。
- 识别已经实现的功能。
- 识别与本设计方案的差异。
- 不要直接覆盖现有实现。

如果当前仓库为空，则基于本设计理念提出项目初始化方案。

### Task 2：开展技术调研

重点调研：

1. ACE-Step 1.5 的实际生成能力、部署方式、硬件要求及 API。
2. Music Flamingo 的音乐理解能力、模型权重、推理方式及授权。
3. YuE2 的音乐生成、编辑能力以及许可限制。
4. All-In-One、CLAP、librosa 等音乐分析工具的实际适用范围。
5. Setloom、Loudly、Tunee、You and Orchestra 等竞品的功能边界。

不要只根据 README 推断技术能力。尽可能检查官方代码、模型卡、技术论文和实际接口。

### Task 3：设计系统架构

输出：

- 总体系统架构。
- Agent 职责划分。
- Tool Registry 设计。
- Music Harness 设计。
- 音乐生成工作流。
- 音乐理解工作流。
- Preference Modeling 设计。
- Feedback Loop 设计。
- Evaluation Harness 设计。
- Artifact 数据模型。
- 状态管理和任务调度方案。

重点考虑如何将通用的 Human Understanding、Agent Decision 能力与音乐领域的 Domain Harness 分离。

### Task 4：重点研究 Preference Modeling

这是本项目最值得研究的模块。

需要具体回答：

1. 如何表示用户的音乐审美？
2. 如何区分显性偏好与隐性偏好？
3. 如何表示偏好置信度和不确定性？
4. 如何从用户的 A/B 选择中更新偏好？
5. 如何设计 Active Taste Discovery？
6. 如何选择下一轮最值得生成的候选版本？
7. 如何避免重复生成无意义的音乐版本？
8. 如何区分长期偏好与单次创作需求？
9. 如何处理用户偏好随时间变化？
10. 如何验证 Preference Modeling 是否真的提高了用户满意度？

请给出可实现的算法和数据结构，不要只停留在概念层面。

### Task 5：制定 MVP 实施计划

请给出：

- 第一阶段的最小功能范围。
- 技术依赖。
- 模块划分。
- API 设计。
- 数据库设计。
- 核心数据结构。
- 关键工作流。
- 开发优先级。
- 验收标准。
- 测试方案。

### Task 6：设计决策原则

请遵守：

1. 不要为了 Multi-Agent 而 Multi-Agent。
2. 第一版优先采用单主 Agent + Skills / Tools。
3. 复杂任务使用显式 Workflow 管理。
4. 关键中间产物必须结构化并持久化。
5. 不要将所有决策都交给 LLM 自由发挥。
6. 能通过确定性工具验证的内容尽量自动化。
7. 音乐生成与音乐理解必须分离。
8. 用户的偏好模型必须具有可解释性和可追溯性。
9. 不能将模型推断出的偏好直接当作用户确认的事实。
10. 所有修改都应该能够追踪其原因、执行过程和结果。

### 最终交付

请先输出一份完整的技术设计文档，建议文件名：

`docs/architecture/music-agent-design.md`

同时整理：

- `docs/research/`：技术调研。
- `docs/architecture/`：架构设计。
- `docs/roadmap/`：实施计划。

如果已有对应文档，应先检查并整合，不要重复创建。

**当前阶段只做调研、架构设计和技术方案，不要直接开始大规模编码。**

最后，请特别关注一个核心问题：

我们最终想做的不是一个可以听懂 Prompt 的 AI 音乐生成器，而是一个能够通过持续交互，逐渐理解用户音乐审美，并自主探索、规划、执行和优化音乐创作过程的 AI Music Producer。