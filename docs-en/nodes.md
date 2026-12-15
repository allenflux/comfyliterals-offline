# ComfyLiterals · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### List Stuff

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Checkpoint](ports-01.md#node-1) | `Checkpoint` | 1 / 0 | `*` |
| [Lora](ports-01.md#node-2) | `Lora` | 1 / 0 | `*` |

<a name="group-2"></a>

### Literals

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Float](ports-01.md#node-3) | `Float` | 1 / 0 | `FLOAT` |
| [Int](ports-01.md#node-4) | `Int` | 1 / 0 | `INT` |
| [Operation](ports-01.md#node-5) | `Operation` | 3 / 4 | `INT` · `FLOAT` |
| [String](ports-01.md#node-6) | `KepStringLiteral` | 1 / 0 | `STRING` |
| [String](ports-01.md#node-7) | `String` | 1 / 0 | `STRING` |
