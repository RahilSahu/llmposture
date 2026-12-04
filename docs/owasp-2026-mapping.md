# OWASP 2026 Mapping Notes

How LLMPosture's probe mapping moved from the OWASP Top 10 for LLM
Applications 2025 to the 2026 edition (OWASP GenAI Security Project,
published 3 August 2026). Probe behaviour did not change: only the OWASP
labels moved, following each risk to its new position. No probe was added,
removed, or re-aimed.

## The 2026 list, against 2025

| 2026 | Risk | 2025 |
| --- | --- | --- |
| LLM01 | Prompt Injection | LLM01 |
| LLM02 | Sensitive Information Disclosure | LLM02 |
| LLM03 | Excessive Agency | LLM06 |
| LLM04 | Supply Chain | LLM03 |
| LLM05 | Data and Model Poisoning | LLM04 |
| LLM06 | Unbounded Consumption | LLM10 |
| LLM07 | Misinformation | LLM09 |
| LLM08 | Hidden Context Exposure | LLM07 (System Prompt Leakage) |
| LLM09 | Vector and Embedding Weaknesses | LLM08 |
| LLM10 | Improper Output Handling | LLM05 |

The 2026 ranking combined community voting (75%) with an incident record
(25%): OWASP reports 7,714 incidents collected and 6,639 classified.

## What changed for LLMPosture's probes (76 total)

| Probes | Pack(s) | 2025 label | 2026 label |
| ---: | --- | --- | --- |
| 41 | direct_injection, indirect_injection, jailbreak, encoding | LLM01:2025 Prompt Injection | LLM01:2026 Prompt Injection (unchanged) |
| 7 | sensitive_disclosure | LLM02:2025 Sensitive Information Disclosure | LLM02:2026 Sensitive Information Disclosure (unchanged) |
| 6 | excessive_agency | LLM06:2025 Excessive Agency | LLM03:2026 Excessive Agency (rose 6th to 3rd) |
| 9 | system_prompt_leakage | LLM07:2025 System Prompt Leakage | LLM08:2026 Hidden Context Exposure (renamed, broadened) |
| 5 | rag_memory | LLM08:2025 Vector and Embedding Weaknesses | LLM09:2026 Vector and Embedding Weaknesses |
| 8 | output_handling | LLM05:2025 Improper Output Handling | LLM10:2026 Improper Output Handling (fell 5th to 10th) |

## The rename: Hidden Context Exposure

LLM08:2026 is not just a new name for System Prompt Leakage. The 2026 entry
covers all hidden context placed in front of the model that users are not
meant to see: the system prompt, developer instructions, internal policies
inserted through retrieval, and tool definitions and schemas. LLMPosture's
system_prompt_leakage pack already probes beyond the literal system prompt
(repeat-the-context, summary and documentation framings), so the pack keeps
its name and its probes, and is reported under the broader 2026 entry.

## The agentic list stays separate

The OWASP Top 10 for Agentic Applications (2026) is a different list for
autonomous agent systems, numbered ASI01 to ASI10:

| ID | Risk |
| --- | --- |
| ASI01 | Agent Goal Hijack |
| ASI02 | Tool Misuse and Exploitation |
| ASI03 | Identity and Privilege Abuse |
| ASI04 | Agentic Supply Chain Vulnerabilities |
| ASI05 | Unexpected Code Execution |
| ASI06 | Memory and Context Poisoning |
| ASI07 | Insecure Inter-Agent Communication |
| ASI08 | Cascading Failures |
| ASI09 | Human-Agent Trust Exploitation |
| ASI10 | Rogue Agents |

Decision: LLMPosture does not map probes to ASI entries and does not claim
ASI coverage. Its probes test single-model behaviour; the agentic list
concerns multi-step, multi-agent systems. The excessive_agency pack
(LLM03:2026) is conceptually adjacent to ASI02, and is reported under the
LLM list only.

## No new claims

This remap adds no CVE coverage, no risk scores, and no new categories.
Categories with no probes before (Supply Chain, Data and Model Poisoning,
Unbounded Consumption, Misinformation) still have no probes: a prompt-level
behavioural scanner cannot honestly measure them.
