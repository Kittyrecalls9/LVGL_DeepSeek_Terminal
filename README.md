# 嵌入式智能终端应用（基于 LVGL & DeepSeek AI）

## 项目概览

本项目是一个运行在 **RK356 开发板**上的嵌入式智能终端应用，基于 **LVGL** 图形框架开发。应用集成了用户登录/注册系统、AI 智能问答（DeepSeek）、以及弹球小游戏等功能，UI 界面通过 **SquareLine Studio** 设计生成，在嵌入式 Linux 环境下使用 `fbdev` 帧缓冲驱动显示和 `evdev` 输入驱动进行触控交互。

## 技术栈

| 类别 | 技术 |
| :--- | :--- |
| GUI 框架 | LVGL v8.3.11 |
| UI 设计工具 | SquareLine Studio v1.5.4 |
| 编程语言 | C |
| 交叉编译器 | aarch64-linux-gcc |
| 目标平台 | 嵌入式 Linux（RK356，1024×600 分辨率） |
| 显示驱动 | fbdev（帧缓冲） |
| 输入驱动 | evdev（触摸/指针） |
| 网络通信 | TCP Socket + HTTP 协议 |
| AI 模型 | DeepSeek R1 1.5B（通过 Ollama API） |
| JSON 解析 | cJSON 库 |
| 字体渲染 | FreeType |

## 界面流程

```
启动 → Screen3(加载动画) → Screen1(登录)
                                  │
                    ┌─────────────┤
                    │ 登录成功     │ 点击注册
                    ▼             ▼
              Screen6(主菜单)  Screen4(注册)
               │    │    │
     ┌─────────┘    │    └─────────┐
     ▼              ▼              ▼
Screen2(AI聊天) Screen5(弹球游戏) Screen1(返回登录)
```

## 文件结构

```
项目根目录/
├── main.c                  # 主入口：LVGL 初始化、驱动注册、主循环
├── deepseektest.c          # DeepSeek AI 客户端：Socket 通信与 JSON 解析
├── deepseektest.h          # AI 客户端头文件
├── mouse_cursor_icon.c     # 鼠标光标图标资源
├── Makefile                # 构建脚本（aarch64-linux-gcc）
├── lv_conf.h               # LVGL 配置文件
├── lv_drv_conf.h           # LVGL 驱动配置文件
├── usrCode/                # 用户代码（SquareLine Studio 生成）
│   ├── ui.c                # UI 初始化入口
│   ├── ui.h                # UI 总头文件
│   ├── ui_events.c         # 事件处理
│   ├── ui_helpers.c        # UI 辅助函数
│   ├── screens/            # 各屏幕实现
│   │   ├── ui_Screen1.c/h  # 登录界面
│   │   ├── ui_Screen2.c/h  # AI 聊天界面
│   │   ├── ui_Screen3.c/h  # 加载动画界面
│   │   ├── ui_Screen4.c/h  # 注册界面
│   │   ├── ui_Screen5.c/h  # 弹球小游戏界面
│   │   └── ui_Screen6.c/h  # 主菜单界面
│   ├── images/             # 图片资源（PNG 转 C 数组）
│   └── fonts/              # 字体资源（中文支持）
├── cJSON/                  # cJSON 库
├── lvgl/                   # LVGL 源码
├── lv_drivers/             # LVGL 驱动源码
└── freetype/               # FreeType 字体渲染库
```

## 各屏幕功能说明

### Screen1 — 登录界面
- 用户名/密码输入框，支持虚拟键盘输入
- 密码框自动隐藏显示
- 登录验证：硬编码账号密码（可修改 `CORRECT_USERNAME` / `CORRECT_PASSWORD`）
- 登录成功跳转主菜单，失败显示 0.5 秒错误提示
- 提供注册入口

### Screen2 — AI 聊天界面
- 上方显示 AI 回复区域，下方为问题输入区域
- 点击输入框弹出虚拟键盘
- 点击"发送"按钮调用 DeepSeek API，显示"正在思考中"等待响应
- 支持返回主菜单
- 集成 `deepseektest.c` 实现网络请求与 JSON 解析

### Screen3 — 加载动画界面
- 启动时显示 GIF 动画和"正在努力加载中..."提示
- 包含进度条，7 秒加载完成后自动跳转至登录界面

### Screen4 — 注册界面
- 包含用户账号、用户密码、确认密码三个输入框
- 支持虚拟键盘输入，密码框隐藏显示
- 点击"确认注册"返回登录界面

### Screen5 — 弹球小游戏
- 白色游戏窗口内，红色小球从顶部下落
- 蓝色挡板支持触摸拖拽控制
- 小球碰到挡板反弹，碰左右边界反弹
- 小球掉出底部则游戏结束，显示"游戏结束!"提示
- 提供"开始"和"退出"按钮

### Screen6 — 主菜单界面
- 三个功能入口：DeepSeek AI 聊天、弹球小游戏、返回登录界面
- 顶部标题栏显示"主界面"

## AI 聊天实现细节

`deepseektest.c` 实现了完整的 AI 对话流程：

1. **Socket 连接**：建立到 Ollama 服务器的 TCP 连接
2. **HTTP 请求构造**：发送 POST 请求至 `/api/generate`，使用 `deepseek-r1:1.5b` 模型，关闭流式响应
3. **数据接收**：分块接收响应，通过括号匹配判断数据完整性
4. **JSON 解析**：使用 cJSON 提取 `response` 字段
5. **文本处理**：清理 `<think\>` 标签和 Unicode 转义字符，转换为 UTF-8 中文显示

服务器配置（在 `deepseektest.c` 中修改）：
```c
#define PORT 11434
#define SERVER_IP "192.168.101.73"
```

## 构建与部署

### 开发环境

1. **WSL**：在 Windows 下提供 Linux 编译环境
2. **VSCode**：代码编辑
3. **交叉编译工具链**：`aarch64-linux-gcc`
4. **Ollama 服务器**：提供 DeepSeek API 接口

### 依赖项

- LVGL v8.3.11 及其驱动库
- cJSON 库
- FreeType 字体渲染库
- 标准 C 库（stdio, stdlib, string, unistd, sys/socket, arpa/inet 等）

### 编译

```bash
make
```

编译产物为 `demo` 可执行文件。

### 清理

```bash
make clean
```

### 部署到开发板

通过 WiFi 使用 scp 传输：

```bash
make send
# 等同于：scp demo root@192.168.1.3:/Even
```

或手动指定目标地址：

```bash
scp demo root@<开发板IP>:<目标路径>
```

### 运行

在开发板上执行：

```bash
chmod 777 demo
./demo
```

## 注意事项

- AI 聊天功能需要开发板与 Ollama 服务器处于同一局域网，且服务器已启动并运行 `deepseek-r1:1.5b` 模型
- 登录验证当前为硬编码方式（`ui_Screen1.c` 中的 `CORRECT_USERNAME` 和 `CORRECT_PASSWORD`），生产环境需替换为安全认证方案
- 弹球游戏当前运行速度较慢，可通过调整 `FRAMES_PER_MOVE` 和定时器间隔来改变游戏速度
- 加载界面的 GIF 文件需放置在开发板的文件系统路径 `S:/1.gif`
