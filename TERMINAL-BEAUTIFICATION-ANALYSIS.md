# Shorin Arch Setup - 终端美化技术栈完整分析

## 目录

1. [整体架构概览](#整体架构概览)
2. [Shell 层 - Fish Shell](#shell-层---fish-shell)
3. [命令提示符 - Starship](#命令提示符---starship)
4. [终端模拟器](#终端模拟器)
5. [配色方案 - Catppuccin](#配色方案---catppuccin)
6. [字体 - JetBrains Maple Mono + Nerd Fonts](#字体---jetbrains-maple-mono--nerd-fonts)
7. [CLI 增强工具链](#cli-增强工具链)
8. [系统信息展示 - Fastfetch](#系统信息展示---fastfetch)
9. [光标美化说明](#光标美化说明)
10. [Win11 / WSL 移植指南](#win11--wsl-移植指南)

---

## 整体架构概览

这个仓库的终端美化由以下几层组成：

```
┌─────────────────────────────────────────────────┐
│            终端模拟器 (Terminal Emulator)          │
│     Ghostty (GNOME) / Konsole (KDE) / Kitty (Niri)│
├─────────────────────────────────────────────────┤
│                  Shell - Fish Shell               │
├─────────────────────────────────────────────────┤
│              命令提示符 - Starship Prompt          │
├─────────────────────────────────────────────────┤
│       CLI 增强工具: eza, zoxide, thefuck, fzf     │
├─────────────────────────────────────────────────┤
│   配色: Catppuccin Frappé   字体: JetBrains Maple │
└─────────────────────────────────────────────────┘
```

**核心思路**：不同桌面环境用不同终端模拟器，但 Shell 层统一使用 Fish + Starship，保持一致的美化体验。

---

## Shell 层 - Fish Shell

### 是什么？

[Fish Shell](https://fishshell.com/) (Friendly Interactive Shell) 是一个开箱即用的现代化 Shell，相比 bash/zsh 最大的优势是：

- **自动补全**：基于历史和 man page 的智能补全，不需要额外插件
- **语法高亮**：输入命令时实时高亮，错误命令变红
- **无需配置**：默认就很好用，不像 zsh 需要 oh-my-zsh 才好用

### 配置文件位置

- KDE: `kde-dotfiles/.config/fish/config.fish`
- GNOME: `gnome-dotfiles/.config/fish/config.fish`

### 关键配置解析

```fish
# 1. 关闭 Fish 默认的欢迎语
set fish_greeting ""

# 2. 初始化 Starship 提示符（最关键的美化）
starship init fish | source

# 3. 初始化 zoxide（智能 cd 命令）
zoxide init fish --cmd cd | source

# 4. 用 eza 替代 ls（带颜色和图标的文件列表）
function ls
    command eza $argv
end

# 5. yazi 文件管理器集成（退出时跟随目录）
function y
    set tmp (mktemp -t "yazi-cwd.XXXXXX")
    yazi $argv --cwd-file="$tmp"
    if read -z cwd < "$tmp"; and [ -n "$cwd" ]; and [ "$cwd" != "$PWD" ]
        builtin cd -- "$cwd"
    end
    rm -f -- "$tmp"
end

# 6. thefuck 命令纠错
thefuck --alias | source

# 7. fastfetch 快捷键
abbr fa fastfetch
```

### 安装方式

```bash
pacman -S --noconfirm --needed fish
```

终端模拟器配置中设置默认 Shell 为 Fish（不是通过 `chsh`，而是在终端配置中指定）：
- Ghostty: `command = /usr/bin/fish`
- Konsole Profile: `Command=/usr/bin/fish`

---

## 命令提示符 - Starship

### 是什么？

[Starship](https://starship.rs/) 是一个跨 Shell、跨平台的命令提示符美化工具，用 Rust 编写，极快。它替代了传统的 `PS1` 变量或 `oh-my-zsh` 主题。

### 视觉效果

本仓库使用的是 **Powerline 风格彩色色块** 提示符，效果大致如下：

```
 ArchLinux  user   ~/Developer   main +2   v18.0   14:30
❯
```

每个段用不同颜色的色块包裹，色块之间用 Powerline 三角符号 `` 和 `` 过渡，形成平滑的色带效果。

### 配置文件解析 (`starship.toml`)

**KDE 色系 (粉色柔和风)**：
```toml
[palettes.colors]
color_orange = '#feb0d3'   # 粉色 - OS 和用户名背景
color_yellow = '#f2bb99'   # 橙色 - 目录背景
color_aqua = '#fdd9e7'     # 浅粉 - Git 信息背景
color_blue = '#40373a'     # 深棕 - 编程语言背景
color_bg3 = '#e0bdcb'      # 淡粉 - Docker/Conda 背景
color_bg1 = '#59404b'      # 深紫 - 时间背景
```

**GNOME 色系 (蓝色冷调风)**：
```toml
[palettes.colors]
color_orange = '#96cdf8'   # 淡蓝 - OS 和用户名背景
color_yellow = '#cfc0e8'   # 淡紫 - 目录背景
color_aqua = '#d3e5f5'     # 天蓝 - Git 信息背景
color_blue = '#27638a'     # 深蓝 - 编程语言背景
color_bg3 = '#b7c9d9'      # 灰蓝 - Docker/Conda 背景
color_bg1 = '#384956'      # 深灰蓝 - 时间背景
```

### Prompt 格式结构

```toml
format = """
[](color_orange)\           # 色块起始圆角
$os\                         # 操作系统图标 (如 Arch 的 󰣇)
$username\                   # 用户名
[](bg:color_yellow fg:color_orange)\   # 色块过渡箭头
$directory\                  # 当前目录
[](fg:color_yellow bg:color_aqua)\     # 色块过渡
$git_branch\                 # Git 分支
$git_status\                 # Git 状态 (+, -, !)
[](fg:color_aqua bg:color_blue)\       # 色块过渡
$c$cpp$rust$golang$nodejs... # 编程语言版本
[](fg:color_blue bg:color_bg3)\
$docker_context$conda$pixi\  # 容器/环境
[](fg:color_bg3 bg:color_bg1)\
$time\                       # 当前时间
[ ](fg:color_bg1)\          # 色块结尾圆角
$line_break$character"""     # 换行 + 输入光标符号
```

### 特殊符号解释

- ``: Powerline 右三角，用于色块之间的过渡（需要 Nerd Font 支持）
- ``: Powerline 左半圆，用于色块开头
- ``: Powerline 右半圆，用于色块结尾
- ``, ``, `` 等：各编程语言的 Nerd Font 图标

### 目录替换

```toml
[directory.substitutions]
"Documents" = "󰈙 "     # 文件图标替代 Documents
"Downloads" = " "      # 下载图标替代 Downloads
"Music" = "󰝚 "         # 音乐图标替代 Music
"Pictures" = " "       # 图片图标替代 Pictures
"Developer" = "󰲋 "     # 代码图标替代 Developer
```

### 命令行输入符号

```toml
[character]
success_symbol = '[](bold fg:color_green)'    # 上条命令成功: 绿色 ❯
error_symbol = '[](bold fg:color_red)'        # 上条命令失败: 红色 ❯
vimcmd_symbol = '[](bold fg:color_green)'     # Vim 普通模式: 绿色 ❮
vimcmd_replace_one_symbol = '[](bold fg:color_purple)'  # Vim 替换模式
vimcmd_visual_symbol = '[](bold fg:color_yellow)'       # Vim 可视模式
```

### 安装方式

```bash
pacman -S --noconfirm --needed starship
```

配置文件放置到 `~/.config/starship.toml`。

---

## 终端模拟器

### Ghostty (GNOME 方案)

[Ghostty](https://ghostty.org/) 是一个用 Zig 编写的现代 GPU 加速终端模拟器。

**配置文件**: `~/.config/ghostty/config`

```ini
theme = Matugen                        # 动态 Material You 主题
command = /usr/bin/fish                # 默认 Shell
background-opacity = 0.88             # 88% 不透明度（半透明效果）
font-family = "JetBrains Maple Mono"  # Nerd Font 等宽字体
font-size = 15                        # 字号
window-padding-x = 10                 # 左右内边距
window-padding-y = 10                 # 上下内边距
confirm-close-surface = false         # 关闭时不确认
```

**主题文件** (`~/.config/ghostty/themes/`):
- `Matugen` - Material You 动态生成主题（背景 #101417，深色）
- `catppuccin-frappe.conf` - Catppuccin Frappé 配色
- `catppuccin-macchiato.conf` - Catppuccin Macchiato 配色
- `colors.conf` - 自定义粉色调配色

### Konsole (KDE 方案)

KDE 自带的终端模拟器。

**Profile 配置** (`~/.local/share/konsole/配置方案 1.profile`):

```ini
[Appearance]
ColorScheme=Catppuccin-Frappe          # 使用 Catppuccin 配色
Font=JetBrains Maple Mono,15           # 字体和大小

[General]
Command=/usr/bin/fish                  # 默认 Shell
TerminalMargin=1                       # 终端内边距
```

**配色文件** (`~/.local/share/konsole/Catppuccin-Frappe.colorscheme`):
- 背景色: RGB(48, 52, 70) — 深蓝灰色
- 前景色: RGB(198, 208, 245) — 淡紫白色
- 透明度: 0.8 (80%)

### Kitty (Niri/Wayland 方案)

[Kitty](https://sw.kovidgoyal.net/kitty/) 是另一个 GPU 加速终端。在 Niri 桌面环境中使用。

---

## 配色方案 - Catppuccin

### 是什么？

[Catppuccin](https://github.com/catppuccin/catppuccin) 是一个极受欢迎的社区配色方案，提供 4 种色调：

| 变体 | 特点 | 本仓库使用 |
|------|------|-----------|
| Latte | 亮色 | 未使用 |
| **Frappé** | **中深色** | **KDE + GNOME 主力配色** |
| Macchiato | 深色 | GNOME 备选 |
| Mocha | 最深色 | 未使用 |

### Frappé 核心色值

| 用途 | RGB | 效果 |
|------|-----|------|
| 背景 | (48, 52, 70) | 带蓝调的深灰 |
| 前景 | (198, 208, 245) | 柔和的淡紫白 |
| 红色 | (231, 130, 132) | 珊瑚粉红 |
| 绿色 | (166, 209, 137) | 薄荷绿 |
| 黄色 | (229, 200, 144) | 暖黄 |
| 蓝色 | (140, 170, 238) | 天蓝 |
| 紫色 | (202, 158, 230) | 薰衣草紫 |
| 青色 | (153, 209, 219) | 水蓝 |

### Matugen 动态主题

GNOME 方案还使用了 [Matugen](https://github.com/InioX/matugen)，这是一个 Material You 风格的动态颜色生成器，可以根据壁纸自动生成配色方案。

---

## 字体 - JetBrains Maple Mono + Nerd Fonts

### 主字体: JetBrains Maple Mono

这是 JetBrains Mono 的一个社区变体 (ttf-jetbrains-maple-mono-nf-xx-xx)，特点：

- 等宽编程字体
- **Nerd Font 补丁版**：内置 Powerline 符号、开发图标
- 支持连字 (ligatures)
- 中文友好

### 字体回退配置 (`~/.config/fontconfig/fonts.conf`)

```xml
<!-- 等宽字体优先级 -->
<alias>
  <family>monospace</family>
  <prefer>
    <family>JetBrains Maple Mono</family>  <!-- 首选 -->
    <family>JetBrains Mono</family>         <!-- 备选 -->
    <family>Adwaita Mono</family>           <!-- 兜底 -->
  </prefer>
</alias>

<!-- 无衬线字体（中文支持）-->
<alias>
  <family>sans-serif</family>
  <prefer>
    <family>Source Han Sans CN</family>     <!-- 思源黑体 -->
    <family>Noto Sans CJK SC</family>      <!-- Noto 中文 -->
  </prefer>
</alias>
```

### 安装方式

```bash
# 官方源 - JetBrains Mono Nerd Font
pacman -S --noconfirm --needed ttf-jetbrains-mono-nerd

# AUR - JetBrains Maple Mono (NF 补丁版)
yay -S --noconfirm --needed ttf-jetbrains-maple-mono-nf-xx-xx

# 中文字体
pacman -S --noconfirm --needed adobe-source-han-serif-cn-fonts \
    adobe-source-han-sans-cn-fonts noto-fonts-cjk noto-fonts noto-fonts-emoji
```

### 为什么需要 Nerd Font？

Starship 的 Powerline 色块过渡符号 (``, ``, ``) 和各种图标 (``, ``, ``, `󰣇` 等) 都来自 Nerd Font 字符集。**没有 Nerd Font，提示符会显示为乱码方块**。

---

## CLI 增强工具链

### 完整工具清单

| 工具 | 替代什么 | 作用 | 安装 |
|------|---------|------|------|
| **eza** | `ls` | 带颜色、图标、Git 状态的文件列表 | `pacman -S eza` |
| **zoxide** | `cd` | 智能目录跳转，记住常用路径 | `pacman -S zoxide` |
| **thefuck** | 无 | 输错命令后输入 `fuck` 自动纠正 | `pacman -S thefuck` |
| **fzf** | 无 | 模糊搜索器，用于 pac/pacr 函数 | `pacman -S fzf` |
| **bat** | `cat` | 带语法高亮的文件查看器 | `pacman -S bat` |
| **yazi** | 无 | TUI 文件管理器（可预览图片） | `pacman -S yazi` |
| **btop** | `top/htop` | 美观的系统资源监控器 | `pacman -S btop` |
| **jq** | 无 | JSON 处理器 | `pacman -S jq` |
| **fastfetch** | `neofetch` | 快速系统信息展示 | `pacman -S fastfetch` |

### 一键安装命令

```bash
pacman -S --noconfirm --needed thefuck starship eza fish zoxide jq fastfetch fzf bat yazi btop
```

### fzf 包管理器（GNOME 版特色功能）

GNOME 的 `config.fish` 中定义了两个实用函数：

- `pac` — 用 fzf 模糊搜索并安装软件包（区分官方源/AUR，标记已安装状态）
- `pacr` — 用 fzf 模糊搜索并卸载软件包

---

## 系统信息展示 - Fastfetch

### 配置文件 (`~/.config/fastfetch/config.jsonc`)

Fastfetch 配置展示的信息按颜色分三组：

- **蓝色组 (#96cdf8)**: OS、内核、包数量、用户名
- **紫色组 (#cfc0e8)**: 窗口管理器、桌面环境、Shell、终端、终端字体
- **浅蓝组 (#d3e5f5)**: 主机名、CPU、内存、GPU、显示器、磁盘

### 二次元老婆脚本 (`fastfetch-random-wife.sh`)

输入 `f` 命令会运行一个脚本，从三个 API 随机下载动漫角色图片作为 fastfetch 的 logo：

- `api.waifu.im` — Waifu 图片 API
- `nekos.best` — Nekos API
- `api.waifu.pics` — Waifu Pics API

图片缓存在 `~/.cache/fastfetch_waifu/`，有库存管理机制（最多 100 张，低于 60 张时后台补货）。

---

## 光标美化说明

### 终端文字光标 (Cursor)

光标颜色在终端主题中定义：

**Ghostty Catppuccin Frappé**:
```
cursor-color = f2d5cf     # 温柔粉色光标
cursor-text = 303446      # 光标上的文字颜色
```

**Ghostty Matugen**:
```
cursor-color = #e0e3e8    # 浅灰白光标
cursor-text = #c1c7ce
```

**Ghostty 自定义**:
```
cursor-color = #eedfe3    # 淡粉光标
cursor-text = #d4c2c8
```

### Starship 的输入光标符号

Starship 用不同的 Unicode 符号来指示当前状态和模式：

- 命令成功: `❯` (绿色)
- 命令失败: `❯` (红色/粉色)
- Vim Normal 模式: `❮` (绿色)
- Vim Replace 模式: `❮` (紫色)
- Vim Visual 模式: `❮` (黄色)

### 系统鼠标光标

本仓库**没有包含系统鼠标光标主题**的配置。鼠标光标美化通常是桌面环境层面的设置（KDE 系统设置 / GNOME Tweaks），不在终端美化范畴内。

---

## Win11 / WSL 移植指南

### 可移植性评估

| 组件 | Win11 原生 | WSL | 难度 |
|------|-----------|-----|------|
| Fish Shell | 不支持 | 完全支持 | WSL 简单 |
| Starship | **完全支持** | 完全支持 | 简单 |
| eza / zoxide / bat | 部分支持 | 完全支持 | 中等 |
| thefuck | **完全支持** | 完全支持 | 简单 |
| fastfetch | **完全支持** | 完全支持 | 简单 |
| Ghostty | 不支持 | 不支持(GUI) | 不可行 |
| Catppuccin 配色 | 支持 (Windows Terminal) | 通过终端继承 | 简单 |
| Nerd Font | **完全支持** | 通过终端继承 | 简单 |

### 方案 A: WSL 中完整复刻 (推荐)

在 WSL (Ubuntu/Arch) 中可以几乎 1:1 复刻整个终端体验。

#### 步骤 1: Windows Terminal 设置

Windows Terminal 是 WSL 的宿主终端，负责字体和配色。

1. 安装 [JetBrains Mono Nerd Font](https://www.nerdfonts.com/font-downloads)，在 Windows 端安装字体
2. Windows Terminal → 设置 → 配置文件(WSL) → 外观:
   - 字体: `JetBrainsMono Nerd Font` 或安装 `Maple Mono NF`
   - 字号: 15
   - 透明度: 88%
   - 配色: 导入 Catppuccin Frappé ([catppuccin/windows-terminal](https://github.com/catppuccin/windows-terminal))

#### 步骤 2: WSL 内安装工具

```bash
# Ubuntu/Debian WSL
sudo apt update
sudo apt install fish

# 安装 Starship
curl -sS https://starship.rs/install.sh | sh

# 安装其他工具
sudo apt install fzf jq bat
# eza, zoxide 可能需要通过 cargo 或 homebrew 安装
cargo install eza zoxide

# 或者使用 Homebrew for Linux
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install eza zoxide thefuck fastfetch
```

#### 步骤 3: 复制配置文件

```bash
# Fish 配置
mkdir -p ~/.config/fish
cp kde-dotfiles/.config/fish/config.fish ~/.config/fish/config.fish

# Starship 配置
cp kde-dotfiles/.config/starship.toml ~/.config/starship.toml

# Fastfetch 配置
mkdir -p ~/.config/fastfetch
cp gnome-dotfiles/.config/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc

# 设置 Fish 为默认 Shell
chsh -s /usr/bin/fish
```

### 方案 B: Win11 PowerShell/CMD 美化

如果不想用 WSL，可以在 Windows 原生环境中实现部分效果。

#### Starship (核心，完全支持 Windows)

```powershell
# 用 winget 安装
winget install --id Starship.Starship

# 在 PowerShell 配置文件中添加（$PROFILE）
Invoke-Expression (&starship init powershell)
```

将 `starship.toml` 复制到 `~/.config/starship.toml` (Windows 路径: `C:\Users\你的用户名\.config\starship.toml`)。

#### Windows Terminal 配色

在 Windows Terminal 的 `settings.json` 中添加 Catppuccin Frappé 配色方案：

```json
{
    "name": "Catppuccin Frappé",
    "background": "#303446",
    "foreground": "#C6D0F5",
    "cursorColor": "#F2D5CF",
    "selectionBackground": "#44495D",
    "black": "#51576D",
    "red": "#E78284",
    "green": "#A6D189",
    "yellow": "#E5C890",
    "blue": "#8CAAEE",
    "purple": "#F4B8E4",
    "cyan": "#81C8BE",
    "white": "#B5BFE2",
    "brightBlack": "#626880",
    "brightRed": "#E78284",
    "brightGreen": "#A6D189",
    "brightYellow": "#E5C890",
    "brightBlue": "#8CAAEE",
    "brightPurple": "#F4B8E4",
    "brightCyan": "#81C8BE",
    "brightWhite": "#A5ADCE"
}
```

#### 其他可用 Windows 工具

```powershell
winget install fastfetch
winget install sharkdp.bat
# zoxide 支持 PowerShell
winget install ajeetdsouza.zoxide
# 在 $PROFILE 中添加:
Invoke-Expression (& { (zoxide init powershell | Out-String) })
```

### 方案 C: 推荐的终端模拟器替代品 (Win11)

Ghostty 不支持 Windows，以下是替代品：

| 终端 | 特点 | 推荐度 |
|------|------|--------|
| **Windows Terminal** | 微软官方，支持 WSL，GPU 加速 | 首选 |
| **WezTerm** | 跨平台，Lua 配置，GPU 加速 | 推荐 |
| **Alacritty** | 极简高性能，TOML 配置 | 推荐 |
| **Tabby** | Electron 基础，丰富插件 | 可选 |

以上终端都支持 Nerd Font、透明背景、自定义配色。

---

## 总结：美化效果的核心要素

1. **Starship + Nerd Font** = 彩色色块提示符（这是视觉冲击力最强的部分）
2. **Catppuccin 配色** = 统一的柔和色调
3. **Fish Shell** = 开箱即用的语法高亮和自动补全
4. **eza** = 带图标和颜色的 `ls`
5. **终端透明度 (0.88)** = 半透明效果
6. **fastfetch + 二次元图片** = 打开终端的仪式感

其中 **Starship 和 Nerd Font 是最容易移植到任何平台的**，也是美化效果最核心的两个组件。只要安装这两个，无论是 Windows、macOS 还是 Linux，都能获得相同的提示符美化效果。
