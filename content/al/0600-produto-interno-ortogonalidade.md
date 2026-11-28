---
title: Produto Interno e Ortogonalidade
description: >-
  Produto interno usual (real e complexo)
  Propriedades do produto interno
  Conceitos associados ao produto interno
  Vetores ortogonais
  Conjuntos Ortogonais
  Ortogonalização de Gram-Schmidt
  Projeção ortogonal
  Distância a um subespaço
  Equações cartesianas de retas e planos
  Matrizes ortogonais
path: /al/produto-interno-ortogonalidade
type: content
---

# Produto Interno e Ortogonalidade

Apesar da introdução a álgebra linear ter sido realizada até agora
através de sistemas lineares, existe uma diversidade enorme de
aplicações geométricas desta área.
Podemos por isso, generalizar muitas noções geométricas a qualquer
espaço linear, não só a $\R^n$ mas a qualquer espaço linear.

```toc

```

## Produto interno usual em $\R^n$

O produto interno usual em $\R^n$ pode ser definido simplesmente por

:::info[Definição]
Sejam $x$, $y$ vetores de $\R^n$, tal que $x=(x_1,x_2,x_3,... , x_n)$
e $y=(y_1,y_2,y_3,..., y_n)$

$$
\langle x,y \rang =x_1y_1 +x_2y_2+...+x_ny_n
$$

ou seja,

$$
\langle x,y \rang = \begin{bmatrix}
   x_1 & x_2 & ... & x_n
\end{bmatrix}\begin{bmatrix}
   y_1 \\
   y_2 \\
   ... \\
   y_n
\end{bmatrix}
= x^Ty
$$

:::

## Produto interno em $\C^n$

O produto interno usual em $\C^n$ é em muito similar ao produto em $\R^n$, mas com algumas diferenças.  
Segue-se a fórmula deste:

:::info[Definição]
Sejam $x$, $y$ vetores de $\C^n$, tal que $x=(x_1,x_2,x_3,... , x_n)$
e $y=(y_1,y_2,y_3,..., y_n)$

$$
\langle x,y \rang =\bar{x}_1y_1 +\bar{x}_2y_2+...+\bar{x}_ny_n
$$

ou seja,

$$
\langle x,y \rang = \begin{bmatrix}
   \bar{x}_1 & \bar{x}_2 & ... & \bar{x}_n
\end{bmatrix} \begin{bmatrix}
   y_1 \\
   y_2 \\
   ... \\
   y_n
\end{bmatrix}
= \bar{x}^Ty
$$

:::

**Nota:** Verifica-se que se a fórmula do produto interno usual for aplicada
aos números reais, que se obtém a fórmula do produto interno usual dos números
reais pois $\bar{x}=x, \forall x \in \R$.

## Propriedades do Produto Interno

Qualquer que seja o produto interno, este seguirá sempre as seguintes propriedades:

:::info[Simetria]
$\langle x,y \rang = \langle y,x \rang$ (em $\R$) ou $\langle x,y \rang =  \overline{\langle y,x \rang}$ (em $\C$)
:::
:::info[Linearidade]
$ \langle x,\alpha y + \beta z \rang = \alpha \langle x,y\rang + \beta \langle x,z\rang$
:::
:::info[Positividade]
$ \langle x,x \rang \geqslant 0 $ e $ \langle x,x \rang = 0 $ apenas quando $ x=0$
:::

A partir destas características fundamentais pode-se definir o conceito de espaço Euclidiano.

:::info[Espaço Euclidiano]
Espaço linear real munido de um produto interno (no caso complexo, diz-se _espaço unitário_)
:::

Num espaço euclidiano definem-se os seguintes conceitos:

:::info[Norma]

$$
\parallel x\parallel = \sqrt{\langle x,x \rang}
$$

:::
:::info[Distância]

$$
\op{dist}(u,v) = \parallel u-v\parallel
$$

:::

### Matriz de Gram

:::info[Matriz de Gram]
Seja $W$ um espaço linear real (resp. complexo) munido de um produto interno
e $B=(v_1,v_2,...,v_n)$ uma base ordenada de $W$.
A matriz $G={[\langle v_i,v_j\rang]}_{(i,j=1,...,n)}$ dos produtos internos
dos vetores da base $B$ é designada por _matriz de Gram_ ou _matriz da métrica_,
relativa a essa mesma base.
A matriz $G$ verifica:

1. $G$ é simétrica (respetivamente Hermitiana);
2. $G$ é definida positiva, isto é, $x^T_BGx_B>0$ para todo $x \not = 0$
   (resp. $x^H_BGx_B>0$, para todo $x \not = 0$, onde $x^H = \bar{x}^T$), ou seja, os valores próprios
   da matriz $G$ têm de ser todos positivos.

Em relação à base $B$, o produto interno em $W$ escreve-se na forma

$$
\langle x,y \rang = x^T_BGy_B \qquad (\text{resp. } \langle x,y \rang = x^H_BGy_B)
$$

onde $x_B$ e $y_B$ são respetivamente, os vetores de coordenadas de $x$ e $y$ na base $B$.
:::

### Desigualdade de Cauchy-Schwarz

Num espaço euclidiano qualquer verifica-se que

$$
\large{\dfrac{| \langle u,v\rang |}{\| u \| \|v \|}} \leqslant 1
$$

Esta desigualdade permite diretamente chegar à noção de ângulo entre vetores (num espaço **real**, onde $\langle u,v\rang \in \R$).

:::info[Ângulo entre vetores]

$$
\large{\dfrac{ \langle u,v\rang }{\| u \| \|v \|}} =\cos \theta, \quad \theta \in [0, \pi]
$$

:::

## Ortogonalidade

Com todas as noções previamente discutidas, torna-se possível discutir ortogonalidade entre dois vetores.

:::info[Definição]

$$
u \perp v \Leftrightarrow \langle u,v\rang=0
$$

:::

Com a definição de ortogonalidade, pode-se concluir que o **Teorema de Pitágoras**
é válido, tal que, se $u \perp v$ então $\|u+v\|^2=\|u\|^2+\|v\|^2$ (e também $\|u-v\|^2=\|u\|^2+\|v\|^2$).

Com a ortogonalidade entre vetores definida sai a definição de conjunto ortogonal.

:::info[Conjunto Ortogonal]
$ S=\{v_1,v_2,...,v_n\}$ é ortogonal se os vetores de $S$ são ortogonais 2 a 2, isto é:

$\langle v_i, v_j \rang= 0$ para $i \not= j$

:::

De forma muito similar,
:::info[Conjunto Ortonormado]
$S=\{v_1,v_2,...,v_n\}$ é ortonormado se os vetores de $S$ são ortogonais 2 a 2
e se a norma de todos os vetores for 1, isto é:

$$
\langle v_i, v_j \rang= \begin{cases}
0 &\text{se } i \not = j \\
1 &\text{se } i = j
\end{cases}
$$

:::

:::info[Proposição]
Um conjunto ortogonal $S=\{v_1,v_2,...,v_n\}$ que não contenha o vetor nulo é linearmente independente.
:::

:::info[Projeção ortogonal]
Num espaço linear $W$ munido de um produto interno, a _projeção ortogonal_ do vetor
$u \isin W$ sobre o vetor não nulo $v \isin W$ é definida por

$$
\op{proj}_v u =\dfrac{ \langle v,u\rang }{\| v \|^2} v
$$

:::

:::info[Desigualdade Triangular]

$$
\|u+v\|\le \|u\|+\|v\|
$$

:::

### Complemento ortogonal

Dois subespaços $U$ e $V$ dizem-se _subespaços complementares_ se qualquer vetor
de $W$ se escreve na forma $w=u+v$ e se a interseção dos subespaços é nula ($U\cap V=\{0\}$), isto é, se $W = U \oplus V$.

Tendo em conta esta definição,

$$
\dim W= \dim U+ \dim V
$$

Pode-se expandir esta noção, criando a noção de **complemento ortogonal**.

:::info[Complemento Ortogonal]
Seja $W$ um espaço linear munido de um produto interno e $S$ um subespaço de $W$
O _complemento ortogonal_ de $S$ é o conjunto de todos os vetores de $W$ que são ortogonais a qualquer vetor de $S$. Designamos o complemento ortogonal do subespaço $S$ por $S^\perp$.
:::

:::info[Proposição]
O complemento ortogonal $S^\perp$ do subespaço $S$ é um subespaço.
:::

:::info[Proposição]
Seja $S$ um subespaço e $S^\perp$ o seu complemento ortogonal. Verifica-se que:

$$
S \cap S^\perp=\{0\}
$$

:::

Tendo em conta que a interseção de um subespaço com o seu complemento ortogonal
é apenas o vetor nulo, e que (em dimensão finita) $\dim S + \dim S^\perp = \dim W$, fica a questão de se
qualquer vetor do espaço pode ser decomposto em vetores dos dois espaços. (Sim, e faz-se da seguinte forma)

:::info[Teorema da decomposição ortogonal]
Seja $W$ um espaço euclidiano e $S$ um subespaço de $W$.
Qualquer vector $x\in W$ escreve-se de forma única como a soma de
um vetor $x_S$ de $S$ com um vetor $x_{S^\perp}$ do complemento ortogonal de $S$.
Isto é, $x=x_S+x_{S^\perp}$ com $x_S \in S$ e $x_{S^\perp} \in S^\perp$.

Define-se a projeção ortogonal de $x$ sobre o subespaço $S$ como $\op{proj}_S x = x_S$, e sobre $S^\perp$
como $\op{proj}_{S^\perp}x=x_{S^\perp}$. Em particular, $\op{proj}_S x + \op{proj}_{S^\perp} x = x$.
:::

:::info[Hiperplano]
Num espaço linear de dimensão $n$, chama-se _hiperplano_ a um subespaço de dimensão $(n-1)$
:::

:::info[Teorema da melhor aproximação]
Sendo $W$ um espaço euclidiano e $S$ um subespaço de $W$ e $x$ um vetor de $W$, então

$$
\| x-\op{proj}_Sx\|\le \|x-u\|
$$

para qualquer $u \in S$
:::

:::info[Distância a um subespaço]
Seja $W$ um espaço euclidiano, $S$ um subespaço de $W$ e $x$ um vetor de $W$. A distância de $x$ a $S$ é:

$$
dist(x,S)= \|\op{proj}_{S^\perp}x\|
$$

:::

:::info[Ortogonalidade dos subespaços fundamentais de uma Matriz]

Para uma matriz real $A$ (com o produto interno usual de $\R^n$):

$$
(EL(A))^\perp=N(A) \quad \text{e} \quad (EC(A))^\perp=N(A^T)
$$

:::

### Ortogonalização de Gram-Schmidt

Expressar vetores numa base ortonormada é relativamente simples,
mas fica a questão de como obter uma tal base, a partir de um
conjunto já existente de vetores.
Para tal pode-se usar o método de ortogonalização de Gram Schmidt.

:::info[Ortogonalização de Gram Schmidt]
Seja $V=\{v_1,v_2,...,v_k\}$, com $k>1$, um conjunto linearmente independente
de um espaço euclidiano.
O conjunto $U=\{u_1,u_2,...,u_k\}$ formado pelos vetores

$$
\begin{aligned}
u_1 &= v_1 \\
u_2 &= v_2-\frac{\langle u_1,v_2\rang}{\|u_1\|^2} u_1 \\
    &= \dots \\
u_k &= v_k-\op{proj}_{u_1}v_k-\op{proj}_{u_2}v_k-\dots-\op{proj}_{u_{k-1}}v_k
\end{aligned}
$$

é ortogonal.

Os conjuntos $U$ e $V$ geram o mesmo espaço.
:::

Para obter uma base **ortonormada**, basta no fim dividir cada vetor pela sua norma: $\dfrac{u_i}{\|u_i\|}$.
Durante o processo, podemos também multiplicar qualquer $u_i$ por um escalar não nulo (para nos livrarmos
de frações) sem estragar a ortogonalidade.

:::details[Exemplo]

Consideremos $S = L\{v_1, v_2\}$, com $v_1 = (1, 1, 0)$ e $v_2 = (0, 1, 1)$.

$$
\begin{aligned}
u_1 &= v_1 = (1, 1, 0) \\
u_2 &= v_2 - \frac{\langle u_1, v_2 \rang}{\|u_1\|^2} u_1 = (0, 1, 1) - \frac{1}{2}(1, 1, 0) = \left(-\frac{1}{2}, \frac{1}{2}, 1\right)
\end{aligned}
$$

Multiplicando $u_2$ por $2$, obtemos a base ortogonal $\{(1, 1, 0), (-1, 1, 2)\}$ de $S$
(confirmação: $\langle (1, 1, 0), (-1, 1, 2) \rang = -1 + 1 + 0 = 0$), e a base ortonormada

$$
\left\{\frac{1}{\sqrt{2}}(1, 1, 0), \frac{1}{\sqrt{6}}(-1, 1, 2)\right\}
$$

:::

## Cálculo de Projeções e Distâncias

:::info[Projeção sobre um subespaço]

Se $\{u_1, \cdots, u_k\}$ é uma base **ortogonal** de $S$, então

$$
\op{proj}_S x = \frac{\langle u_1, x \rang}{\|u_1\|^2} u_1 + \cdots + \frac{\langle u_k, x \rang}{\|u_k\|^2} u_k
$$

(se a base for ortonormada, os denominadores são todos $1$). Atenção: esta fórmula **só** funciona com bases
ortogonais; caso contrário, temos de aplicar primeiro Gram-Schmidt.

:::

Muitas vezes é mais rápido trabalhar com o complemento ortogonal: se $S^\perp$ tiver dimensão menor do que $S$
(por exemplo, se $S$ for um plano de $\R^3$ e $S^\perp$ uma reta), calculamos $\op{proj}_{S^\perp} x$ e usamos

$$
\op{proj}_S x = x - \op{proj}_{S^\perp} x, \qquad
\op{dist}(x, S) = \|x - \op{proj}_S x\| = \|\op{proj}_{S^\perp} x\|
$$

Para **calcular o complemento ortogonal** em $\R^n$ (com o produto interno usual), usamos o resultado
$(EL(A))^\perp = N(A)$: se $S = L\{v_1, \cdots, v_k\}$, então $S^\perp = N(A)$, onde $A$ é a matriz que tem
$v_1, \cdots, v_k$ como **linhas**. Reciprocamente, se $S$ é dado por equações homogéneas, os vetores dos coeficientes
dessas equações geram $S^\perp$.

:::details[Exemplo]

Seja $S = L\{(1, 1, 0), (0, 1, 1)\}$ e $x = (1, 2, 3)$.

**Complemento ortogonal:**

$$
S^\perp = N\left(\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{bmatrix}\right) = L\{(1, -1, 1)\}
$$

pelo que $S = \{(x, y, z) \in \R^3 : x - y + z = 0\}$.

**Projeções:** como $S^\perp$ é gerado por um só vetor, $w = (1, -1, 1)$,

$$
\op{proj}_{S^\perp} x = \frac{\langle w, x \rang}{\|w\|^2} w = \frac{1 - 2 + 3}{3} (1, -1, 1) = \left(\frac{2}{3}, -\frac{2}{3}, \frac{2}{3}\right)
$$

$$
\op{proj}_S x = x - \op{proj}_{S^\perp} x = \left(\frac{1}{3}, \frac{8}{3}, \frac{7}{3}\right)
$$

**Distância de $x$ a $S$:**

$$
\op{dist}(x, S) = \|\op{proj}_{S^\perp} x\| = \frac{2}{3}\sqrt{3} = \frac{2}{\sqrt{3}}
$$

Poderíamos ter obtido $\op{proj}_S x$ diretamente com a base ortogonal $\{(1, 1, 0), (-1, 1, 2)\}$ calculada no exemplo de Gram-Schmidt:
$\frac{3}{2}(1, 1, 0) + \frac{7}{6}(-1, 1, 2) = \left(\frac{1}{3}, \frac{8}{3}, \frac{7}{3}\right)$.

:::

## Equações Cartesianas de Retas e Planos

As retas e os planos que não passam pela origem **não** são subespaços (não contêm o vetor nulo), mas sim
_subespaços afins_ (translações de subespaços): escrevem-se como $p + S$,
onde $p$ é um ponto e $S$ um subespaço (das direções). O complemento ortogonal dá-nos as suas equações:

:::info[Equações Cartesianas]

Seja $\mathcal{P} = p + S$, com $S$ um subespaço de $\R^n$. Se $\{w_1, \cdots, w_k\}$ é uma base de $S^\perp$, então

$$
x \in \mathcal{P} \iff \langle x - p, w_i \rang = 0, \quad i = 1, \cdots, k
$$

O número de equações é $k = \dim S^\perp = n - \dim S$:

- um **plano** de $\R^3$ ($\dim S = 2$) tem uma equação, $\langle n, x - p \rang = 0$, onde $n$ é um vetor normal ao plano;
- uma **reta** de $\R^3$ ($\dim S = 1$) tem duas equações;
- um **hiperplano** de $\R^n$ tem uma equação.

:::

:::details[Exemplos]

**Plano** que passa em $p = (1, 0, 2)$ e tem a direção de $S = L\{(1, 1, 0), (0, 1, 1)\}$:
já vimos que $S^\perp = L\{(1, -1, 1)\}$, pelo que

$$
\langle (x - 1, y, z - 2), (1, -1, 1) \rang = 0 \iff x - y + z = 3
$$

**Reta** que passa em $p = (1, 2, 3)$ com a direção de $d = (1, 1, 0)$: temos
$\{d\}^\perp = \{(x, y, z) : x + y = 0\} = L\{(1, -1, 0), (0, 0, 1)\}$, pelo que

$$
\begin{cases}
(x - 1) - (y - 2) = 0 \\
z - 3 = 0
\end{cases}
\iff
\begin{cases}
x - y = -1 \\
z = 3
\end{cases}
$$

Confirmação: os pontos da reta são $(1 + t, 2 + t, 3)$, e de facto $(1 + t) - (2 + t) = -1$.

:::

## Matrizes Ortogonais

:::info[Definição]

Uma matriz real $Q$, $n \times n$, diz-se [**ortogonal**](color:orange) se $Q^T Q = I$, isto é, $Q^{-1} = Q^T$.
Equivalentemente, as colunas (e as linhas) de $Q$ formam uma base **ortonormada** de $\R^n$.

:::

:::info[Propriedades]

Se $Q$ é ortogonal, então:

- $Q$ **preserva o produto interno**: $\langle Qx, Qy \rang = \langle x, y \rang$, para quaisquer $x, y \in \R^n$;
- consequentemente, preserva normas ($\|Qx\| = \|x\|$), distâncias e ângulos;
- $\det(Q) = \pm 1$, já que $\det(Q)^2 = \det(Q^T)\det(Q) = \det(I) = 1$;
- os valores próprios (reais ou complexos) de $Q$ têm módulo $1$;
- o produto de matrizes ortogonais e a inversa de uma matriz ortogonal são também ortogonais.

:::

A preservação do produto interno demonstra-se numa linha:

$$
\langle Qx, Qy \rang = (Qx)^T (Qy) = x^T Q^T Q y = x^T I y = x^T y = \langle x, y \rang
$$

São exemplos as matrizes de rotação e de reflexão:

$$
\begin{bmatrix}
\cos \theta & -\sin \theta \\
\sin \theta & \cos \theta
\end{bmatrix}_{\det = 1},
\qquad
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}_{\det = -1}
$$

:::tip[Diagonalização Ortogonal]

Toda a matriz **simétrica** real $A$ é diagonalizável por uma matriz ortogonal:

$$
A = Q D Q^T
$$

Os valores próprios são todos reais e os vetores próprios de valores próprios distintos são automaticamente
ortogonais. Para obter $Q$, basta aplicar Gram-Schmidt **dentro de cada espaço próprio** e normalizar todos os vetores.

:::
