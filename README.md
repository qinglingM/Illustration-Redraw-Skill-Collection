# Illustration Redraw Skill Collection

这是一个面向 Codex 的图片重绘 Skill 集合。目前包含：

- `pathetic-scribble-redraw`：把上传的图片重画成笨拙、潦草、低质量的 MS Paint 鼠绘风格，同时保留原图的主要色彩和大致构图。
- `visual-memory-poster`：把上传照片转换成上下对照的竖版海报，上半区保留原图，下半区呈现极简的“五秒视觉记忆”线稿。

## 环境要求

- Codex 桌面端或其他支持 Skills 的 Codex 环境
- 可用的图片生成/编辑能力
- Git（使用命令行安装时需要）

## 安装

### 方法一：使用 Git 安装

macOS 或 Linux：

```bash
git clone https://github.com/qinglingM/Illustration-Redraw-Skill-Collection.git
mkdir -p ~/.codex/skills
cp -R Illustration-Redraw-Skill-Collection/pathetic-scribble-redraw ~/.codex/skills/
cp -R Illustration-Redraw-Skill-Collection/visual-memory-poster ~/.codex/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/qinglingM/Illustration-Redraw-Skill-Collection.git
New-Item -ItemType Directory -Force "$HOME\.codex\skills"
Copy-Item -Recurse "Illustration-Redraw-Skill-Collection\pathetic-scribble-redraw" "$HOME\.codex\skills\"
Copy-Item -Recurse "Illustration-Redraw-Skill-Collection\visual-memory-poster" "$HOME\.codex\skills\"
```

如果设置了 `CODEX_HOME`，请把 Skill 安装到 `$CODEX_HOME/skills/`，而不是默认的 `~/.codex/skills/`。

### 方法二：手动安装

1. 打开本仓库的 GitHub 页面。
2. 点击 **Code → Download ZIP**。
3. 解压下载的文件。
4. 把需要安装的 Skill 文件夹（`pathetic-scribble-redraw` 或 `visual-memory-poster`）复制到：
   - macOS/Linux：`~/.codex/skills/`
   - Windows：`%USERPROFILE%\.codex\skills\`
5. 重新启动 Codex，或开启一个新任务，让 Codex 重新载入 Skills。

安装后的目录结构应为：

```text
~/.codex/skills/
├── pathetic-scribble-redraw/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── visual-memory-poster/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── prompt.md
```

## 使用方法

1. 在 Codex 中新建一个任务。
2. 上传一张需要重画的图片。
3. 输入：

```text
使用 $pathetic-scribble-redraw 重画这张图
```

也可以使用自然语言触发：

```text
把这张图重画成非常潦草、笨拙的 MS Paint 鼠绘风格
```

Codex 会读取上传的图片，使用 Skill 中预设的重绘提示词进行处理，并直接返回一张生成后的图片。

创建视觉记忆对照海报：

```text
使用 $visual-memory-poster 处理这张照片
```

## 添加额外要求

可以在调用 Skill 时追加明确约束，例如：

```text
使用 $pathetic-scribble-redraw 重画这张图，保持原来的竖版比例。
```

```text
使用 $pathetic-scribble-redraw 重画这张图，生成透明背景。
```

```text
使用 $pathetic-scribble-redraw 重画这张图，保留画面中的所有人物。
```

这些要求会附加到 Skill 的固定风格提示词后，不会替换其核心重绘风格。

## 更新

如果仓库是通过 Git 克隆的：

```bash
cd Illustration-Redraw-Skill-Collection
git pull
cp -R pathetic-scribble-redraw ~/.codex/skills/
cp -R visual-memory-poster ~/.codex/skills/
```

更新后重新启动 Codex，或开启一个新任务。

## 卸载

macOS 或 Linux：

```bash
rm -r ~/.codex/skills/pathetic-scribble-redraw
```

Windows PowerShell：

```powershell
Remove-Item -Recurse "$HOME\.codex\skills\pathetic-scribble-redraw"
```

## 常见问题

### Codex 没有识别 Skill

检查 `SKILL.md` 是否位于以下准确路径：

```text
~/.codex/skills/pathetic-scribble-redraw/SKILL.md
```

确认没有多嵌套一层同名目录，然后重新启动 Codex。

### 没有生成图片

确保当前 Codex 环境支持图片生成/编辑，并且在同一个任务中上传了源图片。这个 Skill 不会在缺少输入图片时生成结果。

### 可以一次处理多张图片吗？

默认一次只处理一张图片。如果任务中存在多张图片，请明确指出要重画哪一张。
