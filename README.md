# On the Porch

**A neighborhood AI assistant that helps Dorchester residents find out what’s happening in their community.**

**[Try On the Porch ↗](https://boston.ourcommunity.is/experimenting/11/)** · [Quick start](#quick-start) · [Technical documentation](#technical-documentation)

![On the Porch home screen with suggested questions and the upcoming events calendar](docs/images/porch-home.png)

> What’s happening around Codman Square this week?

A neighborhood newsletter might announce a meeting, a local paper might cover the issue behind it, and a community calendar might have the latest details. On the Porch brings those sources together in one conversation. Residents can follow links to the original sources, browse upcoming events, and flag answers that need a second look.

Built in collaboration with BU Spark! and MISI.

## What residents can ask

For general neighborhood questions, On the Porch prioritizes local reporting, newsletters, and community notes. It also searches city records when residents ask about specific services or reports.

| A resident might ask | How On the Porch helps |
| --- | --- |
| What can I do with my kids this weekend? | Finds local events and puts dates and times in a calendar alongside the chat. |
| What have neighborhood groups said about housing? | Searches newsletters and meeting transcripts and links back to the relevant sources. |
| How many streetlight issues were reported last month? | Looks up 311 service requests for the requested period. |

## How On the Porch answers a question

### Finding events nearby

When someone asks what’s happening this weekend, the assistant checks local event listings. It combines duplicate listings so residents can scan dates and venues in the events panel while they chat.

![Guest asking about a Dorchester event, with the answer, source label, and flag button visible](docs/images/porch-chat.png)

## Project results

Three automated pipelines collect city records, newsletters, and documents such as policies and meeting transcripts. The project integrated **5+ community sources**, including the Dorchester Reporter, with local archives dating back to **2020**.

**Community review**

Residents can open a citation to check an answer or flag it for a moderator. Moderators review flagged responses and can add community notes. These notes expire after 30 days by default so temporary updates don’t stay in circulation indefinitely.

## System architecture

A housing question might call for both city figures and comments from a neighborhood meeting. The assistant can search both sources and bring the findings together in one answer.

```mermaid
flowchart TD
    A["Resident’s question"] --> B["Select sources"]
    B --> C["City records<br/>and events"]
    B --> D["Local news<br/>and community notes"]
    C --> E["Gemini"]
    D --> E
    E --> F["Answer with sources"]
```

### Technology stack

| Component | Technology |
| --- | --- |
| Chat and events calendar | HTML, CSS, JavaScript |
| API and question routing | Python, Flask |
| City records and events | MySQL |
| Document search and answers | ChromaDB, Gemini |
| Local database setup | Docker Compose |

## Quick start

[Try the live assistant](https://boston.ourcommunity.is/experimenting/11/) or run the demo locally with sample data. Local events and features may differ from the live site.

### Run locally

You’ll need Python 3.11+, Docker with Compose, and a Gemini API key. Start Docker before setup. On macOS and Linux, make sure `unzip` is installed.

### 1. Set up the demo

From the repository root, run the block for your terminal. Each block installs dependencies, extracts the document index, starts MySQL, and creates `.env` if it doesn’t already exist.

#### Windows (PowerShell)

```powershell
.\demo\setup_windows.bat
if (-not (Test-Path .env)) { Copy-Item demo\.env.example .env }
```

#### Windows (Command Prompt)

```bat
demo\setup_windows.bat
if not exist .env copy demo\.env.example .env
```

#### macOS and Linux

```bash
bash demo/setup.sh
cp -n demo/.env.example .env
```

### 2. Configure and start the API

Set `GEMINI_API_KEY` in the root `.env` file. If you already had one, check its database settings against [the demo template](demo/.env.example).

Once MySQL finishes importing the sample data, run the block for your platform from the repository root. These commands use the demo’s Python environment directly.

**Windows (PowerShell or Command Prompt)**

```bat
cd api
..\.venv_demo\Scripts\python.exe api_v2.py
```

**macOS and Linux**

```bash
cd api
../.venv_demo/bin/python api_v2.py
```

### 3. Start the website

Leave the API running on port 8888. Open a second terminal at the repository root.

**Windows (PowerShell or Command Prompt)**

```bat
cd public
..\.venv_demo\Scripts\python.exe -m http.server 8000 --bind 127.0.0.1
```

**macOS and Linux**

```bash
cd public
../.venv_demo/bin/python -m http.server 8000 --bind 127.0.0.1
```

Open [On the Porch locally](http://127.0.0.1:8000) and try asking “What topics come up in neighborhood meeting notes?”

## Technical documentation

| Guide | What you’ll find |
| --- | --- |
| [Technical README](TECHNICAL_README.md) | Repository structure, configuration, API endpoints, and deployment notes |
| [Demo setup](demo/README.md) | Setup details and troubleshooting |
| [Dataset documentation](dataset-documentation/README.md) | Data sources, schemas, and update schedules |
| [System design](https://github.com/BU-Spark/ml-misi-community-sentiment/blob/MVP-Demo/system_design.md) | Query routing and retrieval in the [MVP-Demo branch](https://github.com/BU-Spark/ml-misi-community-sentiment/tree/MVP-Demo) |

## Team and partners

**Student team** — Atharv Gulati, Jitarth Patel, Prajusha Reddy, and Parin Shaik

**Collaborators** — Eric Gordon (MISI), Baria Mustafa (Project Manager), and Maxine Yu (Technical Project Manager)

## License

[MIT License](LICENSE.md)
