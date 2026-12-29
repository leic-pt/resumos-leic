---
title: Programação Orientada a Objetos
description: >-
  Classes e objetos.
  Atributos e métodos.
  Identidade e referências.
  Encapsulamento e invariantes.
  Atributos de classe e de instância.
  Tipos abstratos de dados.
  Fila com nós ligados.
  Fila com deque.
  Herança.
  Redefinição de métodos.
  Polimorfismo.
  Composição e delegação.
  Duck typing.
  Métodos especiais.
  Ordenação de objetos.
  Exercícios de revisão.
path: /fp/programacao-orientada-a-objetos
type: content
---

# Programação Orientada a Objetos

```toc

```

## Classes e objetos

A **Programação Orientada a Objetos** (POO, ou _Object-Oriented Programming_, OOP) organiza os programas em objetos que agrupam dados e operações sobre esses dados.

Uma **classe** define a estrutura e o comportamento de um tipo de objeto. Um **objeto**, também chamado instância, é uma entidade concreta criada a partir de uma classe.

Por exemplo, um contador tem um valor atual e operações para incrementar, consultar ou repor esse valor. Podemos criar vários contadores com estados independentes a partir da mesma classe.

| Conceito         | Significado                             |
| ---------------- | --------------------------------------- |
| Classe           | Definição de um tipo de objeto.         |
| Instância        | Objeto criado a partir de uma classe.   |
| Atributo (campo) | Informação associada ao objeto.         |
| Método           | Operação definida na classe.            |
| Estado           | Valores dos atributos num dado momento. |

### Definir uma classe

Em Python, utilizamos a palavra reservada `class`. O método `__init__` é chamado automaticamente quando uma nova instância é inicializada.

```python
class Contador:
    """Representa um contador inteiro não negativo."""

    def __init__(self, inicial: int = 0) -> None:
        if inicial < 0:
            raise ValueError("Valor inicial negativo")
        self.__n = inicial

    def valor(self) -> int:
        return self.__n

    def incrementar(self) -> None:
        self.__n += 1

    def repor(self, inicial: int = 0) -> None:
        if inicial < 0:
            raise ValueError("Valor inicial negativo")
        self.__n = inicial


c1 = Contador()
c2 = Contador(7)

c1.incrementar()
c1.incrementar()
c2.incrementar()

assert c1.valor() == 2
assert c2.valor() == 8
```

A expressão `Contador(7)` cria um objeto e inicializa o seu estado com o valor 7. As duas variáveis c1 e c2 referem instâncias diferentes, com campos independentes.

O método `repor`, que também faz parte da classe, permite alterar o valor do contador, desde que o novo valor seja válido.

### O inicializador **init**

Costumamos chamar `__init__` de construtor, embora, rigorosamente, esse método inicialize uma instância que já foi criada por Python.

- Recebe a instância através de `self`.
- Recebe os argumentos que indicamos ao chamar a classe.
- Inicializa os campos do objeto.
- Não deve devolver um valor diferente de `None`.

```python
class Ponto:
    def __init__(self, x: int, y: int) -> None:
        self.x = x
        self.y = y


p = Ponto(3, 5)
assert p.x == 3
assert p.y == 5
```

A expressão `Ponto(3, 5)` fornece os argumentos `x = 3` e `y = 5`. As afetações colocam esses valores nos atributos `self.x` e `self.y` do novo objeto.

**Atenção:** `x = x` dentro de `__init__` não cria um campo. Para guardar o valor como atributo da instância, temos de utilizar `self.x = x`.

## Atributos e métodos

### O papel de self

`self` refere-se à instância sobre a qual o método está a ser executado. Não é uma palavra reservada, mas é a convenção utilizada para o primeiro parâmetro de métodos de instância.

Quando escrevemos `c.valor()`, Python passa automaticamente o próprio objeto c como primeiro argumento do método.

```python
c = Contador(4)
c.incrementar()
Contador.incrementar(c)

assert c.valor() == 6
assert Contador.valor(c) == 6
```

As chamadas `c.incrementar()` e `Contador.incrementar(c)` executam a mesma implementação neste exemplo. A primeira obtém o método através da instância e passa-lhe automaticamente `self`; na segunda, indicamos explicitamente a instância.

| Expressão           | Significado                                                |
| ------------------- | ---------------------------------------------------------- |
| `self.__n`          | Campo do objeto.                                           |
| `inicial`           | Parâmetro local do método.                                 |
| `c.valor()`         | Chamada a um método no objeto c.                           |
| `Contador.valor(c)` | Chamada explícita ao método com c como primeiro argumento. |

As variáveis locais de uma chamada não são automaticamente guardadas no objeto. Os atributos associados a `self` podem permanecer entre chamadas de métodos.

### Observadores e modificadores

Um **observador** consulta o estado do objeto, sem o alterar. Um **modificador** altera o seu estado de acordo com o contrato da classe.

| Método de Contador | Tipo        | Efeito                                    |
| ------------------ | ----------- | ----------------------------------------- |
| `valor()`          | Observador  | Devolve o valor atual.                    |
| `incrementar()`    | Modificador | Aumenta o valor em 1.                     |
| `repor(inicial)`   | Modificador | Coloca o contador num novo estado válido. |

```python
c = Contador(10)
assert c.valor() == 10
assert c.valor() == 10  # observar não altera o estado
c.incrementar()
assert c.valor() == 11
c.repor(3)
assert c.valor() == 3
```

Nesta classe, os modificadores devolvem `None`, mas isso não é obrigatório para todos os modificadores. Por exemplo, o método de remoção de uma fila modifica o seu estado e devolve o elemento removido.

### Comparação com dataclass

No capítulo de estruturas de dados vimos registos com `@dataclass`. As dataclasses também são classes e podem definir métodos, mas conseguem gerar automaticamente parte do código repetitivo, como um inicializador e, por omissão, a comparação de igualdade pelos campos.

```python
from dataclasses import dataclass


@dataclass
class Produto:
    nome: str
    preco: int

    def preco_total(self, quantidade: int) -> int:
        if quantidade < 0:
            raise ValueError("Quantidade inválida")
        return self.preco * quantidade


produto = Produto("Caderno", 250)
assert produto.preco_total(3) == 750
```

Utilizar `@dataclass` não impede a definição de métodos nem garante, por si só, a validade dos atributos durante a execução. Uma classe escrita manualmente permite controlar explicitamente a inicialização e o acesso ao estado.

## Identidade e referências

Cada objeto possui uma identidade. Dois nomes podem referir-se à mesma instância, mesmo quando nenhum deles foi criado diretamente através de uma nova chamada à classe.

```python
a = Contador(4)
b = a
c = Contador(4)
b.incrementar()

assert a.valor() == 5
assert b.valor() == 5
assert c.valor() == 4
assert a is b
assert a is not c
```

```text
 a -----+
        |--> Contador (valor = 5)
 b -----+

 c --------> Contador (valor = 4)
```

A afetação `b = a` não copia o objeto. Cria outro nome associado à mesma instância. A e b são **aliases** do mesmo objeto.

Se modificarmos o contador através de b, a alteração também pode ser observada através de a.

### Identidade vs igualdade

| Operador | O que verifica                                                               |
| -------- | ---------------------------------------------------------------------------- |
| `is`     | Se os dois operandos são o mesmo objeto.                                     |
| `==`     | Se os operandos são iguais segundo a implementação de igualdade do seu tipo. |

```python
a = Contador(6)
b = Contador(6)
assert a.valor() == b.valor()
assert a is not b
assert a != b
```

Embora os valores observados sejam iguais, estas instâncias são distintas. Como a classe `Contador` não define `__eq__`, a igualdade padrão entre estas instâncias distintas também é falsa.

Podemos criar um contador independente copiando apenas o valor observado pela interface pública.

```python
copia = Contador(a.valor())
copia.incrementar()
assert a.valor() == 6
assert copia.valor() == 7
```

### Passagem de objetos como argumentos

Quando passamos uma instância a uma função, esta recebe uma referência para o mesmo objeto. Se a função chamar um método modificador, poderemos observar as alterações fora da função.

```python
def incrementa_duas_vezes(contador: Contador) -> None:
    contador.incrementar()
    contador.incrementar()


c = Contador(3)
incrementa_duas_vezes(c)
assert c.valor() == 5
```

Atribuir uma nova instância ao parâmetro local não altera a referência do nome do chamador:

```python
def troca_local(contador: Contador) -> None:
    contador = Contador(100)
    contador.incrementar()


troca_local(c)
assert c.valor() == 5
```

Esta é a mesma regra do modelo de memória estudado anteriormente: modificar um objeto e reafetar um nome são operações diferentes.

## Encapsulamento e invariantes

O **encapsulamento** consiste em organizar os dados e as operações que os utilizam, expondo uma interface pública e evitando que os clientes dependam desnecessariamente dos detalhes da representação.

O cliente é o código que utiliza o objeto, normalmente através dos métodos que fazem parte do seu contrato.

### Invariante de representação

Um **invariante** é uma propriedade que deve ser verdadeira para todos os estados válidos do objeto.

No nosso contador, `__n >= 0` é o invariante: o valor nunca pode ser negativo. Assumimos que os valores fornecidos respeitam as anotações de tipo (inteiros).

Para manter o invariante:

1. O inicializador estabelece um estado válido.
2. Os métodos públicos preservam esse estado válido após cada chamada bem-sucedida.
3. As operações rejeitadas, quando assim definido pelo contrato, deixam o estado anterior intacto.

```python
c = Contador(5)
c.repor(2)
try:
    c.repor(-3)
except ValueError:
    print("Valor rejeitado")
assert c.valor() == 2
```

É essencial validar os dados **antes** de alterar o estado. Se tivéssemos feito primeiro `self.__n = inicial` e só depois verificássemos se o valor era negativo, uma exceção poderia deixar o objeto num estado inválido.

As anotações de tipo, como `n: int`, ajudam ferramentas como mypy, mas não garantem automaticamente, em tempo de execução, que o valor tem o tipo correto ou satisfaz o invariante.

### Atributos públicos e não públicos

Python utiliza convenções para distinguir os campos que fazem parte da interface dos que pertencem à implementação interna.

| Nome                  | Significado habitual                       |
| --------------------- | ------------------------------------------ |
| `nome`                | Atributo público.                          |
| `_nome`               | Uso interno por convenção.                 |
| `__nome`              | Nome sujeito a _name mangling_.            |
| `__init__`, `__str__` | Métodos especiais reconhecidos por Python. |

_Name mangling_ é a transformação de um identificador que começa por dois underscores e não termina em dois underscores. Por exemplo, `__n` na classe `Contador` é transformado em `_Contador__n` na implementação.

Esta transformação ajuda a evitar colisões acidentais de nomes, especialmente entre classes relacionadas por herança. Não constitui uma proteção de segurança nem privacidade absoluta.

É possível aceder deliberadamente à representação interna usando o nome transformado, mas o código cliente deve utilizar os métodos públicos e respeitar o contrato da classe.

### Exemplo: uma conta com saldo não negativo

Imaginemos uma classe que representa uma conta simples. Cada conta guarda o titular e o saldo em cêntimos, de forma a utilizar inteiros e evitar imprecisões de números de vírgula flutuante.

```python
class Conta:
    """Conta com saldo não negativo, representado em cêntimos."""

    def __init__(self, titular: str, saldo: int = 0) -> None:
        if saldo < 0:
            raise ValueError("Saldo inicial negativo")
        self.__titular = titular
        self.__saldo = saldo

    def titular(self) -> str:
        return self.__titular

    def saldo(self) -> int:
        return self.__saldo

    def depositar(self, valor: int) -> None:
        if valor <= 0:
            raise ValueError("Valor de depósito inválido")
        self.__saldo += valor

    def levantar(self, valor: int) -> None:
        if valor <= 0 or valor > self.__saldo:
            raise ValueError("Valor de levantamento inválido")
        self.__saldo -= valor


conta = Conta("Marta", 1500)
conta.depositar(750)
conta.levantar(400)
assert conta.saldo() == 1850
```

O invariante é `__saldo >= 0`. O saldo inicial não pode ser negativo, os depósitos têm de ser positivos e os levantamentos só são autorizados se não tornarem o saldo negativo.

| Operação             | Saldo anterior | Saldo posterior |
| -------------------- | -------------: | --------------: |
| Criar conta          |              — |            1500 |
| Depositar 750        |           1500 |            2250 |
| Levantar 400         |           2250 |            1850 |
| Tentar levantar 2000 |           1850 |  1850 (exceção) |

```python
try:
    conta.levantar(2000)
except ValueError:
    print("Levantamento rejeitado")

assert conta.saldo() == 1850
```

Este é um exemplo didático de invariantes, não uma implementação de um sistema bancário real.

## Atributos de classe e de instância

Um **atributo de instância** pertence a um objeto específico. Um **atributo de classe** pertence à própria classe e pode ser encontrado pelas instâncias que não possuam um atributo com o mesmo nome.

### Atributos de classe

```python
class Veiculo:
    categoria = "transporte"

    def __init__(self, matricula: str) -> None:
        self.matricula = matricula


v1 = Veiculo("AA-01-BB")
v2 = Veiculo("CC-02-DD")
assert v1.categoria == v2.categoria == "transporte"
assert v1.matricula != v2.matricula
```

`categoria` pertence à classe, enquanto cada veículo possui a sua própria `matricula`.

### O problema dos atributos mutáveis partilhados

Se definirmos uma lista diretamente no corpo da classe, ela será partilhada pelas instâncias que utilizem esse atributo de classe.

```python
class GrupoErrado:
    nomes: list[str] = []


g1 = GrupoErrado()
g2 = GrupoErrado()
g1.nomes.append("Leonor")
assert g2.nomes == ["Leonor"]
assert g1.nomes is g2.nomes
```

```text
g1 ----+
       +----> GrupoErrado.nomes ----> [Leonor]
g2 ----+
```

Isto pode ser desejável se o objetivo for partilhar realmente os dados, mas é um erro se cada grupo precisar da sua própria lista.

A solução consiste em criar a lista no inicializador de cada instância.

```python
class Grupo:
    def __init__(self) -> None:
        self.nomes: list[str] = []


g1 = Grupo()
g2 = Grupo()
g1.nomes.append("Leonor")
assert g1.nomes == ["Leonor"]
assert g2.nomes == []
assert g1.nomes is not g2.nomes
```

Agora cada chamada a `Grupo()` cria uma lista nova.

Nota que `g1.nomes.append(...)` modifica o objeto lista; não cria um atributo de instância que esconda o atributo de classe. Já uma afetação `g1.nomes = []`, na primeira versão, criaria um atributo específico de g1.

## Tipos abstratos de dados

Um **tipo abstrato de dados (TAD)** descreve um conjunto de operações e o seu comportamento, independentemente da forma concreta como os dados são armazenados.

Uma classe permite implementar um TAD, disponibilizando métodos que o cliente pode chamar sem conhecer a representação interna.

### O TAD fila

Como vimos no capítulo de grafos, uma fila segue a regra FIFO (_First In, First Out_): o primeiro elemento que entra é o primeiro a sair.

O nosso TAD fila possui as seguintes operações:

| Operação     | Comportamento                              |
| ------------ | ------------------------------------------ |
| `enqueue(v)` | Acrescenta v no fim da fila.               |
| `dequeue()`  | Remove e devolve o primeiro elemento.      |
| `front()`    | Devolve o primeiro elemento sem o remover. |
| `is_empty()` | Indica se a fila está vazia.               |
| `len(q)`     | Devolve o número de elementos.             |

**Contrato:** a fila não tem uma capacidade máxima definida nesta implementação. Se tentarmos consultar ou remover o primeiro elemento de uma fila vazia, é lançada uma exceção `IndexError`. Uma operação rejeitada mantém a fila válida e inalterada.

O cliente conhece o comportamento FIFO, mas não precisa de saber se a fila é implementada com uma lista, com `deque` ou com nós ligados. Nesta matéria vamos implementar duas representações.

## Fila com nós ligados

Uma fila pode ser representada por uma cadeia de objetos, em que cada objeto guarda um valor e uma referência para o objeto seguinte.

### Classe ListNode

Cada nó contém:

- `val`: o valor armazenado.
- `next`: uma referência para o próximo nó, ou `None` se for o último.

```python
class ListNode:
    def __init__(self, val: object,
                 nxt: "ListNode | None" = None) -> None:
        self.val = val
        self.next = nxt


terceiro = ListNode(8)
segundo = ListNode(3, terceiro)
primeiro = ListNode(6, segundo)
assert primeiro.next is segundo
assert segundo.next is terceiro
assert terceiro.next is None
```

```text
primeiro       segundo         terceiro
[6 | next] --> [3 | next] ---> [8 | None]
```

A anotação `object` permite representar valores de diferentes tipos. `"ListNode | None"` é uma referência ao tipo da própria classe, escrita entre aspas para permitir a sua utilização antes de a classe ter terminado de ser definida.

A ligação guarda uma referência, e não uma cópia do nó seguinte.

Podemos percorrer a cadeia enquanto o nó atual existir:

```python
atual = primeiro
valores = []
while atual is not None:
    valores.append(atual.val)
    atual = atual.next
assert valores == [6, 3, 8]
```

### O nó sentinela

Nesta implementação, a fila começa com um **sentinela**, um nó auxiliar que não representa um elemento real.

Guardamos três atributos privados:

- `__head`: referência para o sentinela, que permanece no início.
- `__tail`: referência para o último nó real, ou para o sentinela se a fila estiver vazia.
- `__size`: número de elementos reais.

Uma fila vazia é representada deste modo:

```text
__head ---+
          v
       [ * | None ]
          ^
__tail ---+

__size = 0
```

O símbolo `*` representa o sentinela. O valor que guarda (`None` neste exemplo) não faz parte da fila. Uma fila pode guardar `None` como elemento real, porque isso não é o mesmo que a ausência de um nó seguinte.

Com três elementos, 6, 3 e 8:

```text
__head                                      __tail
   |                                           |
   v                                           v
[ * | next ] ---> [6 | next] ---> [3 | next] ---> [8 | None]

__size = 3
```

### Invariantes da fila

- `__head` refere sempre o sentinela e nunca é removido.
- `__head.next` refere o primeiro nó real, ou `None` se não existir nenhum.
- `__tail` refere o último nó real, quando a fila não está vazia.
- O último nó possui `next is None`.
- `__size` corresponde ao número de nós reais.
- Quando `__size == 0`, `__tail is __head` e `__head.next is None`.

### Inserir um elemento: enqueue

Para inserir o elemento 8 numa fila que contém 6 e 3:

```text
Antes:

sentinela --> [6] --> [3] --> None
                      ^
                    __tail

Depois:

sentinela --> [6] --> [3] --> [8] --> None
                              ^
                            __tail
```

São necessárias três alterações:

1. Criar um novo nó com o valor 8 e sem nó seguinte.
2. Associar o campo `next` da antiga cauda ao novo nó e atualizar a referência `__tail`.
3. Incrementar o tamanho da fila.

O código da operação é:

```text
new_node = ListNode(val)
self.__tail.next = new_node
self.__tail = new_node
self.__size += 1
```

Não precisamos de percorrer a cadeia para encontrar o último nó, porque já possuímos a referência `__tail`. A operação realiza um número constante de alterações, tendo custo `O(1)`.

A primeira inserção funciona com exatamente o mesmo código: a cauda anterior é o sentinela, logo o seu `next` passa a referir o novo nó real.

### Remover um elemento: dequeue

Para retirar o primeiro valor de uma fila que contém 6, 3 e 8:

```text
Antes:

sentinela --> [6] --> [3] --> [8] --> None
                ^               ^
              frente          __tail

Depois:

sentinela ----------> [3] --> [8] --> None
                       ^       ^
                     frente  __tail
```

Devemos guardar o primeiro nó, obter o valor e alterar `__head.next` para referir o nó que está a seguir.

```text
first = self.__head.next
result = first.val
self.__head.next = first.next
```

O sentinela é conservado. O nó removido deixa de fazer parte da cadeia e o valor da frente é devolvido.

Antes de aceder ao primeiro nó, é obrigatório verificar se a fila está vazia. Se estiver, lançamos `IndexError` sem modificar qualquer atributo.

### Caso especial: remover o último elemento

Se a fila tiver apenas o valor 8, ao removê-lo o campo `__head.next` passa a ser `None`.

A referência `__tail` também tem de voltar a referir o sentinela:

```text
Antes:

__head --> [ * ] --> [8] --> None
                      ^
                    __tail

Depois:

__head --> [ * ] --> None
             ^
           __tail
```

Se esquecermos esta atualização, a cauda continuará a referir o nó removido. Uma nova inserção ligaria o nó novo à cadeia separada da fila, tornando a estrutura incoerente.

### Implementação completa de LQueue

```python
class LQueue:
    """Fila FIFO implementada com nós ligados e um sentinela."""

    def __init__(self) -> None:
        sentinel = ListNode(None)
        self.__head = sentinel
        self.__tail = sentinel
        self.__size = 0

    def enqueue(self, val: object) -> None:
        new_node = ListNode(val)
        self.__tail.next = new_node
        self.__tail = new_node
        self.__size += 1

    def dequeue(self) -> object:
        if self.__size == 0:
            raise IndexError("Fila vazia")

        first = self.__head.next
        assert first is not None
        result = first.val
        self.__head.next = first.next

        if self.__head.next is None:
            self.__tail = self.__head

        self.__size -= 1
        return result

    def front(self) -> object:
        if self.__size == 0:
            raise IndexError("Fila vazia")
        first = self.__head.next
        assert first is not None
        return first.val

    def is_empty(self) -> bool:
        return self.__size == 0

    def __len__(self) -> int:
        return self.__size

    def __str__(self) -> str:
        elems = []
        cur = self.__head.next
        while cur is not None:
            elems.append(str(cur.val))
            cur = cur.next
        return "Queue[" + ", ".join(elems) + "]"
```

`assert first is not None` expressa uma propriedade da representação interna: se o tamanho é positivo, a frente tem de existir. Também ajuda o verificador de tipos a reconhecer que `first` não é `None` nas instruções seguintes.

Não utilizamos `assert` para validar se a fila está vazia, pois as asserções podem ser desativadas. A exceção `IndexError`, prevista no contrato público, é lançada através de uma verificação explícita.

`__len__` permite escrever `len(q)` e `__str__` permite obter uma representação textual utilizando `str(q)` ou `print(q)`.

### Utilização da fila

```python
q = LQueue()
assert q.is_empty()

q.enqueue(6)
q.enqueue(3)
q.enqueue(8)
assert len(q) == 3
assert q.front() == 6
assert str(q) == "Queue[6, 3, 8]"
assert len(q) == 3  # consultar a frente não remove elementos

assert q.dequeue() == 6
assert q.dequeue() == 3
assert q.front() == 8
assert len(q) == 1
assert q.dequeue() == 8
assert q.is_empty()

q.enqueue(12)
assert q.front() == 12
assert len(q) == 1
```

| Operação      | Valores na fila (frente → cauda) | Resultado da operação |
| ------------- | -------------------------------- | --------------------- |
| Criar q       | `[]`                             | —                     |
| `enqueue(6)`  | `[6]`                            | `None`                |
| `enqueue(3)`  | `[6, 3]`                         | `None`                |
| `enqueue(8)`  | `[6, 3, 8]`                      | `None`                |
| `front()`     | `[6, 3, 8]`                      | 6                     |
| `dequeue()`   | `[3, 8]`                         | 6                     |
| `dequeue()`   | `[8]`                            | 3                     |
| `dequeue()`   | `[]`                             | 8                     |
| `enqueue(12)` | `[12]`                           | `None`                |

Repara que podemos reutilizar uma fila após remover todos os seus elementos, precisamente porque a referência da cauda regressa ao sentinela quando a fila fica vazia.

### Consultar ou remover uma fila vazia

```python
q = LQueue()

for operacao in (q.front, q.dequeue):
    try:
        operacao()
    except IndexError:
        print("Operação rejeitada: fila vazia")
    else:
        raise AssertionError("Devia ter sido lançada uma exceção")
    assert q.is_empty()

q.enqueue(None)
assert not q.is_empty()
assert q.dequeue() is None
assert q.is_empty()
```

`None` pode ser um elemento válido nesta fila. O erro de fila vazia é representado por uma exceção e não pelo retorno de `None`, permitindo distinguir claramente as duas situações.

### Complexidade das operações

| Operação         | Tempo                                                | Explicação                              |
| ---------------- | ---------------------------------------------------- | --------------------------------------- |
| Criar fila vazia | `O(1)`                                               | Criar o sentinela e as referências.     |
| `enqueue`        | `O(1)`                                               | Utiliza a referência para a cauda.      |
| `dequeue`        | `O(1)`                                               | Altera a ligação do sentinela.          |
| `front`          | `O(1)`                                               | Acede ao primeiro nó real.              |
| `is_empty`       | `O(1)`                                               | Consulta o tamanho.                     |
| `len`            | `O(1)`                                               | Devolve o tamanho guardado.             |
| `str`            | `O(n)` mais o custo de converter e juntar os valores | Percorre os nós para construir o texto. |

A representação necessita de `O(n)` nós para n elementos reais, mais o sentinela. A referência à cauda e o tamanho são mantidos explicitamente para evitar percursos repetidos.

## Fila com deque

A classe `deque`, do módulo `collections`, já disponibiliza operações eficientes nos dois extremos, nomeadamente `append` e `popleft`.

Podemos implementar o mesmo TAD fila usando um objeto dessa classe em vez de uma cadeia de nós ligados.

```python
from collections import deque


class DequeQueue:
    """Fila FIFO implementada através de collections.deque."""

    def __init__(self) -> None:
        self.__data: deque[object] = deque()

    def enqueue(self, val: object) -> None:
        self.__data.append(val)

    def dequeue(self) -> object:
        if not self.__data:
            raise IndexError("Fila vazia")
        return self.__data.popleft()

    def front(self) -> object:
        if not self.__data:
            raise IndexError("Fila vazia")
        return self.__data[0]

    def is_empty(self) -> bool:
        return not self.__data

    def __len__(self) -> int:
        return len(self.__data)

    def __str__(self) -> str:
        return "Queue[" + ", ".join(str(v) for v in self.__data) + "]"
```

Neste caso, o estado está guardado num objeto `deque` que possui a sua própria representação. Não precisamos de definir os nós, nem manter manualmente o tamanho ou as referências para a frente e a cauda.

Através da interface pública, ambas as classes apresentam o mesmo comportamento.

### Testar operações observáveis

Um teste de um TAD deve verificar o seu contrato através das operações públicas, em vez de consultar diretamente os seus campos privados.

```python
def verifica_fila(q: LQueue | DequeQueue) -> None:
    assert q.is_empty()
    assert len(q) == 0
    q.enqueue("P")
    q.enqueue("Q")
    assert q.front() == "P"
    assert len(q) == 2
    assert q.dequeue() == "P"
    assert q.dequeue() == "Q"
    assert q.is_empty()

    for operacao in (q.front, q.dequeue):
        try:
            operacao()
        except IndexError:
            pass
        else:
            raise AssertionError("Fila vazia aceite indevidamente")

    q.enqueue("R")
    assert q.dequeue() == "R"
    assert len(q) == 0


verifica_fila(LQueue())
verifica_fila(DequeQueue())
```

O teste assume que recebe uma fila inicialmente vazia e deixa-a vazia. Utilizamos uma união de tipos para aceitar estas duas implementações nas anotações.

Mesmo que alteremos a representação interna de uma classe, o teste deve continuar válido se o contrato público for preservado.

### Um cliente comum às duas filas

```python
for ClasseFila in (LQueue, DequeQueue):
    q = ClasseFila()
    q.enqueue("P")
    q.enqueue("Q")
    assert q.dequeue() == "P"
    assert q.dequeue() == "Q"
    assert q.is_empty()
```

As classes não têm nenhum antepassado definido por nós em comum, mas as duas disponibilizam os métodos de fila que o cliente precisa. Esta é uma aplicação de polimorfismo em Python.

### Construir novas operações através da interface

Podemos implementar uma função que retira todos os elementos pela ordem FIFO, sem conhecer a representação interna da fila.

```python
def retira_todos(q: LQueue | DequeQueue) -> list[object]:
    resultado = []
    while not q.is_empty():
        resultado.append(q.dequeue())
    return resultado


for ClasseFila in (LQueue, DequeQueue):
    q = ClasseFila()
    for x in [9, "B", 2]:
        q.enqueue(x)
    assert retira_todos(q) == [9, "B", 2]
    assert q.is_empty()
```

A função altera a fila recebida e deixa-a vazia. Como efetua n remoções e constrói uma lista com n elementos, possui custo temporal `O(n)` e cria uma lista de resultado de tamanho `O(n)`.

## Herança

A **herança** permite definir uma classe que reutiliza e especializa o comportamento de outra classe.

- A classe original é chamada **classe base**, superclasse ou classe mãe.
- A classe que herda é chamada **subclasse** ou classe derivada.
- Uma subclasse pode reutilizar métodos, acrescentar novos métodos e campos, ou redefinir métodos existentes.

A herança é apropriada quando existe uma relação do tipo **é um** (_is-a_). Uma tarifa de consumo é uma tarifa, mas uma assinatura que tem uma tarifa não é uma tarifa.

### Classe base: Tarifa

Vamos considerar um serviço que disponibiliza dois planos de chamadas:

- **Tarifa fixa:** custa 600 cêntimos, qualquer que seja o consumo.
- **Tarifa de consumo:** custa 350 cêntimos, tem 50 minutos incluídos e custa 15 cêntimos por minuto adicional.

Ambas têm um nome, um preço fixo e uma operação `custo(minutos)` comum, embora o cálculo seja diferente. Os preços são representados em cêntimos, utilizando inteiros.

Começamos por definir uma classe base, cuja implementação calcula uma tarifa fixa.

```python
class Tarifa:
    def __init__(self, nome: str, fixo: int) -> None:
        if not nome or fixo < 0:
            raise ValueError("Tarifa inválida")
        self.nome = nome
        self.fixo = fixo

    def custo(self, minutos: int) -> int:
        if minutos < 0:
            raise ValueError("Consumo negativo")
        return self.fixo

    def resumo(self, minutos: int) -> str:
        valor = self.custo(minutos)
        return f"{self.nome}: {valor} cêntimos"

    def __str__(self) -> str:
        return self.nome


fixa = Tarifa("Fixa", 600)
assert fixa.custo(0) == 600
assert fixa.custo(90) == 600
assert fixa.resumo(90) == "Fixa: 600 cêntimos"
```

A classe possui um nome não vazio e um preço fixo não negativo. O contrato de `custo` aceita um número inteiro de minutos não negativo, devolve um custo inteiro não negativo e não modifica a tarifa. Um consumo negativo provoca `ValueError`.

O método `resumo` utiliza o resultado de `custo` para produzir uma string que inclui o nome e o preço. O método `__str__` devolve apenas o nome, pois não recebe informação sobre o consumo.

### Declarar uma subclasse

Para indicar que uma classe herda de outra, colocamos a classe base entre parênteses após o nome da subclasse.

```python
class TarifaProvisoria(Tarifa):
    pass


t = TarifaProvisoria("Flex", 350)
assert t.nome == "Flex"
assert t.custo(90) == 350
```

`pass` é uma instrução que não faz nada. A subclasse provisória ainda não acrescenta comportamento: herda os métodos e o inicializador da classe base.

Não precisamos de copiar o código de `Tarifa` para `TarifaProvisoria`.

```text
            Tarifa
               ^
               | herda de
        TarifaProvisoria
```

### Um objeto, não duas instâncias encaixadas

Ao criar uma instância de uma subclasse, não são criados um objeto da classe base e outro da subclasse. Existe uma única instância, com os campos que a sua inicialização estabelece.

```python
assert isinstance(t, TarifaProvisoria)
assert isinstance(t, Tarifa)
assert type(t) is TarifaProvisoria
assert issubclass(TarifaProvisoria, Tarifa)
```

- `type(t)` devolve o tipo concreto do objeto.
- `isinstance(t, Tarifa)` verifica se a instância pertence a `Tarifa` ou a uma subclasse dessa classe.
- `issubclass(A, B)` verifica a relação de herança entre as classes A e B.

Todos os métodos recebem a mesma instância como `self`, mesmo que a implementação do método se encontre na classe base.

### Inicializar uma subclasse com super()

A tarifa de consumo precisa de dois campos adicionais:

- `incluidos`: número de minutos incluídos na tarifa.
- `por_minuto`: preço adicional por cada minuto acima do limite.

Se redefinirmos `__init__` numa subclasse, Python não chama automaticamente o inicializador da base. Podemos utilizar `super().__init__(...)` para executar a versão da base e inicializar os campos comuns, na mesma instância.

```python
class TarifaConsumo(Tarifa):
    def __init__(self, nome: str, fixo: int,
                 incluidos: int, por_minuto: int) -> None:
        super().__init__(nome, fixo)
        if incluidos < 0 or por_minuto < 0:
            raise ValueError("Franquia inválida")
        self.incluidos = incluidos
        self.por_minuto = por_minuto

    def custo(self, minutos: int) -> int:
        base = super().custo(minutos)
        extra = max(0, minutos - self.incluidos)
        return base + extra * self.por_minuto


flex = TarifaConsumo("Flex", 350, 50, 15)
assert flex.nome == "Flex"
assert flex.fixo == 350
assert flex.incluidos == 50
assert flex.por_minuto == 15
```

```text
                      Tarifa
                         ^
                         |
                  TarifaConsumo
                         |
                         v
       flex (um único objeto TarifaConsumo)
       nome = "Flex"
       fixo = 350
       incluidos = 50
       por_minuto = 15
```

O primeiro `super()` permite reutilizar a validação e a inicialização de `nome` e `fixo`. Os campos adicionais são inicializados na própria subclasse.

Na herança simples deste exemplo, `super()` procura as próximas implementações na classe base. De forma geral, procura-as segundo a ordem de resolução de métodos da classe, não criando um novo objeto para representar a base.

### Erro comum: esquecer a inicialização da base

```python
class TarifaIncompleta(Tarifa):
    def __init__(self, nome: str, fixo: int) -> None:
        self.nome = nome


t_incompleta = TarifaIncompleta("Teste", 250)
try:
    t_incompleta.custo(10)
except AttributeError:
    print("O campo fixo não foi inicializado")
```

A construção não lança necessariamente uma exceção, pois Python permite que a subclasse crie apenas alguns atributos. No entanto, o método herdado `custo` tenta aceder ao atributo `fixo`, que nunca foi criado.

A correção consiste em inicializar a parte herdada:

```python
class TarifaCorrigida(Tarifa):
    def __init__(self, nome: str, fixo: int) -> None:
        super().__init__(nome, fixo)


assert TarifaCorrigida("Teste", 250).custo(10) == 250
```

Nesta classe, como não há nenhuma inicialização adicional, seria ainda mais simples não redefinir `__init__`: o inicializador da classe base seria herdado normalmente.

## Redefinição de métodos

A **redefinição de métodos** (_method overriding_) consiste em declarar numa subclasse um método com o mesmo nome de um método da classe base, fornecendo uma implementação especializada.

Na classe `TarifaConsumo`, redefinimos `custo`.

```text
Tarifa.custo(minutos) = preço fixo

TarifaConsumo.custo(minutos) = preço fixo + excedente × preço por minuto

excedente = max(0, minutos - minutos incluídos)
```

Dentro de `TarifaConsumo.custo`, a chamada `super().custo(minutos)` executa a implementação da classe base. Ela devolve o preço fixo e valida se o consumo é não negativo.

Depois calculamos o excedente. A função `max(0, ...)` impede que exista um excedente negativo quando o consumo não ultrapassa os minutos incluídos.

### Comparar as duas implementações

```python
assert fixa.custo(0) == 600
assert flex.custo(0) == 350
assert flex.custo(50) == 350
assert flex.custo(51) == 365
assert flex.custo(90) == 950
```

| Consumo |  Tarifa Fixa |  Tarifa Flex |
| ------: | -----------: | -----------: |
|   0 min | 600 cêntimos | 350 cêntimos |
|  50 min | 600 cêntimos | 350 cêntimos |
|  51 min | 600 cêntimos | 365 cêntimos |
|  90 min | 600 cêntimos | 950 cêntimos |

Para 90 minutos, a tarifa flexível calcula `350 + (90 - 50) × 15 = 950` cêntimos.

A operação pedida é a mesma (`custo`), mas o resultado depende do tipo concreto do objeto.

### super() vs self

Dentro de um método de instância, `self.custo(...)` procura o método `custo` tendo em conta a classe concreta do objeto.

Se utilizássemos `self.custo(minutos)` dentro da redefinição de `TarifaConsumo.custo` para obter o preço base, voltaríamos a chamar o mesmo método. Isso provocaria recursão sem caso base.

`super().custo(minutos)` procura a implementação seguinte na hierarquia, permitindo reutilizar a lógica da classe base.

| Chamada                                    | Comportamento neste exemplo                               |
| ------------------------------------------ | --------------------------------------------------------- |
| `self.custo(m)`                            | Procura o método a partir do tipo concreto do objeto.     |
| `super().custo(m)` dentro de TarifaConsumo | Executa `Tarifa.custo` com o mesmo self.                  |
| `Tarifa.custo(flex, m)`                    | Executa diretamente a implementação identificada na base. |

### Um método herdado pode chamar um método redefinido

O método `resumo` foi definido em `Tarifa`, mas chama `self.custo(minutos)`. Quando o executamos numa instância de `TarifaConsumo`, o self continua a referir essa instância.

```python
assert fixa.resumo(90) == "Fixa: 600 cêntimos"
assert flex.resumo(90) == "Flex: 950 cêntimos"
assert Tarifa.custo(flex, 90) == 350
```

```text
flex.resumo(90)
    |
    v
Tarifa.resumo(self = flex, minutos = 90)
    |
    v
self.custo(90)
    |
    v
TarifaConsumo.custo(self = flex, minutos = 90)
    |
    v
super().custo(90) -> Tarifa.custo(self = flex, minutos = 90)
    |                              |
    |                              v
    |                             350
    v
350 + 40 × 15 = 950
    |
    v
"Flex: 950 cêntimos"
```

O método herdado não fica limitado às implementações da classe onde foi definido. As chamadas internas através de `self` podem utilizar métodos redefinidos pela subclasse.

Chamamos a isto **seleção dinâmica do método**: a implementação selecionada numa chamada normal depende do objeto que recebe a chamada.

## Polimorfismo

O **polimorfismo** permite utilizar a mesma operação sobre objetos de diferentes classes, sendo cada objeto responsável pela sua própria implementação dessa operação.

Um cliente polimórfico utiliza uma interface comum, sem ter de distinguir manualmente a classe concreta de cada objeto.

### Exemplo: faturação de vários consumos

Queremos receber uma lista de pares `(tarifa, minutos)` e calcular o custo total.

```python
def faturar(consumos: list[tuple[Tarifa, int]]) -> int:
    total = 0
    for tarifa, minutos in consumos:
        total += tarifa.custo(minutos)
    return total


consumos: list[tuple[Tarifa, int]] = [
    (Tarifa("Fixa", 600), 90),
    (TarifaConsumo("Flex", 350, 50, 15), 90),
    (TarifaConsumo("Flex", 350, 50, 15), 30),
]
assert faturar(consumos) == 1900
```

O total é 600 + 950 + 350 = 1900 cêntimos. A função `faturar` não precisa de saber como é efetuado o cálculo de cada tarifa: utiliza apenas `tarifa.custo(minutos)`.

Se acrescentarmos um novo plano, podemos especializar o comportamento numa nova classe sem alterar a função `faturar`.

### Acrescentar uma nova especialização

Por exemplo, queremos uma tarifa cujo custo corresponde ao preço fixo somado a dois cêntimos por minuto utilizado, sem minutos incluídos.

```python
class TarifaPorMinuto(Tarifa):
    def __init__(self, nome: str, fixo: int, por_minuto: int) -> None:
        super().__init__(nome, fixo)
        if por_minuto < 0:
            raise ValueError("Preço por minuto inválido")
        self.por_minuto = por_minuto

    def custo(self, minutos: int) -> int:
        return super().custo(minutos) + minutos * self.por_minuto


economica = TarifaPorMinuto("Económica", 200, 2)
assert economica.custo(90) == 380
assert faturar([(fixa, 90), (flex, 90), (economica, 90)]) == 1930
```

A função de faturação permanece igual, porque a nova subclasse disponibiliza uma implementação compatível com o contrato de `Tarifa.custo`.

Evitaríamos escrever uma sequência de `if isinstance(tarifa, ...)` apenas para decidir qual a fórmula a utilizar. Cada fórmula deve estar na sua respetiva classe.

### Preservar o contrato da classe base

Uma subclasse não deve contrariar as promessas em que o cliente da classe base confia.

Para `Tarifa.custo`, o contrato determina que a operação:

- aceita valores inteiros não negativos para os minutos;
- rejeita minutos negativos através de `ValueError`;
- devolve um preço inteiro não negativo;
- não modifica o estado da tarifa.

As subclasses podem alterar a fórmula, desde que preservem essas propriedades.

Este princípio é frequentemente chamado **princípio de substituição** (de Liskov): um cliente que espera uma instância da classe base deve poder utilizar uma subclasse sem ter de alterar as suas expectativas relativamente ao contrato comum.

### Exemplo de redefinição incorreta

Considera esta subclasse que não reutiliza nem repete a validação do consumo:

```python
class TarifaSemValidacao(TarifaConsumo):
    def custo(self, minutos: int) -> int:
        extra = max(0, minutos - self.incluidos)
        return self.fixo + extra * self.por_minuto


t_errada = TarifaSemValidacao("Flex", 350, 50, 15)
assert t_errada.custo(90) == 950
assert t_errada.custo(-5) == 350  # contrato violado
```

Para consumos válidos, a fórmula produz o resultado correto. Contudo, `custo(-5)` devolve 350 em vez de lançar `ValueError`, contrariando o contrato da classe base.

A versão correta de `TarifaConsumo` utiliza `super().custo(minutos)` antes de calcular o excedente. Isto reutiliza a validação em vez de a duplicar.

### Testar o contrato para diferentes classes

```python
def verificar_tarifa(t: Tarifa) -> None:
    for minutos in (0, 1, 50, 51, 90):
        valor = t.custo(minutos)
        assert isinstance(valor, int) and valor >= 0

    try:
        t.custo(-1)
    except ValueError:
        pass
    else:
        raise AssertionError("Aceitou consumo negativo")


verificar_tarifa(fixa)
verificar_tarifa(flex)
verificar_tarifa(economica)
```

O mesmo teste verifica todas as classes através da interface comum. Podemos acrescentar testes para confirmar o cálculo específico de cada plano e a ausência de alterações do estado.

```python
assert flex.custo(50) == 350
assert flex.custo(51) == 365
estado = (flex.nome, flex.fixo, flex.incluidos, flex.por_minuto)
flex.custo(90)
assert (flex.nome, flex.fixo, flex.incluidos, flex.por_minuto) == estado
```

Os testes do contrato complementam os testes da fórmula, não os substituem.

### Encapsulamento na hierarquia

Na nossa classe `Tarifa`, os campos são públicos para tornar os exemplos simples. Isso significa que o código cliente poderia atribuir um valor negativo a `fixo`, violando o invariante. O contrato exige que o cliente não faça alterações inválidas.

Se utilizarmos `_fixo`, indicamos por convenção que se trata de um detalhe interno. Se utilizarmos `__fixo`, Python transforma o nome de acordo com a classe onde é definido.

```python
class Base:
    def __init__(self):
        self.__valor = 10

    def valor(self):
        return self.__valor


class Derivada(Base):
    def __init__(self):
        super().__init__()
        self.__valor = 20

    def valor_derivado(self):
        return self.__valor


obj = Derivada()
assert obj.valor() == 10
assert obj.valor_derivado() == 20
```

Os campos `__valor` de Base e Derivada são distintos, porque são transformados em `_Base__valor` e `_Derivada__valor`. A subclasse deve preferir as operações da classe base em vez de depender dos nomes transformados dos seus atributos internos.

## Composição e delegação

A **composição** permite construir objetos utilizando outros objetos como parte do seu estado ou da sua representação.

Já utilizámos composição na fila: uma `LQueue` guarda referências para objetos `ListNode`, e uma `DequeQueue` guarda um objeto `deque`.

A composição representa uma relação do tipo **tem um** (_has-a_), ao contrário da herança, que representa uma relação do tipo **é um**.

### Exemplo: uma assinatura com uma tarifa

Uma assinatura representa a associação de um cliente a um plano. Uma assinatura **tem uma** tarifa, mas não **é uma** tarifa, pelo que devemos representá-la através de composição.

```python
class Assinatura:
    def __init__(self, cliente: str, tarifa: Tarifa) -> None:
        if not cliente:
            raise ValueError("Cliente vazio")
        self.cliente = cliente
        self.tarifa = tarifa

    def cobrar(self, minutos: int) -> int:
        return self.tarifa.custo(minutos)


assinatura = Assinatura("Marta", Tarifa("Fixa", 600))
assert assinatura.cobrar(90) == 600
```

```text
Assinatura
  cliente = "Marta"
  tarifa ----------------> objeto Tarifa
                              nome = "Fixa"
                              fixo = 600
```

A assinatura não implementa novamente a lógica de cálculo. A operação `cobrar` chama `custo` no objeto que guarda. A esta técnica chamamos **delegação**.

### Alterar o colaborador da assinatura

Se o cliente quiser mudar de plano, basta trocar a tarifa associada à assinatura.

```python
mesma_assinatura = assinatura
assinatura.tarifa = TarifaConsumo("Flex", 350, 50, 15)
assert assinatura is mesma_assinatura
assert assinatura.cliente == "Marta"
assert assinatura.cobrar(90) == 950
```

A instância de `Assinatura` mantém a sua identidade. Apenas a referência ao objeto tarifa é alterada.

A delegação também é polimórfica: a assinatura não precisa de saber qual a subclasse utilizada, desde que o objeto disponha do contrato esperado.

### Herança vs composição

| Herança                                 | Composição                                                     |
| --------------------------------------- | -------------------------------------------------------------- |
| Relação **é um** (_is-a_).              | Relação **tem um** (_has-a_).                                  |
| Especializa uma classe base.            | Utiliza objetos como colaboradores.                            |
| Reutiliza ou redefine métodos herdados. | Reutiliza comportamento através de chamadas aos colaboradores. |
| `TarifaConsumo` é uma `Tarifa`.         | `Assinatura` tem uma `Tarifa`.                                 |

Não devemos utilizar herança apenas para copiar ou reutilizar código quando não existe uma relação adequada de especialização. A composição permite combinar diferentes objetos e, quando a interface o permite, trocar os colaboradores durante a execução.

## Duck typing

Em Python, chamar `obj.custo(10)` não exige por si só que obj seja uma instância de `Tarifa`. A linguagem procura a operação através do objeto recebido.

**Duck typing** é o princípio segundo o qual o cliente pode trabalhar com qualquer objeto que disponibilize as operações exigidas, com o comportamento esperado, mesmo que não haja uma relação explícita de herança entre classes.

```python
class TarifaPromocional:
    def custo(self, minutos: int) -> int:
        if minutos < 0:
            raise ValueError("Consumo negativo")
        return 250


def obter_custo(t, minutos: int) -> int:
    return t.custo(minutos)


assert obter_custo(fixa, 60) == 600
assert obter_custo(flex, 60) == 500
assert obter_custo(TarifaPromocional(), 60) == 250
```

`TarifaPromocional` não herda de `Tarifa`, mas implementa uma operação `custo` com o contrato necessário a `obter_custo`. A função não necessita de consultar a classe do objeto.

Se o objeto não tiver a operação pedida, a chamada falha; se tiver um método com o mesmo nome, mas com argumentos ou comportamento incompatíveis, também não satisfaz o contrato.

### Duck typing e anotações de tipo

É importante distinguir a execução de Python da análise estática de tipos.

A anotação `Tarifa` declara uma relação de tipo baseada na classe e nas suas subclasses. Um objeto `TarifaPromocional` não é uma instância de Tarifa, pelo que um verificador como mypy normalmente rejeitaria a sua passagem a um parâmetro anotado como `Tarifa`, apesar de uma utilização compatível de `custo` poder funcionar durante a execução.

```python
assert not isinstance(TarifaPromocional(), Tarifa)
```

Nas duas implementações de fila, vimos uma situação semelhante: ambas possuem `enqueue`, `dequeue`, `front`, `is_empty` e `__len__`, embora nenhuma herde da outra.

Podemos utilizar uma união de tipos para aceitar um conjunto conhecido de classes. Como complemento, Python também fornece `typing.Protocol` para descrever interfaces estruturais, sem obrigar as classes concretas a herdar diretamente de um mesmo tipo.

```python
from typing import Protocol


class TemCusto(Protocol):
    def custo(self, minutos: int) -> int: ...


def custo_total(consumos: list[tuple[TemCusto, int]]) -> int:
    return sum(t.custo(m) for t, m in consumos)


assert custo_total([(fixa, 60), (TarifaPromocional(), 60)]) == 850
```

O protocolo descreve a assinatura requerida ao verificador de tipos. Continua a ser responsabilidade da implementação cumprir o comportamento esperado, como rejeitar minutos negativos.

## Métodos especiais

Python disponibiliza **métodos especiais** (_dunder methods_) com nomes convencionados, chamados implicitamente por determinadas operações da linguagem.

| Operação                  | Método especial |
| ------------------------- | --------------- |
| Inicializar uma instância | `__init__`      |
| `str(obj)`, `print(obj)`  | `__str__`       |
| `len(obj)`                | `__len__`       |
| `a == b`                  | `__eq__`        |
| `a < b`                   | `__lt__`        |

Já utilizámos `__init__` nas nossas classes, `__len__` nas filas e `__str__` nas filas e tarifas.

### **str**

O método `__str__` devolve uma string que representa o objeto. O método não deve imprimir por si próprio.

```python
assert str(flex) == "Flex"
print(flex)  # Flex
```

O nosso método `Tarifa.__str__` é herdado pela classe `TarifaConsumo`, pelo que `print(flex)` utiliza o nome dessa instância concreta.

O método `resumo`, ao contrário de `__str__`, recebe o consumo para incluir o custo calculado nessa situação específica.

### **len**

Ao escrevermos `len(q)`, Python utiliza o método `__len__` da classe de q.

```python
q = LQueue()
q.enqueue("P")
q.enqueue("Q")
assert len(q) == 2
assert q.__len__() == 2
```

O resultado de `__len__` deve ser um inteiro não negativo. Não é necessário chamar diretamente o método especial: normalmente utilizamos a operação normal da linguagem.

Se uma classe não definir `__bool__`, Python pode utilizar o comprimento para determinar o valor de verdade de uma instância.

```python
assert bool(q) is True
retira_todos(q)
assert bool(q) is False
```

### **eq** e **lt**

Podemos definir igualdade ou comparação de ordem entre objetos quando isso fizer sentido para o tipo de dados.

**Exemplo: posições numa sequência numerada**

```python
class Posicao:
    def __init__(self, indice: int) -> None:
        self.indice = indice

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Posicao):
            return NotImplemented
        return self.indice == other.indice

    def __lt__(self, other: object) -> bool:
        if not isinstance(other, Posicao):
            return NotImplemented
        return self.indice < other.indice


p1 = Posicao(4)
p2 = Posicao(4)
p3 = Posicao(7)
assert p1 == p2
assert p1 is not p2
assert p1 < p3
assert [p.indice for p in sorted([p3, p1])] == [4, 7]
```

A igualdade compara os índices, enquanto `is` continua a comparar a identidade dos objetos. `NotImplemented` indica que o método não implementa aquela comparação com o outro tipo de objeto, permitindo que Python tente as alternativas apropriadas.

Nem todas as classes precisam de uma ordem natural. Em particular, nem sempre faz sentido implementar `__lt__` apenas para permitir uma ordenação.

## Ordenação de objetos

Como vimos na programação funcional, podemos indicar a característica que queremos utilizar numa ordenação através do argumento `key` de `sorted` ou `sort`.

No nosso exemplo das tarifas, a mais barata depende do consumo.

```python
tarifas = [Tarifa("Fixa", 600), TarifaConsumo("Flex", 350, 50, 15)]

por_30 = sorted(tarifas, key=lambda t: t.custo(30))
por_90 = sorted(tarifas, key=lambda t: t.custo(90))

assert [t.nome for t in por_30] == ["Flex", "Fixa"]
assert [t.nome for t in por_90] == ["Fixa", "Flex"]
```

| Consumo | Fixa | Flex | Ordem crescente de custo |
| ------: | ---: | ---: | ------------------------ |
|  30 min |  600 |  350 | Flex, Fixa               |
|  90 min |  600 |  950 | Fixa, Flex               |

Não existe uma ordem de preço única para todos os consumos. Por isso, é mais adequado explicitar o consumo na função-chave do que redefinir `Tarifa.__lt__` para uma ordem arbitrária.

As chamadas a `t.custo` na lambda são polimórficas: o objeto determina qual implementação é executada.

Para escolher apenas a tarifa mais barata, podemos utilizar `min` com o mesmo critério.

```python
def melhor_tarifa(tarifas: list[Tarifa], minutos: int) -> Tarifa:
    return min(tarifas, key=lambda t: t.custo(minutos))


assert melhor_tarifa(tarifas, 30).nome == "Flex"
assert melhor_tarifa(tarifas, 90).nome == "Fixa"
```

A função pressupõe uma coleção não vazia e um consumo inteiro não negativo. Se várias tarifas tiverem o mesmo custo mínimo, `min` devolve a primeira encontrada.

### Resumo dos conceitos de POO

| Conceito       | Ideia central                                                         | Exemplo deste capítulo              |
| -------------- | --------------------------------------------------------------------- | ----------------------------------- |
| Classe         | Definir estrutura e operações.                                        | `Contador`                          |
| Objeto         | Instância com identidade e estado.                                    | `Contador(5)`                       |
| Encapsulamento | Utilizar a interface sem depender dos detalhes internos.              | `Conta.saldo()`                     |
| Invariante     | Propriedade preservada pelas operações.                               | Saldo não negativo.                 |
| TAD            | Definir operações e comportamento independentemente da representação. | Fila FIFO.                          |
| Herança        | Especializar uma classe base.                                         | `TarifaConsumo(Tarifa)`             |
| Overriding     | Redefinir um método herdado.                                          | `TarifaConsumo.custo()`             |
| Polimorfismo   | Aplicar uma operação comum a objetos diferentes.                      | `faturar()`                         |
| Composição     | Usar outros objetos como parte do estado.                             | `Assinatura.tarifa`                 |
| Delegação      | Encaminhar uma operação para um colaborador.                          | `self.tarifa.custo()`               |
| Duck typing    | Utilizar objetos que cumpram uma interface compatível.                | Duas classes de fila independentes. |

## Exercícios de revisão

### Exercício 1 — Instâncias e aliases

Considera a classe `Contador` definida no início do capítulo:

```python
a = Contador(3)
b = a
c = Contador(3)
b.incrementar()
a.incrementar()
```

Quais são os valores observados através de a, b e c? Quais são os resultados de `a is b` e `a is c`?

<details>
<summary>Ver resolução</summary>

```python
assert a.valor() == 5
assert b.valor() == 5
assert c.valor() == 3
assert a is b
assert a is not c
```

A e b referem-se à mesma instância, que foi incrementada duas vezes. C é independente e mantém o valor inicial.

</details>

### Exercício 2 — Criar uma classe com invariante

Implementa uma classe `Stock`, que guarda a quantidade de um produto. A quantidade inicial deve ser não negativa. Os métodos `adicionar(n)` e `retirar(n)` só aceitam quantidades positivas, e retirar nunca pode tornar o stock negativo. Implementa também `quantidade()`.

<details>
<summary>Ver resolução</summary>

```python
class Stock:
    def __init__(self, inicial: int = 0) -> None:
        if inicial < 0:
            raise ValueError("Stock negativo")
        self.__quantidade = inicial

    def quantidade(self) -> int:
        return self.__quantidade

    def adicionar(self, n: int) -> None:
        if n <= 0:
            raise ValueError("Quantidade inválida")
        self.__quantidade += n

    def retirar(self, n: int) -> None:
        if n <= 0 or n > self.__quantidade:
            raise ValueError("Quantidade inválida")
        self.__quantidade -= n


s = Stock(10)
s.adicionar(5)
s.retirar(8)
assert s.quantidade() == 7
try:
    s.retirar(9)
except ValueError:
    assert s.quantidade() == 7
```

O invariante é `__quantidade >= 0`. Todas as validações são feitas antes das afetações aos atributos.

</details>

### Exercício 3 — Atributos partilhados

Após executar o código abaixo, que elementos se encontram em `turma2.alunos`? Como evitar o problema?

```python
class TurmaErrada:
    alunos = []


turma1 = TurmaErrada()
turma2 = TurmaErrada()
turma1.alunos.append("Rui")
turma2.alunos.append("Marta")
```

<details>
<summary>Ver resolução</summary>

```python
assert turma2.alunos == ["Rui", "Marta"]
assert turma1.alunos is turma2.alunos
```

A lista é um atributo da classe e está a ser partilhada. Para obter listas independentes, devemos inicializar `self.alunos` em cada instância.

```python
class Turma:
    def __init__(self):
        self.alunos = []


turma1 = Turma()
turma2 = Turma()
turma1.alunos.append("Rui")
turma2.alunos.append("Marta")
assert turma1.alunos == ["Rui"]
assert turma2.alunos == ["Marta"]
```

</details>

### Exercício 4 — Trace da fila ligada

Considera a sequência de operações:

```python
q_trace = LQueue()
q_trace.enqueue(2)
q_trace.enqueue(7)
retirado = q_trace.dequeue()
q_trace.enqueue(9)
```

Indica o elemento retirado, o valor de `front()`, o tamanho e a representação da cadeia final. Onde apontam `__head` e `__tail`?

<details>
<summary>Ver resolução</summary>

```python
assert retirado == 2
assert q_trace.front() == 7
assert len(q_trace) == 2
assert str(q_trace) == "Queue[7, 9]"
```

```text
__head                 __tail
   |                      |
   v                      v
 [ * ] ---> [7] -------> [9] ---> None
```

A frente avança após a remoção e a cauda passa a referir o novo nó quando é inserido 9. O sentinela mantém-se.

</details>

### Exercício 5 — Remover o último elemento

O que está errado numa implementação de `dequeue` que, depois de remover o último elemento, coloca `__head.next = None`, decrementa o tamanho, mas não atualiza `__tail`?

<details>
<summary>Ver resolução</summary>

A cauda passa a referir um nó que já não pertence à fila. A próxima chamada a `enqueue` liga o novo nó à antiga cauda, não ao sentinela.

É necessário restaurar a representação vazia:

```text
if self.__head.next is None:
    self.__tail = self.__head
```

Com a implementação correta:

```python
q = LQueue()
q.enqueue("X")
assert q.dequeue() == "X"
q.enqueue("Y")
assert q.front() == "Y"
assert len(q) == 1
```

</details>

### Exercício 6 — Herança e super()

Cria uma instância de `TarifaConsumo`, de nome `"Plus"`, preço fixo de 400 cêntimos, 80 minutos incluídos e 10 cêntimos por minuto adicional.

Qual é o resultado de `custo(40)`, `custo(80)`, `custo(100)` e `Tarifa.custo(t, 100)`?

<details>
<summary>Ver resolução</summary>

```python
t_ex = TarifaConsumo("Plus", 400, 80, 10)
assert t_ex.custo(40) == 400
assert t_ex.custo(80) == 400
assert t_ex.custo(100) == 600
assert Tarifa.custo(t_ex, 100) == 400
```

As duas primeiras chamadas não têm excedente. A terceira acrescenta 20 × 10 cêntimos. A quarta escolhe explicitamente a implementação da classe base, que ignora a quantidade após a validação.

</details>

### Exercício 7 — Método herdado e método redefinido

Para a tarifa `t_ex` do exercício anterior, o método `resumo` não foi redefinido na subclasse. Qual é o resultado de `t_ex.resumo(100)`? É utilizado `Tarifa.custo` ou `TarifaConsumo.custo`?

<details>
<summary>Ver resolução</summary>

```python
assert t_ex.resumo(100) == "Plus: 600 cêntimos"
```

`resumo` é herdado de Tarifa, mas a sua chamada a `self.custo(100)` utiliza a implementação redefinida na classe concreta `TarifaConsumo`. Dentro dessa implementação, `super().custo(100)` consulta o preço base.

</details>

### Exercício 8 — Corrigir o contrato de uma subclasse

Um colega redefiniu o método `custo` de uma tarifa fixa promocional desta forma:

```python
class TarifaDescontoErrada(Tarifa):
    def custo(self, minutos: int) -> int:
        return self.fixo // 2
```

Qual é o problema ao chamar `custo(-10)`? Corrige a implementação, reutilizando o código da classe base.

<details>
<summary>Ver resolução</summary>

O método não rejeita consumos negativos, apesar de esse comportamento fazer parte do contrato da classe base. Podemos obter o preço validado com `super().custo(minutos)`.

```python
class TarifaDesconto(Tarifa):
    def custo(self, minutos: int) -> int:
        return super().custo(minutos) // 2


td = TarifaDesconto("Promo", 600)
assert td.custo(80) == 300
verificar_tarifa(td)
```

A divisão inteira representa o desconto com arredondamento por defeito para o cêntimo inteiro, caso o preço fixo seja ímpar.

</details>

### Exercício 9 — Faturação polimórfica

Calcula a faturação de três consumos:

- Tarifa fixa de 800 cêntimos, com 150 minutos consumidos.
- Tarifa de consumo de 250 cêntimos, 30 minutos incluídos e 5 cêntimos por minuto adicional, com 70 minutos consumidos.
- A mesma tarifa de consumo, com 10 minutos consumidos.

Utiliza a função `faturar` definida neste capítulo.

<details>
<summary>Ver resolução</summary>

```python
plano_fixo = Tarifa("Plano F", 800)
plano_consumo = TarifaConsumo("Plano C", 250, 30, 5)
consumos_ex: list[tuple[Tarifa, int]] = [
    (plano_fixo, 150), (plano_consumo, 70), (plano_consumo, 10),
]
assert faturar(consumos_ex) == 1500
```

O total é 800 + (250 + 40 × 5) + 250 = 1500 cêntimos. Cada tarifa calcula o seu custo sem que a função de faturação tenha de distinguir as classes.

</details>

### Exercício 10 — Composição

Uma assinatura com cliente `"Rui"` utiliza um plano fixo de 500 cêntimos. Pretende-se substituir esse plano por uma tarifa de consumo de 300 cêntimos, 40 minutos incluídos e 10 cêntimos por minuto adicional.

Cria a assinatura, calcula a cobrança para 70 minutos antes e depois de mudar de plano e demonstra que a identidade da assinatura não muda.

<details>
<summary>Ver resolução</summary>

```python
assinatura_ex = Assinatura("Rui", Tarifa("Fixa", 500))
referencia = assinatura_ex
assert assinatura_ex.cobrar(70) == 500

assinatura_ex.tarifa = TarifaConsumo("Flex", 300, 40, 10)
assert assinatura_ex.cobrar(70) == 600
assert assinatura_ex.cliente == "Rui"
assert assinatura_ex is referencia
```

Apenas trocámos o objeto colaborador utilizado no cálculo da cobrança. A assinatura continua a ser a mesma.

</details>

### Exercício 11 — Ordenar objetos

Considera as tarifas `Tarifa("Fixa", 700)` e `TarifaConsumo("Flex", 400, 60, 10)`. Ordena-as por custo crescente para 20 minutos e, depois, para 120 minutos.

<details>
<summary>Ver resolução</summary>

```python
tarifas_ex: list[Tarifa] = [Tarifa("Fixa", 700), TarifaConsumo("Flex", 400, 60, 10)]
por_20 = sorted(tarifas_ex, key=lambda t: t.custo(20))
por_120 = sorted(tarifas_ex, key=lambda t: t.custo(120))
assert [t.nome for t in por_20] == ["Flex", "Fixa"]
assert [t.nome for t in por_120] == ["Fixa", "Flex"]
```

Para 20 minutos, os custos são 700 e 400. Para 120 minutos, são 700 e 1000. O critério depende do consumo.

</details>

### Exercício 12 — Verdadeiro ou falso

1. A expressão `b = a` cria uma cópia independente de um objeto.
2. Cada chamada de `__init__` pode criar atributos próprios da instância.
3. Os atributos que começam por `__` são completamente inacessíveis fora da classe.
4. A operação `front()` de uma fila não deve remover o primeiro elemento.
5. Ao remover o último nó de uma fila com sentinela, a cauda deve voltar ao sentinela.
6. Uma subclasse que redefine `__init__` executa automaticamente o inicializador da classe base.
7. Um método da classe base pode chamar uma implementação redefinida numa subclasse através de `self`.
8. Python necessita sempre de uma classe base comum para permitir polimorfismo na execução.
9. Uma assinatura deve herdar de Tarifa porque necessita de calcular preços.
10. `__str__` deve devolver uma string e não imprimi-la diretamente.

<details>
<summary>Ver resolução</summary>

1. **Falso** — cria outro nome associado ao mesmo objeto.
2. **Verdadeiro.**
3. **Falso** — existe _name mangling_, não uma barreira de privacidade forte.
4. **Verdadeiro.**
5. **Verdadeiro.**
6. **Falso** — o inicializador da subclasse deve chamar explicitamente `super().__init__` se precisar da inicialização da base.
7. **Verdadeiro.**
8. **Falso** — objetos sem uma classe base comum definida pelo programa podem oferecer a mesma interface (duck typing).
9. **Falso** — uma assinatura tem uma tarifa; é uma relação de composição.
10. **Verdadeiro.**

</details>
