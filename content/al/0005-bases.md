---
title: Bases de um Espaço Vetorial
description: >-
  Base de um espaço vetorial.
  Coordenadas de um vetor numa base.
  Dimensão de um espaço vetorial.
  Bases de polinómios e de matrizes.
  Unicidade das coordenadas.
path: /al/bases
type: content
---

# Bases de um Espaço Vetorial

```toc

```

Podemos generalizar o referido no final da última página para espaços vetoriais, definindo o seguinte:

:::info[Definição]

Considerando um espaço vetorial $V$ sobre $\mathbb{K}$, um conjunto $\mathcal{B} = \{v_1, v_2, \cdots, v_n\} \subset V$
diz-se uma [**base**](color:orange) de $V$ se e só se $\mathcal{B}$ é linearmente independente e
gerador de $V$: $L(\mathcal{B}) = V$, portanto.

Os conjuntos geradores mais simples de espaços como $\mathbb{R}^m$ e $\mathbb{M}_{m \times n}(\mathbb{R})$
são, claro, as respetivas [**bases canónicas**](color:blue): no caso de $\mathbb{R}^m$, por
exemplo, temos $\mathcal{B} = \{e_1, e_2, \cdots, e_m\}$, onde $e_i$ é o vetor unitário
na direção $i$.

:::

## Coordenadas de um Vetor numa Base

Considerando um espaço vetorial $V$ sobre $\mathbb{K}$ e uma base $\mathcal{B} = \{v_1, v_2, \cdots, v_n\}$
de $V$ (ordenada), existirá um conjunto de escalares $\{c_1, c_2, \cdots, c_n\} \subset \mathbb{K}$
onde, $\forall u \in V$, existe necessariamente um vetor $v' \in \mathbb{K}^n$ (**único**) em que:

$$
v' = (c_1, c_2, \cdots, c_n), \quad u = c_1 v_1 + c_2 v_2 + \cdots + c_n v_n = \sum_{i=1}^n v'_i v_i
$$

No fundo, significa que podemos representar qualquer vetor $u \in V$ como uma combinação linear
de vetores da base $\mathcal{B}$ - fisicamente, estamos a transformar a representação de um vetor
em coordenadas cartesianas para outro sistema de coordenadas, neste caso, o sistema de coordenadas
definido pelos vetores da base $\mathcal{B}$.

Dizemos que estes escalares, correspondentes a $v'$, correspondem às [**coordenadas**](color:blue) de $u$ na base $\mathcal{B}$,
representando a posição de $u$ no espaço vetorial $V$. Podemos representar esta informação
da seguinte forma:

$$
(u)_{\mathcal{B}} = (c_1, c_2, \cdots, c_n) \in \mathbb{K}^n
$$

Note-se que a correspondência $u \mapsto (u)_{\mathcal{B}}$, $V \mapsto \mathbb{K}^n$,
é uma transformação que preserva a adição e a multiplicação por escalares:

$$
(u + v)_{\mathcal{B}} = (u)_{\mathcal{B}} + (v)_{\mathcal{B}} \quad \forall u, v \in V \\
(\lambda u)_{\mathcal{B}} = \lambda (u)_{\mathcal{B}} \quad \forall u \in V, \lambda \in \mathbb{K}
$$

:::details[Demonstração - Unicidade das coordenadas]

É frequente pedirem para demonstrar que as coordenadas de um vetor numa base são únicas.
Suponhamos que $u \in V$ se escreve de duas formas como combinação linear dos vetores da base $\mathcal{B}$:

$$
u = c_1 v_1 + \cdots + c_n v_n = d_1 v_1 + \cdots + d_n v_n
$$

Subtraindo as duas expressões, obtemos

$$
(c_1 - d_1) v_1 + \cdots + (c_n - d_n) v_n = \overset{\rightarrow}{0}
$$

Como $\mathcal{B}$ é linearmente independente, a única combinação linear de $v_1, \cdots, v_n$ que dá o vetor
nulo é a trivial, pelo que $c_i - d_i = 0$, isto é, $c_i = d_i$ para todo o $i$.
As coordenadas são, portanto, únicas. Note-se que a existência vem de $\mathcal{B}$ ser geradora e a
unicidade de ser linearmente independente.

:::

:::details[Exemplo - Coordenadas de um polinómio]

Consideremos a base $\mathcal{B} = \{1, 1 + t, 1 + t + t^2\}$ de $\mathbb{P}_2$ e o polinómio $p(t) = 2 + 3t + t^2$.
Queremos $a, b, c$ tais que

$$
p(t) = a \cdot 1 + b (1 + t) + c (1 + t + t^2) = (a + b + c) + (b + c) t + c t^2
$$

Igualando os coeficientes de cada potência de $t$:

$$
\begin{cases}
a + b + c = 2 \\
b + c = 3 \\
c = 1
\end{cases}
\iff
\begin{cases}
a = -1 \\
b = 2 \\
c = 1
\end{cases}
$$

Logo $(p)_{\mathcal{B}} = (-1, 2, 1)$.

:::

## Dimensão de um Espaço Vetorial

:::info[Teorema e Definição]

Se um espaço vetorial $V$ tem uma base com $n$ vetores, então **todas** as bases de $V$ têm $n$ vetores.
A esse número chamamos [**dimensão**](color:orange) de $V$, $\dim V$. Por convenção, $\dim \{\overset{\rightarrow}{0}\} = 0$.

:::

As bases canónicas (e as dimensões) dos espaços mais habituais são:

| Espaço                        | Base canónica                                                                                                                                                                                           | Dimensão |
| :---------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------: |
| $\R^n$                        | $\{e_1, e_2, \cdots, e_n\}$                                                                                                                                                                             |   $n$    |
| $\mathbb{P}_n$                | $\{1, t, t^2, \cdots, t^n\}$                                                                                                                                                                            | $n + 1$  |
| $\mathbb{M}_{2 \times 2}(\R)$ | $\left\{\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}\right\}$ |   $4$    |
| $\mathbb{M}_{m \times n}(\R)$ | matrizes com um $1$ numa posição e $0$ nas restantes                                                                                                                                                    |   $mn$   |

Atenção: $\dim \mathbb{P}_n = n + 1$, e não $n$ (é preciso contar o termo constante).

:::tip[Propriedades]

Seja $V$ um espaço vetorial com $\dim V = n$:

- qualquer conjunto com mais de $n$ vetores é linearmente dependente;
- qualquer conjunto com menos de $n$ vetores não gera $V$;
- um conjunto com **exatamente** $n$ vetores é base se e só se é linearmente independente,
  se e só se gera $V$ (basta verificar uma das condições);
- se $W$ é subespaço de $V$, então $\dim W \leq \dim V$, com igualdade se e só se $W = V$.

:::

Para trabalhar em $\mathbb{P}_n$ ou em $\mathbb{M}_{m \times n}(\R)$, o truque é passar para **coordenadas
na base canónica**: um conjunto de polinómios (ou matrizes) é linearmente independente / gerador / base se e
só se o conjunto dos respetivos vetores de coordenadas o for em $\R^{n+1}$ (ou $\R^{mn}$).
Por exemplo, $\{1, 1 + t, 1 + t + t^2\}$ é base de $\mathbb{P}_2$ porque

$$
\det \begin{bmatrix}
1 & 1 & 1 \\
0 & 1 & 1 \\
0 & 0 & 1
\end{bmatrix} = 1 \neq 0
$$

(as colunas são as coordenadas de cada polinómio na base canónica $\{1, t, t^2\}$).

### Extrair uma base de um conjunto gerador

Dado um conjunto gerador $\{v_1, \cdots, v_k\}$ de um subespaço $W$ de $\R^m$, podemos obter uma base de $W$
da seguinte forma:

1. construir a matriz $A = \begin{bmatrix} v_1 & \cdots & v_k \end{bmatrix}$, com os vetores dispostos em colunas;
2. colocá-la em escada de linhas;
3. os vetores **originais** $v_i$ correspondentes às colunas com pivô formam uma base de $W$.

A dimensão de $W$ é, portanto, o número de pivôs, isto é, $\car(A)$.
Mais detalhes sobre este processo encontram-se na página sobre o [espaço das colunas](/al/nucleo-caracteristica-matriz).
