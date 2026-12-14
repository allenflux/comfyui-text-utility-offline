# ComfyUI-Text-Utility · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Strings from textbox](#node-11) | `StringsFromTextbox` | 5 / 0 | `STRING` |
| [Strings to List](#node-12) | `StringsToList` | 2 / 0 | `STRING` |

<a name="node-11"></a>

### Strings from textbox

工作流标识 `StringsFromTextbox`　·　菜单 `text`

```mermaid
flowchart LR
    N["Strings from textbox"]
    A["text · STRING<br/>start · INT<br/>mode · COMBO<br/>repeats_per_line · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>line_counter · STRING<br/>total_counter · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `start` | `INT` | 整数 |
| 必填 | `mode` | `COMBO` | `Fixed` / `Continued` |
| 必填 | `repeats_per_line` | `INT` | 整数 |
| 必填 | `counter` | `INT` | 整数 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `line_counter` | `STRING` | 文本 |
| 输出 3 | `total_counter` | `STRING` | 文本 |

<a name="node-12"></a>

### Strings to List

工作流标识 `StringsToList`　·　菜单 `text`

```mermaid
flowchart LR
    N["Strings to List"]
    A["text · STRING<br/>repeats_per_line · INT"] -->|必填| N
    N -->|输出| Z["prompts · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `repeats_per_line` | `INT` | 整数 |
| 输出 1 | `prompts` | `STRING` | 列表 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
