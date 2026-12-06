# UML e compreensão do sistema

A produção dos diagramas partiu do mapeamento de uma das funcionalidades do software: alterar a espessura da caneta (pen thickness). A ferramenta de modelagem escolhida para geração dos mesmos foi o PlantUML via VSCode.

Dentro do código fonte, percorremos 3 subpastas de src/core/:
GUI → Action: o clique em um ToolButton dispara a ação GTK win.tool-size, com o nível escolhido como parâmetro.
Action → Control: o ActionDatabase chama ActionProperties<TOOL_SIZE>::callback, que chama Control::setToolSize(size). Pelo menu "Pen → Size", o caminho é TOOL_PEN_SIZE, que vai direto em ToolHandler::setPenSize().
Se houver seleção: o Control chama EditSelection::setSize(...). Isso altera Stroke::setWidth() nos traços selecionados e registra uma SizeUndoAction no undo.
Control → ToolHandler → Tool: ToolHandler::setSize() limita o valor ao intervalo válido e grava o nível na ferramenta ativa com ToolBase::setSize().
Volta pelo Observer: o ToolHandler avisa o ToolListener, que é implementado pelo próprio Control, por meio de toolSizeChanged(). O Control então:
atualiza o estado das ações, o que sincroniza os botões e os itens do menu;
chama XournalppCursor::updateCursor().
No próximo traço: InputHandler::createStroke() chama ToolHandler::getThickness(), que devolve thickness[getSize()] da ferramenta, e grava o resultado com Stroke::setWidth().
A caneta tem estes valores padrão: 0.42 / 0.85 / 1.41 / 2.26 / 5.67 pt (aproximadamente 0.15 / 0.3 / 0.5 / 0.8 / 2 mm). Eles são definidos no construtor do ToolHandler.

Padrões que aparecem no fluxo: Command (Actions do GTK + ActionProperties), Observer (ToolListener), Mediator (Control) e Composição (ToolHandler contém as Tools).

## Diagrama de Classes

## Diagrama de Sequência

## Diagrama de Pacotes

## Diagrama de Atividades

## Diagrama de contexto

A dupla deverá indicar pelo menos 5 correspondências entre elementos dos diagramas e elementos concretos do código.
Exemplo:
A classe User do diagrama corresponde ao arquivo/módulo ....
Os diagramas poderão ser produzidos utilizando PlantUML, Mermaid ou outra ferramenta de modelagem UM
