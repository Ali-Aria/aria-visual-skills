# Aria Visual Skills

面向中文内容创作者的 Codex 视觉工作流合集。它包含两个可独立调用的 skill：一个负责文章正文配图，一个负责小红书封面和轮播视觉卡片。

> [!NOTE]
> **普通用户仍可在 Claude Code 中使用这两个 Skill。** 根据 [MITNC-1.0 第 2(c) 条](LICENSE#L61-L70)，你可以为自己的项目选择工具。Anthropic 及其关联方不会因此获得留存本项目内容或用其训练、评估模型的权利。
>
> 下方安装命令适用于 Codex。在 Claude Code 中可以策划文章配图、编写小红书卡片脚本。直接生成图片需要 Codex 内置的 `image_gen`。

## 包含的 skills

| Skill | 适用场景 | 默认输出 | 明确要求生图时 |
| --- | --- | --- | --- |
| `$editorial-illustrations` | 中文文章、博客、方法论、流程、结构、状态、对比或隐喻 | 16:9 正文配图策略与 shot list | 使用 Codex 内置 `image_gen` 生成白底写实 3D 极简棚拍配图 |
| `$xhs-visual-cards` | 小红书封面、轮播图、卡片配图和图文笔记 | 标题、正文、标签与逐页视觉脚本 | 使用 Codex 内置 `image_gen` 生成完整 3:4 白底手绘信息卡 |

两个 skill 都会先判断内容中真正值得视觉化的部分。只要求“规划、建议、脚本”时不会生成图片；明确说“生成图片、做图、出图、输出 PNG”时才会调用图像工具。

## 安装

需要安装支持插件的 Codex CLI。添加此 GitHub marketplace，然后安装插件：

```bash
codex plugin marketplace add Ali-Aria/aria-visual-skills
codex plugin add aria-visual-skills@aria-visual-skills
```

安装完成后，新建一个 Codex 任务。如果 skill 没有立即出现在选择器中，请重启 Codex。

也可以让 Codex 的 `$skill-installer` 从本仓库安装单个 skill，例如：

```text
用 $skill-installer 安装这个 skill：
https://github.com/Ali-Aria/aria-visual-skills/tree/main/plugins/aria-visual-skills/skills/editorial-illustrations
```

以及

```text
用 $skill-installer 安装这个 skill：
https://github.com/Ali-Aria/aria-visual-skills/tree/main/plugins/aria-visual-skills/skills/xhs-visual-cards
```

## 调用方式

在 Codex CLI 或 IDE 中输入 `$` 选择 skill，或直接在提示词里写出 skill 名称。显式调用最稳定；不写名称时，Codex 也可以根据任务与 `description` 自动匹配。

### 文章正文配图

只做配图规划，不生成图片：

```text
$editorial-illustrations 阅读这篇 Markdown，为它规划配图，不要生成图片。
```

直接生成整组配图：

```text
$editorial-illustrations 为这篇文章生成配图。
```

只为一个概念生成一张图：

```text
$editorial-illustrations 为“信息经过筛选后进入内容库”生成一张 16:9 正文配图。
```

修改已有图片：

```text
$editorial-illustrations 修改这张配图：删掉错误文字，保留原构图、材质、灯光和画幅。
```

### 小红书视觉卡片

只写内容与逐页脚本：

```text
$xhs-visual-cards 为这篇笔记生成小红书脚本，不要生成图片。
```

只生成封面：

```text
$xhs-visual-cards 为这篇笔记生成小红书图片。
```

生成完整轮播：

```text
$xhs-visual-cards 根据这篇文章生成 1 张封面和 5 张轮播图，每页单独输出完整 3:4 PNG，不要拼成九宫格。
```

## 图像能力说明

- 真正生图依赖 Codex 内置 `image_gen`，正常使用不需要提供 `OPENAI_API_KEY`。
- 如果当前客户端或运行环境没有图像生成能力，两个 skill 仍可输出配图策略、提示词和轮播脚本，但不能生成最终位图。
- skill 不会使用 SVG、HTML/CSS、Canvas、PIL 或本地脚本伪造最终图片。

## 项目结构

```text
.
├── .agents/plugins/marketplace.json
├── plugins/aria-visual-skills/
│   ├── .codex-plugin/plugin.json
│   └── skills/
│       ├── editorial-illustrations/
│       └── xhs-visual-cards/
├── LICENSE
└── NOTICE.md
```

## 更新

```bash
codex plugin marketplace upgrade aria-visual-skills
codex plugin add aria-visual-skills@aria-visual-skills
```

更新后新建一个 Codex 任务，确保新的 skill 指令被重新加载。

## 来源与致谢

`editorial-illustrations` 基于 Ian 的 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 二次开发，并在视觉方向、构图规则、工作流与提示词规范上进行了调整。原项目保留 MIT 许可，完整归属信息见 [NOTICE.md](NOTICE.md)。

`xhs-visual-cards` 不属于该项目的衍生作品。

## 问题反馈

请在 [GitHub Issues](https://github.com/Ali-Aria/aria-visual-skills/issues) 提交问题或建议。反馈时建议附上调用的 skill、原始提示词、预期结果和实际结果。

## License

Ali-Aria 的原创内容和修改部分采用 [MIT + NO CLAUDE 许可（MITNC-1.0）](LICENSE)。Ian 的原作仍适用 [MIT 许可](NOTICE.md)。
