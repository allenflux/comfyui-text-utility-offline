# ComfyUI-Text-Utility · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Conditional Tag Processor](#node-1) | `ConditionalTagProcessorNode` | 1 / 0 | `STRING` |
| [Load Text File](#node-2) | `LoadTextFile` | 2 / 0 | `STRING` |
| [Parse Prompt (Custom)](#node-3) | `ParsePromptCustom` | 1 / 1 | `*` |
| [Parse Prompt (Full)](#node-4) | `ParsePromptFull` | 1 / 0 | `STRING` · `INT` · `FLOAT` … |
| [Process Wildcard](#node-5) | `ProcessWildcard` | 2 / 0 | `STRING` |
| [Prompts from textbox](#node-6) | `PromptsFromTextbox` | 6 / 0 | `STRING` |
| [Remove Comments](#node-7) | `RemoveComments` | 6 / 0 | `STRING` |
| [Replace Variables](#node-8) | `ReplaceVariables` | 1 / 0 | `STRING` |
| [Replace Variables and Process Wildcard (Loop)](#node-9) | `ReplaceVariablesAndProcessWildcard` | 7 / 0 | `STRING` |
| [Save Text File](#node-10) | `SaveTextFile` | 4 / 0 | `STRING` |

<a name="node-1"></a>

### Conditional Tag Processor

工作流标识 `ConditionalTagProcessorNode`　·　菜单 `text`

```mermaid
flowchart LR
    N["Conditional Tag Processor"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["processed · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `processed` | `STRING` | 文本 |

<a name="node-2"></a>

### Load Text File

工作流标识 `LoadTextFile`　·　菜单 `text`

```mermaid
flowchart LR
    N["Load Text File"]
    A["file_path · STRING<br/>file_name · STRING"] -->|必填| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-3"></a>

### Parse Prompt (Custom)

工作流标识 `ParsePromptCustom`　·　菜单 `text`

```mermaid
flowchart LR
    N["Parse Prompt (Custom)"]
    A["text · STRING"] -->|必填| N
    B["tags · STRING"] -->|可选| N
    N -->|输出| Z["*<br/>*<br/>*<br/>*<br/>另有 19 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 可选 | `tags` | `STRING` | 文本 |
| 输出 1 | `*` | `*` | 通配类型 |
| 输出 2 | `*` | `*` | 通配类型 |
| 输出 3 | `*` | `*` | 通配类型 |
| 输出 4 | `*` | `*` | 通配类型 |
| 输出 5 | `*` | `*` | 通配类型 |
| 输出 6 | `*` | `*` | 通配类型 |
| 输出 7 | `*` | `*` | 通配类型 |
| 输出 8 | `*` | `*` | 通配类型 |
| 输出 9 | `*` | `*` | 通配类型 |
| 输出 10 | `*` | `*` | 通配类型 |
| 输出 11 | `*` | `*` | 通配类型 |
| 输出 12 | `*` | `*` | 通配类型 |
| 输出 13 | `*` | `*` | 通配类型 |
| 输出 14 | `*` | `*` | 通配类型 |
| 输出 15 | `*` | `*` | 通配类型 |
| 输出 16 | `*` | `*` | 通配类型 |
| 输出 17 | `*` | `*` | 通配类型 |
| 输出 18 | `*` | `*` | 通配类型 |
| 输出 19 | `*` | `*` | 通配类型 |
| 输出 20 | `*` | `*` | 通配类型 |
| 输出 21 | `*` | `*` | 通配类型 |
| 输出 22 | `*` | `*` | 通配类型 |
| 输出 23 | `*` | `*` | 通配类型 |

<a name="node-4"></a>

### Parse Prompt (Full)

工作流标识 `ParsePromptFull`　·　菜单 `text`

```mermaid
flowchart LR
    N["Parse Prompt (Full)"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["prompt (STRING) · STRING<br/>negative_prompt (STRING) · STRING<br/>seed (INT) · INT<br/>steps (INT) · INT<br/>另有 19 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 输出 1 | `prompt (STRING)` | `STRING` | 文本 |
| 输出 2 | `negative_prompt (STRING)` | `STRING` | 文本 |
| 输出 3 | `seed (INT)` | `INT` | 整数 |
| 输出 4 | `steps (INT)` | `INT` | 整数 |
| 输出 5 | `width (INT)` | `INT` | 整数 |
| 输出 6 | `height (INT)` | `INT` | 整数 |
| 输出 7 | `cfg_scale (FLOAT)` | `FLOAT` | 浮点数 |
| 输出 8 | `batch_size (INT)` | `INT` | 整数 |
| 输出 9 | `outpath_samples (STRING)` | `STRING` | 文本 |
| 输出 10 | `outpath_grids (STRING)` | `STRING` | 文本 |
| 输出 11 | `prompt_for_display (STRING)` | `STRING` | 文本 |
| 输出 12 | `styles (STRING)` | `STRING` | 文本 |
| 输出 13 | `sampler_name (STRING)` | `STRING` | 文本 |
| 输出 14 | `subseed (INT)` | `INT` | 整数 |
| 输出 15 | `seed_resize_from_h (INT)` | `INT` | 整数 |
| 输出 16 | `seed_resize_from_w (INT)` | `INT` | 整数 |
| 输出 17 | `sampler_index (INT)` | `INT` | 整数 |
| 输出 18 | `n_iter (INT)` | `INT` | 整数 |
| 输出 19 | `subseed_strength (FLOAT)` | `FLOAT` | 浮点数 |
| 输出 20 | `restore_faces (BOOLEAN)` | `BOOLEAN` | 布尔值 |
| 输出 21 | `tiling (BOOLEAN)` | `BOOLEAN` | 布尔值 |
| 输出 22 | `do_not_save_samples (BOOLEAN)` | `BOOLEAN` | 布尔值 |
| 输出 23 | `do_not_save_grid (BOOLEAN)` | `BOOLEAN` | 布尔值 |

<a name="node-5"></a>

### Process Wildcard

工作流标识 `ProcessWildcard`　·　菜单 `text`

```mermaid
flowchart LR
    N["Process Wildcard"]
    A["wildcard_text · STRING<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `wildcard_text` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `prompt` | `STRING` | 文本 |

<a name="node-6"></a>

### Prompts from textbox

工作流标识 `PromptsFromTextbox`　·　菜单 `text`

```mermaid
flowchart LR
    N["Prompts from textbox"]
    A["wildcard_text · STRING<br/>seed · INT<br/>start · INT<br/>mode · COMBO<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["prompt · STRING<br/>line_counter · STRING<br/>total_counter · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `wildcard_text` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `start` | `INT` | 整数 |
| 必填 | `mode` | `COMBO` | `Fixed` / `Continued` |
| 必填 | `repeats_per_line` | `INT` | 整数 |
| 必填 | `counter` | `INT` | 整数 |
| 输出 1 | `prompt` | `STRING` | 文本 |
| 输出 2 | `line_counter` | `STRING` | 文本 |
| 输出 3 | `total_counter` | `STRING` | 文本 |

<a name="node-7"></a>

### Remove Comments

工作流标识 `RemoveComments`　·　菜单 `text`

```mermaid
flowchart LR
    N["Remove Comments"]
    A["text · STRING<br/>line_comment · STRING<br/>block_comment_start · STRING<br/>block_comment_end · STRING<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `line_comment` | `STRING` | 文本 |
| 必填 | `block_comment_start` | `STRING` | 文本 |
| 必填 | `block_comment_end` | `STRING` | 文本 |
| 必填 | `remove_linefeed` | `COMBO` | 下拉选项 |
| 必填 | `normalize_commas` | `BOOLEAN` | 布尔值 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-8"></a>

### Replace Variables

工作流标识 `ReplaceVariables`　·　菜单 `text`

```mermaid
flowchart LR
    N["Replace Variables"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["replaced_text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `replaced_text` | `STRING` | 文本 |

<a name="node-9"></a>

### Replace Variables and Process Wildcard (Loop)

工作流标识 `ReplaceVariablesAndProcessWildcard`　·　菜单 `text`

```mermaid
flowchart LR
    N["Replace Variables and Process Wildcard (Loop)"]
    A["text · STRING<br/>seed · INT<br/>remove_linefeed · COMBO<br/>normalize_commas · BOOLEAN<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 接线输入 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `remove_linefeed` | `COMBO` | 下拉选项 |
| 必填 | `normalize_commas` | `BOOLEAN` | 布尔值 |
| 必填 | `remove_undefined_variables` | `BOOLEAN` | 布尔值 |
| 必填 | `process_conditional_tags` | `BOOLEAN` | 布尔值 |
| 必填 | `loop_count` | `INT` | 整数 |
| 输出 1 | `prompt` | `STRING` | 文本 |

<a name="node-10"></a>

### Save Text File

工作流标识 `SaveTextFile`　·　菜单 `text`

```mermaid
flowchart LR
    N["Save Text File"]
    A["text · STRING<br/>file_path · STRING<br/>file_name · STRING<br/>overwrite · BOOLEAN"] -->|必填| N
    N -->|输出| Z["filepath · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `file_path` | `STRING` | 文本 |
| 必填 | `file_name` | `STRING` | 文本 |
| 必填 | `overwrite` | `BOOLEAN` | 布尔值 |
| 输出 1 | `filepath` | `STRING` | 文本 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
