# Claude Code 工程化实践

> 一句话结论：Claude Code 不是聊天工具，而是一个可编程的 Agent 运行外壳（Harness）；工程化的做法是先分清各机制管什么（记忆、Commands、Skills、子代理、Hooks、MCP、Headless、SDK、Plugins），再把软规则写进规则文件、把硬约束交给权限和 Hooks，最后用仓库里的共享配置把它交给团队和 CI。

## 能回答的问题
- Claude Code 有哪些核心机制？一个需求该选哪个？
- CLAUDE.md 和 .claude/rules/ 怎么分工？什么时候该拆？
- 怎么让 Claude Code 在 CI/CD 里无人值守地跑？
- 团队怎么共享配置、规范和技能，又不互相覆盖？
- AGENTS.md、Skills、MCP 这些行业标准和 Claude Code 是什么关系？
- 用 Claude Code 常见哪些误区？

## 标准
- 按「运行外壳」来配置：Skills、Hooks、MCP 改的是包在模型外面的 Harness，不是模型本身。（《Claude Code 工程化实战》第 18 讲）
- 一个需求先分清是能力、流程还是检查：手动触发的标准流程用 Commands，要语义判断的领域做法用 Skills，必须每次发生的检查用 Hooks，连外部系统用 MCP，隔离或高噪声的活用子代理。（《Claude Code 工程化实战》第 1 讲）
- 「必须每次都执行」的事选确定性的 Commands 或 Hooks；「希望 Claude 看情况使用」的选 Skills，接受它是概率性的。（《Claude Code 工程化实战》第 1 讲）
- CLAUDE.md 只放每次对话都要用的内容。不足 200 行不用拆，200–500 行考虑拆，超过 500 行必须拆；rules 文件 3–5 个为宜。（《Claude Code 工程化实战》第 20 讲）
- 指令文件 50–200 行都算健康；判断是否腐化看行为：Agent 背离预期，而你对着规则列表说不出错在哪。（《Agent 驾驭工程之美》第 11 讲）
- 记忆内容具体：写构建命令、目录结构、项目特有的约定；模型本来就知道的泛泛之词（比如「代码要写好」）不写。（《Claude Code 工程化实战》第 2 讲）
- 规则放对位置：编码规范放 CLAUDE.md 或 rules；允许、禁止放 settings.json 的权限规则。（《Claude Code 工程化实战》第 20 讲）
- 输入和期望输出在启动前就能确定的任务用 Headless（-p）；需要人中途做决策的用交互模式。（《Claude Code 工程化实战》第 19 讲）
- CI 里的 Claude 要限制工具范围、限制轮次、用平台的 Secrets 存密钥、用 JSON 输出追踪耗时和成本。（《Claude Code 工程化实战》第 19 讲）
- 共享配置分层：项目级进 git 给全队，个人偏好放本地文件并加入 .gitignore，组织强制的放最高层。（《Claude Code 工程化实战》第 18 讲）
- 插件做到单一职责、最小权限、文档优先、语义化版本。（《Claude Code 工程化实战》第 23 讲）
- 环境可复现：第三方 Skill、MCP 落到项目内部并锁定版本，换台机器、换个人结果一致。（《Agent 驾驭工程之美》第 18 讲）
- 要跨工具复用的 Skill 保持纯 Markdown、自包含；用到 allowed-tools、context: fork 这类 Claude Code 专有字段时，先查别的平台怎么处理。（《Claude Code 工程化实战》第 14 讲）
- 换 Harness 时先弄清三件事：从哪个目录开始找规则、各层规则怎么组合谁优先、改了规则何时生效。（《自进化 Agent 工程实战》第 4 讲）

## 原则
- 学概念不学工具：Memory、子代理、Skills、Hooks、MCP、Headless 六个概念换工具也能迁移，课程说 OpenCode 把这六个都映射了。（《Claude Code 工程化实战》热点加餐「从 OpenClaw 到 OpenCode：拆解爆款 Agent 的设计密码与工程范式」）
- 全景有两种切法：第 1 讲分四层（基础层 Memory；扩展层 Commands、Skills、子代理、Hooks；集成层 Headless 和 MCP；编程接口层 Agent SDK），Plugins 是打包容器；第 13 讲按能力解耦分五层（工具层、知识层、智能体层、自动化层、分发层）。讲的是同一批组件。（《Claude Code 工程化实战》第 1 讲）（《Claude Code 工程化实战》第 13 讲）
- Memory 是始终存在的基础设施，扩展层按需激活，Hooks 是监控一切的守门人。（《Claude Code 工程化实战》第 1 讲）
- Agent 等于模型加外壳。外壳含工具、上下文、记忆、Hooks、权限五块；对话快到窗口 92% 时自动压缩，压缩后 CLAUDE.md 会重新注入，所以写在里面的规则才「持久」。（《Claude Code 工程化实战》热点加餐「Harness 架构深度解析」）
- 加餐作者认为：同一个模型在不同外壳里的表现差距，大于不同模型在同一外壳里的差距；源码分析加餐进一步说，真正的秘密武器是上下文工程（Git 上下文自动加载、文件读取去重、大结果落盘等）。（《Claude Code 工程化实战》热点加餐「Harness 架构深度解析」）（《Claude Code 工程化实战》热点加餐「源码泄露事故带来的架构验证与工程启示」）
- 规则有两类：指令规则（CLAUDE.md、.claude/rules/）是软约束，权限规则（settings.json）由客户端硬拦截；两者协同，规则是渗透在各层的横切关注点，不是独立组件。（《Claude Code 工程化实战》第 20 讲）
- 条件规则（写了 paths）只在 Claude 读写匹配文件时加载，省上下文；但 paths 管的是何时加载，一旦加载就不卸载。（《Claude Code 工程化实战》第 20 讲）
- 项目规则只留可复用的做法：一次纠正离开当前任务仍成立、团队确认过，才沉淀进规则；每错一次就补一条针对当时场景的补丁，规则会越来越长、互相矛盾。（《自进化 Agent 工程实战》第 4 讲）
- 自动记忆适合积累工作中学到的经验；团队确认、要长期遵守的要求写进项目规则，才能进版本管理、被团队看到和修改。（《自进化 Agent 工程实战》第 4 讲）
- 指令文件越补越长会腐化：规则互相矛盾，埋在中间的规则还容易被模型漏读。治理靠三件事：定优先级、做矛盾检测、定期清理。（《Agent 驾驭工程之美》第 11 讲）
- 推（Push）与拉（Pull）：AGENTS.md、CLAUDE.md 是常驻上下文，放每次都要的少量规则；Skills 按需加载，放特定场景的详细知识。两者互补，不是二选一。（《Claude Code 工程化实战》第 14 讲）
- 越接近纯知识的机制越容易跨平台：Skills 是声明式、自包含、知识本位的 Markdown；子代理封装的是行为，绑定平台。（《Claude Code 工程化实战》第 14 讲）
- 开放标准是 Anthropic 有意的选择，课程的理由是：“标准的价值大于独占的价值。”MCP、AGENTS.md、goose 分别由 Anthropic、OpenAI、Block 开放；Skills 则是 Agentic AI Foundation 成立 9 天后 Anthropic 单独发布的开放标准。（《Claude Code 工程化实战》第 14 讲）
- Headless 把运行模型从「持续对话」变成「单次执行」：没有交互界面，分析、工具调用、推理能力不变。（《Claude Code 工程化实战》第 19 讲）
- 自动初审的价值是人不在线时先做基础工作，人再专注架构和业务逻辑；课程案例里 PR 平均审查周期从 36 小时缩到 8 小时。（《Claude Code 工程化实战》第 19 讲）
- 无人值守要有边界。课程提醒：“AI 代理在无人监管环境中的最大风险不是「做错事」，而是看起来做对了，但引入了微妙的问题。”（《Claude Code 工程化实战》第 19 讲）
- 发布管道是安全链上最薄弱的一环：加餐里的源码泄露，主流推测是一个打包配置疏忽，一条检查发布包里有没有 source map 的 CI 规则就能避免。（《Claude Code 工程化实战》热点加餐「源码泄露事故带来的架构验证与工程启示」）
- 仓库即规范：“不在仓库里的，对 Agent来说就等于不存在。”仓库还留下可追溯的变更轨迹。（《Agent 驾驭工程之美》第 5 讲）
- 把运行时本要人回答的东西（做什么、怎么做、当前状态、何时停）提前写成工作区里的文件，让 Agent 去读，而不是中途来问。（《Agent 驾驭工程之美》第 27 讲）
- 插件把团队约定变成约束：新人入职从 30 分钟培训变成一条安装命令，个人经验变成团队能力。（《Claude Code 工程化实战》第 23 讲）

## 实操方法
1. 起步：在项目里写 CLAUDE.md（技术栈、目录结构、常用命令、编码规范），个人偏好放用户级，临时笔记放 CLAUDE.local.md 并加入 .gitignore。从「你问它答」升级到「你设计它执行」。（《Claude Code 工程化实战》第 1 讲）（《Claude Code 工程化实战》第 2 讲）
2. 记忆太长时分三步瘦身：精简，把细节文档放到别处并在入口里指路，再改成带 paths 的条件规则。症状是响应变慢、出现上下文长度警告、忘记早期内容。（《Claude Code 工程化实战》第 2 讲）
3. 拆 rules：全局规范不写 paths；只和测试、前端、后端有关的写 paths，粒度适中；各文件之间不要矛盾。（《Claude Code 工程化实战》第 20 讲）
4. 新规则先判断归宿：只属于当前任务的留在对话里；离开任务仍成立、团队确认过的，再写进项目规则并进版本管理。（《自进化 Agent 工程实战》第 4 讲）
5. 选机制时顺着问：这是能力还是检查？要手动触发还是自动识别？需要隔离执行吗？例如统一 commit 格式用 Commands，修改前检查安全规范用 Hooks，查内部知识库用 MCP。（《Claude Code 工程化实战》第 1 讲）
6. 搭权限基线：allow 放读取和常用命令，deny 放危险命令、联网、.env 和密钥目录；必须禁止的事再加 PreToolUse Hook（见《工具、MCP、权限和 Hooks》卡）。（《Claude Code 工程化实战》第 20 讲）
7. 本地先试 Headless：用 -p 一次性执行并退出，可把文件内容通过管道交给它；输出选 text、json 或 stream-json，程序解析选 json；批量处理时用 --max-turns 控制轮次。（《Claude Code 工程化实战》第 19 讲）
8. 接 GitHub：在终端用 /install-github-app 引导，或手动加 ANTHROPIC_API_KEY 密钥再写工作流。Tag Mode 由人在评论里 @claude 触发，Agent Mode 在 PR 创建时自动触发。审查只给读取类工具，checkout 拉完整历史，用 concurrency 让新提交取消旧审查。（《Claude Code 工程化实战》第 19 讲）
9. 其他 CI 平台（GitLab CI、CircleCI、Jenkins）只要能安装 Claude Code 并运行 claude -p 即可；pre-commit 钩子里限制轮次、只给只读工具，提交前就得到反馈。（《Claude Code 工程化实战》第 19 讲）
10. 让审查输出一个唯一的结论标记词来决定 CI 是否失败；多行内容经环境变量传递，不直接拼进 shell。用同一份 CLAUDE.md 统一本地和 CI 的审查规范。（《Claude Code 工程化实战》第 19 讲）
11. 渐进采纳无人值守：先只读审查，再让修改经人工批准，再限定可改范围，全程留审计日志。（《Claude Code 工程化实战》第 19 讲）
12. 配置式不够用、要嵌进自己的应用时，用 Agent SDK 代码驱动：它带有同样的循环、工具、权限、Hooks 和 MCP。（《Claude Code 工程化实战》第 21 讲）（《Claude Code 工程化实战》热点加餐「Harness 架构深度解析」）
13. 打包团队能力包：.claude-plugin/plugin.json 加 commands、agents、skills、hooks 目录和 .mcp.json；先用本地目录参数试装；发布就是推 Git 仓库并打 tag；多个插件建私有市场，新人一条命令安装；发新版要同步改版本号、更新日志、tag 和市场清单四处。（《Claude Code 工程化实战》第 23 讲）
14. 锁环境：把第三方 Skill、MCP 放进项目目录并锁定版本，加初始化脚本和一致性校验；要分发时可把整个 Harness 打成 Docker 镜像。（《Agent 驾驭工程之美》第 18 讲）
15. 面向多平台：常驻的少量项目规则（构建、测试命令、风格）放入口文件，特定场景的详细知识做成 Skill，用 skills.sh 这类包管理器分发和安装。（《Claude Code 工程化实战》第 14 讲）

## 常见的坑
- 把 CLAUDE.md 写成百科或泛泛之词：每一行都在每次对话里被加载，冗余是持续消耗。（《Claude Code 工程化实战》第 2 讲）
- 每出一个问题就加一条规则：到某天 Agent 行为突然难以捉摸。信号是规则里频繁出现「但是」「除非」。（《Agent 驾驭工程之美》第 11 讲）
- rules 里写权限、settings.json 里写编码规范，各放错了地方；rules 文件之间互相矛盾。（《Claude Code 工程化实战》第 20 讲）
- paths 写得太宽（匹配所有文件，等于没写）或太窄（只指一个文件，几乎不触发）。（《Claude Code 工程化实战》第 20 讲）
- 以为子代理继承 rules：子代理看不到主对话的记忆文件，关键规范要写进它自己的正文或通过 Skills 注入。（《Claude Code 工程化实战》第 20 讲）
- 只把 Claude Code 当聊天工具，停在「被动使用」，不把重复动作做成 Commands、Skills、Hooks。（《Claude Code 工程化实战》第 1 讲）
- 把 Skill 当成高级一点的 Tool：Tool 解决我能不能做，Skill 解决我该不该做、怎么做、做到什么程度。（《Claude Code 工程化实战》第 1 讲）
- 为了「高级」过度设计：多数项目停在第二级（带知识库、模板、脚本的专家系统）就够了。（《Claude Code 工程化实战》第 13 讲）
- Skills 不被触发：课程提到一项实验里它有 56% 的时间没触发，并把根因留作思考题；另一讲说 description 是给 Claude 看的触发器，不是说明文档。（《Claude Code 工程化实战》第 14 讲）（《Claude Code 工程化实战》第 23 讲）
- 把高频操作（构建、Lint、测试）都做成按需加载的 Skill：课程引用的实验里常驻的 AGENTS.md 表现更好，结论是组合使用，不是二选一。（《Claude Code 工程化实战》第 14 讲）
- CI 里不限工具和轮次、硬编码 Key、每次推送都全量审查：分别带来越权、泄露和成本失控。（《Claude Code 工程化实战》第 19 讲）
- 让 CI 里的 Claude 直接改核心业务逻辑：修复能过所有测试，却可能悄悄去掉某个判断（比如缓存过期清除），线上数据长期变脏。（《Claude Code 工程化实战》第 19 讲）
- 用「Approved / Needs Changes / Request Changes」这类词表加 grep 判定结论：提示模板里列的选项也会被匹配，几乎每次都误判失败。（《Claude Code 工程化实战》第 19 讲）
- 全局安装第三方 Skill 和 MCP：作者更新、市场升级都在悄悄改变行为，出现「昨天能跑今天不行」。（《Agent 驾驭工程之美》第 18 讲）
- MCP 配置写进 settings.json：mcpServers 不是它的合法键，会被静默忽略。（《Claude Code 工程化实战》第 17 讲）
- 插件做成什么都有的万能包，或没写文档；版本也不按语义化规则管。（《Claude Code 工程化实战》第 23 讲）
- 国内直连不通时用 API 中转服务：存在 Key 泄露和服务中断风险，不要用它处理敏感代码。（《Claude Code 工程化实战》第 1 讲）
- 追着新工具跑而不是学概念：课程的态度是学概念不学工具，重写代码结构很快，积累的提示词和工程经验却复制不走。（《Claude Code 工程化实战》热点加餐「源码泄露事故带来的架构验证与工程启示」）

## 出处
- 《Claude Code 工程化实战》第 1 讲「登台远望：Claude Code 底层技术全景导览」
- 《Claude Code 工程化实战》第 2 讲「过目不忘：Claude Code 记忆系统与 CLAUDE.md」
- 《Claude Code 工程化实战》第 13 讲「纲举目张：Skills 架构定位与高级能力」
- 《Claude Code 工程化实战》第 14 讲「星火燎原：从Claude Code到行业开放标准」
- 《Claude Code 工程化实战》第 17 讲「海纳百川：MCP 协议与外部工具连接」
- 《Claude Code 工程化实战》第 18 讲「庖丁解牛：Tools 工具系统内核剖析」
- 《Claude Code 工程化实战》第 19 讲「无人值守：Headless 模式与 CI/CD 集成」
- 《Claude Code 工程化实战》第 20 讲「有章可循：Rules 规则系统深度剖析」
- 《Claude Code 工程化实战》第 21 讲「登堂入室：通过Agent SDK 掌控 Claude Code」
- 《Claude Code 工程化实战》第 23 讲「化零为整：Plugins 插件打包与分发」
- 《Claude Code 工程化实战》热点加餐「从 OpenClaw 到 OpenCode：拆解爆款 Agent 的设计密码与工程范式」
- 《Claude Code 工程化实战》热点加餐「Harness 架构深度解析」
- 《Claude Code 工程化实战》热点加餐「源码泄露事故带来的架构验证与工程启示」
- 《自进化 Agent 工程实战》第 4 讲「AGENTS.md：如何设计规则指导 Agent 未来行动」
- 《Agent 驾驭工程之美》第 5 讲「驾驭工程的六个最佳实践」
- 《Agent 驾驭工程之美》第 11 讲「指令文件腐化：AGENTS.md 越来越长，Agent 反而变笨了」
- 《Agent 驾驭工程之美》第 18 讲「环境漂移：为什么 Agent 昨天能跑，今天就不行了」
- 《Agent 驾驭工程之美》第 27 讲「Agent First Workspace：使用外部 Harness 的基准模式」
