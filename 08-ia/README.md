# 06 – Implementação experimental (Seção 7)

> Este documento é o **plano e o modelo** da intervenção. Commits, branch, PR e revisão precisam ser feitos de verdade por vocês dois, no fork de vocês. Preencham os campos `___`.

## 1. Preparação

```bash
# fork em github.com/xournalpp/xournalpp -> seu-usuario/xournalpp
git clone https://github.com/<usuario>/xournalpp.git
cd xournalpp
git remote add upstream https://github.com/xournalpp/xournalpp.git
git checkout -b fix/path-u8string-5641
```

Compilar conforme `readme/LinuxBuild.md` (ou `WindowsBuild.md`). Rodar os testes existentes **antes** de alterar, para ter linha de base.

## 2. Levantamento (registrar em `levantamento.md`)

```bash
grep -rn "\.string()" src/ | grep -i -E "path|fs::|filesystem"
grep -rn "u8string\|char8_t" src/ | head
```

Para cada ocorrência, anotar: arquivo:linha, o que a string representa (UTF-8? nome nativo?), decisão (trocar / manter) e motivo. Esta tabela é a evidência de que entenderam o código.

## 3. Mudança mínima

1. Escolher 1 função em `PathUtil` + 1 chamador.
2. Trocar conversão por `u8string()` (ou helper) preservando comportamento em Linux.
3. Rodar `clang-format` (`git clang-format`), exigido pelo CI.
4. Commits pequenos e com mensagem clara (ex.: `Use u8string when converting asset paths (#5641)`).

## 4. Testes / evidências

Adicionar em `test/unit_tests/util/PathTest.cpp` (já usa GoogleTest e `u8string`):

| Caso | Entrada | Esperado |
|---|---|---|
| Acentuação | `Programação.xopp` | round-trip idêntico |
| Não latino | `数学.pdf` | round-trip idêntico |
| ASCII (regressão) | `dir/file.txt` | comportamento anterior |

Evidências a anexar na pasta: saída do `ctest`/binário de testes **antes** (falhando, se for possível reproduzir) e **depois** (passando), mais print do CI.

## 5. Pull request

**Título:** `Fix wrong path conversions to u8string in PathUtil (#5641)`

**Descrição (modelo):**
```
## Contexto
Relacionado à issue #5641. string() usa a codificação nativa e pode corromper nomes não ASCII no Windows.

## Mudança
- ___ (arquivos/funções)

## Testes
- Novos casos em PathTest.cpp: ___
- Resultado local: ___

## Fora do escopo
- Demais usos de string() (ver levantamento.md)
```

Observação: o PR deve ser aberto **no repositório próprio de vocês** (exigência da Seção 7). Enviar upstream é opcional e depende do professor.

## 6. Revisão pelo outro integrante

| Item | OK? |
|---|---|
| Compila e testes passam | ☐ |
| `clang-format` aplicado | ☐ |
| Mudança restrita ao escopo do MVP | ☐ |
| Testes cobrem acentuação e não latino | ☐ |
| Comentários de revisão registrados no PR | ☐ |

Registrar ao menos um comentário real no PR e a resposta do autor.

## 7. Diagrama da mudança (sequência)

```mermaid
sequenceDiagram
  participant U as Usuário
  participant UI as GTK / abrir arquivo
  participant PU as Util (PathUtil)
  participant FS as std::filesystem
  U->>UI: seleciona "Programação.xopp"
  UI->>PU: caminho (UTF-8)
  PU->>FS: path via u8string (sem perda)
  FS-->>PU: path
  PU-->>UI: caminho preservado
```

Substituam pelos nomes reais encontrados no levantamento.
