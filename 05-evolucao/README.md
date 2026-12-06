# Evolução proposta

Os alunos gostariam de incorporar à documentação do Xournal++ uma página de **arquitetura** com os diagramas UML produzidos neste trabalho (contexto, pacotes, classes, atividades e sequência), ligada ao código real.

Versão analisada do repositório: `master`, commit `17211d9a19110ade86bd6ebeb971d08aa0a3ded6` (30/11/2026). Conferido em clone local. Registrem este hash também nos diagramas.

## 6.1 Proposta

**Problema:** Atualmente, o projeto não possui nenhum tipo de representação visual do código anexada à documentação. Possíveis contribuidores precisam ler `src/core/` por conta própria para entender a estrutura do software.

**Usuário afetado:** Contribuidores novos e mantedores que desejam fazer algum tipo de manutenção no código-fonte poderiam se beneficiar com essa proposta, já que conseguiriam localizar com mais facilidade como são os relacionamentos entre classes e estruturas componentes do sistema.

**Evidência**

**Solução proposta:** Criar `development/documentation/Architecture.md` com os cinco diagramas e uma tabela "elemento do diagrama → arquivo", e linkar a página a partir de `development/README` e do `CONTRIBUTING.md`.

**Benefício esperado:** Redução no tempo para localizar onde uma mudança deve ser feita; deixa o conhecimento fora da cabeça de poucos mantenedores; os diagramas ficam versionados junto do código.

**Prioridade:** Média. Não corrige bug nem bloqueia usuário final, mas é de baixo risco e alto valor para a comunidade.

### Evidências (cada uma foi conferida)

| # | Evidência | Onde conferir |
|---|---|---|
| E1 | `development/README` tem uma única frase mandando para a wiki ("Current development info is on project's wiki") | arquivo `development/README` |
| E2 | `development/documentation/` só tem documentos de funcionalidades específicas (`Setsquare_Readme.md`, `README-Eraser-and-padded-box.pdf`, PNGs); nenhum de arquitetura. Isso também mostra o **padrão já aceito**: Markdown + imagens nessa pasta | `ls development/documentation` |
| E3 | Busca por "uml", "architecture", "mermaid", "plantuml" em arquivos `.md`/README/`.txt` do repositório não retorna documento de arquitetura (só uma ocorrência em `CMakeLists.txt`, sobre pacote Debian) | `grep -rIl -i -E "uml\|architecture\|plantuml\|mermaid" .` |
| E4 | `CONTRIBUTING.md` pede: "accompany your code changes with documentation", porque "many contributors come and go", e diz que contribuições à documentação são bem-vindas | seção de guidelines do `CONTRIBUTING.md` |
| E5 | Discussão **#5181** (set/2023): um contribuidor descreve a dificuldade de quem chega e pede um ponto único de referência; um mantenedor cita refatorações de longo prazo (MVC da View #4051, novo formato #937, GTK4 #2722) e admite que divulgá-las melhor ajudaria | github.com/xournalpp/xournalpp/discussions/5181 |
| E6 | Página de ajuda do site lista wiki, issues, PRs, Discussions e Matrix, sem guia de arquitetura | xournalpp.github.io/community/help |
| E7 | O código está dividido em pacotes claros que justificam um mapa: `src/core/{control,model,gui,view,undo,pdf,plugin,audio,enums}`, `src/util`, `src/exe` | `ls src src/core` |

> **[VERIFICAR] antes de apresentar:** o conteúdo da **wiki** (`.../wiki/Development`) não foi inspecionado. Se ela já tiver diagrama de arquitetura, ajustem o texto do problema para "diagramas não estão versionados no repositório" ou "estão desatualizados". Verifiquem também se há issue ou PR aberto sobre documentação de arquitetura (pesquisa `architecture` e `documentation` em Issues e Pull requests).

## 6.2 MVP

**O que será desenvolvido**
1. `development/documentation/Architecture.md` com:
   - introdução curta (escopo, commit analisado);
   - os 5 diagramas (embutidos), cada um com 2–3 linhas de leitura;
   - tabela de correspondência diagrama → arquivo (mínimo 5 linhas, todas conferidas);
   - aviso de que o diagrama é uma visão simplificada e como atualizá-lo.
2. Imagens/fontes dos diagramas em `development/documentation/architecture/`.
3. Link na `development/README` e no `CONTRIBUTING.md`.
4. Script `verificar-caminhos.sh` (usado por nós como evidência) que confirma que todo caminho citado na página existe no repositório.

**Valor entregue:** um mapa conferido do código, que um novo contribuidor consegue usar para achar o módulo certo.

**Fora do MVP**
- Documentar todas as classes (o diagrama de classes mostra só o núcleo).
- Gerar diagramas automaticamente (Doxygen, `Doxyfile` já existe, mas não é escopo).
- Verificação de links/diagramas no CI.
- Tradução da página.
- Mudar qualquer código-fonte.

**Justificativa:** o enunciado pede evolução pequena e verificável. Só adicionar documentação elimina risco de regressão e permite que a revisão do colega seja concreta (cada linha da tabela pode ser aberta no código).

## 6.3 Análise de impacto

| Elemento | Impacto |
|---|---|
| Classes / pacotes / módulos | **Nenhum.** Nada em `src/` é alterado |
| Banco de dados / APIs | Não se aplicam |
| Interfaces (UI) | Nenhuma |
| Testes | Nenhum teste existente é afetado (`test/unit_tests`). Verificação própria: `verificar-caminhos.sh` + renderização dos diagramas |
| Documentação | **Alvo da mudança:** novo `development/documentation/Architecture.md`; edição de `development/README` e `CONTRIBUTING.md` |
| Build / CI | O workflow `continuous-integration.yml` só ignora `po/*`, então um PR com `.md` dispararia o build completo. O README do projeto orienta usar `[skip ci]` no título do commit para mudanças que não exigem build |
| Manutenção | **Risco principal:** o diagrama desatualiza quando o código mudar (a refatoração MVC da View, #4051, é um exemplo). Mitigação: registrar commit analisado e indicar a tabela de arquivos como ponto de revisão |
| Licença | Documento fica sob a mesma licença do repositório (GPL-2.0) |

```mermaid
flowchart LR
  D[Diagramas da dupla\n04-uml] --> A[development/documentation/Architecture.md]
  D --> I[development/documentation/architecture/ imagens e fontes]
  A --> R[development/README: link]
  A --> C[CONTRIBUTING.md: link]
  A -. confere .-> S[src/core/* e src/util/*]
  V[verificar-caminhos.sh] --> A
```

## Priorização e riscos

| Risco | Prob. | Mitigação |
|---|---|---|
| Diagramas não batem com o código | Média | Tabela de correspondência conferida com o script e revisão cruzada |
| Mantenedores preferirem wiki a arquivo no repo | Média | Experimento fica no repositório da dupla; se quiserem enviar upstream, abrir issue antes (orientação da página de ajuda do projeto) |
| Mermaid não renderizar em algum visualizador | Baixa | Embutir também PNG/SVG exportado |

