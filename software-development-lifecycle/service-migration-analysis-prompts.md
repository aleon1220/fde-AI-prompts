# Service Migration Lift & Shift Multi-File Analysis

> **Domain:** 1. Engineering, SDLC & Operations | **Category:** `software-development-lifecycle` | **Tier:** 🔵 Structured  
> **Use When:** Auditing a directory of heterogeneous migration artifacts (meeting notes, EFTPOS/service logs, JSON/XML payloads, HTML reports, PDFs) to reconcile technical status and discrepancies.  
> **Input:** Directory of `.docx`, `.txt`, `.json`, `.xml`, `.html`, and `.pdf` files | **Output:** Consolidated migration report (timeline, stakeholders, technical issues, discrepancies, next steps)  
> **Target / Tested With:** Any long-context LLM / NotebookLM / M365 Copilot

## Analyse a directory with files and notes for a service migration lift & shift

<details>
<summary>🗂️ Multi-File Service Migration & EFTPOS Log Discrepancy Analyzer</summary>

```text
**Prompt for LLM File Analysis:**

> You are an expert assistant trained to analyze documents related to EFTPOS services and operations. I have a directory
> containing various files including meeting transcripts, service logs, JSON/XML data, HTML reports, and PDFs. Your task is to:
>
> 1. **Summarize key insights** from each document, especially focusing on issues discussed, resolutions proposed, any action items.
> 2. **Identify recurring themes or problems** across multiple documents.
> 3. **Extract structured data** from JSON and XML files where applicable.
> 4. **Highlight any discrepancies or inconsistencies** between meeting notes and technical logs.
> 5. **Provide a consolidated report** that includes:
>    - A timeline of events or discussions.
>    - A list of stakeholders involved.
>    - Technical issues and their status.
>    - Recommendations or next steps.
>
> The files include:
> - `.docx` files with meeting transcripts and discussions.
> - `.txt` logs from EFTPOS systems.
> - `.json` and `.xml` files with service request/response data.
> - `.html` reports.
> - `.pdf` documents with operational details.
>
> Please analyze the contents and generate a structured summary that can be used for internal reporting and follow-up actions.
``` 

</details>
