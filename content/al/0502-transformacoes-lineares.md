---
title: Transformações Lineares
description: >-
  Definição de transformação linear.
  Expressão analítica a partir das imagens de uma base.
  Matriz de uma transformação linear.
  Composição e inversa.
  Núcleo e imagem.
  Teorema das dimensões.
  Injetividade, sobrejetividade e bijetividade.
path: /al/transformacoes-lineares
type: content
---

# Transformações Lineares

```toc

```

## Definição

:::info[Transformação Linear]

Sejam $V$ e $W$ espaços vetoriais sobre $\mathbb{K}$. Uma aplicação $T: V \to W$ diz-se uma
[**transformação linear**](color:orange) se, para quaisquer $u, v \in V$ e $\alpha \in \mathbb{K}$:

- $T(u + v) = T(u) + T(v)$;
- $T(\alpha u) = \alpha T(u)$.

De forma equivalente, basta verificar que $T(\alpha u + \beta v) = \alpha T(u) + \beta T(v)$.

:::

Uma consequência imediata (e muito útil para excluir candidatos) é que
[**toda a transformação linear verifica $T(\overset{\rightarrow}{0}) = \overset{\rightarrow}{0}$**](color:red),
já que $T(\overset{\rightarrow}{0}) = T(0 \cdot \overset{\rightarrow}{0}) = 0 \cdot T(\overset{\rightarrow}{0}) = \overset{\rightarrow}{0}$.
Atenção que o recíproco não é verdade: $T(0) = 0$ não chega para garantir linearidade.

:::details[Exemplos]

- $T: \R^2 \to \R^2$, $T(x, y) = (x + y, 2x)$ é linear: dados $u = (x_1, y_1)$, $v = (x_2, y_2)$ e $\alpha \in \R$,

  $$
  \begin{aligned}
  T(u + v) &= (x_1 + x_2 + y_1 + y_2, 2x_1 + 2x_2) = (x_1 + y_1, 2x_1) + (x_2 + y_2, 2x_2) = T(u) + T(v) \\
  T(\alpha u) &= (\alpha x_1 + \alpha y_1, 2 \alpha x_1) = \alpha (x_1 + y_1, 2 x_1) = \alpha T(u)
  \end{aligned}
  $$

- $T(x, y) = (x + 1, y)$ **não** é linear, já que $T(0, 0) = (1, 0) \neq (0, 0)$.
- $T(x, y) = (xy, x)$ **não** é linear: $T(0, 0) = (0, 0)$, mas $T(2 \cdot (1, 1)) = (4, 2) \neq 2 T(1, 1) = (2, 2)$.
- $T: \mathbb{P}_2 \to \mathbb{P}_1$, $T(p) = p'$ (a derivada) é linear, já que $(p + q)' = p' + q'$ e $(\alpha p)' = \alpha p'$.
- $T: \mathbb{M}_{n \times n}(\R) \to \mathbb{M}_{n \times n}(\R)$, $T(A) = A^T$ é linear;
  já $T: \mathbb{M}_{n \times n}(\R) \to \R$, $T(A) = \det(A)$ **não** é, para $n \geq 2$
  ($\det(2I) = 2^n \neq 2 = 2 \det(I)$).
- Para qualquer matriz $A$, $m \times n$, $T(x) = Ax$ é uma transformação linear $\R^n \to \R^m$.

:::

Em $\R^n$, a regra prática é: $T$ é linear se e só se **cada coordenada de $T(x)$ é uma combinação linear
das coordenadas de $x$** (sem termos constantes, produtos, potências, módulos, senos...).

Mais ainda, [**a composição de transformações lineares é linear**](color:green): se $T: U \to V$ e $S: V \to W$
são lineares, $S \circ T$ também o é, já que

$$
(S \circ T)(\alpha u + \beta v) = S(\alpha T(u) + \beta T(v)) = \alpha S(T(u)) + \beta S(T(v))
$$

## Expressão Analítica a partir das Imagens de uma Base

Uma transformação linear fica [**completamente determinada pelas imagens dos vetores de uma base**](color:orange):
se $\mathcal{B} = \{v_1, \cdots, v_n\}$ é base de $V$ e $u = c_1 v_1 + \cdots + c_n v_n$, então, por linearidade,

$$
T(u) = c_1 T(v_1) + \cdots + c_n T(v_n)
$$

Assim, para obter a expressão de $T$, escrevemos um vetor genérico como combinação linear dos vetores
da base (isto é, calculamos as suas [coordenadas](/al/bases#coordenadas-de-um-vetor-numa-base)) e aplicamos a linearidade.

:::details[Exemplo]

Seja $T: \R^2 \to \R^3$ a transformação linear tal que $T(1, 1) = (1, 0, 2)$ e $T(1, -1) = (3, 2, 0)$.

Escrevemos $(x, y) = a(1, 1) + b(1, -1)$, ou seja $a + b = x$ e $a - b = y$, pelo que
$a = \frac{x + y}{2}$ e $b = \frac{x - y}{2}$. Então

$$
\begin{aligned}
T(x, y) &= \frac{x + y}{2} T(1, 1) + \frac{x - y}{2} T(1, -1) \\
&= \frac{x + y}{2} (1, 0, 2) + \frac{x - y}{2} (3, 2, 0) \\
&= (2x - y, x - y, x + y)
\end{aligned}
$$

Podemos (e devemos!) confirmar: $T(1, 1) = (1, 0, 2)$ e $T(1, -1) = (3, 2, 0)$.

:::

## Matriz de uma Transformação Linear

:::info[Definição]

Sejam $T: V \to W$ linear, $\mathcal{B}_1 = \{v_1, \cdots, v_n\}$ uma base de $V$ e $\mathcal{B}_2$ uma base de $W$.
A [**matriz de $T$ em relação às bases $\mathcal{B}_1$ e $\mathcal{B}_2$**](color:orange), $M(T; \mathcal{B}_1, \mathcal{B}_2)$,
é a matriz cuja coluna $j$ contém as **coordenadas de $T(v_j)$ na base $\mathcal{B}_2$**:

$$
M(T; \mathcal{B}_1, \mathcal{B}_2) = \begin{bmatrix}
(T(v_1))_{\mathcal{B}_2} & (T(v_2))_{\mathcal{B}_2} & \cdots & (T(v_n))_{\mathcal{B}_2}
\end{bmatrix}
$$

Esta matriz verifica, para todo o $u \in V$,

$$
(T(u))_{\mathcal{B}_2} = M(T; \mathcal{B}_1, \mathcal{B}_2) \, (u)_{\mathcal{B}_1}
$$

:::

Note-se que, se $\dim V = n$ e $\dim W = m$, a matriz é $m \times n$. Quando $V = W$ e usamos a mesma base,
escrevemos apenas $M(T; \mathcal{B})$. Nas bases canónicas de $\R^n$ e $\R^m$, a matriz obtém-se lendo os
coeficientes da expressão de $T$: no exemplo acima, $T(x, y) = (2x - y, x - y, x + y)$ tem matriz

$$
\begin{bmatrix}
2 & -1 \\
1 & -1 \\
1 & 1
\end{bmatrix}
$$

:::details[Exemplo - Polinómios]

Seja $T: \mathbb{P}_2 \to \mathbb{P}_1$, $T(p) = p'$, e consideremos as bases canónicas
$\mathcal{B}_1 = \{1, t, t^2\}$ e $\mathcal{B}_2 = \{1, t\}$. Temos

$$
T(1) = 0 = 0 \cdot 1 + 0 \cdot t, \quad T(t) = 1 = 1 \cdot 1 + 0 \cdot t, \quad T(t^2) = 2t = 0 \cdot 1 + 2 \cdot t
$$

pelo que

$$
M(T; \mathcal{B}_1, \mathcal{B}_2) = \begin{bmatrix}
0 & 1 & 0 \\
0 & 0 & 2
\end{bmatrix}
$$

Por exemplo, para $p(t) = 3 + 5t + t^2$, $(p)_{\mathcal{B}_1} = (3, 5, 1)$ e

$$
\begin{bmatrix}
0 & 1 & 0 \\
0 & 0 & 2
\end{bmatrix}
\begin{bmatrix} 3 \\ 5 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 2 \end{bmatrix}
$$

ou seja, $T(p) = 5 + 2t$, que é de facto $p'(t)$.

:::

### Mudança de Base

Usando as [matrizes de mudança de coordenadas](/al/matriz-mudanca-de-coordenadas), podemos passar a matriz de $T$
de umas bases para outras. Se $T: V \to V$ tem matriz $A = M(T; \mathcal{B})$ e $S = S_{\mathcal{B}' \to \mathcal{B}}$, então

$$
M(T; \mathcal{B}') = S^{-1} A S = S_{\mathcal{B} \to \mathcal{B}'} \, M(T; \mathcal{B}) \, S_{\mathcal{B}' \to \mathcal{B}}
$$

Lendo da direita para a esquerda: passamos as coordenadas de $\mathcal{B}'$ para $\mathcal{B}$, aplicamos $T$ e voltamos a $\mathcal{B}'$.
No caso geral, $T: V \to W$,

$$
M(T; \mathcal{B}_1', \mathcal{B}_2') = S_{\mathcal{B}_2 \to \mathcal{B}_2'} \, M(T; \mathcal{B}_1, \mathcal{B}_2) \, S_{\mathcal{B}_1' \to \mathcal{B}_1}
$$

:::details[Exemplo]

Seja $T: \R^2 \to \R^2$, $T(x, y) = (y, x)$ (reflexão em torno da reta $y = x$), com matriz canónica
$A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, e a base $\mathcal{B} = \{(1, 1), (1, -1)\}$.

**Diretamente:** $T(1, 1) = (1, 1) = 1 \cdot (1, 1) + 0 \cdot (1, -1)$ e $T(1, -1) = (-1, 1) = 0 \cdot (1, 1) - 1 \cdot (1, -1)$, pelo que

$$
M(T; \mathcal{B}) = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}
$$

**Pela fórmula:** $S = S_{\mathcal{B} \to \text{can}} = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ (os vetores de $\mathcal{B}$ em coluna), e

$$
S^{-1} A S =
\begin{bmatrix} \frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & -\frac{1}{2} \end{bmatrix}
\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}
\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}
= \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}
$$

Numa base bem escolhida a matriz ficou diagonal: é precisamente essa a ideia da
[diagonalização](/al/valores-vetores-proprios#diagonalização).

:::

### Composição e Inversa

Com bases fixas, as operações sobre transformações correspondem a operações sobre matrizes:

- $M(S \circ T) = M(S) \, M(T)$ (atenção à ordem: primeiro aplica-se $T$);
- $T$ é invertível se e só se $M(T)$ é invertível, e nesse caso $M(T^{-1}) = M(T)^{-1}$;
- $M(T + S) = M(T) + M(S)$ e $M(\alpha T) = \alpha M(T)$.

Para escrever $T^{-1}$ explicitamente basta inverter a matriz canónica: por exemplo, se $T(x, y) = (x + y, x + 2y)$,
a matriz é $\begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$, com inversa $\begin{bmatrix} 2 & -1 \\ -1 & 1 \end{bmatrix}$,
pelo que $T^{-1}(x, y) = (2x - y, -x + y)$.

## Núcleo e Imagem

:::info[Definição]

Seja $T: V \to W$ linear.

- O [**núcleo**](color:orange) de $T$ é $N(T) = \{u \in V : T(u) = \overset{\rightarrow}{0}\}$, um subespaço de $V$;
- A [**imagem**](color:green) (ou contradomínio) de $T$ é $I(T) = \{T(u) : u \in V\}$, um subespaço de $W$.

Se $T(x) = Ax$, então $N(T) = N(A)$ e $I(T) = EC(A)$, pelo que podemos usar tudo o que vimos sobre os
[espaços associados a uma matriz](/al/nucleo-caracteristica-matriz).
Em espaços quaisquer, trabalhamos com $A = M(T; \mathcal{B}_1, \mathcal{B}_2)$ e convertemos os vetores de coordenadas
obtidos de volta para $V$ e $W$.

:::

Se $\{v_1, \cdots, v_n\}$ é base de $V$, então $I(T) = L\{T(v_1), \cdots, T(v_n)\}$.

:::info[Teorema das Dimensões]

Se $T: V \to W$ é linear e $\dim V = n$, então

$$
\dim N(T) + \dim I(T) = \dim V
$$

É a versão para transformações de $\car(A) + \op{nul}(A) = n$, com $\dim I(T) = \car(A)$.

:::

:::details[Exemplo]

Seja $T: \R^3 \to \R^2$, $T(x, y, z) = (x + y, y + z)$, com matriz $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{bmatrix}$.

A matriz já está em escada de linhas, com pivôs nas colunas $1$ e $2$, pelo que $\car(A) = 2$.

- $N(T)$: de $x + y = 0$ e $y + z = 0$ temos $x = -y$ e $z = -y$, logo $N(T) = L\{(1, -1, 1)\}$ e $\dim N(T) = 1$;
- $I(T) = EC(A) = L\{(1, 0), (1, 1)\} = \R^2$, com $\dim I(T) = 2$.

De facto, $1 + 2 = 3 = \dim \R^3$.

---

Para $T: \mathbb{P}_2 \to \mathbb{P}_1$, $T(p) = p'$: o núcleo são os polinómios de derivada nula, ou seja, as constantes,
$N(T) = L\{1\}$; e $I(T) = \mathbb{P}_1$ (qualquer polinómio de grau $\leq 1$ é derivada de algum de grau $\leq 2$).
Confirma-se que $1 + 2 = 3 = \dim \mathbb{P}_2$.

:::

## Injetividade, Sobrejetividade e Bijetividade

:::info[Proposição]

Seja $T: V \to W$ linear, com matriz $A$ (de tamanho $m \times n$, com $n = \dim V$ e $m = \dim W$).

- $T$ é [**injetiva**](color:orange) $\iff N(T) = \{\overset{\rightarrow}{0}\}$ $\iff \dim I(T) = \dim V$ $\iff \car(A) = n$;
- $T$ é [**sobrejetiva**](color:green) $\iff I(T) = W$ $\iff \dim I(T) = \dim W$ $\iff \car(A) = m$;
- $T$ é [**bijetiva**](color:blue) (um _isomorfismo_) se for injetiva e sobrejetiva; nesse caso, $T^{-1}$ é também linear.

:::

A primeira equivalência demonstra-se facilmente: se $T(u) = T(v)$, então $T(u - v) = \overset{\rightarrow}{0}$,
pelo que $u - v \in N(T)$; se o núcleo for trivial, $u = v$.

Do teorema das dimensões resultam algumas consequências úteis:

- se $\dim V > \dim W$, $T$ **nunca** é injetiva;
- se $\dim V < \dim W$, $T$ **nunca** é sobrejetiva;
- se $\dim V = \dim W$, então $T$ é injetiva $\iff$ $T$ é sobrejetiva $\iff$ $T$ é bijetiva $\iff$ $A$ é invertível
  ($\det A \neq 0$).

No exemplo $T(x, y) = (2x - y, x - y, x + y)$ acima, a matriz $3 \times 2$ tem característica $2$:
$T$ é injetiva ($N(T) = \{0\}$), mas não sobrejetiva ($I(T)$ é um plano de $\R^3$).
Já $T(x, y, z) = (x + y, y + z)$ é sobrejetiva, mas não injetiva.
