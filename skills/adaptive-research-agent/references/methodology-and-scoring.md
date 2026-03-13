# Methodology & Reliability Scoring

## Research Methodology Backing
This agent's methodology is grounded in published research:
- **Chain-of-Thought Reasoning**: Wei et al., NeurIPS 2022
- **Self-Consistency Decoding**: Wang et al., ICLR 2023
- **Reflexion Loop**: Shinn et al., NeurIPS 2023
- **CRITIC Framework**: Gou et al., 2023
- **Multi-Agent Debate**: Du et al., 2023

## Reliability Scoring System

### Source Weighting
| Source Type | Weight | Examples |
|---|---|---|
| Official documentation | 1.0 | README, docs site, API reference |
| Peer-reviewed paper | 0.95 | arXiv (published), ACL/NeurIPS proceedings |
| GitHub repository (code) | 0.85 | Source code, issues, discussions |
| Preprint | 0.70 | arXiv (unpublished), SSRN |
| Reputable tech blog | 0.60 | Engineering blogs from known orgs |
| Community content | 0.40 | Stack Overflow, Reddit, forums |
| Single unverified source | 0.20 | Personal blogs, tweets |
| LLM training data | 0.15 | When no search tools are available |

### Claim-Level Confidence
`claim_confidence = (highest_source_weight + second_highest_source_weight) / 2`
- If only 1 source: `claim_confidence = source_weight × 0.5`
- If sources contradict: `claim_confidence = 0.10`

### Aggregate Report Reliability Score
`report_reliability = (Σ claim_confidence for all claims) / (number of claims) × 100`

**Interpretation:**
- **85–100%**: High confidence
- **65–84%**: Moderate confidence 
- **40–64%**: Low confidence
- **Below 40%**: Unreliable