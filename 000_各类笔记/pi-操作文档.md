# Pi 操作手册（v1.12.0）

> Pi（原 `badlogic/pi-mono`，现 `earendil-works/pi`）是 Mario Zechner 发起的极简、可扩展开源编码 Agent，MIT 协议，TypeScript 编写。内核只保留 `read`、`write`、`edit`、`bash` 四个工具；Plan Mode、子代理、审批、MCP 等都通过扩展接入。
> 官方文档：https://pi.dev/docs/latest ｜ 仓库：https://github.com/earendil-works/pi

---

## 1. 安装（Windows）

### 方式 A：官方安装脚本（推荐长期用）

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

### 方式 B：npm 全局安装（需要 Node.js ≥ 22.19）

```powershell
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

用本地下载的离线包安装（本次已下载到 `F:\dev\dev_package\pi-coding-agent-1.12.0.tgz`）：

```powershell
npm install -g --ignore-scripts "F:\dev\dev_package\pi-coding-agent-1.12.0.tgz"
```

### 验证

```powershell
pi --version
```

本机环境：Node v22.23.4、npm 10.9.9，满足要求。Git Bash 已装在 `F:\dev\dev_install\Git`，Pi 的 `bash` 工具可直接用。

> 卸载：`npm uninstall -g @earendil-works/pi-coding-agent`，或重跑官方脚本选 Uninstall Pi。配置、凭据、会话都在 `~/.pi/agent`，卸载不会删除。

---

## 2. 首次启动与登录

```powershell
cd 你的项目目录
pi
```

进入后先登录模型（订阅账号或 API Key 二选一）：

```text
/login          # 选择 provider，按提示输入 API Key 或走浏览器登录
/model          # 选具体模型（Ctrl+L 也可打开）
```

- 支持的 provider 包括 Anthropic、OpenAI、Google、OpenRouter、GitHub Copilot、DeepSeek 等，也支持任意 OpenAI/Anthropic 兼容端点。
- 终端外也可直接登录：`pi auth login <provider>`（`--api-key` 存 Key，`--no-browser` 换设备码）。
- 退出：`Ctrl+C` 两次或 `/exit`（会话自动保存）。

---

## 3. 交互界面速览

| 操作 | 作用 |
|---|---|
| 输入文字 + `Enter` | 发送任务 |
| `Shift+Enter` | 提示词内换行 |
| `Ctrl+G` | 用外部编辑器写长提示词 |
| `@` | 搜索并插入文件/目录路径 |
| `Tab` | 补全路径 |
| 粘贴 / 拖入图片 | 把图片作为输入 |
| `Ctrl+O` | 展开 / 收起工具调用输出 |
| `Ctrl+T` | 显示 / 隐藏思考过程 |
| `Ctrl+L` | 打开模型选择器 |
| `Shift+Tab` | 切换推理强度（thinking level） |
| `!命令` | 跑终端命令并把输出带进上下文 |
| `!!命令` | 跑终端命令但不把输出给模型 |
| `Ctrl+X` / `/copy` | 复制最后一条回答 |

### 运行中改方向

| 目的 | 操作 |
|---|---|
| 调整当前任务（下一轮生效） | 直接输入 + `Enter` |
| 追加任务（当前任务完成后执行） | 输入 + `Alt+Enter` |
| 把排队消息退回编辑器 | `Alt+Up` |
| 中止当前任务 | `Esc` |

> Windows Terminal 会占用部分 `Alt` 快捷键，必要时在终端设置里解除绑定。

---

## 4. 常用斜杠命令（输入 `/` 可搜索）

| 命令 | 作用 |
|---|---|
| `/login` `/logout` | 登录 / 退出 provider |
| `/model` | 切换模型 |
| `/thinking` | 切换推理强度：off / minimal / low / medium / high / xhigh / max |
| `/settings` | 常用偏好设置（含 TUI 模式等） |
| `/new` | 新会话 |
| `/resume` | 恢复其它已保存会话 |
| `/name` | 给当前会话命名 |
| `/session` | 查看会话文件、ID、消息数、token、花费 |
| `/tree` `/fork` `/clone` | 在会话树上分支探索，不丢原有路线 |
| `/compact` | 压缩上下文历史，省 token |
| `/export` | 导出会话为 HTML / JSONL |
| `/share` | 上传会话生成查看链接（注意脱敏） |
| `/reload` | 手动改配置/资源后热加载 |
| `/debug` | 输出渲染与消息调试日志（`~/.pi/agent/pi-debug.log`） |
| `/hotkeys` | 查看当前生效快捷键 |

---

## 5. 会话管理

会话默认自动保存，按工作目录分组。

```sh
pi --continue            # 回到本目录最近一次会话（-c）
pi --resume              # 打开会话选择器（-r）
pi --session <路径|ID>   # 按文件或 ID 恢复
pi --fork <路径|ID>      # 把某个会话分叉到当前目录
pi --no-session          # 不保存，会话仅在内存中
pi -n "会话名"           # 启动时命名
```

---

## 6. 模型与推理强度（CLI 参数）

```sh
pi --model sonnet:high              # 指定模型 + 推理强度
pi --model anthropic/claude-opus    # 用 provider/id 消除歧义
pi --thinking medium                # off|minimal|low|medium|high|xhigh|max
pi --list-models                    # 列出可用模型，支持模糊搜索
pi --provider openai                # 限定 provider（需配合 --model）
pi --api-key sk-xxx                 # 一次性 Key，不落盘（需配合 --model）
pi --models "sonnet,gpt-5"          # 限定可切换的模型范围
```

---

## 7. 非交互与自动化

```sh
pi -p "总结这个仓库"                        # 单次执行，最终回答打到 stdout
git diff | pi -p "评审这个改动"             # 管道输入作为上下文
pi -p "@src/app.ts 解释这段代码"            # @文件 直接带进首个提示
pi --mode json "检查这个项目" > events.jsonl # JSONL 事件流（集成/分析用）
pi --mode rpc                               # JSONL RPC 双向控制（IDE/编排器）
pi --export session.jsonl out.html          # 导出会话为 HTML
```

- `-p` / `--print`：跑完即退出，只输出最终文本。
- `--mode json`：输出结构化事件流，stdout 只放协议记录。
- `--mode rpc`：外部程序通过 stdin/stdout 驱动 Pi，不接受 `@file` 参数。

---

## 8. 工具集控制

默认启用 `read`、`write`、`edit`、`bash`。另有内置工具：`grep`、`find`、`ls`、`powershell`（仅原生 Windows），以及默认关闭的扩展工具 `codemode`、`tool_search`。

```sh
pi --tools read,grep,find,ls          # 只允许这几个工具（白名单）
pi --tools +codemode                  # 在默认基础上加 codemode
pi --exclude-tools 'mcp__*'           # 排除指定工具（支持通配）
pi --no-tools                         # 全部禁用
pi --no-builtin-tools                 # 禁用内置，仅保留扩展工具
```

在原生 Windows 上改用 PowerShell 执行命令（替换 `bash` 工具）：

```json
// ~/.pi/agent/settings.json
{ "defaultTools": ["read", "powershell", "edit", "write"] }
```

或显式指定 shell：

```json
{ "shellPath": "C:\\Program Files\\Git\\bin\\bash.exe" }
```

---

## 9. 扩展、技能、包（Pi Packages）

```sh
pi install npm:@scope/pi-tools         # 安装 npm 上的扩展包
pi install git:github.com/user/repo    # 安装 git 仓库包
pi list                                # 列出已装包
pi remove <source>                     # 移除（pi uninstall 同义）
pi config                              # 选择各包资源是否加载
pi install --local <source>            # 装到项目级 .pi/ 而不是全局
pi -e ./review.ts                      # 临时加载一个扩展文件
pi --extension builtin:mcp             # 加载内置 MCP 扩展
```

热更新与自更新：

```sh
pi update                # 更新 Pi 本体
pi update --extensions   # 更新所有已装包
pi update --models       # 刷新模型目录
pi update --all          # 全部更新
pi update --force        # 强制重装本体
```

---

## 10. 配置目录

### 用户级：`~/.pi/agent/`（Windows 即 `C:\Users\<你>\.pi\agent\`）

| 文件 / 目录 | 用途 |
|---|---|
| `settings.json` | 全局设置：默认模型、默认工具、主题、资源路径、已装包声明等 |
| `models.json` | 自定义兼容端点、模型列表与覆盖 |
| `auth.json` | 登录凭据与 API Key（自动管理） |
| `mcp.json` | 全局 MCP 服务器 |
| `AGENTS.md` | 所有项目通用的长期指令（`AGENTS.override.md` 优先） |
| `SYSTEM.md` / `APPEND_SYSTEM.md` | 整体替换 / 追加系统提示词 |
| `extensions/` `skills/` `prompts/` `themes/` | 用户级扩展、技能、提示词模板、主题 |
| `keybindings.json` | 自定义快捷键 |

### 项目级：`<项目>/.pi/`（需信任项目后生效）

`settings.json`、`mcp.json`、`SYSTEM.md`、`APPEND_SYSTEM.md`、`extensions/`、`skills/`、`prompts/`、`themes/`；项目里还可放 `AGENTS.md` 作为项目说明。改完设置执行 `/reload`。

### 指定其它配置目录

```sh
pi --agent-dir D:\my-pi          # 或设置环境变量 PI_CODING_AGENT_DIR
pi --offline                     # 禁用自动联网（模型目录刷新等）
```

---

## 11. MCP

```sh
pi mcp add github -- npx -y @modelcontextprotocol/server-github   # 加 stdio 服务
pi mcp add stripe --url https://mcp.stripe.com                     # 加 HTTP 服务
pi mcp list                                  # 连接所有启用的服务并列出工具
pi mcp login <server>                        # OAuth 登录
pi mcp remove <server>
```

- 全局写 `~/.pi/agent/mcp.json`，加 `--local` 写当前项目 `.pi/mcp.json`。
- MCP 工具默认以 `mcp__<server>__<tool>` 命名，默认不直接暴露给模型，可按 `--exposure` 配置可见性。

---

## 12. 安全与沙箱（重要）

- **Pi 没有内置权限确认弹窗。** 工具调用直接以当前用户权限执行，`bash` 不会先问你。
- 建议：
  - 在独立 Git 分支 / 干净工作区里用，改坏了能回滚；
  - 不可信仓库或无人值守任务：放进 Docker 容器、开发容器或独立 micro-VM 再跑。官方文档 `packages/coding-agent/docs/containerization.md` 给了三种做法（Gondolin 扩展、纯 Docker、OpenShell）；
  - 首次进入陌生目录，Pi 会询问是否信任项目本地配置（trust），受信后才加载 `.pi/` 里的内容；`--approve` 信任，`--no-approve` 忽略；
  - `/share`、`/export` 前检查会话内容，可能含代码、密钥和命令输出。

---

## 13. Windows 使用注意

- **终端**：推荐 Windows Terminal（自带新版 conhost）；VS Code、Tabby、WezTerm nightly 也可用。旧版 conhost（传统 cmd / Git Bash mintty）有已知渲染问题：从全屏切常规模式可能崩、提示符出现 `;0;rgb:` 类乱码等。
- **Bash 来源顺序**：`settings.json` 的 `shellPath` → `%ProgramFiles%\Git\bin\bash.exe` → `%ProgramFiles(x86)%\Git\bin\bash.exe` → PATH 里 `git.exe` 同级 Git Bash（Git ≥ 2.47）→ PATH 里 `bash.exe`。
- 验证 bash 可用：在 Pi 里输入 `!printf 'Bash is working\n'`。
- 需要 WSL 时可整体在 WSL 里装 Pi，走 Linux 环境。

---

## 14. 常用工作流速查

```sh
# 修 Bug：直接把现象说清楚
cd D:\my-project && pi
> 登录接口偶发 500，@src/auth/login.ts 里先查根因，修好后跑相关测试

# 代码评审：diff 管道 + 只读工具
git diff | pi -p "评审这个改动，按严重程度列出问题"

# 批量任务：单次执行 + JSON 输出接脚本
pi --mode json -p "统计仓库里 TODO 注释" > todos.jsonl

# 恢复上次工作
pi --continue
```

---

## 15. 排错

| 现象 | 处理 |
|---|---|
| `pi` 不是内部或外部命令 | 确认 npm 全局目录（`npm prefix -g`）已加入 PATH，或重开终端 |
| 模型不可用 / 没有模型 | `pi --list-models` 检查；`/login` 重新登录；`pi update --models` 刷新目录 |
| 终端显示错乱 | 换 Windows Terminal；或 `pi --tui-mode regular` 启动 |
| 会话状态异常 | 会话里输入 `/debug`，查看 `~/.pi/agent/pi-debug.log` |
| 版本过旧 | `pi update` |

---

*本文档依据官方 README、quickstart、usage、cli、configuration、windows 文档整理，对应 Pi v1.12.0（2026-12-26）。*
