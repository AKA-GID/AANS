# AANS · 服务器与云资源命名规范

**0.3 · 工作草案** · ASTER × AXIOMA Naming Standard

[English](README.md) · [Русский](README.ru.md) · 简体中文 · [日本語](README.ja.md) · [在线文档](https://aka-gid.github.io/AANS/zh-cn/)

AANS 标签用于在资产台账中标明服务器的用途。请同时保留原有主机名和平台实例 ID。本仓库只提供文档，示例均为虚构数据。

## 名称结构

`series-primary[-secondary]-nn`

在 `caelis-or-sy-07` 中，`caelis` 是 ASTER 系列名，`07` 是编号。第一个 AXIOMA 代码表示主要功能，第二个代码可选，用于补充说明用途。

| 功能顺序 | 资源 |
| --- | --- |
| `or-sy` (`compute education`) | 为教学提供算力的虚拟机 |
| `sy-or` (`education compute`) | 内置计算环境的课程平台 |

同一命名空间内，同一系列的所有环境和资源类型共用 `01` 到 `99` 的编号，每个编号只能分配一次。在命名空间 `lab` 中，这台机器的逻辑键为 `lab-caelis-07`。功能变更时，逻辑键保持不变。

[代码与字段](docs/zh-CN/reference.md) · [编号分配与变更记录](docs/zh-CN/people.md) · [开发环境和生产环境的命名示例](docs/zh-CN/examples.md)

## 传递资源清单

```text
lab dev vm
caelis compute education 01-03,07
```

第一行指定命名空间、环境和资源类型。第二行列出四台功能相同的虚拟机，编号为 `01`、`02`、`03` 和 `07`。展开范围时保留编号间的空缺。

比较 AI 请求的词元数时，请计入格式说明。对于一次性请求，普通表格可能更省词元。

[AI 提示词](docs/zh-CN/ai.md) · [核对答案](docs/zh-CN/ai.md#核对答案) · [格式与词元数对比](docs/zh-CN/comparison.md) · [反馈问题](https://github.com/AKA-GID/AANS/issues)
