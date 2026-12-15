# Text Utility

简体中文 · [English](README.en.md)

## 简介

把文本文件或多行输入整理成可批量使用的提示词。

**主要功能**

- 识别行注释和块注释，清理重复逗号
- 在提示词中展开变量和条件标签
- 用固定种子复现通配符的随机选择

<a name="catalog"></a>

[查看全部 12 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>批量展开提示词模板</summary>

将常用提示词写成带变量和注释的模板，批量生成时再替换变量、展开通配符。把最终文本写回文件，方便复查每次采样的实际输入。

相关节点　[Load Text File](docs-cn/ports-01.md#node-2) · [Remove Comments](docs-cn/ports-01.md#node-7) · [Replace Variables and Process Wildcard (Loop)](docs-cn/ports-01.md#node-9) · [Save Text File](docs-cn/ports-01.md#node-10)

![批量展开提示词模板](docs-cn/art/workflow.svg)

![Load Text File 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>删除行内块注释</summary>

从 `river/*masked*/stone` 中移除块注释，直接拼接两侧文字。

示例节点　[Remove Comments](docs-cn/ports-01.md#node-7)

![删除行内块注释](docs-cn/art/node-007.svg)

</details>

<details>
<summary>自定义提示词分段与输出</summary>

![自定义提示词分段与输出](doc/image/Parse_Prompt_Custom.png)

</details>

<details>
<summary>将每行文本按次数写入列表</summary>

![将每行文本按次数写入列表](doc/image/Strings_to_List.png)

</details>

## ComfyUI 工作流

[删除行内块注释 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/098-strip-comments.json)

预览文本应包含 `riverstone`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-text-utility-offline@1.6.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Parse Prompt (Full)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
