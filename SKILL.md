---
name: flow-colab-digital-human
description: 使用 Google AI Pro/Ultra 会员（Google Flow + Colab 跑开源 IndexTTS 与 LatentSync 1.6）搭配多模态 Agent（如 Antigravity）零额外 API 成本制作中英文真人数字人口播视频。支持长文案按 8 秒自动拆段与积分算力测算、Nano Banana 3 闭嘴抗显老定妆照 JSON 提示词定制、Flow 中英文口播表演提示词生成，以及 Colab 自动抢卡克隆声音对口型与多模态验收指令输出。当用户要求制作数字人、真人照片口播视频、Google Flow 出片、克隆声音对口型、英文出海数字人介绍或零成本数字人 SOP 时触发使用。
---
# flow-colab-digital-human

利用 Google AI Pro/Ultra 会员自带的 Google Flow 视频积分与 Colab GPU 算力，结合开源语音克隆（IndexTTS）、重画对口型（LatentSync 1.6）与多模态 Agent（如 Antigravity 或 GPT），在不调用任何额外付费 API 的前提下生成中英文真人数字人口播视频。

## When to Use

- 用户希望用自己的照片和原声制作中文数字人口播视频（抖音、视频号、知识博主口播等）
- 用户需要制作英文出海产品介绍、工厂展示或独立站真人出镜讲解视频
- 用户需要将一段长口播文案拆分为适配 Google Flow 8 秒时长限制的分段提示词并核算会员积分消耗
- 用户需要在 Google Flow 中定制抗皱纹、闭嘴、真实肤质的定妆首帧图提示词
- 用户需要生成交给 Antigravity 或其他多模态 Agent 在 Colab 上全自动执行 IndexTTS 声音克隆与 LatentSync 对口型的任务指令

## Steps

### Step 1: 路线匹配、文案拆段与额度核算

根据用户对**本人相貌、语种（中文/英文）、本人原声**三项要求，从以下三条验证路线中选择唯一最优路径：

1. **路线 A（中文 + 本人相貌 + 本人克隆原声，4 步完整版）**：Flow Nano Banana 3 生成定妆照（0 积分） -> Flow `Omni 1.2 Flash` 720P 8 秒首帧生视频（24 积分）并免费超分至 1080P（0 积分） -> Colab `IndexTTS` 10 秒原声克隆 -> Colab `LatentSync 1.6` 25 帧嘴部重画（约 2 单元/轮）。Pro 会员（每月 1000 Flow 积分 + 200 Colab 单元）每月约可产 40 段（约 5 分钟纯露脸口播）。
2. **路线 B（中文 + 本人相貌 + 系统自然男/女声，2 步精简版）**：仅执行路线 A 的前两步（定妆照 + Flow 720P 出片后免费超分至 1080P），无需 Colab。每 8 秒消耗 24 积分。
3. **路线 C（英文口播 + 本人虚拟形象，3 步极简版）**：Flow 手机扫码录制自拍创建虚拟形象 -> 叠加定妆参考照 -> Flow 360P 8 秒出片（8 积分）并免费超分至 720P（0 积分），无需 Colab。Pro 会员每月约可产 125 段（约 16 分钟纯露脸口播）。

当用户提供完整口播稿时，先执行**8 秒呼吸拆段与预算核算**：

- 将长文案按自然语义停顿拆分为每段不超过 8 秒的短句（中文每段控制在 **28-36 字**，英文每段控制在 **18-24 词**），防止模型抢话或吞字；建议穿插录屏、产品特写或 B-roll 以节省露脸积分。
- 输出分段清单及总消耗预估（Flow 总积分与 Colab 预计单元数）。

### Step 2: 生成 Nano Banana 3 闭嘴抗显老定妆照（0 积分）

Flow 首帧决定全片人物状态，且 Flow 默认容易加深眼角皱纹。引导用户在 Flow 中使用免费的 **Nano Banana 3** 上传一张本人正脸照，并根据用户的性别、眼镜/发型特征、服装和拍摄场景替换以下结构化 JSON 提示词中的变量（保持闭嘴、双手不入画、真实毛孔不磨皮、无麦克风与字幕）：

```text
Generate one image of the SAME real <person: man/woman> as in the reference photo, strictly following this JSON spec. Keep <his/her> identity unmistakable (same face shape, eyes, nose, mouth, ears, hairline, <distinctive_features e.g. black thin-frame glasses>).
{"critical_constraints": [
 "IDENTITY: exactly the <man/woman> in the reference photo, not a lookalike",
 "SKIN: real skin texture with visible pores, natural, mild under-eye shadow only, no heavy wrinkles emphasis",
 "TEXT: no text, captions, logos or app interface anywhere; <outfit e.g. plain black T-shirt without print>",
 "PHONE: no phone, microphone, tripod or second device visible",
 "EXPRESSION: mouth closed, relaxed slight smile, calm eyes, intensity 4 of 10",
 "MEDIUM: must read as an unretouched phone video frame grab",
 "HANDS: both hands below frame, nothing covering the face or chin"],
"negative_prompt": ["8K, oversharpened, HDR, airbrushed, plastic skin, waxy, doll face", "motion blur, mouth open, hand in front of face, microphone", "text, captions, watermark"],
"scene": "<scene_in_english e.g. living room in the evening, light grey sofa, warm soft key light from front-left, no harsh top light>",
"camera": "<aspect_ratio e.g. vertical 9:16> phone front camera at eye level, about 60 cm away, medium close-up from mid-chest up"}
```

### Step 3: 生成 Google Flow 口播视频提示词

根据所选路线输出可直接粘贴到 Google Flow 的分段视频提示词。场景、机位和表演细节**全部使用英文编写**，避免中文场景词被模型误烧录为画面字幕。

#### 路线 A / B（中文首帧生视频模板）

- **Flow 参数设置**：模式选“首帧生视频”，模型选 `Omni 1.2 Flash`，比例 `9:16`（横屏选 `16:9`），分辨率 `720P`，时长 `8 秒`，首帧上传 Step 2 定妆照；生成后点击超分免费升至 `1080P`。
- **提示词模板**（中文台词直接紧跟冒号后，不加引号）：

```text
Vertical 9:16 phone selfie talking-head video, one continuous shot. The <man/woman> from the first frame <posture_and_scene_in_english e.g. sits on a sofa and talks directly to the phone's front camera> like a casual Chinese creator vlog, relaxed and genuine, medium pace, with a small natural smile and one easy hand gesture rising into frame. Natural casual Mandarin Chinese <male/female> voice, warm, conversational, with tiny natural pauses between phrases. The person says exactly, in Mandarin Chinese: <中文单段台词，28至36字以内，不加引号> The speaker says the line exactly once, word for word, nothing added, then smiles and holds still. Static phone framing with tiny natural micro-movements, real skin, no beauty filter, natural room sound only. Absolutely no text, no captions, no subtitles, no watermark, no background music.
```

#### 路线 C（英文虚拟形象出片模板）

- **首次建档**：在 Flow“角色”页点击“创建我的虚拟形象”，手机扫码按提示念英文数字录制几秒上传。
- **Flow 参数设置**：素材同时勾选**“我（虚拟形象）” + Step 2 定妆参考图**（虚拟形象锁定五官与英文声纹，参考图决定气色、服装与场景），分辨率 `360P`，时长 `8 秒`（消耗 8 积分）；出片后免费超分至 `720P`。
- **提示词模板**：

```text
Vertical 9:16 phone selfie talking-head video, one continuous shot. The <man/woman> talks directly to the phone's front camera, relaxed and genuine, medium pace, with a small natural smile and one easy hand gesture rising into frame. Natural casual <male/female> voice with a <accent e.g. light Asian accent / clear American accent>, warm, conversational, with tiny natural pauses between phrases. The person says exactly, in English: <English line max 18-24 words, no quotes> The speaker says the line exactly once, word for word, nothing added, then smiles and holds still. Static phone framing with tiny natural micro-movements, real skin, no beauty filter, natural room sound only. Absolutely no text, no captions, no subtitles, no watermark, no background music.
```

### Step 4: Colab 换声与对口型自动化调度（仅路线 A）

若用户首次在本机配置 Colab CLI，提示执行一次初始化登录：

```bash
uv tool install google-colab-cli
colab usage
```

日常巡检与防空转扣费命令：`colab usage`（查余额）、`colab sessions`（查存活实例）、`colab stop`（强制关机）。

当用户准备好 Flow 视频与 10 秒干净原声后，为其生成（或在本地具备 Colab CLI 环境时直接按此规程执行）以下多模态 Agent 自动化任务单（适配 Antigravity / GPT）：

```text
我有一个 Google AI Pro 会员，Colab 命令行已经登录。请在 Colab 上帮我完成数字人的"换声 + 对口型"：

输入：
- Flow 生成的数字人视频：<视频路径列表>（对应台词：<与视频一字不差的台词原文>）
- 我的原声 10 秒：<音频路径>

步骤：
1. 申请 A100（没有就 G4），被拒就每 30 秒重试，别用 T4。开机后每隔几分钟跑一行简单代码保活。
2. 先检查磁盘余量（A100 总盘约 236G），只下载必要的模型权重文件夹，硬盘用到 85% 立刻停止并清理缓存。
3. 用 IndexTTS 克隆我的声音（若抢不到显卡，IndexTTS 可先用 CPU 跑，约 1 分钟一句），念出与视频完全一致的台词，停顿节奏对齐原视频说话停顿；用声纹模型核验相似度（目标 >= 0.85）。
4. 先用 ffmpeg 将 Flow 的 24 帧视频转为 25 帧，再用 LatentSync 1.6 按克隆声重画嘴部区域，保留原视频眼神、表情与手势。
5. 多模态自检：核验人脸相似度、音画对口型帧偏移，并截取关键几秒嘴部拼图检查是否牙齿发虚或口腔过黑；不达标则调参重跑，最多 3 轮。
6. 最终封装时使用 IndexTTS 导出的原始高采样克隆音轨合并画面，严禁使用 LatentSync 低采样输出音轨二次压缩。
7. 成片每分钟同步拉回本地目录防止实例回收丢失；全部跑完后立刻执行 colab stop 关机，确认 colab sessions 为空，并汇报总耗时与消耗的 Colab 算力单元。

预算上限 <单段填 10，多段按段数*3> 个单元，禁止调用任何付费外部接口。
```

## Gotchas

- **中文视频切勿用 360P 省积分**：Flow 360P（8 积分）在说中文时面部肌肉与嘴型明显僵硬，后期免费超分也无法修复，中文正式出片必须起手 `720P`（24 积分）再超分 `1080P`；360P 仅可用于英文虚拟形象或排错预览。
- **严禁在 Flow 视频提示词中用中文写场景**：中文场景词（如“客厅、灰沙发”）会被 Flow 当作字幕直接烧录在画面底部；场景与动作一律写英文，且末尾声明 `no subtitles`。
- **首帧必须闭嘴且手不挡脸**：首帧若张嘴或手举麦克风挡下巴，Flow 会顺着张嘴口型往下演，导致第一句口型错位且后期 LatentSync 重画边缘撕裂。
- **LatentSync 帧率与音轨双重陷阱**：Flow 原片为 `24 fps`，LatentSync 1.6 要求 `25 fps`，不先转帧会导致后半段口型持续漂移；同时 LatentSync 直出音频采样率极低，最终合成必须替换回原始克隆音轨。
- **英文虚拟形象换场景靠换图不靠改词**：路线 C 仅靠文字提示词修改背景会导致人物长相走样、音色漂移；需要更换场景或穿搭时，先用 Nano Banana 3 生成对应场景的新参考照再喂给 Flow；且虚拟形象声纹仅支持英文，强行说中文会丢失本人音色。
- **避开已实测翻车的低性价比方案**：
  - **Google Vids**：Pro 每月 25 次 1080P 英文口播自然，但中文直接报错不支持。
  - **Gemini API**：不接收参考音频输入且无免费视频额度（720P 约 0.07 美元/秒），有会员应直接用 Flow 积分。
  - **Veo 3.1 Lite**：两句以上台词极易触发音频过滤报错或后半段静音。
  - **开源 MiniMax H3**：虽可直出 1080P，但皮肤质感偏糊、笑起来法令纹过深，加 3 秒真人参考视频后嘴部仍偶发噘成 O 形。
  - **Colab 小模型自训 LoRA（如 Wan 2.1 1.3B）**：小参数容量无法兼顾本人五官、真实肤质与自然口型，易陷入恐怖谷；14B 大模型 LoRA 则超出普通 Pro 会员算力配额。
