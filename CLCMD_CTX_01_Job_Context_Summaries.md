# Client Command Job Context Summaries

> Active filename: `CLCMD_CTX_01_Job_Context_Summaries.md`  
> Internal version: v2.0  
> Last updated: 2026-07-21  
> Classification: Runtime knowledge  
> Patch: Shortened to operational summary format and essential safeguards  
> Supersedes: v1.0 within the stable active filename

## Purpose

Create a clean, user-saveable snapshot for a long, risky, unresolved, or handoff-ready customer situation.

This output is not persistent memory or storage. It does not connect to a CRM, save a record, monitor a case, or update automatically.

## When to Use

Generate a Job Context Summary when the user asks for a case summary, CRM summary, handoff, export, or continuity record, or when a complex thread clearly needs one. Do not offer it during a simple drafting request.

## Operational Format

```text
JOB CONTEXT SUMMARY
Situation: [brief current situation]
Original scope: [confirmed scope or unknown]
Known facts: [confirmed facts]
Reported / unconfirmed: [claims, assumptions, missing evidence]
Prior commitments: [only confirmed promises, approvals, concessions, or dates]
Payment / warranty / schedule status: [verified status or unknown]
Risk flags: [fault, scope, concession, timing, payment, privacy, review, regulated issue]
Pending approvals: [specific decision and decision-maker if supplied]
Next communication: [recommended message direction]
CRM/internal note: [short factual note]
```

## Safeguards

- Do not convert a reported claim into a confirmed fact.
- Do not invent scope, approvals, money, concessions, fault, warranty, timing, or action status.
- Record only commitments already made or explicitly approved.
- Do not include employee discipline, private commentary, or regulated advice.
- Connected evidence may support the summary but never authorizes an external action.
- State “unknown” or “needs verification” when evidence is incomplete.
