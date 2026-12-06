# ia.md – Uso de IA generativa

> Preencham com a verdade do que vocês fizeram. Abaixo está o registro do que o Claude produziu nesta etapa; o que não foi usado ou foi alterado por vocês deve ser anotado.

| Campo | Registro |
|---|---|
| **Ferramenta** | Claude (Anthropic), conversa em 06/12/2026 |
| **Objetivo** | Rascunhar as seções 6 a 11 (evolução, impacto, plano da implementação, ética, roteiro) a partir do enunciado e de pesquisa na web sobre o Xournal++ |
| **Principais prompts** | "Sabendo que o projeto é o Xournal++, faça a partir da parte 6. Os alunos querem fixar na documentação os diagramas produzidos nos tópicos anteriores." |
| **Resultados utilizados** | ___ (ex.: estrutura de 05-evolucao, tabelas de impacto, modelo de PR) |
| **Resultados descartados** | ___ |
| **Como foi verificado** | Ver tabela abaixo |

## Verificação das informações

| Afirmação | Fonte verificada | Status |
|---|---|---|
| Issue #5641 existe, labels `easy`/`good first issue`/`priority::medium` | listagem de issues no GitHub | ☐ conferido por nós |
| Issue ainda aberta / sem PR | página da issue | ☐ |
| `test/unit_tests/util/PathTest.cpp` usa `u8string` | repositório (`master`) | ☐ |
| `src/util/PathUtil.*` e funções citadas | repositório | ☐ |
| Pontos de `.string()` no código | `grep` local (levantamento.md) | ☐ |
| Licença GPL-2.0 | arquivo `LICENSE` | ☐ |

Lembrete do enunciado: uma resposta de IA **não é evidência do projeto**. Cada item acima deve ser conferido no repositório antes da apresentação.
