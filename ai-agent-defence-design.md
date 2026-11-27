# AI agent-based defence architecture

**Design exercise only: nothing here is deployed.**

A hierarchical design for protecting a small website.

| Agent | NIST CSF function | Role |
|---|---|---|
| Orchestrator | coordination | receives an alert, identifies the attack type and delegates it; a human supervises |
| Continuous testing | Identify | replays simulated attacks in a **test environment** |
| Guard | Detect | watches logs and reported messages, proposes rules that an analyst validates |
| Response | Respond | applies the plan; only reversible actions run without validation |

## Measures
False positives, mean time to detect (MTTD) and to respond (MTTR).

## Risks and countermeasures
Hallucination and prompt injection: least privilege for each agent, human validation, logging.
