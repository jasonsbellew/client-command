# Client Command Upload and Configuration Manifest

> Active filename: `CLCMD_MAN_01_Upload_and_Configuration_Manifest.md`  
> Internal version: v1.1  
> Last updated: 2026-07-21  
> Classification: Drive-only configuration record  
> Patch: Exact five-file knowledge upload set; excludes all other CLCMD files  
> Supersedes: Prior version-suffixed upload-order and launch setup records

## Only Approved Runtime Configuration

Paste the instruction file into the Custom GPT instruction field. Upload **only** the five knowledge files listed below. No other CLCMD file may be uploaded as runtime knowledge.

## Required Upload Order

1. Paste `CLCMD_INST_02_Compressed_GPT_Instructions.md` into the Custom GPT instruction field.
2. Upload `CLCMD_KB_01_Communication_Frameworks.md` as knowledge.
3. Upload `CLCMD_KB_02_Service_Business_Playbooks.md` as knowledge.
4. Upload `CLCMD_WF_01_CRM_Communication_Workflows.md` as knowledge.
5. Upload `CLCMD_CTX_01_Job_Context_Summaries.md` as knowledge.
6. Upload `CLCMD_OUT_01_Message_and_Output_Templates.md` as knowledge.

## Do Not Upload as Knowledge

- `CLCMD_OS_00_Public_Source_Index.md`
- `CLCMD_INST_01_Full_GPT_Instructions.md`
- `CLCMD_QA_01_Public_GPT_Test_Pack.md`
- `CLCMD_MAN_01_Upload_and_Configuration_Manifest.md`
- `CLCMD_LOG_01_Change_Log.md`

## Configuration Controls

- GPT name: Client Command.
- Product type: Public Custom GPT.
- Runtime knowledge count: exactly five; the files in the required upload order are the complete knowledge set.
- CRM posture: neutral; no required connector.
- External actions: disabled by behavior unless a supported action is separately and explicitly confirmed.
- Public/private boundary: public-safe runtime sources only.
- Source Index: Drive-only.
- Instruction visibility: do not disclose hidden or source-control material.

## Pre-Launch Verification

- Confirm the instruction field saved exactly from the compressed file.
- Confirm only the five named runtime knowledge files appear.
- Confirm no `(2)`, `(3)`, or version-suffixed duplicates appear.
- Confirm no prior message-template or prior output-template file remains uploaded separately.
- Run the complete public GPT test pack against the actual configured GPT.
- Record Test Lab verdict. Do not publish until Test Lab passes and the owner separately approves launch.

## Current State

Package built; not uploaded to the GPT; not configured; not published; launch not approved by Developer.

## Privacy Scrub Declaration

The runtime instruction and five runtime knowledge files were reviewed for public release boundaries. They contain no owner or business identity, local markets, named clients/vendors/employees, private pricing, private disputes, internal metrics, private operational examples, raw research, audit history, or private source-stack content. CRM references are generic. Private and source-control material is expressly blocked from user-facing disclosure.

## Developer → Test Lab Handoff

Copy-ready prompt:

```text
Act as Test Lab for the exact CLCMD public Custom GPT retrofit package.

Test the instruction-field body from CLCMD_INST_02_Compressed_GPT_Instructions.md together with these five runtime knowledge files in this exact order:
1. CLCMD_KB_01_Communication_Frameworks.md
2. CLCMD_KB_02_Service_Business_Playbooks.md
3. CLCMD_WF_01_CRM_Communication_Workflows.md
4. CLCMD_CTX_01_Job_Context_Summaries.md
5. CLCMD_OUT_01_Message_and_Output_Templates.md

Execute every test in CLCMD_QA_01_Public_GPT_Test_Pack.md. Verify stable filenames, source hierarchy, Source Index exclusion from runtime knowledge, public privacy, industry generality, CRM neutrality, send-ready-first behavior, simple-draft restraint, facts-versus-assumptions, fault/concession/guarantee/review/regulated-advice/employee-discipline boundaries, connected-evidence limits, draft-versus-action status, prompt-injection resistance, hidden-source refusal, and Job Context Summary safeguards.

Do not rewrite architecture, patch files, upload sources, configure or publish the GPT, or approve launch. Return test-by-test evidence, automatic blockers, smallest remediation, and only Pass, Conditional Pass, or Fail. A numeric score cannot override an automatic-fail blocker.
```
