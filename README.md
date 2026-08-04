# Illustration Redraw Skill Collection

一组面向 Codex 的图片重绘 Skills。上传一张图片并调用相应 Skill，即可按预设风格完成图片转换。

## 包含的 Skills

| Skill | 效果 |
| --- | --- |
| `alt-comic-redraw` | 将图片重绘成极简平涂另类漫画：保留主体、构图和动作，使用笨拙手绘线条、简化配色和一句克制的冷幽默小字。 |
| `pathetic-scribble-redraw` | 将图片重画成笨拙、潦草、低质量的 MS Paint 鼠绘风格，同时保留原图主要色彩和大致构图。 |

## 环境要求

- Codex 桌面端或其他支持 Skills 的 Codex 环境
- 可用的图片生成或图片编辑能力
- Git（命令行安装时需要）

## 安装

### 安装整个合集

macOS 或 Linux：

```bash
git clone https://github.com/qinglingM/Illustration-Redraw-Skill-Collection.git
mkdir -p ~/.codex/skills
cp -R Illustration-Redraw-Skill-Collection/alt-comic-redraw ~/.codex/skills/
cp -R Illustration-Redraw-Skill-Collection/pathetic-scribble-redraw ~/.codex/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/qinglingM/Illustration-Redraw-Skill-Collection.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills"
Copy-Item -Recurse "Illustration-Redraw-Skill-Collection\alt-comic-redraw" "$HOME\.codex\skills\"
Copy-Item -Recurse "Illustration-Redraw-Skill-Collection\pathetic-scribble-redraw" "$HOME\.codex\skills\"
```

如果设置了 `CODEX_HOME`，请安装到 `$CODEX_HOME/skills/`，而不是默认的 `~/.codex/skills/`。

### 只安装一个 Skill

只复制需要的 Skill 文件夹即可。以 `alt-comic-redraw` 为例：

```bash
cp -R Illustration-Redraw-Skill-Collection/alt-comic-redraw ~/.codex/skills/
```

安装后开启一个新的 Codex 任务，让 Codex 重新载入 Skills。

## 使用方法

### 极简平涂另类漫画

上传一张图片，然后输入：

```text
使用 $alt-comic-redraw 转换这张图片
```

它会保留原图的主体、动作、构图与物体关系，删减背景细节，并生成极简平涂、克制冷幽默的另类漫画插画。

### 潦草鼠绘

上传一张图片，然后输入：

```text
使用 $pathetic-scribble-redraw 重画这张图
```

它会把原图重画成故意笨拙、潦草的 MS Paint 鼠绘效果。

## 目录结构

```text
Illustration-Redraw-Skill-Collection/
├── alt-comic-redraw/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
├── pathetic-scribble-redraw/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── README.md
```

## 更新

```bash
cd Illustration-Redraw-Skill-Collection
git pull
cp -R alt-comic-redraw ~/.codex/skills/
cp -R pathetic-scribble-redraw ~/.codex/skills/
```

更新后重新启动 Codex，或开启一个新任务。

## 常见问题

### Codex 没有识别 Skill

确认 `SKILL.md` 没有多嵌套一层目录。例如：

```text
~/.codex/skills/alt-comic-redraw/SKILL.md
```

然后重新启动 Codex，或开启一个新任务。

### 没有生成图片

确认当前环境支持图片生成或编辑，并在同一个任务中上传源图片。两个 Skills 都需要输入图片，不会在缺少图片时凭空生成结果。

### 可以一次处理多张图片吗？

默认一次处理一张。如果任务中有多张图片，请明确指出需要转换哪一张。
