---
name: short-drama-score-pack
description: "借助 AI 为竖屏短剧一次做出8到15首原创短剧配乐。这个短剧BGM和短剧配乐工作室会按紧张、恋爱、喜感和虐心写出可循环的情绪床，音乐归你所有、可直接商用，交付带标签的短剧配乐，剪辑前先试听。适用于竖屏短剧配乐、短剧原声、恋爱底乐、紧张底乐和原创短剧音乐。"
---

# 短剧配乐·情绪床

把单集简报做成带标签的原创配乐。常规交付是 8 到 15 首器乐底乐，不是一首歌。

## 适用范围与相邻路线

竖屏短剧单集或整季需要一套可复用、剪辑方可商用的原创情绪床时，使用本 Skill。

短剧对白转到 `short-drama-voice-pack`。镜头生成转到 `ai-short-drama-shot-maker`。直播间或门店歌单转到 `livestream-bgm-pack`。给某一条成片写一条器乐转到 `short-video-bgm-studio`。游戏原声带转到 `indie-game-ost-pack`。品牌广告歌转到 `brand-jingle-studio`。

## 输入与默认值

硬输入是：

- 这一集或这一季的气质；
- 配乐要几首，或允许使用默认 10 首；
- 配乐必须覆盖的类型。

复用已知配对、悬念和排除项。只有答案会改变包规模或付费槽位时才问。
8 到 15 以外的数量也能做：确认该规模和实时费用，不要当成做不到。

安全默认：

- 用户没点名 8 到 15 之间的数量时，用 10 首。
- 槽位搭配：紧张、恋爱、喜感、虐心、追逐、揭晓和片尾底乐。
- `instrumental: true` 且不带歌词。
- 音乐槽位使用 `model: "suno-6"`。绝不省略音乐槽位的模型，也绝不悄悄在音乐槽位上使用 `auto`。
- 音效与空间环境音：当单集简报还需要戏剧性张力重音、转场呼啸、撞击提示音或安静环境声底时，使用 `beatra.audio.generate_sfx`（`{"capability": "sound_effects"}`），传 `model: "auto"`，设置 `duration_seconds` 在 `0.5` 到 `30` 秒之间（重复环境声底或室外环境声设 `loop: true`）。绝不写具体的供应商或内部音效模型 ID。
- 时长：当这个账号有音乐工具时（随包客户端的 `tools` 命令会列出 `beatra.music.edit` 和 `beatra.audio.process`；参见音乐编辑与音频处理（references/music-editing-and-audio.md）），每个槽位的目标时长作为 `duration_seconds` 发送，范围 30 到 120 秒（较短的槽位用 30，较长的槽位用 120，再由第 6 步循环）。没有音乐工具时，时长只写进提示词，不要添加时长参数。
- 给对白留位置是提示词方向，而不是单独控件。不要承诺无缝循环或采样级精确秒数：有音乐工具时，如实报告每个循环衔接得有多顺滑；没有时，要求便于循环的编曲。以实际返回时长为准。
- 后续原生编辑：交付的配乐床带有 `editable: {"native": true}` 时，若需要延展尾奏或替换局部段落，可在单独的确认卡上提供 `beatra.music.edit`（按具体操作实时计价，例如 `{"capability": "music_extend"}` 或 `{"capability": "music_replace_section"}`）。

配乐规划免费。每次 `beatra.music.generate`、`beatra.music.edit`、`beatra.audio.generate_sfx` 和 `beatra.audio.process` 后期处理调用都收费。

## 标准路径

1. 写剧集卡片和带标签的槽位表（音乐底乐，以及请求的任何张力重音、转场提示或空间环境音效槽位）。每个槽位有用途、情绪、节奏感、乐器或声源、能量和目标时长。
2. 调用 `beatra.models.list` 并传入 `{"capability":"text_to_music"}`，读取 `suno-6` 条目的 `pricing`，按槽位和合计给音乐底乐报价。有音乐工具时，再按实时的 `audio_process` 价格（调用 `beatra.models.list` 并传入 `{"capability": "audio_process"}`）加上每个槽位的后期处理调用。当整包包含音效重音或环境声底时，调用 `beatra.models.list` 并传入 `{"capability": "sound_effects"}` 从实时卡片读取这些行的价格（如要给原生编辑报价，再查具体操作的能力，例如 `{"capability": "music_extend"}` 或 `{"capability": "music_replace_section"}`）。不要用记忆里的数字。
3. 确认冻结配乐：槽位数、每个音乐槽位的提示词、曲名和时长、`instrumental: true`、音乐模型（`suno-6`）、任何音效提示词槽位（`prompt`、`duration_seconds`、`loop`、`model: "auto"`）、任何后期处理调用、整包当前最高费用，以及每个槽位、每次后期处理调用各一个不透明且稳定的 `client_request_id`。做方案不等于批准。
4. 每个槽位只通过随包的 `scripts/mcp_client.py` 提交一次。示例：

   ```text
   printf '%s' '{"model":"suno-6","prompt":"Vertical short-drama tension bed, low strings, room for dialogue, about 45 seconds, no vocals.","instrumental":true,"title":"Tension 01","duration_seconds":45,"client_request_id":"opaque-drama-tension-01"}' | python3 scripts/mcp_client.py call beatra.music.generate
   ```

   用 `beatra.audio.generate_sfx`（`model: "auto"`、`duration_seconds` `0.5`–`30`，重复环境声底设 `loop: true`）提交已确认的张力重音、转场或空间环境音槽位。没有音乐工具时，去掉 `duration_seconds`，只在 `beatra.music.generate` 的提示词里保留「about 45 seconds」的时长描述。

   不要配置、调用或使用宿主 Beatra Connector。不要使用 REST/OpenAPI 作为回退。
5. 用 `beatra.tasks.get` 轮询每个任务。按槽位顺序交付带标签配乐，附上真实时长、MIME 类型、大小、URL 或产物 ID、解析出的模型，以及 `billing.net_charged_credits`。
6. 当这个账号有音乐工具时，每个槽位对交付的底乐，针对它要配的剧情点，用一次 `beatra.audio.process` 调用做后期处理，让整套配乐以统一的响度播放。每个槽位处理第一个版本；把另一个版本列为这个槽位的备选，用户可以要求用同样的方式处理它（再做一次付费的后期处理调用，单独一张卡）。处理好的文件就是这一包；把原始版本列在它们后面。槽位明显比底乐长时（长出约 10% 以上，比如超过 120 秒的槽位），用 `operation: "loop"`，并把 `target_duration_ms` 设为该槽位的时长；底乐与槽位相差在约 10% 以内的，保留它的真实时长：运行 `normalize_loudness`，并报告相差多少；底乐比一个短于 30 秒、或需要精确到秒的槽位更长时，用 `operation: "trim"` 加 `target_duration_ms`。每个这样的调用都发送 `fade_in_ms: 300`、`fade_out_ms: 1500` 和 `loudness_lufs: -14`。淡入淡出的时长是编排上的默认值，足够短，方便剪辑；要说明用了哪些值，用户要求时再改。这些调用每一次都按实时的 `audio_process` 价格收费：它们完成的是用户已经要求的事（每个槽位的时长，以及整套配乐统一的响度），所以整包的制作卡把每一次都单独列成一行，放在它所处理的槽位旁边，写明这个价格和它自己的 `client_request_id`。某个槽位交付之后，再逐个运行它的这些调用。报告每个槽位的真实时长、用大白话讲循环的衔接处（「重复衔接处有多顺滑：0.91（满分 1），数值越高越顺滑」），以及实测响度（「所有底乐都在 −14 LUFS 左右，这是大多数流媒体平台的播放响度」）。没有这些工具时，跳过这一步；只有用户要的东西正是这一步能交付的（精确时长、整套配乐统一响度）时，才用一句话说明这项功能暂时还不可用。
7. 复核每首底乐是否给对白留位置、是否贴合槽位。读真实时长。说明宿主 Agent 听不到什么。
8. 当交付的配乐床带有 `editable: {"native": true}` 并需要加长桥段或调整段落，或当空间环境音效声底需要做 `> 30` 秒循环或 `-14 LUFS` 响度匹配（通过 `beatra.audio.process`）时，在确认卡上作为各自独立的付费行运行。

## 需要确认的决策

第一次付费调用前，确认配乐规模和实时整包估价。出示一张当前制作卡并等待：

1. 做什么 — 用用户的话说明这套配乐：每个音乐槽位一次 `beatra.music.generate` 调用，每个请求的音效/空间环境音槽位一次 `beatra.audio.generate_sfx` 调用，任何 `beatra.music.edit` 修改，有音乐工具时每次后期处理 `beatra.audio.process` 调用单独一行。
2. 积分 — `suno-6` 的实时价格（刚从 `beatra.models.list`（`text_to_music`）读到）、用到时实时的 `sound_effects` 或对应编辑操作价格（`music_extend`、`music_replace_section` 等相关操作能力），以及有音乐工具时每次后期处理调用的实时 `audio_process` 价格，按行列出并给出合计。不要用记忆里的数字。
3. 几笔 — 卡上每一行一次付费调用：每个音乐或音效槽位、每次原生音乐编辑，以及每次后期处理调用。
4. 身份 — 卡片上列出的每一行各一个新的不透明 `client_request_id`。提示词、曲名、时长、模型或数量变了，就只给变化的那些行换新标识。
5. 若停在这里 — 带标签的槽位表仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。用户说已充值后才可重试。

槽位提示词、曲名、时长、模型或数量一变，只对变化的槽位用新的请求 ID 做新的付费工作。追加一批音效或原生 `beatra.music.edit` 都是各自独立的付费步骤，各有自己的制作卡。

用户问还剩多少积分时，调用 `beatra.wallet.get`。问扣了什么时，调用 `beatra.wallet.ledger`。两者只读。不要发明账户余额或充值工具。不要把 `wallet.get` 当成每次付费提交前的必做步骤。

## 故障恢复

创建响应丢失时，只重放该槽位冻结后的同一载荷和 ID。任务 ID 丢失时，用 `beatra.tasks.list` 列出文生音乐任务，用 `beatra.tasks.get` 检查候选，先找回原槽位再做新工作。只有用户要求取消该槽位时才用 `beatra.tasks.cancel`；遇到 409 继续轮询。

## 按任务查阅参考

- 槽位卡片、载荷、轮询、恢复和复核，读短剧配乐工作流（references/workflow.md）。
- 时长、循环、淡入淡出和响度步骤，读音乐编辑与音频处理（references/music-editing-and-audio.md）。
- 授权需要处理时，再读安装与认证（references/installation-and-auth.md）。
- 首次注册读安装注册（references/installation-registration.md）。
- 任务和计费事实读任务与结果（references/tasks-and-results.md）和计费、错误与恢复（references/billing-errors-and-recovery.md）。
- 随包客户端连不上时读随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 用户要求移除本包时，再读卸载与断开连接（references/uninstall-and-disconnect.md）。

每个 Beatra 操作都使用或调用随包的 `scripts/mcp_client.py`。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
