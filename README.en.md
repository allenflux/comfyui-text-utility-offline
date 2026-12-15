# Text Utility

[简体中文](README.md) · English

## About

Prepare reusable prompts from text files or multiline input. Remove comments, substitute variables, expand wildcards, and save the processed text.

**Features**

- Line and block comment removal with comma cleanup
- Variable expansion and conditional tags in prompts
- Reproducible wildcard choices with a fixed seed

<a name="catalog"></a>

[Browse all 12 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Expand prompt templates from a file</summary>

1. Load a prompt file.
2. Strip comments from the text.
3. Substitute variables and expand wildcards.
4. Save the processed prompts.

Nodes · [Load Text File](docs-en/ports-01.md#node-2) · [Remove Comments](docs-en/ports-01.md#node-7) · [Replace Variables and Process Wildcard (Loop)](docs-en/ports-01.md#node-9) · [Save Text File](docs-en/ports-01.md#node-10)

![Expand prompt templates from a file (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Text File wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Strip an inline block comment</summary>

Remove the block comment from `river/*masked*/stone` and join the surrounding text.

Example node · [Remove Comments](docs-en/ports-01.md#node-7)

![Strip an inline block comment](docs-cn/art/node-007.svg)

</details>

<details>
<summary>Parse a prompt into custom output fields</summary>

![Parse a prompt into custom output fields](doc/image/Parse_Prompt_Custom.png)

</details>

<details>
<summary>Repeat each line in a string list</summary>

![Repeat each line in a string list](doc/image/Strings_to_List.png)

</details>

## ComfyUI workflow

[Strip an inline block comment · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/098-strip-comments.json)

The preview should contain `riverstone`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-text-utility-offline@1.6.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Parse Prompt (Full)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
