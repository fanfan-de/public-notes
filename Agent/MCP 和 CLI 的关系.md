---
title: MCP 和 CLI 的关系
date: 2026-12-18
tags: [agent, mcp, cli, tool-use]
---

# MCP 和 CLI 的关系

给编程 Agent 一个只读任务。

> 看看哪些已跟踪文件还有未暂存的改动。只报文件名和增删行数，别把代码发给模型。

能运行 Git 的 Agent 可以直接执行 `git diff --numstat`。接入下文这个 Git MCP Server 的 Agent 可以调用 `git_diff_summary`。有意思的是，在终端里运行 MCP Inspector，让它调用这个工具，最终仍能看到 Server 启动 Git。**一条调用链里，CLI 可以出现在 MCP 的两端。**

**CLI 让人和脚本用命令操作程序。MCP 让不同应用按共同的协议发现和调用外部能力。** 对于同一项任务，两个入口可能互相替代。判断是否值得多接一层，关键看谁需要复用这项能力、谁可以执行它、谁负责解释结果。

下文按 [MCP 2026-07-28 规范](https://modelcontextprotocol.io/specification/2026-07-28) 说明协议。Git 部分是 2026-12-18 在临时仓库中做的可复现实验。选型和设计建议是基于这些例子的分析。

## 一、从一句请求到一次执行

**CLI**（Command-Line Interface，命令行界面）是程序面向人和脚本的入口。以 Git 为例，`diff` 指定操作，`--numstat` 选择输出格式。调用者还要知道在哪个目录运行、如何读取标准输出、怎样解释退出码。其他程序可以有完全不同的约定。

**MCP**（Model Context Protocol，模型上下文协议）约定应用如何发现和使用外部能力。宿主应用（Host）管理 Client，Client 和 Server 交换 JSON-RPC 消息。除了工具，Server 还可以提供资源和提示词模板。本文聚焦最容易与命令行重叠的工具调用。[MCP 架构](https://modelcontextprotocol.io/specification/2026-07-28/architecture) · [工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

下面两条路都能完成开头的任务。箭头表示谁调用谁，只画请求方向。

```mermaid
flowchart TD
  A["人或脚本"] -->|"直接运行 git diff"| G["Git 命令行程序"]
  A -->|"运行 Inspector CLI"| I["Inspector 内的 MCP Client"]
  I -->|"stdio · tools/call"| S["Git MCP Server"]
  S -->|"通过 GitPython 启动 git diff"| G
  G -->|"比较"| W["工作区与暂存区"]
```

图里有三个容易混淆的地方。

- **启动 Server 和调用工具是两步。** `mcp-server-git --repository …` 用命令行参数配置一个进程。进程启动后，Client 经 `stdin` 发送协议消息，Server 经 `stdout` 返回协议消息，日志可写入 `stderr`。给一个普通命令加上 JSON 输出，还缺少这套消息约定。远程 Server 也能通过 Streamable HTTP 提供同一种工具。[stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) · [传输方式](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
- **调用 CLI 不必开放任意 Shell。** 程序可以把 `git` 和它的参数逐个传给操作系统。管道、重定向、命令替换等语法才需要 Shell 或其他程序来解释。只允许一组固定参数和允许模型提交整段脚本，授予的能力差别很大。[Python 子进程文档](https://docs.python.org/3/library/subprocess.html#security-considerations)
- **模型看到的工具由宿主决定。** 宿主可以向模型提供通用的命令执行工具，也可以只提供一个 `summarize_changes`，内部再选择 Git 或 MCP。在后一种设计里，换掉底层实现，模型发出的函数调用可以完全相同。反过来，脚本通过 Inspector 调 MCP，整个过程可以没有大模型。[MCP 架构概览](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) · [Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli)

## 二、同一份改动，两种调用

实验环境为 Linux、Bash、Git 2.53.0、Node.js 24.23.0 和 Python 3.14.4。复现时需要让以下程序在同一 Shell 的 `PATH` 中可用。

- `git` 用于创建样本和直接查询。
- `mcp-inspector` 来自 npm 包 [@modelcontextprotocol/inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) 2.20.0，充当 MCP Client。
- `mcp-server-git` 来自 Python 包 [mcp-server-git 2026.12.18](https://pypi.org/project/mcp-server-git/2026.12.18/)，提供 Git 工具。其他版本的工具清单可能不同。

### 先给 Git 一个明确的比较基准

把两行文本加入暂存区，再把工作区的第二行换成两行。另建一个从未加入暂存区的文件，检验查询范围。这里无需创建提交。

```bash
repo="$(mktemp -d)"
git -C "$repo" init -q
printf 'one\ntwo\n' > "$repo/demo.txt"
git -C "$repo" add -- demo.txt
printf 'one\nthree\nfour\n' > "$repo/demo.txt"
printf 'new\n' > "$repo/new.txt"

git -C "$repo" diff --numstat
```

输出只有一行，三列依次是新增行数、删除行数和文件名，以制表符分隔。

```text
2	1	demo.txt
```

Git 已经做完比较和计数。要在脚本里处理可能含制表符、换行的路径，宜使用 `--numstat -z`，按 Git 定义的 NUL 分隔格式解析，同时考虑重命名记录中的两个路径。[git diff 输出格式](https://git-scm.com/docs/git-diff#_other_diff_formats)

### 从命令行发起一次 MCP 调用

在同一 Shell 里运行下面两条命令。第一条供读者查看工具清单，第二条可独立运行。

```bash
mcp-inspector --cli mcp-server-git --repository "$repo" \
  --method tools/list --format json

mcp-inspector --cli mcp-server-git --repository "$repo" \
  --method tools/call --tool-name git_diff_summary \
  --tool-arg "repo_path=$repo" --tool-arg scope=unstaged --format json
```

`tools/list` 返回了 `git_diff_summary` 的参数说明。`repo_path` 和 `scope` 必填，`scope` 可以选 `unstaged`、`staged` 或 `revision`。`tools/call` 再带上工具名和参数。工具名和这些取值由 Git Server 定义。换一个 MCP Server，Client 仍会列工具、调工具，具体参数要看新服务提供的清单。

下面只摘出 Inspector 输出的 `result.structuredContent`。这次 `result.isError` 为 `false`，`result.content` 中还有一份文本形式的结果。

```json
{"files":[{"path":"demo.txt","added":2,"deleted":1}]}
```

用 `strace` 观察子进程的启动参数，可以看到 Server 在样本仓库里执行了下面的命令。[该版本的源码](https://github.com/modelcontextprotocol/servers/blob/27190e142ff46b7795382ebdb54bff916d751726/src/git/src/mcp_server_git/server.py#L326-L375)展示了它怎样把 Git 的记录解析成字段。

```text
git -c core.quotepath=false diff --no-ext-diff --no-textconv --numstat -z --ignore-submodules=dirty
```

**两条路把解析工作交给了不同的人。** 直接用 Git，脚本作者要理解制表符、特殊路径和二进制标记。通过这个 Server，多个客户端可以共用一次解析实现。代价是多维护一个程序，同时接受它对比较范围的选择。例如这里显式忽略了子模块内部的工作区改动，直接执行 Git 时应先对齐选项再比较结果。

### 三个容易读错的结果

| 实验变化 | 直接运行 Git | 经 Inspector 调用 | 应当怎样解释 |
| --- | --- | --- | --- |
| 留下未跟踪的 `new.txt` | `--numstat` 没列出它 | `files` 中也没有它 | 两边都在比较工作区与暂存区。要问仓库里还有哪些新文件，应另查 `git status` |
| 增加一个含 NUL 字节的二进制文件，暂存后再修改 | 两列行数都是 `-` | `added`、`deleted` 都是 `null` | 文件变了，行数不适用。把它算作零会丢失信息 |
| 只有已暂存的改动，工作区与暂存区一致 | `--numstat` 输出为空 | `files` 是空数组 | 可以断言没有这类未暂存差异，不能据此说没有待提交内容 |

这也解释了为什么给 CLI 包一层 MCP 时要先定义清楚「查什么」。工具的字段即使完全符合 Schema，也可能回答了另一个问题。[git status 的脚本输出](https://git-scm.com/docs/git-status#_porcelain_format_version_1) · [Git Server 的工具说明](https://pypi.org/project/mcp-server-git/2026.12.18/)

## 三、换了入口，谁来做适配

| 要解决的问题 | 让 Agent 直接用具体的 CLI | 宿主通过 MCP Client 接入 |
| --- | --- | --- |
| 怎样知道能做什么 | 识别已安装的命令，按需查 `--help`、手册或 Skill | 可以用 `server/discover` 了解服务能力，用 `tools/list` 获取工具描述和输入 Schema |
| 怎样表达意图 | 选子命令、选项、位置参数，处理工作目录和标准输入 | 选 Server、工具名和参数对象，由 Client 编码为 `tools/call` |
| 怎样消费结果 | 按程序约定解释退出码、标准流和产物文件 | 检查协议响应和工具结果，通过 `content` 或 `structuredContent` 取数据 |
| 怎样组合多步操作 | Shell、脚本或调用进程的程序可就地过滤、循环和聚合 | 宿主可用代码组合多个工具，Server 也可以提供一次完成的批量操作 |
| 怎样交付给下一位使用者 | 提供可运行的程序、依赖、版本和使用说明 | 提供本地启动配置或远程端点，核对客户端支持的能力和授权方式 |

最大的区别是**哪些工作可以复用**。一个通用的进程执行器可以启动许多命令，要理解它们的参数、输出和错误，还得逐个适配。MCP 让不同宿主复用发现和调用的流程，再由 Server 发布各自的参数约定。即使两个 Server 都有名为 `search` 的工具，它们也可能使用不同的查询语法、分页和权限规则。迁移时仍要检查业务含义。[服务发现](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) · [工具定义与命名范围](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

### 结构化程度取决于具体接口

GitHub CLI 的 `gh issue view 42 -R OWNER/REPO --json number,title,state` 能返回指定字段。前面实验中的 `git_diff_summary` 有 `outputSchema`，同一 Server 的 `git_diff_unstaged` 则返回文本补丁。MCP 要求工具声明 `inputSchema`，输出 Schema 可选。评估一个工具能否稳定地供程序调用，应直接查看它承诺的字段、空值和错误行为。[gh issue view](https://cli.github.com/manual/gh_issue_view) · [MCP 结构化结果](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#structured-content)

### 退出码、工具错误和业务结果要分开读

在上面的样本中，`git diff --quiet` 退出码为 `1`，准确表达「发现差异」。差异消失后为 `0`。如果适配层把所有非零退出码一律转成工具失败，就会把一次正确的查询报告成故障。[Git 的退出码约定](https://git-scm.com/docs/git-diff#Documentation/git-diff.txt---exit-code)

另一次实验把 `scope` 改为 `revision`，故意省略必需的 `target`。Server 返回 `isError: true`，Inspector 在标准错误流给出 `tool_is_error` 并以 `5` 退出。同一个 `5` 也可能表示工具不存在或 JSON-RPC 出错。要知道该补参数、重新发现工具，还是排查服务，应继续看具体错误。[Inspector 的退出码与错误格式](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli#exit-codes-and-error-envelopes)

因此写桥接程序时，要分别判断进程或网络是否可用、协议请求是否成立、工具是否执行成功，以及结果能否回答用户的问题。遇到写操作，还要确认外部状态有没有改变。若发布命令超时，服务端可能已经发布成功。此时应先查发布记录，必要时使用业务系统支持的幂等键，避免重复发布。

## 四、CLI 一定比 MCP 省 token 吗

把「选择什么接口」和「取回多少数据」分开测。另建一个临时仓库，只放一个 `demo.txt`，把连续 1,000 行全部替换。下面四次查询读取同一份改动，`wc -c` 统计管道收到的字节数。

```bash
repo="$(mktemp -d)"
git -C "$repo" init -q
printf 'old-%04d\n' {1..1000} > "$repo/demo.txt"
git -C "$repo" add -- demo.txt
printf 'new-%04d\n' {1..1000} > "$repo/demo.txt"

git -C "$repo" diff | wc -c
git -C "$repo" diff --numstat | wc -c

mcp-inspector --cli mcp-server-git --repository "$repo" \
  --method tools/call --tool-name git_diff_unstaged \
  --tool-arg "repo_path=$repo" --format json | wc -c
mcp-inspector --cli mcp-server-git --repository "$repo" \
  --method tools/call --tool-name git_diff_summary \
  --tool-arg "repo_path=$repo" --tool-arg scope=unstaged --format json | wc -c
```

| 交给调用者的结果 | Git 标准输出（字节） | Inspector 标准输出（字节） |
| --- | ---: | ---: |
| 完整补丁 | 20,115 | 22,204 |
| 文件与增删行数 | 19 | 266 |

**这次样本里，先选对返回内容，收益远大于换入口。** 即使保留 Inspector 的完整 JSON 包装，摘要也只有 266 字节。直接执行 Git 却取回整个补丁，会拿到 20,115 字节，还会把用户要求排除的代码带出来。反过来，若需求是审查改动是否正确，19 字节的摘要显然不够。

这组数字只描述上述版本的标准输出。Inspector 的 266 字节包含文本和结构化两份摘要。用 `jq -c '.result.structuredContent'` 只保留结构化部分，实测为 60 字节，含结尾换行。宿主还能继续筛选。这里没测 MCP 传输流量、模型输入 token、调用延迟或任务成功率。

评估真实 Agent 的成本，还要沿着一次任务看三处。

1. **发现工具。** 一开始给模型全部工具定义，和选中某个服务后才给相关定义，成本不同。CLI 的帮助页、Skill 和报错后反复查手册也会进入上下文。
2. **处理数据。** 只需要失败测试的名称时，脚本可以先过滤日志，MCP Server 也可以直接返回失败清单。宿主还可以用代码调用多个 MCP 工具，只把汇总结果交给模型。[Anthropic 的 MCP 代码执行示例](https://www.anthropic.com/research/code-execution-with-mcp)
3. **完成任务。** 模型每读一页就决定一次是否翻页，和程序自动翻页直到达到指定条件，模型调用次数不同。一次 Shell 命令或一次 MCP 调用背后都可能发出许多请求。应分别统计模型轮次、后端请求、总耗时和重试次数。

**待验证的问题**是两条路径每正确完成一次任务分别消耗多少 token、用时多久、需要纠错几次。做这项对照时应固定模型、权限、数据集和验收标准，统一结果字段，按需加载工具说明，并把冷启动和复用已有进程分开记录。

## 五、为什么有了 CLI 和 Skill，有时还需要 MCP

Skill 可以把一套操作方法写成 Agent 按需读取的说明，附上脚本和参考资料。以 Git 为例，可以写明何时看 `git status`、何时用 `--numstat`、二进制文件如何处理、哪些动作要停下来确认。编程 Agent 已经能运行 Git 时，这份说明就能在多个项目中复用。换到一个没有进程执行权限的聊天应用，说明书依然有用，还需要一个能执行查询的入口。[Agent Skills 的按需加载机制](https://agentskills.io/specification#progressive-disclosure)

反过来，安装 Git MCP Server 可以让宿主发现 `git_diff_summary`，却不会替产品决定「先看摘要，得到用户同意后再读具体补丁」。这条工作规则可以写进 Skill，强制性的限制还要落实到执行端。因此 **Skill 可以教 Agent 怎么用 CLI，也可以教它什么时候调用哪个 MCP 工具**。

两个公开项目能帮助判断这种分工在什么地方有价值。

- **Playwright 同时提供两种入口。** 维护者推荐编程 Agent 试用 CLI 配合 Skills，也保留 MCP 用于需要持续观察页面结构、反复决定下一步的交互。CLI 自己也能用 `--session` 连接指定浏览器。判断状态能否延续，要看浏览器由谁持有、下一次操作怎样找回它。MCP 2026-07-28 的请求本身是自包含的。[Playwright CLI](https://github.com/microsoft/playwright-cli) · [Playwright MCP](https://github.com/microsoft/playwright-mcp) · [MCP 的跨调用状态](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- **GitHub 的两种入口都能访问远程数据。** 已安装并登录 `gh` 的开发环境可以在脚本里按字段读取 Issue。没有终端的应用若支持远程 MCP，可以连接 GitHub 托管的 Server，按其支持的方式授权。两条路径上的账号、可见仓库和可用操作需要分别确认。[GitHub CLI 输出控制](https://cli.github.com/manual/gh_help_formatting) · [GitHub MCP Server](https://github.com/github/github-mcp-server#remote-github-mcp-server)

## 六、真正的权限边界在哪里

对开头那句「别把代码发给模型」，要分清产品希望默认少读，还是必须保证模型拿不到源码。

- **默认少读。** 宿主优先选摘要工具，既省上下文，也避免正常流程把补丁发给模型。只要模型仍能改用完整 diff、读文件或运行任意命令，这个选择就可以被绕开。
- **只能读摘要。** 把读源码的权限留在受控进程里，调用方只能请求授权仓库的统计结果。逐次检查身份和仓库范围，同时限制其他能读取源码的工具。若连路径也敏感，可以只返回汇总数字。

实验中 `--repository` 在启动时限定可操作的仓库，`repo_path` 在调用时指明目标。前者限制范围，后者是待校验的输入。即使指定了 `--repository`，实测 `tools/list` 仍列出了 `git_add`、`git_commit` 等写工具。**限定一个仓库和只读访问是两个独立条件。** [Git Server 的安全说明](https://pypi.org/project/mcp-server-git/2026.12.18/)

工程上可以从三个地方检查权限。

1. **谁能选择操作。** 只需要查询时，可以提供固定的子命令和参数集合。即使把 `run_shell(command)` 放进 MCP，输入 Schema 也只能约束传入的字符串，实际执行权限取决于后面的解释器和隔离环境。启动子进程时分开传程序和参数，还要校验选项、路径和目标。[OWASP 的命令与参数校验建议](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
2. **用谁的身份执行。** 本地 CLI 和 stdio Server 都可能接触进程继承的凭据与文件。远程 HTTP 服务可以采用 MCP 授权机制，还要检查当前用户能否操作具体对象。一个工具被列出来、被标为只读，都不能替代执行端检查。[MCP 授权](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [安全实践](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
3. **怎样确认和追查。** 对发布、删除等高影响操作，确认界面应显示账号、对象、版本和预期变化。执行后记录实际结果和可回查的业务编号。把工具返回的文件名、Issue 正文或日志当作数据，不能让其中的文字给下一步操作授权。

## 七、从现有条件选一条最短的路

| 现有条件 | 建议先做什么 | 什么时候值得调整 |
| --- | --- | --- |
| 一个编程 Agent 已有受控终端，团队也在用稳定的 CLI | 复用 CLI 的非交互模式、机器可读输出和现成脚本 | 多个宿主开始重复编写解析和权限逻辑，或新宿主不能启动进程 |
| 多个应用要复用同一组工具，服务方能统一维护 | 提供 MCP Server，按任务定义工具，明确输入、输出和失败方式 | 宿主只支持部分特性时，检查核心任务能否在共同支持的能力内完成 |
| 服务只有 MCP，现有自动化写在 Shell 里 | 用带 CLI 的 MCP Client 接入，映射好工具错误和退出码 | 高频调用时再评估复用连接或在程序里直接使用 Client SDK |
| 自己维护业务系统，同时服务脚本和 AI 应用 | 让 CLI 和 MCP Server 共用同一套业务函数或后端 API | 两个入口对同一对象给出不同判断时，检查是否复制了规则 |
| 单个应用只需要调用一个固定的后端操作 | 直接调用已有 API 或 SDK | 出现终端用户或需要通用发现的外部宿主时，再增加相应入口 |

如果已有成熟的 CLI，又要接入多个支持 MCP 的应用，可以先把少数高频操作封成工具。优先复用稳定的机器输出，给参数设范围，把命令特有的退出码翻译成有业务含义的结果。若工具接受任意命令字符串、原样返回整屏终端输出，调用方仍得学习全部命令语法，新增协议能解决的主要是连通性。

回到开头，**一个已有 Git 的脚本直接运行 `git diff --numstat` 就够了。多个应用需要一致地理解二进制、重命名和权限时，共享一个摘要工具更有价值。** 最后用同一组样本验收两个入口，检查它们看的是不是同一批文件、给出的行数能否相互印证，以及谁有权继续读取正文。

## 延伸阅读

- [MCP 协议](MCP%20协议.md) 详述 Host、Client、Server、传输和版本协商。
- [Agent 工具设计原则](Agent%20工具设计原则.md) 讨论怎样划分读写操作、返回足够的信息并恢复失败。
- [工具契约与代码求值：Schema 与 REPL 的边界](工具契约与代码求值：Schema%20与%20REPL%20的边界.md) 继续讨论让模型选择工具和让程序组合操作的分工。

[返回 Agent 专题](README.md)
