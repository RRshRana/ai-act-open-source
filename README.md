# EU AI Act and open source: what still applies

Releasing in open source lightens some duties under Regulation (EU) 2024/1689. It does not remove them all.

> Study notes, not legal advice. Current as of December 2026, including Regulation (EU) 2026/1744 (the "Digital Omnibus on AI").

## In short

- **AI systems** under a free and open-source licence are outside the Act, **unless** they are high-risk or fall under Article 5 (prohibited practices) or Article 50 (transparency) (Art. 2(12)).
- **General-purpose AI (GPAI) models** in open source are exempt from two of the four core duties, provided their weights, architecture and usage information are public (Art. 53(2)).
- **GPAI models with systemic risk** get neither exemption, even in open source.

## GPAI model providers (Art. 53)

| Duty | Open-source model | Open source with systemic risk |
|---|---|---|
| Technical documentation (Art. 53(1)(a)) | Exempt | Required |
| Information for downstream providers (b) | Exempt | Required |
| Copyright policy (c) | **Required** | Required |
| Public summary of training data (d) | **Required** | Required |
| Risk evaluation and mitigation, incidents, cybersecurity (Art. 55(1)) | Not applicable | Required |

Compute markers used by the Commission: about 10²³ FLOP for a model to count as GPAI, depending on its capabilities. Above 10²⁵ FLOP, high-impact capabilities are presumed, which leads to classification as a systemic-risk model (Art. 51(2)).

The copyright policy must identify and respect rights reservations made under Article 4(3) of Directive (EU) 2019/790 (Art. 53(1)(c)).

## Which licences count as "free and open-source"?

Under the Commission's guidelines, the licence must allow access, use, modification and redistribution.

| Clause | Compatible with the exemption? |
|---|---|
| Attribution | Yes |
| Share under the same licence | Yes |
| Non-commercial or research-only use | No |
| User-number threshold | No |
| RAIL-type use restrictions | Needs analysis: only proportionate, non-discriminatory safeguards are accepted |

Monetisation matters too: charging for access to the model can cost it the exemption.

## What if I only fine-tune?

The guidelines give a marker: you become the provider of the modified model if you use at least **one third** of the original model's training compute. Most fine-tuning stays below that. The base licence and the GDPR still apply.

## Timeline

| Date | What applies |
|---|---|
| 2 February 2025 | Prohibited practices (Art. 5) |
| 2 August 2025 | GPAI model duties |
| 2 August 2026 | General application, including transparency (Art. 50) |
| 2 December 2026 | Marking of generated content for systems on the market before 2 August 2026 (Art. 50(2) and 111(4)); new prohibitions added by the Omnibus (Art. 5) |
| 2 August 2027 | Compliance of GPAI models placed on the market before 2 August 2025 (Art. 111(3)) |
| 2 December 2027 | High-risk systems, Annex III (postponed) |
| 2 August 2028 | High-risk systems, Annex I (postponed) |

## Pre-release checklist

- [ ] The licence fits the Commission's definition, and weights, architecture and usage information are public
- [ ] The model card describes intended uses and limits
- [ ] The training data summary is published
- [ ] The copyright policy covers text and data mining opt-outs
- [ ] Personal data has been identified and handled under the GDPR
- [ ] Any demo says it is an AI and marks generated content

## Sources

- [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [European Commission, AI Act Service Desk: consolidated articles](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53)
- [European Commission: FAQ on the GPAI guidelines](https://digital-strategy.ec.europa.eu/en/faqs/guidelines-obligations-gpai-providers)
- [Overview of the GPAI guidelines](https://artificialintelligenceact.eu/gpai-guidelines-overview/)
- [What the Digital Omnibus changed](https://pitch.law/academy/digital-omnibus-on-ai-regulation-2026-1744)
- [Hugging Face guide for open source developers](https://huggingface.co/blog/eu-ai-act-for-oss-developers) (2024, before the postponement)
