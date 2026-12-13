# When AANS helps

[Home](../../README.md) · English · [Русский](../ru/comparison.md) · [简体中文](../zh-CN/comparison.md) · [日本語](../ja/comparison.md)

**Try it if you repeatedly share lists of similar resources.** Put the shared role pair in a heading and list the series below. If a grouped table already works for your team, the small token difference alone is a weak reason to switch. Keep existing platform names and IDs.

## Six inventories · 101 fictional resources

Input tokens, lower is better. The receiver knows each format. Rows may move. Each inventory includes one `lab dev vm` header.

| Format | o200k_base | cl100k_base |
| --- | ---: | ---: |
| Full-word names | 819 | 843 |
| JSON objects | 1761 | 1778 |
| TOON objects | 1143 | 1151 |
| TOON strings | 735 | 752 |
| Grouped TOON | 397 | 398 |
| Grouped table | 373 | 376 |
| Table with a choice of layouts | 359 | 362 |
| AANS | 359 | 362 |

AANS used 79.6% fewer tokens than compact JSON objects on both encodings. The closer comparisons are grouped TOON (9.6% and 9.0% fewer) and a grouped table (3.8% and 3.7% fewer). Most of the savings come from grouping.

For each inventory, the flexible table takes the shortest of three layouts with the same ID ranges. It can repeat fields on each row, group by series or group by role pair. It matched AANS in every inventory on both encodings. The 14-token difference applies only to the fixed series-first table.

## Where the difference comes from

| Case | Size | JSON objects | Grouped TOON | Grouped table | AANS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Single GPU | 1 | 24 | 14 | 11 | 10 |
| One per series | 6 | 109 | 54 | 50 | 44 |
| Reversed roles | 8 | 143 | 32 | 28 | 28 |
| Interleaved series | 48 | 823 | 127 | 122 | 116 |
| Mixed roles | 24 | 417 | 132 | 129 | 129 |
| Sparse archive | 14 | 245 | 38 | 33 | 32 |

With `o200k_base`, AANS beat the table in four cases and tied in two. The table is one of the layouts AANS can choose, so a tie is expected when it is shortest. Keeping the original order of the 48-machine list raised AANS from 116 to 331 tokens. The grouped baselines above may reorder records.

## A favorable case you can reconstruct

This separate example has 60 machines, all with the same role pair. It is excluded from the totals.

```text
lab dev vm
compute education
aster 01-10
caelis 01-10
nerion 01-10
oryx 01-10
thalor 01-10
veyra 01-10
```

**24.2% fewer tokens than the series-first table and 28.8% fewer than grouped TOON** in this example.

With `o200k_base`, the packet costs 47 tokens. A series-first table uses 62. To reconstruct that table, keep the first line, then write each series on its own line followed by `compute education 01-10` on the next. Encoding those table lines as a TOON string array under the same header uses 66. A reader who groups by role manually can get the same benefit.

For these 60 VMs, a compact JSON array repeats the same field names and roles 60 times. It takes 1,017 tokens in `o200k_base`. The 47-token packet saves **95.4%** against that representation. This is a best-case illustration of repetition. A table grouped by role fits in the same 47 tokens.

<details>
<summary>Reproduce the counts for JSON, series-first and role-first layouts</summary>

```python
import json
import tiktoken

series = "aster caelis nerion oryx thalor veyra".split()
rows = [
    dict(series=s, primary="compute", secondary="education", id=f"{i:02}")
    for s in series for i in range(1, 11)
]
bodies = [
    json.dumps(rows, separators=(",", ":")),
    "\n".join(f"{s}\ncompute education 01-10" for s in series),
    "compute education\n" + "\n".join(f"{s} 01-10" for s in series),
]
for name in ("o200k_base", "cl100k_base"):
    enc = tiktoken.get_encoding(name)
    print(name, [len(enc.encode("lab dev vm\n" + body)) for body in bodies])
```

```text
o200k_base [1017, 62, 47]
cl100k_base [1027, 63, 48]
```

</details>

## When to skip it

For six independent requests with an extra Russian instruction sent only for AANS, its totals rose to 887 and 1,220 tokens. The table stayed at 373 and 376. The instruction costs 88 or 143 tokens per request. For one-off lookups, try a direct filter first. Use a general format for nested data or fields outside the AANS vocabulary.

## Method and tools

Count the header and body together with LF separators and no trailing newline. The question, chat wrapper and response are excluded. Object arrays use the four string fields below. Grouped TOON wraps the lines of the series-first table. AANS chooses the shortest reversible layout per inventory.

`series` · `primary` · `secondary` · `id`

[tiktoken](https://github.com/openai/tiktoken) 0.14.0 · [@toon-format/toon](https://github.com/toon-format/toon) 4.4.0

The local prototypes check names, pack and restore lists and compare snapshots. The name checker and CLI are planned first for public release. No date has been set. The repository currently ships documentation only. We have not established faster responses, better model accuracy or fewer human errors.
