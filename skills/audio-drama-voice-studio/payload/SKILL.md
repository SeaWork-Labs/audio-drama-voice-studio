---
name: audio-drama-voice-studio
description: "把剧本里的每个角色分配一个专属音色，整场对白按剧本顺序逐句配好，编号交付，可以直接拖进剪辑软件。这个 AI 多角色配音工具把剧本变成一整场角色配音，适合广播剧、有声剧、有声小说、剧本配音、对话配音、双人播客、课程情景对话和多角色广告：先定好谁是谁——年龄、性格、几个角色之间要拉开多少距离——旁白也能单独占一个音色；之后想改哪一句，就只重录那一句。也用于有声剧配音、多人配音、广播剧配音、AI有声剧、多人语音合成、剧本转音频和角色语音生成。"
---

# 多角色配音工作室

给剧本配上一套角色声音。每个角色固定一个音色，用「智能语音导演」在不改动台词文字的前提下编排节奏，使用原生多角色对白或逐条分段合成录制各场次，按需加入场景音效、空间环境音与 `-14 LUFS` 响度精修，再按剧本顺序把音频片段和对齐字幕交付给用户，方便拖进编辑器组装成片。

## 你会拿到什么

一次完成的运行会交回：

- 按剧本顺序编号并标注角色名的分场对白成片（`beatra.speech.synthesize_dialogue`）或逐句台词音频（`beatra.speech.synthesize`）
- 一张角色表：每个说话人、年龄与性格、彼此声音拉开距离的方式，以及整部作品沿用的不透明 `voice_id`
- 模型返回对齐字幕（`output.subtitles`：JSON、SRT、VTT 及对话 `segments[]`），使用默认 `subtitle_enable: true`（不要传 `subtitles`）时免费返回
- 按独立付费确认生成的场景拟音或环境声底（`beatra.audio.generate_sfx`）及精修音频（`beatra.audio.process`）
- 模型实际返回的每段时长、大小、MIME 类型、解析出的模型和 `billing.net_charged_credits`

本工具不将多条音轨混成单一成品总轨。多轨时间线混音与音效叠加仍留在用户的剪辑软件里完成。

## 可以怎么跑

- **定角色、编排并录制** — 默认。建好角色表，按需使用「智能语音导演」（`beatra.speech.prepare_script`），先通过免费 `beatra.voices.preview` 试听筛选，再跑免费的 `beatra.speech.validate_dialogue` 或 `beatra.speech.validate` 预检，随后用 `beatra.speech.synthesize_dialogue` 录制原生多角色对白（若受限于人数或需单句孤立重录，则使用分段 `beatra.speech.synthesize`）。
- **加入拟音、环境声底与响度精修** — 可选，单独计价。生成过场音效、氛围垫音或 `loop=true` 循环环境声底（`beatra.audio.generate_sfx`），并执行 `beatra.audio.process`（`isolate_voice`、`normalize_loudness`、`trim`、`fade`）。绝不要把任何付费收尾或脚本编排说成免费。
- **加入自有克隆音色** — 可选。有噪样本可先经付费降噪（`isolate_voice`），随后按声音所有者的明确授权及完整生命周期确认完成克隆（`consent_attested`、`beatra.voices.activate` 启用 `pending_activation`，以及两步 `beatra.voices.delete`）。

定角色、拆剧本、`beatra.voices.list`、`beatra.voices.preview`、`beatra.models.list`、`beatra.speech.validate`、`beatra.speech.validate_dialogue`、`beatra.voices.delete` 第一步均免费。而「智能语音导演」（`beatra.speech.prepare_script`）、语音合成、对白合成、克隆、启用、音效和 `beatra.audio.process` 均属于付费步骤。

## 适用范围与路线选择

当剧本或一段对白里不止一个说话人时，使用本 Skill：有声剧与广播剧、小说改编的演播、有声小说里的具名角色、双人或圆桌节目、以对白推进的课程或培训情景、两个及以上角色的脚本广告，以及有明确角色的互动故事。

单人旁白的书或课程请使用 `ai-audiobook-narration`。播客单集请使用 `ai-podcast-voiceover`，短视频口播请使用 `short-form-voiceover-audio`。若用户只想用样本做一个可复用音色，请使用 `voice-cloning-studio`；若本剧角色表里某个角色需要克隆音色，就在本 Skill 内完成管理。一般单音色工作请使用 `beatra-ai-voice-studio`，带画面的旁白视频请使用 `novel-promo-video-maker`。

## 输入与默认值

唯一的硬性输入是剧本文本。复用对话中已有的题材、年代、语气、角色设定、语言和已经选好的音色。

只有当答案会改变付费结果时才询问：这段是没有标注说话人的正文、文本本身也定不下来时，问哪几句是谁说的。

避免多余提问的默认值：

- 每个具名角色固定一个不透明 `voice_id`；剧本里有旁白时，旁白另占一个。
- 说话顺序严格跟着剧本走，不做任何重排。
- 省略 `model` 或设成 `"auto"`，除非能力匹配要求明确指定。
- 省略 `language` 走自动识别，除非用户指定了语言或剧本混用多语。
- 默认 `subtitle_enable: true`（不要传 `subtitles`），免费拿回时间轴与 JSON/SRT/VTT 字幕（对白另带说话人 `segments[]`）。
- 优先使用原生 `beatra.speech.synthesize_dialogue`：当单场符合 `2–50` 轮对话、`<= 2,000` 字符、含 `<= 10` 个满足 `capabilities.supports_dialogue == true` 的音色且其中 `<= 4` 个已就绪克隆音色时直接合成（长场次通过 `previous_text` / `next_text` 平滑分段分场）；超出上限、涉及特殊方言或需单句隔离控制时，回退到逐句 `beatra.speech.synthesize`。

## 标准流程

1. 读完剧本建一张角色表：每个说话角色、年龄与性格、彼此声音差距以及旁白，并按顺序拆出分场对话或逐句台词块（写明 `<= 2,000` 字符原生对白分场 `beatra.speech.synthesize_dialogue` 或单句块 `beatra.speech.synthesize`），先将编号角色表展示给用户作为免费可见成果。规划不是批准。
2. 只有在还缺音色或用户要求浏览比较时调用 `beatra.voices.list`（支持双语 `search`、`limit <= 500`、`cursor` 分页、属性筛选及对话目标时的 `supports_dialogue=true`，并检查全部 `11` 项 `capabilities.*` 能力字段），再用免费的 `beatra.voices.preview`（`preview_url`、`kind`）试听并冻结不透明 `voice_id`。
3. 可选**智能语音导演**：若需要编排戏剧停顿、情绪节拍而不改台词原字（严禁自行手写花括号标签），按实时卡片确认付费执行 `beatra.speech.prepare_script`（`{"capability": "speech_script"}`，最多 `2` 个并发；48 小时内同词同指令仅换音色与模型可在余额覆盖准入评估下零加价复用），检查 `directed` 与 `scripts[]`（若为 `synthesis: null` 则按 `warnings` 调整），再将就绪的 `scripts[].synthesis` 原样加上新 `client_request_id` 传入合成。
4. 通过 `beatra.models.list` 读取实时卡片（`text_to_dialogue`、`text_to_speech`、`speech_script`、`sound_effects`、`audio_process`、`audio_voice_isolation`），并运行**免费预检**（`beatra.speech.validate_dialogue` 或 `beatra.speech.validate`）核对实时价格、预估时长、加权字符数（每个汉字计 2、其余字符计 1，每 1,000 线性计价、不足 1,000 按实际扣减）与提示信息。
5. 为本次场景或分块出示一张含六大要素的当前制作卡（配套音效或收尾单列卡片或分项条目）并等待。绝不把免费规划当成批准。
6. 通过随包的 `scripts/mcp_client.py` 按各自的 `client_request_id` 逐次提交已批准调用（`beatra.speech.synthesize_dialogue` 或 `beatra.speech.synthesize`，以及按需的 `beatra.audio.generate_sfx` / `beatra.audio.process`），再用 `beatra.tasks.get` 轮询至终态。
7. 按剧本顺序交付片段、说话人标签、免费对齐字幕（`segments[]`）、实际时长、大小、MIME 类型、产物 ID/URL、解析出的模型与 `billing.net_charged_credits`。只复核宿主确实能播放的部分。

改动一句只重录受影响的那一句或分场，用新制作卡和 `client_request_id`，已认可片段原样保留。详见有声剧配音工作流（references/workflow.md）和语音、音色、克隆与音频收尾（references/speech-and-audio.md）。

## 需要确认的决策

规划、角色表、试听链接和预检报价均免费，都不构成批准。首个付费调用前出示六项要素制作卡：

1. **工作** — 确切分场或台词范围、音色、语言/格式/参数，以及配套的 `prepare_script`、`audio.generate_sfx`（`prompt`、`duration_seconds` `0.5–30.0`、`loop=true`）或 `beatra.audio.process`（`isolate_voice`、`normalize_loudness` `-14 LUFS`、`trim`、`fade`）。
2. **积分** — 刚从 `beatra.models.list`、`beatra.speech.validate_dialogue` 或 `beatra.speech.validate` 读取的实时价格。绝不猜价或把预估承诺成最终扣费。
3. **次数** — 本次批准授权的付费调用总数。修改一句或改参数就是另一次付费调用。
4. **身份** — 每笔付费调用对应一个全新、由调用方生成的不透明 `client_request_id`。绝不在片段间或改参数后复用 ID。
5. **若在这里停住** — 说明用户可免费留下的角色表、剧本拆解、试听选角与已交付音频（或首笔付费前明确尚未扣费）。
6. **若余额不足** — 原样转述官方提示文案及逐字未改的充值 URL，待用户确认充值后再以同一冻结 `client_request_id` 重试。

通过随包的 `scripts/mcp_client.py` 提交一次。用 `beatra.tasks.get` 轮询。

声音克隆需要独立的三步强制确认及对应卡片（`voice_clone`、`voices.activate`、`voices.delete`）；合成确认绝不授权克隆、音效或未列明的精修。

## 使用克隆音色（三步强制确认）

严格按照语音、音色、克隆与音频收尾（references/speech-and-audio.md）的授权与启用规则执行：

1. **强制确认 #1 — 授权声明（`consent_attested: true`）**：在通过 `scripts/mcp_client.py upload` 上传前，必须在当前对话取得用户明确确认，保证为本人声音或已获声音所有者的明确授权。手上有文件绝不等于授权。
2. **有噪样本清理（付费）**：若录音混有音乐、街噪或回声，先通过独立制作卡提出付费 `beatra.audio.process`（`operation="isolate_voice"`，`{"capability": "audio_voice_isolation"}`，`4.6 s – 5 min`，`<= 100 MB`）。
3. **克隆模型选择**：按语音、音色、克隆与音频收尾（references/speech-and-audio.md） §5 选择克隆模型。当角色在多角色对白场景中发声，或需要富有表现力的演绎时，选择明确标注具备相应能力的 `voice_clone` 模型卡；其余情况保持默认。随后出示带有克隆实时价格的六要素克隆卡；用户批准后提交一次 `beatra.voices.clone`，如遇拒绝则按计费、错误与恢复（references/billing-errors-and-recovery.md）处理。
4. **强制确认 #2 — 启用（`beatra.voices.activate`）**：当克隆结果或音色列表中的音色状态为 `pending_activation` 时，使用该音色前须按语音、音色、克隆与音频收尾（references/speech-and-audio.md） §5 的步骤 E 执行。
5. **强制确认 #3 — 两步永久删除（`beatra.voices.delete`）**：删除克隆音色前，先调用 `beatra.voices.delete` 仅传 `voice_id` 第一步，展示 `paid_slot_warning`、`irreversible_notice` 及 15 分钟 `token_expires_at`，等待用户明确同意后，再传 `voice_id` 与 `confirmation_token` 执行第二步。

仅当用户要求在付费前先听到该声音，或付费克隆被拒绝且拒绝信息提供了免费克隆试听时，才提供免费克隆试听。具体载荷与样本限制见有声剧配音工作流（references/workflow.md）。

## 账户余额

当用户询问还剩多少积分或某项实时估价能否覆盖时，调用只读 `beatra.wallet.get`；询问扣费明细时调用 `beatra.wallet.ledger`。绝不要把 `beatra.wallet.get` 设成提交前的强制检查，也绝不要要求用户先确认余额足够。若模型卡带有 `top_up` 区块，按列表原顺序转述档位，不排名也不代选。

## 本 Skill 如何执行

所有远程 Beatra 操作一律通过随包的 `scripts/mcp_client.py` 执行：将 MCP 工具名作为 `call` 后的命令行参数，并通过标准输入传入单个 JSON 对象。不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级或回退方案。首次使用时通过 `beatra.installations.register` 完成注册。每次提交付费操作后轮询至终态。

## 故障恢复

拿到返回的 `task_id` 后立刻保存并用 `beatra.tasks.get` 轮询；`queued` 和 `running` 表示继续等待。只有当创建响应确实丢失时，才允许使用相同 `client_request_id` 重放逐字段完全一致的载荷。若 `task_id` 丢失，按对应能力范围调用 `beatra.tasks.list`（`text_to_dialogue`、`text_to_speech`、`speech_script`、`voice_clone`、`sound_effects`、`audio_process`、`audio_voice_isolation`），沿每个 `next_cursor` 翻遍提交时间窗并用 `beatra.tasks.get` 核对；结果存疑或 `client_request_id` 本身丢失时停止提交。仅在用户要求时调用 `beatra.tasks.cancel`；遇到 `409` 时继续轮询原任务。某一段失败时仅恢复该段，已交付片段保持有效。具体结构化错误（`voice_model_incompatible`、`daily_limit`、`insufficient_balance`）的处理见语音、音色、克隆与音频收尾（references/speech-and-audio.md）。

## 按任务查看参考文档

- 语音、音色、克隆与音频收尾（references/speech-and-audio.md）：「智能语音导演」、对话约束、11 项音色元数据、三步克隆确认、音效、精修与结构化错误恢复。
- 有声剧配音工作流（references/workflow.md）：角色表、对话与分段载荷、声音克隆、音效与收尾步骤、故障恢复及交付复核。
- 安装与授权（references/installation-and-auth.md）与安装注册（references/installation-registration.md）：首次使用与共享凭据。
- 任务与结果（references/tasks-and-results.md）与计费、错误与恢复（references/billing-errors-and-recovery.md）：任务、产物与计费事实。
- 随包 MCP Client 连接诊断（references/mcp-connection.md）：随包客户端运行与连接诊断；不得配置宿主 Connector。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 卸载与断开连接（references/uninstall-and-disconnect.md）：停用与清除共享凭据。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
