# AANS · Server naming conventions for infrastructure teams

**0.3 · Working draft** · ASTER × AXIOMA Naming Standard

English · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Documentation](https://aka-gid.github.io/AANS/)

AANS helps small teams name servers, keep track of virtual machines and share infrastructure inventories with AI assistants. Keep your existing hostnames and add AANS labels in a spreadsheet or asset register.

[Server naming examples for development and production](docs/en/examples.md)

[服务器命名规范与云资源命名示例](README.zh-CN.md) · [サーバーの命名規則とホスト名の付け方](README.ja.md)

| [For people →](docs/en/people.md) | [For AI →](docs/en/ai.md) | [Reference →](docs/reference.md) |
| --- | --- | --- |
| Name a resource and track changes | Copy a prompt and check the answer | Look up series, roles and context fields |

## Read one name

`caelis-or-sy-07` is the seventh numbered member of the Caelis series. It provides compute for education.

| `caelis` | `or` | `sy` | `07` |
| --- | --- | --- | --- |
| ASTER series | Primary service | Optional specialization | Instance number |

**Order matters.** A student VM that provides computing power gets `or-sy`. A course platform with a built-in computing environment gets `sy-or`. The two serve different needs.

## Share a list

Four machines in one development environment can travel in two lines.

```text
lab dev vm
caelis compute education 01-03,07
```

The header supplies scope, environment and resource type. The second line expands to **01, 02, 03 and 07**. Gaps are intentional. The words let a new reader interpret the list without learning the codes first.

The logical key of the last machine is `lab-caelis-07`. Keep that key when its role changes. Keep the platform's own identifier separately to tell whether a machine was replaced.

## When to use it

Try AANS for a teaching lab, a homelab or a small inventory with repeating roles. Keep native IDs and labels for platform operations. For a one-off question, a plain table may take fewer tokens once you include the instructions.

This repository contains **guides only**. All examples use fictional resources. No installation is required.

**Where AANS helps.** On 48 machines with repeating roles, the list took 116 tokens versus 127 for grouped TOON and 122 for a grouped table. This assumes a known format and reorderable rows (`o200k_base`). With the original order preserved, AANS used 331 tokens.

**Next tools.** A naming checker and a CLI for packing and restoring lists are the first planned public tools. Local prototypes exist. No public release date has been set.

[Performance and tool plans](docs/en/comparison.md)

[Token costs and limits](docs/en/people.md#token-costs) · [AI answer check](docs/en/ai.md#answer-check) · [Report an ambiguous example](https://github.com/AKA-GID/AANS/issues)
