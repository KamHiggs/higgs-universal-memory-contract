# Higgs Universal Memory Contract

**Research archive · v0.9-core · Kamden Higgs, Higgs AI**

How can an assistant resume one project after working on another? The [memory contract](spec/higgs-memory-contract_v0.9-core.json) proposes a shared format for decisions, retained facts and requests for missing context. The [worked example](middleware/examples/full-trace.md) follows two fictional projects through a handoff.

## How a handoff works

Each message carries a `session_id`. For a project with a revised deadline, the assistant would record the change, ask the host to keep the agreed date, then request it when work resumes.

| Message | Purpose |
| --- | --- |
| `STATE_UPDATE` | Summarize the decision, next steps, blockers and deadline. |
| `SAVE_NOTE` | Ask the host to retain a fact, with a reason and a retention scope. |
| `REQUEST_CONTEXT` | Ask for missing information. The host returns a `RETRIEVED_CONTEXT` block. |

The [prompt](prompts/umc_system_prompt.md) and [examples](examples/usage.md) explain how to carry stable facts forward, mark corrections and honor requests to keep material off the record. Enforcing consent, retention and access boundaries remains the host’s responsibility. A session identifier alone cannot establish permission.

## What the archive contains

- [In-memory middleware](middleware/umc_memory_server.py) and a separate [PostgreSQL prototype](middleware/umc_memory_server_postgres.py) illustrate storage choices. The in-memory version loses state on restart.
- [Workflow examples](examples/n8n-workflows/) show how automation might exchange project context. The [n8n-MCP dependency](integrations/README.md) is external.
- The slime mold experiments use software simulations to explore how feedback changes resource allocation. The [sales funnel model](slimemold_simlab_v0.1.1.py) uses synthetic inputs. An [early review](README-HONEST.md) reported weaker results than the baseline and zero routing rules learned after 12 simulated cycles. Those figures remain unverified. Simulated revenue and forecasts provide no evidence of customer outcomes.

## What remains unverified

All 29 test methods in [the two test files](tests/) call `pytest.skip`. The separate [database check](scripts/test_umc_postgres.py) requires a running service. The archive review checked file syntax and links only. Setup paths, workflows, database persistence and deployment remain unverified. Historical readiness labels and plans describe the authors’ expectations at the time.

[License](LICENSE)

[Read the earlier overview as it appeared in the original snapshot](https://github.com/KamHiggs/higgs-universal-memory-contract/blob/e26920d8e1c61771bd7c1592d8a433c13f6b897d/README.md). Its instructions and projections are historical.
