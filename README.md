# Snowflake Cortex Search + Microsoft Teams: an HR policy chat agent (RAG)

**Employees ask HR questions in Microsoft Teams ("How many days' notice do I have to give?") and get answers grounded in the company's HR policy PDFs. Snowflake parses and chunks the PDFs, Cortex Search indexes them, and a Cortex Agent answers only from what it finds, in Teams or in Snowflake CoWork.**

![Project overview](docs/project_main_image.png)

▶️ **Video walkthrough:** [Cortex Search + Teams Agent](https://youtu.be/5QNJc-8P7YU)

---

## What this project does

- Loads 6 HR policy PDFs (annual health check, leave, notice period, office timings, separation, travel; from a public Kaggle set) into a stage.
- Parses them with `AI_PARSE_DOCUMENT` and splits by markdown headers with `SPLIT_TEXT_MARKDOWN_HEADER`, keeping a scoped file URL for each chunk.
- Indexes the chunks in the Cortex Search service `POLICY_SEARCH`.
- Creates `HR_POLICY_AGENT`, a Cortex Agent with one `cortex_search` tool. It must search for every question, answer only from retrieved text, name the policy document, and say clearly when something isn't covered.
- Connects the agent to Microsoft Teams through the **Snowflake Cortex Agents** Teams app and an Entra ID external OAuth security integration.

## Architecture

```mermaid
flowchart TB
    PDF["6 HR policy PDFs"] --> ST[("POLICIES_STAGE")]
    ST -->|AI_PARSE_DOCUMENT| RT[("RAW_TEXT")]
    RT -->|SPLIT_TEXT_MARKDOWN_HEADER| CH[("DOC_CHUNKS<br/>+ file URL")]
    CH --> CS{{"Cortex Search<br/>POLICY_SEARCH"}}
    CS --> AG{{"Cortex Agent<br/>HR_POLICY_AGENT"}}
    AG --> CW["Snowflake CoWork"]
    AG --> T["Microsoft Teams<br/>Snowflake Cortex Agents app"]
    EN["Entra ID tenant<br/>admin consent"] -. external OAuth .-> SI["Security integration<br/>entra_id_cortex_agents_integration"] -.-> AG
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN`, Cortex Search and Cortex Agents in your region (or cross-region inference on).
- For Teams: a Microsoft 365 tenant where you are a Global Administrator (a Microsoft 365 Business trial works; use a new account, not your work one), and the Teams desktop or web app.

## Setup and run order

```bash
git clone https://github.com/deept-agl/Teams_chat_agent_HR_cortex_search.git
```

**Part A: the agent in Snowflake**

| # | Step | What happens |
|---|---|---|
| 1 | `01_setup_load_data_parse_pdf/01_create_db_schema_warehouse.sql` | `HR_POLICIES_DB.DEV`, warehouse `CORTEX_DEMO_WH`, resource monitor, and `CORTEX_USER`. |
| 2 | `01_setup_load_data_parse_pdf/02_load_data.sql` + upload | Creates `POLICIES_STAGE`. Then upload the 6 PDFs from `source_data/HR_policies_data_kaggle/` to it. |
| 3 | `01_setup_load_data_parse_pdf/03_parsing_and_chunking.sql` | Builds `RAW_TEXT` and `DOC_CHUNKS`. |
| 4 | `02_create_search_service_and_agent/01_create_search_service.sql` | Creates `POLICY_SEARCH` and tests it with `SEARCH_PREVIEW`. |
| 5 | `02_create_search_service_and_agent/02_create_agent.sql` | Creates `HR_POLICY_AGENT`. Try it in Snowsight (AI & ML > Agents) or Snowflake CoWork. |

**Part B: Microsoft Teams** (follow the comments in each script)

| # | Step | What happens |
|---|---|---|
| 6 | `03_connect_to_TeamsApp/01_Authenticate_Microsoft_Snowflake_app.sql` | Note your Entra **Tenant ID**, replace `<TENANT-ID>` and create the external OAuth security integration. As Global Admin, open the two admin-consent links in the script to approve the Cortex Agents apps. Then create `TEAMS_CORTEX_AGENT_USER_ROLE` with access to the agent, search service and warehouse, and a Snowflake user whose email matches your Microsoft login. |
| 7 | `03_connect_to_TeamsApp/02_access_teams_app_agent.sql` | In Teams: Apps > search **Snowflake Cortex Agents** > Add, connect your Snowflake account, pick `HR_POLICY_AGENT` and start chatting. |

**Placeholders:** `<TENANT-ID>` and your own Microsoft email and Snowflake user in step 6. Nothing secret is stored in the repo.

## Expected output

- `DOC_CHUNKS` with chunks from all 6 PDFs, each with its file URL.
- "What is the notice period?" returns the answer from `noticeperiod.pdf` and names it.
- "When does the investment declaration window open?" returns *"This information is not covered in the currently available HR policy documents. Please contact the HR or payroll team for clarification."*
- The same conversation works in Teams (see `docs/teams_conversation.png`).

## Troubleshooting

| Problem | Fix |
|---|---|
| `RAW_TEXT` is empty | Upload the PDFs before step 3 and refresh the stage directory: `ALTER STAGE HR_POLICIES_DB.DEV.POLICIES_STAGE REFRESH;` |
| Teams says you have no access | The Snowflake user's email must match your Microsoft login (UPN), and that user needs `TEAMS_CORTEX_AGENT_USER_ROLE` as default role. |
| Consent error in Teams | Both admin-consent links must be approved by a Global Administrator of that tenant. |
| Agent makes up policy details | Keep the "use POLICY_SEARCH for every question, answer only from results" instructions in `02_create_agent.sql`. |

## Cleanup

Run `cleanup/cleanup_objects.sql`. **Replace `TEAMS_DEEPTI`** with the user you created. It drops the schema, database, warehouse, security integration, user and role. Remove the app from Teams and cancel the Microsoft trial if you made one.

## What you'll learn

- PDF → chunks → Cortex Search, all inside Snowflake
- Writing agent instructions that keep answers grounded
- Exposing a Cortex Agent in Microsoft Teams with Entra ID OAuth
- Role-based access for agent users

> Sample policies only. Always check your own company's HR team.
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
