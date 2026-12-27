---
title: Introdução à Álgebra Linear
description: >-
  Sistemas de Equações Lineares.
  Matriz aumentada de um SEL.
  Matriz em Escada de Linhas.
  Incógnitas dependentes/livres.
  Transformações sobre as linhas de uma matriz.
  Processo de Eliminação de Gauss.
  Forma reduzida de escada de linhas.
  Característica e grau de indeterminação.
  Discussão de sistemas.
path: /al/introducao
type: content
---

# Introdução à Álgebra Linear

```toc

```

## Sistemas de Equações Lineares (SEL)

:::info[Equação Linear]

Uma equação linear para as incógnitas $x_1, x_2, \ldots, x_n$ é toda a equação sob a forma

$$
a_1 x_1 + a_2 x_2 + \ldots + a_n x_n = b, \qquad a_1, \ldots, a_n, b \in \mathbb{R}
$$

Mais ainda, $(s_1, \ldots, s_n)$ diz-se uma solução desta equação caso
possamos verificar que:

$$
a_1 s_1 + a_2 s_2 + \ldots + a_n s_n = b.
$$

:::

Podemos, claro está, criar um sistema com um número arbitrário de equações lineares:

$$
\begin{aligned}
\begin{cases}
  a_{11} x_1 + a_{12} x_2 + \ldots + a_{1n} x_n = b_1, \\
  a_{21} x_1 + a_{22} x_2 + \ldots + a_{2n} x_n = b_2, \\
  \vdots \\
  a_{m1} x_1 + a_{m2} x_2 + \ldots + a_{mn} x_n = b_m
\end{cases}
\end{aligned}
$$

Note-se que aqui podemos igualmente definir $(s_1, \ldots, s_n)$ como uma solução para o sistema:
requer-se, aqui, que seja solução de todas as equações do sistema.

:::details[Exemplo]

Consideremos o sistema de equações lineares seguinte:

$$
\begin{aligned}
\begin{cases}
  x - y = -5, \\
  2x - y = -2 \\
\end{cases}
\end{aligned}
$$

Uma solução possível para o sistema apresentado é $(3, 8)$, visto que:

$$
\begin{aligned}
\begin{cases}
  3 - 8 = -5, \\
  2 \cdot 3 - 8 = -2
\end{cases}
\end{aligned}
$$

:::

Definimos $S$ como o conjunto de todas as soluções $(s_1, \ldots, s_n)$ para um dado SEL.
Podemos, recorrendo a este conjunto, fazer algumas afirmações quanto a sistemas de equações lineares:
um SEL diz-se [**possível**](color:orange) caso $S$ não corresponda ao conjunto vazio,
e [**determinado**](color:green) caso este possua um único elemento. Mais ainda, temos que
dois SEL são [**equivalentes**](color:blue) caso os respetivos conjuntos de soluções sejam iguais.

### Matrizes de um SEL

Uma das noções principais (senão mesmo a principal) de Álgebra Linear é a de [**matriz**](color:orange).
Uma matriz nada mais é que uma forma alternativa, mais compacta, de representar um SEL.

Considerando o exemplo-base de SEL,

$$
\begin{aligned}
\begin{cases}
  a_{11} x_1 + a_{12} x_2 + \ldots + a_{1n} x_n = b_1, \\
  a_{21} x_1 + a_{22} x_2 + \ldots + a_{2n} x_n = b_2, \\
  \vdots \\
  a_{m1} x_1 + a_{m2} x_2 + \ldots + a_{mn} x_n = b_m
\end{cases}
\end{aligned}
$$

podemos definir a respetiva **matriz do sistema** da seguinte forma:

$$
A = \begin{bmatrix}
  a_{11} & a_{12} & \ldots & a_{1n} \\
  a_{21} & a_{22} & \ldots & a_{2n} \\
  \ldots & \ldots & \ldots & \ldots \\
  a_{m1} & a_{m2} & \ldots & a_{mn}
\end{bmatrix}
$$

Existe ainda a noção de **matriz aumentada do sistema**, que incorpora os números reais
do lado direito das equações (os $b_i$). Representamo-la de forma igualmente simples:

$$
A|b = \begin{bmatrix}
  a_{11} & a_{12} & \ldots & a_{1n} & b_1 \\
  a_{21} & a_{22} & \ldots & a_{2n} & b_2 \\
  \ldots & \ldots & \ldots & \ldots & \ldots \\
  a_{m1} & a_{m2} & \ldots & a_{mn} & b_m
\end{bmatrix}
$$

## Matriz em Escada de Linhas

É natural que se tentem encontrar formas de resolver SEL da forma mais eficiente possível:
é um problema extremamente frequente em várias áreas da matemática e engenharia!
Ora, quanto mais simples for a matriz aumentada, mais simples será resolver o problema, claro.
A simplicidade da matriz, aqui, prende-se quanto à sua forma: temos que é muito mais simples
resolver um SEL quando apresentado sob a forma de matriz caso esta esteja em [**escada de linhas**](color:orange).

:::info[Matriz em Escada de Linhas]

Dizemos que uma matriz se encontra em escada de linhas quando:

- Não existem linhas nulas acima de linhas não nulas;
- Toda a linha não nula abaixo de uma linha arbitrária $L$ tem o seu **pivô** à **direita** do de $L$.

Dizemos ainda que este "pivô" corresponde ao [**primeiro coeficiente não nulo**](color:green) da linha em questão.

:::

:::details[Exemplo]

Encontram-se, de seguida, duas matrizes: a da esquerda está em escada de linhas, enquanto que a da direita não:
como podemos observar, a segunda linha tem o seu pivô à direita do da terceira, ditando
assim que a matriz não está em escada de linhas.

$$
\begin{aligned}
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  0 & 1 & 2 & 3 \\
  0 & 0 & 1 & 2 \\
  0 & 0 & 0 & 1
\end{bmatrix}
\qquad
\begin{bmatrix}
  1 & 2 & 3 & 4 \\
  0 & 0 & 1 & 2 \\
  0 & 1 & 2 & 3 \\
  0 & 0 & 0 & 1
\end{bmatrix}
\end{aligned}
$$

:::

Resta ainda adicionar a noção de incógnitas **livres** e **dependentes**.
Uma incógnita, $x_i$, diz-se [**dependente**](color:green) se na respetiva coluna da matriz aumentada do
sistema em que se encontra houver um pivô. Caso contrário, diz-se [**livre**](color:red).
De realçar que esta análise só pode ser realizada a matrizes **em escada de linhas.**

Atentemos na seguinte matriz:

$$
A|b = \begin{bmatrix}
  \boxed{1} & 1 & -1 & 2 \\
  0 & \boxed{1} & -1 & 3
\end{bmatrix}
$$

Temos, aqui, que as incógnitas $x_1$ e $x_2$ são dependentes, visto que são pivôs das primeira
e segunda linhas, respetivamente. Por outro lado, $x_3$ é uma incógnita livre!

:::tip[]

Podemos daqui retirar algumas noções-chave sobre sistemas de equações lineares:

- Um SEL diz-se impossível caso exista um pivô na última coluna da matriz aumentada do sistema.
  Ora, a justificação é relativamente simples: se existe um pivô na última coluna, quer dizer
  que os coeficientes para todas as incógnitas serão, nessa linha, $0$, e portanto
  teremos uma equação tal que $0 = b_i, b_i \neq 0$ - uma contradição, portanto.
- Um SEL diz-se possível e determinado caso não haja pivô na última coluna e todas as outras colunas tenham pivô.
- Um SEL diz-se possível e indeterminado caso não haja pivô na última coluna e pelo menos uma das outras colunas não tenha pivô.

:::

Abordámos acima os conceitos-base referentes à noção de SEL e matriz.
Não foi abordada, contudo, uma forma de chegar à matriz em escada de linhas de um sistema.
Para nos ajudar a fazê-lo, vamos primeiro olhar para um conjunto de transformações
que podemos aplicar às linhas de uma matriz.

:::info[Transformações Elementares sobre as Linhas de uma Matriz]

- Podemos **trocar as linhas de uma matriz**, sem que tal altere o conjunto-solução do sistema:
  estamos, no fundo, apenas a trocar a ordem pela qual as equações aparecem, pelo que
  o resultado final será o mesmo. Podemos denotar esta operação através de $L_i \leftrightarrow L_j$.
- Podemos **multiplicar uma linha por um número não nulo**, sem que tal altere o conjunto-solução do sistema:
  estamos apenas a multiplicar todos os coeficientes (e $b_i$) da linha pelo mesmo número, pelo que
  a solução será a mesma, já que ter $2x + y = 1$ é equivalente a ter $4x + 2y = 2$ (por exemplo).
  Podemos denotar esta operação através de $\alpha L_i$, onde $\alpha \neq 0$ é o tal número pelo qual estamos a multiplicar a linha
  (no exemplo, $\alpha = 2$). Multiplicar por $0$ apagaria a equação, alterando o conjunto-solução.
- Podemos **substituir uma linha pela sua soma com o múltiplo de outra linha**, sem que tal altere o conjunto-solução do sistema:
  colocando a questão de forma mais simples, se $A = B$ e $C = D$, então podemos afirmar que $A + C = B + D$.
  Podemos denotar esta operação através de $L_i + \alpha L_j$.

:::

## Processo de Eliminação de Gauss

Trata-se de um processo de resolução de sistemas de equações lineares, assente na noção
de matriz aumentada e nas transformações elementares referidas acima. O processo é bastante simples:

- Começamos por criar a matriz aumentada do sistema, $A|b$, tendo em atenção a ordem das incógnitas.
- Aplicamos sucessivas transformações elementares sobre as linhas da mesma, até obter uma matriz em escada de linhas.
- Verificamos se o sistema é possível, identificando nesse caso as incógnitas dependentes e livres.
- Resolver, por fim, o sistema.

:::details[Exemplos]

Considerando o seguinte SEL e respetiva matriz aumentada:

$$
\begin{aligned}
\begin{cases}
  x_1 + x_2 = 1 \\
  2x_1 + 2x_2 + x_3 = 0 \\
  3x_1 + x_3 = 1
\end{cases}
\qquad \qquad
\begin{bmatrix}
  1 & 1 & 0 & 1 \\
  2 & 2 & 1 & 0 \\
  3 & 0 & 1 & 1
\end{bmatrix}
\end{aligned}
$$

Teremos, por eliminação de Gauss:

$$
\begin{aligned}
\begin{bmatrix}
  1 & 1 & 0 & 1 \\
  2 & 2 & 1 & 0 \\
  3 & 0 & 1 & 1
\end{bmatrix}
\underrightarrow{L_2 - 2L_1}
\begin{bmatrix}
  1 & 1 & 0 & 1 \\
  0 & 0 & 1 & -2 \\
  3 & 0 & 1 & 1
\end{bmatrix}
\underrightarrow{L_3 - 3L_1}
\begin{bmatrix}
  1 & 1 & 0 & 1 \\
  0 & 0 & 1 & -2 \\
  0 & -3 & 1 & -2
\end{bmatrix}
\end{aligned}
\\
\underrightarrow{L_2 \leftrightarrow L_3}
\begin{bmatrix}
  \boxed{1} & 1 & 0 & 1 \\
  0 & \boxed{-3} & 1 & -2 \\
  0 & 0 & \boxed{1} & -2
\end{bmatrix}
$$

A matriz está, assim, em escada de linhas, e o sistema é possível e determinado. Podemos, então, resolvê-lo:

$$
\begin{aligned}
\begin{cases}
  x_1 + x_2 = 1 \\
  2x_1 + 2x_2 + x_3 = 0 \\
  3x_1 + x_3 = 1
\end{cases}
\leftrightarrow
\begin{cases}
  x_1 + x_2 = 1 \\
  -3x_2 + x_3 = -2 \\
  x_3 = -2
\end{cases}
\leftrightarrow
\begin{cases}
  x_1 = 1 \\
  x_2 = 0 \\
  x_3 = -2
\end{cases}
\end{aligned}
$$

Temos, portanto, que relativamente a este SEL, $S = \{(1, 0, -2)\}$.

---

Podem ainda surgir problemas com coeficientes desconhecidos. Consideremos o seguinte SEL e respetiva matriz aumentada:

$$
\begin{aligned}
\begin{cases}
  x_1 + \alpha x_3 = 1 \\
  2x_1 + 2x_2 + x_3 = 0 \\
  3x_1 + x_3 = \beta
\end{cases}
\qquad \qquad
\begin{bmatrix}
  1 & 0 & \alpha & 1 \\
  2 & 2 & 1 & 0 \\
  3 & 0 & 1 & \beta
\end{bmatrix}
\end{aligned}
$$

Pretendemos descobrir os valores de $\alpha$ e $\beta$ para os quais o sistema é possível e indeterminado.
Por eliminação de Gauss, temos:

$$
\begin{aligned}
\begin{bmatrix}
  1 & 0 & \alpha & 1 \\
  2 & 2 & 1 & 0 \\
  3 & 0 & 1 & \beta
\end{bmatrix}
\underrightarrow{L_2 - 2L_1}
\begin{bmatrix}
  1 & 0 & \alpha & 1 \\
  0 & 2 & 1 - 2\alpha & -2 \\
  3 & 0 & 1 & \beta
\end{bmatrix}
\underrightarrow{L_3 - 3L_1}
\begin{bmatrix}
  1 & 0 & \alpha & 1 \\
  0 & 2 & 1 - 2\alpha & -2 \\
  0 & 0 & 1 - 3\alpha & \beta - 3
\end{bmatrix}
\end{aligned}
$$

Podemos, daqui, retirar que:

$$
\begin{aligned}
\begin{cases}
  x_1 + \alpha x_3 = 1 \\
  2x_2 + (1 - 2\alpha)x_3 = -2 \\
  (1 - 3\alpha)x_3 = \beta - 3
\end{cases}
\end{aligned}
$$

A discussão depende, agora, apenas da entrada $1 - 3\alpha$, que é candidata a pivô da terceira linha:

- se $\alpha \neq \frac{1}{3}$, todas as colunas (exceto a última) têm pivô, pelo que o sistema é
  **possível e determinado**, qualquer que seja $\beta$;
- se $\alpha = \frac{1}{3}$, a última linha fica $\begin{bmatrix} 0 & 0 & 0 & \beta - 3 \end{bmatrix}$:
  - se $\beta \neq 3$, há um pivô na última coluna, pelo que o sistema é **impossível**;
  - se $\beta = 3$, a última linha é nula e $x_3$ é livre, pelo que o sistema é **possível e indeterminado**.

O sistema é, portanto, possível e indeterminado se e só se $\alpha = \frac{1}{3}$ e $\beta = 3$.

:::

## Forma Reduzida de Escada de Linhas

Podemos continuar a simplificar uma matriz em escada de linhas até chegar à sua
[**forma reduzida**](color:orange), da qual a solução do sistema se lê diretamente.

:::info[Matriz em Escada de Linhas Reduzida]

Uma matriz diz-se em escada de linhas reduzida quando:

- está em escada de linhas;
- todos os pivôs são iguais a $1$;
- cada pivô é a única entrada não nula da respetiva coluna.

:::

O processo que nos leva até lá é o [**método de Gauss-Jordan**](color:green): depois da eliminação de Gauss
(que anula as entradas **abaixo** dos pivôs), dividimos cada linha pelo seu pivô e anulamos as entradas
**acima** dos pivôs, da última linha para a primeira.

Ao contrário da matriz em escada de linhas, a forma reduzida de uma matriz é **única**.

:::details[Exemplo]

$$
\begin{bmatrix}
  1 & 2 & 1 & 3 \\
  0 & 2 & 2 & 2
\end{bmatrix}
\underrightarrow{\frac{1}{2}L_2}
\begin{bmatrix}
  1 & 2 & 1 & 3 \\
  0 & 1 & 1 & 1
\end{bmatrix}
\underrightarrow{L_1 - 2L_2}
\begin{bmatrix}
  \boxed{1} & 0 & -1 & 1 \\
  0 & \boxed{1} & 1 & 1
\end{bmatrix}
$$

Lendo a matriz como a matriz aumentada de um sistema, temos diretamente $x_1 = 1 + x_3$ e $x_2 = 1 - x_3$, com $x_3$ livre:

$$
S = \{(1 + t, 1 - t, t) : t \in \R\}
$$

:::

## Característica e Grau de Indeterminação

:::info[Definição]

A [**característica**](color:orange) de uma matriz $A$, $\car(A)$, é o número de pivôs de
qualquer matriz em escada de linhas obtida a partir de $A$ por eliminação de Gauss.

Num SEL com $n$ incógnitas e matriz $A$, o [**grau de indeterminação**](color:green) do sistema
(quando este é possível) é o número de incógnitas livres:

$$
\text{grau de indeterminação} = n - \car(A)
$$

:::

Com estas noções, a discussão de um sistema $Ax = b$ com $n$ incógnitas fica bastante sistemática:

:::tip[Classificação de um SEL]

- $\car(A) < \car(A|b)$: o sistema é [**impossível**](color:red) (há um pivô na última coluna);
- $\car(A) = \car(A|b) = n$: o sistema é [**possível e determinado**](color:green);
- $\car(A) = \car(A|b) < n$: o sistema é [**possível e indeterminado**](color:orange), com grau de indeterminação $n - \car(A)$.

Note-se que um sistema homogéneo ($b = 0$) é sempre possível, já que $x = 0$ é sempre solução.

:::

No exemplo com parâmetros acima, para $\alpha = \frac{1}{3}$ e $\beta = 3$ temos
$\car(A) = \car(A|b) = 2 < 3$, pelo que o sistema é possível e indeterminado com grau de indeterminação $1$.

## Escrever um Sistema a partir do Conjunto de Soluções

É frequente pedirem o "caminho inverso": dado um conjunto de soluções na forma paramétrica,
escrever um sistema (ou uma só equação) que o tenha como conjunto de soluções.

A ideia é **eliminar os parâmetros**: escrevemos as condições sobre $(x_1, \ldots, x_n)$ para que
exista uma escolha dos parâmetros que o gere, e aplicamos eliminação de Gauss. As linhas que ficam
nulas do lado dos parâmetros dão-nos as equações pretendidas.

:::details[Exemplo]

Procuremos uma equação cujo conjunto de soluções seja

$$
S = \{(1 + s, s + t, 2 - t) : s, t \in \R\} = \{(1, 0, 2) + s(1, 1, 0) + t(0, 1, -1) : s, t \in \R\}
$$

Temos que $(x, y, z) \in S$ se e só se o sistema seguinte (nas incógnitas $s$ e $t$) é possível:

$$
\begin{cases}
  s = x - 1 \\
  s + t = y \\
  -t = z - 2
\end{cases}
\qquad
\augmatrix{cc|c}{
  1 & 0 & x - 1 \\
  1 & 1 & y \\
  0 & -1 & z - 2
}
\underrightarrow{L_2 - L_1}
\augmatrix{cc|c}{
  1 & 0 & x - 1 \\
  0 & 1 & y - x + 1 \\
  0 & -1 & z - 2
}
\underrightarrow{L_3 + L_2}
\augmatrix{cc|c}{
  1 & 0 & x - 1 \\
  0 & 1 & y - x + 1 \\
  0 & 0 & -x + y + z - 1
}
$$

O sistema é possível se e só se não houver pivô na última coluna, ou seja, se e só se
$-x + y + z - 1 = 0$. Assim, $S$ é o conjunto de soluções da equação

$$
-x + y + z = 1
$$

Podemos confirmar: $-(1 + s) + (s + t) + (2 - t) = 1$. Como $S$ tem dois parâmetros livres
em $\R^3$, precisamos de $3 - 2 = 1$ equação; com um só parâmetro precisaríamos de duas
(um sistema com característica $2$).

:::
