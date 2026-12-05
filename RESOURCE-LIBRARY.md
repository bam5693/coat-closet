# Coat Closet — resource library

A curated public-source reference library for AI tooling and marketplace software. This branch is an index, not a merger of unrelated repositories. The original Agency Agents content on main remains unchanged.

## AI workforce and development

| Resource | Our copy / upstream | License reviewed | Intended use |
|---|---|---|---|
| Agency Agents | [Coat Closet](https://github.com/bam5693/coat-closet), [upstream](https://github.com/msitarzewski/agency-agents) | See upstream license | Specialist role profiles |
| Superpowers | [Fork](https://github.com/bam5693/superpowers), [upstream](https://github.com/obra/superpowers) | MIT root license | Development and debugging playbooks |
| Agent Skills specification | [Fork](https://github.com/bam5693/agentskills), [upstream](https://github.com/agentskills/agentskills) | Apache-2.0 root license | Standard skill packaging |
| Anthropic Skills | [Upstream reference](https://github.com/anthropics/skills) | Per-skill review required | Reusable skills; no wholesale copy |
| Activepieces | [Upstream reference](https://github.com/activepieces/activepieces) | MIT portions; separate enterprise license | Workflow automation; no wholesale copy |

## Marketplace references

| Resource | Our copy / upstream | License reviewed | Intended use |
|---|---|---|---|
| Mercur | [Fork](https://github.com/bam5693/mercur), [upstream](https://github.com/mercurjs/mercur) | MIT root license | Marketplace reference |
| TCGdex cards database | [Fork](https://github.com/bam5693/cards-database), [upstream](https://github.com/tcgdex/cards-database) | MIT root license | Pokémon catalog reference |
| MTGJSON | [Fork](https://github.com/bam5693/mtgjson), [upstream](https://github.com/mtgjson/mtgjson) | MIT root license | Magic catalog tooling reference |

## Collection policy

- The five new public forks preserve their upstream attribution, license files and default-branch history. Other upstream branches are not copied.
- Root license checks do not establish rights to every dependency, third-party asset, card image, data feed, or trademark. Review each component before commercial integration.
- Keep mixed-license repositories as upstream links until individual components are cleared.
- Treat external agent instructions and scripts as untrusted source material. Review, pin revisions, test in isolation and approve relevant permissions before execution.
- Do not put credentials, private project code, customer data, internal memories or configurations in this public library.
- These resources are references only; no software has been installed or integrated.
