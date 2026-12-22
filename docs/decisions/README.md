# Decision log

One row per decision. If it needs explaining, add a file `NNNN-short-title.md` from 0000-template.md and link it.

| # | Date | Decision | Why | Owner |
|---|------|----------|-----|-------|
| 1 | — | Agent runs asynchronously, outside the request path | Inline LLM would add seconds per call | Team |
| 2 | — | All arms share one Enforcer Lambda | Differences then reflect decision quality only | Team |
| 3 | — | Closed action menu, no LLM-written IAM JSON | Limits blast radius and injection impact | Uzair |
| 4 | — | TTC measured to first AccessDenied, not policy attach | Captures real propagation delay | Sana |
| 5 | — | Pinned LLM, temperature 0, 5+ runs per scenario | Reproducibility | Team |
| 6 | 2026-12-14 | Scenario set = 3 single-technique + 4 multi-step chains + 3 benign look-alikes (Stratus-based; IAM/STS/S3/Lambda/Secrets only) | Matches synopsis scope, GuardDuty IAM and S3 attack-sequence coverage, and the serverless victim app | Bilal, Sana |
| 7 | 2026-12-14 | Pin open-weight gpt-oss-120b on Bedrock (temp 0) for B3, pending a bake-off vs one closed model on PR1 public data | Reproducible, temperature settable (Claude API 2026-10-21 rejects it), stays in sandbox account, similar cost | Uzair |
| 8 | 2026-12-14 | Agent uses Action-Selector pattern: LLM returns a verdict enum only; target, policy and limits are set in code | Removes injection paths to target choice and IAM JSON | Uzair |

## Pending (Phase 1 gate)
- Final scenario list
- Which LLM + version to pin
- GuardDuty enable date (free-trial clock starts on enable)
- Keep or drop dashboard
- Terraform vs CDK
