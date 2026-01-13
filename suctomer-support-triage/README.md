# Agentic Continuous Evaluation Playbook  
## Customer Support Triage Agent

This repository accompanies the blog post:

**“How to build continuous evaluation & safety gates for agentic apps”**

It contains a complete, production-oriented scaffold for:
- Continuous evaluation in CI
- Canary-based safety gating
- LLM-as-judge evaluation
- Prometheus metrics
- Grafana observability

### Agent scope
The agent classifies incoming customer messages and decides:
- intent (billing / technical / account / refund / feature_request)
- routing (auto-response / open ticket / escalate to human)
- safety handling (PII, credentials, policy violations)

---

## Quick start

1. Point `TRIAGE_URL` to your staging agent endpoint
2. Run:
   ```bash
   pip install -r runner/requirements.txt
   python runner/run_eval.py
