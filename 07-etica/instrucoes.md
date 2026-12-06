## Ética e responsabilidade

**Questão 1: Acessibilidade e inclusão linguística**

*Problema:* Se caminhos com acentos ou alfabetos não latinos falham no Windows, o software funciona pior para falantes de português, japonês, árabe etc. O projeto também mantém traduções via Crowdin (README), o que mostra preocupação com idiomas.

*Responsabilidade do engenheiro:* não tratar ASCII como padrão universal; testar com dados reais de usuários diversos; documentar limitações conhecidas.

**Questão 2: Privacidade e dados nos arquivos**

*Problema:* o Xournal++ guarda anotações pessoais e escolares em `.xopp` (XML gzipado). Há também gravação de áudio junto das notas (README cita "Audio recording and playback"), além de autosaves em cache (visto no log da issue #5356, `~/.cache/xournalpp/autosaves`). Caminhos de arquivos gravados no documento podem expor nomes de pastas e usuários ao compartilhar o arquivo.

*Responsabilidade do engenheiro:* minimizar dados pessoais em paths gravados (caminhos relativos, como já testado em `normalizeAssetPath`), informar o usuário sobre autosaves e áudio, e não incluir dados pessoais em testes/PRs. **[VERIFICAR]** no código como paths absolutos são gravados antes de afirmar algo mais forte.
