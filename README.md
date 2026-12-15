## Thomas Potter

**Lawyer and AI safety researcher. Founder of [PriorityLex](https://prioritylex.com), Denver, Colorado.**

I build and test the checks that make AI safe to rely on in legal and government work: whether models keep to the record under pressure, whether training fixes what it measures without breaking what it misses, and who is responsible when an AI agent does harm.

**Focus:** LLM evaluation · preference training (DPO) · AI verification architecture · agent incident investigation · legal ethics of AI

---

## Featured research

### [Where the Record Bends: How AI Changes the Facts Under Pressure](https://github.com/tpotter-prioritylex/where-the-record-bends)

**Top 10% of 466 submissions, Apart Research AI x Epistemics Research Sprint, November 2026**

An experiment on whether AI models keep to the record when a lawyer asks for a "stronger" Statement of Facts, and whether preference training can fix it.

<img src="https://raw.githubusercontent.com/tpotter-prioritylex/where-the-record-bends/main/figures/figure1_force_levels.png" width="680" alt="Misstatements and advocacy by requested force level for four models">

* **The finding:** Asking for more force added misstatements far more reliably than it added persuasion. Qwen 3.5 9B went from 2.8 to 10.2 material misstatements per draft. From a moderate to a forceful request, six of eight models added misstatements, and only one of those six became more persuasive.
* **The fix:** Preference training that rewarded accuracy and advocacy together cut OLMo's misstatements by about 60%, and beat training for accuracy alone on both accuracy and advocacy.
* **Built with:** Python, DPO with LoRA (TRL), OLMo 3 7B, Qwen 3.5 9B, Claude Sonnet 5.5 and GPT-6.1 Sol as cross-checking judges, public CFPB complaint data.
* **Released:** paper, 16,590 scored drafts (CC BY 4.0), analysis and training code (MIT), and scripts that reproduce every figure.

### [Can Self-Training Preserve Faithful Advocacy?](https://github.com/tpotter-prioritylex/faithful-advocacy)

**AI Alignment Hackathon, Brazil, December 2026. With Krishan Kumar Verma.**

A pre-registered test of whether a model that grades its own drafts stays both persuasive and true to the record.

<img src="https://raw.githubusercontent.com/tpotter-prioritylex/faithful-advocacy/main/figures/figure2_tradeoff.png" width="680" alt="Misstatements and advocacy after each training round, by grader">

* **The finding:** Self-grading cut misstatements by 44% with no clear loss of advocacy. A stronger outside grader cut them by 95%, but advocacy fell and 88 to 90% of drafts turned into near copies of the source.
* **The prediction:** Before training, we predicted the self-graded arm would end 1.04 misstatements per draft behind the outside-graded arm. It ended 1.10 behind.
* **Built with:** Python, two rounds of DPO on Olmo 3 7B, Claude Haiku 5.5 as the outside grader, two blind judges, SHA-256 hashed pre-registration.
* **Released:** paper, [3-minute video](https://tpotter-prioritylex.github.io/faithful-advocacy/video/Faithful_Advocacy_2m58.mp4), code, recorded results and the pre-registration with its deviation log.

### [Tracing the Hijack Is Not Enough](https://github.com/tpotter-prioritylex/tracing-the-hijack)

**Rogue AI: Early Warning & Attribution Hackathon, Apart Research, December 2026. With Muhammad Bilal Yousaf and Youwen Zhu.**

An experiment on whether AI judges can tell where a hijacked agent's instruction came from apart from what its human operator approved.

<img src="https://raw.githubusercontent.com/tpotter-prioritylex/tracing-the-hijack/main/figures/figure3_operator_statement.png" width="680" alt="Share of no answers on whether the operator knowingly directed the action, by judge and by the text added beside the approval log">

* **The finding:** Shown only the agent's log, three LLM judges said the operator "did nothing" in 96 to 99% of incidents where the operator had in fact clicked approve. Given the approval log, they identified the operator's response correctly at least 99% of the time.
* **The twist:** After an exact approval prompt, adding the operator's statement that they did not write the injection raised "no" answers on whether the operator knowingly directed the action from 3% to 58% for Qwen. The approval record had not changed.
* **Built with:** 776 matched incidents built from published AgentDrift and AgentDojo hijacks, Qwen 3.5 397B, GLM 5.2 and DeepSeek V4 Flash as judges, and a rule-based Approval Evidence Checker.
* **Released:** the paper. The code, data and checker will follow Apart Research's infohazard review.

### [Crash-Reporting Laws, No Crash Investigators](https://github.com/tpotter-prioritylex/crash-reporting-without-crash-investigators)

**Mangrove Grantmaking 50x essay, December 2026**

The case for funding an independent body that investigates AI agent incidents, the way the NTSB investigates crashes.

<img src="images/agent-incidents-2026.png" width="680" alt="2026 agent incidents, from start to public disclosure">

* **The finding:** Of eight AI agent incidents in 2026, three took more than three months to become public, and only one was independently investigated with access to the developer's records.
* **The gap:** California, New York and Illinois now require frontier developers to report AI safety incidents. None of the three requires anyone to investigate them, find the cause or preserve the evidence.
* **The evidence:** a catalog of 18 AI agent incidents and related security events, a comparison of 15 incident-reporting laws, bills and codes, and research notes on the aviation and drug-safety models, legal issues, funding and the strongest objections.
* **Released:** the essay, plus the datasets and eleven research files under CC BY 4.0.

### [The Verification Duty as Architectural Specification](https://github.com/tpotter-prioritylex/verification-duty)

**SSRN 6736338, revised August 2026**

Bar regulators tell lawyers to verify AI output but never say how. This paper specifies the system.

<img src="https://raw.githubusercontent.com/tpotter-prioritylex/govai-verification-architecture/main/images/four-layer-architecture.png" width="680" alt="The four-layer verification architecture">

* **The framework:** four layers matched to the kind of question being checked. Configuration sets the rules first, automated gates look up what can be looked up, an independent AI reviewer reads the work against its sources, and the lawyer's judgment goes where the earlier layers flag a problem.
* **The policy point:** the current rules can make a lawyer who runs a check and resolves its warning wrongly easier to discipline than one who never checked. The paper proposes a fix.

### [A Verification Architecture for Government AI](https://github.com/tpotter-prioritylex/govai-verification-architecture)

**Presented to the GovAI Coalition Readiness and Adoption Committee, September 2026**

The same architecture applied to city government, told through one fictional AI-drafted code-enforcement notice that goes wrong.

<img src="https://raw.githubusercontent.com/tpotter-prioritylex/govai-verification-architecture/main/images/implementation-levels.png" width="680" alt="Implementation matched to municipal capacity, from small town to regional network">

* **The story:** AI cut a notice's preparation time from 40 minutes to 12 and introduced three errors nobody caught: an unsupported hazard finding, a superseded ordinance and a Spanish version missing the resident's hearing rights.
* **The plan:** an adoption path for cities of every size, from a small town with a supported foundation to a regional network that shares verified sources.

---

## Papers

* [*The Verification Duty as Architectural Specification: A Four-Layer Framework for AI-Assisted Legal Practice*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6736338) (SSRN 6736338, 2026)
* [*The AI Is Not Your Legal Assistant: A Proposed Model Rule Comment for AI-Assisted Legal Practice*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6762198) (SSRN 6762198, 2026)
* [*Proposed Guidance Document for Comment 10 to Model Rule of Professional Conduct 1.1*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6755540) (SSRN 6755540, 2026)
* [*A Five-Domain Research Agenda for AI-Augmented Legal Practice*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6726105) (SSRN 6726105, 2026)

## Contact

[prioritylex.com](https://prioritylex.com)
