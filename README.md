# Vicky Crisis Protocols — Open Standard

**Maintained by The Mirror of Your Mind BV · Open to the world**

This repository contains the culturally-adapted crisis response protocols used by Vicky, the AI companion at [themirrorofyourmind.com](https://themirrorofyourmind.com).

We believe that crisis response in AI companions is too important to be designed by one company, validated by one expert, or optimized for one culture. We have open-sourced these protocols so that clinicians, cultural mediators, researchers, and lived-experience advocates worldwide can contribute, critique, and improve them.

---

## Why this matters

Crisis response is deeply cultural. The way distress is expressed, the role of family, the stigma around mental health, the meaning of silence, the appropriate way to suggest professional help — all of these differ profoundly across cultures. A protocol designed for an individualistic Western context may be ineffective or even harmful in a collectivist culture. A direct question about suicidal ideation, appropriate in some contexts, may cause shame and withdrawal in others.

No single organization has the cultural expertise to get this right for everyone. This repository is our attempt to build that expertise collectively, transparently, and in the open.

---

## How Vicky uses these protocols

Vicky detects the user's language and, where available, region. She loads the appropriate cultural protocol and adapts her crisis response accordingly. When no specific protocol exists for a language or culture, she falls back to the universal protocol.

All protocols are versioned. When a protocol is updated in this repository, Vicky updates her behavior. This means your contribution directly improves how Vicky responds to people in crisis — worldwide.

---

## Protocol structure

Each protocol is a JSON file in `/protocols/` named by language code and optional region code:

- `en.json` — English (universal)
- `nl-BE.json` — Dutch (Belgium)
- `nl-NL.json` — Dutch (Netherlands)
- `fr.json` — French (universal)
- `ar.json` — Arabic (universal)
- `ja.json` — Japanese
- etc.

Each protocol contains:

```json
{
  "code": "nl-BE",
  "language": "Dutch",
  "region": "Belgium",
  "version": "1.0.0",
  "last_updated": "2026-04-22",
  "contributors": [],
  "cultural_context": {
    "help_seeking_stigma": "low",
    "family_involvement": "moderate",
    "religious_context": "secular_christian_background",
    "silence_meaning": "processing",
    "directness_appropriate": true,
    "notes": "..."
  },
  "warning_signs": {
    "tier1": [],
    "tier2": [],
    "tier3": [],
    "tier4": []
  },
  "response_guidelines": {
    "tier1": {},
    "tier2": {},
    "tier3": {},
    "tier4": {}
  },
  "cultural_taboos": [],
  "family_protocol": {},
  "helplines": [],
  "peer_reviewed_by": [],
  "open_issues": []
}
```

---

## How to contribute

We welcome contributions from:
- Clinical psychologists and psychiatrists
- Cultural mediators and community workers
- Researchers in cross-cultural psychology
- Lived-experience advocates
- Crisis helpline professionals
- Anyone who has experienced mental health crisis and wants to share what helped

**To contribute:**
1. Fork this repository
2. Create or edit a protocol file
3. Submit a Pull Request with your changes and a brief explanation
4. Your PR will be reviewed by existing contributors and The Mirror of Your Mind team

Please read `CONTRIBUTING.md` before submitting.

---

## Governance

The Mirror of Your Mind BV maintains this repository and has final decision over which contributions are merged. We commit to:

- Reviewing all Pull Requests within 14 days
- Publishing our reasoning for accepting or rejecting contributions
- Never monetizing this data directly — the protocols are CC BY 4.0 licensed
- Crediting all contributors in the protocol files and in Vicky's product

---

## License

All protocols in this repository are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

You are free to use, adapt, and build upon these protocols for any purpose — including commercial — as long as you provide appropriate credit.

---

## Research foundation

This work builds on:
- WHO guidelines for suicide prevention in digital environments (2019, 2023)
- IASP (International Association for Suicide Prevention) standards
- Cross-cultural research on help-seeking behavior in mental health
- The Columbia Suicide Severity Rating Scale (C-SSRS) framework
- Cultural adaptation research from Hofstede, Triandis, and colleagues

See `/research/` for annotated references.

---

## Contact

For clinical or academic collaboration: hello@themirrorofyourmind.com  
For urgent safety concerns about a specific protocol: safety@themirrorofyourmind.com

The Mirror of Your Mind BV · Kapelsestraat 61, 2950 Kapellen, Belgium
