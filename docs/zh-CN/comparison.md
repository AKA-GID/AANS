# AANS 在什么情况下更省词元

[首页](../../README.zh-CN.md) · [English](../en/comparison.md) · [Русский](../ru/comparison.md) · 简体中文 · [日本語](../ja/comparison.md)

**如果经常共享功能重复的资源清单，可以试用 AANS。** 把共同的功能对放在标题中，在下面列出各系列。如果团队已在使用分组表格，仅凭少量词元节省就改变流程并不划算。可以保留平台原名和 ID。

## 六份清单，共 101 个虚构资源

下表统计输入词元数，越少越好。接收方已了解所有格式，允许重排行。每份清单都包含一行 `lab dev vm`。

| 格式 | o200k_base | cl100k_base |
| --- | ---: | ---: |
| 完整名称 | 819 | 843 |
| JSON 对象 | 1761 | 1778 |
| TOON 对象 | 1143 | 1151 |
| TOON 字符串 | 735 | 752 |
| 分组 TOON | 397 | 398 |
| 按系列分组的表格 | 373 | 376 |
| 可选择分组方式的表格 | 359 | 362 |
| AANS | 359 | 362 |

与紧凑的 JSON 对象数组相比，两种编码均节省 79.6%。与分组 TOON 相比分别节省 9.6% 和 9.0%，与按系列分组的表格相比分别节省 3.8% 和 3.7%。大部分收益来自分组本身。

对照表采用相同的编号区间，每份清单从逐行写出各字段、按系列分组、按功能对分组三种方式中选择最短的形式。两种编码下，六份清单逐一与 AANS 持平。相差 14 个词元的结果只适用于固定按系列分组的表格。

## 不同场景的差距

| 场景 | 数量 | JSON 对象 | 分组 TOON | 按系列分组的表格 | AANS |
| --- | ---: | ---: | ---: | ---: | ---: |
| 单台 GPU 机器 | 1 | 24 | 14 | 11 | 10 |
| 每系列一台 | 6 | 109 | 54 | 50 | 44 |
| 主次功能互换 | 8 | 143 | 32 | 28 | 28 |
| 系列交错排列 | 48 | 823 | 127 | 122 | 116 |
| 多种功能 | 24 | 417 | 132 | 129 | 129 |
| 有缺号的归档清单 | 14 | 245 | 38 | 33 | 32 |

在 `o200k_base` 下，AANS 在四个场景中优于表格，两个场景持平。表格本身也是 AANS 的候选格式，因此表格最短时会出现平局。如果 48 台机器必须保持原始顺序，AANS 会从 116 个词元增加到 331 个。上表中的分组表格和分组 TOON 允许重排记录。

## 可以自行验证的优势场景

以下是另一个例子。60 台机器的功能对完全相同，数据未计入上述总数。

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

**在这个例子中，AANS 比按系列分组的表格节省 24.2% 的词元，比分组 TOON 节省 28.8%。**

使用 `o200k_base` 时，此数据包占 47 个词元，按系列分组的表格占 62 个。要还原表格，保留首行，然后每个系列单独写一行，在其下一行重复写入 `compute education 01-10`。保留相同首行并将表格主体各行编码为 TOON 字符串数组，共需 66 个词元。手工按功能分组也能达到 AANS 在此例中的效果。

将这 60 台虚拟机写成紧凑的 JSON 数组，字段名和功能会重复 60 次，在 `o200k_base` 下共需 1,017 个词元。用 47 个词元传递同样的字段，比这种 JSON 写法节省 **95.4%**。这个例子特意选用了功能完全相同的虚拟机。按功能分组的表格也只需 47 个词元。

<details>
<summary>依次复算 JSON、按系列分组和按功能分组的词元数</summary>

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

## 何时可以不用 AANS

六次独立请求中，如果仅 AANS 每次需要额外附上俄语说明，总数会增至 887 和 1,220 个词元。表格仍为 373 和 376。每次说明消耗 88 或 143 个词元。一次性精确查询可以先尝试直接筛选。嵌套数据和超出词表的字段适合使用通用格式。

## 测量方法与工具

首行和正文合并计数，用 LF 分行，末尾不加换行符。不计问题、消息封装和回答。对象数组使用下列四个字符串字段。分组 TOON 对按系列分组后的表格行进行编码。AANS 为每份清单选择最短的可还原格式。

`series` · `primary` · `secondary` · `id`

[tiktoken](https://github.com/openai/tiktoken) 0.14.0 · [@toon-format/toon](https://github.com/toon-format/toon) 4.4.0

本地原型支持名称校验、清单打包与还原、快照比对。首批计划公开名称校验器和命令行工具，发布日期尚未确定。仓库目前只提供文档。尚未证明 AANS 能加快响应、提高模型准确率或减少人为错误。
