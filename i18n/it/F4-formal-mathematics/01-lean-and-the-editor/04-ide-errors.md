---
title: Errori e come leggerli
source: content/F4-formal-mathematics/01-lean-and-the-editor/04-ide-errors.md
source_hash: "ac984219"
translator: agent
reviewed_by: ""
---

Vedrai molti messaggi di errore, e la maggior parte di essi è utile. Un messaggio di errore indica dove Lean si è fermato, cosa si aspettava e cosa ha trovato. Questa sezione illustra le quattro categorie di errore che si incontrano più spesso, e poi la parola che trasforma un errore in un avviso: `sorry`.

## Dove si trovano i messaggi

L'editor evidenzia un problema con una linea ondulata sotto il codice: rossa per un errore, gialla per un avviso, blu per informazioni come la risposta di `#eval`. Metti il cursore sulla riga e l'infoview mostra il messaggio completo sotto l'intestazione «Messages». L'elenco «Problems» di VS Code (Ctrl+Shift+M, oppure Cmd+Shift+M su Mac) raccoglie tutti i messaggi di tutti i file aperti.

Due regole rendono i messaggi molto più facili da leggere.

- Correggi prima il primo errore del file. Quando una definizione contiene un errore, Lean la aggiunge comunque, con un buco al posto della parte difettosa. Un enunciato che la usa può quindi fallire in modo strano. Il primo errore è l'unico di cui puoi essere sicuro che riguardi davvero la sua riga.
- Leggi il messaggio intero, poi leggi l'obiettivo. Molti messaggi terminano con l'obiettivo nel punto del fallimento. Confrontalo con l'obiettivo che ti aspettavi.

## Quattro categorie di errore

La @fig:ide-error-kinds mostra quattro file brevi, ciascuno con un errore, e il messaggio accanto alla riga che lo causa.

::: figure fig:ide-error-kinds {fig=f4-ide-error-kinds width=1.0}
Quattro categorie di errore. La parte difettosa di ogni riga è colorata e sottolineata, e il messaggio di Lean è alla sua destra. (a) Un tipo non corrispondente. (b) Un identificatore sconosciuto. (c) Una tattica fallita. (d) Obiettivi non risolti. I messaggi sono troncati alla prima riga.
:::

*Un tipo non corrispondente.* Ogni termine ha un tipo, e ogni posizione in un enunciato richiede un tipo. Il primo file dà `h`, una dimostrazione di `0 < x`, dove ci si aspetta una dimostrazione di `0 ≤ x`. Il messaggio completo dice che cosa ha trovato Lean e cosa si aspettava: `h` ha tipo `0 < x`, ma dovrebbe avere tipo `0 ≤ x`.

Per te, `0 < x` dà immediatamente `0 ≤ x`. Per Lean sono due enunciati diversi, e un passaggio dall'uno all'altro richiede un lemma. La correzione è `h.le`. Il punto sta per il lemma `LT.lt.le`, che trasforma una dimostrazione di `a < b` in una dimostrazione di `a ≤ b`.

```lean
example (x : ℝ) (h : 0 < x) : 0 ≤ x := h.le
```

*Un identificatore sconosciuto.* Lean non riconosce un nome. La causa abituale è un nome scritto male, come `add_com` al posto di `add_comm`. Altre cause sono un nome che si trova in un namespace non aperto, un file non importato, oppure un nome di una versione precedente di Mathlib.

La correzione è il nome giusto. Se non lo conosci, la @sec:ide-help e il Capitolo 6 spiegano come trovarlo.

```lean
example (a b : ℕ) : a + b = b + a := add_comm a b
```

*Una tattica fallita.* Una tattica può fallire quando non riesce a svolgere il proprio compito. Qui `rw [h2]` deve sostituire `3` al posto di `b`, ma non c'è alcun `b` nell'obiettivo `a = 3`.

Il messaggio indica il nome della tattica, dice che cosa ha cercato e poi mostra l'obiettivo completo nel punto del fallimento.

```text
Tactic `rewrite` failed: Did not find an occurrence of the pattern
  b
in the target expression
  a = 3

a b : ℕ
h : a = b
h2 : b = 3
⊢ a = 3
```

L'obiettivo mostra la correzione. L'obiettivo contiene `a`, e `h` trasforma `a` in `b`. Quindi riscrivi prima con `h`, poi con `h2`.

```lean
example (a b : ℕ) (h : a = b) (h2 : b = 3) : a = 3 := by
  rw [h, h2]
```

*Obiettivi non risolti.* Tutte le tattiche hanno funzionato, ma la dimostrazione è terminata mentre un obiettivo era ancora aperto. Lean mette la linea rossa sotto la parola `by` ed elenca gli obiettivi rimasti. Qui `constructor` ha prodotto due obiettivi, e `exact hp` ha chiuso solo il primo.

```text
unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

La correzione è una dimostrazione dell'obiettivo rimasto. Con i punti della @sec:ide-infoview, ogni obiettivo ha le proprie righe, e un caso mancante è facile da vedere.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

::: pitfall pit:ide-false-claim (Una tattica fallita non significa un enunciato falso, e viceversa)
Una tattica automatica che fallisce ti dice solo che non ha trovato una dimostrazione. L'enunciato può essere vero, e la tattica troppo debole. L'enunciato può anche essere falso, e allora nessuna tattica può dimostrarlo. Il file qui sotto chiede a `nlinarith` di dimostrare che $x < y$ implica $x^2 < y^2$ per numeri reali.

```text
example (x y : ℝ) (h : x < y) : x ^ 2 < y ^ 2 := by
  nlinarith
```

```text
linarith failed to find a contradiction
x y : ℝ
h : x < y
a✝ : y ^ 2 ≤ x ^ 2
⊢ False
failed
```

Il messaggio mostra come ha lavorato la tattica. Ha aggiunto la negazione dell'obiettivo come ipotesi e ha cercato di derivare `False`. Il nome `a✝` con una croce è un nome creato da Lean che tu non puoi usare. La tattica è fallita perché l'enunciato è falso: $x = -3$ e $y = 1$ è un controesempio, il «caso mancante» di F1. Quando una tattica automatica fallisce, verifica l'enunciato con numeri piccoli prima di cercare una tattica migliore.
:::

## Lasciare un buco con sorry

Una dimostrazione lunga si scrive in parti. Mentre lavori su una parte, vuoi che Lean accetti le altre per ora. La parola `sorry` fa questo.

::: definition def:ide-sorry (sorry) {lean="none: sorry is a word of the language; it elaborates to the axiom sorryAx"}
Un **segnaposto sorry** è la parola `sorry` scritta al posto di una dimostrazione o di un termine. Lean lo accetta come dimostrazione di qualsiasi enunciato e come termine di qualsiasi tipo, e produce un avviso per ogni dichiarazione che lo contiene.
:::

Qui sotto, la dimostrazione che $n < 2^n$ è rimandata a più tardi. Il secondo teorema usa il primo.

```lean
theorem later (n : ℕ) : n < 2 ^ n := by
  sorry

theorem uses_later : 3 < 2 ^ 3 := later 3

#print axioms later
#print axioms uses_later
```

Lean accetta il file. Produce un avviso, sul nome `later`, e le due righe `#print axioms` danno ciascuna una risposta.

```text
warning: declaration uses `sorry`
'later' depends on axioms: [propext, sorryAx]
'uses_later' depends on axioms: [propext, sorryAx]
```

Non c'è alcun avviso su `uses_later`, benché la sua dimostrazione non sia migliore della dimostrazione di `later`. Questo è il motivo per cui esiste `#print axioms`. Segue ogni nome usato da una dimostrazione, e i nomi usati da quelli, fino agli assiomi. L'assioma `propext` è uno dei tre assiomi di Mathlib, e il Capitolo 3 spiega che cosa afferma. L'assioma `sorryAx` è la traccia di `sorry`.

::: proposition prop:ide-sorry-warning (sorry viene rilevato da #print axioms)
Supponi che una dichiarazione contenga `sorry`. Allora Lean accetta il file, con un avviso su quella dichiarazione. Per ogni dichiarazione la cui dimostrazione usa `sorry`, direttamente o attraverso altre dichiarazioni, `#print axioms` elenca `sorryAx`.
:::

::: proof
Lean legge la parola `sorry` come un termine costruito dalla costante `sorryAx`, con il tipo atteso. La costante è dichiarata come un assioma: per ogni tipo `α` dà un termine di `α`. Così il termine con `sorry` al suo interno ha il tipo giusto, e Lean accetta la dichiarazione. Quando aggiunge una dichiarazione il cui termine contiene `sorryAx` derivato dalla parola `sorry`, Lean produce l'avviso. Una dichiarazione che usa `later` contiene solo il nome `later`, quindi non riceve alcun avviso. Il comando `#print axioms d` raccoglie le costanti nel termine di `d`, poi le costanti nei loro termini, e così via. Elenca quelle che sono assiomi. Poiché `later` ha `sorryAx` nel suo termine, ogni dichiarazione che porta a `later` ha `sorryAx` nel proprio elenco.
:::

Quando trovi la dimostrazione, mettila al posto di `sorry`. Mathlib ha il lemma `Nat.lt_two_pow_self` per questo enunciato.

```lean
theorem later_done (n : ℕ) : n < 2 ^ n := Nat.lt_two_pow_self

#print axioms later_done
```

Ora Lean risponde `'later_done' depends on axioms: [propext]`, e l'assioma `sorryAx` è sparito. Un file che consegni, o che entri in Mathlib, non contiene `sorry`, e `#print axioms` del suo teorema principale non elenca `sorryAx`. Ogni teorema di questo libro che ha una dimostrazione Lean supera questo controllo.

::: check chk:ide-errors
1. Quale categoria di errore produce ogni riga? (i) `example : (2 : ℕ) ≤ 3 := Nat.le_refl 3`. (ii) `example (a : ℕ) : a + 0 = a := add_zeroo a`. (iii) `example (p q : Prop) (hp : p) : p ∨ q := by left`.
2. Un file contiene errori alle righe 12, 30 e 31. Quale guardi prima, e perché?
3. Un teorema `main` non ha avvisi, ma `#print axioms main` elenca `sorryAx`. Che cosa ti dice questo, e come trovi la causa?
:::
