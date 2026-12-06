# UML e compreensão do sistema

A produção dos diagramas partiu do mapeamento de uma das funcionalidades do software: alterar a espessura da caneta. A ferramenta de modelagem escolhida para geração dos mesmos foi o PlantUML via VSCode.

## 1. Diagrama de Classes

<img width="344" height="673" alt="image" src="https://github.com/user-attachments/assets/824f215d-4f39-4d73-bd29-a42da69de944" />

O diagrama mostra as 7 classes do caminho principal da mudança de espessura e suas dependências. O texto entre <<...>> é a pasta onde a classe fica em `src/core/`: `gui`, `actions`, `control`, `tools` e `model`. O fluxo segue por duas cadeias que se encontram no `ToolHandler`:

  - **Mudar a espessura:** `ToolButton` → `ActionDatabase` → `Control` → `ToolHandler` → `Tool`. O clique vira uma ação, o `Control` recebe o pedido, e o nível escolhido fica guardado na `Tool` (que o `ToolHandler` contém).
  - **Desenhar:** `StrokeHandler` pergunta a espessura ao `ToolHandler (getThickness())` e grava em `Stroke.width`.

O nível é escrito e lido no `ToolHandler`, então o `Control` e o `StrokeHandler` não precisam se conhecer.


## 2. Diagrama de Sequência

<img width="643" height="424" alt="image" src="https://github.com/user-attachments/assets/25826171-1d4a-4c18-bfef-35deaf92afc7" />

O fluxo é composto de duas fases:

  - **Fase 1 (alteração da espessura):** O usuário seleciona a espessura grossa (Thick). A alteração é então solicitada por meio de `setToolSize(THICK)` e `Control` e `ToolHandler` encaminham a configuração à ferramenta `Tool`, que recebe a nova configuração de espessura.

  - **Fase 2 (aplicação da espessura ao desenho):** O usuário começa a desenhar e o `StrokeHandler` passa a gerenciar a criação do traço fazendo uma consulta da espessura atual, que é devolvida em `ToolHandler` (2.26),  então `StrokeHandler` configura a largura do traço. `Stroke` passa a ter a largura definida pela espessura selecionada.

## 3. Diagrama de Pacotes

<img width="670" height="539" alt="image" src="https://github.com/user-attachments/assets/a8496997-eeae-4016-b8f1-86727a45cbbd" />

Existem cinco pacotes principais encarregados de responsabilidades diferentes no fluxo, são eles:
  1. `control`: Coordena operações e comportamentos do programa, possuindo as subpastas `actions` (ações que podem ser executadas pelo usuário) `tools` (ferramentas de desenho e suas configurações) e `settings`	(gerencia configurações, como o tamanho da ferramenta).
  2. `gui`: Parte de interface gráfica do programa. Abriga a subpasta `toolbarMenubar` que contém a barra de ferramentas e o menu.
  3. `model`: Contém elementos do modelo de dados, como `Stroke`.
  4. `undo`: Trata do mecanismo de desfazer operações.
  5. `enums`:	Contém enumerações utilizadas pelo sistema, como `Action`.

## 4. Diagrama de Atividades

<img width="670" height="679" alt="image" src="https://github.com/user-attachments/assets/f21d23b0-2205-4cb4-8dc8-7d276b3b1417" />

As etapas, divididas em quatro raias, consistem em:
  1. O usuário escolhe a espessura;
  2. GUI/Actions transforma o clique em ação;
  3. Control verifica se há seleção (se sim, altera a largura dos traços selecionados e registra uma `SizeUndoAction`), grava o nível pelo `ToolHandler` e atualiza botões, menus e cursor;
  4. Quando o usuário desenha, o `StrokeHandler` cria o traço lendo `thickness[level]` e aplica `Stroke.setWidth`.

## 5. Diagrama de contexto

<img width="670" height="406" alt="image" src="https://github.com/user-attachments/assets/9a4b6b4a-e3c2-4da9-b378-4c02ef083121" />

Mostra o Xournal++ e quem troca informação com ele nesta funcionalidade:
  - **Usuário:** escolhe o nível de espessura e vê o botão, o cursor e o traço atualizados.
  - **Mesa digitalizadora:** envia os eventos da caneta (posição, pressão).
  - **GTK3:** envia a ação tool-size e recebe a atualização de botões, menus e cursor.
  - **Sistema de arquivos:** `settings.xml` guarda o nível de cada ferramenta; o documento `.xopp` guarda a largura de cada traço.

## Correspondências com o código
  1. **Classe ToolButton** (diagramas 1 e 2): `gui/toolbarMenubar/ToolButton.h`. Há um botão por nível de espessura, criado em `gui/toolbarMenubar/ToolMenuHandler.cpp` com `emplaceCustomItemWithTarget`: `VERY_FINE`, `FINE`, `MEDIUM`, `THICK` e `VERY_THICK`, todos ligados à `Action::TOOL_SIZE`.
  2.  **Classe ActionDatabase** (diagramas 1 e 4): `control/actions/ActionDatabase.h`. Contém `setActionState`, usado para sincronizar botões e menus. O callback do botão é `ActionProperties<Action::TOOL_SIZE>::callback`, em `control/actions/ActionProperties.h`, que chama `ctrl->setToolSize(size)`.
  3.  **Classe Control** (diagramas 1, 4 e 2): `control/Control.h` e `control/Control.cpp`. Contém `setToolSize`, `toolSizeChanged` e `penSizeChanged`.
  4.  **Classe ToolHandler** (diagramas 1 e 2): `control/ToolHandler.h` e `control/ToolHandler.cpp`. Contém `setSize`, `getThickness`, `getToolThickness`, `setPenSize` e `getPenSize`.
  5.  **Classe Tool** (diagrama 1): `control/Tool.h` e `control/ToolBase.h`. `Tool` tem `toolSizes = 5` e o atributo `thickness` (`std::optional<std::array<double, 5>>`); `ToolBase` tem o atributo `size` (padrão `TOOL_SIZE_MEDIUM`) e os métodos `getSize` e `setSize`.
  6.  **Níveis de espessura e valor 2.26** (diagramas 4 e 2): o `enum ToolSize` está em `control/ToolEnums.h` (`TOOL_SIZE_VERY_FINE` a `TOOL_SIZE_VERY_THICK`, mais `TOOL_SIZE_NONE`). O valor 2.26 do nível Thick da caneta é definido no construtor de `ToolHandler`, em `control/ToolHandler.cpp`.
  7.  **StrokeHandler** (diagramas 1, 4 e 2): `control/tools/StrokeHandler.h`, que herda de `InputHandler`. A espessura é lida em `InputHandler::createStroke`, em `control/tools/InputHandler.cpp`.
  8.  **Classe Stroke** (diagramas 1 e 2): `model/Stroke.h`. Contém o atributo `width` e os métodos `setWidth` e `getWidth`.
  9.  **Decisão "Existe seleção?" e SizeUndoAction** (diagramas 3 e 4): em `Control::setToolSize`, quando há seleção, é chamado `EditSelection::setSize`. A ação de desfazer é criada em `control/tools/EditSelectionContents.cpp` como `SizeUndoAction`, da pasta `undo/SizeUndoAction.h`.
  10.  **Sistema de arquivos** (diagramas 5 e 3): o nível de cada ferramenta é gravado em `ToolHandler::saveState` (`control/ToolHandler.cpp`), que usa `settings->getCustomElement("tools")` da pasta `control/settings/`. As larguras dos traços ficam no documento `.xopp`, lido por `control/xojfile/LoadHandler.cpp`.
  11.  **GTK3** (diagrama 5): dependência declarada em `CMakeLists.txt` da raiz do repositório; as ações `GSimpleAction` usadas em `ActionProperties.h` são da GLib/GIO.
