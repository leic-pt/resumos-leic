---
title: Valores e Vetores Próprios
description: >-
  Como calcular os valores e vetores próprios de uma matriz.
  Polinómio característico de uma matriz.
path: /al/valores-vetores-proprios
type: content
---

# Valores e Vetores Próprios de uma Matriz

```toc

```

:::danger[Página Incompleta]

Esta página foi feita no âmbito de rever [conteúdos necessários em CDI-III](/cdi-iii/sistemas-eq-lineares-coef-constantes),
pelo que se pode encontrar incompleta.  
Agradece-se contribuições.

:::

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
Um escalar $\lambda \in \R$ é um **valor próprio** de $A$ se existir um vetor **não nulo** $v$ tal que

$$
Av = \lambda v
$$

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
Um vetor não nulo $v$ é um **vetor próprio** de $A$ se existir um escalar $\lambda \in \R$ tal que

$$
Av = \lambda v
$$

:::

Outra forma de calcular o vetores próprios de uma matriz é através do [espaço nulo](/al/nucleo-caracteristica-matriz#espaço-nulo-de-uma-matriz) de $A - \lambda I$.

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

Assim temos que os vetores próprios de $A$ são $(1,3)$ ($\lambda = 2$) e $(1,1)$ ($\lambda = 4$). Qualquer múltiplo não nulo de cada um também é vetor próprio.

## Propriedades

- O espaço próprio de $\lambda$ é $\mathrm{Nul}(A - \lambda I)$, ou seja, as soluções de $(A - \lambda I)\mathbf{v} = \mathbf{0}$.
- Numa matriz triangular, os valores próprios são os elementos da diagonal.
- $\lambda = 0$ é **valor próprio** $\iff A$ não é invertível.
- Vetores próprios associados a valores próprios diferentes são linearmente independentes.

## Equação característica

Os valores próprios são as raízes de:

$$
\det(A - \lambda I) = 0
$$

Para matrizes $2 \times 2$:

$$
\lambda^2 - \mathrm{tr}(A)\,\lambda + \det(A) = 0
$$

- $\mathrm{tr}(A)$ = soma dos elementos da diagonal principal = soma dos valores próprios (contando multiplicidades).
- **Multiplicidade algébrica** de $\lambda$: número de vezes que $\lambda$ aparece como raiz do polinómio característico.
- **Matrizes semelhantes:** se $B = P^{-1}AP$, então $A$ e $B$ têm os mesmos valores próprios.

## Determinante 3×3: Regra de Sarrus

$$
A = \begin{bmatrix}
\smartcolor{green}{a_{11}} & \smartcolor{yellow}{a_{12}} & \smartcolor{red}{a_{13}} \\
\smartcolor{green}{a_{21}} & \smartcolor{yellow}{a_{22}} & \smartcolor{red}{a_{23}} \\
\smartcolor{green}{a_{31}} & \smartcolor{yellow}{a_{32}} & \smartcolor{red}{a_{33}}
\end{bmatrix}
$$

$$
\begin{aligned}
\det(A) = {} & (\smartcolor{green}{a_{11}}\smartcolor{yellow}{a_{22}}\smartcolor{red}{a_{33}} +
\smartcolor{yellow}{a_{12}}\smartcolor{red}{a_{23}}\smartcolor{green}{a_{31}} +
\smartcolor{red}{a_{13}}\smartcolor{green}{a_{21}}\smartcolor{yellow}{a_{32}}) \\
& - (\smartcolor{green}{a_{31}}\smartcolor{yellow}{a_{22}}\smartcolor{red}{a_{13}} +
\smartcolor{yellow}{a_{32}}\smartcolor{red}{a_{23}}\smartcolor{green}{a_{11}} +
\smartcolor{red}{a_{33}}\smartcolor{green}{a_{21}}\smartcolor{yellow}{a_{12}})
\end{aligned}
$$

## Diagonalização

$$
A = PDP^{-1}
$$

$P$ tem os vetores próprios nas colunas e $D$ tem os valores próprios na diagonal, **pela mesma ordem**.

- $A$ ($n \times n$) é diagonalizável $\iff$ tem $n$ vetores próprios linearmente independentes.
- $n$ valores próprios distintos $\Rightarrow A$ é diagonalizável.
- Potências: $A^k = PD^kP^{-1}$.

## Matriz de uma transformação linear

Dada uma transformação linear $T: V \to V$ e uma base $\mathcal{B} = \lbrace \mathbf{b}_1, \dots, \mathbf{b}_n \rbrace$:

$$
[T]_{\mathcal{B}} = \big[\, [T(\mathbf{b}_1)]_{\mathcal{B}} \ \cdots \ [T(\mathbf{b}_n)]_{\mathcal{B}} \,\big]
$$

$$
[T(\mathbf{x})]_{\mathcal{B}} = [T]_{\mathcal{B}} \, [\mathbf{x}]_{\mathcal{B}}
$$

- Se $T(\mathbf{x}) = A\mathbf{x}$ e $P$ tem os vetores de $\mathcal{B}$ nas colunas, então $[T]_{\mathcal{B}} = P^{-1}AP$.
- Se $\mathcal{B}$ é uma base de vetores próprios, então $[T]_{\mathcal{B}}$ é diagonal.

## Interpretação geométrica

Em geral, $\mathbf{x} \mapsto A\mathbf{x}$ roda e deforma os vetores. Nas direções dos vetores próprios reais, apenas os dilata, contrai, inverte ou anula, sem sair da mesma reta pela origem.

## Sequências recursivas

Se $\mathbf{x}_0$ é um vetor próprio de $A$ associado a $\lambda$ e $\mathbf{x}_{k+1} = A\mathbf{x}_k$, então:

$$
\mathbf{x}_k = \lambda^k \mathbf{x}_0, \qquad k = 1, 2, \dots
$$
