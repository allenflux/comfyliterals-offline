# ComfyLiterals · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `Checkpoint` · Menu `List Stuff`

![Checkpoint · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `literal` | `STRING` | Text |
| Output 1 | `Selected Checkpoints` | `*` | List |

<a name="node-2"></a>

### Lora

Workflow ID `Lora` · Menu `List Stuff`

![Lora · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `literal` | `STRING` | Text |
| Output 1 | `Selected Loras` | `*` | List |

<a name="node-3"></a>

### Float

Workflow ID `Float` · Menu `Literals`

![Float · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Number` | `STRING` | Text |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-4"></a>

### Int

Workflow ID `Int` · Menu `Literals`

![Int · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Number` | `STRING` | Text |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-5"></a>

### Operation

Workflow ID `Operation` · Menu `Literals`

![Operation · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `A Type` | `COMBO` | Dropdown |
| Required | `B Type` | `COMBO` | Dropdown |
| Required | `Operation` | `COMBO` | Dropdown |
| Optional | `A - Int` | `INT` | Connected input |
| Optional | `A - Float` | `FLOAT` | Connected input |
| Optional | `B - Int` | `INT` | Connected input |
| Optional | `B - Float` | `FLOAT` | Connected input |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `FLOAT` | `FLOAT` | Float |

<a name="node-6"></a>

### String

Workflow ID `KepStringLiteral` · Menu `Literals`

![String · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `String` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-7"></a>

### String

Workflow ID `String` · Menu `Literals`

![String · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `String` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md)
