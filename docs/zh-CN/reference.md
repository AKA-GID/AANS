# AANS 0.3 速查表

[首页](../../README.zh-CN.md) · [使用指南](people.md) · [AI 助手指南](ai.md) · [性能对比与工具计划](comparison.md)

[English](../reference.md) · [Русский](../reference.md) · 简体中文 · [日本語](../ja/reference.md)

## ASTER

注册时选定系列。下列用途仅供命名参考，实际部署位置请查看台账。

| 系列 | 用途参考 |
| --- | --- |
| `aster` | 控制中心 |
| `veyra` | 网络网关 |
| `caelis` | 云端 |
| `nerion` | 计算集群 |
| `thalor` | 存储 |
| `oryx` | 灾备基础设施 |

## AXIOMA

名称中使用代码，传输时使用完整单词。元素名可帮助记忆代码。

| 代码 | 元素名 | 传输用词 | 含义 |
| --- | --- | --- | --- |
| `or` | Orvium | `compute` | 计算 |
| `va` | Valeron | `storage` | 存储 |
| `ne` | Nexarium | `network` | 网络 |
| `ae` | Aetheron | `ai` | 人工智能 |
| `ke` | Kervium | `security` | 安全 |
| `sy` | Sylion | `education` | 教育 |
| `te` | Tervion | `testing` | 测试 |
| `ar` | Archeon | `archive` | 归档 |
| `ve` | Vexion | `management` | 管理 |
| `el` | Elvarium | `monitoring` | 监控 |
| `so` | Solvium | `automation` | 自动化 |
| `ny` | Nyxeron | `research` | 实验研究 |

`none` 只能出现在数据包的辅助功能字段。`thalor storage none 01` 对应的名称是 `thalor-va-01`。

## 上下文

| 字段 | 允许的值 |
| --- | --- |
| 命名空间 | 1 至 24 个小写英文字母 `a` 至 `z` |
| 环境 | `dev` 开发、`test` 测试、`stage` 预发布、`prod` 生产、`lab` 实验 |
| 类型 | `host` 物理服务器、`vm` 虚拟机、`ws` 工作站、`net` 网络设备、`vol` 卷、`db` 数据库、`svc` 服务、`cl` 集群、`job` 作业 |
| 编号 | `01` 至 `99`，固定两位 |

字段之间使用一个半角空格。每行一条记录，名称用小写字母，数据包中不留空行。另行提供台账来源和版本。
