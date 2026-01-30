# Zellij + WSL + Windows 剪贴板：说明（滚动区、`e` 进编辑器、`y` 复制）

这份笔记记录一个常见的 WSL 使用场景：

- 在 WSL 里用 `zellij`。
- 在 zellij 里用 `EditScrollback`（按 `e`）把当前 pane 的滚动区内容打开到 Neovim。
- 希望在 Neovim / zellij 里“复制”的内容能进入 Windows 宿主机剪贴板，方便在 WSL 之外粘贴。

## 两条“复制链路”（不要混在一起）

看起来都是“复制”，但底层机制完全不同，导致排查方向也不同。

### 1）Zellij 自己的选择复制（滚动/选择模式）

流程：

1. 进入 zellij 的滚动/选择模式。
2. 在 zellij 里选中一段文本（这是 zellij 的 selection）。
3. 触发 zellij 的“复制选中内容”动作。

这条链路走的是 zellij 的剪贴板集成：

- 如果没有设置 `copy_command`：zellij 默认会尝试用 **OSC52**（终端转义序列）把内容交给终端/宿主机剪贴板。
- 如果设置了 `copy_command`：zellij 会把选中的文本通过 stdin 管道喂给该命令来完成复制。

相关配置在 `~/.config/zellij/config.kdl`：

- `copy_command`
- `paste_command`

### 2）按 `e` 进入 EditScrollback -> Neovim 里按 `y` yank

流程：

1. 在 zellij 里按 `e`（EditScrollback）。
2. zellij 启动你配置的 `scrollback_editor`。
3. 在 Neovim 里用 `y` / `yy` / 可视模式选中 + `y` 进行 yank。

重点：进入 Neovim 之后，你按的 `y` 是 **Neovim 的 yank**，不是 zellij 的复制。

能不能进 Windows 剪贴板，取决于 Neovim 的剪贴板配置以及它能否找到“剪贴板 provider”工具。

## 为什么重装/导入后就坏了

重装 Windows / 重新装 WSL，或者把旧的 WSL 发行版导入回来之后，最常见的坏法是：

- Neovim 配了 `clipboard=unnamedplus`，所以它会尝试把 yank 写到系统剪贴板（`+` 寄存器）。
- 但 WSL 下用于桥接 Windows 剪贴板的工具（最常见就是 `win32yank.exe`）不在系统里，或者不在 `PATH`。
- 结果：yank 只留在 Neovim 寄存器里，Windows 剪贴板不变；体感就是“以前能用，现在不行”。

## 本次生效的修复做法

### 1）在 WSL 里安装并保证 `win32yank.exe` 在 PATH

安装位置：

- `/home/ifnk/.local/bin/win32yank.exe`

这个目录在当前环境的 `PATH` 里，所以 Neovim 和 zellij 都能直接调用它。

### 2）让 zellij 用 `win32yank.exe` 做 copy/paste（更稳定）

修改文件：

- `/home/ifnk/.config/zellij/config.kdl`

配置为：

```kdl
// WSL: bridge Zellij copy/paste to the Windows host clipboard (avoids OSC52 issues).
// `win32yank.exe` is the most reliable option for both copy and paste in WSL.
copy_command "win32yank.exe -i --crlf"
paste_command "win32yank.exe -o --lf"
```

为什么这样更稳：

- 不依赖 OSC52（很多终端/安全策略/多层复用器会吞或限制 OSC52）。
- 避开 PowerShell `Get-Clipboard` 常见的编码输出坑（例如 UTF-16LE 导致“粘贴像是空的/乱码”）。
- zellij 的选择复制和粘贴都更确定。

### 3）这台机器上 zellij 的 scrollback 编辑器是 nvim-lite

zellij 配置了：

- `scrollback_editor "/home/ifnk/bin/nvim-scrollback"`

这个脚本会设置：

- `NVIM_APPNAME=nvim-lite`

因此 EditScrollback 用的 Neovim 配置文件是：

- `~/.config/nvim-lite/init.lua`

当前配置里包含：

- `vim.opt.clipboard = "unnamedplus"`

含义：在 Neovim 里按 `y` 会写到 `+`（系统剪贴板）寄存器；当 `win32yank.exe` 可用时，就能真正落到 Windows 宿主机剪贴板（这就是 `e -> nvim -> y` 恢复工作的关键）。

## zellij 的 `copy_command/paste_command` 还要不要留？

如果你 **只** 用 `e -> nvim` 来复制：

- zellij 的 `copy_command/paste_command` 不是必需的（不影响 Neovim 的 yank -> Windows 剪贴板）。

但保留它仍然有价值，因为你可以：

- 不打开 Neovim，直接在 zellij 的选择模式里复制到 Windows 剪贴板。
- 用 zellij 自己的 paste 动作更稳定地从 Windows 剪贴板粘贴回来。

## 快速自检命令（WSL 里跑）

- 确认工具存在：`command -v win32yank.exe`
- 写入 Windows 剪贴板：`printf "hello" | win32yank.exe -i --crlf`
- 读取 Windows 剪贴板：`win32yank.exe -o --lf | head`

在 zellij 里：

- 用 `e -> Neovim`：在 nvim 里 `y` 一段文本，然后去 Windows 里 Ctrl+V 验证（确认 nvim 链路）。
- 用 zellij 选择模式复制：验证 `copy_command` 链路是否工作。
