---
title: Funções e Ciclos
description: >-
  Funções.
  Contratos e testes.
  Funções e alternativas.
  Ciclo while.
  Contadores e acumuladores.
  Ciclos controlados por valores.
  Divisores e números primos.
  Afetação paralela e Fibonacci.
  Invariantes e terminação.
  Algoritmos numéricos.
  Decomposição de funções iterativas.
  Erros comuns.
  Exercícios de revisão.
path: /fp/funcoes-e-ciclos
type: content
---

# Funções e Ciclos

```toc

```

## Funções

Uma **função** é um bloco de código com um nome, que realiza uma determinada tarefa. Podemos defini-la uma vez e utilizá-la várias vezes, com argumentos diferentes.

Consideremos o cálculo da área de um trapézio:

```python
def area_trapezio(base_maior: float, base_menor: float,
                  altura: float) -> float:
    area = (base_maior + base_menor) * altura / 2
    return area

print(area_trapezio(10, 4, 3))  # 21.0
```

Uma função em Python tem os seguintes elementos:

- `def`: inicia a definição;
- `area_trapezio`: nome da função;
- `base_maior`, `base_menor` e `altura`: parâmetros;
- `float`: anotação do tipo de cada parâmetro;
- `-> float`: anotação do tipo do resultado;
- o corpo indentado: instruções executadas quando a função é chamada;
- `return`: termina a chamada e devolve o resultado.

Neste exemplo, assumimos medidas não negativas e uma base maior não inferior à menor.

### Parâmetros e argumentos

Os **parâmetros** são os nomes definidos na assinatura da função. Os **argumentos** são os valores fornecidos quando a chamamos.

```python
def dobro(n: int) -> int:
    return n * 2

a = dobro(7)      # n recebe 7; a = 14
b = dobro(12)     # n recebe 12; b = 24
c = dobro(a) + b  # c = 28 + 24 = 52
```

Cada chamada tem o seu próprio estado local. As variáveis criadas dentro da função não ficam automaticamente disponíveis fora dela.

As anotações de tipos ajudam a comunicar o contrato da função e permitem verificações com ferramentas como o mypy. Python não valida automaticamente os tipos só porque existem anotações.

### return e print

É importante distinguir estes dois conceitos.

| `return`                                     | `print`                           |
| -------------------------------------------- | --------------------------------- |
| Devolve um valor a quem chamou a função.     | Apresenta informação no terminal. |
| Termina imediatamente a chamada.             | Não termina a função.             |
| Permite utilizar o resultado noutro cálculo. | Devolve `None`.                   |

```python
def quadrado(n: int) -> int:
    return n ** 2

def mostrar_quadrado(n: int) -> None:
    print(n ** 2)

resultado = quadrado(5)
print(resultado + 3)      # 28

resultado = mostrar_quadrado(5)  # Imprime 25
print(resultado)                 # None
```

Se uma função terminar sem executar um `return` com um valor, devolve automaticamente `None`.

> Uma função cujo objetivo é calcular um resultado deve normalmente devolvê-lo, e não apenas imprimi-lo.

### Separar o cálculo da interação

Imaginemos que queremos calcular a área de um círculo. A função realiza exclusivamente o cálculo; outro bloco do programa trata de ler e apresentar os dados.

```python
import math

def area_circulo(raio: float) -> float:
    return math.pi * raio ** 2

raio = float(input("Raio: "))
area = area_circulo(raio)
print(f"Área: {area:.2f}")
```

Desta forma, podemos reutilizar `area_circulo` sem obrigar o utilizador a introduzir novamente um valor, além de podermos testá-la de forma independente.

## Contratos e testes

O **contrato de uma função** descreve o comportamento que devemos esperar dela. Antes de escrever o código, devemos saber:

- Que dados recebe e quais são válidos (pré-condição).
- Que resultado deve devolver (pós-condição).
- Que casos especiais ou erros devem ser tratados.

**Exemplo: distância entre dois valores**

```python
def distancia(x: float, y: float) -> float:
    """Devolve a distância não negativa entre dois valores reais."""
    return abs(x - y)

assert distancia(3, 10) == 7
assert distancia(10, 3) == 7
assert distancia(5, 5) == 0
```

A instrução `assert` verifica uma condição. Se for falsa, lança uma exceção `AssertionError`. Quando é verdadeira, a execução continua normalmente.

Neste exemplo, os testes verificam três casos distintos: quando x é menor que y, quando x é maior e quando são iguais.

Uma função pode validar explicitamente os argumentos, quando necessário.

```python
def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("O divisor não pode ser zero")
    return a / b

assert dividir(15, 3) == 5
```

As exceções serão desenvolvidas num capítulo posterior. Por agora, basta perceber que `raise` sinaliza um erro e interrompe a execução normal da chamada.

## Funções e alternativas

Uma função pode utilizar condições e executar diferentes cálculos consoante os argumentos.

### Vários return

```python
def sinal(n: float) -> int:
    if n < 0:
        return -1
    elif n > 0:
        return 1
    return 0

assert sinal(-8) == -1
assert sinal(12) == 1
assert sinal(0) == 0
```

Assim que é executado um `return`, a função termina. Por isso, não é necessário um `else` depois de um ramo que termina sempre em `return`.

#### Valor absoluto

O valor absoluto de um número corresponde à distância entre esse número e zero.

```python
def valor_absoluto(n: float) -> float:
    if n < 0:
        return -n
    return n

assert valor_absoluto(-9) == 9
assert valor_absoluto(0) == 0
assert valor_absoluto(4.5) == 4.5
```

Esta função reproduz, para valores reais, o comportamento da função incorporada `abs()`.

### Funções que devolvem booleanos

O resultado de uma comparação já é um booleano. Podemos devolvê-lo diretamente.

```python
def pertence_intervalo(n: float, minimo: float, maximo: float) -> bool:
    return minimo <= n <= maximo

assert pertence_intervalo(12, 5, 20)
assert not pertence_intervalo(2, 5, 20)
```

Não é necessário escrever `if condição: return True` e `else: return False` quando a própria condição é o resultado pretendido.

Podemos utilizar estas funções diretamente numa condição:

```python
nota = 16

if pertence_intervalo(nota, 0, 20):
    print("Nota válida")
else:
    print("Nota inválida")
```

### Divisibilidade

Para saber se um inteiro é divisor de outro, verificamos se o resto da divisão é zero. Devemos tratar o divisor zero antes de calcular o resto.

```python
def e_divisor(d: int, n: int) -> bool:
    if d == 0:
        return False
    return n % d == 0

assert e_divisor(4, 28)
assert not e_divisor(6, 28)
assert not e_divisor(0, 28)
```

Uma forma equivalente, utilizando curto-circuito, seria `return d != 0 and n % d == 0`.

### Máximo entre três números

Para determinar o maior de três valores sem utilizar `max()`, começamos com um candidato e substituímo-lo sempre que encontramos um valor maior.

```python
def maximo3(a: float, b: float, c: float) -> float:
    maior = a

    if b > maior:
        maior = b
    if c > maior:
        maior = c

    return maior

assert maximo3(9, 4, 7) == 9
assert maximo3(4, 9, 7) == 9
assert maximo3(4, 7, 9) == 9
assert maximo3(9, 9, 7) == 9
assert maximo3(-5, -2, -8) == -2
```

Usamos dois `if` independentes. Mesmo que b seja maior do que a, ainda precisamos de comparar c com o melhor candidato.

### Composição de funções

Um programa mais complexo pode ser construído combinando funções pequenas, cada uma com uma responsabilidade própria.

**Exemplo: equações do segundo grau**

Uma equação da forma ax² + bx + c = 0, com a diferente de zero, possui um discriminante:

```text
D = b² - 4ac
```

| Discriminante | Número de raízes reais |
| ------------- | ---------------------: |
| D < 0         |                      0 |
| D = 0         |         1 (raiz dupla) |
| D > 0         |                      2 |

Primeiro, isolamos o cálculo do discriminante.

```python
def discriminante(a: float, b: float, c: float) -> float:
    return b ** 2 - 4 * a * c

def numero_raizes_reais(a: float, b: float, c: float) -> int:
    if a == 0:
        raise ValueError("Não é uma equação do segundo grau")

    d = discriminante(a, b, c)
    if d < 0:
        return 0
    elif d == 0:
        return 1
    return 2

assert discriminante(1, -5, 6) == 1
assert numero_raizes_reais(1, 0, 4) == 0
assert numero_raizes_reais(1, -6, 9) == 1
assert numero_raizes_reais(1, -5, 6) == 2
```

Para determinar as raízes reais, quando existem, utilizamos a fórmula resolvente:

```text
x = (-b ± sqrt(D)) / (2a)
```

```python
def mostrar_raizes(a: float, b: float, c: float) -> None:
    quantidade = numero_raizes_reais(a, b, c)
    d = discriminante(a, b, c)

    if quantidade == 0:
        print("Sem raízes reais")
    elif quantidade == 1:
        print(-b / (2 * a))
    else:
        raiz = math.sqrt(d)
        print((-b - raiz) / (2 * a))
        print((-b + raiz) / (2 * a))

mostrar_raizes(1, -5, 6)
# 2.0
# 3.0
```

A função `numero_raizes_reais` calcula e devolve um valor. Já `mostrar_raizes` utiliza esse cálculo e apresenta a informação. Esta separação permite testar a lógica sem depender do terminal.

Os exemplos assumem coeficientes finitos e discriminantes sem ambiguidade de arredondamento. Com valores de vírgula flutuante muito próximos de zero, é preciso considerar a precisão numérica.

---

## Ciclo while

Um **ciclo** permite repetir um conjunto de instruções sem escrever o mesmo código várias vezes.

O ciclo `while` repete o seu corpo enquanto uma determinada condição for verdadeira.

```python
i = 1

while i <= 4:
    print(i)
    i = i + 1
```

**Saída:**

```text
1
2
3
4
```

### Estrutura de um ciclo

Um ciclo tem normalmente quatro componentes:

1. **Estado inicial:** valores antes da primeira iteração.
2. **Condição de continuação:** indica se ainda existe trabalho a fazer.
3. **Corpo:** instruções executadas em cada iteração.
4. **Atualização:** modifica o estado e deve permitir que o ciclo termine.

```text
             Estado inicial
                    |
                    v
           Avaliar condição
            /           \
          True          False
           |                |
       Executar corpo     Continuar
           |               programa
       Atualizar estado
           |
           +----> Avaliar condição
```

A condição é avaliada antes de cada iteração. Se for falsa logo no início, o corpo não é executado nenhuma vez.

### Trace de um ciclo

```python
i = 2
while i <= 8:
    print(i)
    i += 2
```

| Estado antes da iteração | Condição `i <= 8` | Valor impresso | i depois |
| -----------------------: | ----------------- | -------------: | -------: |
|                        2 | True              |              2 |        4 |
|                        4 | True              |              4 |        6 |
|                        6 | True              |              6 |        8 |
|                        8 | True              |              8 |       10 |
|                       10 | False             |              — |       10 |

O ciclo imprime 2, 4, 6 e 8, mas termina com i igual a 10. O valor que causa a condição falsa não chega a ser impresso.

### Fronteiras de um ciclo

A diferença entre `<` e `<=` determina se o valor limite é incluído.

| Inicialização | Condição | Valores processados       |
| ------------- | -------- | ------------------------- |
| `i = 0`       | `i < n`  | 0 até n - 1               |
| `i = 1`       | `i <= n` | 1 até n                   |
| `i = 1`       | `i < n`  | 1 até n - 1               |
| `i = n`       | `i >= 0` | n até 0, se diminuirmos i |

Assume-se n inteiro não negativo e atualização de uma unidade por iteração.

**Exemplo: contagem decrescente**

```python
def contagem_decrescente(n: int) -> None:
    atual = n
    while atual >= 0:
        print(atual)
        atual -= 1

contagem_decrescente(3)
# 3
# 2
# 1
# 0
```

Quando termina, `atual` vale -1 (para n não negativo).

## Contadores e acumuladores

Existem dois papéis muito frequentes nas variáveis de um ciclo:

- **Contador:** indica o valor atual, a posição ou quantas ocorrências já foram encontradas.
- **Acumulador:** guarda um resultado parcial construído ao longo das iterações.

### Soma acumulada

Queremos calcular a soma de todos os inteiros de 1 até n, para n não negativo.

```python
def soma_ate(n: int) -> int:
    i = 1
    total = 0

    while i <= n:
        total += i
        i += 1

    return total

assert soma_ate(0) == 0
assert soma_ate(1) == 1
assert soma_ate(6) == 21
```

**Trace de soma_ate(5)**

| Início da iteração: i | total antes | Operação       | total depois |
| --------------------: | ----------: | -------------- | -----------: |
|                     1 |           0 | 0 + 1          |            1 |
|                     2 |           1 | 1 + 2          |            3 |
|                     3 |           3 | 3 + 3          |            6 |
|                     4 |           6 | 6 + 4          |           10 |
|                     5 |          10 | 10 + 5         |           15 |
|                     6 |          15 | Condição falsa |           15 |

O acumulador começa em 0 porque 0 é o elemento neutro da adição.

### Somar apenas determinados valores

Para somar os múltiplos positivos de 3 até n, não precisamos de analisar os números que não são múltiplos de 3.

```python
def soma_multiplos_de_3(n: int) -> int:
    atual = 3
    total = 0

    while atual <= n:
        total += atual
        atual += 3

    return total

assert soma_multiplos_de_3(10) == 18  # 3 + 6 + 9
assert soma_multiplos_de_3(2) == 0
```

O mesmo padrão permite somar apenas os pares começando em 2 e incrementando o contador de 2 em 2, ou os ímpares começando em 1.

### Generalizar o ciclo com parâmetros

Em vez de fixar o valor 3 no código, podemos transformá-lo num parâmetro.

```python
def soma_multiplos(passo: int, limite: int) -> int:
    if passo <= 0:
        raise ValueError("O passo tem de ser positivo")

    atual = passo
    total = 0

    while atual <= limite:
        total += atual
        atual += passo

    return total

assert soma_multiplos(4, 18) == 40  # 4 + 8 + 12 + 16
assert soma_multiplos(2, 9) == 20
assert soma_multiplos(5, 3) == 0
```

O passo deve ser positivo; caso contrário, o contador pode não avançar em direção ao fim do ciclo.

### Produto acumulado — fatorial

O **fatorial** de um inteiro não negativo n é o produto de todos os inteiros de 1 até n.

```text
5! = 1 × 2 × 3 × 4 × 5 = 120
0! = 1
```

```python
def fatorial(n: int) -> int:
    if n < 0:
        raise ValueError("O fatorial requer um inteiro não negativo")

    i = 1
    produto = 1

    while i <= n:
        produto *= i
        i += 1

    return produto

assert fatorial(0) == 1
assert fatorial(1) == 1
assert fatorial(5) == 120
```

O acumulador deve começar em 1, e não em 0. Se começasse em 0, todas as multiplicações produziriam 0.

### Valores iniciais de acumuladores

| Objetivo                | Valor inicial habitual       |
| ----------------------- | ---------------------------- |
| Somar valores           | 0                            |
| Contar ocorrências      | 0                            |
| Multiplicar valores     | 1                            |
| Encontrar o maior valor | Um primeiro candidato válido |
| Encontrar o menor valor | Um primeiro candidato válido |

Não devemos inicializar automaticamente um máximo em 0: se todos os valores forem negativos, o resultado pode ficar incorreto.

---

## Ciclos controlados por valores

Nem sempre sabemos antecipadamente quantas iterações serão necessárias. Nestes casos, o ciclo pode ser controlado pela transformação sucessiva do próprio valor.

### Processamento de algarismos

Para um inteiro não negativo, podemos utilizar:

- `n % 10`: obter o último algarismo.
- `n // 10`: remover o último algarismo.

```python
n = 6184
assert n % 10 == 4
assert n // 10 == 618
```

#### Contar algarismos

```python
def numero_algarismos(n: int) -> int:
    if n < 0:
        raise ValueError("O número tem de ser não negativo")
    if n == 0:
        return 1

    quantidade = 0

    while n > 0:
        n //= 10
        quantidade += 1

    return quantidade

assert numero_algarismos(6184) == 4
assert numero_algarismos(8) == 1
assert numero_algarismos(0) == 1
```

O caso zero é tratado separadamente, porque o ciclo não executaria nenhuma iteração e 0 tem um algarismo.

| n antes | n depois de `// 10` | quantidade depois |
| ------: | ------------------: | ----------------: |
|    6184 |                 618 |                 1 |
|     618 |                  61 |                 2 |
|      61 |                   6 |                 3 |
|       6 |                   0 |                 4 |

#### Somar algarismos

```python
def soma_algarismos(n: int) -> int:
    if n < 0:
        raise ValueError("O número tem de ser não negativo")

    total = 0
    while n > 0:
        total += n % 10
        n //= 10

    return total

assert soma_algarismos(6184) == 19
assert soma_algarismos(0) == 0
```

**Trace de soma_algarismos(6184)**

|    n | Último algarismo | Soma parcial depois | Novo n |
| ---: | ---------------: | ------------------: | -----: |
| 6184 |                4 |                   4 |    618 |
|  618 |                8 |                  12 |     61 |
|   61 |                1 |                  13 |      6 |
|    6 |                6 |                  19 |      0 |

Nos dois problemas, o valor de n diminui a cada iteração, enquanto o acumulador guarda a informação relativa aos algarismos já processados.

---

## Divisores e números primos

### Procurar o menor divisor

Um ciclo pode terminar por duas razões: porque já analisámos todos os candidatos ou porque encontrámos o resultado.

Para um inteiro n > 1, pretendemos encontrar o menor divisor de n que seja maior ou igual a 2.

```python
def menor_divisor(n: int) -> int:
    if n <= 1:
        raise ValueError("n tem de ser maior que 1")

    d = 2
    encontrado = False

    while d < n and not encontrado:
        if e_divisor(d, n):
            encontrado = True
        else:
            d += 1

    return d

assert menor_divisor(35) == 5
assert menor_divisor(18) == 2
assert menor_divisor(17) == 17
```

O ciclo utiliza a variável booleana `encontrado` para indicar que a pesquisa terminou.

Para n = 35:

|   d | 35 é divisível por d? | encontrado |
| --: | --------------------- | ---------- |
|   2 | Não                   | False      |
|   3 | Não                   | False      |
|   4 | Não                   | False      |
|   5 | Sim                   | True       |

Uma vez encontrado o primeiro divisor, a condição do ciclo passa a ser falsa.

Quando não existe um divisor entre 2 e n - 1, o ciclo termina com `d == n`.

### Números primos

Um número primo é um inteiro maior que 1 que possui exatamente dois divisores positivos: 1 e ele próprio.

Podemos reutilizar `menor_divisor`:

```python
def e_primo(n: int) -> bool:
    if n <= 1:
        return False
    return menor_divisor(n) == n

assert not e_primo(0)
assert not e_primo(1)
assert e_primo(2)
assert e_primo(19)
assert not e_primo(21)
```

Notar que 1 não é primo. Mais tarde, é possível melhorar este algoritmo verificando candidatos apenas até à raiz quadrada de n, mas a versão apresentada é suficiente para compreender o padrão de pesquisa iterativa.

### Contar divisores

Agora queremos contar todos os divisores positivos de n, incluindo 1 e o próprio n.

```python
def contar_divisores(n: int) -> int:
    if n <= 0:
        raise ValueError("n tem de ser positivo")

    d = 1
    contador = 0

    while d <= n:
        if e_divisor(d, n):
            contador += 1
        d += 1

    return contador

assert contar_divisores(1) == 1
assert contar_divisores(7) == 2
assert contar_divisores(10) == 4
```

**Exemplo: contar os divisores de 10**

|   d | 10 % d == 0 | contador após iteração |
| --: | ----------- | ---------------------: |
|   1 | True        |                      1 |
|   2 | True        |                      2 |
|   3 | False       |                      2 |
|   4 | False       |                      2 |
|   5 | True        |                      3 |
|   6 | False       |                      3 |
|   7 | False       |                      3 |
|   8 | False       |                      3 |
|   9 | False       |                      3 |
|  10 | True        |                      4 |

O contador só aumenta quando encontramos um divisor. O candidato d deve aumentar **em todas as iterações**, independentemente do resultado do `if`.

### Somar divisores próprios

Os divisores próprios de um inteiro positivo são todos os seus divisores positivos, excluindo o próprio número.

```python
def soma_divisores_proprios(n: int) -> int:
    if n <= 0:
        raise ValueError("n tem de ser positivo")

    d = 1
    total = 0

    while d < n:
        if e_divisor(d, n):
            total += d
        d += 1

    return total

assert soma_divisores_proprios(1) == 0
assert soma_divisores_proprios(10) == 8   # 1 + 2 + 5
assert soma_divisores_proprios(12) == 16  # 1 + 2 + 3 + 4 + 6
```

|                                | contar_divisores        | soma_divisores_proprios     |
| ------------------------------ | ----------------------- | --------------------------- |
| Candidatos                     | 1 até n                 | 1 até n - 1                 |
| Condição                       | `d <= n`                | `d < n`                     |
| Acumulador                     | contador                | total                       |
| Atualização quando d é divisor | `contador += 1`         | `total += d`                |
| Resultado                      | Quantidade de divisores | Soma dos divisores próprios |

As duas funções utilizam ciclos semelhantes, mas os seus contratos são diferentes.

---

## Afetação paralela e Fibonacci

### Afetação paralela

A afetação paralela calcula primeiro os valores do lado direito e só depois efetua as afetações do lado esquerdo.

```python
a, b = 5, 8
a, b = b, a + b

assert a == 8
assert b == 13
```

Não é equivalente a escrever:

```python
a, b = 5, 8
a = b
b = a + b

assert a == 8
assert b == 16
```

Na segunda versão, a soma utiliza o novo valor de a. Esta diferença é especialmente importante quando desenvolvemos algoritmos que atualizam várias variáveis em conjunto.

### Sequência de Fibonacci

A sequência de Fibonacci começa com:

```text
F0 = 0
F1 = 1
Fn+2 = Fn + Fn+1
```

Os primeiros termos são 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...

Para calcular um termo, não precisamos de guardar todos os anteriores. Basta guardar dois termos consecutivos.

```python
def fibonacci(n: int) -> int:
    if n < 0:
        raise ValueError("O índice tem de ser não negativo")

    i = 0
    a, b = 0, 1

    while i < n:
        a, b = b, a + b
        i += 1

    return a

assert fibonacci(0) == 0
assert fibonacci(1) == 1
assert fibonacci(5) == 5
assert fibonacci(7) == 13
```

**Trace de fibonacci(5)**

| Momento        |   i | a (Fi) | b (Fi+1) |
| -------------- | --: | -----: | -------: |
| Estado inicial |   0 |      0 |        1 |
| 1.ª iteração   |   1 |      1 |        1 |
| 2.ª iteração   |   2 |      1 |        2 |
| 3.ª iteração   |   3 |      2 |        3 |
| 4.ª iteração   |   4 |      3 |        5 |
| 5.ª iteração   |   5 |      5 |        8 |

Quando i chega a n, a variável a contém exatamente Fn. Se devolvêssemos b, a função devolveria Fn+1, ou seja, o termo seguinte.

---

## Invariantes e terminação

Ao desenvolver um ciclo, não basta obter o resultado correto para alguns exemplos. Devemos compreender por que razão funciona para todas as entradas previstas no contrato e por que razão termina.

### Invariante

Um **invariante** é uma propriedade que se mantém verdadeira sempre que a condição do ciclo é avaliada.

Consideremos novamente:

```python
def soma_ate_invariante(n: int) -> int:
    i = 1
    total = 0

    while i <= n:
        total += i
        i += 1

    return total

assert soma_ate_invariante(4) == 10
```

O invariante é: antes de cada iteração, total contém a soma dos inteiros de 1 até i - 1.

- **Inicialização:** i = 1 e total = 0. Ainda não somámos nenhum inteiro.
- **Preservação:** adicionamos i a total e incrementamos i. O acumulador passa a representar a soma dos valores anteriores ao novo i.
- **Conclusão:** quando i = n + 1, o invariante garante que total contém a soma de 1 a n.

Um invariante não significa que as variáveis não mudam. Significa que a relação entre os valores necessários se mantém válida.

### Terminação

Para justificar que um ciclo termina, podemos identificar uma quantidade inteira não negativa que diminui em cada iteração em que o ciclo executa.

Na soma anterior, o número de valores por processar é `n - i + 1`, enquanto i <= n. A cada incremento de i, diminui uma unidade até chegar a zero.

| Algoritmo              | Invariante                                | Medida de progresso |
| ---------------------- | ----------------------------------------- | ------------------- |
| Soma de 1 até n        | total é a soma dos valores anteriores a i | n - i + 1           |
| Contagem de algarismos | quantidade conta os algarismos removidos  | n, enquanto n > 0   |
| Fibonacci              | a = Fi e b = Fi+1                         | n - i               |
| Contagem de divisores  | contador conta os divisores menores que d | n - d + 1           |

A preservação do invariante ajuda a justificar a correção do resultado; a medida de progresso ajuda a justificar a terminação. São questões diferentes.

### Como desenhar um ciclo

1. Definir o resultado pretendido e o domínio das entradas.
2. Escolher as variáveis necessárias e dar significado a cada uma.
3. Inicializá-las de acordo com esse significado.
4. Escolher a condição que distingue o trabalho por fazer do trabalho concluído.
5. Atualizar o acumulador e o estado de progresso, preservando o invariante.
6. Verificar por que razão o ciclo termina.
7. Determinar que valor deve ser devolvido depois do ciclo.

---

## Algoritmos numéricos

### Máximo divisor comum — algoritmo de Euclides

O **MDC** de dois inteiros positivos é o maior inteiro que divide ambos.

O algoritmo de Euclides utiliza a relação:

```text
mdc(a, b) = mdc(b, a % b), para b > 0
```

Repetimos a transformação até o segundo valor ser zero. Nessa altura, o primeiro valor é o MDC.

```python
def mdc(a: int, b: int) -> int:
    # Aceita inteiros não negativos, não sendo ambos zero.
    if a < 0 or b < 0 or (a == 0 and b == 0):
        raise ValueError("Argumentos inválidos")

    while b != 0:
        a, b = b, a % b

    return a

assert mdc(84, 30) == 6
assert mdc(30, 84) == 6
assert mdc(18, 0) == 18
assert mdc(0, 18) == 18
```

**Trace de mdc(84, 30)**

| a antes | b antes | a % b | Novo par (a, b) |
| ------: | ------: | ----: | --------------- |
|      84 |      30 |    24 | (30, 24)        |
|      30 |      24 |     6 | (24, 6)         |
|      24 |       6 |     0 | (6, 0)          |

Quando b chega a zero, devolvemos 6. O resto é sempre inferior ao divisor positivo, pelo que o segundo valor diminui até zero. A afetação paralela garante que o resto é calculado com os valores anteriores de a e b.

### Sequência de Collatz

Partindo de um inteiro positivo n:

- Se n for par, substituímo-lo por n // 2.
- Se n for ímpar, substituímo-lo por 3 * n + 1.
- Repetimos até chegar a 1.

**Exemplo:** partindo de 10, obtemos 10 → 5 → 16 → 8 → 4 → 2 → 1.

```python
def passos_collatz(n: int) -> int:
    if n <= 0:
        raise ValueError("n tem de ser positivo")

    passos = 0

    while n != 1:
        if n % 2 == 0:
            n //= 2
        else:
            n = 3 * n + 1
        passos += 1

    return passos

assert passos_collatz(1) == 0
assert passos_collatz(10) == 6
assert passos_collatz(4) == 2
```

A variável passos conta o número de transformações, não o número de termos da sequência.

> Ao contrário dos exemplos anteriores, não existe uma prova geral conhecida de que a sequência de Collatz chega sempre a 1 para qualquer inteiro positivo. Testar muitos valores não demonstra a terminação para todas as entradas.

### Aproximação da raiz quadrada por bisseção

Pretendemos calcular uma aproximação de sqrt(n), para n não negativo, sem utilizar `math.sqrt()`.

Começamos com um intervalo que contém a raiz. Para n não negativo podemos utilizar:

- `baixo = 0.0`
- `alto = max(1.0, n)`

Calculamos o ponto médio do intervalo e comparamos o seu quadrado com n:

- Se meio² for inferior a n, a raiz está acima de meio.
- Caso contrário, a raiz está em meio ou abaixo de meio.

Repetimos até que a largura do intervalo seja inferior ou igual à tolerância eps.

```python
def raiz_bissecao(n: float, eps: float) -> float:
    if not math.isfinite(n) or not math.isfinite(eps) or n < 0 or eps <= 0:
        raise ValueError("n deve ser finito e não negativo; eps positivo e finito")
    if n == 0:
        return 0.0

    baixo = 0.0
    alto = max(1.0, n)

    while alto - baixo > eps:
        meio = baixo + (alto - baixo) / 2

        if meio == baixo or meio == alto:
            # O intervalo já não pode ser reduzido com a precisão de float.
            raise ValueError("Tolerância inferior à precisão disponível")

        if meio * meio < n:
            baixo = meio
        else:
            alto = meio

    return baixo + (alto - baixo) / 2

assert abs(raiz_bissecao(5, 0.001) - math.sqrt(5)) <= 0.001
assert abs(raiz_bissecao(16, 0.01) - 4) <= 0.01
assert raiz_bissecao(0, 0.01) == 0.0
```

**Exemplo: primeiros passos para n = 5**

| baixo | alto |   meio |      meio² | Novo intervalo |
| ----: | ---: | -----: | ---------: | -------------- |
|     0 |    5 |    2.5 |       6.25 | [0, 2.5]       |
|     0 |  2.5 |   1.25 |     1.5625 | [1.25, 2.5]    |
|  1.25 |  2.5 |  1.875 |   3.515625 | [1.875, 2.5]   |
| 1.875 |  2.5 | 2.1875 | 4.78515625 | [2.1875, 2.5]  |

O processo continua a reduzir o intervalo em torno da raiz.

**Invariante:** em aritmética exata, o intervalo [baixo, alto] contém sempre a raiz.

**Progresso:** a largura do intervalo é aproximadamente reduzida para metade em cada iteração. Com floats, uma tolerância demasiado pequena pode impedir que os limites continuem a mudar; por isso, a implementação deteta esse caso. Para valores extremos de vírgula flutuante, a precisão numérica limita a garantia matemática.

---

## Decomposição de funções iterativas

Uma função é especialmente útil quando representa um cálculo completo e reutilizável. Não é necessário transformar cada pequena expressão numa função.

Consideremos uma função que determina se um inteiro positivo é perfeito, isto é, igual à soma dos seus divisores próprios.

```python
def e_perfeito(n: int) -> bool:
    if n <= 0:
        return False

    return soma_divisores_proprios(n) == n

assert e_perfeito(6)
assert e_perfeito(28)
assert not e_perfeito(10)
```

A função `e_perfeito` reutiliza um cálculo completo já implementado. Por sua vez, `soma_divisores_proprios` utiliza `e_divisor` para decidir quais os candidatos que contribuem para a soma.

```text
e_perfeito
    |
    v
soma_divisores_proprios
    |
    v
e_divisor
```

Vantagens:

- Não repetimos ciclos que já foram implementados.
- Cada cálculo possui uma responsabilidade clara.
- Podemos testar e corrigir cada função separadamente.
- O programa principal não precisa de conhecer os detalhes internos do ciclo.

### Posição do return

Um erro frequente consiste em colocar o `return` dentro de um ciclo que ainda não terminou.

**Versão incorreta**

```python
def soma_errada(n: int) -> int:
    total = 0
    i = 1

    while i <= n:
        total += i
        i += 1
        return total

    return total

assert soma_errada(4) == 1
```

A função termina logo na primeira iteração. Para obter a soma completa, o `return` deve ficar depois do ciclo.

**Versão correta**

```python
def soma_correta(n: int) -> int:
    total = 0
    i = 1

    while i <= n:
        total += i
        i += 1

    return total

assert soma_correta(4) == 10
```

Não significa que nunca devemos utilizar `return` dentro de um ciclo. Se o objetivo for procurar um resultado e parar assim que o encontramos, um retorno antecipado pode ser apropriado. Depende do contrato da função.

---

## Erros comuns

| Erro                                       | Consequência                                  | Como corrigir                                       |
| ------------------------------------------ | --------------------------------------------- | --------------------------------------------------- |
| Confundir `print` com `return`             | O resultado não pode ser reutilizado.         | Devolver valores nos cálculos.                      |
| Acumulador não inicializado                | NameError.                                    | Inicializar antes do ciclo.                         |
| Produto inicializado em 0                  | O produto é sempre 0.                         | Começar em 1.                                       |
| Não atualizar o contador                   | Possível ciclo infinito.                      | Atualizar o estado em cada caminho.                 |
| Incrementar na direção errada              | O ciclo pode não terminar.                    | Garantir progresso para a condição falsa.           |
| Usar a fronteira errada                    | Falta ou sobra uma iteração.                  | Testar valores nos limites.                         |
| Colocar `return` demasiado cedo            | Termina a função antes de concluir o cálculo. | Devolver depois do ciclo, quando necessário.        |
| Atualizar várias variáveis em ordem errada | Utilização de valores já alterados.           | Utilizar afetação paralela ou variáveis auxiliares. |
| Não validar um divisor zero                | ZeroDivisionError.                            | Validar antes da operação.                          |

### Ciclos infinitos

Este exemplo nunca altera a variável usada na condição:

```text
i = 1
while i <= 5:
    print(i)
```

A condição mantém-se verdadeira. Acrescentar um incremento dentro do corpo resolve o problema.

Também devemos evitar atualizar o estado apenas dentro de um ramo que pode não ser executado:

```text
d = 1
while d <= n:
    if n % d == 0:
        contador += 1
        d += 1
```

Se encontrarmos um valor de d que não divide n, o contador d deixa de avançar. A atualização de d deve ficar fora do `if`, mas dentro do ciclo.

### Depuração e testes

Para verificar uma função com ciclo, é particularmente importante testar:

- Zero iterações, quando a entrada o permite.
- Uma única iteração.
- Várias iterações.
- Valores de fronteira.
- Casos inválidos previstos no contrato.

Podemos também colocar temporariamente um `print()` dentro do ciclo para acompanhar as variáveis.

```python
def soma_com_trace(n: int) -> int:
    i = 1
    total = 0

    while i <= n:
        print(f"Antes: i={i}, total={total}")
        total += i
        i += 1

    return total

soma_com_trace(3)
# Antes: i=1, total=0
# Antes: i=2, total=1
# Antes: i=3, total=3
```

A mensagem de erro de Python indica o tipo de problema e geralmente a linha onde foi detetado. Em caso de dúvida sobre a lógica, utiliza valores pequenos e constrói uma tabela de memória.

---

## Exercícios de revisão

Tenta resolver os exercícios antes de abrir as soluções.

### Exercício 1 — Funções e alternativas

Escreve uma função `menor3(a, b, c)` que devolve o menor de três números sem utilizar `min()`.

<details>
<summary>Ver resolução</summary>

```python
def menor3(a: float, b: float, c: float) -> float:
    menor = a
    if b < menor:
        menor = b
    if c < menor:
        menor = c
    return menor

assert menor3(8, 3, 5) == 3
assert menor3(9, 9, 9) == 9
assert menor3(-3, -5, -1) == -5
```

Tal como no máximo de três valores, precisamos de comparar os dois candidatos restantes, mesmo se o primeiro já tiver alterado o resultado.

</details>

### Exercício 2 — Trace de um ciclo

O que é que o seguinte código imprime? Qual é o valor final de x e de total?

```python
x = 3
total = 0

while x < 30:
    total += x
    x *= 2

print(total)
```

<details>
<summary>Ver resolução</summary>

| x antes | total depois | x depois |
| ------: | -----------: | -------: |
|       3 |            3 |        6 |
|       6 |            9 |       12 |
|      12 |           21 |       24 |
|      24 |           45 |       48 |

A condição fica falsa quando x vale 48. O programa imprime 45.

</details>

### Exercício 3 — Acumuladores

Define uma função que devolve o produto dos números pares positivos que não excedem n, considerando n um inteiro não negativo. Se não existir nenhum par positivo, devolve 1.

<details>
<summary>Ver resolução</summary>

```python
def produto_pares(n: int) -> int:
    par = 2
    produto = 1

    while par <= n:
        produto *= par
        par += 2

    return produto

assert produto_pares(7) == 48
assert produto_pares(1) == 1
assert produto_pares(0) == 1
```

O valor inicial do produto é 1. O contador percorre 2, 4, 6, ... sem analisar os valores ímpares.

</details>

### Exercício 4 — Processamento de algarismos

Escreve uma função `contar_impares(n)` que conta os algarismos ímpares de um inteiro não negativo.

<details>
<summary>Ver resolução</summary>

```python
def contar_impares(n: int) -> int:
    contador = 0

    while n > 0:
        algarismo = n % 10
        if algarismo % 2 != 0:
            contador += 1
        n //= 10

    return contador

assert contar_impares(57382) == 3
assert contar_impares(246) == 0
assert contar_impares(0) == 0
```

Removemos o último algarismo em todas as iterações. O contador só é incrementado se esse algarismo for ímpar.

</details>

### Exercício 5 — Afetação paralela

Sem executar a função `fibonacci`, determina os valores de a e b quando n = 4. O que aconteceria se devolvesse b em vez de a?

<details>
<summary>Ver resolução</summary>

|   i |   a |   b |
| --: | --: | --: |
|   0 |   0 |   1 |
|   1 |   1 |   1 |
|   2 |   1 |   2 |
|   3 |   2 |   3 |
|   4 |   3 |   5 |

A função devolve 3, que corresponde a F4. Se devolvesse b, devolveria 5, que corresponde a F5.

</details>

### Exercício 6 — Divisores e decomposição

Pretende-se determinar se um número positivo é abundante, ou seja, se a soma dos seus divisores próprios é superior ao próprio número.

Utiliza as funções anteriormente definidas.

<details>
<summary>Ver resolução</summary>

```python
def e_abundante(n: int) -> bool:
    if n <= 0:
        return False
    return soma_divisores_proprios(n) > n

assert e_abundante(12)
assert not e_abundante(6)
assert not e_abundante(7)
```

Não precisamos de implementar novamente o ciclo de soma dos divisores: basta reutilizar a função e alterar a comparação.

</details>

### Exercício 7 — Algoritmo de Euclides

Constrói uma tabela de estado para `mdc(91, 35)`.

<details>
<summary>Ver resolução</summary>

|   a |   b | a % b |
| --: | --: | ----: |
|  91 |  35 |    21 |
|  35 |  21 |    14 |
|  21 |  14 |     7 |
|  14 |   7 |     0 |
|   7 |   0 |     — |

Quando b chega a zero, a vale 7. Logo, o MDC é 7.

</details>
