---
title: Matrizes Simétricas e SVD
description: >-
  Matrizes simétricas. Decomposição espectral. Decomposição em valores singulares.
path: /al/matrizes-simetricas-svd
type: content
---

# Matrizes simétricas e SVD

```toc

```

## Matrizes simétricas

**Definição:** uma matriz $A$ $n \times n$ é simétrica se $A = A^T$.

$$
\begin{bmatrix} 142 & -22 \\
-22 & 4 \end{bmatrix}, \quad \begin{bmatrix} 1&4&5 \\
4&2&6 \\
5&6&3 \end{bmatrix}, \quad \begin{bmatrix} 1&0&0 \\
0&2&0 \\
0&0&3 \end{bmatrix} \qquad \text{são simétricas}
$$

$$
\begin{bmatrix} 1&0&0 \\
4&2&0 \\
6&5&3 \end{bmatrix} \qquad \text{não é simétrica}
$$

**Propriedades (matrizes reais simétricas):**

- Todos os valores próprios são reais.
- São sempre diagonalizáveis.
- Vetores próprios de valores próprios diferentes são ortogonais (produto interno nulo).
- Existe uma base ortogonal (ou ortonormada) formada por vetores próprios.
- Existe $P$ ortogonal ($P^{-1} = P^T$) e $D$ diagonal tais que:

$$
A = PDP^T \iff P^TAP = D
$$

### Exemplo

$$
A = \begin{bmatrix} 6&-2&-1 \\
-2&6&-1 \\
-1&-1&5 \end{bmatrix}
$$

$$
\det(A - \lambda I) = (8-\lambda)(6-\lambda)(3-\lambda)
$$

Os valores próprios são $8$, $6$ e $3$, todos com multiplicidade algébrica $1$. Os vetores próprios são:

$$
\mathbf{v}_1 = \begin{bmatrix} -1\\
1\\
0 \end{bmatrix} (\lambda = 8), \quad \mathbf{v}_2 = \begin{bmatrix} -1\\
-1\\
2 \end{bmatrix} (\lambda = 6), \quad \mathbf{v}_3 = \begin{bmatrix} 1\\
1\\
1 \end{bmatrix} (\lambda = 3)
$$

Ao normalizar os vetores próprios, obtemos a matriz ortogonal:

$$
P = \begin{bmatrix} -1/\sqrt{2} & -1/\sqrt{6} & 1/\sqrt{3} \\
1/\sqrt{2} & -1/\sqrt{6} & 1/\sqrt{3} \\
0 & 2/\sqrt{6} & 1/\sqrt{3} \end{bmatrix}, \qquad P^TAP = \begin{bmatrix} 8&0&0 \\
0&6&0 \\
0&0&3 \end{bmatrix} = D
$$

## Decomposição espectral

Com $\mathbf{v}_1, \dots, \mathbf{v}_n$ vetores próprios **ortonormados**:

$$
A = PDP^T = \begin{bmatrix} \mathbf{v}_1 & \cdots & \mathbf{v}_n \end{bmatrix} \begin{bmatrix} \lambda_1 & & 0 \\
& \ddots & \\
0 & & \lambda_n \end{bmatrix} \begin{bmatrix} \mathbf{v}_1^T \\
\vdots \\
\mathbf{v}_n^T \end{bmatrix}
$$

$$
\boxed{A = \lambda_1 \mathbf{v}_1\mathbf{v}_1^T + \lambda_2 \mathbf{v}_2\mathbf{v}_2^T + \cdots + \lambda_n \mathbf{v}_n\mathbf{v}_n^T}
$$

Cada $\mathbf{v}_i\mathbf{v}_i^T$ é uma matriz de projeção sobre a reta gerada por $\mathbf{v}_i$, contida no espaço próprio de $\lambda_i$.

## Decomposição em valores singulares (SVD)

Seja $A$ $m \times n$. Queremos estudar a transformação linear $\mathbf{x} \mapsto A\mathbf{x}$.

**Intuição:** a transformação leva um círculo a uma elipse (no máximo). Se $A$ é quadrada e $\mathbf{v}$ é um vetor próprio unitário:

$$
\lVert A\mathbf{v} \rVert = \lVert \lambda\mathbf{v} \rVert = |\lambda| \lVert \mathbf{v} \rVert = |\lambda|
$$

Na direção de $\mathbf{v}$, $|\lambda| > 1$ dilata e $0 < |\lambda| < 1$ contrai.

**Objetivo:**

$$
\underset{m \times n}{A} = \underset{m \times m}{U} \ \underset{m \times n}{\Sigma} \ \underset{n \times n}{V^T}
$$

**Passo 1: construir $A^TA$**

$A^TA$ é $n \times n$ e simétrica, porque $(AB)^T = B^TA^T$:

$$
(A^TA)^T = A^T (A^T)^T = A^TA
$$

**Passo 2: obter uma base ortonormada de vetores próprios de $A^TA$**

$$
\lbrace \mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n \rbrace
$$

**Passo 3: calcular os valores singulares**

Os valores próprios de $A^TA$ são não negativos:

$$
\lVert A\mathbf{v}_i \rVert^2 = (A\mathbf{v}_i)^T (A\mathbf{v}_i) = \mathbf{v}_i^T (A^TA\mathbf{v}_i) = \lambda_i   \mathbf{v}_i^T\mathbf{v}_i = \lambda_i \geq 0
$$

Os **valores singulares** de $A$ são:

$$
\sigma_i = \sqrt{\lambda_i} = \lVert A\mathbf{v}_i \rVert, \qquad \sigma_1 \geq \sigma_2 \geq \cdots \geq \sigma_n \geq 0
$$

**Passo 4: identificar a base de $\mathrm{Col}(A)$**

$\lbrace A\mathbf{v}_1, \dots, A\mathbf{v}_n \rbrace$ é um conjunto ortogonal, pois para $i \neq j$:

$$
(A\mathbf{v}_i) \cdot (A\mathbf{v}_j) = \lambda_j (\mathbf{v}_i \cdot \mathbf{v}_j) = 0
$$

Se $\lambda_i = 0$, então $\sigma_i = 0$ e $A\mathbf{v}_i = \mathbf{0}$. Assim, sendo $r = \mathrm{car}(A)$:

- $\lbrace A\mathbf{v}_1, \dots, A\mathbf{v}_r \rbrace$ é uma base ortogonal de $\mathrm{Col}(A)$.
- $A\mathbf{v}_{r+1} = \cdots = A\mathbf{v}_n = \mathbf{0}$.
- $\lbrace \mathbf{v}_{r+1}, \dots, \mathbf{v}_n \rbrace$ é uma base de $\mathrm{Nul}(A)$.

**Passo 5: montar $V$, $\Sigma$ e $U$**

$V = [\, \mathbf{v}_1 \cdots \mathbf{v}_n \,]$ é ortogonal, logo $V^{-1} = V^T$.

$$
\Sigma = \begin{bmatrix} D & 0 \\
0 & 0 \end{bmatrix}_{m \times n}, \qquad D = \begin{bmatrix} \sigma_1 & & 0 \\
& \ddots & \\
0 & & \sigma_r \end{bmatrix}_{r \times r}
$$

$$
U = [  \mathbf{u}_1 \cdots \mathbf{u}_r \ \ \mathbf{u}_{r+1} \cdots \mathbf{u}_m  ], \qquad \mathbf{u}_i = \frac{A\mathbf{v}_i}{\sigma_i} \quad (i \leq r)
$$

Escolhe $\mathbf{u}_{r+1}, \dots, \mathbf{u}_m$ de modo a completar uma base ortonormada de $\mathbb{R}^m$. Assim, $U$ é ortogonal ($U^{-1} = U^T$).

**Verificação**

$$
AV = [  A\mathbf{v}_1 \cdots A\mathbf{v}_r \ \ \mathbf{0} \cdots \mathbf{0}  ] = [  \sigma_1\mathbf{u}_1 \cdots \sigma_r\mathbf{u}_r \ \ \mathbf{0} \cdots \mathbf{0}  ] = U\Sigma
$$

$$
\iff A = U\Sigma V^{-1} = U\Sigma V^T
$$

:::info[Exemplo completo]

$$
A = \begin{bmatrix} 4&11&14 \\
8&7&-2 \end{bmatrix}, \qquad A^TA = \begin{bmatrix} 80&100&40 \\
100&170&140 \\
40&140&200 \end{bmatrix}
$$

Valores próprios de $A^TA$: $\lambda_1 = 360$, $\lambda_2 = 90$, $\lambda_3 = 0$. Vetores próprios unitários:

$$
\mathbf{v}_1 = \begin{bmatrix} 1/3\\
2/3\\
2/3 \end{bmatrix}, \quad \mathbf{v}_2 = \begin{bmatrix} -2/3\\
-1/3\\
2/3 \end{bmatrix}, \quad \mathbf{v}_3 = \begin{bmatrix} 2/3\\
-2/3\\
1/3 \end{bmatrix}
$$

$$
V = \begin{bmatrix} 1/3&-2/3&2/3 \\
2/3&-1/3&-2/3 \\
2/3&2/3&1/3 \end{bmatrix}, \qquad \Sigma = \begin{bmatrix} 6\sqrt{10}&0&0 \\
0&3\sqrt{10}&0 \end{bmatrix}
$$

$$
A\mathbf{v}_1 = \begin{bmatrix} 18\\
6 \end{bmatrix}, \quad A\mathbf{v}_2 = \begin{bmatrix} 3\\
-9 \end{bmatrix}, \quad A\mathbf{v}_3 = \begin{bmatrix} 0\\
0 \end{bmatrix}
$$

$$
\mathbf{u}_1 = \frac{1}{\sqrt{10}}\begin{bmatrix} 3\\
1 \end{bmatrix}, \quad \mathbf{u}_2 = \frac{1}{\sqrt{10}}\begin{bmatrix} 1\\
-3 \end{bmatrix}, \quad U = [  \mathbf{u}_1 \ \ \mathbf{u}_2  ]
$$

:::
