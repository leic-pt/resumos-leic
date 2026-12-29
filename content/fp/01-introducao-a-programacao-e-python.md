---
title: Introdução à Programação e Python
description: >-
  Programação e algoritmos.
  Execução de programas em Python.
  Valores e tipos de dados.
  Variáveis e afetação.
  Expressões e operadores aritméticos.
  Comparações e operadores lógicos.
  Entrada e saída de dados.
  Estado e memória.
  Composição de programas.
  Condições e alternativas.
  Erros e testes.
  Exercícios de revisão.
path: /fp/introducao-a-programacao-e-python
type: content
---

# Introdução à Programação e Python

```toc

```

## Programação e algoritmos

**Programar** consiste em escrever instruções que permitem ao computador resolver um problema ou executar uma tarefa.

Um programa combina dois elementos fundamentais:

- **Algoritmos:** passos que descrevem como resolver o problema;
- **Estruturas de dados:** formas de organizar e representar a informação utilizada.

Um **algoritmo** é uma sequência finita de instruções bem definidas. Não depende de uma linguagem de programação específica: podemos descrevê-lo em português, em pseudocódigo ou em Python.

Um bom algoritmo deve:

- ser correto, isto é, produzir o resultado esperado;
- terminar para as entradas válidas do problema;
- funcionar para todos os casos previstos;
- utilizar os recursos de forma eficiente.

**Exemplo**

Pretende-se calcular o preço total de uma compra.

1. Obter o preço de cada artigo e a quantidade.
2. Multiplicar o preço pela quantidade.
3. Apresentar o resultado.

Em Python:

```python
preco = 2.50
quantidade = 4
total = preco * quantidade

print(total)  # 10.0
```

Em geral, um programa pode ser entendido como a combinação de **entrada**, **processamento** e **saída**.

```text
Entrada          Processamento          Saída
2.50, 4    -->   2.50 * 4         -->  10.0
```

## Execução de programas em Python

O Python é uma linguagem de alto nível: escrevemos código numa forma próxima da linguagem humana, em vez de trabalharmos diretamente com instruções de máquina.

Na implementação utilizada em FP (CPython), o código é convertido num formato intermédio, o **bytecode**, e executado pela máquina virtual de Python.

### Ambiente de desenvolvimento

Em FP utiliza-se habitualmente o **VS Code** e Python 3.11 ou superior.

Podemos executar Python de duas formas:

- **Modo interativo (REPL):** escrevemos expressões diretamente e vemos os resultados no terminal. É útil para experimentar pequenas operações.
- **Ficheiros Python:** guardamos o programa num ficheiro com extensão `.py` e executamo-lo no terminal.

Por exemplo, para executar um ficheiro chamado `programa.py`:

```bash
python programa.py
```

Em alguns sistemas, o comando é `python3 programa.py`.

Uma sessão interativa seria:

```pycon
>>> 8 + 4
12
>>> "Py" + "thon"
'Python'
>>> 10 / 4
2.5
```

Os símbolos `>>>` representam o prompt do interpretador; não devem ser escritos num ficheiro Python.

### CPU, memória e armazenamento

| Componente | Função                                                          |
| ---------- | --------------------------------------------------------------- |
| CPU        | Executa as instruções do programa.                              |
| RAM        | Guarda temporariamente os dados necessários durante a execução. |
| SSD/HDD    | Guarda ficheiros e informação de forma persistente.             |

Os valores utilizados por um programa são mantidos em memória durante a execução. Para conservar informação entre execuções, podemos guardá-la em ficheiros (tema de um capítulo posterior).

### Bibliotecas

Uma biblioteca disponibiliza funcionalidades já implementadas. Podemos importá-las com `import`.

```python
import math

print(math.sqrt(81))  # 9.0
print(math.pi)        # 3.141592653589793
```

O módulo `math` faz parte da biblioteca standard de Python. Outros pacotes podem ser instalados com `pip`, mas não precisamos de os instalar para os exemplos deste capítulo.

Uma organização habitual de um ficheiro Python é:

1. Comentário ou descrição do ficheiro.
2. Importações.
3. Constantes (por convenção, com nomes em maiúsculas).
4. Definições de funções.
5. Código principal.

A guarda `if __name__ == "__main__":` permite executar o código principal apenas quando o ficheiro é executado diretamente, e não quando é importado como módulo. Será retomada nos capítulos seguintes.

## Valores e tipos de dados

Um **valor** é um dado que o programa pode manipular. Todos os valores em Python têm um tipo, que determina as operações que podemos aplicar-lhes.

### Tipos básicos

| Tipo       | Significado                        | Exemplos               |
| ---------- | ---------------------------------- | ---------------------- |
| `int`      | Número inteiro                     | `7`, `-24`, `0`        |
| `float`    | Número de vírgula flutuante        | `2.75`, `-1.0`, `3e-4` |
| `str`      | String (texto)                     | `"Python"`, `"42"`     |
| `bool`     | Valor lógico                       | `True`, `False`        |
| `NoneType` | Tipo de `None` (ausência de valor) | `None`                 |

Para descobrir o tipo de um valor podemos utilizar `type()`.

```pycon
>>> type(14)
<class 'int'>
>>> type(14.0)
<class 'float'>
>>> type("14")
<class 'str'>
>>> type(14 > 8)
<class 'bool'>
```

Apesar de `14`, `14.0` e `"14"` parecerem semelhantes, são valores de tipos diferentes.

### int e float

Um `int` representa um inteiro de precisão arbitrária (limitada pela memória disponível). Um `float` representa um número de vírgula flutuante com precisão limitada.

```python
inteiro = 12
decimal = 12.5
cientifico = 4e-3  # 0.004
```

**Atenção:** alguns números decimais não podem ser representados exatamente em formato binário.

```pycon
>>> 0.2 + 0.4
0.6000000000000001
>>> 0.2 + 0.4 == 0.6
False
```

Quando queremos comparar resultados de cálculos aproximados, podemos usar `math.isclose()`.

```python
import math

print(math.isclose(0.2 + 0.4, 0.6))  # True
```

### str (strings)

Uma string é uma sequência de caracteres. Pode ser delimitada por aspas simples, duplas ou triplas (por exemplo, para texto com várias linhas).

```python
nome = "Inês"
curso = 'LEIC'
texto = """Linha 1
Linha 2"""

print(len(nome))         # 4
print(nome + " " + curso)  # Inês LEIC
print("ab" * 3)          # ababab
print("L" in curso)      # True
```

- `len(s)` devolve o número de caracteres.
- `+` concatena duas strings.
- `*` repete uma string quando combinado com um inteiro.
- `in` verifica se uma sequência de caracteres está presente numa string.

Não podemos somar diretamente uma string com um inteiro: `"Idade: " + 18` provoca um `TypeError`.

### bool (booleanos)

Existem apenas dois valores booleanos: `True` e `False`. São utilizados sobretudo para representar condições.

```python
aprovado = True
print(12 > 8)   # True
print(8 == 3)   # False
```

Em Python, `bool` é um subtipo de `int`: `int(True)` vale 1 e `int(False)` vale 0. Contudo, devemos usar booleanos para representar condições, não para substituir desnecessariamente valores numéricos.

### Outros tipos

Ao longo da cadeira vamos conhecer também:

| Tipo    | Exemplo            | Mutável? |
| ------- | ------------------ | -------- |
| `list`  | `[2, 4, 6]`        | Sim      |
| `tuple` | `(2, 4, 6)`        | Não      |
| `dict`  | `{"nome": "Inês"}` | Sim      |
| `set`   | `{2, 4, 6}`        | Sim      |

Os tipos básicos `int`, `float`, `bool` e `str` são imutáveis: não alteramos o próprio valor, mas podemos associar o nome a um valor diferente.

### Conversão de tipos

Podemos converter valores utilizando as funções `int()`, `float()`, `str()` e `bool()`.

```python
int("24")       # 24
float("2.5")    # 2.5
str(24)         # "24"
float(6)        # 6.0
int(6.9)        # 6
int(-6.9)       # -6
bool(0)         # False
bool(5)         # True
bool("")        # False
bool("False")   # True (string não vazia)
```

> **Atenção:** `int(6.9)` elimina a parte decimal, aproximando para zero. Não arredonda para o inteiro mais próximo. Já `int("6.9")` produz um `ValueError`, pois a string não representa diretamente um inteiro.

## Variáveis e afetação

Uma **variável** é um nome que se refere a um valor. Em Python, o tipo pertence ao valor, não ao nome da variável.

A instrução de **afetação** (também chamada atribuição) tem a forma:

```python
idade = 19
```

O operador `=` associa o nome `idade` ao valor 19. Se esse nome já existir, a associação anterior é substituída.

```python
x = 5
x = x + 3
print(x)  # 8
```

A expressão do lado direito é sempre avaliada antes de a variável do lado esquerdo ser atualizada. Por isso, `x = x + 3` significa calcular 5 + 3 e associar o novo valor a `x`.

### Nomes de variáveis

Um nome deve:

- conter letras, algarismos ou o carácter `_`;
- não começar por um algarismo;
- não ser uma palavra reservada, como `if`, `else` ou `True`.

Python distingue maiúsculas de minúsculas: `Nome` e `nome` são nomes diferentes.

É aconselhável utilizar nomes descritivos na convenção _snake_case_:

```python
preco_unitario = 2.5
numero_artigos = 4
preco_total = preco_unitario * numero_artigos
```

### Afetação múltipla

Podemos atribuir valores a vários nomes na mesma instrução.

```python
a, b = 4, 9

a, b = b, a

print(a, b)  # 9 4
```

O lado direito é avaliado antes de serem feitas as afetações, pelo que podemos trocar os dois valores sem uma variável auxiliar.

### Afetação composta

Existem formas mais compactas de atualizar uma variável.

| Forma compacta | Equivalente para números |
| -------------- | ------------------------ |
| `x += 2`       | `x = x + 2`              |
| `x -= 2`       | `x = x - 2`              |
| `x *= 2`       | `x = x * 2`              |
| `x /= 2`       | `x = x / 2`              |
| `x //= 2`      | `x = x // 2`             |
| `x %= 2`       | `x = x % 2`              |
| `x **= 2`      | `x = x ** 2`             |

**Exemplo**

```python
pontos = 6
pontos += 4
pontos *= 2

print(pontos)  # 20
```

Para valores mutáveis, como listas, veremos mais tarde que uma afetação composta pode modificar o próprio objeto.

## Expressões e operadores aritméticos

Uma **expressão** é uma combinação de valores, variáveis e operações que, ao ser avaliada, produz um valor.

Uma expressão como `x + 2` calcula um resultado; uma instrução como `x = x + 2` atualiza o estado do programa.

### Operadores aritméticos

| Operador | Operação            | Exemplo  | Resultado |
| -------- | ------------------- | -------- | --------- |
| `+`      | Adição              | `9 + 4`  | `13`      |
| `-`      | Subtração           | `9 - 4`  | `5`       |
| `*`      | Multiplicação       | `9 * 4`  | `36`      |
| `/`      | Divisão real        | `9 / 4`  | `2.25`    |
| `//`     | Divisão por defeito | `9 // 4` | `2`       |
| `%`      | Resto (módulo)      | `9 % 4`  | `1`       |
| `**`     | Potência            | `3 ** 4` | `81`      |

### Divisão inteira e resto

Os operadores `//` e `%` são muito úteis na resolução de exercícios numéricos.

Por exemplo, queremos converter 143 minutos em horas e minutos.

```python
tempo = 143

horas = tempo // 60
minutos = tempo % 60

print(horas, "horas e", minutos, "minutos")
# 2 horas e 23 minutos
```

A relação entre a divisão inteira e o resto é:

```text
a = b * (a // b) + (a % b), para b diferente de zero
143 = 60 * 2 + 23
```

Para verificar se um inteiro é par, basta verificar se o resto da divisão por 2 é zero.

```python
n = 28
par = n % 2 == 0

print(par)  # True
```

Outra aplicação é a extração de algarismos de inteiros não negativos.

```python
n = 583

print(n % 10)   # 3 (último algarismo)
print(n // 10)  # 58 (sem o último algarismo)
```

> A divisão `//` aproxima para baixo, e não para zero. Por exemplo, `-9 // 4` vale -3 e `-9 % 4` vale 3. A divisão `/` de dois inteiros devolve um float.

### Precedência dos operadores

Tal como na matemática, alguns operadores têm prioridade sobre outros. Para os operadores estudados neste capítulo, a ordem de precedência, da maior para a menor, é:

| Prioridade | Operadores                             |
| ---------- | -------------------------------------- |
| 1          | Parênteses (agrupamento)               |
| 2          | `**`                                   |
| 3          | `+x`, `-x` (unários)                   |
| 4          | `*`, `/`, `//`, `%`                    |
| 5          | `+`, `-`                               |
| 6          | `<`, `<=`, `>`, `>=`, `==`, `!=`, `in` |
| 7          | `not`                                  |
| 8          | `and`                                  |
| 9          | `or`                                   |

```python
4 + 2 * 5       # 14
(4 + 2) * 5     # 30
3 ** 2 ** 3     # 6561
(3 ** 2) ** 3   # 729
-5 ** 2         # -25
(-5) ** 2       # 25
```

Os operadores aritméticos binários da mesma precedência são geralmente associados da esquerda para a direita. A potência é uma exceção: `3 ** 2 ** 3` corresponde a `3 ** (2 ** 3)`. Um expoente unário também é permitido, como em `2 ** -1`, que dá 0.5.

**Exemplo de avaliação**

```python
a, b, c = 5, 3, 7

resultado = (a + b) * 2 - c % 3 == 15
print(resultado)  # True
```

| Passo | Expressão  | Resultado |
| ----- | ---------- | --------- |
| 1     | `(5 + 3)`  | 8         |
| 2     | `8 * 2`    | 16        |
| 3     | `7 % 3`    | 1         |
| 4     | `16 - 1`   | 15        |
| 5     | `15 == 15` | True      |

Quando uma expressão for difícil de interpretar, devemos utilizar parênteses para tornar a intenção clara.

## Comparações e operadores lógicos

### Operadores de comparação

Uma comparação entre valores produz um booleano.

| Operador | Significado      | Exemplo  | Resultado |
| -------- | ---------------- | -------- | --------- |
| `==`     | Igual a          | `7 == 7` | True      |
| `!=`     | Diferente de     | `7 != 3` | True      |
| `>`      | Maior que        | `4 > 6`  | False     |
| `>=`     | Maior ou igual a | `4 >= 4` | True      |
| `<`      | Menor que        | `3 < 8`  | True      |
| `<=`     | Menor ou igual a | `9 <= 8` | False     |

Não confundir `=` com `==`:

- `x = 4` atribui um valor.
- `x == 4` verifica se o valor de x é igual a 4.

Python também permite encadear comparações:

```python
nota = 16

0 <= nota <= 20       # True
0 <= nota and nota <= 20  # True, equivalente
```

### Operadores lógicos

Os operadores lógicos permitem combinar ou negar condições.

- `and`: ambas as condições devem ser verdadeiras.
- `or`: pelo menos uma das condições deve ser verdadeira.
- `not`: inverte o valor lógico da condição.

**Tabela de verdade**

| A     | B     | A and B | A or B | not A |
| ----- | ----- | ------- | ------ | ----- |
| True  | True  | True    | True   | False |
| True  | False | False   | True   | False |
| False | True  | False   | True   | True  |
| False | False | False   | False  | True  |

**Exemplo**

```python
idade = 19
tem_cartao = False

idade >= 18 and tem_cartao  # False
idade >= 18 or tem_cartao   # True
not tem_cartao             # True
```

A tabela assume operandos booleanos. Em Python, `and` e `or` podem também devolver um dos próprios operandos quando estes não são booleanos.

### Leis de De Morgan

É possível negar condições compostas sem alterar o seu significado:

```python
(not (a and b)) == ((not a) or (not b))
(not (a or b)) == ((not a) and (not b))
```

Estas identidades referem-se a condições booleanas, sendo a e b dois booleanos. Por exemplo, negar "a nota está entre 0 e 20" equivale a verificar se é inferior a 0 ou superior a 20.

```python
nota = 21

not (0 <= nota <= 20)  # True
nota < 0 or nota > 20  # True
```

### Curto-circuito

Python não avalia necessariamente todos os operandos de uma expressão lógica.

- Se a primeira condição de um `and` for falsa, a segunda não é avaliada.
- Se a primeira condição de um `or` for verdadeira, a segunda não é avaliada.

Isto é particularmente útil para evitar erros.

```python
n = 0

print(n != 0 and 24 / n > 3)  # False
```

A divisão não chega a ser executada, porque `n != 0` é falso. Se invertermos a ordem das duas condições, a divisão por zero ocorre antes da validação.

## Entrada e saída de dados

### input()

A função `input()` lê uma linha introduzida pelo utilizador e devolve **sempre uma string**.

```python
nome = input("Nome: ")
print("Olá,", nome)
```

Se pretendermos realizar operações numéricas, devemos converter a entrada:

```python
idade = int(input("Idade: "))
altura = float(input("Altura: "))
```

### print()

A função `print()` apresenta valores no terminal. Podemos apresentar vários argumentos, separados por espaços por defeito.

```python
nome = "Marta"
idade = 20

print(nome, idade)  # Marta 20
```

### f-strings

As _f-strings_ permitem inserir valores ou expressões dentro de texto.

```python
nome = "Marta"
idade = 20

print(f"{nome} terá {idade + 1} anos.")
# Marta terá 21 anos.
```

Para formatar um número real com duas casas decimais, usamos `:.2f`.

```python
preco = 3.5
print(f"{preco:.2f} euros")  # 3.50 euros
```

A formatação altera apenas a apresentação do valor, não o valor original.

**Exemplo: calcular o preço de uma encomenda**

Pretende-se ler a quantidade de artigos, o preço unitário e um desconto, assumindo valores válidos.

```python
quantidade = int(input("Quantidade: "))
preco = float(input("Preço unitário: "))
desconto = float(input("Desconto: "))

total = quantidade * preco - desconto

print(f"Total: {total:.2f} euros")
```

Para as entradas 4, 3.50 e 2, respetivamente, o programa apresenta:

```text
Total: 12.00 euros
```

## Estado e memória

O **estado** de um programa consiste na informação que os seus nomes e objetos representam num determinado momento da execução. Para os primeiros exercícios basta acompanhar os valores associados às variáveis.

As variáveis podem mudar ao longo da execução. Avaliar uma expressão aritmética simples não altera por si só nenhuma variável; uma afetação altera a associação de um nome.

### Tabela de estado (trace)

Um _trace_ permite acompanhar a execução de um programa, registando os valores das variáveis depois de cada instrução.

```python
x = 4
y = x + 3
x = x * 3
y = x - y
```

| Instrução executada |   x |   y |
| ------------------- | --: | --: |
| `x = 4`             |   4 |   — |
| `y = x + 3`         |   4 |   7 |
| `x = x * 3`         |  12 |   7 |
| `y = x - y`         |  12 |   5 |

Repara que alterar `x` para 12 não altera automaticamente `y`. Quando foi calculado o valor de `y`, a expressão utilizou o valor de `x` naquele momento.

### Troca de valores

Podemos trocar os valores de duas variáveis recorrendo a uma variável auxiliar.

```python
a = 3
b = 8

auxiliar = a
a = b
b = auxiliar
```

| Instrução      |   a |   b | auxiliar |
| -------------- | --: | --: | -------: |
| Estado inicial |   3 |   8 |        — |
| `auxiliar = a` |   3 |   8 |        3 |
| `a = b`        |   8 |   8 |        3 |
| `b = auxiliar` |   8 |   3 |        3 |

Sem a variável auxiliar, uma sequência como `a = b; b = a` não realiza a troca: o valor original de a fica perdido para este cálculo.

A forma mais habitual em Python é `a, b = b, a`.

## Composição de programas

A programação estruturada baseia-se em três formas fundamentais de combinar instruções:

- **Sequência:** executar instruções umas a seguir às outras.
- **Alternativa:** escolher o caminho a executar com base numa condição.
- **Repetição:** executar instruções várias vezes (estudada no próximo capítulo).

### Composição sequencial

A instrução seguinte só é executada depois de a anterior terminar normalmente.

```python
largura = 5
altura = largura + 2
area = largura * altura

print(area)  # 35
```

A segunda instrução depende da primeira e a terceira depende das anteriores. Alterar a ordem destas instruções pode causar erros.

### Composição alternativa

Uma condição determina qual dos caminhos será executado. Quando esse caminho termina normalmente, a execução retoma na primeira instrução que está fora da condição.

```text
        Condição
         /    \
       True   False
        |       |
      Ramo A  Ramo B
         \    /
        Continuação
```

## Condições e alternativas

### if

Utilizamos `if` para executar instruções apenas quando uma condição é verdadeira.

```python
temperatura = 32

if temperatura > 30:
    print("Está calor")

print("Fim")
```

Se a temperatura for 25, apenas será impresso "Fim".

Em Python, a **indentação** define quais as instruções que pertencem ao bloco. Por convenção, utilizamos quatro espaços.

### if e else

Se pretendermos escolher entre dois caminhos, utilizamos `else`.

```python
n = 17

if n % 2 == 0:
    print("Par")
else:
    print("Ímpar")
```

É executado um único ramo.

### if, elif e else

Quando existem mais de dois casos, podemos utilizar `elif`.

**Exemplo: classificar um resultado de 0 a 100**

```python
resultado = int(input("Resultado: "))

if resultado < 0 or resultado > 100:
    print("Inválido")
elif resultado < 50:
    print("Insuficiente")
elif resultado < 75:
    print("Suficiente")
elif resultado < 90:
    print("Bom")
else:
    print("Excelente")
```

| Resultado | Classificação |
| --------: | ------------- |
|        -1 | Inválido      |
|        49 | Insuficiente  |
|        50 | Suficiente    |
|        75 | Bom           |
|        90 | Excelente     |
|       101 | Inválido      |

Apenas é executado o primeiro ramo cuja condição for verdadeira. Quando chegamos ao teste `resultado < 75`, já sabemos que o resultado não era inválido nem inferior a 50.

### Vários if ou if/elif?

Estas duas estruturas não têm necessariamente o mesmo comportamento.

```python
n = 12

if n % 2 == 0:
    print("Múltiplo de 2")
if n % 3 == 0:
    print("Múltiplo de 3")
```

Como são dois `if` independentes, o programa imprime as duas mensagens.

```python
n = 12

if n % 2 == 0:
    print("Múltiplo de 2")
elif n % 3 == 0:
    print("Múltiplo de 3")
```

Neste caso, só imprime "Múltiplo de 2", embora 12 também seja múltiplo de 3.

### Ordem dos casos

É importante testar primeiro os casos mais específicos, quando estes estão contidos nos casos mais gerais.

**Exemplo: divisibilidade**

Pretende-se imprimir "Doze" para números múltiplos de 4 e de 6, "Quatro" apenas para os múltiplos de 4 e "Seis" apenas para os múltiplos de 6.

```python
n = 24

if n % 4 == 0 and n % 6 == 0:
    print("Doze")
elif n % 4 == 0:
    print("Quatro")
elif n % 6 == 0:
    print("Seis")
else:
    print(n)
```

Se testássemos primeiro `n % 4 == 0`, nunca chegaríamos ao caso em que o número é simultaneamente múltiplo de 4 e de 6.

### Condições aninhadas

Podemos colocar um `if` dentro de outro `if`. No entanto, se dois casos de recusa tiverem o mesmo comportamento, é possível simplificar a estrutura.

```python
idade = 20
registado = True

if idade >= 18:
    if registado:
        entrada = "Permitida"
    else:
        entrada = "Recusada"
else:
    entrada = "Recusada"
```

A mesma lógica pode ser escrita de forma mais clara:

```python
if idade >= 18 and registado:
    entrada = "Permitida"
else:
    entrada = "Recusada"
```

Como `registado` já é um booleano, não precisamos de escrever `registado == True`.

### Expressão condicional (ternário)

Uma alternativa simples pode ser utilizada como uma expressão que escolhe um de dois valores.

```python
a, b = 8, 13

menor = a if a < b else b

print(menor)  # 8
```

Esta expressão equivale a:

```python
if a < b:
    menor = a
else:
    menor = b
```

A sintaxe é `valor_se_verdadeiro if condição else valor_se_falso`. Deve ser utilizada sobretudo quando a escolha é simples.

### Estado antes e depois de uma condição

Para compreender uma condição, devemos perceber o estado de entrada, identificar o ramo executado e calcular o estado final.

```python
if x > y:
    x = x - y
else:
    y = y + x

z = x + y
```

**Caso 1: x = 9 e y = 4**

| Passo                 |   x |   y |   z |
| --------------------- | --: | --: | --: |
| Estado inicial        |   9 |   4 |   — |
| Ramo if               |   5 |   4 |   — |
| Depois da alternativa |   5 |   4 |   9 |

**Caso 2: x = 3 e y = 4**

| Passo                 |   x |   y |   z |
| --------------------- | --: | --: | --: |
| Estado inicial        |   3 |   4 |   — |
| Ramo else             |   3 |   7 |   — |
| Depois da alternativa |   3 |   7 |  10 |

A última instrução é executada nos dois casos.

#### Variáveis definidas apenas num ramo

Existe um problema frequente quando uma variável é criada apenas num dos caminhos, mas utilizada depois da condição.

```python
pontos = 5

if pontos >= 10:
    nivel = "Avançado"

print(nivel)  # NameError: nivel não foi definido
```

Para garantir que o nome existe em todos os caminhos que chegam ao `print`, podemos acrescentar um `else`.

```python
pontos = 5

if pontos >= 10:
    nivel = "Avançado"
else:
    nivel = "Inicial"

print(nivel)  # Inicial
```

## Erros e testes

### Tipos de erros

| Tipo             | Descrição                                                               | Exemplo                                                           |
| ---------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Erro de sintaxe  | O código não respeita a sintaxe de Python.                              | `print("Olá"` — SyntaxError                                       |
| Erro de execução | O código é sintaticamente válido, mas ocorre um problema ao executá-lo. | `8 / 0` — ZeroDivisionError                                       |
| Erro de lógica   | O programa executa, mas o resultado não corresponde ao pretendido.      | Calcular um total com `preco + quantidade` em vez de multiplicar. |

Algumas exceções comuns:

- `TypeError`: operação incompatível com os tipos envolvidos.
- `ValueError`: um argumento tem um valor inadequado, como `int("dois")`.
- `NameError`: utilização de um nome ainda não definido.
- `ZeroDivisionError`: tentativa de divisão por zero.

### Testar todos os casos

Não basta verificar que um programa funciona para uma entrada. Devemos testar cada ramo e, especialmente, os valores nas fronteiras das condições.

**Exemplo: preço de entrega**

Uma loja cobra 3 euros de portes para encomendas inferiores a 40 euros e oferece portes grátis a partir de 40 euros. Valores negativos são inválidos.

```python
valor = float(input("Valor da encomenda: "))

if valor < 0:
    print("Valor inválido")
else:
    portes = 3 if valor < 40 else 0
    total = valor + portes
    print(f"Total: {total:.2f} euros")
```

| Entrada | Saída esperada     | Caso                           |
| ------: | ------------------ | ------------------------------ |
|      -1 | Valor inválido     | Fora do domínio                |
|       0 | Total: 3.00 euros  | Fronteira inferior             |
|   39.99 | Total: 42.99 euros | Imediatamente antes do limite  |
|      40 | Total: 40.00 euros | Limite incluído                |
|   40.01 | Total: 40.01 euros | Imediatamente depois do limite |

A regra considera válidas as entradas numéricas finitas e não negativas. O tratamento de conversões inválidas por exceções será desenvolvido mais tarde.

**Boas práticas**

- Planear a solução antes de escrever código.
- Usar nomes de variáveis que expliquem a sua finalidade.
- Testar os casos normais, inválidos e de fronteira.
- Evitar condições desnecessariamente complexas e duplicação de código.
- Utilizar comentários quando ajudam a perceber a razão de uma escolha.
- Ler e interpretar a mensagem de erro em vez de alterar o código ao acaso.

---

## Exercícios de revisão

Tenta resolver cada exercício sem recorrer ao interpretador. Depois, verifica a resolução e testa o código.

### Exercício 1 — Valores e tipos

Qual é o resultado e o tipo de cada expressão? Considera cada linha separadamente.

```python
23 // 6
23 % 6
5 / 2
"FP" * 3
int("7.5")
3 + 2 * 4 == 11
```

<details>
<summary>Ver resolução</summary>

| Expressão         | Resultado  | Tipo  |
| ----------------- | ---------- | ----- |
| `23 // 6`         | 3          | int   |
| `23 % 6`          | 5          | int   |
| `5 / 2`           | 2.5        | float |
| `"FP" * 3`        | "FPFPFP"   | str   |
| `int("7.5")`      | ValueError | —     |
| `3 + 2 * 4 == 11` | True       | bool  |

</details>

### Exercício 2 — Estado de memória

Indica os valores de a, b e c no final deste código.

```python
a = 6
b = a + 2
a += 5
b = a - b
c = a * b
```

<details>
<summary>Ver resolução</summary>

| Instrução   |   a |   b |   c |
| ----------- | --: | --: | --: |
| `a = 6`     |   6 |   — |   — |
| `b = a + 2` |   6 |   8 |   — |
| `a += 5`    |  11 |   8 |   — |
| `b = a - b` |  11 |   3 |   — |
| `c = a * b` |  11 |   3 |  33 |

**Resultado:** a = 11, b = 3, c = 33.

</details>

### Exercício 3 — Curto-circuito

O que acontece ao executar as duas expressões, considerando `n = 0`?

```python
n == 0 or 20 / n > 4
20 / n > 4 or n == 0
```

<details>
<summary>Ver resolução</summary>

A primeira devolve `True`: `n == 0` é verdadeiro e a segunda condição não chega a ser avaliada.

A segunda produz um `ZeroDivisionError`: Python tenta executar a divisão antes de verificar se n é zero.

</details>

### Exercício 4 — Condições

Escreve um programa que lê o número de páginas impressas e apresenta o custo:

- Número negativo: mensagem de erro.
- Zero páginas: custo de 0 euros.
- De 1 a 10 páginas: custo fixo de 2 euros.
- Mais de 10 páginas: custo fixo de 4 euros.

<details>
<summary>Ver resolução</summary>

```python
paginas = int(input("Número de páginas: "))

if paginas < 0:
    print("Número inválido")
elif paginas == 0:
    print("0 euros")
elif paginas <= 10:
    print("2 euros")
else:
    print("4 euros")
```

Devemos testar, pelo menos, os valores -1, 0, 1, 10 e 11.

</details>

### Exercício 5 — Composição de programas

Uma biblioteca só permite requisitar um livro se o leitor estiver registado e tiver menos de 3 livros requisitados. Escreve a condição necessária e atribui uma mensagem a uma variável em ambos os casos.

<details>
<summary>Ver resolução</summary>

```python
registado = True
livros = 2

if registado and livros < 3:
    mensagem = "Requisição permitida"
else:
    mensagem = "Requisição recusada"

print(mensagem)
```

Neste exemplo, assumimos que o número de livros é um inteiro não negativo. Como as duas condições são verdadeiras, a requisição é permitida.

</details>
