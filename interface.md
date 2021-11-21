# Interface

<br>

## (1) Tela Inicial - Menu

Nessa tela temos uma arte com o logo do jogo e as opções: 

* Começar: Vai para tela “Introdução como o Professor Artigo”.
* Créditos: Mostra os créditos do jogo.
* Histórico de Missões: Carrega as últimas dez missões que já foram realizadas.
* Sair: Fecha o aplicativo.

<br>

## (2) Introdução com Professor Artigo

O personagem Professor Artigo, faz uma breve explicação da história do jogo e sobre como jogar. Com a confirmação do jogador, o jogo inicia e vamos para a primeira missão. O Jogador tem a opção de pular para Descrição da Missão.

<br>

## (3) Descrição da Missão 

Professor Artigo descreve o Cenário, o Problema e o Antagonista da fase.

* As missões sempre começam no Level 1.
* O Level 5 é o level máximo.
* Não tem continue.
* Cada vez que começar um novo jogo inicia no Level 1.

<br>

## (4) Seleção de Herói

Professor Artigo pede ajuda do jogador para escolher na lista, o herói com o melhor perfil para resolver a missão.

<br>

## (5) Seleção de Estratégia 

Professor Artigo pede ajuda novamente ao jogador para escolher uma Estratégia para auxiliar o Herói na missão. Essa estratégia pode ser uma:

* Arma
* Ferramenta
* Objeto Inusitado. 

<br>

## (6) Combate

O resultado do combate define se o Jogador vence ou não, o Antagonista para poder resolver o problema da Missão. 

<br>

## (7) Resultado da Missão 

Caso o jogador tenha vencido a missão, apresentamos a tela de Sucesso, do contrário a tela de Game Over.

<br>

## (8) Sucesso

Na tela de Sucesso apresentamos a imagem do Herói com um sistema de Rank alfabético e pontuação de Score.

<br>

## (9) Game Over

Na tela uma imagem do vilão do jogo – **_Lirou Diou_** reclamando para o Jogador, de forma aleatória dizendo uma das frases:

* *“Não tô te xingando o animal!”.
* *“Tu vai tomar um tufo!”

<br>

## (10) Tela Final

Quando o jogador passar o último level, irá ver uma imagem dos heróis prendendo o vilão.

<br>

## (11) Créditos

Informações do autor do jogo, dos colaboradores caso tenha e do professor e disciplina do curso.

<br>

## (12) Histórico de Missões

Salvamos uma lista com as últimas dez (10) missões jogadas pelo jogador. Quando passar desse limite apagamos sempre a missão mais antiga (com o id menor), para salvar a mais recente. Uma descrição da missão com os dados:

* Id
* Cenário
* Problema
* Antagonista
* Herói
* Estratégias
* Pontuação
* Rank
* Level

<br>

## Fluxo de Telas

<br>

![fluxo-de-telas][fluxo-de-telas-url]

<!-- Markdown link & img dfn's -->

[fluxo-de-telas-url]: img/fluxo-de-telas.png

<br>

[Voltar para o início](home.md)