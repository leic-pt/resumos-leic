---
title: Núcleo, Espaço das Colunas e Espaço das Linhas
description: >-
  Espaço nulo (núcleo) de uma matriz.
  Espaço das colunas e espaço das linhas.
  Característica e nulidade.
  Teorema característica + nulidade.
path: /al/nucleo-caracteristica-matriz
type: content
---

# Núcleo, Espaço das Colunas e Espaço das Linhas

```toc

```

A cada matriz $A$, $m \times n$, estão associados três subespaços fundamentais:
o [**espaço nulo**](color:orange) (ou núcleo), $N(A) \subseteq \R^n$, o [**espaço das colunas**](color:green),
$EC(A) \subseteq \R^m$, e o [**espaço das linhas**](color:blue), $EL(A) \subseteq \R^n$.

## Espaço Nulo de uma Matriz

:::tip[Definição]

Seja $A$ uma matriz $m \times n$. O espaço nulo (ou núcleo) de $A$, $N(A)$ (também denotado $\operatorname{Nul} A$),
é o conjunto de todos os vetores $v \in \R^n$ que satisfazem a condição

$$
A\vec v = \vec 0
$$

ou seja, o conjunto de soluções do sistema homogéneo associado a $A$.
À sua dimensão chamamos [**nulidade**](color:orange) de $A$, $\op{nul}(A) = \dim N(A)$,
que é igual ao número de incógnitas livres (o grau de indeterminação de $Ax = 0$).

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

Existe uma variável livre nesta matriz (a terceira coluna não tem pivô), que vamos chamar de $c$, pelo que podemos escrever o seguinte:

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

Finalmente, se colocar-mos $c$ em "evidência", obtemos a forma de um espaço linear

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
\end{bmatrix} = \{\vec 0\}
$$

pois todas as colunas têm pivô (não há incógnitas livres)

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

## Espaço das Colunas e Espaço das Linhas

:::tip[Definição]

Seja $A$ uma matriz $m \times n$.

- O **espaço das colunas** de $A$, $EC(A)$, é o subespaço de $\R^m$ gerado pelas colunas de $A$.
- O **espaço das linhas** de $A$, $EL(A)$, é o subespaço de $\R^n$ gerado pelas linhas de $A$.
  Note-se que $EL(A) = EC(A^T)$.

:::

Como $Ax$ é uma combinação linear das colunas de $A$ (com coeficientes $x_1, \cdots, x_n$), temos que

$$
b \in EC(A) \iff \text{o sistema } Ax = b \text{ é possível}
$$

Para obtermos bases destes espaços, colocamos $A$ em escada de linhas, obtendo uma matriz $U$:

- uma base de $EC(A)$ é formada pelas **colunas de $A$** (da matriz original!) correspondentes às colunas de $U$ que têm pivô;
- uma base de $EL(A)$ é formada pelas **linhas não nulas de $U$** (as operações elementares não alteram o espaço das linhas);
- uma base de $N(A)$ obtém-se resolvendo $Ux = 0$, como visto acima (um vetor por cada incógnita livre).

:::warning[Atenção]

As operações elementares **alteram** o espaço das colunas! As colunas de $U$ não geram, em geral, $EC(A)$;
apenas nos indicam **quais** as colunas de $A$ que devemos escolher.

:::

Daqui resulta que $\dim EC(A) = \dim EL(A) = \car(A)$, o número de pivôs. Como cada coluna de $A$ ou tem pivô
(incógnita dependente) ou não tem (incógnita livre), temos o seguinte teorema:

:::info[Teorema - Característica e Nulidade]

Para qualquer matriz $A$, $m \times n$,

$$
\car(A) + \op{nul}(A) = n
$$

onde $n$ é o **número de colunas** de $A$.

:::

:::details[Exemplo]

Consideremos a matriz

$$
A = \begin{bmatrix}
1 & 2 & 0 & 1 \\
2 & 4 & 1 & 4 \\
3 & 6 & 1 & 5
\end{bmatrix}
\underrightarrow{L_2 - 2L_1, \ L_3 - 3L_1}
\begin{bmatrix}
1 & 2 & 0 & 1 \\
0 & 0 & 1 & 2 \\
0 & 0 & 1 & 2
\end{bmatrix}
\underrightarrow{L_3 - L_2}
\begin{bmatrix}
\boxed{1} & 2 & 0 & 1 \\
0 & 0 & \boxed{1} & 2 \\
0 & 0 & 0 & 0
\end{bmatrix} = U
$$

Os pivôs estão nas colunas $1$ e $3$, pelo que $\car(A) = 2$ e:

- $EC(A) = L\{(1, 2, 3), (0, 1, 1)\}$ (primeira e terceira colunas **de $A$**), com $\dim EC(A) = 2$;
- $EL(A) = L\{(1, 2, 0, 1), (0, 0, 1, 2)\}$ (linhas não nulas de $U$), com $\dim EL(A) = 2$;
- de $Ux = 0$ temos $x_1 = -2x_2 - x_4$ e $x_3 = -2x_4$, com $x_2, x_4$ livres, pelo que

  $$
  N(A) = \{(-2s - t, s, -2t, t) : s, t \in \R\} = L\{(-2, 1, 0, 0), (-1, 0, -2, 1)\}
  $$

  e $\op{nul}(A) = 2$.

Confirmamos que $\car(A) + \op{nul}(A) = 2 + 2 = 4$, o número de colunas de $A$.

Por fim, $(1, 3, 4) \in EC(A)$, já que $(1, 3, 4) = 1 \cdot (1, 2, 3) + 1 \cdot (0, 1, 1)$
(o sistema $Ax = (1, 3, 4)$ é possível). Já $(1, 0, 0) \notin EC(A)$: escalonando $A|b$ com $b = (1, 0, 0)$,
aparece um pivô na última coluna.

:::

Em perguntas de escolha múltipla, convém ter presente que, para $A$ de tamanho $m \times n$:

- $\car(A) \leq \min(m, n)$;
- $Ax = b$ é possível para todo o $b$ se e só se $EC(A) = \R^m$, se e só se $\car(A) = m$;
- $Ax = 0$ só tem a solução trivial se e só se $N(A) = \{0\}$, se e só se $\car(A) = n$;
- $\car(A) = \car(A^T)$.
