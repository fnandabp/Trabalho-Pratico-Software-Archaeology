# UML e compreensão do sistema

A produção dos diagramas partiu do mapeamento de uma das funcionalidades do software: alterar a espessura da caneta. A ferramenta de modelagem escolhida para geração dos mesmos foi o PlantUML via VSCode.

## 1. Diagrama de Classes

<img width="344" height="673" alt="image" src="https://github.com/user-attachments/assets/824f215d-4f39-4d73-bd29-a42da69de944" />

Mostra as classes do caminho principal; o estereótipo de cada uma indica a pasta onde ela está. O `ToolButton` aciona o `ActionDatabase`, que chama o `Control`. O `Control` pede ao `ToolHandler` que grave o nível. O `ToolHandler` contém as `Tool` (composição), e cada `Tool` guarda o nível escolhido (size) e os 5 valores em pontos (`thickness[5]`). Ao desenhar, o `StrokeHandler` lê `getThickness()` e grava o valor em `Stroke.width`.

**Observação:** no código, a leitura da espessura acontece em `InputHandler::createStroke`, classe-base de `StrokeHandler`.


## 2. Diagrama de Sequência

<img width="643" height="424" alt="image" src="https://github.com/user-attachments/assets/25826171-1d4a-4c18-bfef-35deaf92afc7" />

O fluxo é composto de duas fases:

**Fase 1 (alteração da espessura):** O usuário seleciona a espessura grossa (Thick). A alteração é então solicitada por meio de `setToolSize(THICK)` e `Control` e `ToolHandler` encaminham a configuração à ferramenta `Tool`, que recebe a nova configuração de espessura.

**Fase 2 (aplicação da espessura ao desenho):** O usuário começa a desenhar e o `StrokeHandler` passa a gerenciar a criação do traço fazendo uma consulta da espessura atual, que é devolvida em `ToolHandler` (2.26),  então `StrokeHandler` configura a largura do traço. `Stroke` passa a ter a largura definida pela espessura selecionada.

## 3. Diagrama de Pacotes

<img width="670" height="539" alt="image" src="https://github.com/user-attachments/assets/a8496997-eeae-4016-b8f1-86727a45cbbd" />

Existem cinco pacotes principais encarregados de responsabilidades diferentes no fluxo, são eles:
  1. `control`: coordena operações e comportamentos do programa, possuindo as subpastas `actions` (ações que podem ser executadas pelo usuário) `tools` (ferramentas de desenho e suas configurações) e `settings`	(gerencia configurações, como o tamanho da ferramenta);
  2. `gui`: parte de interface gráfica do programa. Abriga a subpasta `toolbarMenubar` que contém a barra de ferramentas e o menu;
  3. `model`: contém elementos do modelo de dados, como `Stroke`;
  4. `undo`: trata do mecanismo de desfazer operações;
  5. `enums`:	Contém enumerações utilizadas pelo sistema, como `Action`.

## 4. Diagrama de Atividades

<img width="670" height="679" alt="image" src="https://github.com/user-attachments/assets/f21d23b0-2205-4cb4-8dc8-7d276b3b1417" />

As etapas, divididas em quatro raias, consistem em:
  1. O usuário escolhe a espessura;
  2. GUI/Actions transforma o clique em ação;
  3. Control verifica se há seleção (se sim, altera a largura dos traços selecionados e registra uma SizeUndoAction), grava o nível pelo `ToolHandler` e atualiza botões, menus e cursor;
  4. Quando o usuário desenha, o `StrokeHandler` cria o traço lendo `thickness[nível]` e aplica `Stroke.setWidth`.

## 5. Diagrama de contexto

<img width="670" height="406" alt="image" src="https://github.com/user-attachments/assets/9a4b6b4a-e3c2-4da9-b378-4c02ef083121" />

Mostra o Xournal++ e quem troca informação com ele nesta funcionalidade:
  **• Usuário:** escolhe o nível de espessura e vê o botão, o cursor e o traço atualizados.
  **• Mesa digitalizadora:** envia os eventos da caneta (posição, pressão).
  **• GTK3:** envia a ação tool-size e recebe a atualização de botões, menus e cursor.
  **• Sistema de arquivos:** settings.xml guarda o nível de cada ferramenta; o documento .xopp guarda a largura de cada traço.

## Correspondências com o código
1. Classe ToolButton e os cinco botões de espessura (diagramas 1 e 2): gui/toolbarMenubar/ToolButton.h; criados em gui/toolbarMenubar/ToolMenuHandler.cpp (linhas 505–511, emplaceCustomItemWithTarget("THICK", ..., Action::TOOL_SIZE, TOOL_SIZE_THICK, ...))

2. ActionDatabase e o callback da ação (diagramas 1 e 4): control/actions/ActionDatabase.h (setActionState) e control/actions/ActionProperties.h, especialização ActionProperties<Action::TOOL_SIZE> (linha ~961), cujo callback chama ctrl->setToolSize(size)

3. Classe Control, método setToolSize() (diagramas 1,2 e 4): control/Control.h e control/Control.cpp, Control::setToolSize (linha ~2639); também Control::toolSizeChanged (linha ~1281)

4. Classe ToolHandler, métodos setSize() e getThickness() (diagramas 1 e 2): control/ToolHandler.h e control/ToolHandler.cpp, ToolHandler::setSize (linha ~323) e ToolHandler::getThickness (linha ~313)

5. Classe Tool, atributos size e thickness[5] (diagrama 1): control/Tool.h (toolSizes = 5, thickness) e control/ToolBase.h (size, getSize, setSize)

6. Valor 2.26 do nível Thick (diagrama 2):control/ToolHandler.cpp, construtor, thickness[TOOL_SIZE_THICK] = 2.26 (linha ~56)

7. StrokeHandler cria o traço com a espessura (diagramas 1,2 e 4): control/tools/InputHandler.cpp, InputHandler::createStroke (linha ~29: s->setWidth(h->getThickness())); StrokeHandler em control/tools/StrokeHandler.h herda de InputHandler

8. SizeUndoAction e a decisão "Existe seleção?" (diagramas 3 e 4): undo/SizeUndoAction.h/.cpp; control/tools/EditSelection.h (setSize), chamado em Control::setToolSize

9. Entidade "Sistema de arquivos" (settings.xml) e pacote settings (diagramas 3 e 5): control/ToolHandler.cpp, ToolHandler::saveState (linha ~425, grava o atributo size de cada ferramenta) usando control/settings/Settings

10. Pacotes gui, control, enums, model, undo (diagrama 5): Pastas de mesmo nome em src/core/ (gui/toolbarMenubar, control/actions, control/tools, control/settings)
