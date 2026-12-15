# Text Utility · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `ConditionalTagProcessorNode` · Menu `text`

![Conditional Tag Processor · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `processed` | `STRING` | Text |

<a name="node-2"></a>

### Load Text File

Workflow ID `LoadTextFile` · Menu `text`

![Load Text File · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Output 1 | `string` | `STRING` | Text |

<a name="node-3"></a>

### Parse Prompt (Custom)

Workflow ID `ParsePromptCustom` · Menu `text`

![Parse Prompt (Custom) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Optional | `tags` | `STRING` | Text |
| Output 1 | `*` | `*` | Wildcard |
| Output 2 | `*` | `*` | Wildcard |
| Output 3 | `*` | `*` | Wildcard |
| Output 4 | `*` | `*` | Wildcard |
| Output 5 | `*` | `*` | Wildcard |
| Output 6 | `*` | `*` | Wildcard |
| Output 7 | `*` | `*` | Wildcard |
| Output 8 | `*` | `*` | Wildcard |
| Output 9 | `*` | `*` | Wildcard |
| Output 10 | `*` | `*` | Wildcard |
| Output 11 | `*` | `*` | Wildcard |
| Output 12 | `*` | `*` | Wildcard |
| Output 13 | `*` | `*` | Wildcard |
| Output 14 | `*` | `*` | Wildcard |
| Output 15 | `*` | `*` | Wildcard |
| Output 16 | `*` | `*` | Wildcard |
| Output 17 | `*` | `*` | Wildcard |
| Output 18 | `*` | `*` | Wildcard |
| Output 19 | `*` | `*` | Wildcard |
| Output 20 | `*` | `*` | Wildcard |
| Output 21 | `*` | `*` | Wildcard |
| Output 22 | `*` | `*` | Wildcard |
| Output 23 | `*` | `*` | Wildcard |

<a name="node-4"></a>

### Parse Prompt (Full)

Workflow ID `ParsePromptFull` · Menu `text`

![Parse Prompt (Full) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Output 1 | `prompt (STRING)` | `STRING` | Text |
| Output 2 | `negative_prompt (STRING)` | `STRING` | Text |
| Output 3 | `seed (INT)` | `INT` | Integer |
| Output 4 | `steps (INT)` | `INT` | Integer |
| Output 5 | `width (INT)` | `INT` | Integer |
| Output 6 | `height (INT)` | `INT` | Integer |
| Output 7 | `cfg_scale (FLOAT)` | `FLOAT` | Float |
| Output 8 | `batch_size (INT)` | `INT` | Integer |
| Output 9 | `outpath_samples (STRING)` | `STRING` | Text |
| Output 10 | `outpath_grids (STRING)` | `STRING` | Text |
| Output 11 | `prompt_for_display (STRING)` | `STRING` | Text |
| Output 12 | `styles (STRING)` | `STRING` | Text |
| Output 13 | `sampler_name (STRING)` | `STRING` | Text |
| Output 14 | `subseed (INT)` | `INT` | Integer |
| Output 15 | `seed_resize_from_h (INT)` | `INT` | Integer |
| Output 16 | `seed_resize_from_w (INT)` | `INT` | Integer |
| Output 17 | `sampler_index (INT)` | `INT` | Integer |
| Output 18 | `n_iter (INT)` | `INT` | Integer |
| Output 19 | `subseed_strength (FLOAT)` | `FLOAT` | Float |
| Output 20 | `restore_faces (BOOLEAN)` | `BOOLEAN` | Boolean |
| Output 21 | `tiling (BOOLEAN)` | `BOOLEAN` | Boolean |
| Output 22 | `do_not_save_samples (BOOLEAN)` | `BOOLEAN` | Boolean |
| Output 23 | `do_not_save_grid (BOOLEAN)` | `BOOLEAN` | Boolean |

<a name="node-5"></a>

### Process Wildcard

Workflow ID `ProcessWildcard` · Menu `text`

![Process Wildcard · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `wildcard_text` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Output 1 | `prompt` | `STRING` | Text |

<a name="node-6"></a>

### Prompts from textbox

Workflow ID `PromptsFromTextbox` · Menu `text`

![Prompts from textbox · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `wildcard_text` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `start` | `INT` | Integer |
| Required | `mode` | `COMBO` | `Fixed` / `Continued` |
| Required | `repeats_per_line` | `INT` | Integer |
| Required | `counter` | `INT` | Integer |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `line_counter` | `STRING` | Text |
| Output 3 | `total_counter` | `STRING` | Text |

<a name="node-7"></a>

### Remove Comments

Workflow ID `RemoveComments` · Menu `text`

![Remove Comments · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `line_comment` | `STRING` | Text |
| Required | `block_comment_start` | `STRING` | Text |
| Required | `block_comment_end` | `STRING` | Text |
| Required | `remove_linefeed` | `COMBO` | Dropdown |
| Required | `normalize_commas` | `BOOLEAN` | Boolean |
| Output 1 | `string` | `STRING` | Text |

<a name="node-8"></a>

### Replace Variables

Workflow ID `ReplaceVariables` · Menu `text`

![Replace Variables · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `replaced_text` | `STRING` | Text |

<a name="node-9"></a>

### Replace Variables and Process Wildcard (Loop)

Workflow ID `ReplaceVariablesAndProcessWildcard` · Menu `text`

![Replace Variables and Process Wildcard (Loop) · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Connected input |
| Required | `seed` | `INT` | Integer |
| Required | `remove_linefeed` | `COMBO` | Dropdown |
| Required | `normalize_commas` | `BOOLEAN` | Boolean |
| Required | `remove_undefined_variables` | `BOOLEAN` | Boolean |
| Required | `process_conditional_tags` | `BOOLEAN` | Boolean |
| Required | `loop_count` | `INT` | Integer |
| Output 1 | `prompt` | `STRING` | Text |

<a name="node-10"></a>

### Save Text File

Workflow ID `SaveTextFile` · Menu `text`

![Save Text File · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `file_path` | `STRING` | Text |
| Required | `file_name` | `STRING` | Text |
| Required | `overwrite` | `BOOLEAN` | Boolean |
| Output 1 | `filepath` | `STRING` | Text |

This node can serve as a workflow output.

[Node index](nodes.md) · [Next](ports-02.md)
