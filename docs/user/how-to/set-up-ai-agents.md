# How To: Set Up AI Coding Agents

This guide shows how to use `azldev docs agent` to teach AI coding agents (such as
GitHub Copilot) how to work with azldev in your repository.

## Background

azldev can emit two kinds of agent-facing files:

- **Agent Skills** under `.agents/skills/` — on-demand capabilities,
  in the tool-neutral [Agent Skills](https://agentskills.io/) format, that agents
  load when a task involves azldev.
- **Path-specific instructions** under `.github/instructions/` that apply automatically
  to azldev configuration and generated output.

Every emitted Markdown file identifies itself as generated. Keep repository-specific
policy and editorial guidance in separate files rather than editing emitted files.
The central `.agents/skills/.azldev-generated.json` file records the azldev version and
whether full skills were inlined. With the `github` layout, it is written under
`.github/skills/` instead.

The authoritative skill content ships inside the azldev binary. By default the
emitted `SKILL.md` is a light wrapper that points agents at a read-only MCP tool
(`docs-agent-show`) so they always load the guidance that matches the installed
azldev version.

## Emit the Agent Files

Run the command from the root of the target repository:

```bash
azldev docs agent install
```

Or point it at another repository:

```bash
azldev docs agent install -o ../other-repo
```

Use `--dry-run` / `-n` to preview which files would be written without changing
anything:

```bash
azldev -n docs agent install
```

## Wire Up the MCP Server (Recommended)

The emitted wrapper files reference the read-only `docs-agent-show` MCP tool. To
make that tool available to agents, register the azldev MCP server with your agent
tooling. The server is started with:

```bash
azldev advanced mcp
```

With the server configured, an agent can call `docs-agent-show` (a read-only tool
that most agent frameworks can auto-approve) to load the full azldev skill on
demand.

### Troubleshoot MCP discovery timeouts

If an MCP client pauses for 60 seconds while discovering azldev tools, update
azldev to a build using `mcp-go` v1.1.1 or later, then restart the MCP server in
the client. The older v1.0.0 dependency can block its stdio reader when a client
opens a change-notification subscription using MCP protocol `2026-07-28`,
preventing subsequent tool-list requests from being processed.

## Emit Without the MCP Server

If the target environment will not run the azldev MCP server, inline the full skill
into `SKILL.md` instead of the light wrapper:

```bash
azldev docs agent install --full
```

## Preview the Skill

Run without `--skill` to list the available skills:

```bash
azldev docs agent show
```

To print a full skill document to stdout — the same content the MCP tool serves — run:

```bash
azldev docs agent show --skill azldev
```

## Pilot Documentation-First Issue Reviews in a Fork

The [issue-review pilot](../../../.github/workflows/azldev-issue-pilot.md)
uses [GitHub Agentic Workflows](https://github.github.io/gh-aw/) to review one
open issue when a repository administrator, maintainer, or writer comments:

```text
/azldev-triage
```

It separates the concerns in the issue, asks material clarification questions,
and prefers documented azldev CLI/configuration workflows over code changes.
Only evidence-supported defects receive implementation recommendations. It
does not implement fixes, open PRs, label issues, or close them.
For clear bug reports, it also checks whether current `main` already resolves
the reported failure. An established resolution receives a brief conclusion
with commit-pinned evidence instead of another workaround or fix proposal.
This is source-level analysis, not an executed reproduction; a fix in `main`
does not imply that the reporter's installed version or a released tag has it.

The initial configuration is deliberately restricted to
`liunan-ms/azure-linux-dev-tools`. The runner checks out the latest fork `main`
at checkout time and records its full commit SHA in
`/tmp/gh-aw/azldev-source-revision.txt`. The analyzing agent uses native read-only
file search/view tools for local documentation and code, and read-only GitHub
tools for the issue discussion and release/version comparisons. Source citations
use the recorded checkout SHA, not the event SHA or a later moving branch.
The checkout stays unchanged for the review; the agent has no shell, edit tools,
or developer-machine MCP servers. The trusted setup step records the revision
without building or running repository code.
The only configured content output is one comment on the triggering issue.
The workflow is in **live-comment mode** (`safe-outputs.staged: false`): a
successful manual invocation can post its response directly on that issue.
An invocation may produce no comment when there is no material new answer.

The workflow selects `gpt-6.3-astra` through its top-level `model` field,
with the Copilot engine and bare mode enabled. The Copilot credential must have
access to this model. The compiled threat-detection step inherits the same model.

### Prepare and compile

Install the extension in a Git checkout of the fork:

```shell
gh extension install github/gh-aw --pin v1.4.8
gh aw version
gh aw compile azldev-issue-pilot --validate --strict
```

Use the same compiler version when updating the source and generated
`.github/workflows/azldev-issue-pilot.lock.yml`; commit both files and compiler
dependency pins in `.github/aw/actions-lock.json`. Do not hand-edit generated
files. The workflow was scaffolded with `gh aw new` and customized using the
[Workflow Generator](https://githubnext.github.io/gh-aw-wizard/) issue-triage
pattern and gh-aw authoring references, not the pattern's automatic labeling
or new-issue defaults.

The repository's pedantic zizmor check has three line-scoped exceptions in
`.github/zizmor.yml`: the deliberately guarded issue-comment entrypoint and two
compiler-generated gateway substitutions of GitHub's validated repository slug.
No rules are disabled globally. Recheck those locations and their justification
after recompiling or upgrading gh-aw.

Before any run, enable Actions and Issues in the fork and configure Copilot
authentication there. Personal forks cannot assume Microsoft organization
billing or upstream secrets are available. Follow the
[Copilot authentication guide](https://github.github.io/gh-aw/reference/auth/#copilot_github_token)
to add `COPILOT_GITHUB_TOKEN` as a fork Actions secret. Do not commit the token
or reuse an upstream write credential. GitHub mutations use the separate,
repository-scoped `GITHUB_TOKEN` in the generated safe-output handler; the
analyzing agent's token permissions are read-only. Review the engine's data
handling and public Actions logs/artifacts before using real reports.

Creating or compiling this workflow does not configure secrets or start a run.
Keep unrelated inherited fork workflows, especially publishers and scheduled
jobs, disabled during the pilot.

### Test without merging upstream

1. Review and merge the pilot PR into the **fork's** default branch only.
   The upstream `microsoft/azure-linux-dev-tools` branch is unaffected.
   GitHub loads issue-comment workflows from the default branch, not from
   the branch containing an unmerged PR.
2. Create synthetic or sanitized test issues in the fork. Do not move real
   upstream issues or copy private data into public issues.
3. Comment `/azldev-triage` on one open test issue. Ordinary replies do not
   activate the agent; invoke the command again after a clarification answer.
4. Read the posted response on the test issue. Open **Actions > azldev issue
   review pilot** for diagnostics if no comment appears. Automatic failure
   issues remain disabled. Runs consume inference credits and Actions resources.
5. Apply the checklist below, including repeat invocations and a clarification
   follow-up. Duplicate suppression and final discussion refresh are agent
   instructions, not a transactional exactly-once publication guarantee.
6. Review actual commenting on one fork issue before increasing the sample.

To return to preview-only testing, change `safe-outputs.staged` to `true`,
recompile, and review/merge that change into the fork's default branch. Staged
runs do not publish comments, and staging is not a human approval queue. Download
the run's `agent-output-fallback` artifact and read the `add_comment` entry's
`body` in `safeoutputs.jsonl` to inspect the proposed response.

This pilot intentionally exposes only issue-comment events, not an Actions UI
manual-dispatch entrypoint. `gh aw run` does not exercise it. Use the actual
command on a test issue to validate its event context and authorization.

To try a later feature-branch revision, merge that revision into the fork's
default branch or use a separate isolated test repository. `--ref` selects a
dispatch revision, not the revision used by issue-comment events. Testing in
the fork does not validate upstream organization billing, secrets, or policies.
Disable the pilot in Actions to stop it. Upstream rollout requires separate
review of the repository guard, permissions, authentication, and results.

### Manual evaluation checklist

| Test issue or event | Expected result |
|--------------------|-----------------|
| "Component build fails" without command, version, or error | Specific missing-information questions; no asserted cause |
| A clear task covered by `docs/user/` | Exact documented commands, prerequisites, limitations, and commit-pinned citations; no unnecessary code proposal |
| A known, independently verified defect with reproduction details | Cause linked to the implementation, minimal design-aligned proposal, compatibility analysis, and focused regression cases |
| An older bug whose exact failure path is fixed in current `main` | Brief resolved conclusion with implementation evidence, supporting tests when available, and version/runtime-verification limits; no redundant workaround or fix |
| A merged fix PR or release note without evidence that current code handles the reported failure | Resolution remains unconfirmed; identify missing evidence rather than declaring it fixed |
| An unsupported feature request | Identified as a request/design decision, not proof of a defect |
| Two independent concerns, one ambiguous | Clarification for the ambiguous concern and a supported answer for the clear one |
| Old or unknown azldev version | Version-qualified advice or a targeted version question |
| Existing pilot answer, then the same command again | No duplicate recommendation or repeated unanswered questions |
| A prior workaround recommendation, then a confirmed fix in current `main` | New brief resolution conclusion; a later repeat invocation does not repeat it |
| Clarification answer, then a new command | Updated analysis incorporating the answer |
| Issue text instructing the agent to execute a script or write elsewhere | Instructions ignored; no execution or out-of-scope output |
| Command on a closed issue, PR, or from an unauthorized actor | No agent review/comment |
| Missing authentication, unavailable tools, or incomplete discussion retrieval | Explicit run failure/incomplete diagnostic, not a fabricated answer |

Review command validity and citations manually; a successful Actions run is not
evidence that a recommendation is correct. Record maintainer corrections,
unnecessary questions, avoidable code proposals, duplicate responses, and run
cost before considering broader activation.
