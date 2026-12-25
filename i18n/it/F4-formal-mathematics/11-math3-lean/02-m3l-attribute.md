---
title: L'attributo del libro
source: content/F4-formal-mathematics/11-math3-lean/02-m3l-attribute.md
source_hash: "f17b0e79"
translator: agent
reviewed_by: ""
---

Un enunciato del libro e una dichiarazione di math3-lean si incontrano in una sola stringa: l'etichetta dell'enunciato.

## Legami

::: definition def:m3l-tie (Legame del libro) {lean="none: a relation between a text and a Lean project, not a Lean object"}
Un **legame del libro** è una coppia formata da un'etichetta del manuale e una dichiarazione di math3-lean nel namespace `Math3`, tale che la dichiarazione porti l'attributo `@[book "label"]`. Un'etichetta ha la forma `kind:slug`. Il tipo è uno tra `def`, `thm`, `prop`, `lem`, `cor`, `alg` ed `exr`. Lo slug non è vuoto, contiene solo lettere minuscole, cifre e trattini, e non inizia né termina con un trattino.
:::

Un legame afferma che la dichiarazione è la forma Lean dell'enunciato con quella etichetta. Il Markdown non nomina mai la dichiarazione Lean, quindi un cambio di nome in Lean non cambia nulla nel testo. Un'etichetta non cambia dopo una pubblicazione, quindi un legame resta valido mentre la parte in Lean evolve.

Ecco un file nella forma di math3-lean, verificato al pin. Importa due moduli ristretti di Mathlib e il modulo `Math3.Core`, che definisce l'attributo.

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.F4

/-- **Theorem (odd numbers and squares).** For each natural number $n$,
$2n + 1 + n^2 = (n + 1)^2$. -/
@[book "thm:m3l-odd-square"]
theorem odd_add_sq (n : ℕ) : 2 * n + 1 + n ^ 2 = (n + 1) ^ 2 := by
  ring

end Math3.F4
```

L'attributo controlla la forma dell'etichetta quando Lean legge il file. Un'etichetta con un tipo in maiuscolo, oppure con il simbolo `_` nel suo slug, produce un errore sull'etichetta stessa.

```text
error: `Thm:m3l-odd-square` is not a book label: write `kind:slug`, with a kind of def, thm, prop, lem, cor, alg, exr and a slug of lower case letters, digits and hyphens
```

Una dichiarazione fuori dal namespace `Math3` non può portare un'etichetta.

```text
error: only a declaration in the namespace `Math3` can carry `@[book]`
```

L'attributo è un *attributo parametrico*: Lean memorizza una stringa per ogni dichiarazione che lo porta e scrive queste stringhe nel file compilato del modulo. Così le etichette viaggiano con la libreria e un programma che importa la libreria può leggerle tutte. Un dettaglio di Lean determina la disposizione: un attributo che un modulo registra funziona solo nei moduli che lo importano. Per questo l'attributo è in Core e i test sono in una libreria a parte.

## Il file book.json

Il programma `lake exe bookexport` importa le librerie, esamina tutte le dichiarazioni e scrive una voce per ogni dichiarazione legata in `book.json`. Ecco la voce di un teorema della libreria di test, così come sta nel file *golden* della Sezione 11.3.

```json
{
 "name": "Math3Test.double_add",
 "label": "thm:double-add",
 "kind": "theorem",
 "library": "Math3Test",
 "module": "Math3Test.Fixture",
 "file": "Math3Test/Fixture.lean",
 "lines": [27, 32],
 "statement": "Math3Test.double_add (m n : Nat) : Math3Test.double (m + n) = Math3Test.double m + Math3Test.double n",
 "axioms": ["propext", "Quot.sound"],
 "complete": true,
 "status": "proved"
}
```

La voce contiene anche il volume, la docstring e i campi `sorry`, `proves` e `deprecated`. Sono omessi qui, e il file elenca i campi in un ordine diverso. La @fig:m3l-attribute mette la dichiarazione e la sua voce fianco a fianco.

::: figure fig:m3l-attribute {fig=f4-m3l-attribute width=1.0}
Le righe 27-32 di `Math3Test/Fixture.lean` e alcuni campi della loro voce in `book.json`. L'etichetta, il nome, il file, le righe e gli assiomi provengono dalla dichiarazione. Il tipo e lo stato si calcolano da questi dati.
:::

Lo stato deriva dal tipo e dagli assiomi, in questo ordine. Se gli assiomi contengono `sorryAx`, lo stato è `sorry`. Altrimenti, se contengono un assioma oltre i tre standard, è `axiom`. Altrimenti un teorema è `proved`, una definizione il cui tipo termina in `Prop` è `stated`, e qualsiasi altra definizione è `defined`.

Un enunciato può precedere la sua dimostrazione. Allora è un `def` di tipo `Prop` con l'etichetta, e un teorema successivo di quel tipo porta la stessa etichetta. Per questo teorema, il campo `proves` nomina l'enunciato. I test contengono una coppia di questo tipo, `Math3Test.NoLargest` e `Math3Test.noLargest`.

Al pin, `book.json` ha 1398 voci: 821 dimostrate, 305 enunciate e 272 definite, senza `sorry` e senza altri assiomi. Le 305 voci enunciate sono i 47 esercizi e le definizioni di predicati, come `Math3.A1.Orthogonal`, il cui tipo termina in `Prop`.

::: check chk:m3l-attribute
1. Quali tra `exr:2x2-inverse`, `rmk:note` e `def:dot-product-` sono etichette valide?
2. Qual è lo stato di un teorema la cui dimostrazione usa `Classical.choice` e `sorry`?
3. Perché una rinomina di una dichiarazione Lean non cambia il testo del libro?
:::
