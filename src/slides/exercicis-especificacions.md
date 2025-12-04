class: center, middle

# Algorísmia i Programació 1

<img src="img/ap1.png" style="height: 10em;">

# Exercicis d'especificacions

<br>

## Jordi Petit

Departament de Ciències de la Computació
<br>Universitat Politècnica de Catalunya

---

class: center, middle

## Exercicis d'especificacions

# Recordatori

---

# Definició d'especificació

Una especificació és un **contracte entre l'usuari i l'implementador** que defineix **què** fa una funció.

- **Usuari**: Ha de proporcionar entrades vàlides

- **Implementador**: Ha de generar sortides correctes (assumint entrades vàlides)

<br/>

L'especificació separa la **interfície** de la **implementació**

- **L'usuari** només necessita saber **què** fa la funció i com cridar-la

- **L'implementador** pot canviar els detalls interns sempre que respecti el contracte

---

# Docstrings en Python

Les especificacions es documenten amb **docstrings**

```python
def mitjana(L: list[float]) -> float:
    """
    Calcula la mitjana aritmètica d'una llista de nombres.
    Precondició: L no és buida.
    """
```

Les funcions `help()` i eines de documentació utilitzen els docstrings

---

# Parts d'una especificació

Parts fonamentals:

- **Precondicions**: Entrades vàlides que la funció espera

- **Postcondicions**: Què retorna i quin efecte té

Informació addicional:

- **Garanties d'eficiència**: Complexitat temporal o espacial

- **Exemples d'ús**: Què passa en casos atípics o límit

---

# Qualitats d'una bona especificació

Una especificació ha de ser:

- **Completa**: Descriu tots els paràmetres i el valor de retorn

- **Inequívoca**: Especifica clarament el resultat per a cada entrada

- **Clara i concisa**: Llenguatge precís sense ambigüitats

- **Abstracta**: No revela detalls d'implementació

<br/>
Per convenció de Python:

- Els paràmetres **NO es modifiquen** a menys que s'indiqui explícitament
- Si una funció modifica un paràmetre, cal documentar-ho clarament

---

# Consells

- Trieu un format i sigueu consistents

- Documenteu _tots_ els paràmetres

- Documenteu el valor retornat

- Cobriu tots els casos possibles: normals, límit i errors

- Descriviu **què** fa, mai **com** ho fa

---

# Errors freqüents

- ❌ No mencionar tots els paràmetres

- ❌ No mencionar el resultat

- ❌ Especificacions incompletes

- ❌ Ambigüitat en casos múltiples

- ❌ Especificacions massa breus o massa llargues

- ❌ Revelar detalls d'implementació

---

class: center, middle

## Exercicis d'especificacions

# Classificació de valors en tres grups

---

# Espec 0

```python
def classificar(L: list[float], a: float, b: float) -> tuple[int, int]:
```

Classifica els elements de L en tres grups segons els valors a i b: menors, entre, i majors.

Per exemple, classificar([3,7,2,1,5], 3, 5) podria retornar (2,4) i deixar L com [2,1,3,5,7].

---

# Espec 1

```python
def classificar(L: list[float], a: float, b: float) -> tuple[int, int]:
```

```text
    Precondició: a <= b.

    La funció permuta els elements de la llista L i
    retorna una tupla (i,j) amb 0 <= i <= j <= len(L) tal que:

        - tots els elements de L[:i] són més petits que a,
        - tots els elements de L[i:j] pertanyen a l'interval [a,b], i
        - tots els elements de L[j:] són més grans que b.

    L'algorisme s'executa en temps lineal respecte a la mida de L.
```

---

# Espec 2

```python
def classificar(L: list[float], a: float, b: float) -> tuple[int, int]:
```

```text
    👋 Hola! Aquesta funció classificar classifica els elements de la llista L en tres trossos.

    Pensa que organitza nombres així:
    - Els nombres petits (menors que a) van a l'esquerra
    - Els nombres mitjans (entre a i b) es queden al mig
    - Els nombres grans (majors que b) van a la dreta

    Li dones una llista i dos nombres límit.
    Ella permuta la llista i et dirà on acaba cada secció.
    El primer nombre que retorna (diguem que 'i') marca on acaba la secció petita.
    El segon nombre 'j' marca on acaba la secció mitjana
    (així que L[i] fins a L[j] són els teus valors del mig).

    Molt ràpid - només una passada! 🏃‍♀️🏃‍♀️🏃‍♀️
```

---

# Espec 3

```python
def classificar(L: list[float], a: float, b: float) -> tuple[int, int]:
```

```text
    Dutch flag partition. Returns (i,j).
    Post: L[:i] < a, L[i:j] ∈ [a,b], L[j:] > b.
    O(n).
```

---

# Espec 4

```python
def classificar(L: list[float], a: float, b: float) -> tuple[int, int]:
```

```text
    Partició de tres vies in-situ utilitzant l'algorisme clàssic.

    - Manté tres punters: lo, mid, hi
    - Scan únic d'esquerra a dreta
    - Intercanvis d'elements per mantenir invariants
    - Cap array auxiliar necessari

    Estat final després de la partició:
    - Regió 1: índexs [0, i-1] → valors < a
    - Regió 2: índexs [i, j] → valors ∈ [a,b]
    - Regió 3: índexs [j+1, n-1] → valors > b

    Retorna els límits (i, j) entre regions.
    Temps: O(n), Espai: O(1)
```

---

class: center, middle

## Exercicis d'especificacions

# Separar un text amb un separador

---

# Espec 0

```python
def separar(text: str, sep: str) -> list[str]:
```

Divideix el text en parts utilitzant el separador.

**Exemple:** `separar("hola-adeu-bon dia", "-")` → `["hola", "adeu", "bon dia"]`.

--

**Preguntes:**

1. Què passa si el text comença o acaba amb el separador?
2. Què passa si hi ha dos separadors consecutius?
3. Què passa si el separador és més llarg que el text?
4. Quina especificació deixa més clars aquests casos límit?

--

**Exemples per provar mentalment:**

- `separar("a-b-c", "-")` → `["a", "b", "c"]`
- `separar("-a-b-", "-")` → ?
- `separar("a--b", "-")` → ?
- `separar("", "-")` → ?
- `separar("abc", "-")` → ?
- `separar("abc", "")` → ?

Quines especificacions et permeten predir correctament tots aquests resultats?

---

# Espec 1

```python
def separar(text: str, sep: str) -> list[str]:
```

```text
    Precondició: sep no és la cadena buida.

    Retorna una llista de subcadenes de text obtingudes separant
    per totes les ocurrències de sep. El separador no apareix en
    cap de les subcadenes resultants.

    Si text no conté cap ocurrència de sep, retorna [text].
    Si text és buit, retorna [""].
```

---

# Espec 2

```python
def separar(text: str, sep: str) -> list[str]:
```

```text
    ✂️ Aquesta funció divideix strings!

    Imagina que tens un text llarg i vols partir-lo en trossets.
    Només cal que diguis on vols tallar (el separador) i la funció
    fa la feina per tu!

    Retorna una llista amb tots els trossets. Súper útil! 🎉
```

---

# Espec 3

```python
def separar(text: str, sep: str) -> list[str]:
```

```text
    Split by delimiter. Returns list of parts.
    Edge cases handled correctly.
```

---

# Espec 4

```python
def separar(text: str, sep: str) -> list[str]:
```

```text
    Implementa l'algorisme de tokenització per separador fix.

    - Itera sobre el text d'esquerra a dreta
    - Cerca ocurrències del patró sep
    - Extreu subcadenes entre delimitadors
    - Construeix llista de tokens resultants

    Complexitat temporal: O(n·m) on n=len(text), m=len(sep)
    Complexitat espacial: O(n) per emmagatzemar resultat
```

---

class: center, middle

## Exercicis d'especificacions

# Invertir un diccionari

---

# Espec 0

```python
def invertir(d: dict[str, int]) -> dict[int, str]:
```

Inverteix les claus i els valors d'un diccionari.

**Exemple:** `invertir({"a":1, "b":2})` → `{1:"a", 2:"b"}`

--

**Preguntes:**

- Què passa amb `invertir({"a":1, "b":1})`? Dos claus amb el mateix valor?
- Què passa amb `invertir({})`?
- Es modifica el diccionari original?
- Quina especificació detecta el problema dels valors duplicats?
- És vàlid tenir valors duplicats o cal una precondició?

--

**Exemples per provar mentalment:**

- `invertir({"a":1, "b":2})` → `{1:"a", 2:"b"}`
- `invertir({"a":1, "b":1})` → `{1:"a"}` o `{1:"b"}` o error?
- `invertir({})` → `{}`
- `invertir({"x":5})` → `{5:"x"}`
- `invertir({"a":1, "b":2, "c":1})` → ?

---

# Espec 1

```python
def invertir(d: dict[str, int]) -> dict[int, str]:
```

```text
    Retorna un nou diccionari on les claus de d esdevenen valors
    i els valors de d esdevenen claus.

    Precondició: tots els valors de d són diferents (no hi ha duplicats).

    El diccionari original d no es modifica.
```

---

# Espec 2

```python
def invertir(d: dict[str, int]) -> dict[int, str]:
```

```text
    🔄 Aquesta funció capgira diccionaris!

    Agafa un diccionari i li dóna la volta: el que eren claus
    ara són valors, i el que eren valors ara són claus.
    Com un mirall! 🪞
```

---

# Espec 3

```python
def invertir(d: dict[str, int]) -> dict[int, str]:
```

```text
    Swaps keys and values. Returns inverted dict.
```

---

# Espec 4

```python
def invertir(d: dict[str, int]) -> dict[int, str]:
```

```text
    Implementa inversió de diccionari clau-valor.

    Algoritme:
    - Crea diccionari buit result
    - Per cada parell (k, v) en d.items():
        - Afegeix parell (v, k) a result
    - Retorna result

    Equivalent a: {v: k for k, v in d.items()}

    Complexitat: O(n) on n = nombre d'elements de d
    Espai: O(n) per al diccionari resultat
```
