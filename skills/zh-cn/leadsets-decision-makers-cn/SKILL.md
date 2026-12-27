---
name: leadsets-decision-makers-cn
description: 当需要找出某家公司的决策人时使用：输入一个公司域名，借助 Leadsets B2B 数据，返回最可能购买你产品的人员排名列表，包含交易角色、匹配原因和邮箱状态。
license: MIT
---

# 查找公司决策人（Leadsets）

输入一个公司域名和一句关于你销售什么的描述，返回一份简短的排名列表，列出最可能签字、推动或影响采购的人，并说明每个人入选的原因。适合正在跟进目标客户、需要找到关键的三到十个人而不是全部员工的创始人、销售和 GTM 工程师。

## 准备工作

- 在你的智能体中连接 Leadsets MCP 服务器：`https://mcp.leadsets.ai`（[设置说明](https://www.leadsets.ai/docs/mcp)），或使用 Leadsets API 密钥调用 REST API。
- 一个 Leadsets 账户。免费套餐包含 1,000 条免费信息补全和 100 条免费搜索记录，无需银行卡（[免费注册](https://www.leadsets.ai/signup)）。

## 使用场景

- "我们做收入预测软件，northwind.co 应该找谁谈？"
- "找出 stackfold.io 的决策人。"
- 收到一个只有域名的目标客户，需要在外联前确定采购团队。

## 输入

- **公司域名**：例如 parcelry.co。如果用户只给公司名，请询问域名，不要猜测。
- **你销售什么**：一句话描述产品或采购团队，用于选择职能和级别。缺少时只问一次。
- **数量**（可选）：默认 10，单个客户最多 25。
- **输出位置**（可选）：默认在对话中以表格返回，也可以输出 CSV。

## Instructions（操作说明）

按下面的步骤依次执行。

## 步骤

1. **确认客户和采购方**：把用户销售的产品转化为搜索条件：一到两个职能（revenue、marketing、engineering、product、ops、finance、hr）、级别（c_level、vp、head、director、manager）和几个可能的职位名称。
2. **检查额度** · `get_usage`：确认剩余额度足够；如果免费额度快用完或窗口已满，先告诉用户剩余数量和重置时间。
3. **了解公司** · `enrich_company`：读取公司名称、行业和人数区间。少于 50 人时搜索 c_level 和 head；50 到 500 人时加入 vp 和 director；更大的公司再加入 director 和 manager。如果返回 404 not_found，请用户核对域名。
4. **试探条件** · `search_people`：用 `limit: 1` 调用一次，确认结果属于正确的公司。如果为空，放宽一级级别或改用职位名称。
5. **获取采购团队** · `search_people`：使用相同条件，`limit` 约为目标数量的 1.5 倍（最多 100），`include_company: false`，`include_emails: true`。遇到 429 时按 Retry-After 等待并重试一次。
6. **排序**：为每个人标注交易角色：经济决策人（掌握预算）、推动者（日常使用该产品的团队负责人）或影响者（相邻职能或级别较低）。按交易角色、级别、职位匹配度和邮箱状态排序，并为每个人写一行原因。
7. **交付结果**：返回前 N 名的表格或 CSV，说明找到多少人、剔除多少人及原因，以及哪些角色没有找到人选。

## 返回前检查

- 每个人的公司域名与输入域名一致。
- 按 person_id 或姓名加职位去重。
- 邮箱状态按返回值原样显示：verified、catch-all 或 unknown，不要把未确认的邮箱标为已验证。
- 如果没有找到经济决策人，如实说明。

## 输出

排名表格，列为：rank、full_name、title、seniority、function、deal_role、why_ranked、match_reasons、email、email_status、email_checked_at。CSV 文件名为 decision-makers-<domain>.csv。

## 费用与限制

`enrich_company` 使用 1 条信息补全记录。`search_people` 每返回一个人使用 1 条搜索记录，`include_emails: true` 时每个返回的邮箱使用 1 条信息补全记录。`get_usage` 免费。搜索为空不消耗记录。

## Do not use（不适用场景）

- 不要用它跨多家公司搜索；它一次只处理一个公司域名。
- 未经用户确认，不要用它发送外联消息或写入 CRM。

## 不包含的功能

- 不会对每个联系人调用 `enrich_person` 或 `verify_email`。
- 不会搜索给定域名以外的公司，也不会为缺失的角色编造人员。
- 未经用户确认，不会发送外联消息或写入 CRM。

来源：[leadsets/leadsets-skills](https://github.com/leadsets/leadsets-skills/tree/main/skills/decision-makers-at-company)（MIT）。
