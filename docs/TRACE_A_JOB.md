# Trace two WebMCP jobs from submission to evidence

A slow model leaves the browser waiting. Before clicking Run again, answer two questions. Was a job accepted? Did the provider already execute it? This lab uses the demo's own [native check](webmcp-check.js) to distinguish those events.

For the wider design problem, see [AIMEC's guide to tracing agent workflows](https://aimec.io/ai-agent-observability-in-production/). Here you can inspect one specific implementation with synthetic data.

## Run the experiment locally

1. Follow the [local setup](../README.md) and open `http://localhost:8020` in a WebMCP-capable browser. Confirm seven registered tools. Check the [registration code](../framework/services/operator_ui/public/webmcp.js) if you want to see the input contracts.
2. Select **Invoice automation**. Leave the Run button alone. Keep the same tab and session for the entire exercise.
3. Read [webmcp-check.js](webmcp-check.js) before running it in the demo page console as described in the [walkthrough](JUDGE_GUIDE.md). It submits two jobs **in sequence**. The second starts only after the first check finishes.
4. While waiting, inspect `window.aimecNativeCheckJobs` in that tab. Copy the label and ID for each accepted job into the worksheet. Keep IDs local.

| Observation | ROI tool | Analyst → Architect |
| --- | --- | --- |
| Job ID | | |
| Final state | | |
| Result present? | | |
| Digest verified? | | |
| Provider execution count | | |
| Architect output present? | N/A | |

## Read the evidence

The discovery calls list available capabilities. They do not tell you whether a particular request ran. Follow the ID returned by `run_tool` or `delegate_task` into these three reads. Each takes the same object, `{"job_id":"<your job ID>"}`.

| Read | Look for | Question it answers |
| --- | --- | --- |
| `get_task_status` | `state` | Has this job reached a terminal state? |
| `get_task_result` | `result` | Did the job return a payload? |
| `get_execution_evidence` | `result_digest_verified` and `provider_execution_count` | Does the saved output match its digest, and how many top-level provider executions were recorded? |

The expected result is one recorded provider execution **per top-level job**. The delegated case also needs `result.architect_handoff.architecture`. In this implementation the Analyst calls the Architect inside the advisory service. Counting the two role names as two provider executions would give you the wrong expected value.

## Diagnose a partial run

- **No ID yet.** Check discovery and the submission response. An absent console entry alone cannot establish whether a request reached the server.
- **An ID and a timeout.** The check stops polling after its deadline. Read status using the original ID in the same session before deciding what to do. A timeout does not cancel a job.
- **Completed with missing evidence.** Keep the observations separate. Report which field was absent or unexpected. Re-running a new job cannot validate the first one's output.
- **Both checks passed.** Now change the question. Would a lower automation share make the recommendation uneconomic? A matching digest can tell you whether the saved result changed. It cannot validate the assumptions that produced it.

For a reproducible issue report, include the commit, browser version, synthetic preset, last observed state and the check booleans. Omit cookies, session data and real business records.
