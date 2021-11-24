# Interface

## Fluxo de Telas

<br>

![fluxo-de-telas][fluxo-de-telas-url]

<br>

## (1) Tela Inicial - Menu

Nessa tela temos uma arte com o logo do jogo e as opções: 

* Começar: Vai para tela “Introdução como o Professor Artigo”.
* Créditos: Mostra os créditos do jogo.
* Histórico de Missões: Carrega as últimas dez missões que já foram realizadas.
* Sair: Fecha o aplicativo.

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-1][tela-1-url]         | . . .         |


<br>

## (2) Introdução com Professor Artigo

O personagem Professor Artigo, faz uma breve explicação da história do jogo e sobre como jogar. Com a confirmação do jogador, o jogo inicia e vamos para a primeira missão. 

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-2][tela-2-url]         | . . .         |


<br>

## (3) Descrição da Missão 

Professor Artigo descreve o Cenário, o Problema e o Antagonista da fase.

* As missões sempre começam no Level 1.
* O Level 5 é o level máximo.
* Não tem continue.
* Cada vez que começar um novo jogo inicia no Level 
  
<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-3][tela-3-url]         | . . .         |


<br>

## (4) Seleção de Herói

Professor Artigo pede ajuda do jogador para escolher um herói da lista, com o melhor perfil para resolver a missão.

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-4][tela-4-url]         | . . .         |


<br>

## (5) Seleção de Estratégia 

Professor Artigo pede ajuda novamente ao jogador para escolher a melhor Estratégia para auxiliar o Herói na missão. 

Essa estratégia pode ser uma:

* Arma
* Ferramenta
* Objeto Inusitado. 

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-5][tela-5-url]         | . . .         |


<br>

## (6) Combate

O resultado do combate define se o Jogador vence o Antagonista, para poder resolver o problema da Missão. 

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-6][tela-6-url]         | . . .         |


<br>

## (7) Resultado da Missão 

Caso o jogador tenha vencido a missão, apresentamos a tela de Sucesso, do contrário a tela de Game Over.

Na tela de Sucesso apresentamos a imagem do Herói com um sistema de Rank alfabético e pontuação de Score.

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-7][tela-7-url]         | . . .         |


<br>

## (8) Game Over

Na tela apresentamos a imagem do vilão do jogo – **_Lirou Diou_** reclamando para o Jogador, dizendo uma das frases abaixo. A cada Game Over , fazemos um sorteio para definir qual frase exibir.

* *“Não tô te xingando o animal!”.
* *“Tu vai tomar um tufo!”

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-8][tela-8-url]         | . . .         |


<br>

## (9) Tela Final

Quando o jogador passar o último Level, irá ver uma imagem dos heróis prendendo o vilão.

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-9][tela-9-url]         | . . .         |


<br>

## (10) Créditos

Informações do autor do jogo, de colaboradores (caso tenha), dos recursos utilizados, do professor e disciplina do curso.

<br>

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-10][tela-10-url]         | . . .         |


<br>

## (11) Histórico de Missões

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

| Protótipo        | . . .        |
| ------------- |:-------------:|
| ![tela-11][tela-11-url]         | . . .         |


<br>

<!-- Markdown link & img dfn's -->

[fluxo-de-telas-url]: img/fluxo-de-telas.png
[tela-1-url]: img/tela-1.png
[tela-2-url]: img/tela-2.png
[tela-3-url]: img/tela-3.png
[tela-4-url]: img/tela-4.png
[tela-5-url]: img/tela-5.png
[tela-6-url]: img/tela-6.png
[tela-7-url]: img/tela-7.png
[tela-8-url]: img/tela-8.png
[tela-9-url]: img/tela-9.png
[tela-10-url]: img/tela-10.png
[tela-11-url]: img/tela-11.png