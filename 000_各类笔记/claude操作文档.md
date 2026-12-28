# Claude Code CLI 操作文档

> 适用版本：Claude Code v2.x（Anthropic 官方 AI 编码代理 CLI）
> 官方文档：https://code.claude.com/docs/en/cli-reference
> 本文档按【启动方式 → 常用命令 → 基本/进阶命令 → 权限控制 → 会话内斜杠命令 → 配置与扩展 → 与 Hermes 对照】组织
> 更新日期：2026-10-28
> 参照：《hermes操作文档.md》同结构编写

---

## 一、启动方式

### 1. 安装与认证（前置）

```bash
npm install -g @anthropic-ai/claude-code    # 安装（需 Node.js）
claude                                       # 首次运行触发登录
claude auth login --console                  # API Key 计费登录
claude auth login --sso                      # 企业 SSO 登录
claude auth status                            # 登录状态（JSON；--text 人类可读）
claude doctor                                 # 安装与自动更新健康检查
claude --version                              # 版本（需 v2.x+）
claude update / claude upgrade               # 升级
```

认证三选一：浏览器 OAuth（Pro/Max 订阅）、`ANTHROPIC_API_KEY` 环境变量、企业 SSO。

### 2. 命令行启动（核心）

| 方式 | 命令 | 说明 |
|---|---|---|
| 交互式 REPL（默认） | `claude` | 进入全功能终端交互界面 |
| 带初始提示启动 | `claude "问题"` | REPL 启动并先发送一条消息 |
| **Print 模式（单次执行）** | `claude -p "任务"` | 非交互一次性执行，完成即退出（脚本/CI 首选） |
| 管道输入 | `cat file \| claude -p "分析"` | stdin 内容作为上下文 |
| 续接最近会话 | `claude -c` | 恢复**当前目录**最近一次对话 |
| 恢复指定会话 | `claude -r <id或名称>` | 不带 ID 时弹交互选择器 |
| 隔离 worktree | `claude -w [名称]` | 在 `.claude/worktrees/<名称>` 独立 git 工作树运行 |
| worktree + tmux | `claude -w 名称 --tmux` | 同时创建 tmux 会话（`--tmux=classic` 传统模式） |
| 指定会话 UUID | `claude --session-id <uuid>` | 使用特定 UUID 会话 |
| IDE 连接 | `claude --ide` | 自动连接已打开的 IDE |
| 浏览器测试 | `claude --chrome` / `--no-chrome` | Chrome 集成开关 |
| CI 裸模式 | `claude --bare -p "任务"` | 跳过 hooks/插件/MCP 发现/CLAUDE.md/OAuth（最快启动，需 API Key） |
| 从 PR 恢复 | `claude --from-pr <编号>` | 恢复关联某 GitHub PR 的会话 |

### 3. 一次性执行的深度用法（Print 模式）

```bash
# 结构化 JSON 输出（含 session_id、成本、轮数）
claude -p "分析 auth.py 安全问题" --output-format json --max-turns 5

# 流式 JSON（逐 token）
claude -p "写摘要" --output-format stream-json --verbose --include-partial-messages

# 结构化抽取（JSON Schema 校验）
claude -p "列出 src/ 所有函数" --output-format json --json-schema '<schema>' --max-turns 5

# 会话续接
claude -p "继续加连接池" --resume <session_id> --max-turns 5
claude -p "上次做了什么？" --continue --max-turns 1
claude -p "换种方案" --resume <id> --fork-session --max-turns 10   # 分叉新会话

# 限制轮数与预算（防失控）
claude -p "任务" --max-turns 10 --max-budget-usd 1

# 过载降级模型
claude -p "任务" --fallback-model haiku --max-turns 5
```

---

## 二、常用命令（日常高频）

### 1. 会话类

```bash
claude                      # 交互式会话
claude -p "任务"             # 单次执行（最常用）
claude -c                   # 续接当前目录最近会话
claude -r <id>              # 恢复指定会话
claude --resume <id> --fork-session   # 分叉恢复
```

### 2. 认证与维护

```bash
claude auth status          # 登录状态
claude auth login           # 登录（--console / --sso）
claude doctor               # 健康检查
claude update               # 升级
claude --version            # 版本
```

### 3. MCP 服务器

```bash
claude mcp add <name> -- <cmd>       # 添加（如 -- npx @modelcontextprotocol/server-github）
claude mcp add -s user github -- npx ...   # 作用域：user 全局 / local 本项目个人 / project 团队共享
claude mcp list                       # 列出
claude mcp remove <name>              # 删除
# 会话内还有 /mcp 交互式管理界面
```

### 4. 子代理与插件

```bash
claude agents               # 列出已配置子代理
claude plugin / claude plugins   # 插件管理
claude auto-mode            # 自动模式分类器配置查看
```

### 5. 其他独立命令

```bash
claude remote-control       # 启动服务器，从 claude.ai / 手机 App 远程控制
claude install [target]     # 安装原生构建（stable / latest / 指定版本）
claude setup-token          # 生成长效 token（需订阅）
```

---

## 三、基本/进阶命令（完整 Flag 分类）

### 1. 会话与环境 Flags

| Flag | 作用 |
|---|---|
| `-p, --print` | 非交互单次模式（完成即退） |
| `-c, --continue` | 续接当前目录最近对话 |
| `-r, --resume <id>` | 恢复指定会话 |
| `--fork-session` | 恢复时新建 ID 而非复用原会话 |
| `--session-id <uuid>` | 指定会话 UUID |
| `--no-session-persistence` | 不落盘会话（仅 print 模式，CI 用） |
| `--add-dir <路径...>` | 授予额外工作目录访问权 |
| `-w, --worktree [名称]` | 隔离 git worktree |
| `--tmux` | 为 worktree 创建 tmux 会话 |
| `--ide` | 启动时自动连 IDE |
| `--chrome` / `--no-chrome` | 浏览器集成 |
| `--from-pr <编号>` | 恢复关联 PR 的会话 |
| `--file <规格...>` | 启动时下载文件资源 |

### 2. 模型与性能 Flags

| Flag | 作用 |
|---|---|
| `--model <别名>` | `sonnet` / `opus` / `haiku` 或全名如 `claude-sonnet-4-6` |
| `--effort <级别>` | 推理深度：`low` `medium` `high` `xhigh` `max` |
| `--max-turns <n>` | 限制代理循环轮数（**仅 print 模式**） |
| `--max-budget-usd <n>` | 花费上限（仅 print 模式，最低约 $0.05） |
| `--fallback-model <模型>` | 默认模型过载时自动降级（仅 print 模式） |
| `--betas <列表>` | API 请求附加 beta 头（仅 API Key 用户） |

### 3. 权限与安全 Flags（详见第四节）

| Flag | 作用 |
|---|---|
| `--dangerously-skip-permissions` | 跳过**全部**权限提示（仅限一次性隔离环境） |
| `--allow-dangerously-skip-permissions` | 把 bypass 作为可选项开放但不默认启用 |
| `--permission-mode <模式>` | `default` / `acceptEdits` / `plan` / `auto` / `dontAsk` / `bypassPermissions` |
| `--allowedTools <工具...>` | 工具白名单（逗号/空格分隔） |
| `--disallowedTools <工具...>` | 工具黑名单 |
| `--tools <工具...>` | 覆盖内置工具集（`""`=无，`"default"`=全部） |

### 4. 输出与输入格式 Flags

| Flag | 作用 |
|---|---|
| `--output-format <格式>` | `text`（默认）/ `json`（单结果对象）/ `stream-json`（逐行事件） |
| `--input-format <格式>` | `text` / `stream-json`（实时流式输入） |
| `--json-schema <schema>` | 强制结构化输出并校验 |
| `--verbose` | 逐轮完整输出 |
| `--include-partial-messages` | 包含增量消息块 |
| `--replay-user-messages` | 回显用户消息（双向流） |

### 5. 系统提示与上下文 Flags

| Flag | 作用 |
|---|---|
| `--append-system-prompt <文本>` | **追加**到默认系统提示（保留内置能力，推荐） |
| `--append-system-prompt-file <路径>` | 同上，内容来自文件 |
| `--system-prompt <文本>` | **整体替换**系统提示（慎用） |
| `--system-prompt-file <路径>` | 同上，来自文件 |
| `--bare` | 跳过 hooks/插件/MCP/CLAUDE.md/OAuth（最快） |
| `--agents '<json>'` | 会话级动态定义子代理 |
| `--mcp-config <路径>` | 从 JSON 文件加载 MCP（可重复） |
| `--strict-mcp-config` | 只用 `--mcp-config` 的服务器，忽略其他 |
| `--settings <文件或JSON>` | 加载额外设置 |
| `--setting-sources <来源>` | `user` / `project` / `local` 逗号分隔 |
| `--plugin-dir <路径...>` | 本会话加载插件目录 |
| `--disable-slash-commands` | 禁用全部技能/斜杠命令 |

### 6. 调试 Flags

```bash
claude -d [过滤器]              # 调试日志（如 "api,hooks"、"!1p,!file"）
claude --debug-file <路径>      # 调试日志写文件（自动开启 debug）
```

### 7. Agent Teams（多代理）

```bash
--teammate-mode <auto|in-process|tmux>   # 团队显示方式
--brief                                  # 启用 SendUserMessage 代理间通信工具
```

### 8. 工具白名单语法（--allowedTools / --disallowedTools）

```
Read                      # 全部文件读取
Edit / Write              # 编辑已有文件 / 创建新文件
Bash                      # 全部 shell 命令
Bash(git *)               # 仅 git 命令
Bash(git commit *)        # 精确到子命令
Bash(npm run lint:*)      # 通配符模式
WebSearch / WebFetch      # 搜索 / 抓网页
mcp__<server>__<tool>     # 指定 MCP 工具
```

---

## 四、权限控制与安全

### 1. 权限模式（Shift+Tab 会话内循环切换）

| 模式 | 行为 |
|---|---|
| `default` | 每个敏感操作弹确认（正常模式） |
| `acceptEdits` | 文件编辑自动接受，shell 等仍询问 |
| `plan` | 只读规划模式，不执行修改 |
| `auto` / `dontAsk` | 自动放行（按规则） |
| `bypassPermissions` | 全部跳过（= `--dangerously-skip-permissions`） |

```bash
claude --permission-mode acceptEdits -p "任务"    # 仅编辑免确认
claude --dangerously-skip-permissions             # 全跳过（仅隔离环境）
```

### 2. 首次启动的两个确认对话框

**① 工作区信任（每目录仅一次）：**
```
❯ 1. Yes, I trust this folder    ← 默认，直接 Enter
  2. No, exit
```

**② `--dangerously-skip-permissions` 警告（默认选"安全项"）：**
```
❯ 1. No, exit                    ← 默认（安全）
  2. Yes, I accept                ← 需 Down 再 Enter
```
⚠️ 这个对话框默认停在 "No, exit"——只有明确要绕过时才按 Down+Enter。

**③ 逐条权限提示（正常流程）：** 文件写入、shell、网络等每次弹一次，Enter=允许，Esc=拒绝。**不要用定时盲按 Enter 批量放行**——那等于换种方式开 bypass。

### 3. 设置文件中的权限规则（settings.json）

优先级（高→低）：
1. CLI flags
2. `.claude/settings.local.json`（个人，gitignore）
3. `.claude/settings.json`（项目，团队共享）
4. `~/.claude/settings.json`（全局）

```json
{
  "permissions": {
    "allow": ["Bash(npm run lint:*)", "WebSearch", "Read"],
    "ask":   ["Write(*.ts)", "Bash(git push*)"],
    "deny":  ["Read(.env)", "Bash(rm -rf *)"]
  }
}
```

### 4. 会话内权限管理命令

```
/permissions       查看/更新工具权限
/config            打开交互式设置
```

### 5. Hooks（事件钩子 — 程序化安全门）

配置于 `.claude/settings.json`（项目）或 `~/.claude/settings.json`（全局）。**8 种钩子：**

| 钩子 | 触发时机 | 典型用途 |
|---|---|---|
| `UserPromptSubmit` | 处理用户输入前 | 输入校验、日志 |
| `PreToolUse` | 工具执行前 | **安全门：exit 2 = 阻断** |
| `PostToolUse` | 工具完成后 | 自动格式化、跑 lint |
| `Notification` | 权限请求/等待输入时 | 桌面通知 |
| `Stop` | 回答完成时 | 完成日志 |
| `SubagentStop` | 子代理完成时 | 编排 |
| `PreCompact` | 上下文压缩前 | 备份转录 |
| `SessionStart` | 会话开始时 | 加载环境（如 `git status`） |

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{"type": "command",
        "command": "if echo \"$CLAUDE_TOOL_INPUT\" | grep -qE 'rm -rf|git push.*--force'; then echo 'Blocked!' && exit 2; fi"}]
    }]
  }
}
```

钩子环境变量：`CLAUDE_PROJECT_DIR`、`CLAUDE_FILE_PATHS`、`CLAUDE_TOOL_INPUT`。

### 6. 密钥与环境变量

| 变量 | 作用 |
|---|---|
| `ANTHROPIC_API_KEY` | API Key 认证（OAuth 替代） |
| `CLAUDE_CODE_EFFORT_LEVEL` | 默认推理力度 |
| `MAX_THINKING_TOKENS` | 思考 token 上限（`0`=关闭） |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 输出上限（默认防上下文洪泛） |
| `CLAUDE_CODE_NO_FLICKER=1` | alt-screen 渲染防闪烁 |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | 子进程剥离凭据（安全） |

### 7. 与 Hermes 权限体系对照

| 概念 | Claude Code | Hermes |
|---|---|---|
| 跳过全部确认 | `--dangerously-skip-permissions` | `--yolo` / `approvals.mode: off` |
| 审批模式 | `--permission-mode`（5 种） | `approvals.mode`（smart/manual/off） |
| 工具白/黑名单 | `--allowedTools` / `--disallowedTools` + settings 三层 | `-t/--toolsets` + `hermes tools` |
| 程序化阻断 | hooks（PreToolUse exit 2） | shell hooks + 命令审批 LLM |
| 密钥脱敏 | 无内置（靠子进程 scrub） | `security.redact_secrets` 默认开 |
| 首次信任 | 每目录一次 trust 对话框 | 无（靠 approvals 体系） |

---

## 五、会话内斜杠命令（交互时输入 `/`）

### 1. 会话与上下文

| 命令 | 作用 |
|---|---|
| `/help` | 全部命令（含自定义与 MCP 命令） |
| `/compact [焦点]` | 压缩上下文省 token（CLAUDE.md 幸存），如 `/compact focus on auth logic` |
| `/clear` | 清空对话历史 |
| `/context` | 彩色网格可视化上下文占用 + 优化建议 |
| `/cost` | token 用量（按模型、缓存命中明细） |
| `/resume` | 切换/恢复其他会话 |
| `/rewind` | 回滚到对话/代码检查点（Esc Esc 同效） |
| `/btw <问题>` | 侧问，不占主上下文成本 |
| `/status` | 版本、连接、会话信息 |
| `/todos` | 列出行动项 |
| `/exit` 或 `Ctrl+D` | 退出 |

### 2. 开发与审查

| 命令 | 作用 |
|---|---|
| `/review` | 对当前变更做代码审查 |
| `/security-review` | 安全分析 |
| `/plan [描述]` | 进入计划模式（任务规划） |
| `/loop [间隔]` | 会话内循环执行 |
| `/batch` | 大规模并行改动自动建 worktree（5-30 个） |

### 3. 配置与工具

| 命令 | 作用 |
|---|---|
| `/model [模型]` | 会话内切模型（方向键调 effort） |
| `/effort [级别]` | 推理力度：low/medium/high/xhigh/max |
| `/init` | 生成 CLAUDE.md 项目记忆 |
| `/memory` | 打开 CLAUDE.md 编辑 |
| `/config` | 交互式设置 |
| `/permissions` | 查看/更新权限 |
| `/agents` | 管理子代理 |
| `/mcp` | MCP 交互管理 |
| `/add-dir <路径>` | 追加工作目录（monorepo 用） |
| `/usage` | 套餐限额与限速状态 |
| `/voice` | 按住空格说话（20 种语言） |
| `/release-notes` | 版本更新说明选择器 |

### 4. 键盘快捷键

| 键 | 作用 |
|---|---|
| `Ctrl+C` | 取消当前输入/生成 |
| `Ctrl+D` | 退出 |
| `Ctrl+R` | 反向搜索历史 |
| `Ctrl+B` | 后台运行任务 |
| `Ctrl+V` | 粘贴图片 |
| `Ctrl+O` | 转录模式（看思考过程） |
| `Ctrl+G` / `Ctrl+X Ctrl+E` | 外部编辑器编辑提示 |
| `Esc Esc` | 回滚对话/代码状态 |
| `Shift+Tab` | 循环权限模式（Normal→Auto→Plan） |
| `Alt+P` | 切模型 |
| `Alt+T` | 切思考模式 |
| `Alt+O` | 切 Fast 模式 |
| `\`+Enter / `Shift+Enter` / `Ctrl+J` | 多行输入 |

**输入前缀：**
- `!` — 直接执行 shell，绕过 AI（`!npm test`；单独 `!` 切 shell 模式）
- `@` — 引用文件/目录自动补全（`@./src/api/`）
- `#` — 快速写入 CLAUDE.md 记忆（`# Always use 2-space indentation`）
- `/` — 斜杠命令

**Pro 技巧：** 提示词中写 `ultrathink` 触发单轮最深推理（无视当前 `/effort`）。

---

## 六、配置与扩展

### 1. 记忆文件（CLAUDE.md）层级

1. **全局** `~/.claude/CLAUDE.md` — 所有项目生效
2. **项目** `./CLAUDE.md` — 项目专属（git 跟踪，团队共享）
3. **本地** `.claude/CLAUDE.local.md` — 个人覆盖（gitignore）

```markdown
# 项目：My API
## 架构
- FastAPI + SQLAlchemy + PostgreSQL + Redis
## 关键命令
- `make test` — 全量测试
## 代码规范
- 公开函数必须类型注解；YAML 2 空格、Python 4 空格
```

**规则目录**（规则多时用）：`.claude/rules/*.md`（团队）+ `~/.claude/rules/*.md`（个人），每个 md 作为独立上下文加载。

**自动记忆**：`~/.claude/projects/<项目>/memory/`，每项目限 25KB 或 200 行（与 CLAUDE.md 分离，Claude 自己的笔记）。

### 2. 自定义斜杠命令

```markdown
# .claude/commands/deploy.md（项目共享）或 ~/.claude/commands/deploy.md（个人）
Run the deploy pipeline:
1. Run all tests
2. Build the Docker image
3. Push to registry
4. Update the $ARGUMENTS environment (default: staging)
```
使用：`/deploy production`（`$ARGUMENTS` 被替换为输入）

### 3. 技能（Skills，自然语言自动触发）

```markdown
# .claude/skills/database-migration.md
When asked to create or modify database migrations:
1. Use Alembic for generation
2. Always write a rollback function
```
与斜杠命令区别：斜杠命令手动调用，skills 由 Claude 按任务语义**自动加载**。

### 4. 子代理（Custom Subagents）

位置优先级：`.claude/agents/`（项目）→ `--agents` flag（会话）→ `~/.claude/agents/`（个人）

```markdown
# .claude/agents/security-reviewer.md
---
name: security-reviewer
description: Security-focused code review
model: opus
tools: [Read, Bash]
---
You are a senior security engineer. Review code for injection, auth flaws...
```
调用：`@security-reviewer review the auth module`；或动态：`claude --agents '{...}' -p 'Use @reviewer to check auth.py'`

### 5. MCP 集成

```bash
claude mcp add -s user github -- npx @modelcontextprotocol/server-github   # 全局
claude mcp add -s local postgres -- npx ...                                # 本项目个人
claude mcp add -s project puppeteer -- npx ...                             # 团队共享
```
作用域存储：`-s user`→`~/.claude.json`；`-s local`→`.claude/settings.local.json`；`-s project`→`.claude/settings.json`。

聊天中引用 MCP 资源：`@github:issue://123`
调优：`MAX_MCP_OUTPUT_TOKENS=50000`；`maxResultSizeChars` 注解最大 500K 字符；工具描述每服务器 2KB 上限。

### 6. Hooks 与设置（见第四节第 5 点）

### 7. 上下文健康阈值（`/context` 查看）

| 占用 | 状态 |
|---|---|
| < 70% | 正常，全精度 |
| 70-85% | 精度下降，考虑 `/compact` |
| > 85% | 幻觉风险激增，立即 `/compact` 或 `/clear` |

---

## 七、性能与成本技巧

1. **print 模式必加 `--max-turns`**（5-10 起步），防失控循环
2. **`--max-budget-usd`** 卡花费（最低 ~$0.05，系统提示缓存创建就花这么多）
3. **简单任务 `--effort low` / `--model haiku`**，复杂任务 `opus` + `high`
4. **CI 用 `--bare`** 跳过插件/hook/CLAUDE.md 发现开销
5. **`--allowedTools` 收窄**到任务所需（如审查只给 `Read`）
6. **管道输入**替代让模型读文件（已知内容直接 `cat | claude -p`）
7. **`--no-session-persistence`** 用于 CI 避免会话堆积
8. **会话 5 小时生命周期**——不同任务开新会话，全新上下文更高效
9. **`/compact` 主动压缩**——70% 以上质量可测下降
10. **`--fallback-model haiku`** 应对过载

---

## 八、常见坑（Pitfalls）

1. **交互模式必须在真终端/tmux 里跑** — TUI 应用，脚本编排用 tmux `send-keys`/`capture-pane`
2. **bypass 警告框默认 "No, exit"** — 默认就是安全答案，别盲按
3. **`--max-turns` 仅 print 模式生效**，交互会话忽略
4. **`--continue` 要求同目录** — 只找当前工作目录的最近会话
5. **`--json-schema` 需要足够 `--max-turns`** — 模型要先读文件才能产出结构化结果
6. **trust 对话框每目录只出现一次**（缓存）
7. **tmux 后台会话会残留** — 用完 `tmux kill-session -t <名称>`
8. **斜杠命令在 `-p` 模式不生效** — 单次模式用自然语言描述任务
9. **`--bare` 跳过 OAuth** — 必须有 `ANTHROPIC_API_KEY` 或 settings 里的 `apiKeyHelper`
10. **`--max-budget-usd` 低于 ~$0.05 直接报错**
11. **`--max-turns`/`--max-budget-usd` 是 print-only** — 交互会话无效
12. **上下文退化是真实的** — >70% 输出质量可测下降，主动 `/compact`

---

## 九、与 Hermes 对照速查（跨工具心智表）

| 功能 | Claude Code | Hermes | 通用？ |
|---|---|---|---|
| 交互启动 | `claude` | `hermes` | ❌ 命令名 |
| 单次执行 | `claude -p "..."` | `hermes -z "..."` / `hermes chat -q` | ❌ flag 不同 |
| 续接最近 | `claude -c` | `hermes -c` | ✅ 碰巧同名 |
| 恢复指定 | `claude -r <id>` | `hermes -r <id>` | ✅ 碰巧同名 |
| worktree | `claude -w` | `hermes -w` | ✅ 同义 |
| 切模型 | `--model sonnet` / `/model` | `-m <模型>` / `/model` | ⚠️ flag 不同，斜杠同名 |
| 跳过审批 | `--dangerously-skip-permissions` | `--yolo` | ❌ 完全不同 |
| 限轮数 | `--max-turns`（print only） | `chat --max-turns` | ✅ 同名 |
| 健康检查 | `claude doctor` | `hermes doctor` | ✅ 同名 |
| 版本 | `claude --version` | `hermes --version` | ✅ |
| MCP 管理 | `claude mcp add/list/remove` | `hermes mcp add/list/remove/test` | ✅ 基本通用 |
| 上下文压缩 | `/compact` | `/compress`（`/compact` 别名） | ⚠️ 拼写不同 |
| 项目记忆 | `CLAUDE.md` | `AGENTS.md`（**也读 CLAUDE.md**） | ✅ 迁移可复用 |
| 主配置 | `~/.claude/settings.json` | `~/.hermes/config.yaml` | ❌ 路径+格式不同 |
| 会话内帮助 | `/help` | `/help` | ✅ |
| 退出 | `/exit` / `Ctrl+D` | `/quit` / `/exit` | ✅ |
| 计划模式 | `/plan` + `Shift+Tab` | 无对应（有 `/goal`） | ❌ |
| 代码审查 | `/review`、`/security-review` | 无对应斜杠命令（靠技能） | ❌ |
| 定时任务 | 无（会话内 `/loop`） | `hermes cron` + `/cron` | ❌ Hermes 强项 |
| 消息平台网关 | 无（`remote-control` 仅远程控制） | `hermes gateway`（20+ 平台） | ❌ Hermes 强项 |
| 多代理编排 | `--agents` + Agent Teams | `delegate_task` + kanban + profile | ❌ 模型不同 |
| 本地模型 | ❌ 仅 Claude 系 | ✅ 20+ provider 含 Ollama | ❌ Hermes 强项 |

**一句话**：编码场景学 Claude Code（行业事实标准，flag 惯例被广泛模仿）；Hermes 概念对齐即可，其独特价值在网关/cron/多代理/本地模型。

---

*信息来源：Hermes claude-code 技能文档（v2.2.1）+ Claude Code 官方 docs（https://code.claude.com/docs/en/cli-reference）。Claude Code 迭代极快，flag 以 `claude --help` 与官方文档为准。*
