# UML e compreensão do sistema

Os diagramas produzidos pelos alunos correspondem ao caminho percorrido por uma funcionalidade específica dentro do software: o recurso de borracha. A ferramenta de modelagem escolhida para geração dos mesmos foi o PlantUML via VSCode.

A modelagem foi feita a partir da análise do código fonte disponível. A pasta src/ contém a implementação das funcionalidades do Xournal++. Exploraremos sua subpasta core/, que contém o núcleo funcional do sistema. Dentro de core/, a funcionalidade precisa passar por dentro de 6 outras subpastas, cada uma com uma função na arquitetura:

gui/inputdevices: a pasta gui/ possui foco nos componentes relacionados à interface gráfica e é responsável pela captura do evento. 

control/: ao controle das operações e interações do programa. O que acontece quando o usuário seleciona a ferramenta de borracha, como essa ação é encaminhada para o componente responsável e como o programa controla essa operação.

model/: representa as entidades e estruturas que compõem o domínio do software

plugin/: o Xournal++ permite extensões utilizando Lua. Essa pasta é um lugar imortante para investigar como o programa integra essas extensões ao seu funcionamento

undo/: responsavel por funcionalidades relacionadas ao histórico de oerações

view/: como os elementos do documento são apresentados visualmente

## Diagrama de Classes
Nesse diagrama existem 17 classes, todas recebendo o nome encontrado no código fonte original do software. 

## Diagrama de Sequência

## Diagrama de Pacotes

## Diagrama de Atividades

## Diagrama de contexto

A dupla deverá indicar pelo menos 5 correspondências entre elementos dos diagramas e elementos concretos do código.
Exemplo:
A classe User do diagrama corresponde ao arquivo/módulo ....
Os diagramas poderão ser produzidos utilizando PlantUML, Mermaid ou outra ferramenta de modelagem UM
