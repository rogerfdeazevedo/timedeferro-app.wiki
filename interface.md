# Interface

<br>

## Tela#01 - Menu Principal

Nessa tela temos uma arte com o logo do jogo e as opções: 

* Novo Jogo
* [CANCELADO] Continuar
* [CANCELADO] Histórico 
* Créditos 
* Sair

**Novo Jogo**

> Inicia uma nova aventura, e leva o Jogador para tela de **Introdução com o Provessor Artigo**.

**Continuar**

> Esse menu deve ser habilitado somente depois do Jogador passar o Level 1, e enquanto não concluír o Level 5 de uma aventura.

**Histórico**

> Esse menu deve ser habilitado somente depois do Jogador passar o Level 1 de uma aventura. Vamos salvar um histórico de até as últimas duas (2) aventuras, com detalhes de cada Level.


**Créditos**

> Mostra os créditos do jogo.

**Sair**

> Fecha o aplicativo.

<br>

![tela-01][tela-01-url]

<br>

---

## Tela#02 - Introdução com Professor Artigo (Tutorial)

O personagem Professor Artigo, faz uma breve explicação sobre a  história do jogo e sobre como jogar. 

<br>

**História**

Ei pessoa!? Preciso que me ajude a enviar os heróis mais adequados, para cada incidente na cidade.

O novo chefão do crime do Bairro Proibido  - Lirou Diou - não economiza esforços pra tocar o terror nas pesssoas em Saranda City.  

<br>

**Instruções ao jogador**

Observe bem os detalhes nas missões, e as caracterícias dos heróis. E escolha enviar o herói com os atributos mais adequados para cada situação.

<br>

<br>

![tela-02][tela-02-url]

<br>

---

## Tela#03 - Mapa da Cidade (Seleção de Missão)

Cinco (5) pontos de local espalhados pelo mapa, indicam os Levels que serão as situações que os heróis preciam enfrentar.

* Um caminho se forma até o Bairro Proibido.
* As missões sempre começam no Level 1.
* O Level 5 é o level máximo.
* Estatístas do Jogador
  * Continues: 3 

<br>

> O Jogador só pode selecionar o Level disponível para seleção.

> Quando um Level é resolvido, ele fica indisponível para selação e habilitamos apenas o próximo Level. 

> O Jogador pode pressionar o ícone do Menu para voltar ao **Menu Principal**.

> Para avançar O Jogador precisa pressionar o ícone do Level para iniciar um Level **Resumo da Treta (Descriçao da Missão)**.

<br>

![tela-03][tela-03-url]

<br>

---

## Tela#04 - Resumo da Treta (Descriçao da Missão) 

Professor Artigo descreve a missão com os parâmtros:

* Lugar (Cenário)
* Treta (Problema)
* Meliante (Personagem Antagonista)

<br>

> Esses parâmetros serão gerados randomicamente sempre que o Jogador iniciar um **Novo Jogo**.

> Para avançar o Jogador precisa pressionar o botão **Herói do Dia (Seleção de Herói)**.
  
<br>

<!--[tela-04][tela-04-url]-->

<br>

---

## Tela#05 - Herói do Dia (Seleção de Herói)

O Jogador precisa fazer uma escolha, nessa tela vamos ter:

* Lista com os cinco (5) heróis.
* Detalhes das caracterísiticas e atributos do herói em destaque na lista.
* Resumo dos parâmetros de **Resumo da Treta (Descriçao da Missão)**.

<br>

> Para avançar o Jogador precisa pressionar o botão **Escolher Herói**, e vai para tela de **Arsenal (Seleção de Estratégia)**.

<br>

<!--[tela-05][tela-05-url]-->

<br>

---

## [CANCELADO] Tela#06 - Arsenal (Seleção de Estratégia) 

O Jogador precisa escolher a melhor Estratégia para auxiliar o Herói na missão, nessa tela vamos ter:

* Lista com três (3) tipos de objetos.
  * Arma
  * Ferramenta
  * Objeto Inusitado. 
* Resumo das caracterísiticas e atributos do herói escolhido.
* Resumo dos parâmetros de **Resumo da Treta (Descriçao da Missão)**.

<br>
  
> Os objetos são sorteados para cada Level.

> Para avançar o Jogador precisa pressionar o botão **Escolher Arsenal**, e vai para tela de **Resolvendo as Coisas (Combate)**.

<br>

<!--[tela-06][tela-06-url]-->

<br>

---

## Tela#07 - Resolvendo as Coisas (Combate)

O resultado do combate define se o Jogador vence, todas as escolhas do Jogador são computadas contra os parâmetros do Level e do Personagem Antagonista do Level. 

Mostramos a :

* Imagem do Lugar (Cenário) no fundo.
* Personagems se confrontando, ao estilo "Versus".
* Enquanto uma barra de progresso carrega, dura dez (10) segundos.

<br>

> Após a barra de progresso carregar, vavai para tela de **Treta Resolvida (Resultado da Missão)**.

<br>

<!--[tela-07][tela-07-url]-->

<br>

---

## Tela#08 - Treta Resolvida (Resultado da Missão) - Sucesso

Caso o jogador tenha vencido o Combate, apresentamos a tela de Sucesso com:

* Imagem do Lugar (Cenário) no fundo.
* Imagem do Herói.
* Rank Alfabético de desempenho.
* Pontuação de Score de desempenho.

<br>

> Para avançar o Jogador precisa pressionar o botão **Let's Go!**, e vai para tela de **Mapa da Cidade (Seleção de Missão)**.

<br>

<!--[tela-08][tela-08-url]-->

<br>

---

## Tela#09 - Revanche do Herói (Resultado da Missão) - Falha

Caso o jogador tenha perdido o Combate, e ainda tenha **Continue** apresentamos a tela de Revanche do Herói com:

* Imagem do Herói Caído.
* Contagem Regressiva de dez (10) a zero (0) segundos.

<br>

> Para aceitar o continue o Jogador precisa pressionar o botão **Verde**, e vai para tela de **Mapa da Cidade (Seleção de Missão)**.

> Quando a contagem regressiva terminar ou o Jogador declinar o **Continue** no botão **Vermelho**, vai para tela **Game Over (Resultado da Missão) - Falha**

<br>

<!--[tela-09][tela-09-url]-->

---

## Tela#10 - Game Over (Resultado da Missão) - Falha

Na tela apresentamos a imagem do vilão do jogo – **_Lirou Diou_** reclamando para o Jogador, dizendo uma das frases abaixo.definir qual frase exibir.

* *“Não tô te xingando o animal!”.
* *“Tu vai tomar um tufo!”

<br>

>  A cada Game Over , fazemos um sorteio para definir a mensagem exibida.

> Depois de dez (10) segundos, e vai para tela de **Menu Principal**.

<br>

<!--[tela-10][tela-10-url]-->

<br>

---

## [CANCELADO] Tela#11 - Cidade Segura ou não ... (Tela Final)

Quando o jogador passar o último Level, irá ver uma imagem dos heróis prendendo o vilão.

<br>

> Depois de dez (10) segundos, e vai para tela de **Menu Principal**.

<br>

<!--[tela-11][tela-11-url]-->

<br>

---

## [CANCELADO] Tela#12 - Créditos

Informações de:

* Autor do jogo. 
* Agradecimentos de colaboradores (caso tenha).
* Agradecimentos ao professor.
* Recursos utilizados.

> O Jogador pode voltar para tela de **Menu Principal**.

<br>

<!--[tela-12][tela-12-url]-->

<br>

---

## [CANCELADO]Tela#13 - Histórico

Salvamos uma lista com as últimas duas (2) aventuras jogadas pelo jogador. Cada aventura tem no máximo cinco (5) Leveis, totalizando dez (10) registros no banco de dados.

Quando passar desse limite apagamos sempre a missão mais antiga (com o id menor), para salvar a mais recente. Uma descrição da missão com os dados:

* Id da Aventura
* Data da Aventura
* Id da Missão
* Data da Missão
* Cenário
* Problema
* Antagonista
* Herói
* Estratégias
* Pontuação
* Rank
* Level

<br>

> Exibimos a lista sem gráficos, apenas texto.

> O Jogador pode voltar para tela de **Menu Principal**.

<br>

<!--[tela-13][tela-13-url]-->

<br>

---

## Fluxo de Telas

<br>

![fluxo-de-telas][fluxo-de-telas-url]

<br>

<!-- Markdown link & img dfn's -->

[fluxo-de-telas-url]: img/fluxo-de-telas.png
[tela-01-url]: img/tela-01.png
[tela-02-url]: img/tela-02.png
[tela-03-url]: img/tela-03.png
[tela-04-url]: img/tela-04.png
[tela-05-url]: img/tela-05.png
[tela-06-url]: img/tela-06.png
[tela-07-url]: img/tela-07.png
[tela-08-url]: img/tela-08.png
[tela-09-url]: img/tela-09.png
[tela-10-url]: img/tela-10.png
[tela-11-url]: img/tela-11.png
[tela-12-url]: img/tela-12.png
[tela-13-url]: img/tela-13.png