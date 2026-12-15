# ComfyLiterals

[简体中文](README.md) · English

## About

Keep numbers, text, checkpoint names and LoRA selections on the canvas. Calculate integer and floating-point values for downstream inputs.

**Features**

- Define integer, floating-point and text constants on the canvas
- Get integer and floating-point results from one operation
- Pass checkpoint and LoRA names as inputs

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Calculate a scaled image width</summary>

1. Enter two values.
2. Select the multiplication operation.
3. Use the integer result.
4. Connect it to image width.

Nodes · [Int](docs-en/ports-01.md#node-4) · [Float](docs-en/ports-01.md#node-3) · [Operation](docs-en/ports-01.md#node-5)

![Calculate a scaled image width (Chinese diagram)](docs-cn/art/workflow.svg)

![Int wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Multiply mixed numeric types</summary>

The `A*B` operation multiplies the integer `-7` by the float `2.25` and retains the fractional part.

Example node · [Operation](docs-en/ports-01.md#node-5)

![Multiply mixed numeric types](docs-cn/art/node-005.svg)

</details>

## ComfyUI workflow

[Multiply mixed numeric types · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/139-mixed-literal-product.json)

The preview should contain `-15.75`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyliterals-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Operation`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
