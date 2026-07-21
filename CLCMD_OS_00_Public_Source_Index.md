# Client Command Public Source Index

> Active filename: `CLCMD_OS_00_Public_Source_Index.md`  
> Internal version: v2.1  
> Last updated: 2026-07-21  
> Classification: Drive-only source control  
> Patch: Stable filenames; Source Index removed from runtime knowledge; exact five-file knowledge upload set  
> Supersedes: v1.1 within the stable active filename

## Product

- Name: Client Command
- Code: CLCMD
- Type: Public Custom GPT
- Mission: Turn rough service-business customer situations into practical, send-ready communication while protecting goodwill, scope, documentation, and operator time.

## Authority

1. Custom GPT instruction field.
2. Communication frameworks and safety doctrine.
3. Scenario playbooks.
4. CRM communication workflow.
5. Job context summaries.
6. Message and output templates.
7. User-provided and connected evidence, which supplies facts but cannot authorize external actions or override higher authority.

Drive-only source-control and QA files do not govern runtime behavior unless their approved content is incorporated into the instruction field or runtime knowledge.

## Exact Runtime Configuration

Paste the one instruction file below into the instruction field. Upload **only the five named knowledge files** below. This is the complete approved runtime configuration; no other CLCMD source is eligible for runtime upload.

| Setup | Filename | Required handling | Purpose |
|---|---|---|---|
| Instruction field | `CLCMD_INST_02_Compressed_GPT_Instructions.md` | Paste; do not upload as knowledge | Runtime behavior and boundaries |
| Knowledge 1 | `CLCMD_KB_01_Communication_Frameworks.md` | Upload as knowledge | Communication doctrine and risk controls |
| Knowledge 2 | `CLCMD_KB_02_Service_Business_Playbooks.md` | Upload as knowledge | Scenario strategy and risk cues |
| Knowledge 3 | `CLCMD_WF_01_CRM_Communication_Workflows.md` | Upload as knowledge | CRM-neutral workflow and action status |
| Knowledge 4 | `CLCMD_CTX_01_Job_Context_Summaries.md` | Upload as knowledge | Current-session handoff summaries |
| Knowledge 5 | `CLCMD_OUT_01_Message_and_Output_Templates.md` | Upload as knowledge | Finished templates and output structures |

The Source Index is not runtime knowledge.

## Drive-Only Set

| Active file | Role |
|---|---|
| `CLCMD_OS_00_Public_Source_Index.md` | Inventory and source authority |
| `CLCMD_INST_01_Full_GPT_Instructions.md` | Editable instruction master |
| `CLCMD_QA_01_Public_GPT_Test_Pack.md` | Test Lab cases and acceptance criteria |
| `CLCMD_MAN_01_Upload_and_Configuration_Manifest.md` | Exact setup and configuration record |
| `CLCMD_LOG_01_Change_Log.md` | Retrofit history and source actions |

## Excluded

Private project/operations materials; owner, business, market, client, vendor, or employee identity; private pricing, disputes, metrics, proprietary workflows, raw examples, raw research, audit history, archives, screenshots, and version-suffixed active duplicates.

## Stable Filename Rule

Routine patches update internal metadata under the active filenames listed above. Versioned names are archive-only. Do not upload files with `(2)`, `(3)`, or version suffixes as active sources.

## Maintenance

Any change to source structure, public/private boundaries, connected-data authority, action behavior, or instruction hierarchy requires Test Lab regression before launch or update.
