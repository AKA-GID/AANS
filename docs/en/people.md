# AANS 0.3 for people

[Home](../../README.md) · [Dictionary](../reference.md) · [AI handoff](ai.md) · [Performance and tool plans](comparison.md)

English · [Русский](../ru/people.md) · [简体中文](../zh-CN/people.md) · [日本語](../ja/people.md)

## Start with one lab

Imagine a lab that gives students virtual machines for exercises. It also runs a course platform that can execute examples. Both involve computing and education. The service people rely on determines which role comes first.

| Resource | Label | What a user would miss during an outage |
| --- | --- | --- |
| Student VM | `caelis-or-sy-01` | Compute for a class |
| Course platform VM | `caelis-sy-or-04` | The course itself |
| VM serving files | `thalor-va-01` | Access to files |

### Assign a name

Use `series-primary[-secondary]-nn`. Brackets mark an optional part. Omit the brackets in actual names.

1. Choose a stable scope for the inventory, such as `lab`. Record the environment and kind separately.
2. Select an ASTER series from the [dictionary](../reference.md). Reuse the series of an existing group when appropriate.
3. Pick one primary AXIOMA code. Add a different secondary code only if it helps someone distinguish the resource. If the machine does several unrelated jobs, keep additional details in the inventory.
4. Reserve a two-digit number within **scope + series** across all environments, providers and kinds. Check active and retired entries first. One registrar or a database uniqueness constraint prevents concurrent allocations.
5. Record the label, logical key, native name and provider's instance ID together. Keep the original name if the platform requires it.

Do not reissue retired numbers. At 99, allocate a new scope for new resources. If that happens regularly, prefer a catalog with a larger identifier space.

### Make hard choices explicit

For a GPU lab, ask who consumes the service. A VM rented to students for coursework can be `or-sy`. A compute pool dedicated to model workloads can be `or-ae`. A model inference service can use `ae` alone. Record audience, hardware and workload as separate attributes if all three matter.

## Preserve identity across changes

A label describes the current service. The logical key `scope-series-nn` survives a role change. The platform UID identifies a particular instance when the source guarantees that property.

| Event | Logical key | Label | Platform UID |
| --- | --- | --- | --- |
| Registered | `lab-caelis-01` | `caelis-or-sy-01` | `u17` |
| Assigned to AI workloads | `lab-caelis-01` | `caelis-or-ae-01` | `u17` |
| Replaced in place | `lab-caelis-01` | `caelis-or-ae-01` | `u42` |

If two independently addressable VMs coexist, assign different keys. When merging inventories, qualify each key with its source. A duplicated key deserves review even when the displayed roles differ.

For a manual comparison, put the source and scope on the first line. Each subsequent row holds environment, kind, UID, native name and AANS label.

```text
cluster1 lab
dev vm u17 vm-lab-01 caelis-or-sy-01
prod vm u22 vm-prod-02 caelis-or-ae-02
```

Compare snapshots only within the same source and scope. Stop on duplicate keys, duplicate UIDs or a UID moving to a different key. Investigate missing rows before inferring deletion. Keep a history of label changes so earlier reports remain searchable.

## Hand a list to an assistant

Take the inventory at a single point in time. Keep one source, scope, environment and kind per packet. Strip private notes and unnecessary identifiers. A compact packet preserves the selected fields only. Keep the original inventory for reconciliation.

```text
lab dev vm
caelis compute education 01-03,07
caelis education compute 04
thalor storage none 01
```

This packet has six records. The two instances numbered 01 belong to different series. For an exact lookup, filter by the primary and secondary fields. Searching for the characters `or` also matches `thalor`.

If row order matters, keep it and check the expanded sequence. Otherwise compare the set of keys **and their roles** after expansion. A matching count alone can hide a substituted ID. See the [worked example](ai.md#answer-check).

## Token costs

A small trial used 101 fictional resources in six packets. Each packet had the header `lab dev vm`. The table shows total input tokens measured with tiktoken 0.14.0, excluding the question, message wrapper and answer. Reordering was allowed.

| Representation | o200k_base | cl100k_base |
| --- | ---: | ---: |
| One full-word name per line | 819 | 843 |
| Table grouped by series with ranges | 373 | 376 |
| Shortest valid AANS layout for each packet | 359 | 362 |
| Same AANS packets with a Russian instruction sent six times | 887 | 1,220 |

Most savings came from grouping. AANS saved just 14 tokens relative to the grouped table in either encoding. The last row charges only AANS for an extra instruction of 88 or 143 tokens per packet. It illustrates the cost of teaching a format. The prompt in the AI guide is a separate example.

For your own trial, compare the exact input you would send, verify returned keys and measure time to a correct answer. These counts do not establish lower latency, fewer human errors or better model accuracy.

## Pilot checklist

- [ ] Two people independently classified the same resources and resolved disagreements.
- [ ] No key collisions, duplicate UIDs or missing numbers appeared during transfer.
- [ ] The recipient passed the [answer check](ai.md#answer-check) including gaps and reversed roles.
- [ ] The full request justifies the extra format instructions for this task.
