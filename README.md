# ComfyLiterals

简体中文 · [English](README.en.md)

## 简介

把整数、浮点数、文本、Checkpoint 和 LoRA 名称放在画布上统一管理。

**主要功能**

- 在画布上定义整数、浮点数和文本常量
- 同一运算同时输出整数和浮点数
- 将基础模型与 LoRA 名称作为参数传递

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按倍数计算图像宽度</summary>

把常用数值、文本和模型名放在画布上，供多个分支共用。计算图像宽度时，将原始宽度乘以缩放比例，再连接整数输出。

相关节点　[Int](docs-cn/ports-01.md#node-4) · [Float](docs-cn/ports-01.md#node-3) · [Operation](docs-cn/ports-01.md#node-5)

![按倍数计算图像宽度](docs-cn/art/workflow.svg)

![Int 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>整数与浮点数相乘</summary>

用 `A*B` 将整数 `-7` 与浮点数 `2.25` 相乘，保留小数部分。

示例节点　[Operation](docs-cn/ports-01.md#node-5)

![整数与浮点数相乘](docs-cn/art/node-005.svg)

</details>

## ComfyUI 工作流

[整数与浮点数相乘 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/139-mixed-literal-product.json)

预览文本应包含 `-15.75`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyliterals-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Operation`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyliterals-offline

Offline-ready, memory-guarded repackaging of [ComfyLiterals](https://github.com/M1kep/ComfyLiterals) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
