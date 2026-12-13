# AANS · Server naming conventions for cloud resources and VMs

**0.3 · Working draft** · ASTER × AXIOMA Naming Standard

English · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Documentation](https://aka-gid.github.io/AANS/)

AANS labels describe a server’s role in an inventory. Store the label alongside the existing hostname and platform instance ID. This repository contains documentation only. All examples are fictional.

## Label structure

`series-primary[-secondary]-nn`

In `caelis-or-sy-07`, the ASTER series is `caelis` and the number is `07`. The first AXIOMA code gives the primary service. The optional second code qualifies it.

| Role order | Resource |
| --- | --- |
| `or-sy` (`compute education`) | VM that provides compute for coursework |
| `sy-or` (`education compute`) | Course platform with a built-in compute environment |

Assign each number from `01` to `99` only once per scope and series, across all environments and resource types. In scope `lab`, the logical key is `lab-caelis-07`. It stays the same when roles change.

[Codes and fields](docs/reference.md) · [Allocation and change history](docs/en/people.md) · [Development and production examples](docs/en/examples.md)

## Inventory packet

```text
lab dev vm
caelis compute education 01-03,07
```

The header specifies scope, environment and resource type. The row lists four VMs with the same roles, numbered `01`, `02`, `03` and `07`. Keep the gaps when expanding the range.

When comparing token counts for an AI request, include the format instructions. For a single request, a plain table can cost less.

[AI prompt](docs/en/ai.md) · [Expected answer](docs/en/ai.md#answer-check) · [Token costs](docs/en/people.md#token-costs) · [Format comparison](docs/en/comparison.md) · [Issues](https://github.com/AKA-GID/AANS/issues)
