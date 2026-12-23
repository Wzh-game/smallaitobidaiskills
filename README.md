# smallaitobidaiskills

Using this skill might make your AI better.
使用这个技能可能让你的 AI 更好。

---

## 通用推理增强协议 · Universal Reasoning Booster

纯提示词、完全模型无关的技能包：把「顶级推理」拆成可组合的模块，按任务难度装配成 L1–L4 四档推理强度，让任何模型（GPT / Claude / Gemini / Llama / Qwen / DeepSeek / 豆包…）都能拿到更深的推理链与更稳的输出。内置 66 份领域执行手册：写代码、写文章、生成图片、数据分析、决策、谈判、项目管理、翻译……

## 在线控制台

**https://wzh-game.github.io/smallaitobidaiskills/**

打开后：左侧填任务 → 选档位（L1–L4）与领域 → 右侧依次给出

1. **系统输出**：装配好的 system / user 消息，复制即可用
2. **反编译**：指令流、模块贡献表、系统规格 JSON
3. **API**：endpoint、请求体、curl 与 Python 调用代码
4. **运行**：填入 Base URL / 模型名 / Key，直接调模型看效果

单文件、无外部依赖，另存到本地也能用。

## 安装

下载 `universal-reasoning-booster.zip`（或 `.skill`，两者内容一致），上传到支持技能 / 插件的平台即可。

包结构符合 Agent Plugins 1.0：

```
plugin.json                                根目录清单（含 $schema）
skills/universal-reasoning-booster/
├── SKILL.md                               技能主文件
├── references/  (70 份领域执行手册)
└── assets/      (推理质量检查清单)
```

## 用法

直接对 AI 说「用通用推理增强处理 X」，它会自动判断难度选档、装配提示词并执行；也可以把 `references/prompt-templates.md` 里的模板拼到任意模型的提示词前。

## 包内容

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 主指令：三层九模块、L1–L4 选档、领域路由、跨模型原则 |
| `references/reasoning-modules.md` | 九大推理模块的原理与组合规则 |
| `references/intensity-levels.md` | L1–L4 完整装配方案 |
| `references/universal-adaptation.md` | 各模型家族适配与强弱模型策略 |
| `references/prompt-templates.md` | 复制即用的提示词模板库 |
| `references/*-guide.md` | 66 份领域执行手册（代码 / 写作 / 图像 / 分析 / 商业 / 思维…） |
| `assets/reasoning-checklist.md` | 推理质量自查清单 |
