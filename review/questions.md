# Architecture review questions

Draft review aid. Apply questions to the relevant logical role and supported profile, not to every device indiscriminately. Requirement identifiers refer to [the architecture requirements](../docs/requirements.md). Engineering considerations are useful for embedded design assessment but do not in themselves establish additional mandatory architecture requirements.

Use the [agent task](AGENT_REVIEW.md) for role classification and review instructions, and [validation scenarios](validation.md) for example evidence. Report unknowns rather than guessing.

## Goal and role ownership

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q01 | IN-09 | IN / system | Who owns and changes system-level goals, and who selects capabilities? Can a goal change without redefining TO behavior? | V01 |
| Q25 | IN-12, IN-13 | IN / system | Does IN start with no admitted TOs, assess the need and conflicts of each new candidate, and prevent unvalidated candidate evidence from overriding established goal-critical behavior? | V13 |
| Q27 | IN-04, IN-05, IN-13 | IN / system | Are observations and integrity assessments provisional, evidence-linked and revisable? Does the IN distinguish goal relevance, uncertain or contradicted evidence and authority to act without weakening required trust checks? | V17 |
| Q02 | IN-01 | IN | Can the reasoning component be replaced or exercised with a controlled substitute? | V01 |
| Q03 | TO-01 | TO / system | Does the provider own and send its own MCP capability descriptions rather than relying on a device-specific definition in the IN? | V02 |
| Q04 | IN-10, NET-04 | IN / transport / system | Can an independently developed, previously unknown TO be used over a supported profile with unchanged IN executables and a transparent generic transport? | V02 |

## Discovery and memory

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q05 | IN-02, NET-02 | IN / transport / system | How is a TO located automatically or through a prepared or learned locator memory? Does the hint merely identify the attachment? | V03 |
| Q06 | IN-11 | IN / memory component | Can prepared and learned memories be retained and retrieved after restart? How are freshness and provenance handled? | V04 |
| Q07 | IN-04 | IN / observations | Can the IN distinguish a fresh observation from one that is stale, incomplete or untrustworthy? | V05 |
| Q08 | TO-03, SEC-02, SEC-04 | TO / IN / system | Is the TO associated with an individually or collectively verified trust unit? Are scoped role/attachment references distinct from identity and authority? How is composite membership or equivalence verified? | V03, V06, V15 |

## Communication and interoperability

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q09 | NET-01 | IN / TO / transport | Does the declared profile operate without an IPv4 dependency? For direct non-IP profiles, is there a generic compatible MCP message binding? | V07 |
| Q10 | TO-02 | TO | Are the provider-defined operation inputs, outputs, units and bounds explicit? Does the provider reject invalid inputs? | V08 |
| Q11 | INT-01 | All | Are the exact architecture, MCP and applicable profile revisions and supported scope declared? | V02, V07 |

## Trust and local enforcement

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q12 | IN-05, SEC-01 | IN / system | Does an unauthorized or invalid controlled action fail before invocation, regardless of model output or attachment hints? | V06, V08 |
| Q13 | TO-05, SEC-01 | TO / system | Does the provider enforce its own applicable authorization, local limits and safe behavior even if IN input is invalid? | V06, V08 |
| Q14 | SEC-02 | IN / TO / system | Can credentials and grants expire or be revoked, and is their enforcement independent of cached memory or discovery? | V06 |
| Q26 | SEC-03 | IN / TO / system | Can IN verify the relevant trust unit and TO binding with fresh, replay-resistant evidence, reverify and withdraw dependent authority on failure? | V14, V15 |
| Q15 | REF-01, REF-02, REF-03 | Optional reflex scope | If local or peer reflexes exist, does IN authorize bounded rules while TOs independently enforce them? Does failed verification of an admitted TO's trust unit invalidate all active IN-delegated reflexes, including bounded local expiry on loss of contact, without disabling independent safeguards? | V12, V14 |

## Reliability and evidence

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q16 | IN-03 | IN | How does the IN track availability and remove disconnected or revoked capabilities from the usable catalogue? | V09 |
| Q17 | TO-04 | TO / system | Does an operation distinguish success, rejection, failure and uncertainty, rather than retrying an uncertain physical effect blindly? | V09 |
| Q18 | IN-06 | IN / system | Can an interaction be reconstructed from action, outcome and policy evidence without exposing secrets? | V10 |
| Q19 | IN-07 | IN | How does the system degrade when reasoning is unavailable? Can local control remain independent? | V09 |
| Q20 | IN-08 | IN / system | Can an appropriately configured local deployment run without mandatory external cloud services? | V07 |

## Embedded feasibility

| ID | Requirements | Scope | Question | Validation |
| --- | --- | --- | --- | --- |
| Q21 | NET-03 | Embedded / transport / system | What measured workload-specific limits apply to the link and selected hardware, including throughput, latency, message size and recovery? | V11 |
| Q22 | Engineering consideration | Embedded | What are the measured memory and storage budgets, stack or heap limits, and behavior on bounded message or queue exhaustion? | V11 |
| Q23 | Engineering consideration | Embedded | What happens on restart, loss of power, update, and reconnect? What persistent information or authority is restored or revalidated? | V04, V09 |
| Q24 | Engineering consideration | Embedded | Which protections remain local and deterministic, and which depend on network, model or external services? What deployment evidence supports those boundaries? | V09, V11, V12 |

The review does not average findings into a compliance score. A project with important trust, safety or role-boundary gaps may still have useful aligned capabilities. Identify them separately.
