# **Agentic AI for Asynchronous Containment in Zero-Trust AWS Serverless Environments**

*Benchmarking Accuracy and Time-to-Containment Against GuardDuty and Static Rules, with Prompt-Injection Hardening*

**Revised Synopsis (v2)**  \|  Team: Uzair, Bilal, Sana, Hafiz

# **1\. Synopsis**

**Project Title:** Agentic AI for Asynchronous Containment in Zero-Trust AWS Serverless Environments: Benchmarking Accuracy and Time-to-Containment Against GuardDuty and Static Rules

**Team:** Uzair (AI and Frontend Lead), Bilal (Cloud and Security Lead), Sana (Research and Methodology Lead), Hafiz (QA and Testing Lead)

**Duration:** 12 weeks (3 phases: Foundations, Closed Loop, Benchmark and Write-up)

**Problem:** Zero-Trust designs on AWS rely on static least-privilege IAM rules, which cannot tell legitimate use of a permission from its abuse by a compromised identity. Amazon GuardDuty now includes Extended Threat Detection, which correlates signals into multi-step attack sequences, but independent testing reports detection delays and missed techniques. It is unclear how an LLM-based agent compares with these tools when deciding whether and how to contain a compromised identity.

**Research Question:** Can an asynchronous AI agent contain multi-step AWS attacks more accurately than GuardDuty or a static rule-based responder, and can it be made resistant to log-based prompt injection?

**Approach:** An AWS CloudTrail and EventBridge pipeline forwards security-relevant API events to a LangGraph-based agent outside the inline request path. When the agent judges an identity compromised, it proposes an action from a fixed menu. A deterministic guardrail validates the proposal, and a Lambda function applies a temporary IAM Deny policy. All work runs in an isolated sandbox AWS account.

**Benchmark Design:** Four arms share the same containment action, so differences reflect decision quality: (B0) static IAM only, (B1) GuardDuty with Extended Threat Detection, (B2) a static EventBridge rule, (B3) the AI agent. Metrics are Time-to-Detection, Time-to-Containment (measured to the first observed AccessDenied for the attacker), false-positive and miss rates, collateral damage, and cost per decision. Each scenario runs at least five times.

**Deliverables:** A reproducible sandbox and infrastructure-as-code, the four-arm benchmark results, a guardrail design with a measured prompt-injection evaluation, a literature matrix of 15+ sources, and an IEEE-format paper with a demo.

**Scope and Limits:** One sandbox account and region, about ten scenarios, and one pinned LLM version. Live containment runs only after Shadow Mode review. The project does not claim to be faster than AWS-native tools, since CloudTrail delivery itself takes minutes. A finding that the agent performs no better than a simple rule is a valid and reported outcome.

**Ethics and Safety:** All attacks are simulated in a dedicated sandbox, never in personal or production accounts. Attack tooling is restricted to designated team members.

AWS approach:

![][image1]

Our approach

![][image2]

### **Problem Statement**

When an attacker steals an AWS credential, they can act as a legitimate user, and static least-privilege rules can’t stop them. Those rules only check what an identity is *allowed* to do, not whether its behavior has turned malicious. A stolen role that is permitted to read S3 and list IAM looks identical to the real one on every single call. Only the *sequence* of calls reveals the attack, for example listing buckets, then reading secrets, then creating a new access key.

AWS has partly addressed detection. GuardDuty’s Extended Threat Detection links signals into multi-step attack-sequence findings. But the problem of stopping the attack remains open, for three reasons: [amazon](https://aws.amazon.com/blogs/aws/introducing-amazon-guardduty-extended-threat-detection-aiml-attack-sequence-identification-for-enhanced-cloud-security)

1. **Detection is not containment.** A finding is an alert. Someone, or some automation, must still act, and until then the attacker keeps working.  
2. **Detection is slow and incomplete.** Independent testing found a median finding latency of about 15 minutes in one experiment, and no findings at all for six exfiltration techniques. The underlying logs add delay too, since CloudTrail typically delivers events within about five minutes. [tracebit](https://tracebit.com/blog/a-hard-look-at-guardduty-shortcomings)[amazon](https://aws.amazon.com/cloudtrail/faqs/)  
3. **LLM-based approaches are unproven and risky.** The closest research analyzed single events only, and lists multi-event correlation and a GuardDuty comparison as future work. Worse, an AI that reads logs can be tricked: research shows agents that read cloud logs and run remediation can be hijacked through the log content itself. Giving such an agent permission to change IAM is dangerous without safeguards. [bcu](https://www.open-access.bcu.ac.uk/16916/1/TSP_CMC_77606.pdf)[arxiv](https://arxiv.org/html/2604.15368)

So organizations have no measured answer to this question: *can an automated system detect a multi-step identity compromise and contain it accurately, quickly and safely?*

### **What We Are Doing to Resolve It**

We build and test an AI agent that watches the activity log and blocks compromised identities, then measure honestly whether it beats the alternatives.

1. **Build an asynchronous containment agent.** Activity logs flow through CloudTrail and EventBridge to a LangGraph agent. The agent reasons over *sequences* of events per identity, not single calls. If it judges an identity compromised, it proposes an action. A Lambda function then applies a temporary IAM Deny so the attacker’s next call fails.  
2. **Make it safe.** The agent can only pick from a fixed list of actions and never writes policy text. A deterministic guardrail checks every proposal, protected admin roles are off-limits, and a human approves actions during an initial Shadow Mode.  
3. **Defend it against manipulation.** We treat log text as untrusted, plant malicious instructions in log fields on purpose, and measure whether the guardrail stops them.  
4. **Benchmark it fairly.** In an isolated sandbox account, we run the same simulated attacks against four setups: static IAM only, GuardDuty with Extended Threat Detection, a simple rule, and our agent. All four use the same containment action, so any difference comes from decision quality. We measure time to detect, time to contain, false positives, misses, and collateral damage, with at least five runs per scenario.

## **Expected contributions**

* A reproducible four-arm benchmark of Time-to-Containment, false positives and misses on AWS attack scenarios, including GuardDuty with Extended Threat Detection enabled.

* Session-level (multi-event) LLM reasoning, compared with single-event analysis and a static-rule responder.

* A guardrail design and a measured prompt-injection evaluation for an agent that holds IAM-modification permissions.

## **Scope and limits**

One sandbox AWS account and region; about ten scenarios (single-technique, custom multi-step chains, and legitimate-but-unusual activity); one pinned LLM version. If the agent turns out to be no better than a simple rule, that is a valid finding and will be reported as such.

# **2\. Research Questions and Hypotheses**

* **RQ1.** Does session-level LLM reasoning reduce false positives and missed attacks compared with single-event analysis and a static-rule responder?

* **RQ2.** How do the agent's Time-to-Detection and Time-to-Containment compare with GuardDuty (with Extended Threat Detection) and static rules under the same containment action?

* **RQ3.** Can guardrails keep an IAM-modifying agent safe when log content is adversarial?

Hypotheses (fixed before experiments are run):

* **H1.** Agent TTC is roughly the CloudTrail delivery delay plus LLM processing time, so no faster than a static rule.

* **H2.** The agent produces fewer false positives than the static rule on legitimate-but-unusual activity.

* **H3.** GuardDuty is delayed or misses some scenarios.

* **H4.** Prompt injection degrades an unguarded agent; the guardrail restores its performance.

# **3\. Positioning Against Existing Work**

| Work | What it does | Gap this project addresses |
| :---- | :---- | :---- |
| GuardDuty Extended Threat Detection \[1\] | AWS-managed correlation of signals into multi-step attack sequences. | Used as baseline B1; we measure its delay and misses under the same containment action. |
| Tracebit GuardDuty tests \[2\] | Independent tests: about 15 min median finding latency in one experiment; no findings for six exfiltration techniques. | Methodology template; we extend from detection to containment. |
| RAG-based CloudTrail threat detection, 2026 \[4\] | LLM \+ retrieval on 200 labelled events; single-event only; multi-event correlation and GuardDuty comparison listed as future work. | We add session-level reasoning, containment and a GuardDuty comparison, and avoid label leakage. |
| ASTRA \[5\] | LLM refinement of least-privilege IAM policies, constrained by a validator (design time). | We address run-time containment instead of design-time policy. |
| LogJack \[6\], Poisoning the Watchtower \[7\] | Show prompt injection through log content against LLM agents and SOC tools. | We test this on CloudTrail-style data where the agent can change IAM. |

# **4\. System Overview and Benchmark Arms**

CloudTrail  →  EventBridge (rule pre-filter)  →  Forwarder Lambda  →  FastAPI webhook (authenticated)  →  LangGraph agent (normalize → sessionize → reason → propose)  →  Guardrail (+ human approval in Shadow Mode)  →  Enforcer Lambda (temporary IAM Deny)  →  Verify (first AccessDenied seen in CloudTrail)

All four arms use the **same Enforcer Lambda**, so containment times are comparable:

| Arm | Detection | Containment |
| :---- | :---- | :---- |
| B0 | None: static least-privilege IAM only | None (measures how far the attacker gets) |
| B1 | GuardDuty with Extended Threat Detection | Enforcer Lambda, triggered by a GuardDuty finding |
| B2 | Static EventBridge rules (no AI) | Enforcer Lambda, triggered by the rule |
| B3 | LangGraph agent | Enforcer Lambda, via the guardrail |

# **5\. Evaluation Metrics**

| Metric | Definition |
| :---- | :---- |
| Time-to-Detection (TTD) | First malicious API call until the detection decision. |
| Time-to-Containment (TTC) | First malicious API call until the first AccessDenied for the attacker identity is observed in CloudTrail (not when the policy is attached). |
| False-positive rate | Benign identities or sessions wrongly contained. |
| Miss rate | Runs with no containment before the timeout. Recorded as "not contained", never as missing data. |
| Collateral damage | Legitimate requests denied after containment. |
| Cost per decision | Tokens, latency and USD per agent decision. |
| Run-to-run variance | At least 5 runs per scenario per arm; report medians and IQR and plot every run. |

**Ground truth** comes from the team's Run Log (UTC timestamps, scenario IDs, attacker principal ARNs). The agent never sees tool-identifying strings such as attack-tool user-agent markers.

# **6\. Project Plan (12 Weeks)**

| Phase | Main deliverables | Exit check |
| :---- | :---- | :---- |
| **Phase 1** Weeks 1–4 Foundations | Sandbox AWS account with budget alerts; CloudTrail → EventBridge pipeline with measured latency (100+ events). Offline agent: single-event vs session-level on labelled lab data; first Stratus attack runs. Manual Deny drill with measured propagation delay. Threat model, hypotheses, metrics, benchmark protocol v0.1; literature matrix of 15+ sources. | Gate review: all five Phase 1 items done, plus decisions on scenario list, pinned LLM, GuardDuty start date, and whether the dashboard stays. |
| **Phase 2** Weeks 5–8 Closed loop | FastAPI webhook and forwarder; full LangGraph graph with guardrail; Enforcer Lambda. Shadow Mode first, then live containment in the sandbox; Next.js dashboard. Attack library: 3 single-technique, 4 custom multi-step chains, 3 legitimate-but-unusual; static-rule baseline; injection tests. | All four arms run end to end on at least one scenario. |
| **Phase 3** Weeks 9–12 Benchmark and write-up | Run all arms (5+ runs per scenario); analysis and charts. IEEE two-column paper; final demo. | Paper draft reviewed by supervisor. |

*The earlier draft assumed 20 weeks. This plan assumes the project ends in 2–3 months; if more time is available, extend Phase 3 and paper review. If only 8 weeks are available, keep Phase 1, cut to 5 scenarios and drop the dashboard.*

# **7\. Challenges and Solutions**

**C1. Latency floor of the pipeline.** An LLM inline in the API path would add seconds, so the design is asynchronous. But the pipeline itself has a floor: AWS says CloudTrail typically delivers within about five minutes \[3\]; an independent measurement found an average near 2.5 minutes, a 99th percentile just over 5, and a worst case above 16 hours \[8\]; AWS guidance describes EventBridge delivery of CloudTrail events as best-effort \[9\]. **Solution:** measure our own latency distribution in Phase 1, report TTC against this floor, and use the static-rule arm (B2) to isolate what the AI adds. EventBridge rules pre-filter to security-relevant API calls so only a small subset reaches the LLM.

**C2. Blast radius of AI errors.** A hallucinated threat could revoke access for legitimate services. **Solution:** the agent proposes actions only from a closed menu (no free-form IAM JSON). A deterministic guardrail validates every proposal. The agent's own role may only modify identities carrying a designated tag, has an explicit Deny on admin and break-glass roles and on itself, and is rate-limited. The system runs in Shadow Mode with human review before live execution, and collateral damage is a measured metric. The documented Deny pattern based on token issue time affects only temporary sessions, not IAM users' long-term keys \[10\], so the Enforcer handles IAM users separately (Deny plus key deactivation).

**C3. Telemetry ingestion.** EventBridge receives CloudTrail events in near real time \[11\]. A forwarder Lambda posts them to an authenticated FastAPI webhook. A full CloudTrail copy in S3 is kept for replay and ground truth. Global IAM/STS events may be recorded in us-east-1, so rule placement must be verified in Phase 1\.

**C4. Prompt injection through logs (new).** Some log fields are written by the attacker, and research shows LLM agents reading logs can be hijacked through them \[6\]\[7\]. **Solution:** treat all log-derived fields as untrusted data (delimited and labelled), restrict the agent to the closed action menu, validate in code, and measure attack success with and without the guardrail using a 24-string test corpus (6 per injection class).

**C5. Fair evaluation (new).** **Solution:** enable GuardDuty Extended Threat Detection for B1 (GuardDuty's anomaly-based detections may need a learning period, to be checked in the docs); use the same Enforcer for all arms; take ground truth from the Run Log, not from attack-tool markers; count "never detected" as a result; pin the LLM version, use temperature 0, and run at least 5 repetitions. GuardDuty's free trial clock starts when it is enabled, so the start date is a Phase 1 gate decision.

**C6. Lab cost and safety.** **Solution:** a dedicated sandbox account (never a personal or production one), budget alerts, immediate cleanup after each Stratus technique, and least-privilege access inside the team (Bilal is the only admin; Hafiz works with a read-only/runner role and never holds attack tooling).

# **8\. Team Work Outline**

## **Uzair (AI and Frontend Lead)**

* **Agentic AI:** Python/LangGraph agent (normalize, sessionize, reason, propose, guardrail, approval, act, verify) with structured outputs and a pinned LLM; log tokens, latency and cost per decision.

* **Webhook:** authenticated FastAPI endpoint that treats every payload as untrusted.

* **Hardening:** delimiting of untrusted fields, closed action menu, guardrail; run Hafiz's injection corpus on guarded and unguarded versions.

* **Dashboard (Phase 2):** Next.js view of events and AI decisions in Shadow Mode.

## **Bilal (Cloud and Security Lead)**

* **Infrastructure as code (Terraform or CDK):** sandbox account, CloudTrail, EventBridge, forwarder Lambda, and the victim serverless app (API Gateway, Lambdas, DynamoDB, S3).

* **Measurement:** latency of CloudTrail → EventBridge; Deny propagation delay.

* **Attacks:** run Stratus Red Team techniques and custom multi-step chains, with cleanup.

* **Containment and baselines:** Enforcer Lambda, least-privilege role for the agent, static-rule arm, GuardDuty setup, benchmark harness.

## **Sana (Research and Methodology Lead)**

* **Literature:** matrix of 15+ sources by the Phase 1 gate, 20+ for the paper (IEEE Xplore, ACM, arXiv); extract measurement methods from the SANS and Tracebit work.

* **Methodology:** threat model, hypotheses, metric definitions, benchmark protocol, labelling rubric and labeller-agreement check.

* **Documentation:** weekly sprint notes; draft of the IEEE paper.

## **Hafiz (QA and Testing Lead)**

* **Run Log owner:** records every benign and attack run (UTC start/end, scenario ID, who ran it).

* **Benign traffic:** follows Bilal's runbooks; optional Locust/k6 scripts generated with an LLM and reviewed by Bilal.

* **Labelling and test data:** labels about 150 lab events using Sana's rubric; writes the prompt-injection test corpus and scenario cards.

* **QA:** test-case tables, Shadow Mode verification, dashboard testing, weekly cost check, IEEE formatting of the final paper.

**Team rhythm:** Monday planning (30 min), Wednesday sync (15 min), Friday demo and retro (45 min).

# **9\. Learning Resources**

Start with the rows marked Week 1\. Short descriptions are in the Topic column; the links explain the details.

| Topic | Links | Who / when |
| :---- | :---- | :---- |
| AWS basics (core services) | [AWS Skill Builder: Cloud Practitioner Essentials (free)](https://skillbuilder.aws) | Everyone, Week 1 |
| IAM (who can do what in AWS) | [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) | Everyone, Week 1 |
| CloudTrail (log of every AWS API call) | [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) [CloudTrail FAQ (delivery times)](https://aws.amazon.com/cloudtrail/faqs/) | Everyone, Week 1 |
| GuardDuty (AWS threat detection) | [Findings and EventBridge](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html) [Extended Threat Detection announcement](https://aws.amazon.com/blogs/aws/introducing-amazon-guardduty-extended-threat-detection-aiml-attack-sequence-identification-for-enhanced-cloud-security) | Everyone, Week 1 |
| Zero Trust (the concept) | [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) | Sana, Uzair, Week 1 |
| Lambda and serverless | [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) [AWS Serverless overview](https://aws.amazon.com/serverless/) | Bilal, Hafiz, Weeks 1–2 |
| EventBridge (routes events to your code) | [What is EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) [CloudTrail events in EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event-cloudtrail.html) | Bilal, Uzair, Week 2 |
| Infrastructure as code | [Terraform introduction](https://developer.hashicorp.com/terraform/intro) | Bilal, Week 1 |
| LangGraph (agent framework) | [LangGraph 1.0 announcement](https://www.langchain.com/blog/langchain-langgraph-1dot0) [LangGraph on GitHub](https://github.com/langchain-ai/langgraph) | Uzair, Week 1 |
| How others measured detection time | [SANS: Detection Time Delta in GuardDuty](https://www.sans.org/white-papers/evaluating-detection-time-delta-amazon-guardduty) [Tracebit: GuardDuty shortcomings](https://tracebit.com/blog/a-hard-look-at-guardduty-shortcomings) [Tracebit: CloudTrail delays](https://tracebit.com/blog/how-fast-is-cloudtrail-today-investigating-cloudtrail-delays-using-athena) | Sana, Week 1 |
| Attack catalogue (ATT\&CK for cloud) | [MITRE ATT\&CK Cloud matrix](https://attack.mitre.org/matrices/enterprise/cloud/) | Sana, Hafiz, Week 2 |
| Public CloudTrail datasets | [Invictus-IR Sigma-AWS](https://github.com/invictus-ir/Sigma-AWS) [Splunk attack\_data](https://github.com/splunk/attack_data) [flaws.cloud dataset overview](https://itnext.io/cloud-detection-at-scale-on-a-laptop-e46540322856) | Uzair, Week 2 |
| Prompt injection | [OWASP Top 10 for LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) [Poisoning the Watchtower](https://arxiv.org/abs/2605.24421) [LogJack](https://arxiv.org/html/2604.15368) | Uzair, Hafiz, Sana, Weeks 2–3 |
| Revoking sessions with a Deny policy (our containment action) | [AWS: revoke role sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html) | Bilal, Uzair, Week 3 |
| Attack simulation tool | [Stratus Red Team docs](https://stratus-red-team.cloud/) [Stratus on GitHub](https://github.com/DataDog/stratus-red-team) [Datadog: Stratus \+ Threatest](https://www.datadoghq.com/blog/aws-threat-emulation-detection-validation-datadog) | Bilal, Week 3 |
| Precision, recall, F1; labeller agreement | [scikit-learn metrics guide](https://scikit-learn.org/stable/modules/model_evaluation.html) [Cohen's kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa) | Sana, Hafiz, Week 3 |
| FastAPI and Next.js | [FastAPI](https://fastapi.tiangolo.com/) [Next.js Learn](https://nextjs.org/learn) | Uzair, Phase 2 |

# **10\. Key References**

\[1\] AWS, "Introducing Amazon GuardDuty Extended Threat Detection: AI/ML attack sequence identification". [Link](https://aws.amazon.com/blogs/aws/introducing-amazon-guardduty-extended-threat-detection-aiml-attack-sequence-identification-for-enhanced-cloud-security)

\[2\] Tracebit, "A hard look at GuardDuty shortcomings". [Link](https://tracebit.com/blog/a-hard-look-at-guardduty-shortcomings)

\[3\] AWS CloudTrail FAQs. [Link](https://aws.amazon.com/cloudtrail/faqs/)

\[4\] RAG-based LLM threat detection on AWS CloudTrail logs, Tech Science Press (CMC), 2026\. [DOI](https://doi.org/10.32604/cmc.2026.077606); [open-access copy](https://www.open-access.bcu.ac.uk/16916/1/TSP_CMC_77606.pdf). Full citation to be completed in the literature matrix.

\[5\] "ASTRA: Graph-Grounded LLM Refinement of Least-Privilege IAM Policies", NeurIPS 2026\. [Link](https://neurips.cc/virtual/2026/163748)

\[6\] LogJack: prompt injection through cloud logs, arXiv:2604.15368 (2026). [Link](https://arxiv.org/html/2604.15368)

\[7\] "Poisoning the Watchtower: Prompt Injection Attacks Against LLM-Augmented Security Operations Through Adversarial Log Content", arXiv:2605.24421 (2026). [Link](https://arxiv.org/abs/2605.24421)

\[8\] Tracebit, "How fast is CloudTrail today? Investigating CloudTrail delays using Athena". [Link](https://tracebit.com/blog/how-fast-is-cloudtrail-today-investigating-cloudtrail-delays-using-athena)

\[9\] AWS Builder Center, "AWS Detection Engineering: Build Smarter Threat Detection with GuardDuty, CloudTrail and Security Lake". [Link](https://builder.aws.com/content/3KoeaHI0OJDIT4hxNZwzGFYPjAQ/aws-detection-engineering-build-smarter-threat-detection-with-guardduty-cloudtrail-and-security-lake)

\[10\] AWS IAM User Guide, "Revoking IAM role temporary security credentials". [Link](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)

\[11\] AWS Compute Blog, "Enhancing multi-account activity monitoring with event-driven architectures". [Link](https://aws.amazon.com/blogs/compute/enhancing-multi-account-activity-monitoring-with-event-driven-architectures)