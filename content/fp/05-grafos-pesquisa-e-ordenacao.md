---
title: Grafos, Pesquisa e Ordenação
description: >-
  Grafos.
  Filas e pilhas.
  Pesquisa em largura (BFS).
  Pesquisa em profundidade (DFS).
  Grafos pesados.
  Algoritmo de Dijkstra.
  Pesquisa linear.
  Inserção numa lista.
  Pesquisa binária.
  Ordenação por inserção (Insertion Sort).
  Ordenação em Python.
  Resumo dos algoritmos.
  Exercícios de revisão.
path: /fp/grafos-pesquisa-e-ordenacao
type: content
---

# Grafos, Pesquisa e Ordenação

```toc

```

## Grafos

Um **grafo** é uma estrutura que representa um conjunto de entidades e as ligações entre elas. Serve, por exemplo, para representar estradas entre cidades, redes de computadores, relações entre pessoas ou dependências entre tarefas.

Matematicamente, um grafo é representado por `G = (N, R)`:

- `N` é o conjunto finito de nós, também chamados vértices.
- `R` é o conjunto de ligações, também chamadas arestas.
- `(u, v)` representa uma ligação do nó `u` para o nó `v`.

### Grafos dirigidos e não dirigidos

| Tipo de grafo | Significado                                      | Exemplo                                              |
| ------------- | ------------------------------------------------ | ---------------------------------------------------- |
| Dirigido      | Cada aresta tem um sentido.                      | A segue B numa rede social, mas B pode não seguir A. |
| Não dirigido  | Cada aresta permite a ligação nos dois sentidos. | A e B são amigos.                                    |

**Grafo dirigido:**

```text
A ---> B ---> D
       ^      |
       |      v
       +----- C
```

Neste exemplo, podemos ir diretamente de A para B, mas não de B para A.

**Grafo não dirigido:**

```text
      B --- D
     / \     \
    A   E --- F
     \ /
      C

    X (isolado)
```

As arestas são bidirecionais. Por exemplo, A tem ligação a B e B tem ligação a A. X não tem qualquer ligação.

### Representação em Python

Uma forma de representar um grafo é utilizar um dicionário de **listas de adjacência**. Cada chave é um nó e cada valor é uma lista dos nós aos quais é possível chegar diretamente.

Vamos usar este grafo não dirigido nos exemplos de BFS:

```python
Graph = dict[str, list[str]]

grafo: Graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "E"],
    "D": ["B", "F"],
    "E": ["B", "C", "F"],
    "F": ["D", "E"],
    "X": [],
}

print(grafo["B"])  # ['A', 'D', 'E']
print(grafo["X"])  # []
```

Num grafo não dirigido, a ligação aparece nas duas listas de adjacência: B aparece na lista de A e A aparece na lista de B. Num grafo dirigido, isso não é obrigatório.

Também representamos os nós que não têm sucessores, através de uma lista vazia. Isto permite distinguir um nó isolado de um nó que não pertence ao grafo.

### Criar e alterar um grafo

Podemos definir funções para construir um grafo, sem escrever manualmente todas as listas de adjacência.

```python
def new_graph() -> Graph:
    return {}


def add_node(g: Graph, node: str) -> None:
    if node not in g:
        g[node] = []


def add_edge(g: Graph, u: str, v: str) -> None:
    add_node(g, u)
    add_node(g, v)

    if v not in g[u]:
        g[u].append(v)
    if u not in g[v]:
        g[v].append(u)


def neighbours(g: Graph, node: str) -> list[str]:
    return g.get(node, [])


rede = new_graph()
add_edge(rede, "P", "Q")
add_edge(rede, "P", "R")
add_edge(rede, "Q", "R")
add_node(rede, "S")

assert rede == {
    "P": ["Q", "R"],
    "Q": ["P", "R"],
    "R": ["P", "Q"],
    "S": [],
}
```

`add_edge` cria primeiro os nós, se ainda não existirem, e adiciona a ligação nos dois sentidos, evitando duplicados. A função altera o dicionário original e não devolve um novo grafo.

Para criar uma aresta **dirigida** de `u` para `v`, basta adicionar `v` à lista de `u`.

```python
def add_directed_edge(g: Graph, u: str, v: str) -> None:
    add_node(g, u)
    add_node(g, v)
    if v not in g[u]:
        g[u].append(v)


digrafo = new_graph()
add_directed_edge(digrafo, "P", "Q")
assert digrafo == {"P": ["Q"], "Q": []}
```

A função `neighbours` devolve a própria lista de vizinhos, quando o nó existe. Se quisermos devolver uma lista independente, podemos utilizar `.copy()`.

### Caminhos, distâncias e alcançabilidade

Um **caminho** é uma sequência de nós em que cada par consecutivo está ligado por uma aresta no sentido do percurso.

No nosso grafo não dirigido:

- A → B → D → F é um caminho de A até F.
- A → C → E → F é outro caminho de A até F.
- A → B → E → C → A é um ciclo, pois regressa ao nó inicial sem repetir os nós intermédios.
- Não existe um caminho de A até X, porque X está isolado.

Num grafo sem pesos, o comprimento de um caminho é o número de arestas, e não o número de nós. Os dois primeiros caminhos têm comprimento 3.

Dizemos que um nó é **alcançável** a partir de outro se existir pelo menos um caminho entre eles. A distância mínima de um nó a si próprio é zero.

O problema do caminho mínimo consiste em determinar um percurso de menor comprimento (ou de menor custo, se existirem pesos) entre dois nós.

## Filas e pilhas

A forma como guardamos os nós por visitar determina a ordem pela qual exploramos um grafo.

### Fila (Queue)

Uma **fila** segue a regra FIFO (_First In, First Out_): o primeiro elemento a entrar é o primeiro a sair.

```text
saída <- [ A | B | C ] <- entrada
```

Em Python podemos utilizar `deque`, do módulo `collections`:

```python
from collections import deque

fila = deque()
fila.append("A")
fila.append("B")
fila.append("C")

assert fila.popleft() == "A"
assert list(fila) == ["B", "C"]
```

- `append(x)` acrescenta x ao fim da fila.
- `popleft()` retira e devolve o elemento do início.
- `while fila:` permite repetir enquanto a fila não estiver vazia.

Também se pode utilizar uma lista com `append()` e `pop(0)`, mas remover o primeiro elemento de uma lista implica deslocar todos os restantes. Uma `deque` evita esse custo.

### Pilha (Stack)

Uma **pilha** segue a regra LIFO (_Last In, First Out_): o último elemento a entrar é o primeiro a sair.

```text
       topo
       [ C ]  <- entrada e saída
       [ B ]
       [ A ]
```

Uma lista de Python pode funcionar diretamente como uma pilha.

```python
pilha = []
pilha.append("A")
pilha.append("B")
pilha.append("C")

assert pilha.pop() == "C"
assert pilha == ["A", "B"]
```

| Estrutura      | Inserir     | Retirar     | Regra |
| -------------- | ----------- | ----------- | ----- |
| Fila (`deque`) | `append(x)` | `popleft()` | FIFO  |
| Pilha (`list`) | `append(x)` | `pop()`     | LIFO  |

## Pesquisa em largura (BFS)

O **BFS** (_Breadth-First Search_) é um algoritmo que explora um grafo por camadas de distância a partir de um nó inicial.

Primeiro visita os vizinhos diretos, depois os vizinhos desses vizinhos, e assim sucessivamente. Por utilizar uma fila, nunca processa uma camada mais distante antes de terminar a anterior.

O BFS permite encontrar distâncias e caminhos mínimos em grafos sem pesos, ou em grafos em que todas as arestas têm o mesmo custo positivo.

### Ideia do algoritmo

Para calcular a distância mínima entre `start` e `dest`, são utilizadas três estruturas:

- `queue`: fila de nós descobertos que ainda não foram processados.
- `visited`: conjunto de nós que já foram descobertos.
- `dist`: dicionário com a distância mínima do nó inicial a cada nó descoberto.

Inicialmente, a fila contém apenas o nó inicial, que é marcado como visitado e recebe distância 0.

Em cada iteração:

1. Retirar o primeiro nó da fila.
2. Se for o destino, devolver a sua distância.
3. Percorrer os seus vizinhos.
4. Para cada vizinho ainda não descoberto, marcá-lo, calcular a sua distância e inseri-lo no fim da fila.
5. Se a fila ficar vazia sem encontrarmos o destino, devolver `None`.

> Um nó deve ser marcado no momento em que entra na fila, e não apenas quando sai dela. Assim, evitamos inseri-lo várias vezes quando existem diferentes caminhos até ele.

### Implementação

```python
from collections import deque


def bfs(g: Graph, start: str, dest: str) -> int | None:
    queue = deque([start])
    visited = {start}
    dist = {start: 0}

    while queue:
        node = queue.popleft()

        if node == dest:
            return dist[node]

        for nb in g[node]:
            if nb not in visited:
                visited.add(nb)
                dist[nb] = dist[node] + 1
                queue.append(nb)

    return None


assert bfs(grafo, "A", "F") == 3
assert bfs(grafo, "A", "C") == 1
assert bfs(grafo, "A", "A") == 0
assert bfs(grafo, "A", "X") is None
```

Considera-se que o grafo está bem formado (todos os vizinhos são nós do grafo) e que os nós inicial e destino pertencem ao grafo. Esta pré-condição também será usada nas restantes pesquisas em grafos.

### Execução passo a passo

Vamos procurar F, partindo de A e visitando os vizinhos pela ordem das respetivas listas.

```text
Distância 0:   A
Distância 1:   B, C
Distância 2:   D, E
Distância 3:   F
Não alcançado: X
```

| Passo   | Nó retirado | Fila após o passo | Novos nós descobertos                  |
| ------- | ----------- | ----------------- | -------------------------------------- |
| Inicial | —           | `[A]`             | A (0)                                  |
| 1       | A           | `[B, C]`          | B (1), C (1)                           |
| 2       | B           | `[C, D, E]`       | D (2), E (2)                           |
| 3       | C           | `[D, E]`          | Nenhum: A e E já foram descobertos.    |
| 4       | D           | `[E, F]`          | F (3)                                  |
| 5       | E           | `[F]`             | Nenhum: B, C e F já foram descobertos. |
| 6       | F           | `[]`              | Destino encontrado.                    |

A pesquisa devolve 3, o número mínimo de arestas para chegar a F a partir de A.

### Invariante do BFS

Um **invariante** é uma propriedade que se mantém verdadeira ao longo das iterações de um algoritmo.

No BFS, quando um nó é descoberto e colocado na fila, a distância que lhe atribuímos já é mínima. A fila mantém os nós por ordem não decrescente de distância.

Quando examinamos uma aresta de `node` para `nb`, sendo `nb` ainda desconhecido:

```python
# Regra de atualização (dentro do BFS):
# dist[nb] = dist[node] + 1
```

Se existisse um caminho mais curto até `nb`, esse nó teria sido descoberto numa camada anterior. É por isso que não precisamos de atualizar a sua distância depois de ser descoberto.

### BFS para todas as distâncias

Em vez de terminar quando encontramos um destino, podemos continuar a pesquisa até esgotar a fila, obtendo a distância mínima para todos os nós alcançáveis.

Neste caso, o dicionário `dist` pode substituir o conjunto `visited`: se uma chave já existe no dicionário, esse nó já foi descoberto.

```python
def bfs_distances(g: Graph, start: str) -> dict[str, int]:
    dist = {start: 0}
    queue = deque([start])

    while queue:
        node = queue.popleft()
        for nb in g[node]:
            if nb not in dist:
                dist[nb] = dist[node] + 1
                queue.append(nb)

    return dist


distancias = bfs_distances(grafo, "A")
assert distancias == {"A": 0, "B": 1, "C": 1, "D": 2, "E": 2, "F": 3}
assert "X" not in distancias
assert distancias.get("X") is None
```

### BFS com caminho completo

A distância indica o comprimento do caminho, mas não indica por quais nós temos de passar.

Uma possibilidade é guardar um par `(distância, caminho)` para cada nó descoberto.

```python
def bfs_full_path(g: Graph, start: str, dest: str
                  ) -> tuple[int, list[str]] | None:
    queue = deque([start])
    info = {start: (0, [start])}

    while queue:
        node = queue.popleft()
        distancia, caminho = info[node]

        if node == dest:
            return distancia, caminho

        for nb in g[node]:
            if nb not in info:
                info[nb] = (distancia + 1, caminho + [nb])
                queue.append(nb)

    return None


assert bfs_full_path(grafo, "A", "F") == (3, ["A", "B", "D", "F"])
assert bfs_full_path(grafo, "A", "X") is None
```

`caminho + [nb]` cria uma lista nova. Utilizar `caminho.append(nb)` alteraria a mesma lista partilhada por vários caminhos e poderia produzir resultados incorretos.

Esta versão é simples, mas copia o caminho em cada descoberta, podendo guardar muitas listas semelhantes.

### Reconstruir o caminho através dos predecessores

Uma alternativa mais eficiente é guardar apenas o **predecessor** de cada nó: o nó a partir do qual foi descoberto.

Utilizamos um dicionário `prev`, em que `prev[nb] = node` significa que chegámos a `nb` a partir de `node`.

| Nó  | Predecessor |
| --- | ----------- |
| A   | `None`      |
| B   | A           |
| C   | A           |
| D   | B           |
| E   | B           |
| F   | D           |

Depois da pesquisa, seguimos os predecessores do destino até ao início:

```text
F <- D <- B <- A  (seguimos F, D, B, A)
A -> B -> D -> F  (invertemos a ordem)
```

Podemos implementar uma função de reconstrução, que também será útil mais tarde no algoritmo de Dijkstra.

```python
def reconstruct_path(prev: dict[str, str | None], start: str,
                     dest: str) -> list[str] | None:
    caminho = []
    atual: str | None = dest

    while atual is not None:
        caminho.append(atual)
        if atual == start:
            return list(reversed(caminho))
        atual = prev.get(atual)

    return None


def bfs_path(g: Graph, start: str, dest: str) -> list[str] | None:
    prev: dict[str, str | None] = {start: None}
    queue = deque([start])

    while queue:
        node = queue.popleft()
        if node == dest:
            return reconstruct_path(prev, start, dest)

        for nb in g[node]:
            if nb not in prev:
                prev[nb] = node
                queue.append(nb)

    return None


assert bfs_path(grafo, "A", "F") == ["A", "B", "D", "F"]
assert bfs_path(grafo, "A", "A") == ["A"]
assert bfs_path(grafo, "A", "X") is None
```

A função de reconstrução assume que os predecessores formam caminhos sem ciclos. O comprimento de um caminho devolvido pode ser calculado com `len(caminho) - 1`.

### Influência da ordem dos vizinhos

Podem existir vários caminhos de comprimento mínimo. O BFS encontra um deles, dependendo da ordem pela qual os vizinhos são explorados.

```python
grafo_inverso = {
    node: list(reversed(adj))
    for node, adj in grafo.items()
}

assert bfs_path(grafo, "A", "F") == ["A", "B", "D", "F"]
assert bfs_path(grafo_inverso, "A", "F") == ["A", "C", "E", "F"]
assert bfs(grafo, "A", "F") == bfs(grafo_inverso, "A", "F") == 3
```

A ordem pode mudar o caminho obtido, mas não muda a distância mínima.

### Custo do BFS

Considerando `V` nós e `E` arestas:

- Cada nó é inserido e retirado da fila, no máximo, uma vez.
- Cada lista de adjacência é percorrida uma vez quando o nó correspondente é processado.
- Num grafo não dirigido, cada aresta aparece duas vezes nas listas de adjacência.

Com `deque`, conjuntos e dicionários, o custo temporal é `O(V + E)` e o espaço auxiliar é `O(V)` para a versão que guarda distâncias e/ou predecessores (assumindo operações médias de custo constante em conjuntos e dicionários).

A versão que guarda cópias completas dos caminhos pode consumir mais tempo e memória, chegando a `O(V²)` de espaço para as listas de caminhos. Usar `list.pop(0)` em vez de `deque.popleft()` também pode aumentar significativamente o tempo.

## Pesquisa em profundidade (DFS)

O **DFS** (_Depth-First Search_) explora um grafo em profundidade, avançando por alternativas mais recentemente descobertas. Utiliza uma pilha, em vez de uma fila.

É utilizado para determinar se um nó é alcançável e explorar ligações de um grafo. O primeiro caminho encontrado não é necessariamente o mais curto.

### Algoritmo

1. Colocar o nó inicial na pilha e marcá-lo como descoberto.
2. Retirar o nó que se encontra no topo da pilha.
3. Se for o destino, terminar com sucesso.
4. Inserir os vizinhos ainda não descobertos na pilha e marcá-los.
5. Repetir enquanto a pilha não estiver vazia.

Tal como no BFS, marcamos os nós quando são inseridos para impedir repetições.

### Implementação iterativa

```python
def dfs(g: Graph, start: str, dest: str) -> bool:
    stack = [start]
    visited = {start}

    while stack:
        node = stack.pop()
        if node == dest:
            return True

        for nb in reversed(g[node]):
            if nb not in visited:
                visited.add(nb)
                stack.append(nb)

    return False


assert dfs(grafo, "A", "F") is True
assert dfs(grafo, "A", "X") is False
```

`reversed()` serve para percorrer os vizinhos pela ordem inversa. Se a lista estiver por ordem alfabética, o menor vizinho é inserido por último, ficando no topo da pilha e sendo o primeiro a sair.

Esta implementação iterativa marca todos os novos vizinhos ao colocá-los na pilha. Em grafos com ligações cruzadas, a ordem pode diferir da de uma implementação recursiva de DFS, embora a resposta de alcançabilidade seja a mesma.

### Execução passo a passo

Considere este novo **grafo dirigido**:

```python
grafo_dfs: Graph = {
    "s": ["a", "b"],
    "a": ["c"],
    "b": ["t"],
    "c": ["b", "d"],
    "d": ["t"],
    "t": [],
}
```

Vamos procurar `t` a partir de `s`. O topo da pilha encontra-se à direita.

| Passo   | Nó retirado | Pilha após o passo | Explicação                           |
| ------- | ----------- | ------------------ | ------------------------------------ |
| Inicial | —           | `[s]`              | s é descoberto.                      |
| 1       | s           | `[b, a]`           | b e a entram pela ordem inversa.     |
| 2       | a           | `[b, c]`           | c é descoberto.                      |
| 3       | c           | `[b, d]`           | d entra; b já tinha sido descoberto. |
| 4       | d           | `[b, t]`           | t é descoberto.                      |
| 5       | t           | `[b]`              | Destino encontrado.                  |

A ordem de processamento é `s, a, c, d, t`. A função devolve `True`.

O percurso de descoberta do destino pelo DFS é `s → a → c → d → t`, com quatro arestas. No entanto, o caminho `s → b → t` tem apenas duas arestas.

```python
assert dfs(grafo_dfs, "s", "t") is True
assert bfs(grafo_dfs, "s", "t") == 2
assert bfs_path(grafo_dfs, "s", "t") == ["s", "b", "t"]
```

### Nós alcançáveis e caminho encontrado por DFS

Para obter todos os nós alcançáveis, basta não terminar a pesquisa quando encontramos um destino.

```python
def dfs_reachable(g: Graph, start: str) -> set[str]:
    stack = [start]
    visited = {start}

    while stack:
        node = stack.pop()
        for nb in reversed(g[node]):
            if nb not in visited:
                visited.add(nb)
                stack.append(nb)

    return visited


assert dfs_reachable(grafo, "A") == {"A", "B", "C", "D", "E", "F"}
assert dfs_reachable(grafo, "X") == {"X"}
```

Também podemos guardar predecessores, tal como fizemos no BFS, obtendo um caminho válido, mas sem garantir que é mínimo.

```python
def dfs_path(g: Graph, start: str, dest: str) -> list[str] | None:
    stack = [start]
    prev: dict[str, str | None] = {start: None}

    while stack:
        node = stack.pop()
        if node == dest:
            return reconstruct_path(prev, start, dest)

        for nb in reversed(g[node]):
            if nb not in prev:
                prev[nb] = node
                stack.append(nb)

    return None


assert dfs_path(grafo_dfs, "s", "t") == ["s", "a", "c", "d", "t"]
```

### BFS vs DFS

| Característica                   | BFS                  | DFS                |
| -------------------------------- | -------------------- | ------------------ |
| Estrutura                        | Fila                 | Pilha              |
| Retira                           | Primeiro nó inserido | Último nó inserido |
| Operação                         | `popleft()`          | `pop()`            |
| Estratégia                       | Por camadas          | Em profundidade    |
| Determina alcançabilidade        | Sim                  | Sim                |
| Garante caminho mínimo sem pesos | Sim                  | Não                |
| Tempo (listas de adjacência)     | `O(V + E)`           | `O(V + E)`         |
| Espaço auxiliar                  | `O(V)`               | `O(V)`             |

## Grafos pesados

Um **grafo pesado**, ou ponderado, é um grafo em que cada aresta possui um peso numérico. Esse peso pode representar um preço, uma distância, uma duração ou qualquer outro custo.

Em Python, podemos representar cada vizinho através do tuplo `(nó, peso)`.

```python
WeightedGraph = dict[str, list[tuple[str, int]]]

grafo_pesado: WeightedGraph = {
    "A": [("B", 7), ("C", 2)],
    "B": [("D", 2), ("E", 9)],
    "C": [("B", 3), ("D", 8)],
    "D": [("E", 1)],
    "E": [],
    "X": [],
}

for vizinho, peso in grafo_pesado["A"]:
    print(vizinho, peso)
# B 7
# C 2
```

Este grafo é dirigido. O tuplo `("B", 7)` na lista de A significa que existe uma aresta A → B com custo 7.

Num grafo pesado não dirigido, representaríamos uma ligação de custo 7 nas duas listas, com o mesmo peso.

### Custo de um caminho

O custo de um caminho é a **soma dos pesos** das arestas pelas quais passamos.

No grafo anterior existem, entre outros, estes caminhos de A até E:

| Caminho           | Número de arestas |             Custo |
| ----------------- | ----------------: | ----------------: |
| A → B → E         |                 2 |        7 + 9 = 16 |
| A → C → D → E     |                 3 |    2 + 8 + 1 = 11 |
| A → B → D → E     |                 3 |    7 + 2 + 1 = 10 |
| A → C → B → D → E |                 4 | 2 + 3 + 2 + 1 = 8 |

O menor custo é 8, apesar de esse caminho ter mais arestas do que os outros.

### Porque o BFS não é suficiente

```text
        12
    A -------> T
    |          ^
  3 |          | 2
    v          |
    B ---------+
```

O BFS encontraria A → T primeiro, pois tem uma única aresta. Contudo, A → B → T tem custo total 5, inferior a 12.

Para minimizar a soma de pesos não negativos, utilizamos o algoritmo de Dijkstra.

## Algoritmo de Dijkstra

O **algoritmo de Dijkstra** calcula o custo mínimo de um nó inicial até cada nó alcançável num grafo ponderado com pesos não negativos.

Ao contrário do BFS, não escolhe os nós pela ordem em que foram descobertos. Escolhe sempre o **nó ainda não fixado que possui a menor distância provisória**.

### Estado do algoritmo

- `dist`: menor custo encontrado até ao momento para cada nó.
- `prev`: predecessor no caminho que produz esse menor custo.
- `visited`: conjunto de nós cuja distância foi definitivamente fixada.

Inicialmente, a distância do nó inicial é 0 e a dos restantes é infinito (`float("inf")`). Todos os predecessores são `None` e nenhum nó pertence a `visited`.

```python
assert float("inf") > 1000000000
assert 5 + float("inf") == float("inf")
```

> Dijkstra é diferente de BFS e DFS no momento em que marca um nó: um nó pode ser descoberto e ter a sua distância melhorada várias vezes antes de ser fixado em `visited`.

### Relaxamento de uma aresta

Quando estamos a processar `node`, tentamos encontrar um caminho mais barato até cada vizinho `nb`.

O custo candidato é a distância de `node` mais o peso da aresta que o liga ao vizinho.

```python
# Regra de relaxamento (dentro de Dijkstra):
# candidate = dist[node] + weight
# if candidate < dist[nb]:
#     dist[nb] = candidate
#     prev[nb] = node
```

Por exemplo, se `dist["B"]` é 7, mas existe um caminho a partir de C, com `dist["C"] = 2` e peso C → B igual a 3, obtemos 2 + 3 = 5.

Como 5 é menor do que 7, atualizamos a distância de B e colocamos C como predecessor de B.

### Escolher o próximo nó

Na versão estudada, a seleção do próximo nó é efetuada através de uma pesquisa linear entre todos os nós do grafo.

```python
def closest_unvisited(g: WeightedGraph, visited: set[str],
                      dist: dict[str, float]) -> str | None:
    best = None
    for node in g:
        if node not in visited:
            if best is None or dist[node] < dist[best]:
                best = node
    return best
```

A função devolve `None` se todos os nós já estiverem visitados. Se os nós restantes tiverem todos distância infinita, poderá devolver um desses nós; o ciclo principal deteta esse caso e termina.

### Implementação completa

```python
def dijkstra(g: WeightedGraph, start: str
             ) -> tuple[dict[str, float], dict[str, str | None]]:
    dist: dict[str, float] = {node: float("inf") for node in g}
    prev: dict[str, str | None] = {node: None for node in g}
    visited: set[str] = set()
    dist[start] = 0

    while len(visited) < len(g):
        node = closest_unvisited(g, visited, dist)

        if node is None or dist[node] == float("inf"):
            break

        visited.add(node)

        for nb, weight in g[node]:
            candidate = dist[node] + weight
            if candidate < dist[nb]:
                dist[nb] = candidate
                prev[nb] = node

    return dist, prev


custos, anteriores = dijkstra(grafo_pesado, "A")
assert custos == {"A": 0, "B": 5, "C": 2, "D": 7, "E": 8, "X": float("inf")}
assert anteriores == {"A": None, "B": "C", "C": "A", "D": "B", "E": "D", "X": None}
```

O algoritmo pressupõe que todos os pesos são não negativos e que os nós estão devidamente representados no dicionário. O tipo `float` permite representar infinito, embora os pesos do nosso exemplo sejam inteiros.

### Execução passo a passo

Vamos executar Dijkstra no `grafo_pesado`, a partir de A.

**Estado inicial:**

| Nó   |   A |   B |   C |   D |   E |   X |
| ---- | --: | --: | --: | --: | --: | --: |
| dist |   0 |   ∞ |   ∞ |   ∞ |   ∞ |   ∞ |
| prev |   — |   — |   — |   — |   — |   — |

**Passo 1 — fixar A (custo 0)**

- A → B: custo 0 + 7 = 7. Atualizamos B, com predecessor A.
- A → C: custo 0 + 2 = 2. Atualizamos C, com predecessor A.
- O próximo nó é C, pois tem custo provisório 2.

**Passo 2 — fixar C (custo 2)**

- C → B: custo 2 + 3 = 5. Como 5 < 7, melhoramos B e alteramos o predecessor para C.
- C → D: custo 2 + 8 = 10. Atualizamos D, com predecessor C.
- O próximo nó é B, com custo 5.

**Passo 3 — fixar B (custo 5)**

- B → D: custo 5 + 2 = 7. Como 7 < 10, atualizamos D e o respetivo predecessor.
- B → E: custo 5 + 9 = 14. Atualizamos E, com predecessor B.
- O próximo nó é D, com custo 7.

**Passo 4 — fixar D (custo 7)**

- D → E: custo 7 + 1 = 8. Como 8 < 14, melhoramos E.
- O próximo nó é E, com custo 8.

**Passo 5 — fixar E (custo 8)**

E não tem sucessores. X mantém custo infinito, logo não existe nenhum nó alcançável por fixar e o algoritmo termina.

### Tabela de estado

| Nó fixado |   A |   B |   C |   D |   E |   X |
| --------- | --: | --: | --: | --: | --: | --: |
| Inicial   |   0 |   ∞ |   ∞ |   ∞ |   ∞ |   ∞ |
| A         |   0 |   7 |   2 |   ∞ |   ∞ |   ∞ |
| C         |   0 |   5 |   2 |  10 |   ∞ |   ∞ |
| B         |   0 |   5 |   2 |   7 |  14 |   ∞ |
| D         |   0 |   5 |   2 |   7 |   8 |   ∞ |
| E         |   0 |   5 |   2 |   7 |   8 |   ∞ |

| Nó                | A   | B   | C   | D   | E   | X   |
| ----------------- | --- | --- | --- | --- | --- | --- |
| Predecessor final | —   | C   | A   | B   | D   | —   |

Ordem dos nós fixados: **A, C, B, D, E**.

### Reconstrução do caminho mínimo

A partir do destino E, percorremos os valores de `prev` até encontrar A:

```text
E <- D <- B <- C <- A
```

Invertendo a lista, obtemos A → C → B → D → E.

Podemos reutilizar a função `reconstruct_path` definida na secção do BFS.

```python
def dijkstra_path(g: WeightedGraph, start: str, dest: str
                  ) -> tuple[float, list[str]] | None:
    dist, prev = dijkstra(g, start)

    if dist[dest] == float("inf"):
        return None

    caminho = reconstruct_path(prev, start, dest)
    if caminho is None:
        return None
    return dist[dest], caminho


assert dijkstra_path(grafo_pesado, "A", "E") == (8, ["A", "C", "B", "D", "E"])
assert dijkstra_path(grafo_pesado, "A", "A") == (0, ["A"])
assert dijkstra_path(grafo_pesado, "A", "X") is None
```

### Invariante e limitações

Ao fixar um nó através de Dijkstra, a sua distância já é mínima. Como os pesos não são negativos, continuar por outros nós que têm uma distância provisória igual ou superior não pode produzir um caminho mais barato até esse nó.

- Pesos iguais a zero são permitidos.
- Pesos negativos podem invalidar o resultado, mesmo que não haja ciclos.
- Nós inalcançáveis conservam a distância infinita.
- A primeira descoberta do destino não garante que o seu custo já seja mínimo. Se quisermos interromper a pesquisa mais cedo, devemos fazê-lo quando o destino é escolhido como o nó de menor distância e fixado.

### Custo de Dijkstra

A função `closest_unvisited` percorre todos os V nós em cada escolha. Como podemos realizar até V escolhas, esta parte custa `O(V²)`.

O processamento das listas de adjacência custa `O(E)`. O custo temporal desta implementação é, portanto, `O(V² + E)` e o espaço auxiliar é `O(V)`.

Existem versões que utilizam filas de prioridade para melhorar a seleção do próximo nó, mas nesta matéria utilizamos a versão baseada em pesquisa linear.

## Pesquisa linear

A **pesquisa linear** (_linear search_) procura um valor numa sequência percorrendo os seus elementos, um de cada vez, desde o início.

Não necessita de uma lista ordenada e termina quando encontra o valor procurado ou chega ao fim da sequência.

### Implementação

Nesta implementação, devolvemos o índice da primeira ocorrência do valor. Se não existir, devolvemos `None`.

```python
def linear_search(values: list[int], target: int) -> int | None:
    i = 0
    while i < len(values):
        if values[i] == target:
            return i
        i += 1
    return None


numeros = [14, 8, 23, 5, 8]
assert linear_search(numeros, 23) == 2
assert linear_search(numeros, 8) == 1
assert linear_search(numeros, 9) is None
assert linear_search([], 9) is None
```

A função devolve um índice e não o valor encontrado. Se o valor existir várias vezes, devolve o índice da primeira ocorrência.

Uma versão com `for` e `enumerate` é igualmente válida:

```python
def linear_search_for(values: list[int], target: int) -> int | None:
    for i, value in enumerate(values):
        if value == target:
            return i
    return None


assert linear_search_for(numeros, 23) == 2
```

### Execução passo a passo

Para procurar 23 em `[14, 8, 23, 5, 8]`:

| Índice | Valor | Comparação | Ação       |
| -----: | ----: | ---------- | ---------- |
|      0 |    14 | 14 != 23   | Avançar    |
|      1 |     8 | 8 != 23    | Avançar    |
|      2 |    23 | 23 == 23   | Devolver 2 |

Foram necessárias três comparações. O algoritmo não chega às posições 3 e 4.

### Invariante e custo

Antes de examinar a posição `i`, sabemos que o valor procurado não está em nenhuma posição anterior a `i`.

- Melhor caso: o alvo está na primeira posição (`O(1)`).
- Pior caso: o alvo está na última posição ou não existe (`O(n)`).
- Espaço auxiliar: `O(1)`, pois não são criadas estruturas que cresçam com a lista.

Em Python, podemos usar `target in values` para verificar se um valor existe. O método `values.index(target)` devolve a primeira posição, mas lança `ValueError` se o valor não existir, ao contrário das funções anteriores.

```python
assert 23 in numeros
assert numeros.index(23) == 2
assert 9 not in numeros
```

Cuidado com a utilização de uma condição como `if linear_search(values, target):`, porque o índice válido 0 é considerado falso em Python. Devemos comparar explicitamente com `None`.

```python
pos = linear_search(numeros, 14)
if pos is not None:
    print("Encontrado na posição", pos)  # Encontrado na posição 0
```

## Inserção numa lista

Para inserir um elemento numa dada posição de uma lista, sem eliminar os elementos existentes, precisamos de abrir espaço.

Por exemplo, inserir 6 na posição 2 de `[1, 4, 8, 10]`:

```text
Original:             [1, 4, 8, 10]
Aumentar a lista:     [1, 4, 8, 10, 6]
Deslocar o 10:        [1, 4, 8, 10, 10]
Deslocar o 8:         [1, 4, 8, 8, 10]
Escrever o 6:         [1, 4, 6, 8, 10]
```

Os elementos têm de ser deslocados **da direita para a esquerda**, porque, se os deslocássemos no sentido contrário, poderíamos substituir valores que ainda não tínhamos guardado.

### Inserir numa posição

```python
def insert_at(values: list[int], pos: int, value: int) -> None:
    if pos < 0 or pos > len(values):
        raise IndexError("Posição inválida")

    values.append(value)
    i = len(values) - 1

    while i > pos:
        values[i] = values[i - 1]
        i -= 1

    values[pos] = value


lista = [1, 4, 8, 10]
insert_at(lista, 2, 6)
assert lista == [1, 4, 6, 8, 10]
insert_at(lista, len(lista), 12)
assert lista == [1, 4, 6, 8, 10, 12]
insert_at(lista, 0, 0)
assert lista == [0, 1, 4, 6, 8, 10, 12]
```

A função altera a lista original e aceita índices de 0 até `len(values)`, incluindo a posição imediatamente após o último elemento. Uma lista vazia só admite a posição 0.

Em Python, o método `insert()` faz a inserção diretamente:

```python
lista = [1, 4, 8, 10]
lista.insert(2, 6)
assert lista == [1, 4, 6, 8, 10]
```

O método nativo e a função que implementámos têm regras diferentes para posições fora dos limites: `list.insert()` adapta esses índices, enquanto `insert_at()` lança `IndexError`.

### Inserção numa lista ordenada

Se a lista já estiver ordenada, podemos procurar a posição adequada para o novo elemento e inseri-lo sem destruir a ordenação.

```python
def insert_sorted(values: list[int], value: int) -> None:
    pos = 0
    while pos < len(values) and values[pos] <= value:
        pos += 1
    insert_at(values, pos, value)


lista = [2, 4, 9, 15]
insert_sorted(lista, 7)
assert lista == [2, 4, 7, 9, 15]
insert_sorted(lista, 1)
assert lista == [1, 2, 4, 7, 9, 15]
```

A condição `<=` coloca o novo valor depois dos valores iguais que já existem.

Inserir numa lista pode ter custo `O(n)`, uma vez que podemos precisar de deslocar quase todos os elementos. Encontrar a posição mais rapidamente não elimina esse custo de deslocamento.

## Pesquisa binária

A **pesquisa binária** (_binary search_) procura um valor numa sequência ordenada, eliminando aproximadamente metade dos elementos candidatos em cada iteração.

Em vez de comparar os valores do início para o fim, compara o alvo com o elemento do meio do intervalo ainda possível.

### Pré-condição: lista ordenada

A lista tem de estar ordenada segundo a mesma ordem que utilizamos nas comparações. Vamos considerar a ordem crescente, admitindo também elementos repetidos.

Se o elemento do meio for menor do que o alvo, todos os elementos à esquerda são menores ou iguais ao do meio e, por isso, também são menores do que o alvo. Podemos descartá-los.

Se a lista não estivesse ordenada, essa conclusão não seria válida.

A eficiência da pesquisa binária também pressupõe que conseguimos aceder diretamente ao elemento numa dada posição, como acontece com uma lista de Python.

### Estado do algoritmo

Utilizamos três índices:

- `lo`: primeiro índice do intervalo de pesquisa.
- `hi`: último índice do intervalo de pesquisa.
- `mid`: índice do meio, calculado através de divisão inteira.

```python
lo = 0
hi = 7
mid = (lo + hi) // 2
assert mid == 3
```

Ambos os limites são inclusivos. Inicialmente, `lo = 0` e `hi = len(values) - 1`.

Em cada iteração:

| Comparação              | Conclusão                            | Ação           |
| ----------------------- | ------------------------------------ | -------------- |
| `values[mid] == target` | Encontrámos o alvo.                  | `return mid`   |
| `values[mid] < target`  | O alvo, se existir, está à direita.  | `lo = mid + 1` |
| `values[mid] > target`  | O alvo, se existir, está à esquerda. | `hi = mid - 1` |

Se `lo > hi`, o intervalo ficou vazio e o valor não existe.

### Implementação

```python
def binary_search(values: list[int], target: int) -> int | None:
    lo = 0
    hi = len(values) - 1

    while lo <= hi:
        mid = (lo + hi) // 2

        if values[mid] == target:
            return mid
        elif values[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1

    return None


ordenados = [3, 6, 9, 12, 18, 24, 30, 42]
assert binary_search(ordenados, 30) == 6
assert binary_search(ordenados, 17) is None
assert binary_search(ordenados, 3) == 0
assert binary_search(ordenados, 42) == 7
assert binary_search([], 10) is None
assert binary_search([10], 10) == 0
```

### Trace: valor encontrado

Pesquisar 30 na lista:

```text
Índice:  0   1   2    3    4    5    6    7
Valor:   3   6   9   12   18   24   30   42
```

| Passo |  lo |  hi | mid | `values[mid]` | Ação                    |
| ----: | --: | --: | --: | ------------: | ----------------------- |
|     1 |   0 |   7 |   3 |            12 | 12 < 30 → lo = 4        |
|     2 |   4 |   7 |   5 |            24 | 24 < 30 → lo = 6        |
|     3 |   6 |   7 |   6 |            30 | Encontrado → devolver 6 |

```text
Estado inicial: [3, 6, 9, 12, 18, 24, 30, 42]
Após passo 1:                [18, 24, 30, 42]
Após passo 2:                        [30, 42]
Após passo 3:                         30
```

### Trace: valor não encontrado

Pesquisar 17 na mesma lista:

| Passo |  lo |  hi | mid | `values[mid]` | Ação   |
| ----: | --: | --: | --: | ------------: | ------ |
|     1 |   0 |   7 |   3 |            12 | lo = 4 |
|     2 |   4 |   7 |   5 |            24 | hi = 4 |
|     3 |   4 |   4 |   4 |            18 | hi = 3 |

Agora `lo = 4` e `hi = 3`. Como `lo > hi`, a condição do ciclo é falsa e devolvemos `None`.

### Invariante da pesquisa binária

No início de cada iteração, se o alvo existir na lista e ainda não tiver sido encontrado, pelo menos uma das suas ocorrências encontra-se no intervalo delimitado por `lo` e `hi`.

- Inicialmente, o intervalo contém toda a lista.
- A ordenação permite descartar uma parte sem perder uma eventual ocorrência do alvo.
- O intervalo diminui em cada iteração em que o alvo ainda não foi encontrado.
- Se o intervalo ficar vazio, o alvo não existe.

> Ao atualizar os limites, utilizamos `mid + 1` e `mid - 1`, porque a posição `mid` já foi comparada. Esquecermo-nos de somar ou subtrair 1 pode originar um ciclo infinito.

### Valores repetidos

Ao contrário da versão de pesquisa linear estudada, a pesquisa binária não garante que devolve a primeira ocorrência.

```python
valores = [2, 5, 5, 5, 9]
assert linear_search(valores, 5) == 1
assert binary_search(valores, 5) == 2
```

Se for necessário obter a primeira ocorrência, podemos continuar a procurar à esquerda depois de encontrar uma correspondência, guardando a melhor posição encontrada.

```python
def binary_search_first(values: list[int], target: int) -> int | None:
    lo = 0
    hi = len(values) - 1
    resultado = None

    while lo <= hi:
        mid = (lo + hi) // 2
        if values[mid] == target:
            resultado = mid
            hi = mid - 1
        elif values[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1

    return resultado


assert binary_search_first(valores, 5) == 1
assert binary_search_first(valores, 4) is None
```

### Custo da pesquisa binária

Em cada iteração, o intervalo de pesquisa fica aproximadamente reduzido a metade. Para `n >= 1`, o máximo de iterações da versão apresentada é `floor(log2(n)) + 1`.

| Número de elementos | Pesquisa linear (pior caso) | Pesquisa binária (máximo de iterações) |
| ------------------: | --------------------------: | -------------------------------------: |
|                  16 |                          16 |                                      5 |
|               1 024 |                       1 024 |                                     11 |
|           1 000 000 |                   1 000 000 |                                     20 |
|       1 000 000 000 |               1 000 000 000 |                                     30 |

Cada iteração faz um número constante de comparações. O custo temporal no pior caso é `O(log n)` e o espaço auxiliar é `O(1)`. Se encontrarmos imediatamente o alvo, o custo é `O(1)`.

Ordenar previamente os dados também tem um custo. Se vamos realizar apenas uma pesquisa numa lista não ordenada, a pesquisa linear pode ser mais apropriada. Se os dados já estão ordenados ou serão consultados muitas vezes, a pesquisa binária pode ser mais vantajosa.

### Erros comuns

| Erro                                                      | Consequência                                       |
| --------------------------------------------------------- | -------------------------------------------------- |
| Usar uma lista não ordenada.                              | Pode descartar a região que contém o alvo.         |
| Iniciar `hi = len(values)`.                               | Pode aceder a um índice inválido.                  |
| Usar `while lo < hi`.                                     | Pode ignorar o último candidato.                   |
| Usar `lo = mid` ou `hi = mid`.                            | O intervalo pode não diminuir.                     |
| Trocar a atualização de lo pela de hi.                    | Descarta a metade errada.                          |
| Não devolver `None` no fim (ou não tratar essa situação). | O caso em que o alvo não existe fica mal definido. |

**Exemplo: uma lista não ordenada**

```python
valores = [7, 1, 12, 3, 20]
assert linear_search(valores, 3) == 3
assert binary_search(valores, 3) is None  # falha apesar de 3 existir
assert binary_search(sorted(valores), 3) == 1
```

O índice obtido após ordenar é relativo à lista ordenada, não à lista original.

## Ordenação por inserção (Insertion Sort)

A **ordenação por inserção** consiste em construir progressivamente uma parte ordenada da lista.

É semelhante à forma como podemos organizar cartas na mão: pegamos na próxima carta e colocamo-la na posição correta entre as cartas que já estão ordenadas.

### Ideia do algoritmo

1. Considerar o primeiro elemento como um prefixo ordenado de comprimento 1.
2. Escolher o elemento seguinte (`value`).
3. Guardar esse valor antes de começar a deslocar elementos.
4. Deslocar para a direita os elementos do prefixo que são maiores do que `value`.
5. Colocar `value` no espaço que ficou aberto.
6. Repetir para os elementos restantes.

No final, a parte ordenada corresponde à lista inteira.

### Implementação

```python
def insertion_sort(values: list[int]) -> None:
    for i in range(1, len(values)):
        value = values[i]
        pos = i - 1

        while pos >= 0 and values[pos] > value:
            values[pos + 1] = values[pos]
            pos -= 1

        values[pos + 1] = value


lista = [7, 3, 5, 9, 2]
retorno = insertion_sort(lista)
assert lista == [2, 3, 5, 7, 9]
assert retorno is None
```

Explicação das principais instruções:

- `range(1, len(values))`: o primeiro elemento está sozinho e, por isso, já se encontra ordenado.
- `value = values[i]`: guarda o elemento que vamos inserir, antes de o substituir durante os deslocamentos.
- `pos = i - 1`: começa no último elemento do prefixo ordenado.
- `values[pos + 1] = values[pos]`: desloca um elemento maior uma posição para a direita.
- `values[pos + 1] = value`: coloca o elemento guardado na posição correta.

Na condição do `while`, devemos colocar `pos >= 0` antes de procurar `values[pos]`. O operador `and` utiliza avaliação em curto-circuito: se o primeiro teste for falso, o segundo não será avaliado.

A lista é alterada **in-place**, isto é, no próprio objeto. A função não devolve uma lista nova.

### Trace: prefixo ordenado

Consideremos a lista `[7, 3, 5, 9, 2]`.

| Iteração | Prefixo antes  | Valor a inserir | Deslocamentos | Estado após a inserção |
| -------: | -------------- | --------------: | ------------- | ---------------------- |
|        1 | `[7]`          |               3 | 7             | `[3, 7, 5, 9, 2]`      |
|        2 | `[3, 7]`       |               5 | 7             | `[3, 5, 7, 9, 2]`      |
|        3 | `[3, 5, 7]`    |               9 | Nenhum        | `[3, 5, 7, 9, 2]`      |
|        4 | `[3, 5, 7, 9]` |               2 | 9, 7, 5, 3    | `[2, 3, 5, 7, 9]`      |

Durante a última iteração, a lista passa temporariamente por estes estados:

```text
Valor guardado: 2

[3, 5, 7, 9, 2]  estado inicial
[3, 5, 7, 9, 9]  deslocar 9
[3, 5, 7, 7, 9]  deslocar 7
[3, 5, 5, 7, 9]  deslocar 5
[3, 3, 5, 7, 9]  deslocar 3
[2, 3, 5, 7, 9]  inserir 2
```

É normal que alguns valores apareçam temporariamente repetidos. O valor a inserir continua guardado na variável `value` e não se perde.

### Invariante do Insertion Sort

No início de cada iteração com índice `i`, o prefixo `values[:i]` já está ordenado e contém os mesmos elementos que as primeiras i posições originais, embora possam estar noutra ordem.

Ao inserir o elemento seguinte corretamente, o prefixo ordenado cresce uma posição e passa a ser `values[:i + 1]`.

Quando o ciclo termina, todo o conteúdo está ordenado. Uma lista vazia ou com um único elemento já está ordenada, pelo que o ciclo não executa nenhuma iteração nesses casos.

### Custo do Insertion Sort

- **Melhor caso:** a lista já está ordenada. A condição de deslocamento falha logo em cada iteração. Custo `O(n)`.
- **Pior caso:** a lista está por ordem decrescente. Cada elemento precisa de atravessar todo o prefixo ordenado. Custo `O(n²)`.
- **Caso médio:** para uma permutação aleatória de elementos distintos, custo `O(n²)`.
- **Espaço auxiliar:** `O(1)`, pois apenas utiliza variáveis auxiliares de tamanho constante.

No pior caso, são necessários `1 + 2 + ... + (n - 1) = n(n - 1) / 2` deslocamentos.

O facto de existirem dois ciclos não significa necessariamente que o algoritmo faz sempre n² operações: o ciclo interior pode terminar imediatamente quando a lista já está ordenada.

### Estabilidade

Uma ordenação é **estável** quando elementos que têm a mesma chave de ordenação mantêm a sua ordem relativa original.

Por exemplo, queremos ordenar estudantes pela nota:

| Ordem original | Nome   | Nota |
| -------------: | ------ | ---: |
|              1 | Leonor |   17 |
|              2 | Tiago  |   14 |
|              3 | Marta  |   17 |
|              4 | Hugo   |   14 |

Uma ordenação estável por nota crescente coloca Tiago antes de Hugo e Leonor antes de Marta.

O Insertion Sort é estável na versão apresentada porque apenas desloca elementos **estritamente maiores** (`>`) do que o valor a inserir. Se utilizássemos `>=`, poderíamos trocar a ordem de elementos com a mesma chave.

Podemos adaptar o algoritmo a registos representados por tuplos, comparando apenas a nota:

```python
def insertion_sort_grades(values: list[tuple[str, int]]) -> None:
    for i in range(1, len(values)):
        value = values[i]
        pos = i - 1

        while pos >= 0 and values[pos][1] > value[1]:
            values[pos + 1] = values[pos]
            pos -= 1

        values[pos + 1] = value


alunos = [("Leonor", 17), ("Tiago", 14), ("Marta", 17), ("Hugo", 14)]
insertion_sort_grades(alunos)
assert alunos == [("Tiago", 14), ("Hugo", 14), ("Leonor", 17), ("Marta", 17)]
```

## Ordenação em Python

Na prática, não precisamos de implementar manualmente um algoritmo de ordenação sempre que queremos ordenar uma coleção. Python disponibiliza `sorted()` e o método `sort()`, ambos estáveis.

| Operação           | Resultado           | Altera a lista original? |
| ------------------ | ------------------- | ------------------------ |
| `sorted(iteravel)` | Nova lista ordenada | Não                      |
| `lista.sort()`     | `None`              | Sim                      |

```python
numeros = [9, 1, 6]
ordenados = sorted(numeros)
assert ordenados == [1, 6, 9]
assert numeros == [9, 1, 6]

numeros.sort()
assert numeros == [1, 6, 9]
```

Para ordenar por ordem decrescente:

```python
assert sorted([9, 1, 6], reverse=True) == [9, 6, 1]
```

### O argumento key

O argumento `key` permite indicar a característica que queremos utilizar na ordenação. Essa característica é obtida através de uma função aplicada a cada elemento.

**Exemplo: ordenar livros pelo preço**

```python
livros = [("Python", 24.50), ("Lógica", 18.00), ("Algoritmos", 21.00)]

por_preco = sorted(livros, key=lambda livro: livro[1])
assert por_preco == [("Lógica", 18.00), ("Algoritmos", 21.00), ("Python", 24.50)]
```

A expressão `lambda livro: livro[1]` é uma pequena função que recebe um tuplo e devolve o elemento na posição 1, ou seja, o preço. As funções lambda serão estudadas com mais detalhe no capítulo de programação funcional.

A mesma ordenação pode ser feita com uma função normal:

```python
def preco(livro: tuple[str, float]) -> float:
    return livro[1]


assert sorted(livros, key=preco) == por_preco
```

Podemos ainda combinar `key` com `reverse=True`.

```python
assert sorted(livros, key=preco, reverse=True)[0] == ("Python", 24.50)
```

Quando dois elementos têm a mesma chave, `sorted()` e `sort()` preservam a sua ordem relativa original, incluindo numa ordenação decrescente.

## Resumo dos algoritmos

### Pesquisa em grafos

| Algoritmo | Quando utilizar                              | Resultado habitual                  | Custo temporal |
| --------- | -------------------------------------------- | ----------------------------------- | -------------- |
| BFS       | Grafo sem pesos (ou custos positivos iguais) | Distâncias mínimas / caminho mínimo | `O(V + E)`     |
| DFS       | Explorar ou verificar se um nó é alcançável  | `True` / `False` ou um caminho      | `O(V + E)`     |
| Dijkstra  | Grafo pesado com pesos não negativos         | Custos mínimos e predecessores      | `O(V² + E)`    |

Os custos correspondem às implementações deste capítulo: listas de adjacência, fila `deque`, pilha `list` e seleção linear em Dijkstra.

### Pesquisa e ordenação de listas

| Algoritmo             | Pré-condição                               | Melhor caso                         | Pior caso  |
| --------------------- | ------------------------------------------ | ----------------------------------- | ---------- |
| Pesquisa linear       | Nenhuma condição de ordenação              | `O(1)`                              | `O(n)`     |
| Pesquisa binária      | Lista ordenada e acesso direto aos índices | `O(1)`                              | `O(log n)` |
| Inserção numa posição | Índice de inserção válido                  | `O(1)` amortizado (no fim da lista) | `O(n)`     |
| Insertion Sort        | Elementos comparáveis                      | `O(n)`                              | `O(n²)`    |

`V` é o número de nós, `E` o número de arestas e `n` o número de elementos da lista. A notação Big-O descreve um limite superior assintótico para o crescimento do custo, e não o número exato de operações.

### Como escolher o algoritmo?

- Precisas de saber se existe um caminho entre dois nós? BFS ou DFS.
- Precisas do menor número de ligações entre dois nós? BFS.
- Precisas do caminho com menor custo, havendo pesos não negativos diferentes? Dijkstra.
- Precisas de procurar um elemento numa lista desordenada? Pesquisa linear.
- Precisas de procurar um elemento numa lista já ordenada? Pesquisa binária.
- Precisas de implementar uma ordenação que constrói gradualmente um prefixo ordenado? Insertion Sort.

## Exercícios de revisão

### Exercício 1 — Representar grafos

Uma rede não dirigida possui os nós P, Q, R, S e T, e as seguintes ligações: P–Q, P–R, Q–S e R–S. T é um nó isolado.

Escreve o dicionário de listas de adjacência. Indica se S e T são alcançáveis a partir de P e qual é a distância mínima entre P e S.

<details>
<summary>Ver resolução</summary>

```python
rede_ex = {
    "P": ["Q", "R"],
    "Q": ["P", "S"],
    "R": ["P", "S"],
    "S": ["Q", "R"],
    "T": [],
}

assert bfs(rede_ex, "P", "S") == 2
assert bfs(rede_ex, "P", "T") is None
```

S é alcançável e T não é. A distância mínima é 2, podendo ser utilizado o caminho P → Q → S ou P → R → S.

</details>

### Exercício 2 — Trace de BFS

Considera o seguinte grafo dirigido:

```python
rede_ex_bfs = {
    "s": ["a", "b"],
    "a": ["c"],
    "b": ["c", "d"],
    "c": ["t"],
    "d": ["t"],
    "t": [],
}
```

Executa BFS de `s` para `t`, indicando a fila após cada passo, os predecessores e o caminho mínimo. Utiliza a ordem dos vizinhos apresentada no dicionário.

<details>
<summary>Ver resolução</summary>

| Retirado | Fila resultante | Novos predecessores          |
| -------- | --------------- | ---------------------------- |
| —        | `[s]`           | `prev[s] = None`             |
| s        | `[a, b]`        | `prev[a] = s`, `prev[b] = s` |
| a        | `[b, c]`        | `prev[c] = a`                |
| b        | `[c, d]`        | `prev[d] = b`                |
| c        | `[d, t]`        | `prev[t] = c`                |
| d        | `[t]`           | Nenhum                       |
| t        | `[]`            | Destino encontrado           |

O caminho é `s → a → c → t`, com custo 3 arestas.

```python
assert bfs_path(rede_ex_bfs, "s", "t") == ["s", "a", "c", "t"]
assert bfs(rede_ex_bfs, "s", "t") == 3
```

</details>

### Exercício 3 — Trace de DFS

Utiliza o grafo do exercício anterior, mas executa DFS com uma pilha. Insere os vizinhos pela ordem inversa da lista e marca-os ao serem descobertos.

- Indica a ordem em que os nós são retirados.
- Qual é o estado da pilha depois de processar `a`?
- Qual é o resultado devolvido?

<details>
<summary>Ver resolução</summary>

| Retirado | Pilha resultante |
| -------- | ---------------- |
| —        | `[s]`            |
| s        | `[b, a]`         |
| a        | `[b, c]`         |
| c        | `[b, t]`         |
| t        | `[b]`            |

Ordem: `s, a, c, t`. Após processar a, a pilha é `[b, c]`, sendo c o elemento no topo. A função devolve `True`.

```python
assert dfs(rede_ex_bfs, "s", "t") is True
```

</details>

### Exercício 4 — Dijkstra

Considera o grafo pesado:

```python
g_ex = {
    "P": [("Q", 8), ("R", 3)],
    "Q": [("S", 2)],
    "R": [("Q", 2), ("S", 9)],
    "S": [("T", 4)],
    "T": [],
    "U": [],
}
```

Executa Dijkstra a partir de P. Indica a ordem de fixação dos nós, os custos mínimos e o caminho de P até T.

<details>
<summary>Ver resolução</summary>

| Nó fixado | P | Q | R | S | T | U |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Inicial | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| P | 0 | 8 | 3 | ∞ | ∞ | ∞ |
| R | 0 | 5 | 3 | 12 | ∞ | ∞ |
| Q | 0 | 5 | 3 | 7 | ∞ | ∞ |
| S | 0 | 5 | 3 | 7 | 11 | ∞ |
| T | 0 | 5 | 3 | 7 | 11 | ∞ |

Ordem de fixação: P, R, Q, S, T.

Caminho mínimo: P → R → Q → S → T, de custo 3 + 2 + 2 + 4 = 11.

U permanece inalcançável.

```python
assert dijkstra_path(g_ex, "P", "T") == (11, ["P", "R", "Q", "S", "T"])
assert dijkstra_path(g_ex, "P", "U") is None
```

</details>

### Exercício 5 — Pesquisa linear e índices

Considera a lista `[10, 6, 7, 6, 11]`. Quantas comparações são necessárias para procurar 6, 11 e 12? Que resultado devolve a função em cada caso?

<details>
<summary>Ver resolução</summary>

| Alvo | Comparações de igualdade | Resultado |
| ---: | -----------------------: | --------- |
|    6 |                        2 | 1         |
|   11 |                        5 | 4         |
|   12 |                        5 | `None`    |

Embora 6 apareça duas vezes, a pesquisa termina na primeira ocorrência.

</details>

### Exercício 6 — Pesquisa binária com sucesso e sem sucesso

Considera a sequência ordenada `[4, 7, 11, 16, 23, 31, 45]`.

Faz o trace da pesquisa de 23 e, depois, da pesquisa de 22.

<details>
<summary>Ver resolução</summary>

**Procurar 23:**

|  lo |  hi | mid | Valor | Ação       |
| --: | --: | --: | ----: | ---------- |
|   0 |   6 |   3 |    16 | lo = 4     |
|   4 |   6 |   5 |    31 | hi = 4     |
|   4 |   4 |   4 |    23 | Devolver 4 |

**Procurar 22:**

|  lo |  hi | mid | Valor | Ação   |
| --: | --: | --: | ----: | ------ |
|   0 |   6 |   3 |    16 | lo = 4 |
|   4 |   6 |   5 |    31 | hi = 4 |
|   4 |   4 |   4 |    23 | hi = 3 |

Neste caso, `lo > hi`, logo devolvemos `None`.

```python
seq = [4, 7, 11, 16, 23, 31, 45]
assert binary_search(seq, 23) == 4
assert binary_search(seq, 22) is None
```

</details>

### Exercício 7 — Corrigir o intervalo

Um colega utilizou `lo = mid` sempre que `values[mid] < target` numa pesquisa binária com limites inclusivos. O que está errado? Dá um exemplo.

<details>
<summary>Ver resolução</summary>

Considera `[4, 8]` e procura 10. Inicialmente, `lo = 0`, `hi = 1`, `mid = 0` e `values[mid] = 4`.

Se atualizarmos `lo = mid`, lo continua a ter o valor 0. O intervalo não diminui, provocando um ciclo infinito.

A atualização correta é `lo = mid + 1`, porque a posição mid já foi comparada.

</details>

### Exercício 8 — Inserção numa lista

Insere 5 na posição 1 da lista `[2, 9, 13]` sem usar `insert()`. Indica os deslocamentos efetuados.

<details>
<summary>Ver resolução</summary>

```text
[2, 9, 13]      original
[2, 9, 13, 5]   aumentar a lista
[2, 9, 13, 13]  deslocar 13
[2, 9, 9, 13]   deslocar 9
[2, 5, 9, 13]   colocar 5
```

```python
lista_ex = [2, 9, 13]
insert_at(lista_ex, 1, 5)
assert lista_ex == [2, 5, 9, 13]
```

</details>

### Exercício 9 — Trace do Insertion Sort

Ordena a lista `[8, 4, 6, 1]` pelo algoritmo de inserção. Indica o prefixo ordenado, os elementos deslocados e o estado da lista depois de cada iteração.

<details>
<summary>Ver resolução</summary>

|   i | Prefixo inicial | Valor | Deslocamentos | Estado final   |
| --: | --------------- | ----: | ------------- | -------------- |
|   1 | `[8]`           |     4 | 8             | `[4, 8, 6, 1]` |
|   2 | `[4, 8]`        |     6 | 8             | `[4, 6, 8, 1]` |
|   3 | `[4, 6, 8]`     |     1 | 8, 6, 4       | `[1, 4, 6, 8]` |

Foram feitos cinco deslocamentos. No final, toda a lista está ordenada.

</details>

### Exercício 10 — Estabilidade e key

Ordena os seguintes projetos por classificação crescente, preservando a ordem dos projetos com classificações iguais:

```python
projetos = [("Atlas", 18), ("Lua", 15), ("Mar", 18), ("Sol", 15)]
```

Utiliza `sorted()` com o argumento `key`.

<details>
<summary>Ver resolução</summary>

```python
resultado = sorted(projetos, key=lambda p: p[1])
assert resultado == [("Lua", 15), ("Sol", 15), ("Atlas", 18), ("Mar", 18)]
```

A estabilidade garante que Lua permanece antes de Sol, e Atlas permanece antes de Mar. A lista original não é modificada.

</details>

### Exercício 11 — Verdadeiro ou falso

1. O BFS encontra sempre o caminho de menor custo num grafo pesado.
2. Uma pilha utiliza a regra LIFO.
3. Em Dijkstra, podemos fixar um nó assim que o descobrimos.
4. A pesquisa binária exige que a sequência esteja ordenada.
5. O Insertion Sort apresentado é estável.
6. `list.sort()` devolve uma nova lista ordenada.
7. Um caminho sem pesos com quatro nós consecutivos tem três arestas.

<details>
<summary>Ver resolução</summary>

1. **Falso** — o BFS minimiza o número de arestas, não a soma de pesos diferentes.
2. **Verdadeiro.**
3. **Falso** — a distância provisória pode melhorar até o nó ser fixado como o próximo de menor distância.
4. **Verdadeiro.**
5. **Verdadeiro** — apenas os elementos estritamente maiores são deslocados.
6. **Falso** — modifica a própria lista e devolve `None`.
7. **Verdadeiro.**

</details>
