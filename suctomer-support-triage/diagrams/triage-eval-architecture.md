User
 → Agent (prompt + tools)
   → Evaluator (LLM-as-judge)
     → Metrics (Prometheus)
       → CI gate / Canary controller
         → Grafana + Alerts
           → Human review
