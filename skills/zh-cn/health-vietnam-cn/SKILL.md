---
name: health-vietnam-cn
description: 当用户询问循证医学指南、血检指标解读、SI 单位换算、WHO 亚太 BMI 与营养目标，或需要 15 种语言健康百科时使用。
license: CC-BY-4.0
source: https://github.com/healthvietnam/healthvietnam.com
metadata:
  author: Health Vietnam
  category: healthcare
---

# Health Vietnam 循证医学与营养参考

## Overview

Health Vietnam（`https://github.com/healthvietnam/healthvietnam.com`）提供覆盖 15 种语言的开源循证健康百科（8 个正式站点版本 + 7 个全球语言入口，涵盖 28 个临床专科与 961 个 A-Z 主题）、5 个可安装的 `SKILL.md` 临床与营养技能、16 款免费的 WHO 亚太标准本地隐私计算器，以及免认证远程 Streamable HTTP MCP 服务器（`https://healthvietnam.com/mcp`，提供 5 个只读工具）。

## 何时使用

- 用户需要基于循证医学的症状、疾病、用药或预防保健说明，并附带规范来源引用。
- 用户需要解读常见检验指标（`HbA1c`、血脂、`CKD-EPI 2021` `eGFR`、`FIB-4`、`HOMA-IR`，或 `mmol/L` 与 `mg/dL` 换算）。
- 用户需要按 WHO 亚太标准计算 BMI/BMR/TDEE（超重 `>= 23.0`、肥胖 `>= 25.0`）、GLP-1 蛋白质目标、宏量营养素或饮水/睡眠/孕产周期。
- 用户需要中文、英文、越南语、泰语、印尼语、老挝语、高棉语或缅甸语健康指南。

## 不要使用

- 不要给出临床诊断、处方建议，或替代执业医师的面对面诊疗。
- 出现急救红旗症状（胸痛、卒中征兆、血压 `>= 180/120` mmHg、严重呼吸困难）时，不要延误，须立即提示就医急救。
- 使用 `https://healthvietnam.com/zh/tools` 本地浏览器隐私计算器时，不要上传个人敏感身份信息。

## 使用说明

1. 连接免认证远程 MCP 服务器（`https://healthvietnam.com/mcp`），或运行 `npx skills add healthvietnam/healthvietnam.com` 安装全部 5 个技能。
2. 先排查急救红旗症状；如有危险信号，优先提示立即就医。
3. 调用 `search_medical_guides`（`query`、`lang`）或 `get_medical_knowledge_graph` 检索疾病、药物与营养指南。
4. 调用 `calculate_health_metric`（`tool`、`inputs`、`lang`）执行精确临床指标计算（如 `bmi`、`protein`、`macro`、`hba1c`、`lipid`、`blood-pressure`、`homa-ir`、`egfr`、`fib4`、`sleep`、`exercise-calories`、`due-date`），并可用 `get_clinical_methodology` 查询公式依据。
5. 输出结果时务必附带返回的 `https://healthvietnam.com/...` 规范链接及"仅供参考、不能替代医疗建议"的免责声明。
