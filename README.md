# flow-colab-digital-human

零额外 API 成本中英文真人数字人口播生产技能（Agent Skill）。依托已有的 **Google AI Pro / Ultra** 会员权益（Google Flow + Nano Banana 3 + Google Colab GPU），配合开源语音克隆（**IndexTTS**）、重画对口型（**LatentSync 1.6**）与多模态 Agent（**Google Antigravity** / Claude Code / Cursor / GPT），实现中文 4 步克隆原声对口型与英文 3 步出海口播全流程。

## 核心能力

- **三路线智能分流与算力预算**：按语种与音色诉求自动匹配最优路径，并将长文案按 8 秒呼吸上限拆段（中文 28-36 字/段，英文 18-24 词/段），提前核算 Flow 积分与 Colab 算力单元。
- **Nano Banana 3 抗显老闭嘴定妆照**：输出结构化 JSON 首帧提示词，锁定真实毛孔质感、闭嘴微笑与手部不入画约束，规避首帧张嘴引发的口型错位。
- **防字幕烧录视频表演提示词**：全英文场景与微动作调度 + 原语种纯净台词注入，支持中文 720P 起手免费超分 1080P、英文虚拟形象 360P（8 积分）免费超分 720P。
- **Colab 自动抢卡与多模态验收任务单**：一键生成包含 `24fps -> 25fps` 转帧、磁盘 85% 熔断、声纹相似度核验（`>= 0.85`）、嘴部拼图自检、原始高采样音轨无损封装及 `colab stop` 自动关机的 Agent 执行指令。

## 安装方式

### 1. 使用 Skills CLI 一键安装（兼容 Antigravity / Claude Code / Cursor / Windsurf）

```bash
npx skills add cnproduct/flow-colab-digital-human
```

### 2. 使用 GitHub CLI 安装或克隆

```bash
gh skill install cnproduct/flow-colab-digital-human
gh repo clone cnproduct/flow-colab-digital-human ~/.agents/skills/flow-colab-digital-human
```

## 触发示例

- `"我要录一段 30 秒的中文口播介绍我们的外贸 AI 培训，穿深灰衬衫坐在书房，帮我按零成本数字人方案拆段并生成全套提示词。"`
- `"帮我做一条英文出海数字人口播，向欧美买家介绍我们工厂的 OEM 实力，算一下要花多少 Flow 积分并给出提示词。"`

## License

MIT License
