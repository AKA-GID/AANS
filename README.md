# AANS · Server naming conventions for cloud resources and VMs

**[0.3](https://github.com/AKA-GID/AANS/tree/v0.3) · Frozen draft · 2026-12-13** · ASTER × AXIOMA Naming Standard

English · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Documentation](https://aka-gid.github.io/AANS/)

**Did a server change jobs, or did someone replace it?** AANS gives a team three inventory fields to answer that question across snapshots. Start with one group of VMs. Keep existing hostnames, DNS records and provider IDs.

## One resource across three snapshots

Students used a VM for coursework. The team then assigned it to AI workloads. Later, an operator replaced the instance. Here is the history in one inventory.

| Event | Stable key | AANS label | Platform UID |
|---|---|---|---|
| Registration | `lab-caelis-07` | `caelis-or-sy-07` | `u17` |
| Role change | `lab-caelis-07` | `caelis-or-ae-07` | `u17` |
| Instance replacement | `lab-caelis-07` | `caelis-or-ae-07` | `u42` |

Use `lab-caelis-07` to find the resource’s history. The label changes first, then the UID. If the two VMs run side by side, give them separate keys. Include the source when reconciling different inventories.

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

## Input tokens for an AI handoff

AANS used **359 input tokens** in `o200k_base` across six fictional inventories containing 101 resources. The recipient knew the formats and rows could move.

| Same four fields | Tokens | AANS savings |
|---|---:|---:|
| Compact JSON objects | 1,761 | 79.6% |
| Grouped TOON | 397 | 9.6% |
| Table grouped by series | 373 | 3.8% |
| Table with the same choice of layouts | 359 | 0% |

In a [worked example with 60 similar VMs](docs/en/comparison.md), a shared role heading cut the series-first table from 62 tokens to 47. Grouping accounts for most of the savings. Sending a Russian format guide with each of the six inventories raised the AANS total to 887 tokens. The trial did not measure response time or accuracy.

## Should you adopt AANS?

**Already using Ansible inventory or a CMDB?** Keep it as the source of truth. If two teams need a shared export, try mapping their existing role fields to AANS when exporting. Compare the result with a plain export using agreed column names. Adopt AANS only if it reduces reconciliation work enough to justify maintaining that mapping. We have no evidence of that advantage yet.

**Try it** if operators regularly reconcile snapshots, use different names for the same service or hand off lists of similar machines. A shared vocabulary tells people which role comes first. The stable key connects snapshots. The packet rules give the recipient a way to check the IDs and roles.

**Keep your current scheme** if it already covers these needs. Each series has only 99 numbers per scope, including retired numbers. High turnover can exhaust them quickly.

**Pilot it on ten resources.** Have two colleagues assign roles independently. Review disagreements, compare two snapshots and reconstruct a shared list. Check every key and both roles. If decoding labels takes longer than the time saved during reconciliation, keep the full words.

Version 0.3 ships as documentation only. All examples are fictional.

[AI prompt](docs/en/ai.md) · [Expected answer](docs/en/ai.md#answer-check) · [Token costs](docs/en/people.md#token-costs) · [Format comparison](docs/en/comparison.md) · [Issues](https://github.com/AKA-GID/AANS/issues)
