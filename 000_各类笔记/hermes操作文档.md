# Hermes CLI 操作文档

> 适用版本：Hermes Agent v3.x（Nous Research 开源 AI 代理框架）
> 官方文档：https://hermes-agent.nousresearch.com/docs/
> 本文档按【启动方式 → 常用命令 → 基本/进阶命令 → 权限控制 → 会话内斜杠命令 → 网关与消息平台】组织
> 更新日期：2026-10-28

---

## 一、启动方式

### 1. 命令行启动（核心）

| 方式 | 命令 | 说明 |
|---|---|---|
| 交互式聊天（默认） | `hermes` | 不带子命令 = 直接进入交互式会话（经典 REPL） |
| Ink TUI 界面 | `hermes --tui` | 终端图形化界面（dock 面板、状态栏、小组件） |
| 强制经典 CLI | `hermes --cli` | 强制使用经典 REPL |
| 单次问答（推荐脚本用） | `hermes -z "问题"` / `hermes --oneshot "问题"` | 只打印最终回答，不进交互（适合脚本/管道） |
| chat 子命令单次问答 | `hermes chat -q "问题"` | 非交互单次查询 |
| 恢复最近会话 | `hermes --continue` / `hermes -c` | 续接当前目录最近一次会话 |
| 恢复指定会话 | `hermes --resume <会话ID>` / `hermes -r <ID>` | 按 ID 或标题恢复 |
| 隔离工作树模式 | `hermes -w` / `hermes --worktree` | 在独立 git worktree 中运行，多代理并行不冲突 |
| 预加载技能 | `hermes -s <skill>` / `--skills` | 启动时强制加载指定技能（逗号分隔可多个） |
| 指定 profile | `hermes -p <name>` / `--profile` | 使用命名配置档案（独立配置/会话/技能/记忆） |
| 跳过所有自定义注入 | `hermes --ignore-rules` | 不加载 AGENTS.md / SOUL.md / 记忆 / 技能 |
| 安全模式排障 | `hermes --safe-mode` | 禁用所有自定义（排障用） |
| 跳过危险命令审批 | `hermes --yolo` | 本次运行不弹危险命令确认（见权限控制） |

### 2. chat 子命令完整用法

```bash
hermes chat [flags]
  -q, --query TEXT       单次查询（非交互）
  --image PATH           附带本地图片
  -Q, --quiet            静默横幅/加载提示
  --checkpoints          启用文件系统检查点（配合 /rollback）
  --max-turns N          限制工具调用循环次数（防失控）
  --source TAG           会话来源标签（默认 cli）
```

### 3. 其他入口（多界面）

| 命令 | 说明 |
|---|---|
| `hermes desktop`（别名 `hermes gui`） | 原生桌面 App（Electron，跨平台） |
| `hermes dashboard` | Web 管理面板 + 内嵌聊天（`--stop` / `--status` 控制） |
| `hermes proxy` | 本地 OpenAI 兼容代理，可给 Codex CLI / Aider / Cline 等当后端 |
| `hermes acp` | ACP 服务器（VS Code / Zed / JetBrains IDE 集成） |
| `hermes setup` | 配置向导（model / tts / terminal / gateway / tools / agent 分区） |

### 4. 环境准备类启动命令

```bash
hermes setup            # 配置向导
hermes model            # 交互式选择模型/供应商
hermes doctor [--fix]   # 健康检查（依赖、配置）
hermes status [--all]   # 组件状态
hermes login / logout   # OAuth 登录 / 清除认证
hermes update           # 升级 Hermes
```

---

## 二、常用命令（日常高频）

### 1. 模型与配置

```bash
hermes model                          # 交互式切模型/供应商
hermes config show                    # 查看配置
hermes config get <KEY>               # 读单个配置项
hermes config set <KEY> <VAL>         # 改配置（唯一安全改法，勿手改 yaml）
hermes config unset <KEY>             # 删除配置项
hermes config edit                    # 打开配置文件编辑器
hermes config path                    # 配置文件路径
hermes config env-path                # .env 密钥文件路径
hermes config check                   # 配置体检
hermes config migrate                 # 配置迁移（版本升级后）
hermes fallback add|remove|list       # 模型供应商容灾链
hermes auth                           # 交互式凭据管理
hermes auth add [PROVIDER]            # 添加 OAuth / API Key 凭据
hermes auth list / status             # 查看凭据池
```

> **铁律**：设置项写 `config.yaml`，密钥只写 `.env`。改配置永远用 `hermes config set`，不要手改 yaml（一个缩进就能弄坏网关）。

### 2. 会话管理

```bash
hermes sessions list                  # 列出会话
hermes sessions browse                # 浏览并恢复会话（读 state.db）
hermes sessions rename <ID> <标题>     # 重命名
hermes sessions delete <ID>           # 删除
hermes sessions export <输出文件>      # 导出
hermes sessions prune                # 清理旧会话
hermes sessions stats                # 会话统计
```

### 3. 技能（Skills）

```bash
hermes skills list                    # 已装技能
hermes skills browse                  # 浏览技能目录
hermes skills search <关键词>          # 搜索
hermes skills inspect <ID>            # 查看技能详情
hermes skills install <ID|URL>        # 安装（Hub ID 或 SKILL.md 直链）
hermes skills config                  # 按平台启用/禁用技能
hermes skills check / update          # 检查 / 更新
hermes skills uninstall / publish     # 卸载 / 发布
hermes skills tap add <REPO>          # 添加 GitHub 仓库作为技能源
hermes bundles                        # 技能包（一个 /<name> 加载多个技能）
```

### 4. 工具（Tools）

```bash
hermes tools                          # 无参数 = 打开工具开关 curses 界面
hermes tools list                     # 列出工具集
hermes tools enable <NAME>            # 启用工具集
hermes tools disable <NAME>           # 禁用工具集
```

### 5. MCP 服务器

```bash
hermes mcp add <名称> --url <URL>      # 添加远程 MCP
hermes mcp add <名称> --command <CMD>  # 添加本地 MCP
hermes mcp list                       # 列出
hermes mcp test <名称>                 # 测试连通
hermes mcp remove <名称>               # 删除
hermes mcp catalog                    # 精选目录
hermes mcp install <名称>              # 从目录安装
hermes mcp configure <名称>            # 勾选该服务器的工具
hermes mcp serve                      # 把 Hermes 自身作为 MCP 服务器运行
```

### 6. 定时任务（Cron）与 Webhook

```bash
hermes cron list                      # 列出定时任务
hermes cron create <调度表达式>         # 创建（如 '30m'、'every 2h'、'0 9 * * *'、ISO 时间戳）
hermes cron edit <ID> / pause / resume # 编辑 / 暂停 / 恢复
hermes cron run <ID>                  # 立即手动触发一次
hermes cron remove <ID> / status      # 删除 / 状态

hermes webhook subscribe <名称>        # 订阅 webhook
hermes webhook list / test <名称>      # 列出 / 测试
hermes webhook remove <名称>
```

### 7. 凭据与密钥

```bash
hermes auth                           # 交互式凭据管理器
hermes auth add [PROVIDER]            # nous / openai-codex / qwen-oauth 等
hermes auth list                      # 凭据列表（同供应商多 Key 自动轮换）
hermes auth remove <P> <IDX>
hermes auth reset <PROVIDER>
hermes secrets bitwarden              # 接 Bitwarden 外部密钥库
hermes secrets onepassword            # 接 1Password
```

---

## 三、基本/进阶命令（完整分类）

### 1. 全局 Flags（放在 `hermes` 后、子命令前）

```
--version, -V             版本号
-z, --oneshot PROMPT      单次执行，只输出最终回答
-m MODEL                  本次运行指定模型
--provider P              本次运行指定供应商
-t, --toolsets LIST       本次运行指定工具集（逗号分隔）
--resume, -r SESSION      恢复指定会话
--continue, -c [NAME]     恢复最近/命名会话
--worktree, -w            隔离 git worktree 模式
--skills, -s SKILL        预加载技能
--profile, -p NAME        使用命名 profile
--yolo                    跳过危险命令审批
--tui / --cli             强制 TUI / 经典 REPL
--ignore-rules            跳过 AGENTS.md/SOUL.md/记忆/技能注入
--safe-mode               禁用所有自定义（排障）
--pass-session-id         把会话 ID 注入系统提示
```

### 2. Profile（多实例隔离）

```bash
hermes profile list                    # 列出
hermes profile create <名称>            # 创建（--clone / --clone-all / --clone-from 克隆）
hermes profile use <名称>               # 切换
hermes profile show / delete
hermes profile rename <A> <B>
hermes profile alias <名称>
hermes profile export / import         # 导出 / 导入
hermes profile migrate-identity A B    # 迁移已完成重命名的会话身份
```

### 3. 会话与后台系统

```bash
hermes kanban <verb>                   # 多代理协作看板
hermes project                         # 命名多文件夹工作区
hermes moa                             # Mixture-of-Agents 混合提问
hermes memory setup|status|off|reset   # 记忆后端管理
hermes hooks                           # 钩子
hermes security                        # 安全设置
hermes checkpoints                     # 文件系统检查点
hermes backup / import                 # 备份 / 导入
hermes console                         # 控制台
hermes insights / journey              # 用量分析 / 学习历程
hermes pairing                         # 设备配对
hermes plugins                         # 插件
hermes computer-use                    # 电脑操控
```

### 4. 外观与其他

```bash
hermes skin list|use|set               # 主题皮肤（hermes skin set <key> <hex> 微调单色）
hermes pets <verb>                     # 桌宠
hermes completion bash|zsh|fish        # shell 补全脚本
hermes logs [-f] [errors]              # 查看日志（-f 实时跟踪）
hermes send                            # 通过网关平台发单条消息
hermes portal                          # Nous Portal 快速登录
hermes portal-auth                     # 第三方应用用 Portal 订阅
hermes moa                             # 混合代理
hermes install / uninstall / claw migrate  # 安装/卸载/迁移
```

### 5. Gateway（网关）——见第六节

```bash
hermes gateway run|install|start|stop|restart|status|setup
```

---

## 四、权限控制与安全

### 1. 三层审批机制

**① 命令审批模式**（`approvals.mode`）：

| 模式 | 行为 |
|---|---|
| `smart`（默认） | 低危命令自动放行一次、高危命令拒绝、不确定时询问（由辅助 LLM 评估） |
| `manual` | 每次都问 |
| `off` | 完全跳过审批（= `--yolo`，不推荐） |

```bash
hermes config set approvals.mode smart    # 推荐
hermes config set approvals.mode manual   # 全手动确认
hermes config set approvals.mode off      # 关闭全部审批（危险）
```

**② 单次绕过（不改配置）：**
```bash
hermes --yolo ...                # 本次运行跳过审批
export HERMES_YOLO_MODE=1        # 环境变量方式
```

**③ 会话内切换：**
```
/yolo        # 会话内开关审批绕过
```

> 注意：YOLO / `approvals.mode: off` **不会**关闭密钥脱敏，两者独立。

### 2. "让 Hermes 重新询问"（重置已累积的"始终允许"）

两处存储需要清：
```bash
hermes config set command_allowlist '[]'          # ① shell 命令白名单
rm -f ~/.hermes/shell-hooks-allowlist.json        # ② shell hook 同意记录（若存在）

# 然后核查：
hermes config get approvals.mode                  # 应不是 off
# 并检查启动别名 / systemd 单元里没有写死 --yolo
```

> 关键点：**文件写入从不走审批提示，只有 shell 命令会弹**。不存在"每次编辑 diff 确认"这种开关。

### 3. 密钥与隐私脱敏

```bash
hermes config set security.redact_secrets true    # 工具输出密钥脱敏（默认开，保持开启）
hermes config set privacy.redact_pii true         # 网关消息 PII 脱敏（哈希用户ID、去电话号，默认关）
```

- `security.redact_secrets` **启动时快照**，改完必须开新会话才生效（防止 LLM 中途自己关掉）
- 脱敏覆盖：终端 stdout、read_file、网页内容、子代理摘要等进入上下文前全部扫描

### 4. Shell Hook 白名单

某些 shell-hook 集成首次触发时会弹交互确认，记录在 `~/.hermes/shell-hooks-allowlist.json`，需显式同意才执行。

### 5. 工具级控制（禁用网络/媒体工具）

```bash
hermes tools          # 打开 curses 界面按平台开关工具
hermes tools disable <NAME>
# 或会话内：
/tools list|enable|disable
```
禁用后需 `/reset` 新会话生效。

### 6. 凭据安全

- 密钥只放 `~/.hermes/.env`（`hermes config env-path` 查看路径），**绝不写进 config.yaml**
- 外部密钥库：`hermes secrets bitwarden` / `hermes secrets onepassword`
- 多 Key 凭据池自动轮换、耗尽自动跳过

### 7. 与其他工具的权限类比

| 概念 | Claude Code | Hermes |
|---|---|---|
| 跳过所有确认 | `--dangerously-skip-permissions` | `--yolo` / `approvals.mode: off` |
| 审批模式 | `--permission-mode` | `approvals.mode: smart/manual/off` |
| 工具白名单 | `--allowedTools` | `-t/--toolsets` + `hermes tools enable` |
| 密钥脱敏 | 无对应 | `security.redact_secrets`（默认开） |

---

## 五、会话内斜杠命令（交互时输入 `/`）

> 注册表：`hermes_cli/commands.py`；会话内 `/help` 永远最权威。
> 标注 (CLI)=仅终端，(GW)=仅消息平台。

### 1. 会话控制
```
/new (/reset) [名称]      新会话
/clear                    清屏+新会话 (CLI)
/retry                    重发上一条
/undo [N]                 回退 N 个用户轮次并重新提问
/title [名称]             命名会话
/prompt (/compose)        在 $EDITOR 中编辑下一条提示 (CLI)
/compress (/compact)      压缩上下文（'here [N]' 保留 N 轮；--preview 预览）
/stop                     终止后台进程
/rollback [N]             列出/恢复文件系统检查点
/diff [模式]               查看 git 变更（staged|all|session）
/snapshot [子命令]         配置+状态快照 (CLI)
/bg <prompt>              后台独立会话执行
/btw <问题>               侧问（不打断当前工作）
/queue (/q) <prompt>      排队下一轮执行
/steer <prompt>           下一次工具调用后注入消息
/agents (/tasks)          查看活跃代理与任务
/goal [文本|子命令]         跨轮次常驻目标（status|pause|resume|clear）
/subgoal [文本]            管理目标判定标准
/branch (/fork) [名称]     分支会话
/resume [名称]             恢复命名会话
/sessions                 浏览历史会话
/handoff <平台>            把会话移交到消息平台 (CLI)
/status                   会话/模型/token/上下文信息
/redraw                   强制重绘 UI (CLI)
```

### 2. 配置类
```
/config                   查看配置 (CLI)
/model [名称] [--global]   切模型（默认仅本会话）
/personality [名称]        设置人格
/reasoning [级别]          推理力度 none..xhigh|max|ultra
/fast [normal|fast]        优先/快速处理档
/verbose                  工具进度显示档位循环
/voice [on|off|tts]        语音模式
/yolo                     审批绕过开关
/busy [queue|steer|interrupt]  忙时消息处理策略
/indicator [样式]           TUI 忙碌指示器 (CLI)
/footer [on|off]           网关回复元数据脚注 (GW)
/skin [名称]               切换主题
/statusbar (/sb)           状态栏开关 (CLI)
/battery / /timestamps     电池指示 / 时间戳 (CLI)
/codex-runtime             Codex 运行时切换
```

### 3. 工具与技能
```
/tools [list|enable|disable]   管理工具 (CLI)
/toolsets                  列出工具集 (CLI)
/skills                    搜索/安装/管理技能 (CLI)
/bundles                   技能包列表
/learn <来源>               从目录/URL/当前聊天学出可复用技能
/memory [pending|approve|reject]  审查待写入记忆
/pet / /hatch              桌宠控制 / 生成新桌宠 (CLI)
/cron [子命令]               定时任务管理 (CLI)
/suggestions (/suggest)    审查建议的自动化
/blueprint (/bp) [名称]      从蓝图搭建自动化
/curator [子命令]            技能维护（status/run/pin/archive…）
/kanban [子命令]             多 profile 协作看板
/moa <prompt>              混合代理提问
/reload                    重载 .env (CLI)
/reload-mcp                重载 MCP 服务器
/reload-skills             重扫技能目录
/browser [connect|status]  连接实时浏览器 CDP (CLI)
/plugins                   插件列表 (CLI)
```

### 4. 网关类 (GW)
```
/approve [session|always]  批准待审危险命令
/deny [all] [理由]          拒绝
/restart                   排空后重启网关
/sethome                   当前聊天设为 home 频道
/topic [off|help]          Telegram DM topic 会话
/platform <pause|resume|list>  暂停/恢复故障平台
/commands [页码]            浏览全部命令
```

### 5. 信息类
```
/help                      命令帮助
/usage [reset]             token 用量与限速
/insights [days]           用量分析
/whoami                    命令访问级别
/profile                   当前 profile 信息
/platforms (/gateway)      平台连接状态
/journey (/learning)       学到的技能+记忆时间线
/subscription (/upgrade)   Nous 套餐信息
/topup                     Nous 余额/计费
/copy [N]                  复制回答到剪贴板 (CLI)
/paste / /image <路径>      附剪贴板图片 / 本地图片
/update                    升级 Hermes
/version (/v)              版本
/debug [nous|local]        上传调试报告
```

### 6. 退出
```
/quit (/exit) [--delete]   退出；--delete 同时删除会话历史
```

---

## 六、网关（Gateway）与消息平台

### 1. 网关命令

```bash
hermes gateway setup       # 配置向导（推荐首次用）
hermes gateway install     # 安装为系统服务
hermes gateway start       # 启动
hermes gateway stop        # 停止
hermes gateway restart     # 重启
hermes gateway status      # 状态
hermes gateway run         # 前台运行（调试用）
```

### 2. 支持的平台（20+）

Telegram、Discord、Slack、WhatsApp（Baileys + Business Cloud API）、iMessage（Photon：`hermes photon setup`）、Signal、Email、SMS、Matrix、Mattermost、Teams、LINE、SimpleX、ntfy、Google Chat、Home Assistant、钉钉（DingTalk）、飞书（Feishu）、企微（WeCom）、微信（Weixin）、API Server、Webhooks。Open WebUI 通过 API Server 适配器接入。

> 平台适配器位于 `plugins/platforms/`；文档：https://hermes-agent.nousresearch.com/docs/user-guide/messaging/

### 3. 网关使用要点

- **同一套 agent 核心**：CLI 里能用的全部工具（执行命令、读写文件、技能、记忆）在消息平台里同样可用，不只是聊天
- **会话移交**：CLI 中 `/handoff <平台>` 把当前会话无缝搬到手机上继续（`/sessions` 可见来源）
- **审批**：网关里危险命令用 `/approve`、`/deny` 处理
- **单发消息**：`hermes send` 通过指定平台发一条消息
- **日志**：`hermes logs -f` 或 `~/.hermes/logs/gateway.log`
- **Webhook 事件驱动**：`hermes webhook subscribe/list/test/remove`，payload 路由见官方文档

### 4. 相关周边

```bash
hermes dashboard            # Web 管理面板（消息渠道、MCP 目录、webhook、记忆等可视化管理）
hermes cron ...             # 定时主动发消息（配合网关投递）
hermes pairing              # 设备配对
```

---

## 七、路径速查

```
~/.hermes/config.yaml            主配置（设置，永不放密钥）
~/.hermes/.env                   密钥唯一存放处
$HERMES_HOME/skills/             已装技能
~/.hermes/skins/                 自定义主题
~/.hermes/desktop-plugins/       桌面 App 插件
~/.hermes/tui-widgets/           TUI 小组件
~/.hermes/pets/                  桌宠
~/.hermes/state.db               会话库（SQLite + FTS5）
~/.hermes/sessions/              网关路由索引 + *.jsonl 转录
~/.hermes/logs/                  网关与错误日志
~/.hermes/auth.json              OAuth token 与凭据池
~/.hermes/hermes-agent/          源码（git 安装时）
~/.hermes/profiles/<name>/       各 profile 独立同构目录
```

---

## 八、常用组合速记（TL;DR）

```bash
# 日常
hermes                          # 开聊
hermes -c                       # 续上次
hermes -z "问题"                 # 脚本单发
hermes chat -q "问题"            # 同上（chat 形式）
hermes --tui                    # TUI 界面

# 管理
hermes model                    # 换模型
hermes config set K V           # 改配置（唯一正确姿势）
hermes doctor                   # 体检
hermes update                   # 升级

# 权限
hermes --yolo ...               # 单次跳过审批
hermes config set approvals.mode smart|manual|off
hermes config set command_allowlist '[]'   # 重置"始终允许"

# 网关
hermes gateway setup && hermes gateway install   # 上线消息平台

# 会话内
/status  /compress  /model  /yolo  /skills  /help  /quit
```

---

*信息来源：Hermes Agent 官方技能文档（v3.2.0）+ 官方 docs。斜杠命令以会话内 `/help` 为准，CLI 子命令以 `hermes --help` 为准（功能更新频繁）。* 
