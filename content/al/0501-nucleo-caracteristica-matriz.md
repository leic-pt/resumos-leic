---
title: Núcleo de uma Matriz
description: >-
  Como calcular o núcleo de uma matriz
path: /al/nucleo-caracteristica-matriz
type: content
---

# Núcleo de uma Matriz

```toc

```

:::danger[Página Incompleta]

Esta página foi feita no âmbito de rever [conteúdos necessários em CDI-III](/cdi-iii/sistemas-eq-lineares-coef-constantes),
pelo que se pode encontrar incompleta.  
Agradece-se contribuições.

:::

## Espaço Nulo de uma Matriz

:::tip[Definição]

Seja $A$ uma matriz, o espaço nulo de uma matriz são todos os vetores $v$ que satisfazem a condição

$$
A\vec v = \vec 0
$$

:::

:::info[Exemplo]

**Considerando a seguinte matriz**

$$
A = \begin{bmatrix}
-2 & 0 & 1\\
1 & 1 & 0\\
-1 & 1 & 1
\end{bmatrix}
$$

**queremos descobrir $\operatorname{Nul} A$.**

Começamos por colocar a matriz em escada de linhas:

$$
\begin{bmatrix}
-2 & 0 & 1\\
1 & 1 & 0\\
-1 & 1 & 1
\end{bmatrix} \to \begin{bmatrix}
1 & 1 & 0\\
0 & 2 & 1\\
0 & 2 & 1
\end{bmatrix} \to \begin{bmatrix}
1 & 1 & 0\\
0 & 1 & \frac{1}{2}\\
0 & 0 & 0
\end{bmatrix} \to \begin{bmatrix}
1 & 0 & -\frac{1}{2}\\
0 & 1 & \frac{1}{2}\\
0 & 0 & 0
\end{bmatrix}
$$

Existe uma variável livre nesta matriz (na última linha), que vamos chamar de $c$, pelo que podemos escrever o seguinte:

$$
\operatorname{Nul} A = \left\{\left(\frac{1}{2}c; -\frac{1}{2} c; c \right) : c \in \R \right\}
$$

Esta é possivelmente a passagem mais confusa, que precisa de uma melhor explicação.
O que se fez aqui foi converter a matriz num sistema:

$$
\begin{cases}
a = \frac{1}{2}c\\
b = -\frac{1}{2}c\\
c \in \R
\end{cases}
$$

Abaixo estão mais alguns exemplos desta passagem para ser fácil de perceber.

Finalmente, se colocarmos $c$ em "evidência", obtemos a forma de um espaço linear

$$
\operatorname{Nul} A = \left\{c\left(\frac{1}{2}; -\frac{1}{2}; 1 \right) : c \in \R \right\}
$$

e podemos finalmente escrever (e simplificar, multiplicando por 2 todas as componentes do(s) vetor(es))

$$
\operatorname{Nul} A = \mathcal{L}\left\{\left(\frac{1}{2}; -\frac{1}{2}; 1 \right)\right\} = \mathcal{L}\left\{\left(1; -1; 2 \right)\right\}
$$

:::

:::details[Mais exemplos]

$$
\operatorname{Nul} \begin{bmatrix}
1 & 0 & 0\\
0 & 1 & 0\\
0 & 0 & 1
\end{bmatrix} = \{(0,0,0)\}
$$

pois não há variáveis livres

---

$$
\operatorname{Nul} \begin{bmatrix}
1 & 0 & 2\\
0 & 1 & -1\\
0 & 0 & 0
\end{bmatrix} = \left\{\left(-2c; c; c \right) : c \in \R \right\} = \mathcal{L} \left\{ (-2, 1, 1) \right\}
$$

---

$$
\operatorname{Nul} \begin{bmatrix}
1 & \frac{1}{2}\\
0 & 0
\end{bmatrix} = \left\{\left(-\frac{1}{2}b; b \right) : b \in \R \right\} = \mathcal{L} \left\{ (1, -2) \right\}
$$

---

$$
\operatorname{Nul} \begin{bmatrix}
1 & 2 & -1\\
0 & 0 & 0\\
0 & 0 & 0
\end{bmatrix} = \left\{\left(-2b + c; b; c \right) : b,c \in \R \right\} = \mathcal{L} \left\{ (-2; 1; 0); (1 ; 0 ; 1) \right\}
$$

:::

Após prática, é possível fazer estes passos em simultâneo, saltando os passos intermédios.

Para ainda mais exemplos, ver [estes exercícios da ficha 4 de AL de 2020/2021](https://drive.google.com/file/d/1GbMeQA7Zvs5hHsfzR8wERHx2dGI3601B/view).

## Núcleo

Considera $A$ uma matriz $m \times n$.

- O núcleo $\mathrm{Nul}(A)$ é um subespaço de $\mathbb{R}^n$ ($n$ = número de colunas).
- **Testar se** $\mathbf{w} \in \mathrm{Nul}(A)$: calcula $A\mathbf{w}$ e verifica se obténs $\mathbf{0}$.
- **Base:** reduz $A$ à forma escalonada reduzida e escreve $\mathbf{x}$ em função das variáveis livres. Os vetores que multiplicam as variáveis livres formam a base.
- Um conjunto descrito por equações lineares homogéneas é um $\mathrm{Nul}(A)$.

## Espaço das colunas

- $\mathrm{Col}(A)$ é o $\mathrm{span}$ das colunas de $A$.
- É um subespaço de $\mathbb{R}^m$ ($m$ = número de linhas).
- **Testar se** $\mathbf{w} \in \mathrm{Col}(A)$: reduz $[\,A \mid \mathbf{w}\,]$ e verifica se o sistema é consistente (tem soluções).
- **Base:** as colunas pivô da matriz **original** $A$.
- Um conjunto descrito linearmente por parâmetros, por exemplo $(2s+t,\ r-s+2t,\ \dots)$, é um $\mathrm{Col}(A)$: cada parâmetro dá uma coluna de $A$.

## Espaço das linhas

- $\mathrm{Row}(A)$ é o $\mathrm{span}$ das linhas de $A$, e identifica-se com $\mathrm{Col}(A^T)$.
- **Base:** as linhas não nulas de $B$, a forma escalonada de $A$ (**não** as linhas de $A$).

## Característica e dimensão

- $\dim$ = número de vetores de uma base.
- $\dim \mathrm{Col}(A) = \mathrm{car}(A) = \dim \mathrm{Row}(A)$ = número de colunas pivô.
- $\dim \mathrm{Nul}(A)$ = número de variáveis livres.

**Teorema da característica:**

$$
\mathrm{car}(A) + \dim \mathrm{Nul}(A) = n
$$

**Transposta:**

$$
\mathrm{car}(A) = \mathrm{car}(A^T), \qquad \dim \mathrm{Nul}(A^T) = m - \mathrm{car}(A)
$$

## Comparação entre Nul e Col

Para uma matriz $A$ $m \times n$:

- $\mathrm{Nul}(A)$ é um subespaço de $\mathbb{R}^n$ e é definido de forma implícita, pelas soluções de $A\mathbf{x} = \mathbf{0}$.
- $\mathrm{Col}(A)$ é um subespaço de $\mathbb{R}^m$ e é definido de forma explícita, pelas combinações lineares das colunas: $\mathrm{Col}(A) = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\}$.

## Transformações lineares: núcleo e imagem

Uma transformação $T: V \to W$ é linear se, para quaisquer $\mathbf{u}, \mathbf{v} \in V$ e $c \in \mathbb{R}$:

$$
T(\mathbf{u} + \mathbf{v}) = T(\mathbf{u}) + T(\mathbf{v}), \qquad T(c\mathbf{u}) = cT(\mathbf{u})
$$

- **Núcleo:** $\ker T = \{\mathbf{u} \in V : T(\mathbf{u}) = \mathbf{0}\}$ é um subespaço de $V$.
- **Imagem:** $\{T(\mathbf{u}) : \mathbf{u} \in V\}$ é um subespaço de $W$.

Se $T(\mathbf{x}) = A\mathbf{x}$, então $\ker T = \mathrm{Nul}(A)$ e a imagem de $T$ é $\mathrm{Col}(A)$.
