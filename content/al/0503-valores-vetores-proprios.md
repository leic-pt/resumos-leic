---
title: Valores e Vetores Próprios
description: >-
  Como calcular os valores e vetores próprios de uma matriz.
  Polinómio característico de uma matriz.
  Espaços próprios e multiplicidades.
  Diagonalização e potências de matrizes.
  Valores próprios complexos.
  Sistemas de equações diferenciais lineares.
path: /al/valores-vetores-proprios
type: content
---

# Valores e Vetores Próprios de uma Matriz

```toc

```

## Polinómio Característico de uma Matriz

:::tip[Definição]

O polinómio característico de uma matriz $A$ pode ser obtido através de

$$
\det (A - \lambda I)
$$

em que $I$ é a matriz identidade e $\lambda$ um escalar.

:::

Por exemplo, para determinar o polinómio característico de

$$
A = \begin{bmatrix}
5 & -1\\
3 & 1
\end{bmatrix}
$$

começamos por calcular

$$
\det (A - \lambda I) = \begin{vmatrix}
5 - \lambda & -1\\
3 & 1 - \lambda
\end{vmatrix} = (5 - \lambda)(1 - \lambda) + 3
$$

Podemos ainda fatorizar o polinómio, de forma a simplificar a descoberta dos **valores próprios** da matriz.

$$
(5 - \lambda)(1 - \lambda) + 3 = (\lambda-2)(\lambda-4)
$$

## Valores Próprios de uma Matriz

:::tip[Definição]
Um escalar $\lambda$ é um **valor próprio** de $A$ se existir um vetor **não nulo** $v$ tal que

$$
Av = \lambda v
$$

Em geral, trabalhamos com $\lambda \in \R$ e $v \in \R^n$; se admitirmos [valores próprios complexos](#valores-próprios-complexos),
então $\lambda \in \C$ e $v \in \C^n$.

:::

No entanto, sabe-se também que os valores próprios de uma matriz são as raízes do seu [polinómio característico](#polinómio-característico-de-uma-matriz).

Continuando então com o exemplo anterior, os valores próprios da matriz

$$
A = \begin{bmatrix}
5 & -1\\
3 & 1
\end{bmatrix}
$$

vão ser as raízes de $(\lambda-2)(\lambda-4)$, que são

$$
\begin{darray}{c}
\lambda = 2 & \lambda = 4
\end{darray}
$$

## Vetores Próprios de uma Matriz

:::tip[Definição]
Um vetor não nulo $v$ é um **vetor próprio** de $A$ se existir um escalar $\lambda$ tal que

$$
Av = \lambda v
$$

:::

Outra forma de calcular os vetores próprios de uma matriz é através do [espaço nulo](/al/nucleo-caracteristica-matriz#espaço-nulo-de-uma-matriz) de $A - \lambda I$.

Continuando então com o exemplo acima, fazemos o seguinte para cada um dos valores próprios:

- Para $\lambda = 2$:

  Temos então que

  $$
  A - 2I = \begin{bmatrix}
  3 & -1\\
  3 & -1
  \end{bmatrix}
  $$

  Então, os vetores próprios são os vetores que pertencem ao espaço nulo da matriz:

  $$
  \operatorname{Nul} \begin{bmatrix}
  3 & -1\\
  3 & -1
  \end{bmatrix} = \mathcal{L} \{(1,3)\}
  $$

  Assim, o vetor próprio do valor próprio $\lambda = 2$ é $(1,3)$.

- Para $\lambda = 4$:

  Temos então que

  $$
  A - 4I = \begin{bmatrix}
  1 & -1\\
  3 & -3
  \end{bmatrix}
  $$

  Então, os vetores próprios são os vetores que pertencem ao espaço nulo da matriz:

  $$
  \operatorname{Nul} \begin{bmatrix}
  1 & -1\\
  3 & -3
  \end{bmatrix} = \mathcal{L} \{(1,1)\}
  $$

  Assim, o vetor próprio do valor próprio $\lambda = 4$ é $(1,1)$.

Assim temos que os vetores próprios de $A$ são $(1,3)$ ($\lambda = 2$) e $(1,1)$ ($\lambda = 4$).

Ao conjunto de todos os vetores próprios associados a $\lambda$, juntamente com o vetor nulo,
chamamos [**espaço próprio**](color:orange) de $\lambda$:

$$
E(\lambda) = N(A - \lambda I)
$$

No exemplo, $E(2) = L\{(1, 3)\}$ e $E(4) = L\{(1, 1)\}$. Qualquer múltiplo não nulo de $(1, 3)$ é também
vetor próprio associado a $\lambda = 2$.

:::tip[Verificar se um vetor é vetor próprio]

Não é preciso calcular nada de novo: basta calcular $Av$ e ver se é múltiplo de $v$.
Com $A$ como acima, $A(1, 3) = (5 - 3, 3 + 3) = (2, 6) = 2 \cdot (1, 3)$, pelo que $(1, 3)$ é vetor
próprio com valor próprio $2$; já $A(1, 0) = (5, 3)$ não é múltiplo de $(1, 0)$.

:::

## Propriedades dos Valores Próprios

:::info[Propriedades]

Seja $A$ uma matriz $n \times n$ com valores próprios $\lambda_1, \cdots, \lambda_n$ (contados com multiplicidade, eventualmente complexos).

- $\det(A) = \lambda_1 \lambda_2 \cdots \lambda_n$ (o produto dos valores próprios);
- $\op{tr}(A) = \lambda_1 + \lambda_2 + \cdots + \lambda_n$ (a soma dos valores próprios);
- $A$ é invertível se e só se $0$ **não** é valor próprio de $A$;
- os valores próprios de uma matriz triangular (ou diagonal) são as entradas da diagonal principal;
- $A$ e $A^T$ têm o mesmo polinómio característico (logo, os mesmos valores próprios).

:::

No exemplo acima, $\det(A) = 5 + 3 = 8 = 2 \cdot 4$ e $\op{tr}(A) = 5 + 1 = 6 = 2 + 4$.
Estas duas propriedades são ótimas para confirmar as contas, ou para descobrir um valor próprio que falta
(se conhecermos os outros).

Se $Av = \lambda v$, então aplicando $A$ repetidamente obtemos $A^k v = \lambda^k v$; e se $A$ for invertível,
multiplicando por $A^{-1}$ e dividindo por $\lambda$, $A^{-1} v = \frac{1}{\lambda} v$. Assim:

:::tip[Valores próprios de matrizes relacionadas]

Se $\lambda$ é valor próprio de $A$ com vetor próprio $v$, então, **com o mesmo vetor próprio $v$**:

- $\lambda^k$ é valor próprio de $A^k$;
- $\frac{1}{\lambda}$ é valor próprio de $A^{-1}$ (se $A$ for invertível);
- $\alpha \lambda$ é valor próprio de $\alpha A$, e $\lambda + c$ é valor próprio de $A + cI$;
- mais geralmente, $p(\lambda)$ é valor próprio de $p(A)$, para qualquer polinómio $p$.

:::

## Multiplicidade Algébrica e Geométrica

:::info[Definição]

Seja $\lambda$ um valor próprio de $A$, $n \times n$.

- A [**multiplicidade algébrica**](color:orange) de $\lambda$, $m_a(\lambda)$, é a multiplicidade de $\lambda$ como
  raiz do polinómio característico;
- A [**multiplicidade geométrica**](color:green) de $\lambda$, $m_g(\lambda)$, é a dimensão do espaço próprio:

  $$
  m_g(\lambda) = \dim E(\lambda) = \dim N(A - \lambda I) = n - \car(A - \lambda I)
  $$

Verifica-se sempre que $1 \leq m_g(\lambda) \leq m_a(\lambda)$.

:::

Em particular, se $m_a(\lambda) = 1$, então obrigatoriamente $m_g(\lambda) = 1$: só é preciso
verificar a multiplicidade geométrica dos valores próprios **repetidos**.

## Diagonalização

:::info[Definição]

Uma matriz $A$, $n \times n$, diz-se [**diagonalizável**](color:orange) se existirem uma matriz
invertível $P$ e uma matriz diagonal $D$ tais que

$$
A = P D P^{-1} \quad \iff \quad D = P^{-1} A P
$$

:::

:::info[Teorema - Critério de Diagonalização]

Para uma matriz real $A$, são equivalentes:

- $A$ é diagonalizável em $\R$;
- existe uma base de $\R^n$ formada por vetores próprios de $A$ ($A$ tem $n$ vetores próprios linearmente independentes);
- o polinómio característico tem $n$ raízes **reais** (contadas com multiplicidade) **e** $m_g(\lambda) = m_a(\lambda)$ para todo o valor próprio $\lambda$;
- a soma das multiplicidades geométricas dos valores próprios **reais** é $n$.

Em particular:

- se $A$ tem $n$ valores próprios **reais e distintos**, é diagonalizável em $\R$ (vetores próprios associados a valores
  próprios distintos são sempre linearmente independentes);
- toda a matriz **simétrica** real é diagonalizável (ver [diagonalização ortogonal](/al/produto-interno-ortogonalidade#matrizes-ortogonais)).

:::

Para diagonalizar $A$:

1. calcular o polinómio característico e os valores próprios;
2. para cada valor próprio, calcular uma base do espaço próprio $E(\lambda) = N(A - \lambda I)$;
3. se no total tivermos $n$ vetores, construir $P$ com esses vetores **em coluna** e $D$ com os valores
   próprios correspondentes na diagonal, **pela mesma ordem**.

:::details[Exemplo - Matriz diagonalizável com valor próprio repetido]

Consideremos

$$
A = \begin{bmatrix}
2 & 1 & 1 \\
1 & 2 & 1 \\
1 & 1 & 2
\end{bmatrix}
$$

O polinómio característico é $\det(A - \lambda I) = -(\lambda - 4)(\lambda - 1)^2$, pelo que os valores próprios
são $\lambda = 4$, com $m_a = 1$, e $\lambda = 1$, com $m_a = 2$.
(Confirmação: $\op{tr}(A) = 6 = 4 + 1 + 1$ e $\det(A) = 4 = 4 \cdot 1 \cdot 1$.)

- $\lambda = 1$: $A - I = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$ tem característica $1$,
  logo $m_g(1) = 3 - 1 = 2 = m_a(1)$. De $x + y + z = 0$ temos $E(1) = L\{(-1, 1, 0), (-1, 0, 1)\}$.
- $\lambda = 4$: $E(4) = N(A - 4I) = L\{(1, 1, 1)\}$.

Como $m_g = m_a$ para ambos, $A$ é diagonalizável, com

$$
P = \begin{bmatrix}
1 & -1 & -1 \\
1 & 1 & 0 \\
1 & 0 & 1
\end{bmatrix},
\qquad
D = \begin{bmatrix}
4 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix},
\qquad A = P D P^{-1}
$$

:::

:::details[Exemplo - Matriz não diagonalizável]

$$
A = \begin{bmatrix}
3 & 0 & 0 \\
0 & 2 & 1 \\
0 & 0 & 2
\end{bmatrix}
$$

A matriz é triangular, pelo que os valores próprios são $3$ ($m_a = 1$) e $2$ ($m_a = 2$). Contudo,

$$
A - 2I = \begin{bmatrix}
1 & 0 & 0 \\
0 & 0 & 1 \\
0 & 0 & 0
\end{bmatrix}
$$

tem característica $2$, pelo que $m_g(2) = 3 - 2 = 1 < 2 = m_a(2)$. Logo $A$ **não** é diagonalizável.

:::

### Potências de Matrizes

Uma das grandes vantagens da diagonalização é calcular potências facilmente. Se $A = P D P^{-1}$, então

$$
A^k = (P D P^{-1})(P D P^{-1}) \cdots (P D P^{-1}) = P D^k P^{-1}
$$

e $D^k$ obtém-se elevando cada entrada da diagonal a $k$.

:::details[Exemplo]

Para $A = \begin{bmatrix} 5 & -1 \\ 3 & 1 \end{bmatrix}$, vimos que os valores próprios são $2$ e $4$, com vetores próprios
$(1, 3)$ e $(1, 1)$. Então

$$
P = \begin{bmatrix} 1 & 1 \\ 3 & 1 \end{bmatrix}, \quad
D = \begin{bmatrix} 2 & 0 \\ 0 & 4 \end{bmatrix}, \quad
P^{-1} = \begin{bmatrix} -\frac{1}{2} & \frac{1}{2} \\ \frac{3}{2} & -\frac{1}{2} \end{bmatrix}
$$

e

$$
A^k = P \begin{bmatrix} 2^k & 0 \\ 0 & 4^k \end{bmatrix} P^{-1}
= \frac{1}{2} \begin{bmatrix}
-2^k + 3 \cdot 4^k & 2^k - 4^k \\
-3 \cdot 2^k + 3 \cdot 4^k & 3 \cdot 2^k - 4^k
\end{bmatrix}
$$

Para $k = 1$ obtemos, de facto, $A$.

:::

## Valores Próprios Complexos

Uma matriz real pode não ter valores próprios reais: o polinómio característico pode ter raízes complexas.
Nesse caso, trabalhamos em $\C^n$ exatamente da mesma forma.

:::tip[Propriedade]

Se $A$ é real e $\lambda = a + bi$ é valor próprio com vetor próprio $v$, então o conjugado
$\bar{\lambda} = a - bi$ é também valor próprio, com vetor próprio $\bar{v}$.
Basta, por isso, calcular os vetores próprios de um dos valores próprios de cada par.

:::

:::details[Exemplo]

A matriz de rotação de $90°$, $A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, tem polinómio característico
$\lambda^2 + 1$, pelo que os valores próprios são $\pm i$ (nenhuma direção é preservada por uma rotação!).

Para $\lambda = i$: $A - iI = \begin{bmatrix} -i & -1 \\ 1 & -i \end{bmatrix}$; da primeira linha, $-ix - y = 0$,
ou seja $y = -ix$, pelo que $E(i) = L\{(1, -i)\}$. Pela propriedade acima, $E(-i) = L\{(1, i)\}$.

A matriz é diagonalizável em $\C$ (dois valores próprios distintos), mas **não** em $\R$.

:::

## Sistemas de Equações Diferenciais Lineares

Os valores e vetores próprios permitem resolver sistemas de equações diferenciais da forma

$$
x'(t) = A x(t), \qquad x(t) \in \R^n
$$

Se $v$ é vetor próprio de $A$ com valor próprio $\lambda$, então $x(t) = e^{\lambda t} v$ é solução, já que
$x'(t) = \lambda e^{\lambda t} v = e^{\lambda t} A v = A x(t)$.

:::info[Solução Geral]

Se $A$ é diagonalizável em $\R$, com valores próprios (reais) $\lambda_1, \cdots, \lambda_n$ e vetores próprios
(reais e linearmente independentes) $v_1, \cdots, v_n$, a solução geral do sistema é

$$
x(t) = c_1 e^{\lambda_1 t} v_1 + c_2 e^{\lambda_2 t} v_2 + \cdots + c_n e^{\lambda_n t} v_n, \qquad c_1, \cdots, c_n \in \R
$$

De forma equivalente, $x(t) = P e^{Dt} P^{-1} x(0)$, onde $e^{Dt}$ é a matriz diagonal com entradas $e^{\lambda_i t}$.

:::

:::details[Exemplo]

Resolvamos $x' = Ax$ com $A = \begin{bmatrix} 5 & -1 \\ 3 & 1 \end{bmatrix}$ e $x(0) = (2, 4)$.
Pelos valores e vetores próprios calculados acima,

$$
x(t) = c_1 e^{2t} \begin{bmatrix} 1 \\ 3 \end{bmatrix} + c_2 e^{4t} \begin{bmatrix} 1 \\ 1 \end{bmatrix}
$$

Em $t = 0$: $c_1 (1, 3) + c_2 (1, 1) = (2, 4)$, ou seja $c_1 + c_2 = 2$ e $3c_1 + c_2 = 4$, pelo que $c_1 = c_2 = 1$ e

$$
x(t) = \begin{bmatrix} e^{2t} + e^{4t} \\ 3e^{2t} + e^{4t} \end{bmatrix}
$$

:::

Este tema é explorado com mais detalhe (incluindo o caso de valores próprios complexos e de matrizes não
diagonalizáveis) em [CDI-III](/cdi-iii/sistemas-eq-lineares-coef-constantes).
