# mini-SWE-agent 架构与源码导读

本文基于 [v2.4.6 源码快照](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent)，文中源码路径从 `src/minisweagent/` 起算。测试路径从仓库根目录起算。

**理解这个项目，可以从一条命令的往返开始。** 用户提交任务后，运行脚本组装三个对象。Model 把模型回复解析成命令，Agent 决定何时执行，Environment 在指定工作区运行命令。Model 再把输出整理成下一轮能读懂的消息。读文件、改代码、运行测试都走这条路径。

## 1. 架构总览

![运行脚本组装 Agent、Model 和 Environment，Agent 调度模型查询与命令执行，轨迹供 Inspector 读取，批处理脚本另行收集提交物](../assets/architecture-zh.svg)

[打开架构图原图](../assets/architecture-zh.svg)

图中两组往返有不同的职责。**Model 负责消息格式，Environment 负责命令执行。** 两者通过 Agent 交换字典。更换模型接口时，环境仍然只需要能读懂 `action["command"]`。更换工作区时，模型仍然接收格式化后的观察消息。

| 阅读目标 | 源码入口 | 关键职责 |
| --- | --- | --- |
| 用最少代码跑通任务 | [run/hello_world.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/hello_world.py) | 直接创建 `LitellmModel`、`LocalEnvironment` 和 `DefaultAgent`，读取 `default.yaml` 的 Agent 配置 |
| 理解本地命令行 | [run/mini.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/mini.py) | 合并配置，补齐任务，调用三个工厂，启动 `agent.run()` |
| 理解组件如何配合 | [`__init__.py`](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/__init__.py) | 定义三个 `Protocol`，声明调用方依赖的方法，同时初始化全局配置路径并加载环境设置 |
| 追踪一轮执行 | [agents/default.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/agents/default.py) | 维护历史、步数、费用和时间，处理退出并保存轨迹 |
| 查看人工干预 | [agents/interactive.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/agents/interactive.py) | 复用默认循环，增加命令确认、手动输入、任务追加和终端输出 |
| 切换模型与环境 | [models/](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models)、[environments/](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments) | 解析实现类，分别处理模型协议和执行后端 |
| 排查配置覆盖 | [config/](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/config)、[utils/serialize.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/utils/serialize.py) | 定位 YAML、解析点号参数、递归合并字典 |
| 批量运行或浏览记录 | [run/benchmarks/](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/benchmarks)、[run/utilities/](https://github.com/dragonxia-ctrl/mini-swe-agent/tree/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/utilities) | 按实例调度，汇总提交物，管理配置，用 Inspector 浏览轨迹 |

## 2. 入口如何决定运行方式

[pyproject.toml](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/pyproject.toml) 定义了两组命令。第一组 `mini` 和 `mini-swe-agent` 共用一个 Typer 应用，`python -m minisweagent` 也进入这个应用。第二组 `mini-extra` 和 `mini-e` 由 [mini_extra.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/utilities/mini_extra.py) 根据子命令动态导入应用。

| 入口 | 默认配置 | Agent 与环境 | 主要产物 |
| --- | --- | --- | --- |
| `mini` | `mini.yaml` | `InteractiveAgent`，本地执行 | 全局配置目录下的 `last_mini_run.traj.json` |
| `mini-extra swebench-single` | `benchmarks/swebench.yaml` | 默认交互，按实例选择镜像 | `last_swebench_single_run.traj.json` |
| `mini-extra swebench` | `benchmarks/swebench.yaml` | `ProgressTrackingAgent`，默认 Docker | 实例轨迹和汇总文件 `preds.json` |
| `mini-extra programbench` | `benchmarks/programbench.yaml` | `ProgramBenchAgent`，默认 Docker | 实例轨迹和工作区归档 `submission.tar.gz` |

另外，`mini-extra config` 管理全局配置，`mini-extra inspect` 打开已有轨迹。两者都可以独立于任务循环使用。

### 配置如何生效

以 `mini -c mini.yaml -c agent.step_limit=5 -l 1 -t "检查测试失败原因"` 为例，沿着 [配置解析](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/config/__init__.py) 和 [合并逻辑](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/utils/serialize.py) 可以看到四个步骤。

1. **读取基础配置。** 一旦显式传入 `-c`，Typer 就使用指定列表。因此这里保留了第一个 `-c mini.yaml`，以获得系统和任务模板。文件依次从指定路径、`MSWEA_CONFIG_DIR`、内置配置目录及其 `extra`、`benchmarks` 子目录查找。
2. **覆盖局部字段。** 点号路径展开成嵌套字典。值优先按 JSON 解码，因此 `5` 是整数。多份配置从左向右合并，字典递归处理，列表和标量由后值替换。
3. **叠加 CLI 参数。** 这个例子最终有 `step_limit=5`、`cost_limit=1` 和指定任务。合并时跳过 `UNSET`，显式的 `0` 仍生效。注意 `mini` 的 `-o` 自带默认路径，该值也会参与最后一次覆盖。
4. **构建实例。** `get_model()`、`get_environment()`、`get_agent()` 支持注册短名或完整 Python 类路径。模型名依次取显式函数参数、配置、`MSWEA_MODEL_NAME`，缺失时抛错。未指定模型类时使用 `LitellmModel`。具体实现用 Pydantic 校验配置。

批量入口直接构建各自的 Agent 子类，所以在批处理配置里改 `agent_class` 无法替换这两个入口使用的类。更多配置示例见 [YAML 配置指南](yaml_configuration.md)。

## 3. 一次任务如何运行

下面以 `DefaultAgent` 的正常流程为例。一个 step 可以包含多条命令。图中的观察消息指模型在下一轮读取的命令执行结果。

```mermaid
sequenceDiagram
    participant R as 运行脚本
    participant A as DefaultAgent
    participant M as Model
    participant E as Environment
    R->>A: run(task)
    A->>A: 渲染模板并建立初始消息
    loop 最后一条消息的角色不是 exit
        A->>A: 检查预算并增加调用计数
        A->>M: query(messages)
        M-->>A: 回复包含 actions 和 cost
        A->>A: 记录回复与费用
        alt 普通动作
            loop 按原顺序执行
                A->>E: execute(action)
                E-->>A: 输出、返回码、异常信息
            end
            A->>M: format_observation_messages(...)
            M-->>A: 观察消息
            A->>A: 追加到 messages
        else 提交动作
            A->>E: execute(action)
            E-->>A: 抛出 Submitted
            A->>A: 追加 exit 消息
        end
        A->>A: finally 中调用 save()
    end
    A-->>R: 返回最后一条消息的 extra
```

### 从命令到消息

`run()` 先用 Jinja 的 `StrictUndefined` 渲染 `system_template` 和 `instance_template`。模板可读取配置、环境与模型提供的变量、累计费用、调用次数、耗时和任务参数。初始模板渲染发生在循环之前，缺少变量时可能还没有逐步保存的轨迹。

一次普通工具调用跨越三个边界。下面只保留定位问题需要的字段。

```json
{
  "action": {"command": "echo ready", "tool_call_id": "call0"},
  "environment_result": {"output": "ready\n", "returncode": 0, "exception_info": ""},
  "observation": {"role": "tool", "tool_call_id": "call0", "extra": {"raw_output": "ready\n", "returncode": 0}}
}
```

这里把三个阶段并排展示，实际运行中它们分别出现在模型消息的 `extra.actions`、`execute()` 的返回值和新追加的观察消息中。`tool_call_id` 将结果与原调用配对。环境只消费命令，配对和消息格式由模型适配器处理。

**本地验证示例。** 用仓库内的 `DeterministicToolcallModel` 配合 `DefaultAgent` 和 `LocalEnvironment`，第一轮返回 `echo ready` 与 `echo checked`，第二轮只输出提交标记。轨迹中的角色顺序为

```text
system → user → assistant → tool → tool → assistant → exit
```

这里有 **2 次模型调用、3 条命令、2 条普通观察**。最后一条命令触发 `Submitted`，默认 Agent 直接进入退出处理。把步数上限改为 1 后，第一轮的两条命令都会执行，第二次查询前才以 `LimitsExceeded` 退出。

### 退出和异常

[exceptions.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/exceptions.py) 中的 `InterruptAgentFlow` 携带要追加的消息。默认循环会检查最后一条消息的 `role`。这解释了为什么一次中断既可能结束任务，也可能给模型一次纠正机会。

| 事件 | 处理与结果 |
| --- | --- |
| 命令返回非零状态或本地命令超时 | 普通失败保留返回码。本地超时返回 `-1`、可用的部分输出和异常信息，模型可据此继续 |
| 模型输出无法解析 | `FormatError` 带回纠错消息，Agent 补记已产生的费用。默认连续 3 次以 `RepeatedFormatError` 退出，完整成功的一步会清零计数 |
| 到达步数或费用上限 | 下次查询前触发 `LimitsExceeded`。交互终端可以重新设置额度，非交互运行按退出消息结束 |
| 到达总时长上限 | 下次查询前触发 `TimeExceeded`，交互模式也直接结束。运行中的单条命令另受环境超时控制 |
| 本地或 Docker 命令成功且首个非空行是 `COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT` | 环境抛出 `Submitted`，其余行构成 `submission`。交互模式可在确认退出时追加任务 |
| step 内出现其他未处理的普通异常 | 记录异常类型、文本与调用栈，执行保存，并向调用方重新抛出异常 |

费用检查会允许最后一次查询的实际花费超过剩余额度。步数统计的是 Agent 发起的模型查询次数，模型内部重试不会单独增加这个计数。独立任务应新建 Agent，当前实现的 `run()` 会重建消息列表，费用、调用次数和起始时间则在构造时初始化。

## 4. 组件的职责与扩展边界

### Agent 负责控制流程

`DefaultAgent.step()` 的核心是 `execute_actions(self.query())`。子类可以只覆盖某个环节。交互版在 `query()` 支持人工输入，在 `execute_actions()` 确认命令，在 `add_messages()` 打印消息。批量版 `ProgressTrackingAgent` 在 `step()` 开头报告进度，再调用父类。

| 交互模式 | 动作来源与确认方式 |
| --- | --- |
| `confirm` | 模型生成命令，只要有一条未匹配白名单，就整批询问。拒绝意见作为用户消息进入历史 |
| `human` | 用户直接输入命令，当前命令无需发起模型查询 |
| `yolo` | 模型命令直接执行。退出确认由独立的 `confirm_exit` 控制 |

交互版用 `finally` 保留已完成动作的观察。工具调用格式化器会为缺少结果的动作补充占位信息。因此排查用户拒绝或提交时，应同时查看中断消息和退出状态，单看占位记录中的 `returncode=-1` 可能误判。

### Model 负责外部协议和内部动作之间的转换

[模型工厂](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/__init__.py) 注册 LiteLLM、OpenRouter、Portkey、Requesty 等实现。以 [LitellmModel](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/litellm_model.py) 为例，发送前剔除内部 `extra`，处理缓存标记和消息顺序，收到回复后计算费用、更新进程内的 `GLOBAL_MODEL_STATS`，再解析动作。解析失败时，错误消息仍会携带响应和费用。

| 协议 | 动作来源 | 返回给模型的观察 |
| --- | --- | --- |
| [Chat 工具调用](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/utils/actions_toolcall.py) | 解析一个或多个 `bash` 工具调用，检查 JSON 参数和 `command` 字段 | `role=tool`，用 `tool_call_id` 关联 |
| [Responses API](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/utils/actions_toolcall_response.py) | 从 `output` 中筛选 `function_call`，把调用标识映射到内部动作 | `type=function_call_output`，用 `call_id` 关联 |
| [纯文本](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/utils/actions_text.py) | 用正则表达式提取恰好一条命令 | `role=user` 的观察消息 |

[请求重试](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/utils/retry.py) 与格式纠错分属两个层次。前者用 Tenacity 重试可恢复的请求错误，后者把解析问题交给下一轮模型处理。多模态输入也在适配层处理，例如 [openai_multimodal.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/utils/openai_multimodal.py) 可以把匹配标签转换为文本与图片内容块。

[确定性模型](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/test_models.py) 能按预设顺序返回消息，适合离线验证循环。[roulette.py](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/models/extra/roulette.py) 还提供随机或轮换选择模型的实验实现。当前两个轮换类均缺少主循环调用的 `format_message()` 和 `format_observation_messages()`，直接接入前需要补齐接口。

### Environment 负责执行与工作区生命周期

| 后端 | 执行方式 | 使用时要核对的条件 |
| --- | --- | --- |
| [local](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/local.py) | 每个动作通过 `subprocess.Popen(shell=True)` 启动宿主 shell，合并标准输出与错误输出 | 命令会影响宿主文件。Windows 上的默认 shell 可能无法解释提示词中的 Bash 语法 |
| [docker](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/docker.py) | 初始化时启动容器，后续用 `docker exec` 运行命令 | 同一容器保留文件。工作目录、解释器和传入环境变量由配置决定 |
| [singularity](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/singularity.py) | 构建可写沙箱目录，再用 `exec` 执行 | 需要可用的容器运行时和沙箱目录 |
| [bubblewrap](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/extra/bubblewrap.py) | 以 `bwrap` 包装命令，绑定工作目录 | 文件可见范围取决于挂载参数 |
| [swerex_docker](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/extra/swerex_docker.py)、[swerex_modal](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/extra/swerex_modal.py) | 通过 SWE-ReX 部署和执行 | 核对对应后端的可选依赖与部署设置 |
| [contree](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/environments/extra/contree.py) | 用 ConTree SDK 创建镜像会话并执行命令 | 核对会话配置和镜像来源 |

本地和 Docker 都为每个动作启动新进程。上一次 `cd` 或临时设置的环境变量通常不会延续到下一次动作，写入同一工作区的文件则能保留。需要固定目录时，优先设置 `environment.cwd`。

## 5. 批量任务的并发、交付与续跑

两个批量入口都用 `ThreadPoolExecutor` 分配实例。每个实例各自构造模型、环境和 Agent，多个线程共享进度管理器和进程内的模型统计。单个实例里的动作仍按顺序执行。

```mermaid
flowchart TD
    I["加载数据集并筛选实例"] --> F{"已有产物且未要求重跑？"}
    F -->|是| K["跳过该实例"]
    F -->|否| W["线程池分配实例"]
    W --> S["SWE-bench 的实例任务"]
    W --> P["ProgramBench 的实例任务"]
    S --> A["运行 Agent 并读取 submission"]
    P --> B["运行 Agent 并打包工作区"]
    A --> J["加锁更新 preds.json"]
    B --> T["导出 submission.tar.gz"]
    A --> H["保存实例轨迹并汇报退出状态"]
    B --> H
```

| 关键差异 | [SWE-bench](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/benchmarks/swebench.py) | [ProgramBench](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/benchmarks/programbench.py) |
| --- | --- | --- |
| 输入 | 从 `datasets` 读取实例，以 `problem_statement` 为任务 | 通过 `programbench` 加载实例，将整个 `instance` 注入模板 |
| 默认工作区 | `/testbed`，按实例解析镜像，可运行初始化命令 | `/workspace`，按实例选择镜像，默认配置关闭容器网络 |
| 默认预算 | 250 步，费用上限 3，单命令超时 60 秒 | 1000 步，费用上限关闭，总时长 6 小时，单命令超时 180 秒 |
| 提交内容 | [模板](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/config/benchmarks/swebench.yaml) 要求在完成标记之后输出补丁。脚本把 `submission` 写为 `model_patch` | [模板](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/config/benchmarks/programbench.yaml) 使用完成标记。脚本在收尾阶段打包工作区，借助容器复制命令导出归档 |
| 保存轨迹 | Agent 已构造时，在收尾阶段写实例轨迹 | 为每个实例指定逐步保存路径，并在序列化时去掉冗余的 `raw_output` |
| 默认跳过条件 | `preds.json` 中已有该实例 ID | 实例目录下已有 `submission.tar.gz` |

**已有产物不能证明任务成功。** SWE-bench 可能写入空补丁，ProgramBench 也会在 Agent 已创建但执行报错时尝试导出工作区。检查失败实例时，先看 `exit_statuses_*.yaml` 和对应轨迹，再核实补丁或归档内容。需要重跑时可先用 `--filter` 限定实例，再使用 `--redo-existing`。

实现上有两个边界。SWE-bench 的文件锁只协调同一进程内的线程，多个独立进程共用输出目录可能互相覆盖。ProgramBench 的 `copy_submission()` 直接依赖 `container_id` 和 `config.executable`，因此只实现通用的 `Environment.execute()` 还不足以支持归档。

## 6. 怎样读轨迹和定位问题

`DefaultAgent.run()` 返回退出消息的 `extra`，通常包含 `exit_status` 和 `submission`。`save()` 则合并 Agent、模型、环境和调用方的额外信息。它在每轮的 `finally` 中被调用，有路径才会把完整 JSON 写入文件。当前轨迹格式为 `mini-swe-agent-1.1`。

| 排查问题 | 先看哪里 | 如何判断 |
| --- | --- | --- |
| 为什么停止 | `info.exit_status`、最后一条消息的 `extra` | 区分完成、超限、连续格式错误和异常。意外异常可能带有调用栈 |
| 模型实际要求执行什么 | 模型消息的 `extra.actions` | 按动作顺序和调用标识关联观察，确认有无人工拒绝 |
| 为什么模型只看到了部分输出 | 观察消息的 `content` 和 `extra.raw_output` | `mini.yaml` 在输出达到 10000 字符时改为展示首尾各 5000 字符。原始输出仍可能保存在轨迹中 |
| 为何费用和命令条数对不上 | `info.model_stats.api_calls`、`instance_cost` | 一次调用可生成多条动作，解析失败也可能产生费用 |
| 同一任务为何结果不同 | `info.config`、`info.mini_version` | 比较组件类型、模板、工作目录、镜像和预算，再检查运行环境差异 |

[Inspector](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/src/minisweagent/run/utilities/inspector.py) 使用 Textual，可打开单个轨迹或递归查找目录内的 `*.traj.json`，按步骤浏览历史。轨迹可能包含原始命令输出、任务文本、模型响应和配置，分享前需要检查敏感数据。只截断发给模型的文本无法保证轨迹已经脱敏。

## 7. 修改项目时从哪里开始

| 想要改变的行为 | 最小修改范围 | 对应测试入口 |
| --- | --- | --- |
| 提示词、观察长度、预算 | 先调整对应入口使用的 YAML，核对模板变量和覆盖顺序 | [配置解析](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/config/test_init.py)、[SWE-bench 模板](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/config/test_swebench_template.py) |
| 新增模型接口 | 实现 `Model` 方法，保留动作与费用字段，验证错误响应也能序列化 | [工具解析](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/models/test_actions_toolcall.py)、[格式错误持久化](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/models/test_format_error_response_persistence.py) |
| 更换命令后端 | 实现 `execute()`、`get_template_vars()`、`serialize()`，验证超时、提交标记和资源清理 | [本地环境](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/environments/test_local.py)、[Docker 环境](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/environments/test_docker.py) |
| 调整交互或预算策略 | 继承 `DefaultAgent`，按需要覆盖 `query()`、`execute_actions()` 或 `step()` | [默认循环](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/agents/test_default.py)、[人工交互](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/agents/test_interactive.py) |
| 新增基准任务 | 在 `run/benchmarks/` 定义实例装配、提交物和跳过条件，向 `mini_extra.py` 注册子命令 | [SWE-bench](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/run/test_swebench.py)、[ProgramBench](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/run/test_programbench.py)、[轨迹保存](https://github.com/dragonxia-ctrl/mini-swe-agent/blob/04d809ceab9df28f9adaed044884180159172930/tests/run/test_save.py) |

这套架构把模型差异和环境差异限制在各自的适配器内，代价是跨组件数据主要靠字典约定。扩展时，最有价值的验证是跑完一条完整路径，确认动作能执行、观察能进入下一轮、退出原因和提交物能从轨迹与输出目录中找回。
