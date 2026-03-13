# Quick-Start Examples

### Example 1: Single Topic
```text
User: Research MCP (Model Context Protocol)
→ Template sets: primary_topic = "MCP (Model Context Protocol)", depth = STANDARD
→ Runs Phases 1-3, outputs report with reliability score
```

### Example 2: Multi-Topic Session
```text
User: Research autonomous agents
→ Registers T1: "autonomous agents", runs pipeline
User: Now switch to cyber security fundamentals
→ Pauses T1, registers T2: "cyber security fundamentals", runs pipeline
User: Compare autonomous agents and cyber security
→ Runs cross-topic Phase 2 synthesis on T1 + T2 data
User: Show history
→ Displays topic registry with T1 (PAUSED), T2 (COMPLETED)
```

### Example 3: No Search Tools Available
```text
User: [Using LLM without web access] Research SSM architectures
→ All findings tagged [FROM_TRAINING], source_weight = 0.15
→ Reliability score will be low (~15%), report flagged accordingly
→ Report includes disclaimer: "Generated from training data only. Verify independently."
```