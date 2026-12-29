---
title: Strings e Ficheiros
description: >-
  Strings.
  Slicing de sequências.
  Métodos de strings.
  Processamento de texto.
  Validação de e-mail.
  Palíndromos.
  Pesquisa e substituição.
  Expressões regulares.
  Unicode e UTF-8.
  Leitura e escrita de ficheiros.
  Agenda de contactos persistente.
  Aplicação completa.
  Exercícios de revisão.
path: /fp/strings-e-ficheiros
type: content
---

# Strings e Ficheiros

```toc

```

## Strings

Uma **string** é uma sequência de caracteres representada pelo tipo str. Podemos utilizá-la para guardar nomes, mensagens, códigos, palavras ou o conteúdo de ficheiros de texto.

```python
texto = "Python"
outro = 'Fundamentos'
vazio = ""

assert len(texto) == 6
assert texto[0] == "P"
assert texto[-1] == "n"
assert "thon" in texto
```

Cada posição da string contém um carácter (uma string de comprimento unitário). Os índices começam em 0 e os índices negativos contam a partir do fim.

### Operações básicas

| Operação     | Exemplo                | Resultado   |
| ------------ | ---------------------- | ----------- |
| Concatenação | `"Bom" + " dia"`       | `"Bom dia"` |
| Repetição    | `"ha" * 3`             | `"hahaha"`  |
| Comprimento  | `len("programa")`      | 8           |
| Pertença     | `"gram" in "programa"` | True        |
| Igualdade    | `"FP" == "fp"`         | False       |
| Comparação   | `"ave" < "bola"`       | True        |

A comparação entre strings é lexicográfica: os caracteres são comparados da esquerda para a direita segundo os seus valores Unicode. Se uma string for prefixo de outra, a mais curta vem primeiro. Não corresponde necessariamente à ordenação alfabética de um idioma.

### Imutabilidade

As strings são imutáveis. Não é possível executar uma afetação como `texto[0] = "J"`, pois produz um TypeError.

Podemos, no entanto, construir outra string com o resultado pretendido.

```python
original = "pato"
novo = "g" + original[1:]

assert original == "pato"
assert novo == "gato"
```

Os métodos de transformação, como upper, lower e replace, também devolvem valores sem modificar a string original.

## Slicing de sequências

O **slicing** permite obter uma subsequência de uma string, lista ou tuplo.

A sintaxe é:

```text
sequencia[inicio:fim:passo]
```

- inicio: índice de onde começamos, incluído;
- fim: índice onde paramos, excluído;
- passo: distância entre posições consecutivas (1 por omissão).

Consideremos a string "caderno":

| Índice          | 0   | 1   | 2   | 3   | 4   | 5   | 6   |
| --------------- | --- | --- | --- | --- | --- | --- | --- |
| Carácter        | c   | a   | d   | e   | r   | n   | o   |
| Índice negativo | -7  | -6  | -5  | -4  | -3  | -2  | -1  |

```python
s = "caderno"

assert s[0:3] == "cad"
assert s[2:6] == "dern"
assert s[:4] == "cade"
assert s[3:] == "erno"
assert s[-3:] == "rno"
assert s[:-1] == "cadern"
assert s[::2] == "cdro"
assert s[::-1] == "onredac"
```

Quando omitimos o início ou o fim, Python utiliza os limites adequados à direção do passo.

### Passo negativo

Um passo negativo percorre os elementos em sentido inverso. O fim continua excluído.

```python
s = "caderno"

assert s[5:1:-1] == "nred"
assert s[-1:-5:-1] == "onre"
assert s[1:5:-1] == ""
```

Na última expressão, não conseguimos avançar a partir do índice 1 em direção ao índice 5 com um passo negativo.

O passo zero provoca ValueError. Os limites de um slice são ajustados ao comprimento da sequência, ao contrário da indexação direta, que pode provocar IndexError.

### Slicing de listas e tuplos

```python
valores = [5, 10, 15, 20, 25]

assert valores[1:4] == [10, 15, 20]
assert valores[::-1] == [25, 20, 15, 10, 5]
assert (2, 4, 6, 8)[::2] == (2, 6)
```

O resultado preserva o tipo da sequência. Um slice de uma lista cria uma nova lista exterior, mas os objetos internos podem continuar partilhados (cópia rasa).

## Métodos de strings

### Transformar texto

| Método             | Significado                                                          |
| ------------------ | -------------------------------------------------------------------- |
| s.upper()          | Converter para maiúsculas.                                           |
| s.lower()          | Converter para minúsculas.                                           |
| s.casefold()       | Normalizar a capitalização de forma mais abrangente.                 |
| s.strip()          | Remover caracteres de espaço em branco nas extremidades.             |
| s.lstrip()         | Remover espaços apenas do início.                                    |
| s.rstrip()         | Remover espaços apenas do fim.                                       |
| s.replace(a, b)    | Substituir todas as ocorrências literais não sobrepostas de a por b. |
| s.replace(a, b, n) | Substituir até n ocorrências.                                        |

```python
s = "  Olá, Python!  "

assert s.strip() == "Olá, Python!"
assert s.lower() == "  olá, python!  "
assert s.replace("Python", "mundo") == "  Olá, mundo!  "
assert s == "  Olá, Python!  "
```

O método strip também aceita um conjunto de caracteres a remover das extremidades. Não remove uma substring exata nem caracteres no interior do texto.

```python
assert "...olá!!".strip(".!") == "olá"
assert "a,b,c".strip(",") == "a,b,c"
```

### Procurar e contar

| Método          | Significado                                                       |
| --------------- | ----------------------------------------------------------------- |
| s.find(x)       | Índice da primeira ocorrência de x, ou -1.                        |
| s.index(x)      | Índice da primeira ocorrência de x, ou ValueError se não existir. |
| s.count(x)      | Número de ocorrências não sobrepostas.                            |
| s.startswith(x) | Verificar se s começa por x.                                      |
| s.endswith(x)   | Verificar se s termina em x.                                      |
| x in s          | Verificar se x está contido em s.                                 |

```python
texto = "banana"

assert texto.find("na") == 2
assert texto.find("z") == -1
assert texto.count("na") == 2
assert texto.startswith("ba")
assert texto.endswith("na")
```

Atenção: find pode devolver 0 (correspondência no início) ou -1 (ausência). Em vez de escrever if texto.find(...), devemos comparar explicitamente com -1.

### Dividir e juntar

O método split devolve uma lista de strings.

- split() separa por grupos de caracteres de espaço em branco (espaços, mudanças de linha, tabulações, etc.) e ignora grupos nas extremidades.
- split(sep) separa nos locais em que aparece exatamente o separador, podendo produzir strings vazias.

```python
assert "  Ana   Silva  ".split() == ["Ana", "Silva"]
assert "A;B;;C".split(";") == ["A", "B", "", "C"]
assert "A;B;C".split(";", 1) == ["A", "B;C"]
```

O método join é chamado sobre o separador e junta uma coleção de strings.

```python
palavras = ["Fundamentos", "da", "Programação"]

assert " ".join(palavras) == "Fundamentos da Programação"
assert "-".join(["a", "b", "c"]) == "a-b-c"
assert "".join(["1", "2", "3"]) == "123"
```

Todos os elementos têm de ser strings. Para juntar números, devemos primeiro convertê-los para texto.

### partition()

O método partition divide uma string na primeira ocorrência de um separador, devolvendo um tuplo com três componentes.

```python
chave, separador, valor = "nome=Marta".partition("=")

assert chave == "nome"
assert separador == "="
assert valor == "Marta"
assert "nome".partition("=") == ("nome", "", "")
```

Se o separador não existir, as duas últimas componentes são strings vazias.

### Predicados de caracteres

| Método        | Condição                                                       |
| ------------- | -------------------------------------------------------------- |
| s.isalpha()   | Só letras e pelo menos um carácter.                            |
| s.isdigit()   | Só dígitos Unicode e pelo menos um carácter.                   |
| s.isdecimal() | Só caracteres decimais.                                        |
| s.isnumeric() | Só caracteres numéricos Unicode (categoria mais abrangente).   |
| s.isalnum()   | Só caracteres alfanuméricos.                                   |
| s.isspace()   | Só caracteres de espaço em branco.                             |
| s.isupper()   | Letras com capitalização todas em maiúsculas e pelo menos uma. |
| s.islower()   | Letras com capitalização todas em minúsculas e pelo menos uma. |

```python
assert "abc".isalpha()
assert "2027".isdigit()
assert "FP2027".isalnum()
assert not "FP2027".isdigit()
assert " \t".isspace()
assert not "".isalpha()
assert "FP123".isupper()
```

Estes métodos consideram Unicode: isdigit não se limita necessariamente a 0–9. Se o contrato exigir apenas dígitos ASCII, devemos restringir explicitamente os caracteres.

---

## Processamento de texto

Um problema de processamento de texto pode frequentemente ser dividido em etapas:

1. Normalizar aquilo que deve ser considerado equivalente.
2. Separar o texto em unidades (palavras, linhas, campos).
3. Limpar ou preservar a pontuação conforme o contrato.
4. Transformar, filtrar ou acumular os dados.
5. Construir o resultado.

### Normalizar espaços

Pretendemos remover espaços exteriores e substituir qualquer grupo de espaços em branco interiores por um único espaço.

```python
def normaliza_espacos(texto: str) -> str:
    return " ".join(texto.split())

assert normaliza_espacos("  Maria    Sousa ") == "Maria Sousa"
assert normaliza_espacos("A\tB\nC") == "A B C"
assert normaliza_espacos("   ") == ""
```

Ao contrário de replace(" ", " "), esta combinação trata grupos com qualquer quantidade de espaços.

### Contagem de palavras

Queremos contar a frequência de cada palavra, ignorando diferenças entre maiúsculas e minúsculas e removendo pontuação simples das extremidades de cada palavra.

```python
def contar_palavras(texto: str) -> dict[str, int]:
    frequencias: dict[str, int] = {}

    for palavra in texto.lower().split():
        palavra = palavra.strip(".,!?;:")
        if palavra:
            frequencias[palavra] = frequencias.get(palavra, 0) + 1

    return frequencias

texto = "Python é útil. Python é simples!"
freq = contar_palavras(texto)

assert freq == {"python": 2, "é": 2, "útil": 1, "simples": 1}
assert contar_palavras(" !!! ") == {}
```

Esta implementação limpa a pontuação das extremidades, mas não separa palavras unidas por pontuação interna, como "um,dois". O contrato determina se precisamos de um processamento mais avançado.

Podemos consultar a palavra mais frequente e ordenar as palavras pelas suas frequências.

```python
if freq:
    mais_frequente = max(freq, key=lambda palavra: freq[palavra])
    primeiras = sorted(freq, key=lambda palavra: freq[palavra],
                       reverse=True)[:3]

assert mais_frequente == "python"
assert primeiras == ["python", "é", "útil"]
```

Como "python" e "é" têm a mesma frequência, a ordenação estável mantém a ordem relativa de inserção. Não devemos chamar max sobre um dicionário vazio sem tratar esse caso.

### Counter

A biblioteca standard disponibiliza Counter, uma estrutura especialmente concebida para representar frequências.

```python
from collections import Counter

def contar_com_counter(texto: str) -> Counter:
    palavras = []
    for palavra in texto.lower().split():
        limpa = palavra.strip(".,!?;:")
        if limpa:
            palavras.append(limpa)
    return Counter(palavras)

c = contar_com_counter("Python é útil. Python é simples!")
assert c["python"] == 2
assert c["inexistente"] == 0
assert c.most_common(2) == [("python", 2), ("é", 2)]

c.update(["python", "simples"])
assert c["python"] == 3
```

Counter não substitui a necessidade de definir as regras de normalização. Apenas facilita a contagem.

### Construção eficiente de strings

É possível construir uma string aos poucos utilizando +=.

```python
def construir_texto_v1(n: int) -> str:
    resultado = ""
    for i in range(n):
        resultado += str(i)
    return resultado

assert construir_texto_v1(5) == "01234"
```

Como as strings são imutáveis, concatenações repetidas podem copiar o prefixo muitas vezes. Para muitos fragmentos de tamanho semelhante, o custo pode crescer quadraticamente. Algumas implementações de Python possuem otimizações para casos particulares, mas não convém depender delas.

Uma alternativa mais previsível é guardar os fragmentos numa lista e juntá-los no final.

```python
def construir_texto_v2(n: int) -> str:
    partes = []
    for i in range(n):
        partes.append(str(i))
    return "".join(partes)

assert construir_texto_v2(5) == "01234"
assert construir_texto_v1(0) == construir_texto_v2(0) == ""
```

Join evita voltar a copiar a string acumulada em cada iteração. É uma boa escolha para construir texto a partir de muitos fragmentos.

---

## Validação de e-mail

Pretendemos implementar uma versão simplificada de uma validação de e-mail.

O formato definido neste exercício é:

```text
parte1@parte2
```

Cada uma das partes:

- deve ser não vazia;
- só pode conter letras, dígitos ou pontos;
- não pode começar por um dígito.

Estas são regras didáticas, não todas as regras reais dos endereços de e-mail.

### Validar uma parte

```python
def parte_valida(s: str) -> bool:
    if not s or s[0].isdigit():
        return False

    for c in s:
        if not (c.isalpha() or c.isdigit() or c == "."):
            return False

    return True

assert parte_valida("marta.silva")
assert parte_valida("exemplo.pt")
assert not parte_valida("2marta")
assert not parte_valida("")
```

A condição not s é testada primeiro, para evitar aceder à posição 0 de uma string vazia.

### Separar as duas partes

```python
def email_valido(endereco: str) -> bool:
    pos = endereco.find("@")

    if pos == -1:
        return False

    antes = endereco[:pos]
    depois = endereco[pos + 1:]

    return parte_valida(antes) and parte_valida(depois)

assert email_valido("marta.silva@exemplo.pt")
assert not email_valido("2marta@exemplo.pt")
assert not email_valido("martaexemplo.pt")
assert not email_valido("marta@@exemplo.pt")
assert not email_valido("@exemplo.pt")
assert not email_valido("marta@")
```

Um segundo @ é rejeitado pela função parte_valida. Nesta definição, não exigimos que o domínio tenha um ponto, pois essa restrição não faz parte do contrato simplificado.

| Entrada                | Resultado | Motivo                              |
| ---------------------- | --------- | ----------------------------------- |
| marta.silva@exemplo.pt | True      | As duas partes respeitam o formato. |
| 2marta@exemplo.pt      | False     | Primeira parte começa por dígito.   |
| marta@2exemplo.pt      | False     | Segunda parte começa por dígito.    |
| marta@@exemplo.pt      | False     | Carácter @ adicional.               |
| marta@                 | False     | Segunda parte vazia.                |

---

## Palíndromos

Um **palíndromo** é uma sequência que pode ser lida de igual modo da esquerda para a direita e da direita para a esquerda, como "radar" ou "reviver".

### Dois índices

Podemos comparar os caracteres simétricos usando dois índices, um no início e outro no fim.

```python
def palavra_palindroma(palavra: str) -> bool:
    esquerda = 0
    direita = len(palavra) - 1

    while esquerda < direita:
        if palavra[esquerda] != palavra[direita]:
            return False

        esquerda += 1
        direita -= 1

    return True

assert palavra_palindroma("radar")
assert palavra_palindroma("reviver")
assert not palavra_palindroma("python")
assert palavra_palindroma("")
assert palavra_palindroma("a")
```

Se encontrarmos uma diferença, devolvemos False imediatamente. Se os índices se encontrarem ou cruzarem sem diferenças, devolvemos True.

**Trace de palavra_palindroma("arara")**

| esquerda | direita | Caracteres | Iguais?        |
| -------: | ------: | ---------- | -------------- |
|        0 |       4 | a, a       | Sim            |
|        1 |       3 | r, r       | Sim            |
|        2 |       2 | —          | Condição falsa |

O carácter central não precisa de ser comparado porque é igual a si próprio.

### Solução com slicing

```python
def palindromo_slicing(palavra: str) -> bool:
    return palavra == palavra[::-1]

assert palindromo_slicing("arara")
assert not palindromo_slicing("caderno")
```

A solução com slicing constrói uma string invertida; a solução com dois índices compara diretamente os caracteres e utiliza espaço auxiliar constante.

### Frase palíndroma

Para frases, vamos ignorar espaços, hífens e diferenças entre maiúsculas e minúsculas.

```python
def frase_palindroma(frase: str) -> bool:
    limpa = frase.replace(" ", "").replace("-", "").lower()
    return palavra_palindroma(limpa)

assert frase_palindroma("A bola da loba")
assert frase_palindroma("Ovo")
assert not frase_palindroma("Boa tarde")
```

A normalização depende do contrato. Nesta versão apenas removemos espaços literais e hífens. Se quiséssemos ignorar também toda a pontuação e outros espaços em branco, teríamos de adaptar a transformação.

---

## Pesquisa e substituição

O método replace distingue maiúsculas de minúsculas.

```python
assert "Sol SOL sol".replace("sol", "lua") == "Sol SOL lua"
assert "sol sol sol".replace("sol", "lua", 1) == "lua sol sol"
```

### Substituição insensível à capitalização

Queremos substituir as ocorrências de uma palavra sem distinguir maiúsculas de minúsculas, preservando a capitalização do restante texto.

Podemos percorrer a string com um índice pos, comparando o fragmento atual com o texto a procurar normalizado.

```python
def replacecase(texto: str, procura: str, novo: str,
                primeira: bool = False) -> str:
    if procura == "":
        raise ValueError("A pesquisa não pode ser vazia")

    partes = []
    pos = 0
    tamanho = len(procura)
    alvo = procura.casefold()

    while pos <= len(texto) - tamanho:
        fragmento = texto[pos:pos + tamanho]
        if fragmento.casefold() == alvo:
            partes.append(novo)
            pos += tamanho
            if primeira:
                break
        else:
            partes.append(texto[pos])
            pos += 1

    partes.append(texto[pos:])
    return "".join(partes)

assert replacecase("O Mar e o MAR.", "mar", "rio") == "O rio e o rio."
assert replacecase("O Mar e o MAR.", "mar", "rio", True) == "O rio e o MAR."
assert replacecase("Sol", "lua", "vento") == "Sol"
```

Nesta implementação, a pesquisa exige fragmentos com o mesmo comprimento (em caracteres Unicode) da palavra procurada. É adequada aos exemplos simples da aula; algumas equivalências Unicode podem alterar o comprimento durante casefold, como ß e ss, e exigiriam uma política diferente.

O contrato dos slides apresenta uma pequena inconsistência: menciona a substituição da primeira ocorrência, mas o código percorre e substitui todas. Nesta versão, o parâmetro primeira permite escolher explicitamente os dois comportamentos.

Quando encontramos uma correspondência, saltamos o número de caracteres já substituídos. Caso contrário, copiamos um carácter e avançamos uma posição.

A pesquisa vazia é rejeitada para evitar que o ciclo fique preso sem avançar.

### Substituição de palavras completas

Uma pesquisa literal pode encontrar uma palavra dentro de outra, por exemplo, "mar" em "marte".

Se pretendermos distinguir palavras completas, podemos recorrer a expressões regulares.

---

## Expressões regulares

Uma **expressão regular** (regex) descreve um padrão de caracteres. É especialmente útil para reconhecer textos com uma estrutura fixa, extrair campos ou substituir ocorrências de um determinado padrão.

Em Python, utilizamos o módulo re.

### Padrões básicos

| Padrão | Significado                                                    |
| ------ | -------------------------------------------------------------- |
| .      | Qualquer carácter, exceto mudança de linha por defeito.        |
| \d     | Um dígito decimal Unicode.                                     |
| \w     | Carácter alfanumérico Unicode ou underscore.                   |
| \s     | Um carácter de espaço em branco.                               |
| [A-Z]  | Uma letra maiúscula ASCII de A a Z.                            |
| [0-9]  | Um dígito ASCII.                                               |
| +      | Uma ou mais repetições.                                        |
| *      | Zero ou mais repetições.                                       |
| ?      | Zero ou uma repetição.                                         |
| {n}    | Exatamente n repetições.                                       |
| {m,n}  | Entre m e n repetições.                                        |
| ^      | Início da string, por defeito.                                 |
| $      | Fim da string ou antes da mudança de linha final, por defeito. |
| \b     | Fronteira de palavra.                                          |
| (...)  | Grupo de captura.                                              |
| \.     | Ponto literal.                                                 |

É habitual escrever padrões como raw strings, por exemplo, r"\d+", para não ter de escapar as barras invertidas para o interpretador Python.

### Operações do módulo re

| Operação                    | Significado                                              |
| --------------------------- | -------------------------------------------------------- |
| re.match(padrao, texto)     | Procurar uma correspondência no início.                  |
| re.search(padrao, texto)    | Procurar a primeira correspondência em qualquer posição. |
| re.fullmatch(padrao, texto) | Verificar se toda a string corresponde ao padrão.        |
| re.findall(padrao, texto)   | Obter todas as correspondências não sobrepostas.         |
| re.sub(padrao, novo, texto) | Substituir correspondências.                             |
| re.compile(padrao)          | Compilar e reutilizar um padrão.                         |

```python
import re

assert re.match(r"\d+", "abc123") is None
assert re.search(r"\d+", "abc123").group() == "123"
assert re.fullmatch(r"\d+", "123abc") is None
assert re.findall(r"\d+", "A12 B7 C300") == ["12", "7", "300"]
assert re.sub(r"\d+", "N", "A12 B7") == "AN BN"
```

match, search e fullmatch devolvem um objeto Match quando encontram uma correspondência, ou None caso contrário.

### Exemplo: extrair códigos

Pretendemos encontrar códigos constituídos por duas letras maiúsculas ASCII, um hífen e três algarismos ASCII, sem que estejam encaixados noutras palavras.

```python
texto = "Códigos: XY-204, abc, PT-057 e ab-999."
codigos = re.findall(r"\b[A-Z]{2}-[0-9]{3}\b", texto)

assert codigos == ["XY-204", "PT-057"]
assert re.findall(r"\b[A-Z]{2}-[0-9]{3}\b", "X-204") == []
```

Os limites de palavra tornam explícita a regra de não capturar os códigos dentro de palavras maiores.

### Substituir uma palavra completa

```python
texto = "mar marte MAR"

resultado = re.sub(r"\bmar\b", "rio", texto, flags=re.IGNORECASE)
assert resultado == "rio marte rio"
```

O padrão \b representa uma fronteira de palavra, impedindo a correspondência dentro de "marte". A flag IGNORECASE torna a pesquisa insensível à capitalização.

Quando queremos procurar texto fornecido pelo utilizador como texto literal (não como padrão), usamos re.escape.

```python
procura = "a.b"
texto = "A.B aXb"

resultado = re.sub(re.escape(procura), "X", texto, flags=re.IGNORECASE)
assert resultado == "X aXb"
```

### Grupos de captura

Os parênteses permitem extrair partes específicas de uma correspondência.

```python
m = re.search(r"(\w+): (\d+)", "Lara: 18")

assert m is not None
assert m.group(0) == "Lara: 18"
assert m.group(1) == "Lara"
assert m.group(2) == "18"
```

Quando findall encontra vários grupos de captura, devolve tuplos com esses grupos.

```python
texto = "Lara: 18, Rui: 15, Inês: 20"
pares = re.findall(r"(\w+): (\d+)", texto)

assert pares == [("Lara", "18"), ("Rui", "15"), ("Inês", "20")]
```

Os números capturados continuam a ser strings. Se precisarmos de valores numéricos, convertemos com int.

### Grupos nomeados

Podemos atribuir nomes a grupos através de (?P<nome>...).

```python
m = re.fullmatch(r"(?P<letras>[A-Z]{2})-(?P<numero>[0-9]{3})", "PT-057")

assert m is not None
assert m.group("letras") == "PT"
assert m.group("numero") == "057"
```

### Compilar padrões

Quando reutilizamos repetidamente o mesmo padrão, podemos compilá-lo.

```python
CODIGO_RE = re.compile(r"[A-Z]{2}-[0-9]{3}")

def codigo_valido(texto: str) -> bool:
    return CODIGO_RE.fullmatch(texto) is not None

assert codigo_valido("PT-057")
assert not codigo_valido("PT-57")
assert not codigo_valido("pt-057")
```

Utilizamos fullmatch porque todo o valor deve corresponder ao formato.

Métodos como split, find e replace são normalmente suficientes para operações literais. Regex é especialmente útil quando existem classes de caracteres, quantidades, grupos de captura ou fronteiras.

---

## Unicode e UTF-8

Uma string em Python 3 representa texto Unicode. Este padrão associa caracteres a valores numéricos, chamados code points.

As funções ord e chr permitem converter entre um carácter e o seu valor numérico.

```python
assert ord("A") == 65
assert chr(65) == "A"
assert ord("á") == 225
assert chr(8364) == "€"
```

### Texto vs bytes

O UTF-8 é uma codificação que representa texto Unicode através de bytes. Alguns caracteres precisam de mais de um byte.

```python
s = "café"
b = s.encode("utf-8")

assert len(s) == 4
assert len(b) == 5
assert b.decode("utf-8") == "café"
```

A função len() de uma string conta code points, não necessariamente os caracteres visuais completos (por exemplo, alguns acentos podem ser representados por combinações de code points). O comprimento em bytes pode ser diferente.

Ao abrir ficheiros de texto, é recomendável indicar encoding="utf-8" para obter resultados consistentes entre ambientes.

### Sequências de escape

| Sequência | Significado              |
| --------- | ------------------------ |
| \n        | Mudança de linha.        |
| \t        | Tabulação.               |
| \\        | Barra invertida literal. |
| \"        | Aspa dupla literal.      |
| \'        | Aspa simples literal.    |

```python
texto = "Primeira linha\nSegunda linha"
assert texto.splitlines() == ["Primeira linha", "Segunda linha"]

assert len("\n") == 1
assert len(r"\n") == 2
```

Uma raw string, como r"\n", conserva a barra invertida e o n como caracteres distintos. Existem algumas regras sintáticas adicionais, por exemplo, uma raw string não pode terminar com um número ímpar de barras invertidas.

### Strings de várias linhas e docstrings

As aspas triplas permitem escrever texto que ocupa várias linhas.

```python
mensagem = """Bem-vindo!
Escolhe uma opção.
"""

assert mensagem.startswith("Bem-vindo!")
```

Quando uma string é colocada como primeira instrução do corpo de uma função, constitui uma **docstring**, que documenta o seu comportamento.

```python
def maior_comprimento(a: str, b: str) -> int:
    """Devolve o maior comprimento entre as duas strings."""
    return max(len(a), len(b))

assert maior_comprimento("FP", "Python") == 6
```

---

## Leitura e escrita de ficheiros

Até aqui, os dados dos nossos programas existiam apenas em memória. Quando o programa termina, normalmente perdemos esse estado.

Um ficheiro permite guardar informação de forma **persistente** para a recuperar numa execução posterior.

Um ficheiro de texto não contém diretamente listas, dicionários ou objetos Python. Contém caracteres que devemos interpretar de acordo com um formato previamente definido.

### Abrir ficheiros

A função open permite abrir ficheiros.

```python
with open("exemplo.txt", "w", encoding="utf-8") as ficheiro:
    ficheiro.write("Olá, mundo!\n")
    ficheiro.write("Segunda linha.\n")
```

| Modo | Efeito                                                 |
| ---- | ------------------------------------------------------ |
| "r"  | Leitura. O ficheiro tem de existir.                    |
| "w"  | Escrita. Cria o ficheiro ou apaga o conteúdo anterior. |
| "a"  | Acrescentar ao fim. Cria o ficheiro se não existir.    |
| "x"  | Criação exclusiva: falha se o ficheiro já existir.     |

Estes modos são de texto por omissão. O modo "b" indica acesso binário, como "rb", e trabalha com bytes em vez de strings.

> Atenção: abrir um ficheiro com "w" elimina imediatamente o seu conteúdo anterior. Utiliza ficheiros de teste quando estás a experimentar.

### with

A construção with garante que o ficheiro é fechado quando saímos do bloco, mesmo se ocorrer uma exceção.

Sem with, teríamos de gerir o fecho manualmente com close(). O primeiro padrão é preferível para evitar ficheiros esquecidos abertos.

### Ler todo o conteúdo

```python
with open("exemplo.txt", "r", encoding="utf-8") as ficheiro:
    texto = ficheiro.read()

assert texto == "Olá, mundo!\nSegunda linha.\n"
```

O método read() lê o conteúdo restante do ficheiro a partir da posição atual e devolve uma string. Por isso, se o utilizarmos novamente sem reposicionar o ficheiro, pode devolver uma string vazia.

### Ler linha a linha

```python
with open("exemplo.txt", "r", encoding="utf-8") as ficheiro:
    for linha in ficheiro:
        print(repr(linha))
# 'Olá, mundo!\n'
# 'Segunda linha.\n'
```

O ciclo percorre o ficheiro sem precisar de guardar todo o texto numa variável. Cada linha contém normalmente a mudança de linha final. A última linha pode não a conter.

O método repr apresenta a representação do texto, tornando visíveis os caracteres como \n.

### Métodos de leitura

| Método                | Resultado                              |
| --------------------- | -------------------------------------- |
| ficheiro.read()       | String com o conteúdo restante.        |
| ficheiro.readline()   | Próxima linha, ou string vazia no fim. |
| ficheiro.readlines()  | Lista com as linhas restantes.         |
| for linha in ficheiro | Percurso linha a linha.                |

### Remover a mudança de linha

```python
linha = "CONTACTO;Marta\n"

limpa = linha.rstrip("\n")
assert limpa == "CONTACTO;Marta"
assert limpa.split(";") == ["CONTACTO", "Marta"]
```

Utilizamos rstrip("\n") quando queremos remover a mudança de linha sem apagar outros espaços relevantes dos campos. A leitura de texto com open utiliza por omissão a conversão de diferentes estilos de mudança de linha para \n.

Em contraste, strip() remove espaço em branco nas duas extremidades e pode alterar dados que contêm espaços significativos.

### Escrever e acrescentar informação

O método write escreve exatamente a string recebida. Não acrescenta automaticamente uma mudança de linha.

```python
with open("lista.txt", "w", encoding="utf-8") as ficheiro:
    ficheiro.write("Marta\n")
    ficheiro.write("Rui\n")

with open("lista.txt", "a", encoding="utf-8") as ficheiro:
    ficheiro.write("Lara\n")

with open("lista.txt", "r", encoding="utf-8") as ficheiro:
    assert ficheiro.read() == "Marta\nRui\nLara\n"
```

Também podemos utilizar writelines para escrever várias strings, mas esse método não acrescenta separadores ou mudanças de linha automaticamente.

### Caminhos de ficheiros com pathlib

O módulo pathlib permite criar caminhos sem concatenar manualmente os separadores de pastas.

```python
from pathlib import Path

pasta = Path("dados")
pasta.mkdir(exist_ok=True)
caminho = pasta / "mensagem.txt"

with caminho.open("w", encoding="utf-8") as ficheiro:
    ficheiro.write("Teste\n")

with caminho.open("r", encoding="utf-8") as ficheiro:
    assert ficheiro.read() == "Teste\n"
```

Os caminhos relativos dependem da pasta de trabalho atual do programa.

### Tratamento de erros

A leitura pode falhar por o ficheiro não existir, por falta de permissões ou por problemas na descodificação do texto.

```python
try:
    with open("ficheiro_inexistente.txt", "r", encoding="utf-8") as ficheiro:
        texto = ficheiro.read()
except FileNotFoundError:
    print("O ficheiro não existe.")
except PermissionError:
    print("Sem permissão para abrir o ficheiro.")
except UnicodeDecodeError:
    print("O ficheiro não é um texto UTF-8 válido.")
```

Um ValueError pode também ser levantado pelo nosso código se o conteúdo não respeitar o formato esperado.

---

## Agenda de contactos persistente

Vamos retomar a agenda do capítulo anterior e acrescentar-lhe duas funcionalidades:

- Guardar o conteúdo da agenda num ficheiro.
- Reconstruir a agenda a partir de um ficheiro guardado.

Para que estas duas operações sejam compatíveis, deve existir um **contrato de formato**.

### Formato de texto

Cada linha contém um registo de um dos seguintes tipos:

```text
CONTACTO;nome
TELEFONE;nome;etiqueta;numero
```

Por exemplo:

```text
CONTACTO;Marta
TELEFONE;Marta;casa;exemplo-01
TELEFONE;Marta;movel;exemplo-02
CONTACTO;Lara
```

Utilizamos números fictícios para demonstrar o formato. Os números são guardados como strings, não necessariamente como inteiros.

O registo CONTACTO representa o contacto mesmo que este não tenha telefones. Neste exemplo, Lara tem um contacto vazio.

**Regras do formato:**

- CONTACTO possui exatamente dois campos.
- TELEFONE possui exatamente quatro campos.
- Cada contacto só é declarado uma vez.
- O contacto deve aparecer antes dos seus telefones.
- Nome, etiqueta e número não podem ser vazios nem conter ponto e vírgula ou mudanças de linha.
- Se houver dois registos TELEFONE com a mesma etiqueta no mesmo contacto, o último substitui o anterior (política de atualização).

### Representação em memória

Organizamos a aplicação em módulos. O primeiro módulo contém os registos e operações da agenda, sem depender de ficheiros ou de comandos.

**Ficheiro agenda.py**

```python
from dataclasses import dataclass

@dataclass
class Contacto:
    nome: str
    telefones: dict[str, str]

Agenda = dict[str, Contacto]

def campo_valido(campo: str) -> bool:
    return (bool(campo) and ";" not in campo
            and "\n" not in campo and "\r" not in campo)

def adiciona_contacto(agenda: Agenda, nome: str) -> None:
    if not campo_valido(nome):
        raise ValueError("Nome inválido")
    if nome not in agenda:
        agenda[nome] = Contacto(nome, {})

def adiciona_telefone(agenda: Agenda, nome: str,
                     etiqueta: str, numero: str) -> None:
    if nome not in agenda:
        raise ValueError("Contacto inexistente")
    if not campo_valido(etiqueta) or not campo_valido(numero):
        raise ValueError("Etiqueta ou número inválido")
    agenda[nome].telefones[etiqueta] = numero

def procura_telefone(agenda: Agenda, nome: str,
                     etiqueta: str) -> str | None:
    contacto = agenda.get(nome)
    if contacto is None:
        return None
    return contacto.telefones.get(etiqueta)

def remove_telefone(agenda: Agenda, nome: str, etiqueta: str) -> bool:
    contacto = agenda.get(nome)
    if contacto is None or etiqueta not in contacto.telefones:
        return False
    del contacto.telefones[etiqueta]
    return True
```

As operações de atualização asseguram a validade dos campos. A agenda deve ser manipulada através destas operações para manter a chave exterior igual ao nome do contacto.

### Interpretar um registo

A interpretação de um registo pode ser feita sem abrir um ficheiro. Isso torna o código mais simples de testar.

**Ficheiro ficheiros.py — iniciar com as importações**

```python
from agenda import (Agenda, Contacto, adiciona_contacto,
                    adiciona_telefone, campo_valido)
from typing import TextIO
```

#### Processar CONTACTO

```python
def aplica_contacto(agenda: Agenda, campos: list[str]) -> None:
    if len(campos) != 2 or not campo_valido(campos[1]):
        raise ValueError("Registo CONTACTO inválido")

    nome = campos[1]
    if nome in agenda:
        raise ValueError("Contacto repetido")

    adiciona_contacto(agenda, nome)
```

Repara no curto-circuito: campos[1] só é consultado se a lista possuir exatamente dois elementos.

#### Processar TELEFONE

```python
def aplica_telefone(agenda: Agenda, campos: list[str]) -> None:
    if len(campos) != 4:
        raise ValueError("Registo TELEFONE inválido")

    _, nome, etiqueta, numero = campos

    if nome not in agenda:
        raise ValueError("Contacto ainda não definido")
    if not campo_valido(etiqueta) or not campo_valido(numero):
        raise ValueError("Etiqueta ou número inválido")

    adiciona_telefone(agenda, nome, etiqueta, numero)
```

O primeiro campo representa o tipo de registo, que já foi identificado pela função que chama esta operação.

#### Escolher a operação

```python
def aplica_linha(agenda: Agenda, linha: str) -> None:
    campos = linha.rstrip("\n").split(";")

    if campos[0] == "CONTACTO":
        aplica_contacto(agenda, campos)
    elif campos[0] == "TELEFONE":
        aplica_telefone(agenda, campos)
    else:
        raise ValueError("Tipo de registo desconhecido")
```

O primeiro campo permite decidir qual a validação e a operação necessárias.

Por exemplo, ao processar "TELEFONE;Marta;casa;exemplo-01", split(";") devolve:

```text
["TELEFONE", "Marta", "casa", "exemplo-01"]
```

As validações são realizadas antes da alteração da agenda.

### Carregar a agenda

Começamos com uma agenda vazia e processamos cada linha do ficheiro.

```python
def carrega_agenda(nome_ficheiro: str) -> Agenda:
    agenda: Agenda = {}

    with open(nome_ficheiro, "r", encoding="utf-8") as ficheiro:
        for numero, linha in enumerate(ficheiro, start=1):
            try:
                aplica_linha(agenda, linha)
            except ValueError as erro:
                raise ValueError(f"Linha {numero}: {erro}") from erro

    return agenda
```

O número da linha permite identificar o registo que não respeitou o formato. A expressão from erro conserva a causa original da exceção.

O ficheiro é fechado automaticamente quando saímos do bloco with, mesmo que uma linha seja inválida.

A função só devolve a agenda depois de todas as linhas serem processadas com sucesso. Uma leitura falhada não devolve uma agenda parcial ao programa cliente.

### Guardar a agenda

Escrevemos primeiro a declaração de cada contacto e depois as suas associações de telefones.

```python
def escreve_contacto(ficheiro: TextIO, contacto: Contacto) -> None:
    ficheiro.write(f"CONTACTO;{contacto.nome}\n")

    for etiqueta, numero in contacto.telefones.items():
        ficheiro.write(
            f"TELEFONE;{contacto.nome};{etiqueta};{numero}\n"
        )

def valida_agenda(agenda: Agenda) -> None:
    for nome, contacto in agenda.items():
        if not campo_valido(nome) or nome != contacto.nome:
            raise ValueError("Contacto inválido")
        for etiqueta, numero in contacto.telefones.items():
            if not campo_valido(etiqueta) or not campo_valido(numero):
                raise ValueError("Telefone inválido")

def guarda_agenda(nome_ficheiro: str, agenda: Agenda) -> None:
    valida_agenda(agenda)

    with open(nome_ficheiro, "w", encoding="utf-8") as ficheiro:
        for contacto in agenda.values():
            escreve_contacto(ficheiro, contacto)
```

Validamos a estrutura antes de abrir o ficheiro em modo "w", evitando apagar o ficheiro anterior por causa de campos inválidos. Esta versão didática não garante uma escrita atómica em caso de falha do sistema durante a escrita.

### Teste de ida e volta (round-trip)

O teste fundamental de persistência é guardar uma agenda e depois verificar que conseguimos reconstruí-la com os mesmos dados.

**Ficheiro test_agenda.py**

```python
from agenda import Agenda, adiciona_contacto, adiciona_telefone
from ficheiros import aplica_linha, carrega_agenda, guarda_agenda
from pathlib import Path
from tempfile import TemporaryDirectory

agenda: Agenda = {}
adiciona_contacto(agenda, "Marta")
adiciona_telefone(agenda, "Marta", "casa", "exemplo-01")
adiciona_contacto(agenda, "Lara")

with TemporaryDirectory() as pasta:
    caminho = str(Path(pasta) / "contactos.txt")
    guarda_agenda(caminho, agenda)
    recuperada = carrega_agenda(caminho)

    assert recuperada == agenda
    assert recuperada is not agenda

    with open(caminho, "r", encoding="utf-8") as ficheiro:
        assert ficheiro.read() == (
            "CONTACTO;Marta\n"
            "TELEFONE;Marta;casa;exemplo-01\n"
            "CONTACTO;Lara\n"
        )

    try:
        aplica_linha(agenda, "TELEFONE;Ausente;casa;exemplo-02\n")
    except ValueError:
        pass
    else:
        raise AssertionError("O formato inválido foi aceite")
```

Os objetos recuperados são diferentes em identidade, mas iguais em conteúdo. Os módulos pathlib e tempfile permitem realizar os testes sem modificar ficheiros pessoais.

---

## Aplicação completa

Podemos acrescentar um programa interativo sobre as funções de agenda e ficheiros.

### Organização do programa

```text
agenda.py          --> estruturas e operações em memória
ficheiros.py       --> serialização e interpretação de ficheiros
programa.py        --> interação e ciclo de comandos
test_agenda.py     --> testes de persistência e formato
```

Para executar a aplicação, os quatro ficheiros devem estar na mesma pasta. No ficheiro ficheiros.py, devem juntar-se, por ordem, as funções apresentadas na secção anterior.

A interface aceita os seguintes comandos:

| Comando                    | Comportamento                       |
| -------------------------- | ----------------------------------- |
| ADD nome                   | Criar contacto.                     |
| PHONE nome etiqueta numero | Adicionar ou atualizar telefone.    |
| GET nome etiqueta          | Consultar telefone.                 |
| REMOVE nome etiqueta       | Remover telefone.                   |
| LIST                       | Listar os contactos.                |
| SAVE ficheiro              | Guardar a agenda atual.             |
| LOAD ficheiro              | Substituir a agenda pela carregada. |
| QUIT                       | Terminar o programa.                |

Para simplificar a interpretação dos comandos, cada argumento introduzido neste programa é uma única palavra sem espaços. O formato dos ficheiros continua a permitir espaços nos campos não vazios.

**Ficheiro programa.py — importações**

```python
from agenda import (Agenda, adiciona_contacto, adiciona_telefone,
                    procura_telefone, remove_telefone)
from ficheiros import carrega_agenda, guarda_agenda
```

### Interpretar comandos

O método split() permite dividir a linha introduzida em comando e argumentos.

```python
linha = "PHONE Marta movel exemplo-02"
partes = linha.split()

comando = partes[0]
args = partes[1:]

assert comando == "PHONE"
assert args == ["Marta", "movel", "exemplo-02"]
```

Antes de aceder a partes[0], devemos verificar se a lista não está vazia, para evitar um IndexError.

### Listar contactos

```python
def lista_contactos(agenda: Agenda) -> None:
    for nome, contacto in agenda.items():
        print(nome)
        for etiqueta, numero in contacto.telefones.items():
            print("  ", etiqueta, numero)
```

Esta função apresenta dados ao utilizador. Não precisa de utilizar o mesmo formato que guarda os dados no ficheiro.

### Executar alterações e consultas

```python
def tenta_alterar(agenda: Agenda, comando: str,
                  args: list[str]) -> bool:
    if comando == "ADD" and len(args) == 1:
        adiciona_contacto(agenda, args[0])
        return True

    if comando == "PHONE" and len(args) == 3:
        nome, etiqueta, numero = args
        adiciona_telefone(agenda, nome, etiqueta, numero)
        return True

    return False

def executa_agenda(agenda: Agenda, comando: str,
                   args: list[str]) -> None:
    if tenta_alterar(agenda, comando, args):
        return

    if comando == "GET" and len(args) == 2:
        print(procura_telefone(agenda, args[0], args[1]))
    elif comando == "REMOVE" and len(args) == 2:
        if not remove_telefone(agenda, args[0], args[1]):
            raise ValueError("Telefone inexistente")
    elif comando == "LIST" and not args:
        lista_contactos(agenda)
    else:
        raise ValueError("Comando ou argumentos inválidos")
```

Os comandos de alteração devolvem True quando foram reconhecidos e executados. O valor False indica que o comando não pertence a esse grupo ou que os argumentos estão incorretos.

### Integrar SAVE e LOAD

```python
def executa(agenda: Agenda, comando: str, args: list[str]) -> Agenda:
    if comando == "SAVE" and len(args) == 1:
        guarda_agenda(args[0], agenda)
    elif comando == "LOAD" and len(args) == 1:
        agenda = carrega_agenda(args[0])
    else:
        executa_agenda(agenda, comando, args)

    return agenda
```

Existe uma diferença importante:

- SAVE guarda a agenda atual, sem substituir a referência.
- LOAD reconstrói outra agenda e devolve-a.

Por isso, o chamador deve escrever agenda = executa(...). Se a leitura falhar e for levantada uma exceção, a afetação não chega a acontecer, preservando a agenda anterior.

### Ciclo de comandos

```python
def ciclo_comandos() -> None:
    agenda: Agenda = {}

    while True:
        try:
            partes = input("> ").split()
        except EOFError:
            return

        if not partes:
            continue

        if partes == ["QUIT"]:
            return

        try:
            agenda = executa(agenda, partes[0], partes[1:])
        except (ValueError, OSError) as erro:
            print("Erro:", erro)

if __name__ == "__main__":
    ciclo_comandos()
```

O continue salta para a próxima iteração. O return termina a chamada e, consequentemente, o ciclo de comandos.

OSError inclui erros de acesso a ficheiros, como FileNotFoundError e PermissionError. Os erros de formato são sinalizados através de ValueError. O programa apresenta a mensagem e continua a aceitar comandos.

### Sessão de exemplo

```text
> ADD Marta
> PHONE Marta casa exemplo-01
> ADD Lara
> GET Marta casa
exemplo-01
> SAVE contactos.txt
> LIST
Marta
   casa exemplo-01
Lara
> QUIT
```

Na execução seguinte, podemos escrever LOAD contactos.txt para recuperar a agenda guardada. QUIT não grava automaticamente as alterações.

### Extensão opcional: linhas vazias e comentários

O contrato original não aceita linhas vazias nem comentários. Podemos estendê-lo para ignorar linhas compostas apenas por espaços ou iniciadas por #.

Para isso, dentro do percurso em carrega_agenda, antes de chamar aplica_linha, acrescentamos:

```text
limpa = linha.strip()
if not limpa or limpa.startswith("#"):
    continue
```

Continuamos a passar a linha original para aplica_linha, para não remover espaços significativos dos campos. Esta alteração implica testes adicionais e uma alteração explícita do formato aceite.

---

## Exercícios de revisão

Tenta resolver cada exercício antes de consultar a solução.

### Exercício 1 — Slicing

Determina os resultados das seguintes expressões para s = "computador".

```python
s = "computador"

s[:4]
s[-3:]
s[1:7:2]
s[::-1]
```

<details>
<summary>Ver resolução</summary>

| Expressão | Resultado    |
| --------- | ------------ |
| s[:4]     | "comp"       |
| s[-3:]    | "dor"        |
| s[1:7:2]  | "opt"        |
| s[::-1]   | "rodatupmoc" |

O limite final de cada slice é excluído.

</details>

### Exercício 2 — Normalizar texto

Define uma função que converte uma string para minúsculas, remove os espaços em branco exteriores e reduz todos os grupos de espaços interiores a um único espaço.

<details>
<summary>Ver resolução</summary>

```python
def normaliza(texto: str) -> str:
    return " ".join(texto.lower().split())

assert normaliza("  Olá    MUNDO  ") == "olá mundo"
assert normaliza("   ") == ""
```

Split já remove os grupos de espaços exteriores. Join reconstrói o texto.

</details>

### Exercício 3 — Contar caracteres

Escreve uma função que devolve um dicionário com a frequência de cada carácter, ignorando espaços em branco e diferenças entre maiúsculas e minúsculas.

<details>
<summary>Ver resolução</summary>

```python
def conta_caracteres(texto: str) -> dict[str, int]:
    resultado: dict[str, int] = {}
    for c in texto.lower():
        if not c.isspace():
            resultado[c] = resultado.get(c, 0) + 1
    return resultado

assert conta_caracteres("Aba A") == {"a": 3, "b": 1}
```

</details>

### Exercício 4 — Palíndromos

Escreve uma função que verifica se uma frase é palíndroma ignorando todos os caracteres que não sejam alfanuméricos e diferenças entre maiúsculas e minúsculas.

<details>
<summary>Ver resolução</summary>

```python
def palindromo_alfanumerico(frase: str) -> bool:
    partes = []
    for c in frase.lower():
        if c.isalnum():
            partes.append(c)

    limpa = "".join(partes)
    return limpa == limpa[::-1]

assert palindromo_alfanumerico("Radar!")
assert palindromo_alfanumerico("A bola da loba.")
assert not palindromo_alfanumerico("Olá, mundo!")
```

A função utiliza alfanuméricos em vez de remover apenas espaços e hífens, porque o seu contrato é diferente da versão apresentada anteriormente.

</details>

### Exercício 5 — Expressões regulares

Extrai todos os códigos compostos por três letras maiúsculas ASCII, um hífen e dois algarismos, sem capturar partes de palavras maiores.

<details>
<summary>Ver resolução</summary>

```python
def extrair_codigos(texto: str) -> list[str]:
    return re.findall(r"\b[A-Z]{3}-[0-9]{2}\b", texto)

assert extrair_codigos("ABC-12, XY-42 e DEF-09.") == ["ABC-12", "DEF-09"]
assert extrair_codigos("abc-12") == []
```

</details>

### Exercício 6 — Ficheiros

Define uma função que recebe o caminho de um ficheiro de texto e devolve o número de linhas não vazias, ignorando linhas que só tenham espaços em branco.

<details>
<summary>Ver resolução</summary>

```python
def conta_linhas(nome_ficheiro: str) -> int:
    contador = 0
    with open(nome_ficheiro, "r", encoding="utf-8") as ficheiro:
        for linha in ficheiro:
            if linha.strip():
                contador += 1
    return contador

with open("linhas_teste.txt", "w", encoding="utf-8") as ficheiro:
    ficheiro.write("A\n\n  \nB\n")

assert conta_linhas("linhas_teste.txt") == 2
```

O método strip permite testar se existe conteúdo além de espaço em branco. O ficheiro é fechado automaticamente.

</details>

### Exercício 7 — Formato da agenda

O ficheiro seguinte respeita o formato definido?

```text
CONTACTO;Marta
TELEFONE;Marta;casa;exemplo-01
TELEFONE;Rui;movel;exemplo-02
CONTACTO;Rui
```

<details>
<summary>Ver resolução</summary>

Não. O registo da linha 3 menciona Rui antes de o contacto ser declarado. A função carrega_agenda deve levantar um ValueError com o número da linha.

Para corrigir o formato, devemos deslocar CONTACTO;Rui para antes do seu registo TELEFONE.

</details>

### Exercício 8 — Preservação de dados

O que acontece se a agenda tiver Marta com um telefone de casa e o utilizador introduzir novamente ADD Marta e depois PHONE Marta movel exemplo-02?

<details>
<summary>Ver resolução</summary>

ADD não substitui um contacto existente. PHONE acrescenta a nova etiqueta ao dicionário de telefones.

A agenda passa a ter os dois números de telefone associados ao mesmo contacto, e não perde o anterior.

</details>
