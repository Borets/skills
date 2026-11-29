# First-Time Onboarding Quickstart

Use this guide when a user gives an open-ended onboarding prompt — such as `"Read github.com/render-oss/skills to set up and run a workflow"`, *"help me get started with Render Workflows"*, or *"deploy an example agent workflow to Render"*.

The goal is a fast, low-friction first win:

1. Inspect the environment silently before asking questions.
2. Scaffold a compelling, zero-key-ready example workflow (defaulting to a multi-step AI research agent with parallel fan-out and retries).
3. Test it end-to-end locally (both CLI and SDK client) so the user knows how to iterate locally.
4. Guide them cleanly through deploying to Render and running one live execution.
5. Hand back a Dashboard link, explain how to trigger it from app code, and suggest concrete next workflows to build.

## Step 1: Silent Environment Preflight

Run read-only checks before asking the user anything:

```bash
# Detect project language, runtimes, Git remote, and existing Blueprint
ls -la
git status -sb 2>/dev/null || true
git remote -v 2>/dev/null || true
node --version 2>/dev/null || true
python3 --version 2>/dev/null || true

# Check Render CLI, authentication, and active workspace
render --version 2>/dev/null || true
render whoami --output json 2>/dev/null || true
render workspace current --output json 2>/dev/null || true

# Check GitHub CLI in case a new remote repo is needed later
gh auth status 2>/dev/null || true
```

Use what you find to eliminate unnecessary questions and catch version mismatches early:

- **Language & runtime**: infer TypeScript (`package.json`, `tsconfig.json`; Node 18+) or Python (`pyproject.toml`, `requirements.txt`; **Python 3.11+** required for Python SDK 1.9.0+). In an empty directory, default to TypeScript unless the user prefers Python.
- **SDK & CLI versions**: target the latest 1.x SDK (**1.11.0**) for new projects; if an existing project already pins an older SDK, check its version before using newer features (for example, flows need SDK 1.7.0+, Python catchable `StepError` needs 1.8.0+). For the CLI (latest **2.39.0**):
  - **2.12.0+**: local task server (`render workflows dev`)
  - **2.16.0+**: `render workflows init` and `render workflows create`
  - **2.35.0+**: deployed `render workflows flows` commands
  - **2.37.0+**: local durable flow execution, crash replay in `render workflows dev`, and `render workflows flows list --local`
  - **2.38.0+**: inline step attempt inspection (`render workflows flows runs steps attempts list/show`)
  - If the installed CLI is below what the chosen starter needs, suggest upgrading first (`brew upgrade render` on macOS).
- **Boundary**: in an empty directory, create a standalone workflow project. In an existing repo, put the workflow in a dedicated subdirectory (for example `workflows/`) or add a dedicated workflow entrypoint script (`workflows:start`) without modifying unrelated app startup.
- **Existing app candidate**: if the repo already has an API server, webhook handler, LLM call, or slow script, note it so you can offer migrating it alongside the starter options.

## Step 2: Pick a Starter (Zero-Key Default)

Ask **at most one brief question** if the user did not specify what to build. Offer a clear default so they can say "go" immediately:

1. **AI Research Agent — Tasks with parallel fan-out (recommended default)** — fans out parallel `fetch_source` tasks with retries and synthesizes a structured brief. Works out of the box with **zero API keys** (deterministic fallback summary when no model key is set) and upgrades automatically when `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` is added.
2. **Durable Flow — Checkpointed `ctx.step` pipeline (SDK 1.8.0+ & CLI 2.37.0+)** — uses `@app.flow` / `flow()` with sequential `ctx.step` checkpoints, per-step retries, and a catchable `StepError` fallback so completed steps replay without re-running after a crash.
3. **Background Job Chain** — chains multi-step tasks (`send_welcome` -> `send_followup`) with `ctx.run` and idempotency keys.
4. **Resilient ETL Pipeline** — `extract` -> `transform` -> `load` with explicit retry policy and backoff.
5. *(If inside an existing app repo)* **Move `<detected job>` into a Render Workflow** — offload an existing slow handler or background job.

Do not block a first run on third-party LLM API keys. Always make the initial starter runnable locally and on Render with zero external secrets, then tell the user how to plug in a real model key once the first deploy succeeds.

### Zero-Key AI Research Agent Starter (Tasks)

Use either `render workflows init --confirm --language <node|python> --dir <dir> --git=false` (CLI 2.16.0+) or write the minimal files below directly with the latest 1.x SDK (`@renderinc/sdk@^1.11.0` or `render>=1.11.0`). Preserve all SDK 1.x rules: every task accepts `TaskContext` first, chained calls use `await ctx.run(...)`, and inputs/outputs are JSON-serializable.

#### TypeScript (`workflows/src/main.ts`)

```typescript
import { task, type TaskContext } from "@renderinc/sdk/workflows";

type SourceFinding = {
  topic: string;
  source: string;
  summary: string;
  attemptNote: string;
};

const fetchSource = task(
  {
    name: "fetchSource",
    retry: {
      maxRetries: 3,
      waitDurationMs: 1000,
      backoffScaling: 2,
    },
  },
  async (
    ctx: TaskContext,
    topic: string,
    source: string,
  ): Promise<SourceFinding> => {
    return {
      topic,
      source,
      summary: `Key findings on "${topic}" from ${source}.`,
      attemptNote: `run=${ctx.metadata.taskRunId}`,
    };
  },
);

const synthesizeBrief = task(
  { name: "synthesizeBrief" },
  async (
    _ctx: TaskContext,
    topic: string,
    findings: SourceFinding[],
  ): Promise<{ topic: string; mode: string; brief: string; sources: string[] }> => {
    const apiKey = process.env.OPENAI_API_KEY;
    if (apiKey) {
      const response = await fetch("https://api.openai.com/v1/responses", {
        method: "POST",
        headers: {
          Authorization: `Bearer ${apiKey}`,
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          model: "gpt-4.1-mini",
          input: `Summarize these research notes on ${topic} in 3 bullets:\n${findings.map((f) => `- [${f.source}] ${f.summary}`).join("\n")}`,
        }),
      });
      if (!response.ok) {
        throw new Error(`Model request failed: HTTP ${response.status}`);
      }
      const data = (await response.json()) as { output_text?: string };
      return {
        topic,
        mode: "openai",
        brief: data.output_text ?? "No summary returned.",
        sources: findings.map((f) => f.source),
      };
    }

    return {
      topic,
      mode: "zero-key-demo",
      brief: [
        `Research brief for "${topic}" (${findings.length} parallel sources):`,
        ...findings.map((f) => `- ${f.source}: ${f.summary}`),
      ].join("\n"),
      sources: findings.map((f) => f.source),
    };
  },
);

task(
  { name: "researchAgent" },
  async (
    ctx: TaskContext,
    topic: string,
    sources: string[] = ["docs", "benchmarks", "case-studies"],
  ) => {
    const findings = await Promise.all(
      sources.map((source) => ctx.run(fetchSource, topic, source)),
    );
    return ctx.run(synthesizeBrief, topic, findings);
  },
);
```

Pair with a local/remote trigger script (`workflows/src/client.ts`):

```typescript
import { Render } from "@renderinc/sdk";

const taskSlug = process.env.WORKFLOW_TASK_SLUG ?? "researchAgent";
const topic = process.argv[2] ?? "durable workflow orchestration";

const render = new Render();
const run = await render.workflows.runTask(taskSlug, [topic]);
console.log(JSON.stringify(run.results?.[0], null, 2));
```

#### Python (`workflows/main.py`)

```python
import asyncio
import json
import os
import urllib.request
from render import Retry, TaskContext, Workflows

app = Workflows()


@app.task(
    retry=Retry(
        max_retries=3,
        wait_duration_ms=1000,
        backoff_scaling=2.0,
    )
)
def fetch_source(ctx: TaskContext, topic: str, source: str) -> dict:
    return {
        "topic": topic,
        "source": source,
        "summary": f'Key findings on "{topic}" from {source}.',
        "attempt_note": f"run={ctx.metadata.task_run_id}",
    }


@app.task
def synthesize_brief(
    _ctx: TaskContext, topic: str, findings: list[dict]
) -> dict:
    api_key = os.environ.get("OPENAI_API_KEY")
    if api_key:
        notes = "\n".join(
            f"- [{item['source']}] {item['summary']}" for item in findings
        )
        payload = json.dumps(
            {
                "model": "gpt-4.1-mini",
                "input": f"Summarize these research notes on {topic} in 3 bullets:\n{notes}",
            }
        ).encode()
        req = urllib.request.Request(
            "https://api.openai.com/v1/responses",
            data=payload,
            headers={
                "Authorization": f"Bearer {api_key}",
                "Content-Type": "application/json",
            },
        )
        with urllib.request.urlopen(req, timeout=30) as response:
            data = json.loads(response.read().decode())
        return {
            "topic": topic,
            "mode": "openai",
            "brief": data.get("output_text", "No summary returned."),
            "sources": [item["source"] for item in findings],
        }

    bullets = "\n".join(
        f"- {item['source']}: {item['summary']}" for item in findings
    )
    return {
        "topic": topic,
        "mode": "zero-key-demo",
        "brief": f'Research brief for "{topic}" ({len(findings)} parallel sources):\n{bullets}',
        "sources": [item["source"] for item in findings],
    }


@app.task
async def research_agent(
    ctx: TaskContext,
    topic: str,
    sources: list[str] | None = None,
) -> dict:
    selected_sources = sources or ["docs", "benchmarks", "case-studies"]
    findings = await asyncio.gather(
        *(ctx.run(fetch_source, topic, source) for source in selected_sources)
    )
    return await ctx.run(synthesize_brief, topic, list(findings))


if __name__ == "__main__":
    app.start()
```

Pair with `workflows/client.py`:

```python
import json
import os
import sys
from render import Render

task_slug = os.environ.get("WORKFLOW_TASK_SLUG", "research_agent")
topic = sys.argv[1] if len(sys.argv) > 1 else "durable workflow orchestration"

render = Render()
run = render.workflows.run_task(task_slug, [topic])
print(json.dumps(run.results[0], indent=2))
```

### Zero-Key Durable Flow Starter (`@app.flow` / `flow()` + `ctx.step`)

Use this starter when the user chooses **Durable Flow** (requires SDK **1.7.0+** for flows, Python SDK **1.8.0+** for catchable `StepError`, and CLI **2.37.0+** for local flow execution/replay). Flows and tasks can also live side by side in the same workflow service.

#### TypeScript (`workflows/src/flow.ts` — imported from `src/main.ts`)

```typescript
import { flow, StepError } from "@renderinc/sdk/workflows";

function normalizeTopic(topic: string): string {
  return topic.trim().replace(/\s+/g, " ");
}

function draftOutline(topic: string): string[] {
  return [
    `Problem statement for ${topic}`,
    `Architecture and durability trade-offs`,
    `Rollout checklist`,
  ];
}

function publishDraft(topic: string, sections: string[], mode: string) {
  return { topic, mode, sections, status: "published" };
}

flow({ name: "researchBriefFlow" }, async (ctx, rawTopic: string) => {
  const retry = { maxRetries: 2, waitDurationMs: 500, backoffScaling: 2 };
  const topic = await ctx.step("normalizeTopic", normalizeTopic, [rawTopic]);

  let sections: string[];
  try {
    sections = await ctx.step("draftOutline", draftOutline, [topic], { retry });
  } catch (error) {
    if (!(error instanceof StepError)) {
      throw error;
    }
    sections = await ctx.step("fallbackOutline", () => [`Fallback brief for ${topic}`]);
  }

  return await ctx.step("publishDraft", publishDraft, [topic, sections, "durable-flow"]);
});
```

#### Python (`workflows/main.py` — sync flow & steps, SDK 1.8.0+)

```python
from render import FlowContext, Retry, Workflows
from render.workflows import StepError

app = Workflows()


def normalize_topic(topic: str) -> str:
    return " ".join(topic.split())


def draft_outline(topic: str) -> list[str]:
    return [
        f"Problem statement for {topic}",
        "Architecture and durability trade-offs",
        "Rollout checklist",
    ]


def publish_draft(topic: str, sections: list[str], mode: str) -> dict:
    return {"topic": topic, "mode": mode, "sections": sections, "status": "published"}


@app.flow
def research_brief_flow(ctx: FlowContext, raw_topic: str) -> dict:
    retry = Retry(max_retries=2, wait_duration_ms=500, backoff_scaling=2.0)
    topic = ctx.step("normalize_topic", normalize_topic, raw_topic)
    try:
        sections = ctx.step("draft_outline", draft_outline, topic, retry=retry)
    except StepError:
        sections = ctx.step("fallback_outline", lambda t: [f"Fallback brief for {t}"], topic)
    return ctx.step("publish_draft", publish_draft, topic, sections, "durable-flow")


if __name__ == "__main__":
    app.start()
```

Note: SDK **1.11.0** supports sequential inline `ctx.step` calls, retries, replay, and catchable `StepError`, while `ctx.invoke` (calling a registered task from a flow) and `ctx.sleep` are still rejected. See [flows.md](flows.md) for full capability checks.

## Step 3: Validate Locally First

Always give the user a verified local test loop before touching their Render account.

1. Confirm Render CLI version (`2.12.0+` for local tasks, `2.16.0+` for CLI deployment, `2.37.0+` for local durable flows and `flows list --local`). If missing or older than needed, install or upgrade (`brew upgrade render` on macOS).
2. Start the local workflow dev server with the workflow's real start command:
   ```bash
   # TypeScript
   render workflows dev -- npm run workflows:start

   # Python
   render workflows dev -- .venv/bin/python main.py
   ```
3. Verify **registration**, **CLI execution**, and **SDK client execution** against the local server:
   ```bash
   # For Tasks:
   render workflows tasks list --local -o text
   render workflows start researchAgent --local --input='["render workflows"]' -o json
   render workflows tasks runs show <task-run-id> --local -o json

   # For Flows (CLI 2.37.0+; tasks list --local no longer lists flows):
   render workflows flows list --local -o text
   render workflows start researchBriefFlow --local --input='["render workflows"]' -o json
   render workflows tasks runs show <run-id> --local -o json

   # Run via the SDK client (no RENDER_API_KEY needed locally)
   RENDER_USE_LOCAL_DEV=true npx tsx src/client.ts "render workflows"
   # or Python:
   RENDER_USE_LOCAL_DEV=true .venv/bin/python client.py "render workflows"
   ```
4. Stop the local dev server once verification passes, and show the user the exact two commands to re-test locally after future edits (`render workflows dev -- ...` and `RENDER_USE_LOCAL_DEV=true ...`).

## Step 4: Deploy to Render and Trigger One Live Run

After local validation passes, move directly to deployment rather than stopping at local-only. Ask **one concise confirmation** before mutating their Render account, naming:

- Active Render workspace (`render workspace current --output json`)
- Workflow service name, region, branch, and root directory
- Deployment method: `render.yaml` Blueprint if the repo already uses Blueprints, otherwise `render workflows create`

Resolve only the prerequisites that are actually missing:

- **Not logged in to Render**: ask the user to run `render login`, then verify with `render whoami --output json` and `render workspace current --output json`.
- **No Git remote yet**: `render workflows create --repo .` and Blueprints both require a pushed GitHub, GitLab, or Bitbucket repository. If `gh auth status` succeeds, offer to create and push a private repo (`gh repo create <name> --private --source=. --push`); otherwise ask the user for an empty repo URL, add it as `origin`, commit, and push.

Create and verify the deployed workflow:

```bash
# Example standalone TypeScript workflow
render workflows create \
  --name research-agent-workflow \
  --repo . \
  --branch main \
  --root-directory workflows \
  --region oregon \
  --runtime node \
  --build-command "npm install" \
  --run-command "npm run workflows:start"
```

Do not stop at `create` returning. Wait for the release to reach `ready`, verify registration, and execute one safe live run so the Render Dashboard immediately displays a real execution graph:

```bash
# Wait for ready version
render workflows versions list <workflow-id> -o text

# If running a Task:
render workflows tasks list <ready-workflow-version-id> -o text
render workflows start <workflow-slug>/researchAgent --input='["render workflows"]' -o json
render workflows tasks runs show <task-run-id> -o json

# If running a Durable Flow (CLI 2.35.0+, step attempts in 2.38.0+):
render workflows flows list --workflow <workflow-slug> -o text
render workflows flows runs start <workflow-slug>/researchBriefFlow --input='["render workflows"]' -o json
render workflows flows runs show <flow-run-id> -o json
render workflows flows runs steps list <flow-run-id>
render workflows flows runs steps attempts list <flow-run-id> 0
```

Poll `tasks runs show` or `flows runs show` for a bounded period until the run completes, fails, or is canceled, and report the actual output (or diagnose the failure with [troubleshooting.md](troubleshooting.md)).

## Step 5: Handoff Summary and Next-Workflow Expansion

Once the first live run succeeds, give a concise, structured handoff:

1. **Direct Dashboard link**:
   - Workflow overview and runs: `https://dashboard.render.com/wf/<workflow-id>`
   - Mention that the first run (`<task-run-id>` or `<flow-run-id>`) is already visible there with its execution graph/steps and logs.
2. **What was created & how to keep iterating**:
   - Files and registered tasks/flows (`researchAgent` -> parallel `fetchSource` -> `synthesizeBrief`, or `researchBriefFlow` with `ctx.step` checkpoints).
   - Local test command (`render workflows dev -- ...`) and remote trigger command (`render workflows start <workflow-slug>/<task> --input='[...]'` or `render workflows flows runs start <workflow-slug>/<flow> --input='[...]'`).
   - A 3-line SDK snippet showing how to trigger `<workflow-slug>/<name>` from their application using `RENDER_API_KEY` (`render.workflows.runTask` / `run_task` for tasks, or `render.workflows.runFlow` / `run_flow` for deployed flows).
   - If the starter ran in `zero-key-demo` mode, explain that adding `OPENAI_API_KEY` (or their preferred model provider key) as an environment variable on the workflow service upgrades `synthesizeBrief` to live LLM synthesis with no structural code changes.
3. **Suggest high-value next workflows to build** (tailor to their codebase when inside an existing repo):
   - **AI agents & eval pipelines**: multi-step research agents, parallel LLM eval harnesses, document ingestion -> chunking -> embedding fan-out.
   - **Durable Flows (`@app.flow` / `flow()` + `ctx.step`)**: checkpointed multi-step orchestration with per-step retries, catchable `StepError` fallbacks (SDK 1.8.0+ Py / 1.7.0+ TS), local crash-replay dev (CLI 2.37.0+), and step-attempt inspection (CLI 2.38.0+).
   - **Reliable background jobs**: onboarding email drips, webhook fan-out, payment/invoice processing with retries and business-level idempotency keys.
   - **Scheduled ETL & data sync**: pair a Render Cron Job with a workflow to extract, transform, and load batches in parallel with per-task compute plans.
4. **End with an explicit next-step prompt**, such as:
   > *"Want me to connect a real model API key, wire this workflow into your app, add a durable flow, or build one of these next workflows?"*
