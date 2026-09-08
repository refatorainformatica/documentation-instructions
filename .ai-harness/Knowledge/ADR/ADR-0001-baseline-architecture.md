# ADR-0001: Baseline architecture — documentation-instructions

| Campo | Valor |
|-------|-------|
| Status | accepted |
| Data | 2026-08-24 |
| Decisores | engineering (inferido do repositório) |

## Context

O repositório `documentation-instructions` precisa de uma linha-base arquitetural explícita para agentes e humanos.
Decisões foram inferidas do código, README e dependências em 2026-08-24.

## Decision

- **Estilo:** Documentação / framework versionado
- **Integrações adotadas:** ver README
- **Harness:** pasta `.ai-harness/` como contrato operacional (Specs + Agents + Governance)
- **Aceite:** critérios de aceitação amarrados a testes unitários existentes (`AC-T*`)

## Alternatives considered

1. Wiki não versionada
2. PDF único sem gates

## Consequences

### Positivas
- Agentes têm âncora clara (Knowledge + ADR)
- Mudanças estruturais exigem novo ADR
- Testes viram contrato de aceite

### Negativas / riscos
- ADR inferido pode precisar revisão humana
- Integrações listadas refletem o estado atual do código, não o roadmap

## Links

- `Knowledge/Architecture.md`
- `Knowledge/Domain.md`
- README.md
