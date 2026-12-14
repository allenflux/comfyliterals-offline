# ComfyLiterals · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Checkpoint](#node-1) | `Checkpoint` | 1 / 0 | `*` |
| [Lora](#node-2) | `Lora` | 1 / 0 | `*` |
| [Float](#node-3) | `Float` | 1 / 0 | `FLOAT` |
| [Int](#node-4) | `Int` | 1 / 0 | `INT` |
| [Operation](#node-5) | `Operation` | 3 / 4 | `INT` · `FLOAT` |
| [String](#node-6) | `KepStringLiteral` | 1 / 0 | `STRING` |
| [String](#node-7) | `String` | 1 / 0 | `STRING` |

<a name="node-1"></a>

### Checkpoint

工作流标识 `Checkpoint`　·　菜单 `List Stuff`

![Checkpoint · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `literal` | `STRING` | 文本 |
| 输出 1 | `Selected Checkpoints` | `*` | 列表 |

<a name="node-2"></a>

### Lora

工作流标识 `Lora`　·　菜单 `List Stuff`

![Lora · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `literal` | `STRING` | 文本 |
| 输出 1 | `Selected Loras` | `*` | 列表 |

<a name="node-3"></a>

### Float

工作流标识 `Float`　·　菜单 `Literals`

![Float · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Number` | `STRING` | 文本 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-4"></a>

### Int

工作流标识 `Int`　·　菜单 `Literals`

![Int · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Number` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### Operation

工作流标识 `Operation`　·　菜单 `Literals`

![Operation · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `A Type` | `COMBO` | 下拉选项 |
| 必填 | `B Type` | `COMBO` | 下拉选项 |
| 必填 | `Operation` | `COMBO` | 下拉选项 |
| 可选 | `A - Int` | `INT` | 接线输入 |
| 可选 | `A - Float` | `FLOAT` | 接线输入 |
| 可选 | `B - Int` | `INT` | 接线输入 |
| 可选 | `B - Float` | `FLOAT` | 接线输入 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### String

工作流标识 `KepStringLiteral`　·　菜单 `Literals`

![String · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `String` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-7"></a>

### String

工作流标识 `String`　·　菜单 `Literals`

![String · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `String` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
