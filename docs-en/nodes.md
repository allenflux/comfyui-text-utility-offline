# Text Utility · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### text

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Conditional Tag Processor](ports-01.md#node-1) | `ConditionalTagProcessorNode` | 1 / 0 | `STRING` |
| [Load Text File](ports-01.md#node-2) | `LoadTextFile` | 2 / 0 | `STRING` |
| [Parse Prompt (Custom)](ports-01.md#node-3) | `ParsePromptCustom` | 1 / 1 | `*` |
| [Parse Prompt (Full)](ports-01.md#node-4) | `ParsePromptFull` | 1 / 0 | `STRING` · `INT` · `FLOAT` … |
| [Process Wildcard](ports-01.md#node-5) | `ProcessWildcard` | 2 / 0 | `STRING` |
| [Prompts from textbox](ports-01.md#node-6) | `PromptsFromTextbox` | 6 / 0 | `STRING` |
| [Remove Comments](ports-01.md#node-7) | `RemoveComments` | 6 / 0 | `STRING` |
| [Replace Variables](ports-01.md#node-8) | `ReplaceVariables` | 1 / 0 | `STRING` |
| [Replace Variables and Process Wildcard (Loop)](ports-01.md#node-9) | `ReplaceVariablesAndProcessWildcard` | 7 / 0 | `STRING` |
| [Save Text File](ports-01.md#node-10) | `SaveTextFile` | 4 / 0 | `STRING` |
| [Strings from textbox](ports-02.md#node-11) | `StringsFromTextbox` | 5 / 0 | `STRING` |
| [Strings to List](ports-02.md#node-12) | `StringsToList` | 2 / 0 | `STRING` |
