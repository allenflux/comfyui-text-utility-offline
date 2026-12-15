# Text Utility · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### text

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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
