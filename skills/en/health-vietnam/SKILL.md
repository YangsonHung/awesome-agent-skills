---
name: health-vietnam
description: Use when the user asks about evidence-based medical guides, routine lab values, SI unit conversions, WHO Asia-Pacific BMI or nutrition targets, or 15-language health resources.
license: CC-BY-4.0
source: https://github.com/healthvietnam/healthvietnam.com
metadata:
  author: Health Vietnam
  category: healthcare
---

# Health Vietnam Clinical & Nutrition Reference

## Overview

Health Vietnam (`https://github.com/healthvietnam/healthvietnam.com`) combines an open 15-language evidence-based health directory (8 live site editions and 7 global reference gateways across 28 specialties and 961 A-Z topics) with 5 installable `SKILL.md` skills, 16 free WHO Asia-Pacific browser-private calculators, and a zero-auth Remote Streamable HTTP MCP server at `https://healthvietnam.com/mcp` exposing 5 read-only clinical tools.

## When to Use

- The user wants evidence-based explanations for symptoms, conditions, medications, or preventive care with canonical source citations.
- The user wants routine lab values interpreted (`HbA1c`, lipids, `CKD-EPI 2021` `eGFR`, `FIB-4`, `HOMA-IR`, or `mmol/L` to `mg/dL` conversions).
- The user wants WHO Asia-Pacific BMI/BMR/TDEE (`>= 23.0` overweight, `>= 25.0` obesity), GLP-1 protein targets, macro/fiber splits, or hydration/sleep/pregnancy calculations.
- The user needs health resources across `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`.

## Do Not Use

- Do not diagnose medical conditions, prescribe medications, or replace in-person clinical judgment.
- Do not delay urgent care when emergency red flags appear (chest pain, stroke signs, blood pressure `>= 180/120` mmHg, severe shortness of breath).
- Do not upload personal patient identifiers when using local browser-private tools on `https://healthvietnam.com/en/tools`.

## Instructions

1. Connect the zero-auth Remote MCP server (`https://healthvietnam.com/mcp`) or install the full 5-skill bundle via `npx skills add healthvietnam/healthvietnam.com`.
2. Screen first for emergency red flags and instruct immediate emergency care if present.
3. Call `search_medical_guides` (`query`, `lang`) or `get_medical_knowledge_graph` for grounded condition, drug, and nutrition guides.
4. Call `calculate_health_metric` (`tool`, `inputs`, `lang`) for exact clinical calculations (`bmi`, `protein`, `macro`, `hba1c`, `lipid`, `blood-pressure`, `homa-ir`, `egfr`, `fib4`, `sleep`, `exercise-calories`, `due-date`) and `get_clinical_methodology` for formula provenance.
5. Always cite the returned canonical `https://healthvietnam.com/...` URL and include an informational-only disclaimer.
