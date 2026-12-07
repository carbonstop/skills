---
name: pcf-modeling
description: 使用碳阻迹 Carbon Agent 创建产品碳足迹（PCF / product carbon footprint）模型，或按任务编号查询建模进度、估算结果和模型链接。适用于已经有物料、能耗或工艺清单，希望按指定核算单位和生命周期边界开展产品碳足迹快速建模的场景。
---

# 碳阻迹产品碳足迹建模

使用已通过 Carbon Agent OAuth 授权的远程 MCP 连接器。连接地址为 `https://gateway.carbonstop.com/mcp/pcf-modeling`，传输方式为 Streamable HTTP。创建模型需要 `pcf.model.create`，查询任务需要 `pcf.model.read`。若宿主未连接，说明连接地址及所需权限，并引导用户在宿主完成授权。

## 创建模型

1. 确认产品名称、核算数量和单位、生命周期边界，以及物料和能耗的数据口径。优先从用户已有资料提取，并核对用量是单件还是整批。只在缺少会影响建模的信息时补问，保留地区、年份、工艺和数据缺口等适用条件。
2. 摘要列出将提交的数据和假设，经用户确认后调用 `create_pcf_quick_model`。如果用户已经明确确认了这些输入并要求提交，可直接执行。工具会创建并保存建模任务。
3. 传入 `productName`、`amount`（正数）、`unit`、`lifecycleScope` 和每次提交唯一的 `idempotencyKey`。边界取 `cradle_to_gate`（原料获取到出厂）或 `cradle_to_grave`（包含使用及废弃处置），沿用已确认的边界。用 `content` 传入文字清单和核算口径。若用户选择 Carbon Agent 中已获授权的附件，可通过 `files` 传入其真实 `fileId` 和 `name`。
4. 记录返回的 `taskId`。同一笔提交超时且尚未取得任务编号时，重试须使用原 `idempotencyKey` 和原参数。有任务编号后用进度查询跟踪。收到 `PRODUCT_EXISTS` 时告知用户已有同名产品，请用户确认产品名称后再提交。

## 查询进度与结果

用 `get_pcf_model_status` 查询指定的 `taskId`。从当前会话的真实工具回执取任务编号，或者使用用户给出的编号。只要求用户补充当前缺失的编号。

- `RUNNING` 时先回报任务编号，按返回的 `retryAfterSeconds` 等待后查询。到达宿主的等待上限时，告知当前状态并保留任务编号，以便继续查询。
- `COMPLETED` 时，使用返回的 `totalKgCO2e` 汇报对应核算数量的总排放量，并带上单位、边界和 `warnings`。有阶段结果时可列出关键排放阶段。总量为空或缺失时，说明当前未返回数值。用返回的 `agentUrl` 添加「在 Carbon Agent 查看模型」链接。
- `FAILED` 时回报任务编号和 `errorCode`。优先确认失败原因，避免反复提交同一建模任务。
- 遇到 `401` 时检查当前连接器授权，遇到 `403` 时核对权限及组织空间。排查时可提供错误码和请求 ID，并将凭证留在宿主的授权流程中。
