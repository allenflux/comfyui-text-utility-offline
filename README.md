<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Text Utility · 批量替换提示词变量并展开通配符"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/098-strip-comments.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把文本文件或多行输入整理成可批量使用的提示词。支持移除注释、替换变量、展开通配符和处理条件标签，解析后的文本还可写回文件。

## 使用示例

![加载提示词文件 → 去掉文本注释 → 替换变量并展开通配符 → 保存处理后的文本](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.6.5**　·　**12** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-text-utility-offline@1.6.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Conditional Tag Processor**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Conditional Tag Processor](docs-cn/ports-01.md#node-1) | `ConditionalTagProcessorNode` | 1 / 0 | `STRING` |
| [Load Text File](docs-cn/ports-01.md#node-2) | `LoadTextFile` | 2 / 0 | `STRING` |
| [Parse Prompt (Custom)](docs-cn/ports-01.md#node-3) | `ParsePromptCustom` | 1 / 1 | `*` |
| [Parse Prompt (Full)](docs-cn/ports-01.md#node-4) | `ParsePromptFull` | 1 / 0 | `STRING` · `INT` · `FLOAT` … |
| [Process Wildcard](docs-cn/ports-01.md#node-5) | `ProcessWildcard` | 2 / 0 | `STRING` |
| [Prompts from textbox](docs-cn/ports-01.md#node-6) | `PromptsFromTextbox` | 6 / 0 | `STRING` |
| [Remove Comments](docs-cn/ports-01.md#node-7) | `RemoveComments` | 6 / 0 | `STRING` |
| [Replace Variables](docs-cn/ports-01.md#node-8) | `ReplaceVariables` | 1 / 0 | `STRING` |
| [Replace Variables and Process Wildcard (Loop)](docs-cn/ports-01.md#node-9) | `ReplaceVariablesAndProcessWildcard` | 7 / 0 | `STRING` |
| [Save Text File](docs-cn/ports-01.md#node-10) | `SaveTextFile` | 4 / 0 | `STRING` |
| [Strings from textbox](docs-cn/ports-02.md#node-11) | `StringsFromTextbox` | 5 / 0 | `STRING` |
| [Strings to List](docs-cn/ports-02.md#node-12) | `StringsToList` | 2 / 0 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-text-utility-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Text-Utility](https://github.com/watarika/ComfyUI-Text-Utility) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
