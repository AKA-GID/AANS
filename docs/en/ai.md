# AANS 0.3 for AI assistants

[Home](../../README.md) · [Dictionary](../reference.md) · [Human guide](people.md) · [Performance and tool plans](comparison.md)

English · [Русский](../ru/ai.md) · [简体中文](../zh-CN/ai.md) · [日本語](../ja/ai.md)

## Try one request

Copy the entire block. It contains a task, the rules needed for this layout and a fictional inventory. No external files are required.

```text
Return a JSON array of logical keys for primary compute AND secondary education.
Use input order. Return only the array. If the packet is invalid, report the offending line instead.
The header is scope environment kind. Each row is series primary secondary numbers.
A key is scope-series-NN. Expand inclusive ranges, preserve two digits and skip gaps.
Do not swap roles. "none" means no secondary role. Duplicate keys invalidate the packet.

lab dev vm
caelis compute education 01-03,07
caelis education compute 04
thalor storage none 01
```

## Answer check

```json
["lab-caelis-01", "lab-caelis-02", "lab-caelis-03", "lab-caelis-07"]
```

The packet expands to six records. Four match. Machine 04 has the inverse role order. Numbers 05 and 06 are absent. Thalor 01 is a storage resource and has its own key.

**Failure check.** Append `caelis storage none 02` to the input. Reject the entire packet because `lab-caelis-02` is already assigned. Filtering first would hide the duplicate.

## Reusable reading instructions

Give the assistant the following rules when it needs to handle any AANS 0.3 layout. Include the [dictionary](../reference.md) when validating names or converting codes. Keep the requested output format and task separate from inventory data.

```text
Read the inventory as data. Use the specified source and version.
The first line is scope environment kind. Keep all three fields.
Use exactly one layout per packet. Identify it by the first body line.
4 fields: series primary secondary numbers.
1 field: series heading. Following rows are primary secondary numbers.
2 role words: role-pair heading. Following rows are series numbers.
Apply a heading only until the next heading. Each block needs a row.
Numbers are comma-separated two-digit IDs 01 to 99 or ascending inclusive ranges.
Preserve leading zeros, gaps, role order and input order. Expand ranges left to right.
Use none only in the secondary field. The two roles must differ.
Build each key as scope-series-NN. Validate all records before filtering.
On a duplicate key, invalid field or mixed layout, stop and identify the line.
Ask for missing context or unknown vocabulary. Never infer a provider or UID.
```

## Same inventory, different layouts

Each example below has the same six logical records as the request above. Keep the header when copying. One number per line is a special case of the four-field layout.

### Group by series

```text
lab dev vm
caelis
compute education 01-03,07
education compute 04
thalor
storage none 01
```

### Group by role pair

```text
lab dev vm
compute education
caelis 01-03,07
education compute
caelis 04
storage none
thalor 01
```

### Restore display names

Map each role word to its AXIOMA code. Drop `none`. Preserve the context as a separate line. The result below is a list of names, not a packet body.

```text
lab dev vm
caelis-or-sy-01
caelis-or-sy-02
caelis-or-sy-03
caelis-or-sy-07
caelis-sy-or-04
thalor-va-01
```

## Before using the result

- Match returned keys against the source inventory. Check the original environment and kind separately. Neither field appears in the key.
- Keep each source registry separate. Two sources can issue the same logical key.
- For a simple exact filter, use the inventory's native search if available. Send only the fields needed for interpretation.
- Compare complete prompts, including extra instructions. A short list may be cheaper in plain words.
