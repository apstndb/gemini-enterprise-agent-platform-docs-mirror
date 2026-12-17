---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender/manage-sessions
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender/manage-sessions
title: Manage sessions and export reports
description: Learn how to list, resume, and cancel CodeMender sessions, track token usage, export HTML and Markdown reports, and collect diagnostic data for support.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This product or feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA products and features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

CodeMender tracks every scan, verification, and remediation attempt as a stateful session backed by a local SQLite database ( `state.db` ). You can inspect active sessions, resume paused tasks, and export detailed findings reports.

## Session management

The CodeMender CLI maintains stateful execution sessions locally, allowing you to track active tasks, resume interrupted workflows, and export security reports.

### List active and past sessions

Run the following command to list all sessions, their statuses ( `RUNNING` , `WAITING_FOR_TOOL` , `COMPLETED` , `FAILED` , `CANCELLED` , `BUDGET_EXCEEDED` ), project tags (when available), and target paths:

```bash
cm session list
```

To narrow the list to a single repository or project, pass `--project` (use `.` to match the current directory):

```bash
cm session list --project PROJECT_NAME
cm session list --project .
```

### Resume an interrupted session

If a session pauses due to a network interruption or step failure, resume it from the latest checkpoint stage:

```bash
cm session resume SESSION_ID
```

You can pass `--yes` ( `-y` ), `--duration` ( `--timeout` ), `--sandbox` , `--allow-all-paths` , `--allow-all-commands` , and `--bypass-warning` to `cm session resume` to control confirmation prompts, execution duration limits, sandboxing, and policy boundaries for the resumed run. Sessions that finished with `COMPLETED` , `FAILED` , `CANCELLED` , or `BUDGET_EXCEEDED` are terminal and can't be resumed.

### Cancel a running session

To terminate an active session and stop backend agent compute execution:

```bash
cm session cancel SESSION_ID
```

## View reports and export patches

Display session findings, verification statuses, and patch details using `cm report` .

By default, `cm report` prints a summary table to your terminal. To export a shareable report file for teammates or security reviews, run `cm report --format html --open` , or pass `--format` ( `md` , `json` , `sarif` , or `csv` ) with `--output` :

```bash
cm report --format html --open
cm report --format md --output REPORT_FILE.md
```

### Output formats

### Terminal table (default)

Summarized list of findings. When all matched findings belong to one project, the default table prints a `Project:` header and omits the `Project` column; pass `--wide` to display it.

```bash
cm report
```

### HTML report

Generate a formatted HTML dashboard scoped to active report filters, with interactive project and run selectors, client-side grouping, occurrence timelines, and a **Scan Runs** table. Use `--open` (or `-o` ) to open it in your default browser.

```bash
cm report --format html --open
```

### Markdown

Generate a GitHub-flavored Markdown report.

```bash
cm report --format md
```

### JSON

Export matched findings details as raw JSON.

```bash
cm report --format json
```

### SARIF

Export findings in standard SARIF format (v2.1.0), including project, run, and occurrence provenance properties, for integration with other security tools.

```bash
cm report --format sarif
```

### CSV

Export findings as comma-separated values (CSV) for use in spreadsheets, including `project` , `run_id` , `first_seen_at` , `last_seen_at` , and `seen_count` columns. To help prevent a spreadsheet from running a cell as a formula, cells that start with `=` , `+` , `-` , or `@` are prefixed with a single quote.

```bash
cm report --format csv
```

### Filtering and sorting flags

- **Display proposed code patches ( `--patches` )** : Include full unified diffs of generated fixes in the report. `bash cm report --patches`

- **Filter by severity ( `--severity` )** : View findings matching a level ( `CRITICAL` , `HIGH` , `MEDIUM` , `LOW` ). `bash cm report --severity HIGH`

- **Filter by status ( `--status` )** : View findings matching a state ( `OPEN` , `FIXED` , `DISMISSED` , `REOPENED` ). `bash cm report --status OPEN`

- **Filter by session or run ( `--session` )** : View findings observed in a specific session ID or logical run ID prefix, including historical occurrences.

  ```bash
  cm report --session SESSION_OR_RUN_ID_PREFIX
  ```

- **Filter by project ( `--project` or `--repo` )** : Match findings from one or more projects. Repeat the flag for multiple projects, or pass `.` to match the current directory.

  ```bash
  cm report --project .
  cm report --project PROJECT_A --project PROJECT_B
  ```

- **Filter by file ( `--file` )** : Match findings by path substring or glob pattern against repository-relative and stored paths. `bash cm report --file "pkg/auth/*.go"`

- **Filter by recency ( `--since` )** : Include findings last observed at or after a relative duration ( `24h` , `7d` , `2w` ), date ( `2026-03-25` ), or RFC 3339 timestamp. `bash cm report --since 7d`

- **Filter by first discovery ( `--first-seen-since` )** : Isolate findings first discovered at or after a relative duration ( `24h` , `7d` , `2w` ), date ( `2026-03-25` ), or RFC 3339 timestamp. `bash cm report --first-seen-since 24h`

- **Filter by confidence ( `--confidence` )** : Include findings that meet a minimum confidence score from `0` to `100` . `bash cm report --confidence 80`

- **Filter by title ( `--title` )** : Match finding titles by case-insensitive substring. `bash cm report --title "SQL injection"`

- **Group findings ( `--group-by` )** : Group findings by `session` , `file` , `severity` , or `project` in terminal table, Markdown, and HTML outputs. `bash cm report --group-by project`

- **Show occurrence history ( `--history` )** : Display first-seen timestamps, last-seen timestamps, and per-run occurrence timelines for matched findings. `bash cm report --history`

- **Write report output to a file ( `--output` )** : Save any report format directly to a local file with owner-only ( `0600` ) permissions instead of printing to standard output. `bash cm report --format sarif --output findings.sarif`

- **Show untruncated table columns ( `--wide` )** : Display untruncated text, the `Project` column, full timestamps, and seen counts in terminal tables. `bash cm report --wide`

- **Show agent artifacts ( `--artifacts` )** : Include paths to agent-generated run artifacts (like logs, exploit scripts). `bash cm report --artifacts`

- **Sort findings ( `--sort` )** : Sort the results by `severity` (default) or `time` . `bash cm report --sort time`

- **Filter by finding ID** : Pass a specific finding ID (or prefix) as a positional argument to view details for a single finding.

  ```bash
  cm report FINDING_ID_PREFIX
  ```

### Inspect logical scan runs

Multi-worker scans, verifications, fixes, and imports are grouped into command-level runs in `state.db` . Pass `--runs` to list recorded runs with their mode, project, file counts, status, and duration:

```bash
cm report --runs
cm report --runs --project . --since 7d
```

Pass a run ID or prefix as a positional argument to inspect a single run's metadata, Git branch and commit, allowed configuration snapshot, and associated findings:

```bash
cm report --runs RUN_ID_PREFIX
```

`cm report --runs` supports `table` (default), `json` , and `md` output formats.

### Vulnerability finding states

CodeMender tracks findings across the following vulnerability states:

- **`OPEN`**
  - **What it means:** The vulnerability has been successfully detected during a scan (or imported from a third-party tool) but has not yet been verified, patched, or marked as inactive.
  - **How it is handled:** This is the initial state of any newly discovered security flaw. Vulnerabilities in the `OPEN` state are actively queued for verification ( `cm verify` ) or patching ( `cm fix` ).
- **`FIXED`**
  - **What it means:** CodeMender has generated a patch for the vulnerability, applied the diff to your local codebase, and successfully compiled and executed verify tests to prove the exploit no longer succeeds.
  - **How it is handled:** Once a patch is confirmed to resolve the issue without breaking existing code logic, CodeMender transitions the finding to `FIXED` . It will remain in this state unless a future scan detects a regression.
- **`DISMISSED`**
  - **What it means:** The vulnerability is designated as inactive, either because it was identified as a false positive or already fixed, or the finding has insufficient confidence to confirm as exploitable (including against your project's threat model if one was provided during onboarding).
  - **How it is handled:** Marking an item as `DISMISSED` mutes future alerts and excludes the finding from your active CLI output with `cm report --status OPEN` . Re-running `cm verify` on a dismissed finding re-examines or restores dismissed items.
- **`REOPENED`**
  - **What it means:** A vulnerability that was previously marked as `FIXED` or `DISMISSED` has been re-detected in a subsequent codebase scan.
  - **How it is handled:** This state indicates a regression (such as a bad git merge reverting the patch) or a failed mitigation strategy. It flags the issue for immediate re-evaluation and requires developers to review the patching process.

### Vulnerability severity levels

CodeMender categorizes findings into the following severity levels:

- **`CRITICAL`**
  - **What it means:** The vulnerability poses an immediate, severe risk to your application or underlying infrastructure, potentially leading to full system compromise.
  - **Why it's categorized as Critical:** It meets high-consequence impact thresholds (like Remote Code Execution or root-level writes), is directly reachable from untrusted boundaries without prerequisites, and is backed by high-confidence taint-flow analysis or a validated Proof of Concept (PoC) executed inside CodeMender's sandbox.
- **`HIGH`**
  - **What it means:** The vulnerability represents a severe security flaw that could lead to unauthorized system control, privilege escalation, or significant data exposure, but requires specific conditions to execute.
  - **Why it's categorized as High:** Although the impact of exploitation is high (for example, arbitrary database reads or administrative hijacking), the exploitability is slightly constrained. It might require an attacker to have standard user authentication, depend on a specific system configuration, or require a highly precise chain of actions.
- **`MEDIUM`**
  - **What it means:** The vulnerability presents a moderate risk, typically exposing restricted data or allowing localized disruptions, but is low risk to the host system.
  - **Why it's categorized as Medium:** The exploit is heavily gated by reachability or complexity. It generally requires active user interaction (like clicking a malicious link), deep privileges, or complex conditions to bypass defensive layers, and its ultimate affected area is restricted.
- **`LOW`**
  - **What it means:** The finding represents a minor security risk or a general lack of defense-in-depth hygiene that does not present an immediate threat on its own.
  - **Why it's categorized as Low:** It features extremely low exploitability or minimal impact. The finding is typically used by attackers for reconnaissance or configuration fingerprinting rather than direct compromise, and it cannot be used to execute arbitrary code or exfiltrate sensitive application data.

## Track token usage

CodeMender writes per-invocation session logs locally under `~/.codemender/logs/sessions/` . Use `cm stats` to inspect offline token usage, cache hit rates, poll counts, and execution durations across commands or for an individual session without making backend calls.

- **Summarize recent activity ( `--since` )** : View token usage grouped by command type over a recent window (default `168h` , or 7 days). `bash cm stats cm stats --since 24h`

- **Inspect a specific session ( `--session` )** : View per-turn token usage for a session ID or unique session ID prefix, including multi-worker `cm find --deep` and `cm find --diff` runs.

  ```bash
  cm stats --session SESSION_ID_PREFIX
  ```

- **Export JSON ( `--json` and `--jsonl` )** : Emit indented JSON with `--json` , or emit single-line JSON with `--jsonl` for structured log ingestion. JSON output includes `model` (or `models` when multiple models appear) and `team_id` (or `team_ids` when multiple teams are aggregated).

  ```bash
  cm stats --json
  cm stats --jsonl
  cm stats --session SESSION_ID_PREFIX --jsonl
  ```

- **Attribute usage by team ( `--team-id` or `CM_TEAM_ID` )** : Set a team identifier (1 to 63 characters matching `[A-Za-z0-9._-]` ) when running scans or fixes with the `--team-id` flag, the `CM_TEAM_ID` environment variable, or `team_id` in `~/.codemender/config.yaml` . Sessions that ran without a configured team remain unattributed in `cm stats` JSON output; when the queried window has no session records, `--team-id` , `CM_TEAM_ID` , or `config.yaml` supplies the top-level `team_id` label.

  ```bash
  CM_TEAM_ID=TEAM_ID cm find .
  cm stats --jsonl
  ```

For Cloud Run jobs and Cloud Build steps where local log files don't persist, see [Export token telemetry to Cloud Logging](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender/integrate-with-cicd#export-telemetry) .

## Collect diagnostic data for support

If you contact support about a problem with CodeMender, run `cm support-bundle` to collect the diagnostic data that support needs into a single `.tar.gz` archive. The command reads local files and checks your credentials, configuration, and connection to CodeMender. It doesn't upload anything: you review the archive and attach it to your support case.

To collect data for specific sessions or logical runs, pass their IDs or ID prefixes. To find session or run IDs, run `cm session list` or `cm report --runs` . You can repeat `--session` :

```bash
cm support-bundle --session SESSION_OR_RUN_ID
```

Without `--session` , the command collects activity from the last 72 hours. To change the window, use `--since` :

```bash
cm support-bundle --since 24h
```

The command writes `cm-support-bundle-TIMESTAMP.tar.gz` to the current directory and prints its path. To choose the path, use `--output` (or `-o` ).

### What the archive contains

By default, the archive leaves out source code, diffs, and tool inputs and outputs. It contains the following:

- The CLI version, operating system, and a list of what was collected.
- `CM_*` environment variables and project and proxy settings.
- The results of the credential, configuration, and connectivity checks.
- Your configuration file and command policy.
- The status, model, project tag, and target of each selected session, along with command-level run metadata ( `runs.json` ).
- Per-turn timing, token usage, and the names and durations of tool calls.

Session data can still contain file and directory paths, the arguments of each `cm` command, finding titles, and tool error messages.

If support asks for more detail, add `--include-content` . This also collects findings, generated patches, and the CLI debug logs, which record the arguments of every tool call. These files can contain source code from your repository, so review the archive before you share it.

```bash
cm support-bundle --session SESSION_ID --include-content
```

In both modes, the command redacts access tokens, API keys, private keys, authorization headers, and password fields.

To skip the credential, configuration, and connectivity checks, for example when you run the command without network access, use `--skip-health` .

## Workspace maintenance

To reset local state tracking files and clean up temporary execution caches, run:

```bash
cm clean
```
