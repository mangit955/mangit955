# Manas Raghuwanshi

I build runtimes for AI agents. That is the code between a model's output and a change you can trust: tool execution, sandboxes, durable state, verification, evals, and what context really costs.

A model saying "done" is a claim. A passing check is evidence. Every number on this page links to the report behind it, including what the run did not show.

[manasr.dev](https://manasr.dev) · [LinkedIn](https://www.linkedin.com/in/manas-raghuwanshi-526a55291) · [X](https://x.com/Ragu_dev23) · [manasr955@gmail.com](mailto:manasr955@gmail.com)

## Measured

| What | Result | Report |
|---|---|---|
| Terminal-Bench 2.1, nap vs. OpenAI's Codex CLI on the same model, 79 tasks | **56 vs. 53 passed** (70.9% vs. 67.1%). A statistical tie, at about twice the cost per task | [write-up](https://github.com/mangit955/nap/blob/main/docs/napbench-terminal-bench-compare.md) · [every step on Harbor Hub](https://hub.harborframework.com/jobs/581336da-cc46-4600-8b88-45b52fe637d5) |
| False "done" claims on Terminal-Bench 2.1, without → with nap's reviewer | **15 of 24 → 5 of 19** | [measurement](https://github.com/mangit955/nap/blob/main/docs/napbench-terminal-bench-reviewer.md) |
| nap cluster load test at 100 concurrent turns | **2,422 turns, 0 sequence gaps, 0 duplicates**, 20 ms p95 event delivery | [scale report](https://github.com/mangit955/nap/blob/main/docs/scaling-cluster.md) |
| Woopcode tool-history compaction | **36–43% smaller peak prompts**. Shipped off by default, because cached tokens fell from 18.1M to 1.1M | [measurement](https://github.com/mangit955/woop-code#how-it-is-measured) |
| Founding Harness release evals, 3 runs | **24/25 cases, 13/13 mandatory** every run, about $0.0175 per run | [results](https://github.com/mangit955/founding-harness/blob/main/docs/results.md) |

Self-run, not leaderboard entries. Each report says how it was run and where it falls short.

## Projects

### [nap](https://github.com/mangit955/nap) · a cloud coding agent that hands back a verified commit

You describe an app and close the tab. A worker runs the turns in an E2B sandbox, and the browser picks up where it left off from a Postgres event log.

- Each turn commits the workspace and runs the project's own checks from `package.json`. Only a passing commit becomes a checkpoint. A failure opens one bounded repair turn.
- After the checks pass, a second model reviews the work by running commands. A problem it proves sends the agent back. One it only suspects goes into the pull request description for a person to judge.
- 7,645 tests in the fast suite. Runs on Terminal-Bench through its own [Harbor adapter](https://github.com/mangit955/nap/tree/main/harbor).

[Try it](https://nap-tawny.vercel.app) · [watch a session](https://nap-tawny.vercel.app/replay/reading-list) · [architecture](https://nap-tawny.vercel.app/docs/architecture)

### [Woopcode](https://github.com/mangit955/woop-code) · a terminal coding agent that asks before it acts

Bun and TypeScript, with Gemini, OpenAI and Anthropic adapters.

- Every edit shows as a diff before it is written. Plan mode withholds write tools, and the runtime rejects writes even if the model tries.
- The approval classifier parses shell structure. `git status && rm -rf build` asks, so does anything inside `$(...)`, and an unknown command counts as destructive.
- Context changes are tested by replaying ten recorded benchmark runs: 932 iterations, no API calls.

[Runtime loop](https://github.com/mangit955/woop-code/blob/main/runtime/loop.ts) · [approval classifier](https://github.com/mangit955/woop-code/blob/main/runtime/approval/classifier.ts) · [sandbox sync](https://github.com/mangit955/woop-code/blob/main/runtime/sandbox/sync.ts)

### [Founding Harness](https://github.com/mangit955/founding-harness) · agents released like software

FastAPI, PydanticAI, Postgres with pgvector, Keycloak. An agent change goes Draft → Version → eval run → approval → publish, and a failed mandatory case blocks the publish. A tool gate outside the model checks every call, so nothing the model says can create a lead without the user's stored consent.

Also: [Trace](https://github.com/mangit955/trace), an incident investigator that cites evidence for every claim it makes, reachable on Slack and Telegram.

## Things the numbers taught me

- **Fewer tokens is not a lower bill.** Compaction in Woopcode cut peak prompt size by a third or more. It also rewrote old messages, which moved the cache prefix on every request. At iteration 200 the uncompacted prompt billed 16k of 96k tokens at full rate. The compacted one billed all 29k. I kept the code and turned it off.
- **An absent check can look like a passing one.** Funded nap runs showed a sandbox template with no `typecheck` script reporting "verified". Twelve runs cost $0.15 and found it. The fix added template coverage, regression tests and a real-sandbox integration test. [Notes](https://github.com/mangit955/nap/blob/main/docs/napbench-verification-measurement.md)
- **A reviewer improved honesty, not the score.** With the reviewer, nap's "done" matched the hidden tests about three times in four, up from three in eight. The pass rate moved from 24% to 29%, which is inside the noise.

## Now

Open to AI Engineer, Applied AI, AI Infrastructure and Developer Tools roles. I want to work on systems that make model behavior inspectable, recoverable and safe to act on.
