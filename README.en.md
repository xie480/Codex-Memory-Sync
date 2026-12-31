<h1 align="center">Codex-Memory-Sync</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center"><strong>Persist long-term Codex, ChatGPT, and Dots memories on your own computer.</strong></p>

A memory synchronization Skill and CLI for personal AI assistants. Original Codex memory files are backed up incrementally, byte for byte, on your computer. Accessible ChatGPT and Dots memories are organized into searchable, transferable, and recoverable structured records.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Storage-Local--first-16A34A" alt="Storage">
  <img src="https://img.shields.io/badge/Scheduler-ChatGPT%20Dots-111827" alt="Scheduler">
  <img src="https://img.shields.io/badge/Dependencies-Standard%20library-64748B" alt="Dependencies">
</p>

<p align="center"><a href="#recommended-deployment-dots-cloud-scheduling--local-persistence">Recommended deployment</a> · <a href="#copy-ready-prompt-for-dots">Dots prompt</a> · <a href="#command-reference">Command reference</a> · <a href="#memory-store-structure">Data structure</a> · <a href="#safety-and-limitations">Safety and limitations</a></p>

> [!IMPORTANT]
> The recommended setup is **Dots cloud scheduled tasks + local Windows execution**. Cloud-accessible memories can still be processed while the computer is off, then synchronized when it reconnects. Original Codex memory files and the final memory store always remain on your computer.

## Why use it?

Codex, ChatGPT, and Dots use different memory mechanisms. When switching devices, reinstalling a client, or changing agents, project context may be hard to recover directly.

Codex-Memory-Sync organizes memories into a local knowledge base you own. Beyond the user profile and working preferences, project records retain PRDs, source repositories, Git revisions, workflow files, deliverables, current progress, and next steps. Other agents can load relevant project context without repeatedly asking for the same information.

| Memory source | How it is saved | Storage |
| --- | --- | --- |
| Codex | Incremental copies of both native generated-memory directories based on file hashes | Local |
| ChatGPT | Structured summaries extracted from authorized, accessible account memories and conversation history | Local |
| Dots | User profile, confirmed project decisions, tasks, and deliverable information | Local |
| Offline increments | Only checked cloud summary JSON packages are staged | Private ChatGPT Library |

ChatGPT and Dots cannot guarantee access to the complete native memory database. This project does not bypass account-access restrictions.

## Core features

| Feature | Capabilities |
| --- | --- |
| Incremental synchronization | SHA-256 file verification, duplicate package deduplication, and isolation of individual source failures |
| Detailed memory | User profile, preferences, projects, tasks, document links, and absolute paths |
| History management | Keep actual changes, source evidence, and conflicting versions; preview restores |
| Cross-agent reuse | Search by project, category, or keyword; export Markdown or JSON |
| User control | User corrections take precedence over AI inference; forget markers prevent old data from being reintroduced |
| Offline recovery | Stage de-identified increments in the Dot's private Library, then synchronize idempotently upon reconnection |

## Recommended deployment: Dots cloud scheduling + local persistence

### Architecture

```mermaid
flowchart TD
    A["Dots cloud scheduled task"] --> B["Authorized ChatGPT / Dots context"]
    B --> C["Detailed incremental summary package · schema 2"]
    C --> D{"Is Windows online?"}
    D -- Online --> E["Local memory-sync CLI"]
    D -- Offline --> F["Private ChatGPT Library · pending packages"]
    F -- Sync after reconnection --> E
    G["Local Codex memories / memories_v2"] --> E
    E --> H["Local memory store · D:/AIStudio/Memory"]
    H --> I["Query by project / export for other agents"]
```

- **Cloud:** Dots handles scheduled wakes, organizes authorized cloud memories, creates increments, coordinates computer connections, and raises alerts. Repository code can be deployed to the Dot's cloud computer for reading and orchestration, but its temporary workspace should not serve as the long-term data store.
- **Local:** Keep a repository copy or usable Skill on Windows. The Python CLI copies original Codex files, merges increments, writes data to disk, and verifies it.
- **Offline:** Only after explicit user authorization may de-identified ChatGPT/Dots summary increments be staged in the private Library. Never upload the original Codex memory directories. Apply outstanding packages when the computer next comes online; do not claim success before the data is written.

### 1. Prepare the local execution environment

You need Python 3.11+ (standard library only, no extra dependencies) and permission for Dots to connect to and operate the specified computer.

Clone or download the repository to any local code directory, for example `E:\YourProjects\Codex-Memory-Sync`. Enter that directory in PowerShell:

```powershell
Set-Location -LiteralPath 'E:\YourProjects\Codex-Memory-Sync'
python --version
python -B -m memory_sync --help
```

The default memory store is `D:\AIStudio\Memory`. To change it, set the `MEMORY_SYNC_ROOT` environment variable or pass the global `--root` option before the subcommand. **Do not place the actual memory store inside the source repository.**

### 2. Let Dots manage scheduled tasks

Open a personal Dot with computer connection permissions and copy the prompt below into the conversation. Replace the code path, memory root, and time zone first.

The Dot should read the repository's [SKILL.md](SKILL.md) and [incremental package protocol](references/package.md), complete a real initial baseline, verify the results, and then create a daily cloud scheduled task. When the computer is online, each run can directly invoke the local CLI without installing an additional persistent Windows process.

### Copy-ready prompt for Dots

```text
Deploy Codex-Memory-Sync for me and manage ongoing incremental memory persistence.

Configuration:
- Code repository on my Windows computer: E:\YourProjects\Codex-Memory-Sync
- Memory store: D:\AIStudio\Memory
- Daily around 20:00, time zone Asia/Shanghai
- Allow the private ChatGPT Library to stage de-identified cloud incremental packages
- No GUI, no publication of memories to GitHub or other third parties

First read README.md, SKILL.md, and references/package.md in the repository,
check the Python environment and computer connection, and complete a real
initial backup and verification according to the repository documentation.
After establishing a baseline, create a daily incremental sync using the Dots
cloud scheduled-task service rather than requiring my computer to stay on
or creating persistent local scheduled tasks.

For every sync, follow these requirements:

1. Codex: Back up authorized native memory files in CODEX_HOME/memories
   and memories_v2 on my computer, incrementally and byte for byte.
   Read source files only; do not copy full conversation logs, authentication
   files, credentials, or caches. Never upload original files to the cloud.

2. ChatGPT and Dots: Use only authorized and actually accessible user memories,
   relevant recent conversations, and project information to derive the
   long-term user profile, preferences, projects, and tasks. Create independent
   schema 2 incremental JSON packages for each source. Reuse stable record IDs.
   Preserve goals, explicit decisions, current progress, next steps, blockers,
   original material locations, versions, and verification status. Provide
   precise paths or links for PRDs, architecture or design documents,
   repositories/Git commits, workflows, outputs, and acceptance reports.
   Mark unknowns as unknown. Do not invent paths, pretend to export complete
   native memories, or copy chat transcripts or credentials.

3. Computer online: Check the last real watermark, existing records, and
   pending packages. Use the local CLI to incrementally merge new packages
   and unapplied historical packages. Deduplicate each by source + batch_id.
   Verify exit codes, manifest, and actual generated files. Do not create
   new history when nothing changed or delete existing backups because the
   source file is missing.

4. Computer offline: Create a dedicated pending folder in the private Library,
   stage only de-identified ChatGPT/Dots JSON increments, and retain stable
   batch IDs. Do not claim that local writes have succeeded. On reconnection
   or the next scheduled run, synchronize and verify outstanding batches,
   skipping those already applied. If one source is inaccessible, keep its
   old snapshot and real watermark.

5. Do not interrupt me when the run succeeds without material changes.
   Alert me only to important conflicts, persistent failures, or recovery
   operations requiring my approval. Keep all user memories in the specified
   data directory, never in the Git source repository. Retain the small
   de-identified change history permanently by default.

Verify that the scheduled task exists, check the first run's result and backup
paths, and tell me which sources have actually been synchronized and which
are only partially accessible.
```

### 3. Verify manually

First back up original Codex memories only:

```powershell
python -B -m memory_sync sync
python -B -m memory_sync status
```

If Dots has generated summary increments matching the protocol, import them during the same sync:

```powershell
python -B -m memory_sync sync --package 'D:\MemorySyncInputs\dot.json' --package 'D:\MemorySyncInputs\chatgpt.json'
```

To apply cloud summaries without rescanning Codex:

```powershell
python -B -m memory_sync sync --no-codex --package 'D:\MemorySyncInputs\dot.json'
```

The `sync` command cannot independently retrieve native ChatGPT or Dots cloud memories. Summary packages must be generated by an agent with authorization and actual access.

## Optional: install as a Codex Skill

The repository's root `SKILL.md` is the discoverable Skill entry point. Use this repository as the `memory-sync` Skill directory, or create a Windows directory junction pointing to the local repository.

```powershell
$repo = (Resolve-Path -LiteralPath '.').Path
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skills = Join-Path $codexHome 'skills'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
$skill = Join-Path $skills 'memory-sync'
if (-not (Test-Path -LiteralPath $skill)) {
    New-Item -ItemType Junction -Path $skill -Target $repo | Out-Null
}
```

Run these commands from the repository root. Do not overwrite an existing Skill with the same name; verify its target first. Once installed, manually request memory-sync queries or synchronization in a Codex session supporting Skills. Cloud automation remains managed by Dots.

## Command reference

Run all commands at the repository root by default.

| Command | Purpose |
| --- | --- |
| `sync` | Incrementally copy local Codex memory, optionally with one or more summary packages |
| `status` | View synchronization status, file counts, history, and detailed coverage by source |
| `search` / `show` | Find information by keyword, project, or category |
| `export` / `load` | Export filtered Markdown or JSON for other agents |
| `correct` | Correct a single memory with user authorization |
| `forget` | Exclude from future use while retaining historical records |
| `restore` | Preview or restore a historical version with confirmation |

### Query and export by project

```powershell
python -B -m memory_sync search --query PRD
python -B -m memory_sync search --project example-project
python -B -m memory_sync export --project example-project --format markdown --output 'D:\AIStudio\example-context.md'
python -B -m memory_sync load --project example-project --format json
```

Example project names and paths are illustrative; replace them with actual records in your memory store. Exports must use new files outside the source repository.

### User corrections, forgetting, and restoration

```powershell
python -B -m memory_sync correct --record 'D:\MemorySyncInputs\correction.json'
python -B -m memory_sync forget RECORD_ID --confirm
python -B -m memory_sync restore HISTORY_ID RECORD_ID --side before
python -B -m memory_sync restore HISTORY_ID RECORD_ID --side before --confirm
```

Correction JSON must follow the record format in the [incremental package protocol](references/package.md). `forget` prevents reintroduction and future exports; it does not physically delete historical records. Restoration previews changes by default and does not directly rewrite native Codex, ChatGPT, or Dots memory.

Exit codes: `0` for success; `2` for partial failure, invalid input, or confirmation required. Verify each package and raw status on every sync, rather than only checking whether the process finished.

## Memory store structure

```text
D:\AIStudio\Memory\
├── profile.md                 # User profile
├── preferences.md             # Long-term preferences
├── projects/                  # Detailed per-project records
├── tasks.md                   # Task status, blockers, and next steps
├── sources/
│   ├── codex.md
│   ├── chatgpt.md
│   └── dot.md
├── raw/
│   ├── codex/
│   │   ├── memories/
│   │   └── memories_v2/
│   └── codex-manifest.json     # Original file hashes and sync results
├── history/                   # De-identified changes
├── manifest.json              # Structured facts, source watermarks, deduplication keys
└── sync-log.jsonl             # Run results
```

Markdown files are readable, regenerable views; JSON state is authoritative for structured memory. Use the CLI for corrections rather than editing generated Markdown directly. Original Codex backups preserve the original bytes instead of replacing them with AI summaries.

### Example of detailed project handoff

```text
Project: example-project
Goal: Build a personal automation tool based on confirmed requirements
Current status: PRD v0.2 reviewed; implementation not started
Decision: Local execution, cloud scheduling, no persistent process required
Materials:
  PRD: D:\Example\doc\PRD.md
  Version: v0.2, existence verified
Next step: Read PRD and prepare implementation and test plans
Blockers: None
```

New ChatGPT/Dots projects and tasks use schema 2 and require transferable details. Material locations support local absolute paths, safe HTTPS links, and `library:/folder/filename`. Unknown locations remain unknown; never invent paths. Older schema 1 packages support backward-compatible replay, but may not silently erase already populated details. See the [protocol documentation](references/package.md).

## Safety and limitations

- Actual private memories do not enter the Git source repository and are not automatically published.
- Cookies, tokens, passwords, payment information, and full conversation transcripts are not collected. Credential detection is heuristic and cannot guarantee all sensitive information is identified.
- Native memory directories are not modified; backups are not automatically treated as high-priority instructions.
- Writes use temporary files and atomic replacement. Original files are verified with SHA-256, and failure of one source does not erroneously delete existing data.
- Appropriate system access controls and disk encryption are recommended for the memory storage drive.
- True unattended operation depends on Dots account features, connection permissions, and device availability. Only accessible memories are synchronized.

## Development and verification

Uses the Python standard library and `unittest`, with no PyPI dependencies. Run tests in an independent directory:

```powershell
$env:MEMORY_SYNC_TEST_TMP = 'D:\Codex\Memory-Sync-Tests'
New-Item -ItemType Directory -Force -Path $env:MEMORY_SYNC_TEST_TMP | Out-Null
python -B -m unittest discover -s tests -v
```

Project code, the Skill, and protocol documents are tracked by Git. Local PRDs and implementation records are stored according to the user's development configuration. Actual user memories and personal deployment data never enter the source repository.

## References

- [ChatGPT Learn: Memories](https://learn.chatgpt.com/docs/customization/memories)
- [ChatGPT Learn: Dots Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)
- [Official ChatGPT Memory documentation](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)

## License

The original project code and original documentation are licensed under the [MIT License](LICENSE). Third-party materials and trademarks are not relicensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
