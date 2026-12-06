# Como o software evolui?

## Origem

O software Xournal++ começou como uma reescrita do Xournal feito por Denis Aroux, que usa da linguagem C e é hospedado no SourceForge. Teve iniciativa com Andreas Butti e está ativamente evoluindo através da colaboração da comunidade de código aberto no GitHub. 

Xournal++ ainda utiliza algumas partes do código original do Xournal, mantendo também, a maioria de suas funcionalidades enquanto possui adicionais que visam maior desempenho e estabilidade. 

Embora sejam de autores distintos, o próprio Denis Auroux recomenda a migração dos usuários para o Xournal++, que mantém compatibilidade para abrir os arquivos antigos (.xoj) do Xournal.

##  Acontecimentos relevantes da evolução do software

 Foi feita uma análise da página de releases do software (https://github.com/xournalpp/xournalpp/releases) e identificadas mudanças significativas em:

**Release 1.1.0:**: O código passou a usar C++17, exigindo GCC ou Clang 5. O programa passou a seguir a especificação XDG Base Directory, mudando o local dos arquivos de configuração. A ferramenta LaTeX foi reimplementada e o carregamento de páginas ficou mais eficiente com um novo mecanismo de pré-carregamento. Por fim, foi adicionado um plugin em Lua para alternar cores.

**Release 1.2.0:** O editor LaTeX foi refeito com gtksourceview (destaque de sintaxe, desfazer/refazer), a borracha foi reescrita para ser mais rápida e confiável e novas APIs de plugins foram criadas. Houve também um problema logo após o lançamento: nas builds Linux, as barras de ferramentas não apareciam por padrão, corrigido na 1.2.1.

**Release 1.3.0:** A exportação passou a preservar a estrutura interna do PDF de fundo (links, comentários), quatro novos plugins passaram a vir com o app e houve grandes mudanças na interface de plugins. A série continua com patches; por exemplo, a 1.3.7 corrigiu a função Lua changeToolColor e atualizou traduções.

##  Como o projeto é desenvolvido e quais práticas podem ser observadas

O projeto é mantido inteiramente por voluntários no tempo livre. Mantedores relatam que ninguém é pago, o tempo é limitado e eles estão ocupados revisando Pull Requests (PRs) e modernizando o código para portar ao GTK4. Alguma das práticas usadas no projeto são:

  - **Fluxo fork + Pull Request:** o contribuidor faz fork, cria commits numa branch própria e envia um PR.
  - **Commits pequenos:** PRs devem ser divididos em commits pequenos e "atômicos"; contribuições grandes, em vários PRs.
  - **Padrão de código + CI:** o estilo é verificado automaticamente pela CI com clang-format; PRs mal formatados falham no build.
  - **Builds noturnas e branches de release:** existem pré-releases automáticas; o log mostra commits como merge da branch release-1.3 na master e bump automático de versão para 1.3.8~dev.
  - **Traduções separadas:** traduções vêm do Crowdin e são mescladas periodicamente ao código.
  - **Changelog** detalhado por versão, com referência aos números de issues/PRs.


## Relação com conceitos de processos de software

  1. **Desenvolvimento Incremental:** O software é entregue em incrementos, dos quais versões menores (1.1, 1.2, 1.3) adicionam funcionalidades, e patches (1.2.1, 1.2.2…) corrigem bugs. As nightly builds permitem feedback contínuo dos usuários.
  2. **Reuso:** Houve o reuso do código original e bibliotecas/frameworks (GTK (interface), gtksourceview (editor LaTeX), Lua (plugins)) do Xournal, além de que a arquitetura de plugins também favorece reuso pela comunidade.
  3. **Manifesto Ágil:** Valoriza software funcionando (nightlies), colaboração (issues e discussões abertas) e resposta a mudanças (correções rápidas como 1.2.1). Porém, não há "cliente" formal nem iterações com prazo fixo.

O Xournal++ segue um processo típico de open source: incremental, guiado pela comunidade e apoiado em ferramentas, sem seguir formalmente nenhum modelo. O ponto forte é a qualidade garantida por automação e revisão de PRs. Os pontos fracos são a dependência da disponibilidade de voluntários, que deixa grandes mudanças arquiteturais lentas e incertas (caso GTK4), e releases maiores muito espaçadas.
