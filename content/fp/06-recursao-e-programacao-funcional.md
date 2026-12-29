---
title: Recursão e Programação Funcional
description: >-
  Recursão.
  Recursão com acumulador.
  Funções como valores.
  Map e filter.
  Expressões lambda.
  Compreensões.
  Funções-chave.
  Iteradores e geradores.
  Pipelines.
  Agregação de valores e reduce.
  Dos registos ao relatório.
  Âmbito e closures.
  Aplicação parcial.
  Decoradores.
  Memoização.
  Exercícios de revisão.
path: /fp/recursao-e-programacao-funcional
type: content
---

# Recursão e Programação Funcional

```toc

```

## Recursão

Uma função é **recursiva** quando a sua definição envolve uma chamada a si própria, diretamente ou através de outras funções. A recursão permite resolver um problema utilizando soluções de versões mais pequenas do mesmo problema.

Ao contrário de um ciclo `for` ou `while`, que repete instruções dentro da mesma chamada de função, uma solução recursiva cria novas chamadas à função.

### Caso base e caso recursivo

Uma definição recursiva deve considerar:

- **Caso base:** situação que é resolvida diretamente, sem nova chamada recursiva.
- **Caso recursivo (ou indutivo):** reduz o problema a uma versão menor, chama a função e utiliza o resultado, quando necessário.

Por exemplo, o fatorial de um inteiro não negativo é definido por:

- `0! = 1`
- `n! = n × (n - 1)!`, se `n > 0`.

### Fatorial recursivo

```python
def factorial(n: int) -> int:
    if n < 0:
        raise ValueError("O número deve ser não negativo")
    if n == 0:
        return 1
    return n * factorial(n - 1)


assert factorial(0) == 1
assert factorial(5) == 120
```

Quando `n` é maior do que zero, calculamos o produto de `n` pelo fatorial de `n - 1`. Como n diminui a cada chamada, acaba por atingir 0, o caso base.

### Trace de execução

Para percebermos como é calculado `factorial(5)`, podemos separar as chamadas em duas fases: descida até ao caso base e retorno dos resultados.

**Chamadas:**

```text
factorial(5)
  5 * factorial(4)
      4 * factorial(3)
          3 * factorial(2)
              2 * factorial(1)
                  1 * factorial(0)
                      1
```

**Retornos:**

| Chamada        |    Resultado |
| -------------- | -----------: |
| `factorial(0)` |            1 |
| `factorial(1)` |    1 × 1 = 1 |
| `factorial(2)` |    2 × 1 = 2 |
| `factorial(3)` |    3 × 2 = 6 |
| `factorial(4)` |   4 × 6 = 24 |
| `factorial(5)` | 5 × 24 = 120 |

A multiplicação por 5 fica pendente enquanto se calcula `factorial(4)`, e assim sucessivamente. Só quando chegamos ao caso base conseguimos começar a devolver os resultados.

### Pilha de chamadas (Call Stack)

Cada chamada de função possui o seu próprio **registo de ativação**, que inclui os seus argumentos, variáveis locais e informação necessária para retomar a execução.

As chamadas são organizadas numa pilha (LIFO): a última chamada a entrar é a primeira a terminar.

No momento em que a chamada `factorial(0)` é executada, temos:

```text
Topo   | factorial(0) |  n = 0
       | factorial(1) |  n = 1
       | factorial(2) |  n = 2
       | factorial(3) |  n = 3
       | factorial(4) |  n = 4
Base   | factorial(5) |  n = 5
```

Existem seis chamadas de `factorial` ativas. Quando uma termina, o seu registo deixa a pilha e a anterior pode prosseguir.

Em Python, a profundidade da recursão é limitada. Se houver demasiadas chamadas aninhadas, é normalmente lançada uma exceção `RecursionError`. O limite predefinido costuma ser próximo de 1000, mas pode variar.

### Recursão vs iteração

O fatorial pode também ser calculado sem recursão:

```python
def factorial_iter(n: int) -> int:
    if n < 0:
        raise ValueError("O número deve ser não negativo")
    resultado = 1
    for valor in range(1, n + 1):
        resultado *= valor
    return resultado


assert factorial_iter(5) == factorial(5) == 120
```

| Característica                 | Recursiva                | Iterativa        |
| ------------------------------ | ------------------------ | ---------------- |
| Repetição                      | Chamadas a funções       | Ciclos           |
| Trabalho (número de operações) | `O(n)`                   | `O(n)`           |
| Espaço auxiliar                | `O(n)` registos na pilha | `O(1)` variáveis |

Tal como no capítulo anterior, utilizamos os custos de forma informal, contabilizando operações e registos, sem considerar o crescimento do número de bits dos inteiros.

### Como garantir a terminação?

Devemos identificar uma quantidade inteira não negativa que diminua sempre a cada chamada (por exemplo, um contador, o comprimento de uma lista ou o número de posições de um intervalo).

Para `factorial(n)`, essa quantidade é `n`. O caso base é alcançado quando `n == 0`.

Erros comuns:

- Não definir um caso base.
- Escolher um caso base que não pode ser alcançado.
- Efetuar a chamada recursiva sem reduzir o problema.
- Esquecer o `return` e perder o resultado da chamada seguinte.
- Usar recursão demasiado profunda quando um ciclo é suficiente.

Por exemplo, em `return n * factorial(n)`, o argumento não diminui. Mesmo que exista um caso base `n == 0`, a chamada com `n > 0` nunca lá chega.

### Algoritmo de Euclides

Podemos calcular o máximo divisor comum utilizando a relação `mdc(a, b) = mdc(b, a % b)` quando b é diferente de zero.

```python
def gcd(a: int, b: int) -> int:
    if b == 0:
        return abs(a)
    return gcd(b, a % b)


assert gcd(84, 30) == 6
```

Para argumentos não negativos, o segundo argumento diminui em cada chamada até chegar a zero:

```text
gcd(84, 30)
  gcd(30, 24)
    gcd(24, 6)
      gcd(6, 0)
      -> 6
```

O caso base devolve o máximo divisor comum. Não existe uma operação pendente sobre o resultado da chamada recursiva neste exemplo.

### Potência recursiva

Para calcular `base ** exp`, sem utilizar o operador `**`, considerando um expoente inteiro não negativo:

```python
def power(base: int, exp: int) -> int:
    if exp < 0:
        raise ValueError("Expoente negativo")
    if exp == 0:
        return 1
    return base * power(base, exp - 1)


assert power(2, 5) == 32
assert power(7, 0) == 1
```

`power(2, 5)` realiza seis chamadas, incluindo o caso base, e cinco multiplicações. O custo é `O(exp)` em número de operações.

### Recursão sobre strings

Como uma string é uma sequência, podemos separar o primeiro carácter (`s[0]`) do restante conteúdo (`s[1:]`).

**Exemplo: contar ocorrências de um carácter**

```python
def count_char(s: str, c: str) -> int:
    if s == "":
        return 0
    atual = 1 if s[0] == c else 0
    return atual + count_char(s[1:], c)


assert count_char("banana", "a") == 3
assert count_char("banana", "x") == 0
```

O contrato exige que `c` seja um único carácter. O caso base é a string vazia. No caso recursivo, contamos o carácter atual e somamos o resultado obtido para a restante string.

**Exemplo: inverter uma string**

```python
def reverse_string(s: str) -> str:
    if s == "":
        return ""
    return reverse_string(s[1:]) + s[0]


assert reverse_string("gato") == "otag"
```

O número de chamadas cresce linearmente com o comprimento da string, mas operações como slicing e concatenação criam novas strings. Não devemos confundir número de chamadas com o custo total: estas versões podem realizar `O(n²)` de trabalho de cópia.

### Recursão sobre listas

Uma lista também pode ser vista como um primeiro elemento e uma lista com os restantes elementos.

**Exemplo: somar uma lista de inteiros**

```python
def recursive_sum(values: list[int]) -> int:
    if not values:
        return 0
    return values[0] + recursive_sum(values[1:])


assert recursive_sum([4, 7, 2]) == 13
assert recursive_sum([]) == 0
```

**Exemplo: achatar uma lista de listas**

Achatar (_flatten_) consiste em remover um nível de agrupamento, mantendo os elementos pela ordem original.

```python
def flatten_once(groups: list[list[int]]) -> list[int]:
    if not groups:
        return []
    return groups[0] + flatten_once(groups[1:])


assert flatten_once([[2, 5], [], [8, 9], [4]]) == [2, 5, 8, 9, 4]
```

As listas são concatenadas com `+`, que cria uma lista nova. A lista original não é modificada.

### Sequência de Fibonacci

Cada termo da sequência de Fibonacci corresponde à soma dos dois termos anteriores:

```text
Posição:  0  1  2  3  4  5  6  7  8
Valor:    0  1  1  2  3  5  8  13 21
```

- `F(0) = 0`
- `F(1) = 1`
- `F(n) = F(n - 1) + F(n - 2)`, para n ≥ 2.

```python
def fib(n: int) -> int:
    if n < 0:
        raise ValueError("Índice negativo")
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)


assert fib(6) == 8
```

Ao contrário do fatorial, temos duas chamadas recursivas por passo, pelo que o mesmo subproblema pode ser resolvido diversas vezes.

```text
                fib(4)
              /        \
          fib(3)       fib(2)
          /    \       /    \
      fib(2)  fib(1) fib(1) fib(0)
      /    \
   fib(1) fib(0)
```

`fib(2)` é calculado duas vezes e `fib(1)` três vezes. Quanto maior for n, mais trabalho repetido teremos. O custo temporal é exponencial (limitado superiormente por `O(2^n)`), embora a profundidade máxima da pilha cresça apenas linearmente.

**Versão iterativa:**

```python
def fib_iter(n: int) -> int:
    if n < 0:
        raise ValueError("Índice negativo")
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


assert fib_iter(6) == fib(6) == 8
assert fib_iter(0) == 0
```

A versão iterativa utiliza apenas os dois valores necessários para calcular o termo seguinte, com `O(n)` adições e um número constante de variáveis.

Outra solução é guardar os resultados anteriormente calculados, através de uma cache. Esta técnica chama-se **memoização** e será aprofundada no fim deste capítulo.

### Pesquisa binária recursiva

A pesquisa binária estudada no capítulo anterior pode ser implementada recursivamente. Em vez de atualizar os limites num ciclo, a função chama-se novamente com um intervalo mais pequeno.

```python
def binary_search_rec(values: list[int], target: int,
                      lo: int, hi: int) -> int:
    if lo > hi:
        return -1
    mid = (lo + hi) // 2
    if values[mid] == target:
        return mid
    if values[mid] < target:
        return binary_search_rec(values, target, mid + 1, hi)
    return binary_search_rec(values, target, lo, mid - 1)


valores = [2, 6, 10, 15, 21, 28, 36]
assert binary_search_rec(valores, 28, 0, len(valores) - 1) == 5
assert binary_search_rec(valores, 7, 0, len(valores) - 1) == -1
assert binary_search_rec([], 7, 0, -1) == -1
```

Nesta versão, seguindo a convenção do exemplo da teórica de recursão, devolvemos `-1` quando o valor não existe. Na versão do capítulo anterior devolvíamos `None`. O importante é cumprir o contrato escolhido e tratar corretamente a ausência (em Python, `-1` também é um índice válido para o último elemento de uma lista).

| Chamada | Intervalo | mid | Valor | Ação               |
| ------- | --------- | --: | ----: | ------------------ |
| 1       | 0..6      |   3 |    15 | Procurar à direita |
| 2       | 4..6      |   5 |    28 | Devolver 5         |

O custo temporal é `O(log n)` e o espaço auxiliar é `O(log n)` chamadas na pilha, porque a lista é passada por referência e o intervalo é reduzido aproximadamente a metade sem copiar os seus elementos.

### Torre de Hanói

O problema da Torre de Hanói consiste em transferir n discos, inicialmente empilhados por ordem de tamanho, de um pino de origem para um pino de destino, utilizando um terceiro pino como auxiliar.

Regras:

- Só se pode movimentar um disco de cada vez.
- Apenas se pode mover o disco do topo de um pino.
- Nunca podemos colocar um disco maior sobre um disco menor.

A solução recursiva consiste em:

1. Mover os n − 1 discos superiores da origem para o pino auxiliar.
2. Mover o disco maior da origem para o destino.
3. Mover os n − 1 discos que estão no auxiliar para o destino.

Quando n é zero, não há nenhum disco para mover.

```python
def hanoi(n: int, origem: str, destino: str, auxiliar: str) -> None:
    if n < 0:
        raise ValueError("Número de discos inválido")
    if n == 0:
        return
    hanoi(n - 1, origem, auxiliar, destino)
    print(f"{origem} -> {destino}")
    hanoi(n - 1, auxiliar, destino, origem)


hanoi(3, "P", "R", "Q")
```

Resultado:

```text
P -> R
P -> Q
R -> Q
P -> R
Q -> P
Q -> R
P -> R
```

As duas chamadas recursivas trocam a função dos pinos. O primeiro passo utiliza o destino original como auxiliar, enquanto o terceiro utiliza a origem original como auxiliar.

| Discos | Movimentos mínimos |
| -----: | -----------------: |
|      0 |                  0 |
|      1 |                  1 |
|      2 |                  3 |
|      3 |                  7 |
|      4 |                 15 |
|      5 |                 31 |

O número de movimentos satisfaz `T(n) = 2 × T(n - 1) + 1`, com `T(0) = 0`. Daí resulta `T(n) = 2^n - 1`, pelo que o número de movimentos tem crescimento exponencial. Ao imprimir diretamente os movimentos, a pilha utiliza `O(n)` registos de ativação.

## Recursão com acumulador

Um **acumulador** guarda um resultado parcial que é atualizado à medida que o problema vai sendo resolvido.

Na versão normal do fatorial, o produto só é calculado após o retorno da chamada recursiva. Com um acumulador, calculamos a multiplicação antes de chamar novamente a função.

```python
def factorial_acc(n: int, acc: int = 1) -> int:
    if n < 0:
        raise ValueError("O número deve ser não negativo")
    if n == 0:
        return acc
    return factorial_acc(n - 1, n * acc)


assert factorial_acc(5) == 120
```

Trace de `factorial_acc(5)`:

| Chamada   |   n | acc |
| --------- | --: | --: |
| Inicial   |   5 |   1 |
| 2         |   4 |   5 |
| 3         |   3 |  20 |
| 4         |   2 |  60 |
| 5         |   1 | 120 |
| Caso base |   0 | 120 |

O resultado está diretamente disponível no caso base. Não existem multiplicações pendentes depois do retorno da chamada recursiva.

### Recursão de cauda (Tail Recursion)

Quando a chamada recursiva é a última operação que a função necessita de executar, chamamos-lhe **recursão de cauda**.

```text
return n * factorial(n - 1)       Não é recursão de cauda.
return factorial_acc(n - 1, acc*n)   É recursão de cauda.
```

Algumas linguagens conseguem otimizar chamadas de cauda e reutilizar registos da pilha. Python não garante essa otimização e, em particular, CPython continua a criar registos para cada chamada. Por isso, a versão com acumulador também utiliza `O(n)` de espaço na pilha.

**Exemplo: soma recursiva com acumulador e índice**

```python
def sum_acc(values: list[int], i: int = 0, acc: int = 0) -> int:
    if i == len(values):
        return acc
    return sum_acc(values, i + 1, acc + values[i])


assert sum_acc([6, 8, 3]) == 17
```

Utilizar um índice evita criar uma cópia da lista através de `values[1:]` a cada chamada. Ainda assim, existe uma chamada por elemento.

### Recursão sobre estruturas aninhadas

Consideremos uma lista em que os seus elementos podem ser valores ou outras listas, que também podem conter listas.

A estrutura é naturalmente recursiva e podemos seguir a mesma lógica para a percorrer.

```python
def flatten_nested(values: list) -> list:
    if not values:
        return []
    head, tail = values[0], values[1:]
    if isinstance(head, list):
        return flatten_nested(head) + flatten_nested(tail)
    return [head] + flatten_nested(tail)


assert flatten_nested([3, [5, [7, 8]], [], 9]) == [3, 5, 7, 8, 9]
```

- Se a lista estiver vazia, devolvemos uma lista vazia.
- Se o primeiro elemento for uma lista, achatamos recursivamente essa lista e os elementos restantes.
- Caso contrário, guardamos o primeiro elemento e continuamos a percorrer o resto.

Assumimos listas finitas e sem referências circulares. As cópias resultantes de slicing e concatenação podem tornar esta solução mais dispendiosa em estruturas grandes.

### Antes e depois da chamada recursiva

É importante distinguir operações que são efetuadas na descida das que são efetuadas no regresso.

```python
def percurso(n: int) -> None:
    print("Entrada", n)
    if n == 0:
        print("Base")
    else:
        percurso(n - 1)
    print("Saída", n)


percurso(3)
```

Resultado:

```text
Entrada 3
Entrada 2
Entrada 1
Entrada 0
Base
Saída 0
Saída 1
Saída 2
Saída 3
```

As mensagens `Entrada` são impressas antes das chamadas recursivas; `Saída` só é impressa quando a chamada interna termina. Por isso, os números aparecem pela ordem inversa na segunda parte.

## Funções como valores

Em Python, uma função é um **objeto** que pode ser guardado numa variável, colocado numa lista ou dicionário, recebido como argumento ou devolvido como resultado de outra função.

Esta característica permite separar o percurso de uma coleção da operação que queremos realizar sobre os seus elementos.

### Valor-função vs chamada da função

```python
def dobro(x: int) -> int:
    return 2 * x


f = dobro
resultado = dobro(7)

assert f is dobro
assert f(7) == 14
assert resultado == 14
```

| Expressão      | Significado                            |
| -------------- | -------------------------------------- |
| `dobro`        | Referência à função.                   |
| `dobro(7)`     | Chamada à função, cujo resultado é 14. |
| `f = dobro`    | f fica associado à mesma função.       |
| `f = dobro(7)` | f fica associado ao inteiro 14.        |

Se quisermos passar uma função a outra função, normalmente devemos usar o seu nome sem parênteses.

### Coleções de funções

```python
def triplo(x: int) -> int:
    return 3 * x


operacoes = [dobro, triplo, abs]
resultados = [op(-4) for op in operacoes]
assert resultados == [-8, -12, 4]
```

A lista `operacoes` contém as funções e não os resultados das chamadas. Podemos escolher quando e com que argumentos cada uma será utilizada.

Também podemos utilizar um dicionário de funções para escolher dinamicamente uma operação.

```python
def adiciona(a, b):
    return a + b


def multiplica(a, b):
    return a * b


def divide(a, b):
    return a / b


tabela = {"+": adiciona, "*": multiplica, "/": divide}


def calcula(operador, a, b):
    if operador not in tabela:
        raise ValueError("Operador desconhecido")
    return tabela[operador](a, b)


assert calcula("*", 6, 4) == 24
assert calcula("/", 12, 3) == 4
```

`tabela[operador]` obtém a função correspondente e `(a, b)` chama essa função. A divisão por zero continua a provocar `ZeroDivisionError`.

### Funções de ordem superior

Uma função de ordem superior recebe outra função como argumento e/ou devolve uma função como resultado.

```python
def aplica(f, x):
    return f(x)


assert aplica(dobro, 5) == 10
assert aplica(abs, -8) == 8
```

O contrato de `aplica` exige que `f` seja chamável com o argumento `x`. Ou seja, não é suficiente que f seja uma função: essa função também deve aceitar os argumentos que lhe vão ser passados.

Podemos explicitar o contrato com `Callable`, de `collections.abc`:

```python
from collections.abc import Callable


def aplica_int(f: Callable[[int], int], x: int) -> int:
    return f(x)


assert aplica_int(triplo, 4) == 12
```

`Callable[[int], int]` descreve uma função que aceita um inteiro e devolve um inteiro. A anotação auxilia a análise de tipos, mas não valida automaticamente os argumentos durante a execução.

## Map e filter

### Transformar todos os elementos: map

A operação **map** aplica a mesma função a cada elemento de um iterável, produzindo os respetivos resultados sem alterar diretamente os elementos da coleção original. A função usada na transformação pode, contudo, ter efeitos secundários.

Podemos implementar uma versão que devolve uma lista:

```python
def meu_map(f, dados):
    resultado = []
    for x in dados:
        resultado.append(f(x))
    return resultado


assert meu_map(dobro, [2, 4, 7]) == [4, 8, 14]
assert meu_map(abs, [-5, 3, -1]) == [5, 3, 1]
```

Embora o percurso seja igual, podemos escolher uma operação diferente sem alterar o ciclo.

O `map` de Python tem a seguinte forma: `map(funcao, iteravel)`.

```python
numeros = [2, 4, 7]
transformados = map(dobro, numeros)
assert list(transformados) == [4, 8, 14]
assert list(transformados) == []
assert numeros == [2, 4, 7]
```

Em Python 3, `map` devolve um **iterador**, não uma lista. A transformação é efetuada à medida que os valores são pedidos. Quando consumimos o iterador até ao fim, temos de criar outro para voltar a percorrer os resultados, ou guardar a lista materializada.

### Selecionar elementos: filter

A operação **filter** conserva apenas os elementos que satisfazem uma condição.

Um **predicado** é uma função que responde a uma pergunta sobre um valor, normalmente devolvendo `True` ou `False`.

```python
def positivo(n: int) -> bool:
    return n > 0


def multiplo_de_tres(n: int) -> bool:
    return n % 3 == 0


assert positivo(8) is True
assert multiplo_de_tres(10) is False
```

Podemos implementar uma versão de filter que devolve uma lista:

```python
def meu_filter(pred, dados):
    resultado = []
    for x in dados:
        if pred(x):
            resultado.append(x)
    return resultado


assert meu_filter(positivo, [-3, 0, 4, -2, 7]) == [4, 7]
```

O `filter` de Python devolve um iterador e mantém os elementos originais cujo predicado é verdadeiro (ou possui valor de verdade verdadeiro).

```python
valores = [2, 3, 5, 6, 8, 9]
selecionados = filter(multiplo_de_tres, valores)
assert list(selecionados) == [3, 6, 9]
```

| Operação           | Função recebida          | Resultado                        |
| ------------------ | ------------------------ | -------------------------------- |
| `map(f, dados)`    | Transforma cada elemento | Um resultado por elemento        |
| `filter(p, dados)` | Testa cada elemento      | Apenas os elementos selecionados |

### Combinar map e filter

Podemos ligar várias operações para obter uma transformação mais complexa.

**Exemplo: calcular o dobro dos números positivos**

```python
dados = [-4, 2, 0, 5, -1, 8]
positivos = filter(positivo, dados)
dobros = map(dobro, positivos)
assert list(dobros) == [4, 10, 16]
```

```text
Dados     [-4, 2, 0, 5, -1, 8]
    | filter(positivo)
    v
Positivos [2, 5, 8]
    | map(dobro)
    v
Dobros    [4, 10, 16]
    | list(...)
    v
Resultado [4, 10, 16]
```

O esquema representa os valores que passam em cada etapa, mas não significa que são construídas listas intermédias. Como `map` e `filter` são iteradores, os valores podem avançar através das operações um de cada vez.

## Expressões lambda

Uma expressão **lambda** permite criar uma função anónima (sem nome definido através de `def`), normalmente utilizada para pequenas operações locais.

Sintaxe: `lambda parametros: expressao`.

```python
assert list(map(lambda x: x + 3, [1, 5, 9])) == [4, 8, 12]
assert list(filter(lambda x: x < 10, [5, 20, 8, 13])) == [5, 8]
```

O valor da expressão é devolvido automaticamente. Uma lambda pode receber vários argumentos, mas o corpo tem de ser uma única expressão (não um bloco de instruções).

```python
assert (lambda a, b: a + b)(5, 3) == 8
```

A expressão `lambda a, b: a + b` é equivalente, no cálculo que efetua, à seguinte função:

```python
def soma(a, b):
    return a + b


assert soma(5, 3) == 8
```

Utilizamos `def` quando a lógica é mais complexa, precisa de documentação ou merece um nome próprio. Utilizamos lambda para expressões curtas e localizadas, por exemplo, critérios de filtragem e ordenação.

### Exemplo: filtrar e transformar

Dada a lista `[1, 3, 4, 6, 7, 9]`, queremos os quadrados dos múltiplos de três.

```python
numeros = [1, 3, 4, 6, 7, 9]
resultado = list(map(lambda x: x * x,
                     filter(lambda x: x % 3 == 0, numeros)))
assert resultado == [9, 36, 81]
```

Primeiro, `filter` conserva os valores 3, 6 e 9. Depois, `map` calcula o quadrado de cada um. Finalmente, `list` consome o iterador.

## Compreensões

Uma **compreensão de lista** (_list comprehension_) permite construir uma lista a partir de um iterável, indicando a expressão a produzir e, opcionalmente, uma condição de seleção.

Sintaxe geral: `[expressao for elemento in iteravel if condicao]`.

```python
numeros = [1, 3, 4, 6, 7, 9]
quadrados = [x * x for x in numeros if x % 3 == 0]
assert quadrados == [9, 36, 81]
```

A mesma transformação pode ser escrita de três formas:

```python
# Ciclo explícito
res = []
for x in numeros:
    if x % 3 == 0:
        res.append(x * x)

# Map + filter
res_funcional = list(map(lambda x: x * x,
                         filter(lambda x: x % 3 == 0, numeros)))

# Compreensão
res_comp = [x * x for x in numeros if x % 3 == 0]

assert res == res_funcional == res_comp == [9, 36, 81]
```

A compreensão é especialmente útil quando existe uma transformação simples, eventualmente acompanhada de um filtro. O objetivo é melhorar a clareza, não reduzir o número de linhas a qualquer custo.

### Os dois usos de if numa compreensão

**Filtrar elementos:**

```python
notas = [15, 8, 19, 9, 12]
aprovadas = [n for n in notas if n >= 10]
assert aprovadas == [15, 19, 12]
```

O `if` aparece depois do `for`. Decide se cada elemento entra no resultado. Não utiliza `else`.

**Transformar condicionalmente:**

```python
estados = ["aprovado" if n >= 10 else "reprovado" for n in notas]
assert estados == ["aprovado", "reprovado", "aprovado", "reprovado", "aprovado"]
```

O `if ... else ...` aparece antes do `for` porque faz parte da expressão que produz um valor. Não elimina elementos; escolhe o valor a produzir.

Podemos até combinar ambos:

```python
notas = [15, -1, 8, 19, 25]
estados = ["aprovado" if n >= 10 else "reprovado"
           for n in notas if 0 <= n <= 20]
assert estados == ["aprovado", "reprovado", "aprovado"]
```

Primeiro são eliminadas as notas inválidas; para as restantes, é escolhido o estado correspondente.

### Compreensões de conjuntos e dicionários

Além das listas, também existem compreensões para conjuntos e dicionários.

```python
nomes = [" Marta ", "Bruno", "marta", " Inês "]
unicos = {nome.strip().lower() for nome in nomes}
assert unicos == {"marta", "bruno", "inês"}

quadrados = {n: n * n for n in range(1, 5)}
assert quadrados == {1: 1, 2: 4, 3: 9, 4: 16}
```

- Conjuntos: `{expressao for elemento in iteravel}`. Eliminam valores repetidos.
- Dicionários: `{chave: valor for elemento in iteravel}`. Uma chave repetida fica associada ao último valor produzido para essa chave.

## Funções-chave

As funções-chave (`key`) indicam como devemos comparar elementos ao ordenar uma coleção ou selecionar o seu mínimo/máximo.

```python
palavras = ["casa", "computador", "sol", "janela"]
assert sorted(palavras, key=len) == ["sol", "casa", "janela", "computador"]
assert max(palavras, key=len) == "computador"
```

A função `sorted` controla a ordenação; `len` fornece a chave usada para comparar as palavras. A operação `max` devolve o elemento original com a maior chave, não a chave em si.

### Chaves compostas

Os tuplos são comparados lexicograficamente: compara-se primeiro a primeira componente, depois a segunda caso a primeira seja igual, e assim sucessivamente.

```python
alunos = [("Marta", 17), ("Rui", 13), ("Beatriz", 17), ("Inês", 15)]

por_nota = sorted(alunos, key=lambda a: a[1])
assert por_nota == [("Rui", 13), ("Inês", 15), ("Marta", 17), ("Beatriz", 17)]

por_nota_nome = sorted(alunos, key=lambda a: (-a[1], a[0]))
assert por_nota_nome == [("Beatriz", 17), ("Marta", 17), ("Inês", 15), ("Rui", 13)]
```

A chave `(-a[1], a[0])` permite ordenar pela nota decrescente e, em caso de empate, pelo nome crescente. A nota é negada porque `sorted` ordena por ordem crescente por omissão.

Utilizar `reverse=True` sobre uma chave composta inverteria ambos os critérios, não apenas o primeiro.

O mesmo funciona com registos representados por dicionários:

```python
registos = [
    {"nome": "Marta", "nota": 17},
    {"nome": "Rui", "nota": 13},
    {"nome": "Beatriz", "nota": 17},
]
melhores = sorted(registos, key=lambda r: (-r["nota"], r["nome"]))
assert [r["nome"] for r in melhores] == ["Beatriz", "Marta", "Rui"]
```

## Iteradores e geradores

Um **iterável** é um objeto sobre o qual podemos iterar, como uma lista, um tuplo, uma string ou `range`.

Um **iterador** representa um percurso em progresso: produz o próximo elemento quando este é pedido. Quando termina, não volta automaticamente ao início.

```python
valores = [5, 8, 12]
it = iter(valores)
assert next(it) == 5
assert next(it) == 8
assert next(it) == 12
assert next(it, None) is None
```

A função `iter()` obtém um iterador e `next()` pede o próximo elemento. Se o iterador estiver esgotado, `next(it)` lança `StopIteration`; `next(it, valor_por_omissao)` devolve o valor por omissão.

Uma lista pode ser percorrida várias vezes, criando um novo iterador para cada percurso. Um gerador, um objeto `map` ou um objeto `filter` são iteradores de consumo único.

### Avaliação imediata e preguiçosa

Uma compreensão de lista produz todos os seus valores no momento em que é avaliada. Uma **expressão geradora** permite produzir os valores progressivamente quando são pedidos.

```python
def mostra_valor(x):
    print("Processar", x)
    return x * 2


lista = [mostra_valor(x) for x in [2, 4, 6]]
```

Ao criar a lista, são imediatamente impressas três mensagens e a lista contém `[4, 8, 12]`.

```python
gen = (mostra_valor(x) for x in [2, 4, 6])  # ainda não imprime mensagens
primeiro = next(gen)                      # imprime Processar 2
assert primeiro == 4
segundo = next(gen)                        # imprime Processar 4
assert segundo == 8
assert list(gen) == [12]                   # imprime Processar 6
assert list(gen) == []
```

A criação da expressão geradora não executa `mostra_valor` para todos os elementos. A expressão do iterável mais à esquerda é avaliada ao criar o gerador, mas as transformações e os filtros são executados durante o consumo.

| Compreensão de lista                            | Expressão geradora                                  |
| ----------------------------------------------- | --------------------------------------------------- |
| `[f(x) for x in dados]`                         | `(f(x) for x in dados)`                             |
| Materializa todos os resultados.                | Produz resultados a pedido.                         |
| Permite indexação e múltiplos percursos.        | É consumida progressivamente, sem indexação direta. |
| Guarda espaço para todos os valores produzidos. | Pode evitar armazenar os resultados intermédios.    |

Uma expressão geradora não cria automaticamente uma coleção de todos os valores. No entanto, pode manter referências aos dados originais e o seu consumidor pode acabar por materializar os resultados.

### Funções geradoras e yield

Uma **função geradora** é uma função que utiliza `yield` para produzir valores e suspender temporariamente a sua execução.

```python
def multiplos_de_cinco(n: int):
    i = 0
    while i < n:
        yield 5 * i
        i += 1


g = multiplos_de_cinco(3)
assert next(g) == 0
assert next(g) == 5
assert next(g) == 10
assert next(g, None) is None
```

Quando chamamos `multiplos_de_cinco(3)`, é criado um gerador. O corpo da função ainda não foi executado.

O primeiro `next(g)` inicializa i e executa as instruções até ao primeiro `yield`. A execução fica suspensa nessa instrução, mantendo os valores das suas variáveis locais.

| Pedido             | O que acontece                                | Valor devolvido |
| ------------------ | --------------------------------------------- | --------------- |
| Criar `g`          | Cria o gerador.                               | Objeto gerador  |
| Primeiro `next(g)` | Inicializa i = 0 e chega ao yield.            | 0               |
| Segundo `next(g)`  | Retoma, incrementa i para 1 e volta ao yield. | 5               |
| Terceiro `next(g)` | Retoma, incrementa i para 2 e volta ao yield. | 10              |
| `next(g, None)`    | i passa a 3 e o ciclo termina.                | `None`          |

### return vs yield

| `return`                                                  | `yield`                                                                      |
| --------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Termina a chamada da função.                              | Produz um valor e suspende a execução.                                       |
| Devolve um resultado ao chamador.                         | Entrega um elemento ao consumidor do gerador.                                |
| As instruções seguintes não são executadas nessa chamada. | As instruções seguintes podem ser executadas quando é pedido outro elemento. |

Numa função geradora, um `return` termina a iteração; não produz um novo elemento da sequência como `yield`.

Um ciclo `for` pede sucessivamente os valores ao iterador e trata automaticamente o fim da sequência.

```python
for valor in multiplos_de_cinco(3):
    print(valor)
# 0
# 5
# 10
```

### Parar cedo com next

Podemos procurar a primeira ocorrência que satisfaz uma condição sem construir uma lista de todos os candidatos.

```python
notas = [13, 16, 7, 18, 8]
primeira_negativa = next((n for n in notas if n < 10), None)
assert primeira_negativa == 7
assert next((n for n in [12, 14] if n < 10), None) is None
```

Neste exemplo, o gerador examina apenas as primeiras três notas. Assim que encontra 7, `next` termina. As notas 18 e 8 não são examinadas.

### Consumidores de iteráveis

| Consumidor            | Operação                                                      |
| --------------------- | ------------------------------------------------------------- |
| `next(it)`            | Pede o próximo valor.                                         |
| `list(it)`            | Consome todos os valores restantes e guarda-os numa lista.    |
| `sorted(it)`          | Consome todos os valores restantes e cria uma lista ordenada. |
| `sum(it)`             | Soma todos os valores restantes.                              |
| `min(it)` / `max(it)` | Determina o menor / maior valor.                              |
| `any(it)`             | Devolve `True` ao encontrar o primeiro valor verdadeiro.      |
| `all(it)`             | Devolve `False` ao encontrar o primeiro valor falso.          |

```python
assert sum(x * x for x in range(5)) == 30
assert any(n % 2 == 0 for n in [3, 5, 8, 9]) is True
assert all(n >= 0 for n in [1, 4, 6]) is True
assert any([]) is False
assert all([]) is True
```

`any` e `all` podem terminar antes de consumir todo o iterável. São úteis para testar condições sobre vários elementos ou aplicar vários predicados a um só elemento.

**Exemplo: validação de um código de estudante**

```python
def comeca_por_letra(codigo):
    return bool(codigo) and codigo[0].isalpha()


def tamanho_correto(codigo):
    return len(codigo) == 5


def termina_em_digitos(codigo):
    return codigo[1:].isdigit()


def codigo_valido(codigo):
    testes = [comeca_por_letra, tamanho_correto, termina_em_digitos]
    return all(teste(codigo) for teste in testes)


assert codigo_valido("A1234") is True
assert codigo_valido("A12X4") is False
assert codigo_valido("") is False
```

Cada predicado trata uma regra. `all` devolve `True` apenas quando todas as regras são satisfeitas.

## Pipelines

Um **pipeline** é uma sequência de etapas de processamento onde a saída de uma etapa constitui a entrada da seguinte.

Em programação funcional, podemos combinar operações como `map`, `filter` e consumidores, separando as responsabilidades de cada função.

Vamos trabalhar com linhas de texto que representam estudantes, no formato `nome;nota;curso`. Podem existir espaços, linhas vazias e comentários começados por `#`.

```python
linhas = [
    " Marta ; 16 ; LEIC ",
    "",
    "  # Registos de alunos ",
    "Diogo;12;LEEC",
    "Beatriz;18;LEIC",
    "Rui;8;LEIC",
]
```

O objetivo é transformar cada linha ativa num tuplo `(nome, nota, curso)`.

### Limpar, selecionar e converter

Cada etapa deve ter uma função com um propósito claro e ser testável de forma independente.

```python
Aluno = tuple[str, int, str]


def limpa(linha: str) -> str:
    return linha.strip()


def ativa(linha: str) -> bool:
    return linha != "" and not linha.startswith("#")


def parse_aluno(linha: str) -> Aluno:
    nome, nota, curso = linha.split(";")
    return nome.strip(), int(nota), curso.strip()


assert limpa("  texto  ") == "texto"
assert ativa("# comentário") is False
assert ativa("") is False
assert parse_aluno(" Marta ; 16 ; LEIC ") == ("Marta", 16, "LEIC")
```

A função `ativa` pressupõe que a linha já foi limpa. Se testássemos `startswith("#")` antes de retirar os espaços exteriores, poderíamos não detetar um comentário que começa com espaços.

O parsing (`parse_aluno`) converte o texto para uma estrutura de dados, mas não garante por si só que o conteúdo é válido. Uma nota igual a 25 pode ser convertida para inteiro, embora seja inválida numa escala de 0 a 20.

### Pipeline em passos nomeados

```python
limpas = map(limpa, linhas)
ativas = filter(ativa, limpas)
convertidas = map(parse_aluno, ativas)

alunos = list(convertidas)
assert alunos == [
    ("Marta", 16, "LEIC"),
    ("Diogo", 12, "LEEC"),
    ("Beatriz", 18, "LEIC"),
    ("Rui", 8, "LEIC"),
]
```

```text
linhas de texto
      |
      v
   map(limpa)     -> remover espaços exteriores
      |
      v
   filter(ativa)  -> ignorar linhas vazias e comentários
      |
      v
   map(parse_aluno) -> converter campos e nota
      |
      v
   list / outro consumidor
```

Dar nomes aos passos torna mais fácil perceber o que está a acontecer. Contudo, `limpas`, `ativas` e `convertidas` são iteradores ligados, não três listas independentes.

### Reutilizar o pipeline numa função

```python
from collections.abc import Iterable, Iterator


def alunos_das_linhas(linhas: Iterable[str]) -> Iterator[Aluno]:
    limpas = map(limpa, linhas)
    ativas = filter(ativa, limpas)
    return map(parse_aluno, ativas)


assert list(alunos_das_linhas(linhas)) == alunos
```

A função devolve um iterador; não materializa todos os resultados. O consumidor é que decide se pretende obter um único aluno, criar uma lista, ordenar, calcular uma média ou agrupar registos.

### Selecionar nomes dos alunos de um curso

```python
def nomes_leic(linhas: Iterable[str]) -> list[str]:
    alunos = alunos_das_linhas(linhas)
    leic = filter(lambda a: a[2] == "LEIC", alunos)
    nomes = map(lambda a: a[0].lower(), leic)
    return sorted(nomes)


assert nomes_leic(linhas) == ["beatriz", "marta", "rui"]
```

`sorted` consome o iterador, ordena todos os nomes e devolve uma lista. Ao contrário de `map` e `filter`, não adia a ordenação.

### Alternativa com compreensões

Podemos escrever a mesma conversão de linhas utilizando uma compreensão:

```python
alunos_comp = [parse_aluno(linha)
               for linha in map(limpa, linhas)
               if ativa(linha)]
assert alunos_comp == alunos
```

A compreensão produz uma lista imediatamente. Também podemos desempacotar diretamente os tuplos durante o ciclo.

```python
nomes = [nome.lower() for nome, nota, curso in alunos if curso == "LEIC"]
assert nomes == ["marta", "beatriz", "rui"]
```

A leitura lógica é: para cada `(nome, nota, curso)`, verifica se o curso é LEIC e, se for, produz `nome.lower()`.

### O consumidor determina quando o pipeline executa

Considera o seguinte pipeline:

```python
p = alunos_das_linhas(["", " # ignorar ", "Marta;16;LEIC", "Rui;8;LEIC"])
assert next(p) == ("Marta", 16, "LEIC")
assert list(p) == [("Rui", 8, "LEIC")]
assert list(p) == []
```

O primeiro `next(p)` pede um aluno convertido. Para o obter, o pipeline precisa de limpar e descartar as primeiras duas linhas e, depois, limpar, selecionar e converter a terceira. A última linha ainda não é processada.

As etapas avançam à medida que necessitamos de resultados, em vez de percorrer todos os dados antes de começar a etapa seguinte.

### Quando aparecem os erros?

A criação de um pipeline preguiçoso não implica a validação de todos os seus dados.

```python
linhas_erro = ["Marta;16;LEIC", "Diogo;abc;LEEC"]
p = alunos_das_linhas(linhas_erro)
primeiro = next(p)
assert primeiro == ("Marta", 16, "LEIC")

try:
    restantes = list(p)  # tenta converter "abc" para int
except ValueError:
    print("Nota inválida durante o consumo")
```

- Criar `p` não provoca o erro.
- `next(p)` obtém o primeiro aluno e ainda não converte a segunda linha.
- `list(p)` tenta consumir os restantes dados e encontra a nota inválida.

Um bloco `try/except` que abranja apenas a criação do iterador não apanha os erros que surgem durante o consumo. Também é preciso proteger a operação que consome os dados.

### Observar os dados de um pipeline

Uma função geradora pode ajudar a perceber quais os valores que passam por cada etapa sem os retirar do fluxo de processamento.

```python
def debug(nome, dados):
    for x in dados:
        print(nome, repr(x))
        yield x


p = map(limpa, ["  ", " Marta;16;LEIC "])
p = debug("limpa", p)
p = filter(ativa, p)
p = debug("ativa", p)
p = map(parse_aluno, p)

assert next(p) == ("Marta", 16, "LEIC")
```

Resultado no ecrã:

```text
limpa ''
limpa 'Marta;16;LEIC'
ativa 'Marta;16;LEIC'
```

A linha vazia é observada após a limpeza, mas não ultrapassa o filtro. A função `debug` imprime um elemento e entrega esse mesmo elemento através de `yield`.

### Combinar etapas numa função geradora

Também podemos juntar limpeza e seleção numa função geradora para tornar o pipeline mais simples.

```python
def linhas_ativas(linhas: Iterable[str]) -> Iterator[str]:
    for linha in linhas:
        linha = limpa(linha)
        if ativa(linha):
            yield linha


g_linhas = linhas_ativas(["", " Marta;16;LEIC ", "# comentário", "Rui;8;LEIC"])
assert next(g_linhas) == "Marta;16;LEIC"
assert next(g_linhas) == "Rui;8;LEIC"
assert next(g_linhas, None) is None
```

Podemos utilizar esta função com uma coleção de strings ou com um ficheiro de texto aberto. No segundo caso, o iterador tem de ser consumido enquanto o ficheiro ainda está aberto.

```python
# Exemplo de utilização com um ficheiro existente:
# with open("alunos.txt", encoding="utf-8") as ficheiro:
#     alunos = list(map(parse_aluno, linhas_ativas(ficheiro)))
```

### Parsing e validação são operações diferentes

Um filtro que verifica se há dois pontos e vírgulas confirma apenas a estrutura do registo.

```python
def tem_tres_campos(linha):
    return linha.count(";") == 2


assert tem_tres_campos("Diogo;abc;LEEC") is True
try:
    parse_aluno("Diogo;abc;LEEC")
except ValueError:
    print("Não foi possível converter a nota")
```

A linha passa o filtro de estrutura, mas a nota não pode ser convertida.

Após a conversão, podemos validar as regras de conteúdo.

```python
def aluno_valido(aluno: Aluno) -> bool:
    nome, nota, curso = aluno
    return bool(nome) and 0 <= nota <= 20 and bool(curso)


assert aluno_valido(("Marta", 16, "LEIC")) is True
assert aluno_valido(("Marta", 25, "LEIC")) is False
assert aluno_valido(("", 16, "LEIC")) is False
```

### Quando utilizar um ciclo explícito?

Se precisarmos de converter as linhas, guardar os alunos válidos e guardar separadamente as linhas rejeitadas, um ciclo pode ser mais claro que uma combinação de `map` e `filter`.

```python
def separa_linhas(linhas: Iterable[str]) -> tuple[list[Aluno], list[str]]:
    alunos, rejeitadas = [], []
    for original in linhas:
        linha = limpa(original)
        if not ativa(linha):
            continue
        try:
            aluno = parse_aluno(linha)
        except ValueError:
            rejeitadas.append(original)
        else:
            if aluno_valido(aluno):
                alunos.append(aluno)
            else:
                rejeitadas.append(original)
    return alunos, rejeitadas


boas, rejeitadas = separa_linhas([
    "Marta;16;LEIC", "Diogo;abc;LEEC", "# comentário",
    "Beatriz;18;LEIC", "sem campos", "Rui;25;LEIC", "",
])
assert boas == [("Marta", 16, "LEIC"), ("Beatriz", 18, "LEIC")]
assert rejeitadas == ["Diogo;abc;LEEC", "sem campos", "Rui;25;LEIC"]
```

As linhas vazias e comentários são ignoradas, não rejeitadas. Cada linha ativa incorreta é guardada, sem interromper o processamento das seguintes.

Um ciclo explícito é frequentemente preferível quando há tratamento de erros por elemento, vários resultados a acumular ou estado que tem de ser atualizado em várias etapas.

## Agregação de valores e reduce

Uma **agregação** combina vários elementos para produzir um único resultado, por exemplo, uma soma, uma média ou um máximo.

O Python já disponibiliza funções que exprimem diretamente muitas destas operações.

```python
alunos = list(alunos_das_linhas(linhas))
media = sum(nota for nome, nota, curso in alunos) / len(alunos)
melhor = max(alunos, key=lambda a: a[1])
ha_leec = any(curso == "LEEC" for _, _, curso in alunos)

assert media == 13.5
assert melhor == ("Beatriz", 18, "LEIC")
assert ha_leec is True
```

A média requer uma coleção não vazia. Também não podemos aplicar `len` diretamente a um objeto `map`, `filter` ou a um gerador; se não tivermos uma lista materializada, podemos contabilizar os elementos e somá-los num único percurso.

### Reduce

A função `reduce`, do módulo `functools`, combina os valores de um iterável pela ordem em que são recebidos, mantendo um acumulador.

Sintaxe: `reduce(funcao, dados, valor_inicial)`.

Em cada passo, `funcao` recebe o acumulador e o próximo elemento. O valor que devolve torna-se o novo acumulador.

```python
from functools import reduce


def produto(acumulador, elemento):
    return acumulador * elemento


assert reduce(produto, [2, 5, 3], 1) == 30
```

| Passo   | Acumulador anterior | Elemento | Novo acumulador |
| ------- | ------------------: | -------: | --------------: |
| Inicial |                   1 |        — |               1 |
| 1       |                   1 |        2 |               2 |
| 2       |                   2 |        5 |              10 |
| 3       |                  10 |        3 |              30 |

Uma forma equivalente com um ciclo seria:

```python
def meu_reduce(funcao, dados, inicial):
    acc = inicial
    for elemento in dados:
        acc = funcao(acc, elemento)
    return acc


assert meu_reduce(produto, [2, 5, 3], 1) == 30
```

A operação é aplicada da esquerda para a direita. A ordem importa quando a operação não é associativa, por exemplo, na subtração.

```python
assert reduce(lambda acc, x: acc - x, [3, 2, 1], 10) == 4
```

O cálculo é `((10 - 3) - 2) - 1 = 4`.

### Valor inicial e caso vazio

A escolha do valor inicial deve fazer sentido para a operação:

- Soma: iniciar com 0.
- Produto: iniciar com 1.
- Concatenação de strings: iniciar com `""`.

```python
assert reduce(lambda a, b: a + b, [4, 7, 2], 0) == 13
assert reduce(produto, [], 1) == 1
assert reduce(lambda a, b: a + b, [], 0) == 0
```

Se não fornecermos um valor inicial, o primeiro elemento da entrada é utilizado como acumulador. Se também não existir nenhum elemento, é lançado `TypeError`.

```python
assert reduce(produto, [2, 5, 3]) == 30
try:
    reduce(produto, [])
except TypeError:
    print("Entrada vazia sem valor inicial")
```

Em muitas situações, `sum`, `min`, `max`, `any` ou `all` são preferíveis a `reduce`, por expressarem a intenção de forma mais direta.

## Dos registos ao relatório

Queremos construir um dicionário que associa cada curso à média das notas dos seus alunos, utilizando as linhas de texto dos exemplos anteriores. Assumimos que os registos ativos têm nomes e cursos não vazios e notas inteiras entre 0 e 20.

### Agrupar os alunos por curso

```python
def agrupa_por_curso(alunos: Iterable[Aluno]) -> dict[str, list[tuple[str, int]]]:
    grupos = {}
    for nome, nota, curso in alunos:
        if curso not in grupos:
            grupos[curso] = []
        grupos[curso].append((nome, nota))
    return grupos


grupos = agrupa_por_curso(alunos_das_linhas(linhas))
assert grupos == {
    "LEIC": [("Marta", 16), ("Beatriz", 18), ("Rui", 8)],
    "LEEC": [("Diogo", 12)],
}
```

Cada chave do dicionário representa um curso e cada valor é uma lista dos membros desse curso. O ciclo consome o iterador dos registos e agrupa cada aluno uma vez.

### Calcular a média de cada grupo

```python
def media_do_grupo(membros: list[tuple[str, int]]) -> float:
    return sum(nota for _, nota in membros) / len(membros)


assert media_do_grupo([("Marta", 16), ("Beatriz", 18)]) == 17.0
```

O contrato exige pelo menos um membro. Na função de agrupamento, os cursos só são introduzidos quando aparece um aluno, logo não existem grupos vazios.

### Compor o relatório

```python
def medias_por_curso(linhas: Iterable[str]) -> dict[str, float]:
    alunos = alunos_das_linhas(linhas)
    grupos = agrupa_por_curso(alunos)
    return {curso: media_do_grupo(membros)
            for curso, membros in grupos.items()}


assert medias_por_curso(linhas) == {"LEIC": 14.0, "LEEC": 12.0}
assert medias_por_curso(["", "# sem alunos"]) == {}
```

O programa combina três ideias: um pipeline para converter os dados, um ciclo para construir os grupos e uma compreensão de dicionário para calcular as médias.

### Escolher o estilo mais adequado

| Construção                        | Quando é útil                                                 |
| --------------------------------- | ------------------------------------------------------------- |
| `map` / `filter`                  | Encadear transformações e seleções sem listas intermédias.    |
| Compreensão de lista              | Construir uma lista com transformação e filtro simples.       |
| Expressão geradora                | Produzir dados a pedido e permitir consumo parcial.           |
| Função geradora (`yield`)         | Produzir dados a pedido com lógica ou estado mais complexo.   |
| Ciclo explícito                   | Acumular vários resultados, atualizar estado ou tratar erros. |
| `sum`, `min`, `max`, `any`, `all` | Agregar ou testar valores através de operações conhecidas.    |
| `reduce`                          | Acumular através de uma operação personalizada.               |

Nem sempre a solução mais funcional é a mais clara. O objetivo é escrever código legível, com funções pequenas que tenham responsabilidades bem definidas.

## Âmbito e closures

O **âmbito** (_scope_) determina em que parte do programa um nome pode ser utilizado e a que ligação esse nome se refere.

Uma função pode ser definida dentro de outra, acedendo às variáveis do seu ambiente envolvente.

### Regra LEGB

Quando Python procura um nome, segue geralmente esta ordem:

| Letra | Âmbito    | Significado                                            |
| ----- | --------- | ------------------------------------------------------ |
| L     | Local     | Nomes locais da função atual, incluindo os parâmetros. |
| E     | Enclosing | Nomes das funções envolventes.                         |
| G     | Global    | Nomes definidos no módulo.                             |
| B     | Built-in  | Nomes predefinidos da linguagem, como `len` e `sum`.   |

```python
x = 50


def exterior():
    x = 20
    def interior():
        return x + 3
    return interior()


assert exterior() == 23
assert x == 50
```

A função interna utiliza o x da função envolvente, pois esse é o âmbito mais próximo em que o nome está definido. O x global mantém o seu valor.

### Funções que devolvem funções

Tal como uma função pode receber outra função, também pode criar e devolver uma função configurada com determinado comportamento.

```python
def cria_multiplicador(fator: int):
    def multiplicar(x: int) -> int:
        return x * fator
    return multiplicar


vezes_tres = cria_multiplicador(3)
vezes_cinco = cria_multiplicador(5)

assert vezes_tres(4) == 12
assert vezes_cinco(4) == 20
```

`return multiplicar` devolve a função sem a chamar.

Depois de a função exterior terminar, `multiplicar` continua a conseguir aceder à ligação de `fator` que pertence à chamada em que foi criada. A esta função, quando conserva o seu ambiente necessário, chamamos uma **closure** (fecho).

```text
vezes_tres  -> função multiplicar + ambiente com fator = 3
vezes_cinco -> função multiplicar + ambiente com fator = 5
```

As duas funções foram criadas pelo mesmo código, mas mantêm ambientes independentes. Não é feita uma cópia de todas as variáveis do programa: são conservadas ligações necessárias para a função interna.

### Configurar um seletor

Podemos criar uma função que define um limite de notas e, depois, reutilizá-la com várias coleções de alunos.

```python
def cria_seletor(minima: int):
    def filtra(alunos: list[tuple[str, int]]) -> list[str]:
        return [nome for nome, nota in alunos if nota >= minima]
    return filtra


notas_alunos = [("Inês", 16), ("João", 7), ("Marta", 19)]
aprovados = cria_seletor(10)
excelentes = cria_seletor(18)

assert aprovados(notas_alunos) == ["Inês", "Marta"]
assert excelentes(notas_alunos) == ["Marta"]
```

A criação da função configura a nota mínima. A chamada à função devolvida fornece os dados que queremos filtrar.

### Estado guardado e nonlocal

Uma closure também pode guardar estado que se altera de chamada para chamada.

```python
def cria_contador(inicio: int):
    n = inicio

    def incrementar(passo: int = 1) -> int:
        nonlocal n
        n += passo
        return n

    return incrementar


a = cria_contador(2)
b = cria_contador(20)
assert a() == 3
assert a(4) == 7
assert b() == 21
assert a() == 8
```

| Chamada | Estado de a antes | Estado de b antes | Resultado | Estado de a depois | Estado de b depois |
| ------- | ----------------: | ----------------: | --------: | -----------------: | -----------------: |
| `a()`   |                 2 |                20 |         3 |                  3 |                 20 |
| `a(4)`  |                 3 |                20 |         7 |                  7 |                 20 |
| `b()`   |                 7 |                20 |        21 |                  7 |                 21 |
| `a()`   |                 7 |                21 |         8 |                  8 |                 21 |

A instrução `nonlocal n` indica que queremos atualizar a ligação do nome `n` na função envolvente, em vez de criar uma nova variável local.

Cada chamada a `cria_contador` cria um estado independente. Alterar a não implica alterar b.

### Ler e alterar uma variável envolvente

A leitura de uma variável da função exterior não necessita de `nonlocal`.

```python
def cria_leitor(inicio):
    n = inicio
    def ler():
        return n + 1
    return ler


ler = cria_leitor(5)
assert ler() == 6
assert ler() == 6
```

Esta função devolve sempre 6, pois não altera n.

Se tentarmos atribuir um novo valor a n dentro de `ler`, Python considera esse nome local nessa função, a não ser que usemos `nonlocal` ou `global` conforme o âmbito pretendido.

```python
def contador_errado(inicio):
    n = inicio
    def inc():
        n += 1
        return n
    return inc


try:
    contador_errado(5)()
except UnboundLocalError:
    print("Variável local utilizada antes de ser inicializada")
```

`n += 1` equivale, neste caso, a ler o valor atual e atribuir-lhe um novo valor. Como a atribuição faz com que `n` seja tratado como local, a tentativa de leitura encontra uma variável ainda não inicializada.

| Pretensão                          | Declaração necessária |
| ---------------------------------- | --------------------- |
| Ler uma variável envolvente        | Nenhuma               |
| Reassociar uma variável envolvente | `nonlocal nome`       |
| Reassociar uma variável do módulo  | `global nome`         |
| Criar uma variável local           | Atribuição normal     |

Se uma closure acede a uma lista envolvente e chama, por exemplo, `lista.append(x)`, está a alterar o objeto e não a reassociar o nome `lista`; nesse caso, não precisa de `nonlocal lista`.

```python
def cria_registo():
    elementos = []
    def guarda(valor):
        elementos.append(valor)
        return elementos.copy()
    return guarda


registo = cria_registo()
assert registo("a") == ["a"]
assert registo("b") == ["a", "b"]
```

A cópia impede que quem chama a função consiga alterar diretamente a lista interna através do valor devolvido, embora seja apenas uma cópia superficial.

## Aplicação parcial

A **aplicação parcial** permite fixar alguns argumentos de uma função, produzindo uma nova operação chamável que recebe os restantes argumentos quando for utilizada.

A biblioteca-padrão disponibiliza `functools.partial` para este efeito.

```python
from functools import partial


def potencia(base, expoente):
    return base ** expoente


quadrado = partial(potencia, expoente=2)
quarta = partial(potencia, expoente=4)

assert quadrado(6) == 36
assert quarta(3) == 81
assert list(map(quarta, [1, 2, 3])) == [1, 16, 81]
```

`partial(potencia, expoente=2)` guarda a função `potencia` e o argumento por nome `expoente=2`. A chamada `quadrado(6)` equivale a `potencia(6, expoente=2)`.

Também podemos fixar argumentos posicionais, começando pelo primeiro parâmetro:

```python
def desconto(taxa, preco):
    return preco * (1 - taxa)


desconto_20 = partial(desconto, 0.20)
assert desconto_20(50) == 40
```

Uma closure é mais flexível, porque pode ter lógica própria e manter estado. `partial` é uma forma direta de reutilizar uma função que já existe, fornecendo antecipadamente alguns argumentos. Os argumentos por nome guardados por `partial` podem ser substituídos explicitamente numa chamada posterior.

## Decoradores

Um **decorador** recebe uma função e devolve uma função (ou outro objeto chamável) que modifica ou acrescenta comportamento à original.

Esta técnica permite acrescentar funcionalidades, como mensagens de diagnóstico, validação ou cache, sem alterar diretamente o corpo da função original.

### Criar um decorador

```python
def anunciar(func):
    def wrapper(x):
        print("A executar", func.__name__)
        return func(x)
    return wrapper


def quadrado_original(x):
    return x * x


quadrado_anunciado = anunciar(quadrado_original)
assert quadrado_anunciado(6) == 36
```

Resultado no ecrã:

```text
A executar quadrado_original
```

O decorador `anunciar` devolve a função interna `wrapper`, que conserva a referência à função original através de uma closure.

Quando chamamos `quadrado_anunciado(6)`, o wrapper imprime uma mensagem, chama `quadrado_original(6)` e devolve o resultado.

### A sintaxe @

Python disponibiliza uma sintaxe própria para aplicar decoradores no momento em que a função é definida.

```python
@anunciar
def triplo_anunciado(x):
    return 3 * x


assert triplo_anunciado(5) == 15
```

Esta definição é equivalente a:

```python
def triplo_anunciado(x):
    return 3 * x


triplo_anunciado = anunciar(triplo_anunciado)
```

O nome `triplo_anunciado` passa a designar a função devolvida pelo decorador. A decoração acontece no momento da definição; o código que está dentro do wrapper só é executado quando a função decorada é chamada.

### Argumentos variáveis: *args e **kwargs

O wrapper anterior só funciona com uma função que seja chamada com um argumento posicional. Para criar um decorador mais geral, podemos utilizar `*args` e `**kwargs`.

```python
def mostra_argumentos(*args, **kwargs):
    return args, kwargs


assert mostra_argumentos(4, 7, unidade="m") == ((4, 7), {"unidade": "m"})
```

Na definição de uma função:

- `*args` reúne argumentos posicionais num tuplo.
- `**kwargs` reúne argumentos por nome num dicionário.

Numa chamada de função, os operadores `*` e `**` têm a função inversa: expandem um iterável em argumentos posicionais e um mapeamento com chaves string em argumentos por nome.

```python
args = (4, 7)
kwargs = {"unidade": "m"}
assert mostra_argumentos(*args, **kwargs) == ((4, 7), {"unidade": "m"})
```

Assim podemos encaminhar os mesmos argumentos para a função original.

```python
def anunciar_geral(func):
    def wrapper(*args, **kwargs):
        print("A executar", func.__name__)
        return func(*args, **kwargs)
    return wrapper


@anunciar_geral
def area_retangulo(base, altura):
    """Calcula a área de um retângulo."""
    return base * altura


assert area_retangulo(5, altura=3) == 15
```

O decorador funciona tanto com argumentos posicionais como por nome, desde que respeitem o contrato da função original.

### Preservar o valor devolvido

Chamar uma função não é o mesmo que devolver o seu resultado. Um erro comum é esquecer o `return` dentro do wrapper.

```python
def sem_retorno(func):
    def wrapper(x):
        func(x)
    return wrapper


@sem_retorno
def soma_dez(x):
    return x + 10


assert soma_dez(5) is None
```

A função original calcula 15, mas o wrapper termina sem `return`, devolvendo implicitamente `None`.

A correção é utilizar `return func(x)` (ou `return func(*args, **kwargs)` na versão geral).

### Preservar metadados com wraps

Ao substituir uma função original pelo wrapper, os seus metadados podem mudar. Por exemplo, o nome e a docstring deixam de ser os originais:

```python
assert area_retangulo.__name__ == "wrapper"
assert area_retangulo.__doc__ is None
```

Para preservar estes atributos, utilizamos `functools.wraps`.

```python
from functools import wraps


def anunciar_com_metadados(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("A executar", func.__name__)
        return func(*args, **kwargs)
    return wrapper


@anunciar_com_metadados
def volume(a, b, c):
    """Calcula o volume de um paralelepípedo."""
    return a * b * c


assert volume(2, 3, c=4) == 24
assert volume.__name__ == "volume"
assert volume.__doc__ == "Calcula o volume de um paralelepípedo."
```

`wraps` permite conservar metadados da função original, incluindo nome e documentação. Não substitui a necessidade de encaminhar corretamente os argumentos e devolver o resultado.

### Relação entre closures e decoradores

O padrão habitual é:

```text
decorador(função original)
    |
    v
cria wrapper que conserva acesso à função original
    |
    v
devolve wrapper
    |
    v
quando chamado: acrescenta comportamento e chama a função original
```

Um decorador pode também guardar estado interno. Por exemplo, contar o número de chamadas à função decorada:

```python
def contar_chamadas(func):
    chamadas = 0

    @wraps(func)
    def wrapper(*args, **kwargs):
        nonlocal chamadas
        chamadas += 1
        print("Chamada", chamadas)
        return func(*args, **kwargs)

    return wrapper


@contar_chamadas
def soma(a, b):
    return a + b


assert soma(5, 3) == 8  # Chamada 1
assert soma(2, 4) == 6  # Chamada 2
```

O estado fica na closure criada pelo decorador. Cada função decorada por `contar_chamadas` recebe o seu próprio contador.

## Memoização

A **memoização** consiste em guardar resultados de chamadas de uma função numa cache, associados aos respetivos argumentos, para evitar repetir cálculos quando os mesmos argumentos voltam a aparecer.

É especialmente útil em funções que resolvem os mesmos subproblemas várias vezes, como a versão recursiva de Fibonacci.

### Memoização manual

Podemos criar uma closure que guarda um dicionário de resultados. Neste exemplo, o decorador suporta uma função com um único argumento hashable.

```python
def memoiza(func):
    cache = {}

    @wraps(func)
    def wrapper(x):
        if x not in cache:
            cache[x] = func(x)
        return cache[x]

    return wrapper


@memoiza
def cubo(n):
    print("Calcular", n)
    return n * n * n


assert cubo(4) == 64  # imprime Calcular 4
assert cubo(4) == 64  # não volta a calcular nem a imprimir
```

A primeira chamada calcula e guarda o valor. A segunda chamada obtém diretamente o resultado existente no dicionário. O `print` apenas permite observar esse comportamento; a cache evita também a repetição desse efeito secundário.

### lru_cache

Python fornece um decorador de cache no módulo `functools`: `lru_cache`.

```python
from functools import lru_cache


@lru_cache(maxsize=None)
def fib_cached(n: int) -> int:
    if n < 0:
        raise ValueError("Índice negativo")
    if n <= 1:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)


fib_cached.cache_clear()
assert fib_cached(12) == 144
assert fib_cached.cache_info().misses == 13
antes = fib_cached.cache_info()
assert fib_cached(12) == 144
assert fib_cached.cache_info().misses == antes.misses
assert fib_cached.cache_info().hits == antes.hits + 1
```

`maxsize=None` significa que não é imposto um limite ao número de entradas da cache. Com um limite finito, o mecanismo LRU (_Least Recently Used_) permite remover entradas usadas há mais tempo quando for necessário abrir espaço.

No nosso exemplo, após limpar a cache e calcular `fib_cached(12)`, são calculados os 13 subproblemas distintos de 0 a 12. A segunda chamada externa encontra imediatamente o resultado guardado.

| Informação / método     | Significado                                                |
| ----------------------- | ---------------------------------------------------------- |
| `cache_info().hits`     | Número de chamadas cujo resultado foi encontrado na cache. |
| `cache_info().misses`   | Número de chamadas sem um resultado disponível na cache.   |
| `cache_info().currsize` | Número atual de entradas.                                  |
| `cache_info().maxsize`  | Capacidade máxima da cache (`None` se for ilimitada).      |
| `cache_clear()`         | Limpa a cache e reinicia as estatísticas.                  |

### Comparar as versões de Fibonacci

| Versão                                | Trabalho para calcular F(n)                | Espaço adicional        |
| ------------------------------------- | ------------------------------------------ | ----------------------- |
| Recursão sem cache                    | Exponencial, `O(2^n)` como limite superior | `O(n)` pilha            |
| Recursão com cache inicialmente vazia | `O(n)` subproblemas                        | `O(n)` entradas e pilha |
| Iterativa                             | `O(n)` adições                             | `O(1)` variáveis        |

Com memoização, cada subproblema é calculado apenas quando ainda não existe na cache. A recursão continua presente e continua sujeita ao limite de profundidade de Python.

### Argumentos hashable

Os argumentos utilizados com `lru_cache` têm de ser **hashable**, pois servem para identificar entradas da cache.

```python
@lru_cache(maxsize=None)
def soma_valores(valores):
    return sum(valores)


assert soma_valores((4, 8, 2)) == 14
try:
    soma_valores([4, 8, 2])
except TypeError:
    print("Uma lista não pode servir de chave da cache")
```

Um tuplo de inteiros é hashable, mas uma lista não é. Um tuplo que contenha uma lista também não é hashable.

### Quando devemos utilizar memoização?

A cache é adequada quando:

- Os mesmos argumentos determinam o mesmo resultado enquanto a cache estiver ativa.
- Os cálculos são suficientemente dispendiosos e existem chamadas repetidas.
- Os argumentos são hashable.
- O custo de guardar os resultados em memória é aceitável.

Devemos ter cuidado com funções cujo resultado depende de variáveis externas que mudam, funções com efeitos secundários ou funções que devolvem objetos mutáveis. Uma cache pode devolver a mesma referência mutável em chamadas posteriores ou conservar resultados desatualizados.

Uma função que lê a hora atual, por exemplo, não deve ser memoizada indiscriminadamente, pois chamadas com os mesmos argumentos podem precisar de produzir resultados diferentes.

## Exercícios de revisão

### Exercício 1 — Recursão e caso base

Define uma função recursiva `soma_ate(n)` que, dado um inteiro não negativo, devolve a soma `1 + 2 + ... + n`.

Indica o caso base e as chamadas realizadas para `soma_ate(4)`.

<details>
<summary>Ver resolução</summary>

```python
def soma_ate(n):
    if n == 0:
        return 0
    return n + soma_ate(n - 1)


assert soma_ate(4) == 10
```

O caso base é `n == 0`. O caso recursivo reduz n uma unidade.

```text
soma_ate(4) = 4 + soma_ate(3)
            = 4 + 3 + soma_ate(2)
            = 4 + 3 + 2 + soma_ate(1)
            = 4 + 3 + 2 + 1 + soma_ate(0)
            = 10
```

</details>

### Exercício 2 — Ordem dos prints

Sem executar a função, indica o resultado produzido por `f(2)`.

```python
def f(n):
    print(n)
    if n > 0:
        f(n - 1)
    print(n + 10)
```

<details>
<summary>Ver resolução</summary>

```text
2
1
0
10
11
12
```

Os primeiros prints acontecem na descida. Os restantes acontecem ao regressar das chamadas, pela ordem inversa.

</details>

### Exercício 3 — Recursão com acumulador

Transforma `soma_ate` numa função recursiva de cauda e faz o trace de `soma_ate_acc(4)`.

<details>
<summary>Ver resolução</summary>

```python
def soma_ate_acc(n, acc=0):
    if n == 0:
        return acc
    return soma_ate_acc(n - 1, acc + n)


assert soma_ate_acc(4) == 10
```

|   n | acc |
| --: | --: |
|   4 |   0 |
|   3 |   4 |
|   2 |   7 |
|   1 |   9 |
|   0 |  10 |

A soma é calculada antes de cada chamada. O caso base devolve o acumulador.

</details>

### Exercício 4 — Fibonacci e complexidade

Qual é a vantagem de usar memoização na função Fibonacci? Quantos subproblemas distintos são calculados para `fib_cached(8)` com a cache inicialmente vazia?

<details>
<summary>Ver resolução</summary>

Os argumentos distintos vão de 0 até 8, pelo que são calculados nove subproblemas.

Sem cache, diferentes ramos calculam repetidamente os mesmos valores. A cache permite reutilizar resultados, reduzindo o trabalho de exponencial para linear em n, no modelo de operações estudado.

```python
fib_cached.cache_clear()
assert fib_cached(8) == 21
assert fib_cached.cache_info().misses == 9
```

</details>

### Exercício 5 — Map, filter e lambda

Dada a lista `[2, -3, 5, 0, -1, 7]`, cria uma lista com o triplo de cada número estritamente positivo usando `map`, `filter` e expressões lambda. Escreve também a solução equivalente com uma compreensão de lista.

<details>
<summary>Ver resolução</summary>

```python
valores = [2, -3, 5, 0, -1, 7]
resultado = list(map(lambda x: x * 3, filter(lambda x: x > 0, valores)))
resultado_comp = [x * 3 for x in valores if x > 0]
assert resultado == resultado_comp == [6, 15, 21]
```

O filtro conserva 2, 5 e 7. A etapa de transformação multiplica cada um por 3.

</details>

### Exercício 6 — Funções-chave e desempates

Ordena a lista de produtos por preço crescente e, quando dois preços forem iguais, por nome crescente.

```python
produtos = [("Pasta", 3.0), ("Arroz", 2.0), ("Maçã", 3.0), ("Leite", 2.0)]
```

<details>
<summary>Ver resolução</summary>

```python
ordenados = sorted(produtos, key=lambda p: (p[1], p[0]))
assert ordenados == [("Arroz", 2.0), ("Leite", 2.0), ("Maçã", 3.0), ("Pasta", 3.0)]
```

A primeira componente da chave é o preço. A segunda componente é o nome, utilizado como critério de desempate.

</details>

### Exercício 7 — Consumo de iteradores

Que três resultados são impressos?

```python
it = map(lambda x: x + 1, [4, 7, 9])
print(next(it))
print(list(it))
print(list(it))
```

<details>
<summary>Ver resolução</summary>

```text
5
[8, 10]
[]
```

O primeiro `next` consome o primeiro elemento. A primeira lista contém apenas os dois elementos restantes. Na segunda chamada a `list`, o iterador já está esgotado.

</details>

### Exercício 8 — yield e execução suspensa

Considera o gerador:

```python
def sequencia(n):
    for i in range(n):
        print("Calcular", i)
        yield i + 2


g = sequencia(3)
```

Indica o que acontece na criação de g, no primeiro `next(g)` e em `list(g)`.

<details>
<summary>Ver resolução</summary>

Na criação de g, não é impresso nada e o corpo não começa a executar.

O primeiro `next(g)` imprime `Calcular 0` e devolve 2.

`list(g)` imprime `Calcular 1` e `Calcular 2` e devolve `[3, 4]`.

```python
assert next(g) == 2
assert list(g) == [3, 4]
assert next(g, None) is None
```

</details>

### Exercício 9 — Pipeline e tratamento de erros

Considera três linhas:

```python
linhas_teste = ["# Teste", "Rui;14;LEEC", "Marta;x;LEIC"]
```

O que acontece nas seguintes instruções?

```python
p_teste = alunos_das_linhas(linhas_teste)
registo_teste = next(p_teste)
# restantes_teste = list(p_teste)
```

<details>
<summary>Ver resolução</summary>

A criação de `p_teste` não converte as notas. `next(p_teste)` ignora o comentário e produz `("Rui", 14, "LEEC")`. A chamada comentada a `list(p_teste)`, se executada, lançaria `ValueError` ao tentar converter `"x"` para inteiro.

```python
assert registo_teste == ("Rui", 14, "LEEC")
try:
    list(p_teste)
except ValueError:
    print("Erro de conversão")
```

</details>

### Exercício 10 — Closure e estado

Utiliza a função `cria_contador` definida anteriormente para analisar as seguintes chamadas:

```python
c1 = cria_contador(5)
c2 = cria_contador(100)
```

Que valores devolvem, pela ordem indicada, `c1(2)`, `c2()`, `c1()` e `c2(4)`?

<details>
<summary>Ver resolução</summary>

```python
assert c1(2) == 7
assert c2() == 101
assert c1() == 8
assert c2(4) == 105
```

Cada função possui o seu próprio ambiente, pelo que alterar um contador não altera o outro.

</details>

### Exercício 11 — Decorador

O decorador seguinte pretende duplicar o resultado de uma função:

```python
def duplica_resultado(func):
    def wrapper(*args, **kwargs):
        2 * func(*args, **kwargs)
    return wrapper


@duplica_resultado
def area(base, altura):
    return base * altura
```

Qual é o resultado de `area(3, 4)`? Corrige o decorador.

<details>
<summary>Ver resolução</summary>

O resultado é `None`, porque o wrapper calcula o dobro mas não devolve o valor.

```python
def duplica_resultado(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return 2 * func(*args, **kwargs)
    return wrapper


@duplica_resultado
def area(base, altura):
    return base * altura


assert area(3, 4) == 24
```

</details>

### Exercício 12 — Verdadeiro ou falso

1. Toda a função recursiva termina assim que chama a si própria.
2. A recursão de cauda evita sempre o crescimento da pilha em Python.
3. `map` devolve um iterador em Python 3.
4. Um gerador produz todos os seus valores assim que é criado.
5. Uma lambda pode substituir uma pequena função que devolve uma expressão.
6. Uma closure pode conservar acesso a nomes da função envolvente depois de esta terminar.
7. É necessário usar `nonlocal` para simplesmente ler uma variável da função envolvente.
8. Um wrapper deve devolver o resultado da função original se queremos preservar esse resultado.
9. Uma lista de inteiros pode ser utilizada diretamente como argumento de uma função com `lru_cache`.

<details>
<summary>Ver resolução</summary>

1. **Falso** — deve atingir um caso base.
2. **Falso** — Python não garante a otimização das chamadas de cauda.
3. **Verdadeiro.**
4. **Falso** — produz valores à medida que são pedidos.
5. **Verdadeiro.**
6. **Verdadeiro.**
7. **Falso** — é necessário para reassociar a variável envolvente, não para a ler.
8. **Verdadeiro.**
9. **Falso** — uma lista não é hashable; podemos, neste caso, convertê-la para tuplo.

</details>
