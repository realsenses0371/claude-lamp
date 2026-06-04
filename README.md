# Claude Lamp — WS2812 环形灯带状态指示器

把桌面台灯变成 Claude Code 的物理状态指示器：工作时彗星追逐动画，空闲时暖橙色常亮，需要你输入时红色闪烁。

## 效果演示

| 状态 | 灯带效果 | 触发时机 |
|---|---|---|
| **工作中** | 蓝白色彗星追逐动画 | 提交 Prompt、使用工具（Read、Write、Bash 等） |
| **空闲** | 暖橙色常亮 (255, 180, 50) | Claude 回复完毕、会话启动 |
| **等待输入** | 红色闪烁 (200, 0, 255) | 权限请求、Plan 审批、询问问题、通知 |
| **关闭** | 全部熄灭 | 会话结束 |

## 硬件清单 (BOM)

| 元件 | 规格 | 数量 |
|---|---|---|
| LED 环形灯带 | WS2812B，16 颗灯珠 | 1 |
| 主控板 | Arduino Nano（ATmega328P，CH340 串口芯片） | 1 |
| USB 数据线 | Type-C（或 Mini-USB，取决于 Nano 型号） | 1 |
| 杜邦线 | 母对母，需 3 根 | 3 |

**总成本：约 30–60 元**

购买渠道：淘宝 / 拼多多搜索「WS2812 环形灯带 16灯」「Arduino Nano CH340」即可。

## 接线

```
WS2812 环形灯带          Arduino Nano
┌─────────────┐         ┌──────────┐
│ 5V    ──────────────── 5V        │
│ GND   ──────────────── GND       │
│ DIN   ──────────────── D11       │
└─────────────┘         └──────────┘
```

- **5V** → Arduino **5V** 引脚（16 颗灯珠中等亮度下电流 <1A，Arduino 板载稳压足够）
- **GND** → Arduino **GND** 引脚
- **DIN**（数据输入）→ Arduino **D11**（可在固件中修改）

> **注意：** 不要接到 Arduino 的 3.3V 引脚 — WS2812 需要 5V 逻辑电平。如果使用超过 16 颗灯珠的灯带，请外接 5V 独立电源，只将数据线和共地接到 Arduino。

## 快速开始

### 0. 准备工作

- Python 3.8+
- Arduino IDE（[下载](https://www.arduino.cc/en/software)）
- [pyserial](https://pypi.org/project/pyserial/)：`pip install pyserial`

### 1. 烧录 Arduino

1. 打开 **Arduino IDE**
2. 安装 **FastLED** 库：`工具 → 管理库 → 搜索 "FastLED" → 安装`
3. 打开 `arduino/claude_lamp/claude_lamp.ino`
4. 配置开发板：**工具 → 开发板** → "Arduino Nano"，**处理器** → "ATmega328P"，**端口** → 选择 CH340 对应的 COM 口
5. 点击 **上传**
6. 打开串口监视器（波特率 115200）— 应看到 `READY`

### 2. 测试连接

```sh
python test_serial.py
```

灯带应依次展示：彗星追逐 → 橙色常亮 → 红色闪烁 → 熄灭。

脚本会自动检测 CH340 串口。如果自动检测失败，手动指定端口：

```sh
# Windows (CMD)
set CLAUDE_LAMP_PORT=COM3

# Windows (PowerShell)
$env:CLAUDE_LAMP_PORT = "COM3"

# macOS / Linux
export CLAUDE_LAMP_PORT=/dev/ttyUSB0
```

执行以下命令可查看当前可用串口：

```sh
python -c "import serial.tools.list_ports; [print(p.device, p.description) for p in serial.tools.list_ports.comports()]"
```

### 3. 配置 Claude Code Hooks

#### 方式一：项目级（仅当前项目生效）

将 hook 配置写入 **项目目录下** 的 `.claude/settings.json`。切换项目后灯带不再响应。

**Windows** — 使用 `claude_hooks/settings.windows.json` 作为参考：
1. 运行 `build_exe.bat` 编译 exe（需要先 `pip install pyinstaller`）
2. 将 hook 配置复制到 `<项目>/.claude/settings.json`
3. 修改 `command` 路径，指向 `claude_lamp.exe` 的实际位置

**macOS / Linux** — 使用 `claude_hooks/settings.json` 作为参考：
1. 将 hook 配置复制到 `<项目>/.claude/settings.json`
2. 将 `$CLAUDE_PROJECT_DIR/claude_hooks/` 替换为实际的 `claude_hooks/` 路径

#### 方式二：全局（所有项目生效）⭐ 推荐

将 hook 配置写入 **用户级** settings.json，无论打开哪个项目灯带都会响应。

**Windows** — `%USERPROFILE%\.claude\settings.json`
**macOS / Linux** — `~/.claude/settings.json`

配置要点：
- `command` 路径必须用 **绝对路径**，例如 `"D:/ai code/环形LED2812灯带/claude-lamp/claude_hooks/claude_lamp.exe"`
- `CLAUDE_LAMP_PORT` 也写在全局 env 中，确保自动检测失败时有兜底
- 因为路径是写死的，**灯带项目文件夹不要移动或删除**

合并时注意：如果全局 settings.json 已有其他配置（如 API endpoint、权限等），只追加 `env.CLAUDE_LAMP_PORT` 和 `hooks` 字段，不要覆盖已有内容。

**所有平台：** 若自动检测串口失败，可在 settings.json 中显式指定端口：
```json
"env": {
  "CLAUDE_LAMP_PORT": "COM3"
}
```

### 4. 重启 Claude Code

重启 Claude Code 即可。首次 hook 事件触发时，会自动连接 Arduino。

### 5. 更换 COM 口

Arduino 插到不同 USB 口时端口号会变化。修改 settings.json 中 `env.CLAUDE_LAMP_PORT` 即可：

```json
"env": {
  "CLAUDE_LAMP_PORT": "COM4"
}
```

删掉该字段则恢复自动检测（优先匹配 CH340 芯片）。

## 工作原理

```
Claude Code hook 事件
  → settings.json 触发命令：claude_lamp.exe working
    → claude_lamp.py 打开 USB 串口，发送 "WORKING\n"，关闭串口
      → Arduino 解析命令，更新 LED 动画
```

**claude_lamp.py** 是一个跨平台的 Python 脚本，负责：
1. 自动检测 CH340/Arduino 串口（或使用 `CLAUDE_LAMP_PORT` 环境变量）
2. 打开串口，等待 Arduino 发送 `READY` 握手信号
3. 发送对应命令（`WORKING` / `IDLE` / `INPUT` / `OFF`）
4. 关闭串口（无需维持常连接）

每次 hook 调用耗时约 1–1.5 秒（Arduino 在串口打开时会复位，之后立即响应）。对于状态指示灯来说这个速度完全够用。

**Windows** 上，`claude_lamp.py` 通过 PyInstaller 编译为单个 `.exe` 文件，hook 调用时无需 Python 运行环境。

**macOS / Linux** 上，hook 调用 `claude_lamp_hook.sh`，后者启动 `claude_lamp_daemon.py` — 一个维持串口常连接的守护进程，状态切换延迟 <200ms。也可以直接用 `claude_lamp.py`，更简单。

## 项目结构

```
claude-lamp/
├── arduino/
│   └── claude_lamp/
│       └── claude_lamp.ino          # Arduino 固件（FastLED + WS2812）
├── claude_hooks/
│   ├── claude_lamp.py               # 主控制器（跨平台，直接串口通信）
│   ├── claude_lamp.exe              # Windows 可执行文件（build_exe.bat 生成）
│   ├── claude_lamp_hook.sh          # macOS/Linux shell hook（启动守护进程）
│   ├── claude_lamp_daemon.py        # macOS/Linux 守护进程（低延迟常连接）
│   ├── settings.json                # Hook 配置模板（macOS/Linux）
│   └── settings.windows.json        # Hook 配置模板（Windows）
├── build_exe.bat                    # PyInstaller 打包脚本（Windows）
├── check_status.bat                 # 诊断工具：查看守护进程状态 + 串口列表
├── check_port.ps1                   # 诊断工具：PowerShell COM 口检查
├── test_serial.py                   # 独立测试脚本：循环展示所有灯效
├── claude_lamp.spec                 # PyInstaller 配置文件
├── LICENSE                          # MIT
└── README.md
```

## 串口协议

Arduino 在 **115200** 波特率下接收换行分隔的命令：

| 命令 | 灯带效果 |
|---|---|
| `WORKING` | 彗星追逐动画：蓝白色头部 + 3 颗渐暗拖尾，每步 60ms |
| `IDLE` | 暖橙色常亮（16 颗全亮） |
| `INPUT` | 红色闪烁（16 颗全亮） |
| `OFF` | 全部熄灭 |

启动时 Arduino 发送 `READY` 作为握手信号。

## 自定义

**修改灯珠数量：** 编辑 `claude_lamp.ino` 中的 `NUM_LEDS`（第 17 行）。

**修改数据引脚：** 编辑 `claude_lamp.ino` 中的 `DATA_PIN`（第 16 行）。

**修改动画速度：** 编辑 `claude_lamp.ino` 中的 `COMET_INTERVAL`（第 30 行），数值越小追逐越快。

**修改颜色：** 编辑 `update_*()` 函数中的 `CRGB(...)` 值：
- `update_working()` — 彗星头部和拖尾颜色
- `update_idle()` — 空闲状态颜色
- `update_input()` — 等待输入状态颜色

**修改亮度：** 编辑 `setup()` 中的 `FastLED.setBrightness(120)`（第 45 行），范围 0–255。

## 常见问题

### 灯带不亮

1. 检查 Arduino 是否被识别：
   ```sh
   python -c "import serial.tools.list_ports; [print(p.device, p.description) for p in serial.tools.list_ports.comports()]"
   ```
2. 手动运行 `python test_serial.py`，排除 hook 的问题
3. 查看 hook 日志：
   - Windows：`type %TEMP%\claude_lamp.log`
   - macOS / Linux：`cat /tmp/claude_lamp_daemon.log`
4. 检查接线：5V→5V，GND→GND，DIN→D11

### 串口未能自动检测

手动指定端口：
```sh
# Windows (CMD)
set CLAUDE_LAMP_PORT=COM3

# Windows (PowerShell)
$env:CLAUDE_LAMP_PORT = "COM3"

# macOS / Linux
export CLAUDE_LAMP_PORT=/dev/ttyUSB0
```

或在 `.claude/settings.json` 中添加 `"env": {"CLAUDE_LAMP_PORT": "COM3"}`。

### Arduino 无响应

1. 打开 Arduino IDE 串口监视器（115200 波特率）
2. 手动发送 `IDLE` — 如果灯带亮了，说明 Arduino 正常，问题在 hook 链路
3. 确认固件已烧录：按一下 Nano 上的 Reset 按钮，串口监视器应显示 `READY`

### 端口被占用 / 拒绝访问

有其他程序占用了 COM 口（如 Arduino IDE 串口监视器、另一个 Claude Code 会话等）。关闭后重试。

### Windows：找不到 exe

运行 `build_exe.bat` 编译生成 `claude_lamp.exe`。需要先 `pip install pyinstaller`。

### macOS / Linux：守护进程方式

如果使用守护进程（常连接）：
```sh
# 查看守护进程状态
cat /tmp/claude_lamp_daemon.log

# 终止卡住的守护进程
kill "$(cat /tmp/claude_lamp_daemon.pid)"
rm -f /tmp/claude_lamp_daemon.pid /tmp/claude_lamp_state
```

## 许可证

MIT
