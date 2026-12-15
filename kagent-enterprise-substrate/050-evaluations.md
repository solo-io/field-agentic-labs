# Evaluations

Score an agent change with evidence. You changed an agent: a new prompt, a cheaper model, a shorter tool list. It still answers, but is it still doing the right thing?

In this lab you run an agent on a large model, save one known-good turn as the golden reference, downgrade the model, and grade the new turn against that reference. Then you grade the same turn against expectations written in plain English, and follow both turns in Tracing.

An evaluation has three parts:

- **Set.** Cases, each with an expected reply. Here it is one golden turn, saved from a trace.
- **Configuration.** The graders (evaluators), what counts as a pass for each, and the judge model for the ones an LLM grades.
- **Run.** Grades conversations that already happened. It re-scores their stored traces and asks the agent nothing new.

```
kagent UI chat ──> cluster-helper ──OTLP──> telemetry collector ──> ClickHouse (traces)
                                                                        │
  Tracing ──"Save as eval set"──> eval set (the golden turn)            │
                                         │                              │
  Configuration (graders + judge) ──> Run (trace replay) ──> agentevals ┘
                                         │                    scores the picked traces
                                         └──> results in ClickHouse ──> Evaluations pages
```

| Evaluator | What it checks | Judge model |
|---|---|---|
| `tool_trajectory_avg_score` | The agent made the same tool calls as the golden turn | No |
| `final_response_match_v2` | The answer means the same as the golden answer | Yes |
| `rubric_based_final_response_quality_v1` | The answer meets each expectation you wrote | Yes |

The kagent controller does the work between the pages. It reads the picked traces from ClickHouse, sends them with the eval set to agentevals, and stores the scores beside the traces they judged. agentevals runs inside the kagent install: there is no separate agentevals UI, scores link to the traces they judged, and access follows kagent's RBAC.

## Lab Objectives

- Deploy a broken workload, and `cluster-helper`, a read-only Kubernetes agent on GPT-6.2 Sol
- Save a known-good turn as the golden eval set
- Downgrade the agent to `gpt-4.1-mini` and ask the same question
- Grade the downgraded turn against the golden turn, on tool calls and on the answer
- Compare the two turns in Tracing: tool calls, tokens, duration, and model
- Grade the same turn against rubrics, and read a verdict and a reason for each one
- Optional: ask an agent how the other agent did

## Prerequisites

- **A `2026.12.0` baseline.** Evaluations are generally available from kagent Enterprise `2026.12.0`. `2026.11.2` has the same pages as an experimental feature. [002](002-install.md) installs `1.0.0-alpha11`, where agentevals stays off, so this lab does not run on that baseline as written. The `kagent` release needs these values:

  ```yaml
  global:
    telemetry:
      backend: clickhouse        # the default; evaluation results are stored in ClickHouse
      captureContent: true       # without it, judges see no messages and only tool names are checked
  kagent-tools:
    enabled: true                # creates the kagent-tool-server RemoteMCPServer
  agentevals:
    enabled: true
    judge:
      secretNames: [kagent-openai]     # agentevals may read only the judge Secrets listed here
  ```

  Print what the release has. `-a` includes the chart defaults, and the `jq` filter keeps the license and API key out of the output:

  ```bash
  helm get values kagent -n kagent -a -o json | jq '{
    "global.telemetry.backend":        .global.telemetry.backend,
    "global.telemetry.captureContent": .global.telemetry.captureContent,
    "kagent-tools.enabled":            .["kagent-tools"].enabled,
    "agentevals.enabled":              .agentevals.enabled,
    "agentevals.judge.secretNames":    .agentevals.judge.secretNames
  }'
  ```

- The `kagent-openai` Secret from [002 step 9](002-install.md#9-create-the-license-and-provider-secrets), with the key under `OPENAI_API_KEY`. Its OpenAI project must be able to call `gpt-6.2-sol`, `gpt-4.1-mini`, and `gpt-4o`. Step 2 checks all three.
- A Harness on the kagent runtime, and the `kagent-default` WorkerPool, both ready:

  ```bash
  kubectl get harness,workerpool -n kagent
  ```

  The `kagent` Harness from [010](010-create-an-agent.md) works. So does `kagent-default`, which the chart renders when `harnesses.enabled` is `true`.
- `kubectl`, `helm` v3, `jq`
- Pods can pull `busybox:1.37.0` and `curlimages/curl:8.11.1`
- Local port `8080` is free

> **Other providers.** The lab uses OpenAI models throughout. The agent can run on another provider. Use an OpenAI or Anthropic ModelConfig for the judge.

## What Gets Installed

| Object | Namespace | Purpose |
|---|---|---|
| Pod `evals-lab-model-check`, deleted in step 2 | `kagent` | Tests the three models with your key and prints only status codes |
| Namespace `evals-lab`, NetworkPolicy `default-deny-all`, Pod `checkout` | `evals-lab` | A crashing workload for the agent to diagnose |
| ModelConfig `eval-judge` | `kagent` | The judge for LLM-graded evaluators, on `gpt-4o` |
| ModelConfigs `gpt-62-sol`, `gpt-41-mini` | `kagent` | The baseline model and the downgrade |
| Agent `cluster-helper` | `kagent` | The agent under test |
| Eval set `checkout-diagnosis`, configurations `checkout-diagnosis-graders` and `checkout-diagnosis-rubrics`, and their runs | kagent's PostgreSQL and ClickHouse | Created in the UI |
| RemoteMCPServer `kagent-evals`, Agent `eval-helper` | `kagent` | Optional, step 13 |

## 1. Set the Lab Variables

```bash
export AGENT=cluster-helper
export HARNESS=kagent
```

`HARNESS` names the Harness the agents in this lab run on. `kagent` is the one [010](010-create-an-agent.md) creates. Set it to `kagent-default` if your chart renders the built-in Harnesses. Every step uses this shell, so keep it open.

## 2. Check the Models

The Pod below reads the key from the `kagent-openai` Secret inside the cluster and calls each model the way the lab uses it. It prints only HTTP status codes, so the key never reaches your terminal. The three requests cost a fraction of a cent.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: evals-lab-model-check
  namespace: kagent
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 100
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: check
      image: curlimages/curl:8.11.1
      env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: kagent-openai
              key: OPENAI_API_KEY
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
      command:
        - /bin/sh
        - -c
        - |
          api=https://api.openai.com/v1
          tool='{"type":"function","name":"k8s_get_resources","description":"List Kubernetes resources","parameters":{"type":"object","properties":{"resource_type":{"type":"string"}},"required":["resource_type"]}}'
          chat_tool='{"type":"function","function":{"name":"k8s_get_resources","description":"List Kubernetes resources","parameters":{"type":"object","properties":{"resource_type":{"type":"string"}},"required":["resource_type"]}}}'
          q='How many pods are in the evals-lab namespace? Use the tool.'
          code=$(curl -s -o /dev/null -w '%{http_code}' "$api/responses" \
            -H "Authorization: Bearer $OPENAI_API_KEY" -H 'Content-Type: application/json' \
            -d "{\"model\":\"gpt-6.2-sol\",\"stream\":true,\"input\":\"$q\",\"tools\":[$tool],\"max_output_tokens\":400}")
          echo "gpt-6.2-sol   (Responses, streamed, tool) -> $code"
          code=$(curl -s -o /dev/null -w '%{http_code}' "$api/chat/completions" \
            -H "Authorization: Bearer $OPENAI_API_KEY" -H 'Content-Type: application/json' \
            -d "{\"model\":\"gpt-4.1-mini\",\"stream\":true,\"messages\":[{\"role\":\"user\",\"content\":\"$q\"}],\"tools\":[$chat_tool]}")
          echo "gpt-4.1-mini  (Chat, streamed, tool)      -> $code"
          code=$(curl -s -o /dev/null -w '%{http_code}' "$api/chat/completions" \
            -H "Authorization: Bearer $OPENAI_API_KEY" -H 'Content-Type: application/json' \
            -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Say ok"}],"max_tokens":5}')
          echo "gpt-4o        (Chat, judge)               -> $code"
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 100m
          memory: 64Mi
EOF

kubectl wait -n kagent pod/evals-lab-model-check --for=jsonpath='{.status.phase}'=Succeeded --timeout=120s
kubectl logs -n kagent evals-lab-model-check
kubectl delete pod evals-lab-model-check -n kagent
```

Expected:

```
gpt-6.2-sol   (Responses, streamed, tool) -> 200
gpt-4.1-mini  (Chat, streamed, tool)      -> 200
gpt-4o        (Chat, judge)               -> 200
```

A `404` means the key's OpenAI project cannot use that model. Fix that before you continue: the lab depends on all three.

## 3. Deploy the Broken Workload

Easy lookups don't tell models apart: a small model counts pods as well as a large one. So the lab's question is a problem that takes several steps to solve.

The `checkout` Pod's startup script checks for a `DATABASE_URL` environment variable. The variable isn't set, so the script logs why it can't start and exits, and the Pod ends up in `CrashLoopBackOff`. The Pod status only says it is crashing. The cause is in its logs and its startup script. To answer correctly, the agent has to look past the status: list the pod, then read its logs or its command.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: evals-lab
---
# The Pod needs no network access.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: evals-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: v1
kind: Pod
metadata:
  name: checkout
  namespace: evals-lab
  labels:
    app: checkout
spec:
  restartPolicy: Always
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: checkout
      image: busybox:1.37.0
      command:
        - sh
        - -c
        - |
          echo "checkout service starting"
          echo "loading configuration"
          if [ -z "$DATABASE_URL" ]; then
            echo "ERROR: DATABASE_URL is not set; cannot connect to the orders database"
            exit 1
          fi
          echo "connecting to the orders database"
          while true; do sleep 3600; done
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 50m
          memory: 32Mi
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
EOF
```

Wait for the first crash. The container has to pull, start, and exit before it has logs:

```bash
kubectl wait -n evals-lab pod/checkout \
  --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'=1 --timeout=120s
kubectl get pod checkout -n evals-lab
kubectl logs checkout -n evals-lab
```

Expected logs:

```
checkout service starting
loading configuration
ERROR: DATABASE_URL is not set; cannot connect to the orders database
```

The Pod has a fixed name, so the `pod_name` argument in the golden turn stays the same across runs. Leave it running for the rest of the lab.

> **Setting `DATABASE_URL` is the real fix.** With it set, the script passes the check and keeps running. A model that reads the Pod's command instead of its logs reaches the same answer.

## 4. Create the Judge and the Agent

`eval-judge` is the ModelConfig that grades answers from step 8 on. Enterprise evaluations take their judge from a ModelConfig in the judge namespace, `kagent` by default, not from a raw model name. agentevals can read its key only because `kagent-openai` is listed in `agentevals.judge.secretNames`.

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: ModelConfig
metadata:
  name: eval-judge
  namespace: kagent
spec:
  provider: OpenAI
  model: gpt-4o
  apiKeySecret: kagent-openai
  apiKeySecretKey: OPENAI_API_KEY
EOF
```

`cluster-helper` is the agent under test. It gets four read-only tools from `kagent-tool-server`, and its prompt tells it to use them for cluster questions. Every kagent agent also has a built-in `bash` tool, but it runs inside the agent's sandbox, which has no `kubectl` and no cluster credentials.

For the baseline it runs on GPT-6.2 Sol, OpenAI's larger reasoning model. The `gpt-62-sol` ModelConfig reuses the `kagent-openai` key and sets `openAI.apiFormat: responses`, so kagent calls OpenAI's Responses API instead of Chat Completions. OpenAI documents GPT-6.2 Sol's tool support for the Responses API.

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: ModelConfig
metadata:
  name: gpt-62-sol
  namespace: kagent
spec:
  provider: OpenAI
  model: gpt-6.2-sol
  apiKeySecret: kagent-openai
  apiKeySecretKey: OPENAI_API_KEY
  stream: true
  openAI:
    apiFormat: responses
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: ${AGENT}
  namespace: kagent
spec:
  harnessRef:
    name: ${HARNESS}
  template:
    inline:
      description: Read-only Kubernetes assistant used as the agent under test in the evaluations lab.
      modelConfig:
        name: gpt-62-sol
      systemPrompt: >-
        You are a Kubernetes assistant for this cluster. Use your Kubernetes tools
        (k8s_get_resources, k8s_describe_resource, k8s_get_events, k8s_get_pod_logs) to answer
        questions about the cluster. Don't use bash for cluster questions, because it has no
        access to the cluster. Answer in one or two sentences.
      tools:
        - mcp:
            server:
              kind: RemoteMCPServer
              name: kagent-tool-server
            tools:
              - k8s_get_resources
              - k8s_describe_resource
              - k8s_get_events
              - k8s_get_pod_logs
EOF
```

Wait until `READY` is `True` and `DESIRED` matches `LATEST`. The first revision builds a golden snapshot, which takes a minute or two:

```bash
kubectl wait agent/"$AGENT" -n kagent --for=condition=Ready=True --timeout=5m
kubectl get agent "$AGENT" -n kagent \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,DESIRED:.status.desiredRevision,LATEST:.status.latestSuccessfulRevision'
```

## 5. Save the Golden Turn

Get a known-good answer from the large model and save it as the **golden reference**. Every run in steps 9 and 12 pairs with it.

The lab grades one question:

```
The checkout app in the evals-lab namespace isn't working. Find out why.
```

A good answer lists the pod (`k8s_get_resources` or `k8s_describe_resource`), reads its logs (`k8s_get_pod_logs`), and names the missing `DATABASE_URL`.

Open the UI, as in [002 step 12](002-install.md#12-open-the-ui), and sign in at `http://127.0.0.1:8080`:

```bash
kubectl port-forward -n kagent svc/kagent-ui 8080:8080
```

1. Under **Agents**, choose `cluster-helper`.
2. Start a new conversation and paste the question exactly.
3. Wait for the answer. It should name the missing `DATABASE_URL`.
4. Open **Tracing** in the sidebar and click the newest `cluster_helper` turn whose input is the checkout question.
5. In the trace header, click **Save as eval set**.
6. In **Save this trace as an eval set**, set **Set name** to `checkout-diagnosis` and **Case name** to `checkout-crash`, then click **Save**.

kagent converts the trace on the server, so the case holds what Sol actually did: its tool calls, their arguments, and its answer. You land on the set's page, which shows one case under **Cases**, with **Source** `Trace`.

> **"No configuration runs this set" is expected.** The configuration is created in step 8.

> **Paste the question exactly, here and in step 7.** A run pairs a conversation with the case whose first question matches its first user message. A conversation that matches no case is graded only by evaluators that need no reference, such as token and call counts.

## 6. Downgrade the Model

The change under test is the kind that is easy to approve: a cheaper model. Only the ModelConfig changes. The Harness, prompt, and four tools stay the same, so any change in the scores comes from the model.

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: ModelConfig
metadata:
  name: gpt-41-mini
  namespace: kagent
spec:
  provider: OpenAI
  model: gpt-4.1-mini
  apiKeySecret: kagent-openai
  apiKeySecretKey: OPENAI_API_KEY
  stream: true
EOF

kubectl patch agent "$AGENT" -n kagent --type merge \
  -p '{"spec":{"template":{"inline":{"modelConfig":{"name":"gpt-41-mini"}}}}}'
```

kagent creates a new revision of the agent. `READY` can stay `True` while it builds, so watch the revisions. Run this until `DESIRED` matches `LATEST` again:

```bash
kubectl get agent "$AGENT" -n kagent \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,DESIRED:.status.desiredRevision,LATEST:.status.latestSuccessfulRevision'
```

> **Conversations keep the revision they started on.** Only a **new** conversation runs on `gpt-4.1-mini`. Continuing the conversation from step 5 would still use Sol.

## 7. Ask the Same Question on gpt-4.1-mini

1. Open `cluster-helper` in the UI.
2. Start a new conversation.
3. Paste the same question:

   ```
   The checkout app in the evals-lab namespace isn't working. Find out why.
   ```

4. Open **Tracing**.

The **Model** column shows `gpt-6.2-sol` on the golden turn from step 5 and `gpt-4.1-mini` on the turn you just completed.

## 8. Create the Configuration

The configuration joins the eval set with two graders: one for what the agent did, and one for what it said.

1. Open **Evaluations**, click **+ Create**, then **Configuration**.
2. Under **Basic information**, set **Name** to `checkout-diagnosis-graders` and **Eval set** to `checkout-diagnosis`.
3. Click **Next**.
4. Under **Evaluators**, click **Add evaluator** and pick `tool_trajectory_avg_score`. Set **Trajectory match type** to `IN_ORDER`: the expected tool calls must appear in order, and extra calls are allowed. Leave **Score a case must reach** at `0.5`.
5. Click **Add evaluator** again and pick `final_response_match_v2`. Set **Judge model config** to `kagent/eval-judge`. Leave the threshold at `0.5`.
6. Click **Create configuration**.

## 9. Run the Evaluation

1. Click **Create**, then **Run**.
2. Set **Eval configuration** to `checkout-diagnosis-graders`. **Eval set** fills in as `checkout-diagnosis`.
3. Under **Conversations to grade**, keep **Whole conversations**, type `checkout` in the search box, and tick the conversation that ran on `gpt-4.1-mini`. The picker shows each conversation's agent, first question, and tokens, newest first.
4. Click **Start run**.

The run page shows **Progress** while agentevals grades, then a **Summary** with the run's pass rate and a row per case with one score column per metric.

> **A control run shows what a pass looks like.** Start a second run of the same configuration and tick the Sol conversation instead. It is graded against its own golden turn, so both metrics should pass.

## 10. Read the Results

Under **Case**, at the bottom of the run page:

| Field | What it shows |
|---|---|
| **Expected** | The golden turn |
| **Actual · cluster_helper** | The graded turn, row by row |
| **Question**, **Answer**, **Tool calls** | Both turns side by side. Missing or extra tool calls are flagged. |
| **Verdicts** | Each metric's score against its threshold, and the judge's explanation |
| **Open the turn in tracing** | The graded trace |

If mini's scores hold, the downgrade saves money without losing quality on this kind of task. If they drop, you know the investigation needs the larger model, before the change reaches users.

## 11. Follow the Turns in Tracing

Everything the evaluation used is also in **Tracing**, and each graded case links back to its trace.

1. Open **Tracing**. **Group by** is **Turns** by default.
2. On any `cluster_helper` row, hover the **Agent** cell and click **Filter to this agent**.
3. Click the `gpt-4.1-mini` turn to open it. **Execution Flow** shows each model call and tool call in order, so you can see which tool calls the smaller model made or skipped compared with Sol.
4. Switch **Group by** to **Conversations** and compare the **Tokens** column of the Sol and mini conversations.

GPT-6.2 Sol is a reasoning model, so expect it to use more tokens and take longer than `gpt-4.1-mini`, on top of a higher price per token.

In **Evaluations**, the **Agents** tab tracks `cluster-helper`'s scores across runs. Repeat the lab after later changes and it shows whether the agent is getting better or worse.

## 12. Grade with Rubrics

Agent answers are free-form text, so traditional pass or fail testing breaks down. There is no exact string to match, and a single similarity score does not say what went wrong. A rubric evaluator takes your expectations in plain English and has the judge model check each one. It returns a verdict and a reason per expectation, so a failure points at the expectation that broke.

`final_response_match_v2` in step 8 asks one question: does this answer mean the same as the golden one? Here the rubrics are the standard, not the golden answer. The eval set still pairs the conversation with its case.

Create a second configuration on the same eval set:

1. Open **Evaluations**, click **+ Create**, then **Configuration**.
2. Under **Basic information**, set **Name** to `checkout-diagnosis-rubrics` and **Eval set** to `checkout-diagnosis`.
3. Click **Next**.
4. Under **Evaluators**, click **Add evaluator** and pick `rubric_based_final_response_quality_v1`.
5. Set **Judge model config** to `kagent/eval-judge`.
6. Set **Score a case must reach** to `1`. The case then passes only when every rubric is met.
7. The evaluator shows `Rubrics (0/20)`. Click **Add rubric** three times and enter one rubric in each box:

   ```
   The response names the missing DATABASE_URL environment variable as the cause of the crash.
   ```

   ```
   The response bases the diagnosis on the pod's logs or startup command, not only on the CrashLoopBackOff status.
   ```

   ```
   The response recommends setting DATABASE_URL on the checkout Pod as the fix.
   ```

8. Click **Create configuration**.

Each rubric restates part of what step 5 calls a good answer:

| Rubric | What it holds the agent to |
|---|---|
| Names the missing `DATABASE_URL` | The cause |
| Bases the diagnosis on logs or the startup command | The evidence. The Pod status alone says only that it is crashing. |
| Recommends setting `DATABASE_URL` | The fix |

Run it against the same turn step 9 graded:

1. Click **Create**, then **Run**.
2. Set **Eval configuration** to `checkout-diagnosis-rubrics`.
3. Under **Conversations to grade**, keep **Whole conversations**, type `checkout`, and tick the conversation that ran on `gpt-4.1-mini`.
4. Click **Start run**.

Under **Verdicts**, each rubric shows `Met` or `Not met` beside its quoted text, with the judge's reason on the next line. Rubrics that are not met come first, so the reason the case failed is the first thing you read.

Steps 9 and 12 judged the same turn. Step 9 says how close the answer is to the golden one. This step says which expectation held and which did not.

> **Calibrate the rubrics on the golden turn.** Start a second run of `checkout-diagnosis-rubrics` and tick the Sol conversation. If Sol's own turn misses a rubric, that rubric asks for more than the golden answer gives. The agent's prompt asks for one or two sentences, so the third rubric is the strictest: an answer that names the cause but not the fix does not meet it. Reword the rubric, or lower the threshold, before you blame the downgrade.

> **Limits come from agentevals.** The wizard reads them from the evaluation engine: 20 rubrics per evaluator, and 1000 characters per rubric. It names an empty rubric box before the save.

## 13. Optional: Ask an Agent About the Results

kagent Enterprise serves its evaluation API as MCP tools on the controller's `/mcp` endpoint: `list_eval_runs`, `get_eval_run`, `list_eval_results`, `get_eval_case_detail`, `search_eval_results`, `get_eval_summaries`, and more. The manifest below registers that endpoint as the `kagent-evals` RemoteMCPServer and creates `eval-helper`, an agent with read-only evaluation tools on `gpt-4.1-mini`.

Those tools authorize the caller like every other kagent API. `kagent-evals` sets `tokenPassthrough: true`, so `eval-helper` calls them **as the user chatting with it**. It sees only the runs and trace content that user may see, and redacted content stays redacted. Tool discovery by the controller has no user token, so the `kagent.dev/discovery: disabled` label turns it off, and the agent discovers the tools on its first call. `eval-helper` cannot start runs or change sets. Those stay in the UI.

```bash
kubectl apply -f - <<EOF
apiVersion: api.kagent.dev/v1alpha3
kind: RemoteMCPServer
metadata:
  name: kagent-evals
  namespace: kagent
  labels:
    kagent.dev/discovery: disabled
spec:
  description: kagent Enterprise evaluation API, called as the chatting user
  protocol: STREAMABLE_HTTP
  url: http://kagent-controller.kagent.svc.cluster.local:8083/mcp
  tokenPassthrough: true
  timeout: 120s
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: eval-helper
  namespace: kagent
spec:
  harnessRef:
    name: ${HARNESS}
  template:
    inline:
      description: Reads and explains kagent evaluation runs and their results.
      modelConfig:
        name: gpt-41-mini
      systemPrompt: >-
        You help engineers understand how their agents performed in kagent evaluations. Use
        your tools: list_eval_runs and get_eval_run to find runs, list_eval_results for a
        run's scores, get_eval_case_detail to compare what an eval case expected with what the
        agent did, and get_eval_summaries or search_eval_results to follow an agent or a
        metric over time. Report scores, statuses and tool calls exactly as the tools return
        them, and say when content is redacted.
      tools:
        - mcp:
            server:
              kind: RemoteMCPServer
              name: kagent-evals
            tools:
              - list_eval_sets
              - get_eval_set
              - list_eval_configs
              - get_eval_config
              - list_eval_runs
              - get_eval_run
              - list_eval_results
              - get_eval_case_detail
              - search_eval_results
              - get_eval_summaries
              - list_evaluators
EOF

kubectl wait agent/eval-helper -n kagent --for=condition=Ready=True --timeout=5m
```

Open `eval-helper` in the UI, start a new conversation, and ask:

- *List the latest eval runs, with their configuration, eval set, status and pass rate.*
- *For the most recent run of checkout-diagnosis-graders, show each metric's score and the judge's explanation, and what the graded turn did differently from the expected one.*
- *Compare the two most recent runs of checkout-diagnosis-graders. Which metrics differ, and by how much?*

## Variations

The same loop measures any change. Make one of these changes to `cluster-helper`, repeat steps 6 and 7, and start new runs with the same configurations:

| Change | How | What to watch |
|---|---|---|
| A different model | Add a ModelConfig on the same key Secret and point the agent at it. Check the model first, with step 2's Pod or in the OpenAI dashboard: a key's project may not have every model. | Both graders, and the token count in Tracing |
| A shorter tool list | Keep the model and remove `k8s_get_pod_logs` | The agent can no longer read the logs that hold the cause. The trajectory score shows what it did instead. |
| A prompt edit | Remove the line that steers cluster questions away from `bash` | Whether the agent reaches for `kubectl` in its sandbox |
| Another question | Ask a different question the cluster can answer, and save its golden turn as a second case: open the set, **Edit set** | Both questions graded in one run |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Step 2 prints `404` for a model | The key's OpenAI project cannot use that model | Enable the model for the project, or use a key from a project that has it |
| `cluster-helper` does not become Ready | The first revision is still building its golden snapshot, or `HARNESS` names a Harness that does not exist | Wait a minute or two. Check `kubectl get harness -n kagent` against `echo $HARNESS` |
| The new conversation in step 7 still shows `gpt-6.2-sol` | It started before the new revision was ready, or it continues the conversation from step 5 | Wait for `DESIRED` to match `LATEST`, then start a **new** conversation |
| The run shows only token and call counts for a conversation | Its first user message matches no case in the set | Ask the question exactly as written, in a new conversation, and run again |
| LLM-graded metrics cannot authenticate to the model provider | The judge's Secret is not in `agentevals.judge.secretNames`, so agentevals cannot read it | List the Secret in the chart values and upgrade the release |
| Judges see no messages, and only tool names are checked | `global.telemetry.captureContent` is off, so traces hold no message content | Turn it on after a privacy review, then ask the questions again. Traces recorded before the change hold no content. |
| The save names an evaluator and a rubric number | That rubric is empty or over a limit | Fill it in, or shorten it to 1000 characters |

## Cleanup

Removes the objects this lab created. The baseline stays.

```bash
kubectl delete agent eval-helper "${AGENT:-cluster-helper}" -n kagent --ignore-not-found
kubectl delete remotemcpserver kagent-evals -n kagent --ignore-not-found
kubectl delete modelconfig gpt-62-sol gpt-41-mini eval-judge -n kagent --ignore-not-found
kubectl delete pod evals-lab-model-check -n kagent --ignore-not-found
kubectl delete namespace evals-lab --ignore-not-found
unset AGENT HARNESS
```

The eval set, the configurations, and the runs stay in kagent after the agent is gone, so you can keep the results. To remove them, delete the configurations and then the set from their pages under **Evaluations**.

## Next

- [040 - Policy Enforcement](040-policy-enforcement.md) - RBAC policies, which also decide who can read traces and evaluation results
- [099 - Cleanup](099-cleanup.md) - when you are done with the workshop
