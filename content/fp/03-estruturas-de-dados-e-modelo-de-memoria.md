---
title: Estruturas de Dados e Modelo de Memória
description: >-
  Tuplos.
  Tipos abstratos de dados.
  Listas.
  Dicionários.
  Registos com dataclass.
  Ciclos for.
  Modelo de memória de Python.
  Cópias de objetos.
  Passagem de argumentos.
  Hashabilidade e conjuntos.
  Âmbito de variáveis.
  Exceções.
  Módulos.
  Exercícios de revisão.
path: /fp/estruturas-de-dados-e-memoria
type: content
---

# Estruturas de Dados e Modelo de Memória

```toc

```

## Tuplos

Um **tuplo** (`tuple`) é uma sequência ordenada e imutável de valores. Permite agrupar várias componentes num só valor, mesmo que estas tenham tipos diferentes.

```python
ponto = (5, 8)
aluno = ("Inês", 17)
vazio = ()
um_elemento = (4,)
```

A vírgula é necessária num tuplo de um único elemento: `(4)` é o inteiro 4, enquanto `(4,)` é um tuplo.

### Indexação

Os índices começam em 0. Os negativos contam a partir do fim.

```python
cores = ("azul", "verde", "vermelho")

print(cores[0])   # azul
print(cores[1])   # verde
print(cores[-1])  # vermelho
print(len(cores))  # 3

assert "verde" in cores
```

| Valor           | azul | verde | vermelho |
| --------------- | ---- | ----- | -------- |
| Índice positivo | 0    | 1     | 2        |
| Índice negativo | -3   | -2    | -1       |

Um índice fora do intervalo válido provoca `IndexError`.

Não podemos substituir uma componente de um tuplo com `cores[0] = "amarelo"`, porque a operação provoca `TypeError`. Para representar um valor diferente, podemos construir um novo tuplo.

### Desempacotamento

Podemos atribuir nomes separados aos elementos de um tuplo.

```python
p = (7, 3)
x, y = p
x += 2

assert p == (7, 3)
assert x == 9
assert y == 3
```

A afetação altera apenas o nome x; não altera o tuplo.

Numa afetação simples, o número de variáveis deve corresponder ao número de elementos. Por exemplo, `x, y = (1, 2, 3)` provoca `ValueError`.

### Funções que devolvem tuplos

Um tuplo permite devolver vários resultados relacionados numa única chamada.

**Exemplo: converter segundos em horas, minutos e segundos**

```python
def decompor_tempo(total: int) -> tuple[int, int, int]:
    if total < 0:
        raise ValueError("O tempo não pode ser negativo")

    horas, resto = divmod(total, 3600)
    minutos, segundos = divmod(resto, 60)

    return horas, minutos, segundos

assert decompor_tempo(7384) == (2, 3, 4)

h, m, s = decompor_tempo(7384)
print(f"{h}h {m}m {s}s")  # 2h 3m 4s
```

A função `divmod(a, b)` devolve o par `(a // b, a % b)`.

Podemos anotar um tuplo de tamanho e tipos fixos com `tuple[int, str]`, por exemplo, ou um tuplo de comprimento variável com `tuple[int, ...]`.

## Tipos abstratos de dados

Um **Tipo Abstrato de Dados (TAD)** caracteriza um conjunto de valores através das operações que podemos realizar sobre eles, sem obrigar o utilizador a conhecer a forma como estão representados.

Devemos distinguir:

- **Representação:** como os dados estão efetivamente guardados.
- **Interface:** operações disponíveis para criar, consultar e transformar os dados.
- **Cliente:** código que utiliza essas operações.

```text
Código cliente ---> Interface ---> Representação
                    (operações)    (dados internos)
```

Esta separação estabelece uma **barreira de abstração**: se mudarmos a representação, idealmente só precisamos de modificar a implementação da interface, e não todo o código cliente.

### TAD de um ponto

Um ponto no plano possui duas coordenadas: abcissa (x) e ordenada (y).

Podemos representá-lo como um tuplo de dois inteiros.

```python
Point = tuple[int, int]

def cria_ponto(x: int, y: int) -> Point:
    return x, y

def abcissa(p: Point) -> int:
    return p[0]

def ordenada(p: Point) -> int:
    return p[1]

p = cria_ponto(6, 9)
assert abcissa(p) == 6
assert ordenada(p) == 9
```

Aqui, `Point` é um **alias de tipo**, que documenta a representação escolhida. Não cria um novo tipo distinto dos tuplos em tempo de execução.

- `cria_ponto` é o **construtor**.
- `abcissa` e `ordenada` são **seletores**.

A função cliente deve utilizar os seletores em vez de aceder diretamente a índices internos.

```python
def desloca_ponto(p: Point, dx: int, dy: int) -> Point:
    return cria_ponto(abcissa(p) + dx, ordenada(p) + dy)

p = cria_ponto(6, 9)
q = desloca_ponto(p, 2, -3)

assert abcissa(q) == 8
assert ordenada(q) == 6
assert p == (6, 9)
```

A operação devolve um novo ponto, porque a representação é imutável.

### TAD de um retângulo

Vamos utilizar a convenção dos slides para representar um retângulo por quatro limites:

```text
Rect = (topo, esquerda, base, direita)

          topo
      +-----------+
      |           |
      +-----------+
          base
   esquerda      direita
```

Para que a representação seja válida, devem verificar-se duas condições:

- topo >= base
- direita >= esquerda

Estas propriedades constituem o **invariante da representação**.

O construtor deve estabelecer o invariante e as restantes operações devem preservá-lo.

```python
Rect = tuple[int, int, int, int]

def cria_rect(t: int, e: int, b: int, d: int) -> Rect:
    if t < b or d < e:
        raise ValueError("Limites do retângulo inválidos")
    return t, e, b, d

def topo(r: Rect) -> int:
    return r[0]

def esquerda(r: Rect) -> int:
    return r[1]

def base(r: Rect) -> int:
    return r[2]

def direita(r: Rect) -> int:
    return r[3]

r = cria_rect(7, 1, 2, 9)
assert esquerda(r) == 1
assert direita(r) == 9
```

Um retângulo com largura ou altura igual a zero é válido segundo esta convenção, embora a sua área seja zero. As operações assumem argumentos construídos de acordo com o contrato.

#### Largura, altura, área e perímetro

```python
def largura(r: Rect) -> int:
    return direita(r) - esquerda(r)

def altura(r: Rect) -> int:
    return topo(r) - base(r)

def area_rect(r: Rect) -> int:
    return largura(r) * altura(r)

def perimetro_rect(r: Rect) -> int:
    return 2 * (largura(r) + altura(r))

r = cria_rect(7, 1, 2, 9)

assert largura(r) == 8
assert altura(r) == 5
assert area_rect(r) == 40
assert perimetro_rect(r) == 26
assert area_rect(cria_rect(4, 2, 4, 8)) == 0
```

As funções utilizam apenas a interface, pelo que a representação interna não precisa de ser conhecida.

#### Deslocar um retângulo

Para deslocar o retângulo, somamos dx às coordenadas horizontais e dy às coordenadas verticais.

```python
def desloca_rect(r: Rect, dx: int, dy: int) -> Rect:
    return cria_rect(topo(r) + dy, esquerda(r) + dx,
                     base(r) + dy, direita(r) + dx)

r = cria_rect(7, 1, 2, 9)
novo = desloca_rect(r, 4, -1)

assert novo == (6, 5, 1, 13)
assert area_rect(novo) == area_rect(r)
assert r == (7, 1, 2, 9)
```

A deslocação preserva as dimensões e não modifica o retângulo original.

#### Verificar se um ponto pertence ao retângulo

Um ponto pertence ao retângulo quando a abcissa está dentro dos limites horizontais e a ordenada dentro dos limites verticais.

```python
def ponto_em_rect(p: Point, r: Rect) -> bool:
    x = abcissa(p)
    y = ordenada(p)
    return (esquerda(r) <= x <= direita(r)
            and base(r) <= y <= topo(r))

assert ponto_em_rect(cria_ponto(4, 5), r)
assert ponto_em_rect(cria_ponto(1, 2), r)
assert not ponto_em_rect(cria_ponto(10, 5), r)
```

Como utilizamos `<=`, os lados e os cantos também pertencem ao retângulo.

#### Retângulo envolvente

Queremos construir o menor retângulo que contém integralmente dois retângulos.

Escolhemos os limites mais exteriores:

- topo: o maior dos topos;
- esquerda: a menor das esquerdas;
- base: a menor das bases;
- direita: a maior das direitas.

```python
def uniao_rect(r1: Rect, r2: Rect) -> Rect:
    return cria_rect(
        max(topo(r1), topo(r2)),
        min(esquerda(r1), esquerda(r2)),
        min(base(r1), base(r2)),
        max(direita(r1), direita(r2))
    )

r1 = cria_rect(5, 1, 2, 4)
r2 = cria_rect(8, 3, 0, 7)

assert uniao_rect(r1, r2) == (8, 1, 0, 7)
```

Apesar do nome `uniao_rect`, o resultado é o retângulo envolvente: pode conter regiões que não pertencem a nenhum dos dois retângulos iniciais.

### Mudar a representação

Se decidíssemos guardar os pontos pela ordem (y, x), bastaria adaptar a construção e os dois seletores:

```python
# Exemplo alternativo (não substituir a interface a meio de uma aplicação).
def cria_ponto_alternativo(x: int, y: int) -> Point:
    return y, x

def abcissa_alternativa(p: Point) -> int:
    return p[1]

def ordenada_alternativa(p: Point) -> int:
    return p[0]

q = cria_ponto_alternativo(6, 9)
assert abcissa_alternativa(q) == 6
assert ordenada_alternativa(q) == 9
```

Caso estas definições substituíssem a versão original, mantendo os nomes públicos, os clientes que utilizam exclusivamente a interface continuariam a funcionar com pontos construídos pela nova interface. Um cliente que utilizasse `p[0]` diretamente passaria a interpretar coordenadas de forma errada.

---

## Listas

Uma **lista** é uma sequência ordenada de comprimento variável, que permite modificar, inserir e remover elementos.

Ao contrário dos tuplos, as listas são **mutáveis**.

```python
numeros = [8, 12, 19]
vazia: list[int] = []

assert numeros[0] == 8
assert numeros[-1] == 19
assert len(numeros) == 3

numeros[1] = 15
assert numeros == [8, 15, 19]
```

Quando queremos indicar que uma lista contém inteiros, utilizamos a anotação `list[int]`.

### Operações sobre listas

| Operação          | Efeito                                         |
| ----------------- | ---------------------------------------------- |
| `xs[i]`           | Consultar elemento na posição i.               |
| `xs[i] = v`       | Substituir elemento existente.                 |
| `xs.append(v)`    | Acrescentar um elemento ao fim.                |
| `xs.extend(ys)`   | Acrescentar todos os elementos de ys.          |
| `xs.insert(i, v)` | Inserir antes da posição i.                    |
| `xs.pop()`        | Remover e devolver o último elemento.          |
| `xs.pop(i)`       | Remover e devolver o elemento na posição i.    |
| `xs.remove(v)`    | Remover a primeira ocorrência de v.            |
| `del xs[i]`       | Remover o elemento na posição i.               |
| `xs.clear()`      | Remover todos os elementos.                    |
| `len(xs)`         | Devolver o número de elementos.                |
| `v in xs`         | Verificar se v está presente.                  |
| `xs.index(v)`     | Devolver o índice da primeira ocorrência de v. |
| `xs.count(v)`     | Contar ocorrências de v.                       |
| `xs.copy()`       | Construir uma cópia rasa da lista.             |

Os métodos `append`, `extend`, `insert`, `remove`, `clear` e `sort` modificam a lista e devolvem `None`. Já `pop` modifica a lista e devolve o elemento removido.

### Trace de alterações a uma lista

```python
xs = [5, 10]
xs.append(20)
xs.insert(1, 7)
ultimo = xs.pop()
xs.remove(5)

assert ultimo == 20
assert xs == [7, 10]
```

| Instrução     | Conteúdo da lista | ultimo |
| ------------- | ----------------- | ------ |
| Inicialização | [5, 10]           | —      |
| append(20)    | [5, 10, 20]       | —      |
| insert(1, 7)  | [5, 7, 10, 20]    | —      |
| pop()         | [5, 7, 10]        | 20     |
| remove(5)     | [7, 10]           | 20     |

### Consultar e procurar

```python
frutas = ["pera", "maçã", "pera"]

assert "pera" in frutas
assert "laranja" not in frutas
assert frutas.index("pera") == 0
assert frutas.count("pera") == 2
```

Se o elemento não existir, `index` e `remove` produzem `ValueError`. Se a lista estiver vazia, `pop()` produz `IndexError`.

### Modificar uma lista através de uma função

```python
def adiciona_sem_repetir(xs: list[int], valor: int) -> None:
    if valor not in xs:
        xs.append(valor)

numeros = [4, 6]
adiciona_sem_repetir(numeros, 8)
adiciona_sem_repetir(numeros, 4)

assert numeros == [4, 6, 8]
```

A função modifica a lista recebida no lugar. Este efeito faz parte do seu contrato. Se quiséssemos preservar a lista original, teríamos de construir uma lista nova.

### Tuplos ou listas?

| Característica                | Tuplo                           | Lista                         |
| ----------------------------- | ------------------------------- | ----------------------------- |
| Ordem                         | Sim                             | Sim                           |
| Repetições                    | Sim                             | Sim                           |
| Indexação                     | Sim                             | Sim                           |
| Alterar elemento              | Não                             | Sim                           |
| Acrescentar elemento no lugar | Não                             | Sim                           |
| Utilização típica             | Coordenadas, pares, dados fixos | Coleções que crescem ou mudam |

Um tuplo não pode substituir os seus elementos, mas pode conter referências para objetos mutáveis. Veremos esta diferença na secção do modelo de memória.

---

## Dicionários

Um **dicionário** (`dict`) é uma coleção mutável de associações entre chaves e valores.

Cada chave é única e identifica um valor. Os valores podem repetir-se.

```python
precos = {
    "caneta": 1.5,
    "caderno": 4.0,
    "régua": 2.0
}

assert precos["caderno"] == 4.0
assert len(precos) == 3
assert "caneta" in precos
```

O operador `in` testa a presença de uma **chave**, e não de um valor. Para testar os valores, podemos utilizar `v in precos.values()`.

Uma anotação do tipo `dict[str, float]` indica chaves do tipo str e valores do tipo float.

### Inserção e atualização

A mesma sintaxe permite criar uma associação ou substituir o valor de uma associação existente.

```python
idades: dict[str, int] = {}

idades["Inês"] = 20  # inserção
idades["Rui"] = 19   # inserção
idades["Inês"] = 21  # atualização

assert idades == {"Inês": 21, "Rui": 19}
```

O dicionário continua a ter duas chaves. A atualização não cria uma segunda associação para a mesma chave.

### Consultar sem provocar KeyError

```python
idades = {"Inês": 21}

assert idades.get("Inês") == 21
assert idades.get("Lara") is None
assert idades.get("Lara", -1) == -1
```

A expressão `idades["Lara"]` provocaria `KeyError`.

- `d[chave]`: exige que a chave exista.
- `d.get(chave)`: devolve None se a chave não existir.
- `d.get(chave, default)`: devolve o valor por omissão se não existir.

Se um dicionário puder guardar None como valor válido, `get` sem valor por omissão não distingue uma chave ausente de uma chave associada a None. Nesses casos, pode ser necessário usar `in`.

### Remoção e combinação

```python
idades = {"Inês": 21, "Rui": 19}

if "Rui" in idades:
    del idades["Rui"]

idades.update({"Lara": 20, "Inês": 22})

assert idades == {"Inês": 22, "Lara": 20}
```

O método `update` acrescenta chaves novas e substitui valores de chaves já existentes.

| Operação            | Resultado                                      |
| ------------------- | ---------------------------------------------- |
| `d[k]`              | Valor da chave k.                              |
| `d[k] = v`          | Criar ou atualizar associação.                 |
| `k in d`            | Testar presença da chave.                      |
| `d.get(k, default)` | Consultar com valor alternativo.               |
| `del d[k]`          | Eliminar associação existente.                 |
| `d.pop(k)`          | Eliminar e devolver o valor.                   |
| `d.keys()`          | Vista das chaves.                              |
| `d.values()`        | Vista dos valores.                             |
| `d.items()`         | Vista dos pares (chave, valor).                |
| `d.update(outro)`   | Atualizar com associações de outro dicionário. |
| `d.copy()`          | Cópia rasa.                                    |

Os dicionários preservam a ordem de inserção das chaves em Python atual. Não são, contudo, sequências indexadas por posição como as listas.

### Utilizar listas e dicionários em conjunto

Podemos ter dicionários cujos valores são listas, ou listas compostas por dicionários.

```python
notas: dict[str, list[int]] = {
    "Inês": [15, 18],
    "Rui": [12, 16]
}

notas["Inês"].append(20)

assert notas["Inês"] == [15, 18, 20]
assert notas["Rui"] == [12, 16]
```

A chave identifica um aluno, e a lista guarda várias notas associadas a esse aluno.

---

## Registos com dataclass

Um **registo** agrupa componentes com nomes próprios e funções diferentes.

Por exemplo, um contacto não é apenas um par de valores: tem um nome e um conjunto de números associados a etiquetas.

Python permite declarar registos utilizando `dataclass`.

```python
from dataclasses import dataclass

@dataclass
class Contacto:
    nome: str
    telefones: dict[str, str]

c = Contacto("Marta", {"casa": "exemplo-01"})

assert c.nome == "Marta"
assert c.telefones["casa"] == "exemplo-01"

c.telefones["móvel"] = "exemplo-02"
assert c.telefones["móvel"] == "exemplo-02"
```

O decorador `@dataclass` gera automaticamente métodos úteis, incluindo o construtor que recebe os campos declarados e, por defeito, uma comparação por valor.

Os campos são consultados por nome, como `c.nome`, e por omissão podem ser alterados. As anotações não validam automaticamente todos os dados. Utilizamos identificadores de telefone fictícios nos exemplos para demonstrar a representação; uma aplicação real pode validar o formato dos números.

### Agenda de contactos

Uma agenda pode ser representada por um dicionário de contactos.

```python
Agenda = dict[str, Contacto]

agenda: Agenda = {
    "Marta": Contacto("Marta", {"casa": "exemplo-01"})
}
```

A estrutura possui três níveis:

```text
agenda
  |
  +-- "Marta" --> Contacto
                   nome = "Marta"
                   telefones
                     +-- "casa" --> "exemplo-01"
                     +-- "móvel" --> "exemplo-02" (se acrescentado)
```

O dicionário exterior permite encontrar um contacto pelo nome; o registo contém os campos; o dicionário interior permite encontrar um número pela etiqueta.

### Operações sobre a agenda

Vamos estabelecer algumas regras:

- O nome e as etiquetas não podem ser vazios.
- A chave exterior deve coincidir com o nome do contacto.
- Os números são strings não vazias.
- Cada etiqueta identifica um único número num contacto.

#### Adicionar contacto

```python
def adiciona_contacto(agenda: Agenda, nome: str) -> None:
    if not nome:
        raise ValueError("Nome vazio")
    if nome not in agenda:
        agenda[nome] = Contacto(nome, {})

agenda = {}
adiciona_contacto(agenda, "Marta")
assert agenda["Marta"].nome == "Marta"
assert agenda["Marta"].telefones == {}
```

Se o contacto já existir, a função não o substitui, evitando perder os telefones existentes.

#### Adicionar ou atualizar telefone

```python
def adiciona_telefone(agenda: Agenda, nome: str,
                      etiqueta: str, numero: str) -> None:
    if not nome or not etiqueta or not numero:
        raise ValueError("Nome, etiqueta ou número vazio")
    if nome not in agenda:
        raise KeyError("Contacto inexistente")

    agenda[nome].telefones[etiqueta] = numero

adiciona_telefone(agenda, "Marta", "casa", "exemplo-01")
adiciona_telefone(agenda, "Marta", "móvel", "exemplo-02")
adiciona_telefone(agenda, "Marta", "móvel", "exemplo-03")
adiciona_contacto(agenda, "Marta")

assert agenda["Marta"].telefones == {
    "casa": "exemplo-01", "móvel": "exemplo-03"
}
```

As validações são feitas antes da alteração. Se falharem, o estado existente não é parcialmente atualizado.

#### Procurar telefone

```python
def procura_telefone(agenda: Agenda, nome: str,
                     etiqueta: str) -> str | None:
    contacto = agenda.get(nome)
    if contacto is None:
        return None

    return contacto.telefones.get(etiqueta)

assert procura_telefone(agenda, "Marta", "casa") == "exemplo-01"
assert procura_telefone(agenda, "Marta", "trabalho") is None
assert procura_telefone(agenda, "Inês", "casa") is None
```

Devemos tratar duas possíveis ausências: a do contacto e a da etiqueta.

#### Remover telefone

```python
def remove_telefone(agenda: Agenda, nome: str,
                    etiqueta: str) -> bool:
    contacto = agenda.get(nome)
    if contacto is None or etiqueta not in contacto.telefones:
        return False

    del contacto.telefones[etiqueta]
    return True

assert remove_telefone(agenda, "Marta", "casa")
assert not remove_telefone(agenda, "Marta", "casa")
assert procura_telefone(agenda, "Marta", "móvel") == "exemplo-03"
```

A função indica se ocorreu efetivamente uma remoção. A remoção de um telefone não elimina todo o contacto.

#### Combinar contactos

Queremos combinar dois registos relativos à mesma pessoa, sem modificar os argumentos, dando prioridade aos números do segundo contacto quando as etiquetas coincidem.

```python
def combina_contactos(c1: Contacto, c2: Contacto) -> Contacto:
    if c1.nome != c2.nome:
        raise ValueError("Os contactos têm nomes diferentes")

    telefones = c1.telefones.copy()
    telefones.update(c2.telefones)

    return Contacto(c1.nome, telefones)

c1 = Contacto("Marta", {"casa": "exemplo-01", "móvel": "exemplo-02"})
c2 = Contacto("Marta", {"móvel": "exemplo-03", "trabalho": "exemplo-04"})

c3 = combina_contactos(c1, c2)
assert c3.telefones == {
    "casa": "exemplo-01", "móvel": "exemplo-03",
    "trabalho": "exemplo-04"
}
assert c1.telefones["móvel"] == "exemplo-02"
```

A cópia rasa é suficiente neste caso porque as chaves e os valores do dicionário interior são strings imutáveis.

Neste capítulo, a agenda apenas existe em memória. A sua persistência em ficheiros será estudada no capítulo seguinte.

---

## Ciclos for

O ciclo `for` permite percorrer diretamente os elementos de uma coleção ou de outro objeto iterável.

### while vs for

```python
valores = [4, 7, 11]

i = 0
while i < len(valores):
    print(valores[i])
    i += 1
```

A mesma operação pode ser escrita de forma mais direta:

```python
for valor in valores:
    print(valor)
# 4
# 7
# 11
```

Quando conhecemos os elementos que queremos percorrer, o `for` evita a gestão manual do contador. Quando a continuação depende de uma condição variável, o `while` é frequentemente mais adequado.

### range()

O objeto `range` representa uma sequência de inteiros sem precisar de construir previamente uma lista com todos eles.

| Forma                       | Significado                               |
| --------------------------- | ----------------------------------------- |
| `range(fim)`                | De 0 até fim - 1.                         |
| `range(inicio, fim)`        | De inicio até fim - 1.                    |
| `range(inicio, fim, passo)` | Avançar de passo em passo, excluindo fim. |

```python
assert list(range(5)) == [0, 1, 2, 3, 4]
assert list(range(3, 7)) == [3, 4, 5, 6]
assert list(range(2, 10, 3)) == [2, 5, 8]
assert list(range(6, 0, -2)) == [6, 4, 2]
assert list(range(6, 6)) == []
```

O limite final é sempre excluído, independentemente do sinal do passo. Um passo negativo permite percorrer os valores por ordem decrescente. O passo 0 provoca `ValueError`.

### Acumular resultados com for

```python
def soma(xs: list[int]) -> int:
    total = 0
    for x in xs:
        total += x
    return total

assert soma([5, 8, 3]) == 16
assert soma([]) == 0
```

O invariante é: total contém a soma dos elementos que já foram percorridos.

### Construir uma nova lista

```python
def cubos(xs: list[int]) -> list[int]:
    resultado = []
    for x in xs:
        resultado.append(x ** 3)
    return resultado

numeros = [2, 3, 4]
assert cubos(numeros) == [8, 27, 64]
assert numeros == [2, 3, 4]
```

A lista resultado funciona como um acumulador. O ciclo não altera a lista original.

### Percorrer dicionários

A iteração direta sobre um dicionário percorre as suas chaves.

```python
notas = {"Inês": 16, "Rui": 14, "Lara": 18}

for nome in notas:
    print(nome, notas[nome])
```

Podemos percorrer apenas os valores com `values()` ou pares chave-valor com `items()`.

```python
for nome, nota in notas.items():
    print(nome, nota)

total = 0
for nota in notas.values():
    total += nota

assert total == 48
```

O método `items()` produz pares (chave, valor), que são desempacotados no início de cada iteração.

### Desempacotamento durante a iteração

```python
pontos = [(3, 6), (7, 2), (4, 5)]

for x, y in pontos:
    print(x + y)
# 9
# 9
# 9
```

Cada elemento da lista deve ter exatamente duas componentes para que `x, y` possa ser desempacotado.

### enumerate()

Quando precisamos simultaneamente do índice e do valor, podemos utilizar `enumerate()`.

```python
cores = ["azul", "verde", "amarelo"]

for indice, cor in enumerate(cores):
    print(indice, cor)

assert list(enumerate(cores, start=1)) == [
    (1, "azul"), (2, "verde"), (3, "amarelo")
]
```

Podemos ainda desempacotar valores encaixados:

```python
pontos = [(3, 6), (7, 2), (4, 5)]

for i, (x, y) in enumerate(pontos, start=1):
    print(i, x + y)
# 1 9
# 2 9
# 3 9
```

### zip()

O `zip()` permite percorrer simultaneamente vários iteráveis, agrupando valores da mesma posição.

```python
nomes = ["Inês", "Rui", "Lara"]
notas = [16, 14, 18]

for nome, nota in zip(nomes, notas):
    print(nome, nota)

assert list(zip(["A", "B", "C"], [1, 2])) == [("A", 1), ("B", 2)]
```

Por omissão, `zip()` termina quando se esgota o iterável mais curto. Se o problema exigir o mesmo comprimento, devemos verificá-lo no contrato ou utilizar `zip(..., strict=True)` em Python 3.11.

```python
def associar(nomes: list[str], notas: list[int]) -> dict[str, int]:
    resultado = {}
    for nome, nota in zip(nomes, notas, strict=True):
        resultado[nome] = nota
    return resultado

assert associar(["Rui", "Lara"], [14, 18]) == {"Rui": 14, "Lara": 18}
```

Esta função pressupõe nomes únicos quando pretende preservar todas as associações. Se forem repetidos, a última associação prevalece.

---

## Modelo de memória de Python

Em Python, todos os valores são objetos. Uma variável é um **nome que referencia um objeto**, e não necessariamente uma caixa independente que contém uma cópia do valor.

Cada objeto possui:

- um tipo;
- um valor ou estado;
- uma identidade, que o distingue de outros objetos.

A função `id(objeto)` devolve um identificador único durante o tempo de vida do objeto. O identificador não deve ser interpretado como um endereço físico de memória garantido pela linguagem.

### Mutabilidade

| Tipos imutáveis | Tipos mutáveis                            |
| --------------- | ----------------------------------------- |
| `int`           | `list`                                    |
| `float`         | `dict`                                    |
| `bool`          | `set`                                     |
| `str`           | Instâncias de dataclasses, por omissão    |
| `tuple`         | Instâncias de classes comuns, por omissão |
| `NoneType`      |                                           |

Um objeto **imutável** não pode ser alterado no lugar. Uma operação pode produzir um resultado diferente, sem modificar o original.

```python
a = 10
b = a
a += 5

assert a == 15
assert b == 10
```

O nome a passa a referenciar o inteiro 15; b continua a referenciar 10.

Um objeto **mutável** pode ser modificado sem deixar de ser o mesmo objeto. Por isso, uma alteração pode ser observável através de vários nomes.

### Aliasing

Existe **aliasing** quando duas ou mais referências permitem aceder ao mesmo objeto.

```python
a = [2, 4]
b = a

b.append(6)

assert a == [2, 4, 6]
assert b == [2, 4, 6]
assert a is b
```

A afetação `b = a` não criou uma nova lista. Copiou a referência.

```text
a ----+
      +---> [2, 4, 6]
b ----+
```

Se reatribuirmos apenas um dos nomes, o outro mantém a referência original.

```python
a = [2, 4]
b = a
a = [8, 10]

assert a == [8, 10]
assert b == [2, 4]
assert a is not b
```

### Igualdade vs identidade

| Operador | O que verifica                              |
| -------- | ------------------------------------------- |
| `==`     | Igualdade de valores ou conteúdos.          |
| `is`     | Identidade: se é exatamente o mesmo objeto. |
| `id()`   | Identificador do objeto.                    |

```python
a = [4, 8]
b = [4, 8]
c = a

assert a == b
assert a is not b
assert a is c
assert id(a) == id(c)
```

Python pode reutilizar alguns objetos imutáveis, como pequenos inteiros ou certas strings. Não devemos confiar nessa otimização: utilizamos `==` para comparar valores e `is` quando queremos comparar identidade, por exemplo, com `None`.

### Mutação ou criação de um objeto novo?

```python
a = [3, 6]
b = a

a += [9]  # Modifica a lista original.
assert b == [3, 6, 9]
assert a is b

a = a + [12]  # Constrói outra lista.
assert a == [3, 6, 9, 12]
assert b == [3, 6, 9]
assert a is not b
```

A operação `+=` sobre listas atua normalmente no próprio objeto. Já `+` entre listas cria um novo objeto exterior.

| Operação       | Efeito                        |
| -------------- | ----------------------------- |
| `xs.append(x)` | Modifica xs.                  |
| `xs.sort()`    | Ordena xs no lugar.           |
| `xs[i] = x`    | Modifica xs.                  |
| `xs += ys`     | Modifica xs.                  |
| `xs + ys`      | Cria uma lista nova.          |
| `sorted(xs)`   | Cria uma lista nova ordenada. |
| `xs[:]`        | Cria uma cópia rasa.          |

O facto de `sorted(xs)` devolver uma lista nova não implica que todos os seus elementos sejam novos objetos.

Uma string, por sua vez, é imutável. Operações como `replace`, `upper` e concatenação devolvem valores sem modificar a string original. Serão abordadas no próximo capítulo.

---

## Cópias de objetos

### Cópia rasa (shallow copy)

Uma cópia rasa cria um novo contentor exterior, mas mantém referências para os mesmos elementos internos.

```python
a = [3, 6, 9]
b = a.copy()

b.append(12)

assert a == [3, 6, 9]
assert b == [3, 6, 9, 12]
assert a is not b
```

Neste caso não existe um problema de mutação partilhada porque os elementos são inteiros imutáveis.

Para listas, podemos criar uma cópia rasa com:

- `a.copy()`
- `list(a)`
- `a[:]`

### Estruturas encaixadas

Consideremos agora uma lista que contém outras listas.

```python
a = [[2, 4], [6, 8]]
b = a.copy()

b[0].append(10)

assert a == [[2, 4, 10], [6, 8]]
assert b == [[2, 4, 10], [6, 8]]
assert a is not b
assert a[0] is b[0]
```

Embora a e b sejam listas diferentes, os elementos que são listas interiores continuam a ser partilhados.

```text
a --> lista A ----+----> [2, 4, 10]
                  |
b --> lista B ----+
```

Apenas o contentor exterior foi copiado.

Se em vez de modificar a lista interior fizéssemos `b[0] = [1]`, substituiríamos a referência dentro de b, sem alterar a referência guardada em a.

### Cópia profunda (deep copy)

O módulo `copy` disponibiliza `deepcopy`, que copia recursivamente uma estrutura, permitindo obter contentores mutáveis independentes.

```python
from copy import deepcopy

a = [[2, 4], [6, 8]]
b = deepcopy(a)
b[0].append(10)

assert a == [[2, 4], [6, 8]]
assert b == [[2, 4, 10], [6, 8]]
assert a[0] is not b[0]
```

A cópia profunda pode reutilizar objetos imutáveis e preservar relações de partilha internas da cópia. O objetivo aqui é separar os contentores mutáveis do original.

| Operação          | Novo contentor exterior? | Objetos mutáveis internos independentes do original? |
| ----------------- | ------------------------ | ---------------------------------------------------- |
| `b = a`           | Não                      | Não                                                  |
| `b = a.copy()`    | Sim                      | Não                                                  |
| `b = deepcopy(a)` | Sim                      | Sim, para os contentores habituais deste capítulo    |

A cópia profunda pode consumir mais tempo e memória. Deve ser escolhida quando realmente precisamos de independência entre as estruturas mutáveis internas.

### Matrizes e linhas partilhadas

Uma armadilha frequente consiste em construir uma lista de listas recorrendo à repetição de uma única linha.

**Versão incorreta**

```python
matriz = [[0] * 2] * 3

matriz[0][0] = 7

assert matriz == [[7, 0], [7, 0], [7, 0]]
assert matriz[0] is matriz[1]
```

A multiplicação da lista exterior repetiu referências à mesma linha, e não criou três linhas independentes.

**Versão correta**

```python
def cria_matriz(linhas: int, colunas: int) -> list[list[int]]:
    matriz = []
    for _ in range(linhas):
        matriz.append([0] * colunas)
    return matriz

matriz = cria_matriz(3, 2)
matriz[0][0] = 7

assert matriz == [[7, 0], [0, 0], [0, 0]]
assert matriz[0] is not matriz[1]
```

Também podemos escrever `[[0] * 2 for _ in range(3)]` utilizando uma compreensão de listas, que será desenvolvida no capítulo de programação funcional.

O nome `_` é uma convenção para uma variável cujo valor não precisamos de utilizar.

### Dicionários encaixados

O mesmo problema pode acontecer em dicionários com valores mutáveis.

```python
config1 = {"app": {"tema": "claro"}}
config2 = config1.copy()

config2["app"]["tema"] = "escuro"

assert config1["app"]["tema"] == "escuro"

config3 = deepcopy(config1)
config3["app"]["tema"] = "claro"

assert config1["app"]["tema"] == "escuro"
```

A primeira cópia partilha o dicionário interior; a segunda cria uma estrutura independente.

### Cópia defensiva

Uma cópia defensiva consiste em copiar dados mutáveis à entrada ou à saída de uma operação, para evitar que um cliente altere inadvertidamente o estado interno.

```python
@dataclass
class Turma:
    alunos: list[str]

def cria_turma(alunos: list[str]) -> Turma:
    return Turma(alunos.copy())

def nomes_alunos(turma: Turma) -> list[str]:
    return turma.alunos.copy()

originais = ["Lara", "Rui"]
turma = cria_turma(originais)
originais.append("Marta")

externa = nomes_alunos(turma)
externa.append("Inês")

assert nomes_alunos(turma) == ["Lara", "Rui"]
```

A cópia é rasa e suficiente porque os nomes são strings. Este padrão protege as operações da interface, não impede que um cliente aceda diretamente ao atributo público. O encapsulamento será aprofundado no capítulo de classes e objetos.

### Memória utilizada por listas e tuplos

O módulo `sys` permite medir o tamanho imediato de objetos através de `getsizeof()`.

```python
import sys

lista = [2, 4, 6, 8]
tuplo = (2, 4, 6, 8)

print(sys.getsizeof(lista))
print(sys.getsizeof(tuplo))
```

Os valores concretos dependem da implementação e da versão de Python. A medição não inclui recursivamente todos os objetos referenciados. Em geral, as listas têm estruturas adicionais para permitir alterações de comprimento.

---

## Passagem de argumentos

Python utiliza um modelo frequentemente chamado **call by sharing**: numa chamada, os parâmetros são nomes locais associados aos próprios objetos fornecidos como argumentos.

### Reatribuir um parâmetro

```python
def incrementar(n: int) -> int:
    n += 1
    return n

a = 8
b = incrementar(a)

assert a == 8
assert b == 9
```

A função cria uma nova associação para o nome local n. Não altera a associação do nome a na função cliente.

O mesmo acontece se reatribuirmos um parâmetro que refere uma lista:

```python
def substituir(xs: list[int]) -> None:
    xs = [99]

numeros = [4, 8]
substituir(numeros)

assert numeros == [4, 8]
```

### Modificar o objeto recebido

```python
def acrescentar(xs: list[int], valor: int) -> None:
    xs.append(valor)

numeros = [4, 8]
acrescentar(numeros, 12)

assert numeros == [4, 8, 12]
```

Neste caso, o parâmetro xs e o nome numeros referem a mesma lista. A mutação torna-se visível no código cliente.

### Argumentos mutáveis por omissão

Um valor por omissão é avaliado quando a função é definida, e não sempre que é chamada.

**Comportamento indesejado quando se pretende uma lista nova:**

```python
def guardar_errado(x: int, xs: list[int] = []) -> list[int]:
    xs.append(x)
    return xs

assert guardar_errado(5) == [5]
assert guardar_errado(8) == [5, 8]
```

As chamadas sem o argumento xs utilizam a mesma lista, que vai acumulando valores.

**Versão correta:**

```python
def guardar(x: int, xs: list[int] | None = None) -> list[int]:
    if xs is None:
        xs = []
    xs.append(x)
    return xs

assert guardar(5) == [5]
assert guardar(8) == [8]
```

Utilizamos None como valor por omissão e criamos uma nova lista dentro da função, quando necessário. Se o utilizador fornecer explicitamente uma lista, esta função modifica-a; esse efeito deve fazer parte do contrato.

### Evitar ou controlar a mutação

Para remover números negativos de uma lista, temos duas abordagens possíveis.

**Modificar a lista original**

```python
def remove_negativos(xs: list[int]) -> None:
    i = 0
    while i < len(xs):
        if xs[i] < 0:
            xs.pop(i)
        else:
            i += 1

numeros = [5, -2, -3, 8, -9]
remove_negativos(numeros)
assert numeros == [5, 8]
```

Quando removemos um elemento, o elemento seguinte desloca-se para a mesma posição. Por isso, não incrementamos i nessa iteração. Se o fizéssemos, poderíamos saltar elementos.

**Construir uma lista nova**

```python
def sem_negativos(xs: list[int]) -> list[int]:
    resultado = []
    for x in xs:
        if x >= 0:
            resultado.append(x)
    return resultado

numeros = [5, -2, -3, 8]
assert sem_negativos(numeros) == [5, 8]
assert numeros == [5, -2, -3, 8]
```

A segunda abordagem evita alterações laterais ao argumento. A primeira pode ser adequada quando a intenção é modificar a própria lista.

---

## Hashabilidade e conjuntos

### Hashabilidade

Para ser chave de um dicionário ou elemento de um conjunto, um objeto deve ser **hashable**. Em termos simplificados, deve possuir um hash estável ao longo da sua vida e respeitar a regra de que objetos iguais possuem o mesmo hash.

| Tipo                    | Hashable?                                        |
| ----------------------- | ------------------------------------------------ |
| int, float, bool, str   | Sim                                              |
| tuple                   | Apenas se todos os seus elementos forem hashable |
| list, dict, set         | Não                                              |
| Dataclass mutável comum | Em geral, não                                    |

Objetos mutáveis definidos pelo utilizador podem ter regras de identidade e hash específicas, pelo que mutabilidade e hashabilidade não são exatamente o mesmo conceito.

**Exemplo: coordenadas como chaves**

```python
locais = {
    (2, 3): "entrada",
    (7, 5): "saída"
}

assert locais[(2, 3)] == "entrada"
```

Uma lista como `[2, 3]` não pode ser chave e a sua utilização produziria `TypeError`.

### Um tuplo pode conter um objeto mutável

```python
t = (4, [2, 6])

t[1].append(8)
assert t == (4, [2, 6, 8])
```

O tuplo permanece imutável: não substituímos nenhum dos seus elementos. A lista interior é que foi modificada. Este tuplo não é hashable porque contém uma lista.

### Conjuntos (set)

Um conjunto é uma coleção mutável de elementos únicos e hashable. É útil para verificar pertença ou eliminar duplicados, quando a ordem não é necessária.

```python
visitados = {2, 4, 4, 6}

assert visitados == {2, 4, 6}

visitados.add(8)
visitados.discard(2)

assert visitados == {4, 6, 8}
assert 6 in visitados
```

Utilizamos `set()` para criar um conjunto vazio; `{}` cria um dicionário vazio.

A ordem de iteração de um conjunto não deve ser usada como uma ordem previsível. Os conjuntos podem guardar tuplos de elementos hashable, mas não listas.

---

## Âmbito de variáveis

O **âmbito** de um nome determina onde ele pode ser encontrado e utilizado.

Python procura os nomes segundo a regra **LEGB**:

1. **Local:** nomes dentro da função atual.
2. **Enclosing:** nomes de funções exteriores que envolvem a função atual.
3. **Global:** nomes definidos no módulo.
4. **Built-in:** nomes incorporados, como print, len e range.

```python
nome = "Global"

def externa() -> None:
    nome = "Exterior"

    def interna() -> None:
        nome = "Local"
        print(nome)

    interna()
    print(nome)

externa()
print(nome)
# Local
# Exterior
# Global
```

### Reatribuição de nomes globais

Ao atribuir um valor a um nome dentro de uma função, Python considera normalmente esse nome local, mesmo que exista um nome global igual.

```python
total = 10

def calcular() -> int:
    total = 3
    return total

assert calcular() == 3
assert total == 10
```

Uma função que executasse `total += 1` sem ter inicializado o total local provocaria `UnboundLocalError`.

Podemos declarar `global total` para alterar a associação global.

```python
total = 10

def incrementar_total() -> None:
    global total
    total += 1

incrementar_total()
assert total == 11
```

Contudo, sempre que possível, é preferível utilizar parâmetros e valores de retorno, tornando as dependências explícitas.

A palavra `nonlocal` permite alterar a associação de um nome definido numa função exterior. Será desenvolvida com mais detalhe no capítulo de programação funcional e closures.

### locals(), globals() e depuração

- `globals()` permite consultar o namespace global do módulo.
- `locals()` permite observar os nomes locais disponíveis nesse momento.
- `id()` e `is` ajudam a identificar objetos partilhados.
- `type()` ajuda a identificar o tipo de um valor.

Não devemos depender de alterações ao dicionário devolvido por `locals()` para modificar variáveis locais de funções.

Em exercícios de memória, desenhar setas entre nomes e objetos ajuda a visualizar o aliasing. O depurador integrado do VS Code e ferramentas como o Python Tutor permitem acompanhar a execução passo a passo.

---

## Exceções

Uma **exceção** indica que uma operação não conseguiu terminar normalmente.

Já utilizámos `assert` para testar propriedades; para validar entradas de aplicações, devemos utilizar condições e `raise`, pois as instruções assert podem ser desativadas em modo otimizado.

### Tipos de exceções

| Exceção             | Significado                              | Exemplo                                        |
| ------------------- | ---------------------------------------- | ---------------------------------------------- |
| `TypeError`         | Tipo inadequado à operação.              | Somar str com int.                             |
| `ValueError`        | Tipo adequado, valor inválido.           | `int("abc")`.                                  |
| `IndexError`        | Índice inexistente.                      | `[5, 8][2]`.                                   |
| `KeyError`          | Chave inexistente.                       | Consultar uma chave ausente com `d[k]`.        |
| `ZeroDivisionError` | Divisão por zero.                        | `5 / 0`.                                       |
| `NameError`         | Nome não definido.                       | Utilizar uma variável inexistente.             |
| `UnboundLocalError` | Nome local usado antes de receber valor. | Ler uma variável local ainda não inicializada. |

### Levantar exceções com raise

Pretendemos validar classificações inteiras entre 0 e 20.

```python
def valida_nota(nota: int) -> int:
    if type(nota) is not int:
        raise TypeError("A nota deve ser um inteiro")
    if not 0 <= nota <= 20:
        raise ValueError("A nota deve estar entre 0 e 20")
    return nota

assert valida_nota(0) == 0
assert valida_nota(18) == 18
assert valida_nota(20) == 20
```

Utilizamos `type(nota) is int` quando queremos rejeitar booleanos, que de outra forma seriam aceites por `isinstance(nota, int)`.

O tipo anotado na assinatura não substitui a validação em tempo de execução.

### Propagação e traceback

Uma função que não trata uma exceção permite que esta se propague para a função que a chamou.

```python
def media(notas: tuple[int, ...]) -> float:
    if not notas:
        raise ValueError("Não existem notas")

    total = 0
    for nota in notas:
        total += valida_nota(nota)

    return total / len(notas)

assert media((12, 16, 20)) == 16
```

Se chamássemos `media((13, 23))`, a função valida_nota levantaria ValueError. Como media não a trata, a exceção propaga-se para o seu chamador.

Quando uma exceção não é tratada, Python apresenta um traceback. Devemos lê-lo de baixo para cima: primeiro o tipo e a mensagem, depois a linha onde a exceção aconteceu, e por fim o caminho de chamadas.

### try e except

Podemos tratar uma exceção quando existe uma forma coerente de recuperar da falha.

```python
valor = 23

try:
    nota = valida_nota(valor)
    print("Nota aceite:", nota)
except (TypeError, ValueError) as erro:
    print("Nota rejeitada:", erro)
```

- `try`: contém a operação que pode falhar.
- `except`: identifica os tipos de exceções a tratar.
- `as erro`: associa um nome ao objeto da exceção.

Se nenhuma exceção compatível ocorrer, o bloco except não é executado. Caso ocorra, o Python abandona a parte restante do try e executa o tratamento correspondente.

### else e finally

```python
texto = "16"

try:
    numero = int(texto)
except ValueError:
    print("Entrada inválida")
else:
    print("Convertido:", numero)
finally:
    print("Fim da tentativa")
```

- `else`: executado quando o try termina normalmente, sem exceção.
- `finally`: executado ao sair da estrutura, mesmo que ocorra uma exceção. É útil para operações de limpeza.

### Corrigir ou tratar?

| Situação                                                      | Resposta adequada                  |
| ------------------------------------------------------------- | ---------------------------------- |
| Um índice foi calculado incorretamente pelo programador.      | Corrigir a lógica.                 |
| Um argumento viola o contrato da função.                      | Levantar uma exceção adequada.     |
| O utilizador introduziu texto quando era esperado um inteiro. | Tratar ValueError junto à leitura. |
| O programa não tem forma segura de recuperar.                 | Deixar a exceção propagar-se.      |

Evitar `except Exception` quando apenas esperamos uma exceção específica, pois pode esconder erros que deveriam ser corrigidos.

---

## Módulos

Um **módulo** é um ficheiro Python que agrupa código reutilizável. Podemos importar funções, classes e outras definições, organizando um programa em vários ficheiros.

### Módulos da biblioteca standard

```python
import math

assert math.sqrt(36) == 6.0
assert math.factorial(5) == 120
```

Podemos também importar apenas os nomes que pretendemos utilizar.

```python
from math import sqrt

assert sqrt(49) == 7.0
```

A primeira forma mantém explícita a origem da função (`math.sqrt`). A segunda introduz diretamente o nome `sqrt` no nosso módulo.

Devemos evitar `from modulo import *`, porque torna difícil perceber de onde vêm os nomes e pode provocar conflitos.

### Criar módulos próprios

Vamos separar um pequeno programa em três ficheiros.

**avaliacao.py**

```python
def valida_classificacao(n: int) -> int:
    if not 0 <= n <= 20:
        raise ValueError("Classificação inválida")
    return n

def aprovado(n: int) -> bool:
    return valida_classificacao(n) >= 10
```

**programa.py**

```python
from avaliacao import aprovado

def main() -> None:
    try:
        nota = int(input("Nota: "))
        print("Aprovado" if aprovado(nota) else "Reprovado")
    except ValueError as erro:
        print(erro)

if __name__ == "__main__":
    main()
```

**test_avaliacao.py**

```python
from avaliacao import aprovado

assert aprovado(10)
assert aprovado(20)
assert not aprovado(9)
```

Para executar o programa ou os testes, na pasta dos ficheiros:

```bash
python programa.py
python test_avaliacao.py
```

O ficheiro avaliacao.py disponibiliza as operações. O cliente importa-as para interagir com o utilizador. Os testes importam as mesmas operações para verificar os resultados.

A guarda `if __name__ == "__main__":` impede a interação do programa principal quando esse módulo é apenas importado.

---

## Exercícios de revisão

Tenta resolver cada exercício antes de consultar as soluções.

### Exercício 1 — Tuplos e abstração

Define uma função que recebe dois pontos construídos com o TAD Point e devolve o quadrado da distância entre eles. A função deve utilizar apenas seletores.

<details>
<summary>Ver resolução</summary>

```python
def distancia_quadrada(p: Point, q: Point) -> int:
    dx = abcissa(p) - abcissa(q)
    dy = ordenada(p) - ordenada(q)
    return dx ** 2 + dy ** 2

assert distancia_quadrada(cria_ponto(1, 2), cria_ponto(4, 6)) == 25
```

Não é necessário conhecer os índices utilizados na representação de um ponto.

</details>

### Exercício 2 — Listas e operações

Determina o conteúdo final da lista e o valor da variável x.

```python
xs = [3, 6, 9]
xs.insert(1, 4)
x = xs.pop(2)
xs.append(12)
xs.remove(3)
```

<details>
<summary>Ver resolução</summary>

| Instrução     | xs            | x   |
| ------------- | ------------- | --- |
| Inicialização | [3, 6, 9]     | —   |
| insert(1, 4)  | [3, 4, 6, 9]  | —   |
| pop(2)        | [3, 4, 9]     | 6   |
| append(12)    | [3, 4, 9, 12] | 6   |
| remove(3)     | [4, 9, 12]    | 6   |

</details>

### Exercício 3 — Dicionários

Escreve uma função que recebe uma lista de nomes e devolve um dicionário em que cada chave é um nome e cada valor é o número de ocorrências desse nome.

<details>
<summary>Ver resolução</summary>

```python
def contar_nomes(nomes: list[str]) -> dict[str, int]:
    contagens: dict[str, int] = {}
    for nome in nomes:
        contagens[nome] = contagens.get(nome, 0) + 1
    return contagens

assert contar_nomes(["Rui", "Lara", "Rui", "Inês"]) == {
    "Rui": 2, "Lara": 1, "Inês": 1
}
assert contar_nomes([]) == {}
```

Para uma chave que ainda não existe, get devolve o valor inicial 0.

</details>

### Exercício 4 — range e acumulação

Quais os valores impressos pelo código?

```python
total = 0
for i in range(2, 12, 3):
    total += i
    print(i, total)
```

<details>
<summary>Ver resolução</summary>

O limite 12 é excluído; os valores do range são 2, 5, 8 e 11.

```text
2 2
5 7
8 15
11 26
```

O valor final de total é 26.

</details>

### Exercício 5 — Referências partilhadas

Determina o conteúdo de a, b e c no final.

```python
a = [[1, 2], [3, 4]]
b = a.copy()
c = a

b[0].append(5)
c[1] = [8]
```

<details>
<summary>Ver resolução</summary>

- a = [[1, 2, 5], [8]]
- b = [[1, 2, 5], [3, 4]]
- c = [[1, 2, 5], [8]]

a e c referem a mesma lista exterior. b refere outra lista exterior, mas inicialmente partilha as duas listas interiores com a.

A mutação da primeira lista interior afeta todas as referências a essa lista. Já a substituição da segunda componente afeta apenas a lista exterior partilhada por a e c.

</details>

### Exercício 6 — Argumentos mutáveis

Explica por que razão a função seguinte altera a lista recebida e escreve uma versão que não modifique o argumento.

```python
def duplica_elementos(xs: list[int]) -> None:
    for i in range(len(xs)):
        xs[i] *= 2
```

<details>
<summary>Ver resolução</summary>

O parâmetro xs refere a lista fornecida pelo chamador. A instrução xs[i] *= 2 calcula um novo valor e substitui o elemento da própria lista.

Podemos criar um acumulador independente:

```python
def elementos_duplicados(xs: list[int]) -> list[int]:
    resultado = []
    for x in xs:
        resultado.append(x * 2)
    return resultado

numeros = [2, 4]
assert elementos_duplicados(numeros) == [4, 8]
assert numeros == [2, 4]
```

</details>

### Exercício 7 — Exceções

Define uma função `media_positivos(xs)` que recebe uma lista não vazia de inteiros positivos e devolve a média. Se a lista estiver vazia ou contiver um inteiro não positivo, deve levantar ValueError. Assume que os elementos recebidos são inteiros.

<details>
<summary>Ver resolução</summary>

```python
def media_positivos(xs: list[int]) -> float:
    if not xs:
        raise ValueError("Lista vazia")

    total = 0
    for x in xs:
        if x <= 0:
            raise ValueError("Os valores devem ser positivos")
        total += x

    return total / len(xs)

assert media_positivos([2, 4, 9]) == 5

try:
    media_positivos([1, 0])
except ValueError:
    pass
else:
    raise AssertionError("A função aceitou um valor inválido")
```

A validação distingue uma entrada inválida de uma média válida. Não devolvemos 0 para representar o erro.

</details>

### Exercício 8 — Registos e dicionários

Acrescenta à agenda uma função que conta quantos telefones estão guardados para um determinado contacto. Deve devolver None se o contacto não existir.

<details>
<summary>Ver resolução</summary>

```python
def quantidade_telefones(agenda: Agenda, nome: str) -> int | None:
    contacto = agenda.get(nome)
    if contacto is None:
        return None
    return len(contacto.telefones)

agenda_teste: Agenda = {}
adiciona_contacto(agenda_teste, "Lara")
assert quantidade_telefones(agenda_teste, "Lara") == 0

adiciona_telefone(agenda_teste, "Lara", "casa", "exemplo-05")
assert quantidade_telefones(agenda_teste, "Lara") == 1
assert quantidade_telefones(agenda_teste, "Rui") is None
```

Um contacto existente sem telefones possui zero associações. Um contacto que não existe produz None: são dois resultados diferentes.

</details>
