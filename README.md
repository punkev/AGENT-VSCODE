# Reusable GitHub Copilot SAST Scanner Template

## What This Template Is

This repository is a reusable, standalone GitHub Copilot template for SOW-level static application security testing. It provides:

- A custom Copilot agent for orchestrating multi-project SAST reviews
- A reusable prompt file for starting a scan
- Framework-specific skills for endpoint discovery, data-flow tracing, vulnerability detection, triage, checkpointing, and report generation
- Portable state and reporting directories that can be copied into a real SOW workspace

## What Problem It Solves

Security reviews often start with a folder that contains several separate applications, services, or legacy codebases. This template gives GitHub Copilot a consistent operating model so it can:

- Treat the SOW folder as the assessment boundary
- Discover all direct child source-code projects
- Exclude template, dependency, generated, and output folders
- Perform endpoint-first analysis across multiple projects
- Maintain resumable scan state
- Produce one combined SOW-level report

## How To Copy It Into An SOW Folder

Copy this entire template into the root of the target SOW folder so the agent files, skills, state files, and report directory sit beside the customer application folders.

The root-level `AGENTS.md` and `README.md` files are instruction and documentation artifacts only. They are not application scan targets and must not be treated as source-code projects.

## Expected SOW Folder Layout

After the template is copied into a real engagement folder, the structure should look like this:

```text
SOW123456/
├── app-1-source-code/
├── app-2-source-code/
├── app-3-source-code/
├── app-4-source-code/
├── .github/
├── .vscode/
├── skills/
├── state/
├── reports/
├── AGENTS.md
└── README.md
```

## How To Open The SOW Folder In VS Code

1. Copy this template into the target SOW folder.
2. Open VS Code.
3. Use `File -> Open Folder...`.
4. Open the SOW root folder, not an individual application subfolder.
5. Start Copilot Chat inside that workspace.

## How To Run The Scanner Using The Prompt File

1. Open the SOW folder in VS Code.
2. Open Copilot Chat.
3. Run the reusable prompt from `.vscode/prompts/run-sast-scan.prompt.md`.
4. The prompt tells the agent to check for a checkpoint, discover direct child projects, analyze endpoints, trace flows, triage findings, and generate one combined report.

## How To Run The Scanner For Only A Selected Subset Of Projects

If you want to scan only some of the direct child source-code folders under the SOW root, use:

```text
.vscode/prompts/run-sast-scan-selected-projects.prompt.md
```

Use this when you want to scan any subset such as:

- 1 out of 3 folders
- 2 out of 5 folders
- 5 out of 9 folders

The subset-scan workflow should:

- treat the workspace root as the SOW root
- restrict scope to only the named or attached direct child folders
- ignore all other sibling project folders
- avoid blindly reusing a checkpoint from a different scope
- prefer a scope-specific report name so a subset scan does not overwrite a full-SOW report

Example chat to pair with the subset prompt:

```text
Run the selected-project SAST scan only for:
- customer-api
- admin-portal
```

If you are attaching folders in chat rather than typing names, the attached direct child folders become the intended subset for that run.

## How To Run The Scanner Using The Custom Agent

1. Open Copilot Chat in the SOW workspace.
2. Select `SOW SAST Scanner Agent`.
3. Ask it to run the SOW scan for the current workspace.
4. The agent will treat the workspace root as the SOW root and analyze all direct child source-code folders unless excluded.

## How Checkpoint / Resume Works

The scanner is designed to be resumable.

- It checks `state/scan-checkpoint.json` before starting.
- It resumes from the last incomplete phase when possible.
- For subset scans, it should only resume when the checkpoint scope matches the selected project list for that run.
- It records completed and pending projects and files.
- It updates the checkpoint after every major phase.
- During larger traversals, it is expected to checkpoint every 10 to 20 files.
- It records errors and recovery notes in `state/scan-log.md`.

## Where State Files Are Stored

All resumable scan state lives under `state/`:

```text
state/scan-checkpoint.json
state/sow-project-inventory.json
state/endpoint-inventory.json
state/data-flow-map.json
state/finding-candidates.json
state/triaged-findings.json
state/scan-log.md
```

## Where Reports Are Stored

Final reports are written under `reports/` as one combined SOW-level markdown report:

```text
reports/YYYY-MM-DD_sast_scan.md
```

The template includes `reports/.gitkeep` so the report directory exists before the first run, but it does not create a fake report.

## Supported Languages And Frameworks

The initial template is optimized for:

- Java Spring Boot
- Java Spring MVC
- Java Struts 1 and Struts 2
- Node.js Express
- Node.js NestJS

## What The Endpoint Coverage Matrix Contains

The scanner builds one combined endpoint coverage matrix across all discovered projects. Each row is expected to include:

- Project
- Endpoint ID
- HTTP method
- Endpoint path
- Controller or handler file
- Handler function
- Authentication check
- Authorization check
- Roles or scopes
- Input sources
- Service layer
- Database or sink
- Vulnerability tests performed
- Findings linked
- Evidence or line anchors
- Coverage status

## How Findings Are Triaged

Each finding candidate is triaged into one of the following:

- `True Positive`
- `Likely True Positive`
- `Potential / Needs Manual Review`
- `Likely False Positive`
- `False Positive`
- `Informational`

Triage is based on endpoint reachability, user-controlled input, source-to-sink continuity, validation, sanitization, parameterization, encoding, authentication, authorization, framework protections, and dead-code likelihood.

## What Folders Are Excluded

The scanner excludes management, dependency, build, output, generated, and cache folders, including:

```text
.git/
.github/
.vscode/
skills/
state/
reports/
node_modules/
target/
build/
dist/
coverage/
vendor/
tmp/
logs/
bin/
obj/
.gradle/
.mvn/
__pycache__/
```

It also ignores root-level template files such as `AGENTS.md` and `README.md` because only direct child folders can be candidate source-code projects.

## How To Reset A Scan

To reset a prior scan, remove or replace the contents of the state files under `state/` and delete any previously generated report under `reports/` if you want a fresh output path. Do this only when you intentionally want to discard prior progress.

## How To Start A Fresh Scan

1. Confirm the SOW workspace root is open in VS Code.
2. Ensure the `state/` files reflect a fresh or intentionally reset state.
3. Start Copilot Chat.
4. Run `.vscode/prompts/run-sast-scan.prompt.md` or invoke the `SOW SAST Scanner Agent`.

For a selected-subset scan, use `.vscode/prompts/run-sast-scan-selected-projects.prompt.md` and name the exact direct child folders you want included.

## Future Usage Example

```text
1. Create or receive an SOW folder:

   SOW123456/
   ├── customer-api/
   ├── admin-portal/
   ├── legacy-struts-app/
   └── node-service/

2. Copy this entire template into SOW123456/.

3. Open SOW123456/ in VS Code.

4. Start Copilot Chat.

5. Select the SOW SAST Scanner Agent or run .vscode/prompts/run-sast-scan.prompt.md.

6. The scanner discovers all direct child source-code folders and generates:

   reports/YYYY-MM-DD_sast_scan.md
```

## Limitations

- This template does not run a scan by itself; it defines the operating model for a later Copilot-assisted scan.
- Static analysis results depend on the visibility and quality of the available source code and configuration.
- Runtime-only behavior, environment-specific controls, network segmentation, external identity providers, and deployment-specific protections may require manual review.
- Incomplete evidence should be preserved as `Needs Manual Review` rather than overstated.

## Authorized-Use-Only Security Note

Use this template only for authorized internal applications, customer-approved review scopes, intentionally vulnerable labs, or approved bug bounty targets. Do not use it to perform unauthorized scanning, exploitation, or testing.
