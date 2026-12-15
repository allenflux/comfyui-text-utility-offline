# Text Utility · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Strings from textbox](#node-11) | `StringsFromTextbox` | 5 / 0 | `STRING` |
| [Strings to List](#node-12) | `StringsToList` | 2 / 0 | `STRING` |

<a name="node-11"></a>

### Strings from textbox

Workflow ID `StringsFromTextbox` · Menu `text`

![Strings from textbox · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `start` | `INT` | Integer |
| Required | `mode` | `COMBO` | `Fixed` / `Continued` |
| Required | `repeats_per_line` | `INT` | Integer |
| Required | `counter` | `INT` | Integer |
| Output 1 | `prompt` | `STRING` | Text |
| Output 2 | `line_counter` | `STRING` | Text |
| Output 3 | `total_counter` | `STRING` | Text |

<a name="node-12"></a>

### Strings to List

Workflow ID `StringsToList` · Menu `text`

![Strings to List · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `repeats_per_line` | `INT` | Integer |
| Output 1 | `prompts` | `STRING` | List |

[Node index](nodes.md) · [Previous](ports-01.md)
