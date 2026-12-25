---
title: Soluzioni
source: content/F4-formal-mathematics/11-math3-lean/solutions.md
source_hash: "124ede39"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:m3l-layout
1. In un file `Math3/N1/Ch03Completeness.lean` della libreria N1, nel namespace `Math3.N1`.
2. Sì. N2 richiede N1, e N1 richiede F1, quindi F1 è nella chiusura delle dipendenze di N2. Nella @fig:m3l-libraries c'è un cammino di frecce da N2 a F1.
3. Le librerie principali contengono la matematica dimostrata del libro. `Exercises` contiene scheletri con `sorry`, e una libreria principale che la importasse potrebbe usare un enunciato che nessuno ha dimostrato. Gli esercizi inoltre vengono dopo il testo, quindi il testo non deve dipendere da essi.
:::

::: answer chk:m3l-attribute
1. Solo `exr:2x2-inverse`. Il tipo `rmk` non è nella lista dei tipi, e lo slug di `def:dot-product-` finisce con un trattino.
2. `sorry`. La regola per `sorryAx` viene prima della regola per gli altri assiomi, e comunque `Classical.choice` è un assioma standard.
3. Il Markdown indica solo l'etichetta, mai il nome Lean. Un cambio di nome modifica il campo `name` della voce in `book.json`, e il testo resta invariato.
:::

::: answer chk:m3l-checks
1. Il primo passaggio, la ricerca nel testo, trova `native_decide` in una libreria principale e ferma lo script. Se quel passaggio mancasse, `checkaxioms` rifiuterebbe il teorema, poiché `native_decide` aggiunge un assioma oltre i tre standard.
2. Per verificare la verifica stessa. Se una modifica rompesse `checkaxioms` facendolo accettare tutte le dichiarazioni, l'esecuzione sulle librerie principali passerebbe comunque. L'esecuzione sul modulo di test, che deve fallire con tre segnalazioni, mostra che il programma trova ancora `sorry` e assiomi aggiuntivi.
3. Con una marca temporale, due esecuzioni sullo stesso input producono file diversi. Allora il test golden fallirebbe a ogni esecuzione, e la copia di `book.json` nel manuale non potrebbe essere confrontata con una nuova compilazione dello stesso commit.
:::

::: answer chk:m3l-pin
1. `lean-toolchain` indica a `elan` quale Lean eseguire. `lake-manifest.json` contiene il commit di Mathlib.
2. Dal 1º settembre dello stesso anno, sei mesi dopo la deprecazione.
3. Un nome deprecato funziona solo finché l'alias non viene cancellato. Con `--wfail`, l'avviso blocca la compilazione al primo aggiornamento dopo il cambio di nome, mentre l'alias punta ancora al nuovo nome, quindi la correzione è facile da trovare.
:::

::: answer chk:m3l-book
1. `Math3.A1.finrank_eq_finrank_ker_add_finrank_range`, in `Math3/A1/Ch06LinearMaps.lean`, righe 164-172.
2. Lo scheletro non ha etichetta, e in `Exercises` una dichiarazione senza etichetta può usare `sorryAx`. Una soluzione si trova in `Solutions`, dove sono consentiti solo i tre assiomi standard, e porta anch'essa un'etichetta.
3. A2, N2, D1 e P1. In A2 tutti gli enunciati tranne 4 non sono né l'uno né l'altro, in N2 e D1 lo sono tutti, e in P1 lo sono i 90 enunciati dopo il Capitolo 8.
:::

## Soluzioni

::: solution exr:m3l-find-ties
- `thm:cauchy-schwarz` è `Math3.A1.cauchy_schwarz`, in `Math3/A1/Ch01Vectors.lean`, righe 181-214, stato `proved`.
- `thm:rank-nullity` è `Math3.A1.rank_add_finrank_ker`, in `Math3/A1/Ch02Systems.lean`, righe 744-753, stato `proved`.
- `def:orthogonal` è `Math3.A1.Orthogonal`, in `Math3/A1/Ch01Vectors.lean`, righe 166-169, stato `stated`.
:::

::: solution exr:m3l-read-entry
I suoi assiomi contengono `Math3Test.fixtureAxiom`, che non è standard, e nessun `sorryAx`. Secondo le regole della Sezione 11.2 lo stato è `axiom`. In A1 non è consentito: `checkaxioms` rifiuta una dichiarazione di una libreria principale con un assioma oltre i tre standard, e la ricerca nel testo in `scripts/ci.sh` rifiuta la riga `axiom` stessa.
:::

::: solution exr:m3l-labels
- `thm:cauchy-schwarz` è un'etichetta.
- `thm:Cauchy-Schwarz` non lo è: lo slug contiene lettere maiuscole.
- `exr:2x2` è un'etichetta. Le cifre sono ammesse, anche all'inizio dello slug.
- `alg:-euclid` non lo è: lo slug inizia con un trattino.
- `ex:sum` non lo è: `ex` non è un tipo. Il tipo di un esercizio è `exr`.
- `lem:a--b` è un'etichetta nel senso della definizione, che vieta un trattino solo alle estremità. Uno slug con due trattini di seguito è lecito ma poco elegante.
- `def:` non lo è: lo slug è vuoto.
:::

::: solution exr:m3l-extra-axiom
Il namespace qui aperto tiene separati i nomi delle soluzioni.

```lean
namespace F4.Sol

axiom two_pow_ten_ax : (2 : ℕ) ^ 10 = 1024

theorem by_axiom : (2 : ℕ) ^ 10 = 1024 := two_pow_ten_ax

theorem by_native : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

theorem by_decide : (2 : ℕ) ^ 10 = 1024 := by
  decide

#print axioms by_axiom
#print axioms by_native
#print axioms by_decide
```

Lean stampa quanto segue. All'interno del namespace, scrive i nomi degli assiomi senza il prefisso `F4.Sol`.

```text
'F4.Sol.by_axiom' depends on axioms: [propext, two_pow_ten_ax]
'F4.Sol.by_native' depends on axioms: [propext, by_native._native.native_decide.ax_1_1]
'F4.Sol.by_decide' depends on axioms: [propext]
```

`checkaxioms` rifiuterebbe sia `by_axiom` sia `by_native`, poiché ciascuno usa un assioma oltre i tre standard. La ricerca nel testo fermerebbe lo script ancora prima, alla riga `axiom` e a `native_decide`. La dimostrazione con `decide` passa: il kernel calcola da solo $2^{10}$.
:::

::: solution exr:m3l-stub
In math3-lean, l'enunciato si trova in `Math3/Exercises/F1/Ch01Statements.lean`, nel namespace `Math3.Exercises.F1`, come un `def` di tipo `Prop` che porta l'attributo `@[book "exr:..."]` con l'etichetta dell'esercizio. Lo scheletro lo segue nello stesso file, senza l'attributo:

```text
theorem productEven : ProductEven := by
  sorry
```

La soluzione si trova in `Math3/Solutions/F1/Ch01Statements.lean`, nel namespace `Math3.Solutions.F1`, e porta lo stesso attributo. Qui le due parti sono nel namespace delle soluzioni di questo libro, che è esterno a `Math3`, quindi non possono portare l'attributo.

```lean
def ProductEven : Prop :=
  ∀ n : ℕ, 2 ∣ n * (n + 1)

theorem productEven : ProductEven :=
  fun n => (Nat.even_mul_succ_self n).two_dvd

#print axioms productEven
```

`#print axioms` elenca `propext`, `Classical.choice` e `Quot.sound`, i tre assiomi standard, quindi `checkaxioms` accetta la soluzione.
:::

::: solution exr:m3l-imports
1. Fallisce: P1 richiede N1 e D1, che richiedono F1. A1 non è in questa chiusura.
2. Passa: N2 richiede N1, che richiede F1.
3. Fallisce: una libreria principale non importa `Exercises` né `Solutions`.
4. Passa: le soluzioni di un volume dimostrano gli enunciati degli esercizi dello stesso volume, quindi lo importano.
5. Passa: Core può importare Lean, Std, Batteries e Mathlib, e `Mathlib.Order.Basic` è un modulo ristretto, non tutto `Mathlib`.
:::

::: solution exr:m3l-stated-predicate
`Math3.A1.Orthogonal` è una definizione il cui tipo termina in `Prop`: per due vettori dà una proposizione. Secondo le regole della Sezione 11.2 è un enunciato, e un enunciato che non usa né `sorry` né altri assiomi è `stated`. `Math3.A1.dot` dà un numero, quindi è `defined`. Una voce `stated` non è una lacuna. La definizione di vettori ortogonali è un predicato, e non c'è nulla da dimostrare su di essa in quanto tale. Una lacuna sarebbe un teorema con `sorry`, che riceve lo stato `sorry`.
:::

::: solution exr:m3l-solution-form
L'enunciato è un `def` di tipo `Prop` in `Exercises`, e la soluzione è un teorema di quel tipo in `Solutions`. In math3-lean entrambi portano l'attributo con l'etichetta dell'esercizio.

```lean
def TraceComm : Prop :=
  ∀ A B : Matrix (Fin 2) (Fin 2) ℝ, (A * B).trace = (B * A).trace

theorem traceComm : TraceComm :=
  fun A B => Matrix.trace_mul_comm A B
```

`book.json` riceve due voci con l'etichetta. L'enunciato ha il tipo `exercise`, poiché è un `def` di tipo `Prop` in `Exercises`, e lo stato `stated`. La soluzione ha il tipo `solution` e lo stato `proved`, e il suo campo `proves` indica l'enunciato. Lo scheletro non ha etichetta, quindi non ha voce.
:::

::: solution exr:m3l-renamed
Gli avvisi indicano i nuovi lemmi. Al pin, `Finset.prod_le_prod` ha l'ipotesi e la conclusione del vecchio `Finset.prod_le_prod'`.

```lean
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOfPred_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod h

end F4.Sol
```

Entrambi compilano senza avvisi. Per usare `#print axioms`, dai un nome a ogni esempio con `theorem`.
:::

::: solution exr:m3l-golden
Il test golden fallisce: il nuovo `book.json` del modulo di test ha una data che `tests/golden/fixture.json` non ha, quindi `diff` segnala una modifica. Se l'autore scrive la data nel file golden, il test passa quel giorno e fallisce il giorno dopo. Il manuale perde ancora di più. Due compilazioni dello stesso commit non produrrebbero più lo stesso file, quindi nessuno potrebbe verificare per confronto che la copia in `lean/` proviene dal commit indicato. Il commit indica già la versione, quindi la data non aggiunge nulla.
:::

::: solution exr:m3l-axioms-exercises
L'analogo: sia $d$ una dichiarazione di `Exercises`. Allora `checkaxioms` accetta $d$ esattamente quando ogni assioma in `#print axioms d` è uno dei tre assiomi standard, oppure è `sorryAx` e $d$ non porta etichetta.

La dimostrazione è quella della @prop:m3l-axioms-check. Entrambi i programmi calcolano la stessa lista con `collectAxioms`, e in `Exercises` il programma consente un assioma $a$ esattamente quando $a$ è standard, oppure $a$ è `sorryAx` e $d$ non ha etichetta.

La funzione `collectAxioms` parte da una dichiarazione, esamina tutte le costanti che utilizza e conserva quelle che sono assiomi. Partendo da un assioma, conserva quell'assioma immediatamente, quindi `#print axioms` su `Math3Test.fixtureAxiom` elenca l'assioma stesso. Il programma controlla tutte le dichiarazioni del pacchetto, assiomi inclusi, quindi l'assioma ottiene la sua riga.
:::

::: solution exr:m3l-design
Un possibile progetto: l'attributo prende una lista di etichette di passi, come `@[book "thm:x" step "lem:x-1"]`, oppure ogni lemma di una dimostrazione riceve un'etichetta propria, come `thm:x/step-2`. L'attributo memorizza l'etichetta del teorema e l'etichetta del passo. `book.json` conterrà quindi, per ogni teorema, la lista dei suoi passi con i rispettivi nomi Lean, righe e stati, e gli archi tra essi, come fa un blueprint (Capitolo 10). `mhb check` potrebbe così verificare che ogni passo di una dimostrazione del libro abbia un'etichetta. Potrebbe anche verificare che i passi del testo e di Lean formino lo stesso grafo, e che il PDF stampi un segno per ogni passo.

Il costo è nell'aggiornamento. Un teorema ha un nome Lean, che un cambio di nome modifica in un solo punto. Una dimostrazione è suddivisa in lemmi in un modo che cambia molto più spesso: una nuova tattica o un nuovo lemma di Mathlib rende alcuni passi più brevi, altri si fondono o scompaiono. Ciascuna di queste modifiche rompe le etichette a livello di passi, mentre l'enunciato resta invariato. Quindi un'etichetta più fine vale il suo costo solo per poche dimostrazioni centrali.
:::
