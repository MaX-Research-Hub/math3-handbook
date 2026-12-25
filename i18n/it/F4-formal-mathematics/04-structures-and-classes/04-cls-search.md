---
title: Ricerca di istanze
source: content/F4-formal-mathematics/04-structures-and-classes/04-cls-search.md
source_hash: "1967d7bb"
translator: agent
reviewed_by: ""
---

Quando manca un argomento tra parentesi quadre, Lean lo cerca. Questa sezione spiega come avviene la ricerca e cosa può andare storto. Il comando `#synth` esegue la ricerca e stampa il valore che trova.

```lean
#synth Add ℕ
#synth Add ℝ
#synth Field ℚ
#synth Module ℝ (Fin 3 → ℝ)
#synth Ring (Matrix (Fin 2) (Fin 2) ℝ)
```

```text
instAddNat
Real.instAdd
Rat.instField
Pi.Function.module (Fin 3) ℝ ℝ
Matrix.instRing
```

I primi tre sono istanze nella tabella, ciascuna dichiarata per un tipo. La quarta non lo è: nessuna istanza è dichiarata per `Fin 3 → ℝ`. Lean l'ha costruita da un'istanza con argomenti, `Pi.Function.module`, che costruisce un modulo di funzioni a partire da un modulo di valori. Il termine `inferInstance` esegue la stessa ricerca dentro un termine, come in `(inferInstance : Add ℕ)`.

## La ricerca

Un'istanza può avere a sua volta argomenti di istanza. `Pi.Function.module` dà `Module R (I → M)` per ogni `R`, `I` e `M`, quando dispone di `Semiring R`, `AddCommMonoid M` e `Module R M`. Quindi un'istanza è una regola: il suo tipo dice che cosa dà e che cosa richiede, e **la ricerca di istanze** concatena queste regole.

::: definition def:cls-instance-search (Ricerca di istanze) {lean="none: a procedure of the elaborator, not a declaration"}
Per trovare un'istanza di un obiettivo di classe $G$, Lean prova le istanze il cui risultato può essere reso uguale a $G$, dall'ultima dichiarata alla prima, tenendo conto delle priorità. Per un'istanza con argomenti di istanza, cerca un'istanza per ciascun argomento, uno dopo l'altro. Se uno di essi non ha nessuna istanza, Lean torna indietro e prova l'istanza successiva per $G$. Lean conserva una tabella degli obiettivi già risolti e degli obiettivi già iniziati, così che ogni obiettivo venga risolto una sola volta.
:::

L'opzione `trace.Meta.synthInstance` mostra la ricerca. Per `Add ℕ` è breve:

```lean
set_option trace.Meta.synthInstance true in
#synth Add ℕ
```

```text
instAddNat
[Meta.synthInstance] ✅️ Add ℕ
  [Meta.synthInstance] ✅️ new goal Add ℕ
    [Meta.synthInstance.instances] #[@AddZero.toAdd, @Lean.Grind.AddCommMonoid.toAdd, @Lean.Grind.Semiring.toAdd, @AddSemigroup.toAdd, @AddCommMagma.toAdd, @Distrib.toAdd, instAddNat]
  [Meta.synthInstance.apply] ✅️ apply instAddNat to Add ℕ
    [Meta.synthInstance.tryResolve] ✅️ Add ℕ ≟ Add ℕ
    [Meta.synthInstance.answer] ✅️ Add ℕ
  [Meta.synthInstance] result instAddNat
```

Sette istanze possono dare `Add ℕ`. Sei di esse sono proiezioni da classi più grandi, come `AddSemigroup.toAdd`, e ciascuna farebbe iniziare una ricerca di un'istanza della classe più grande. Lean prova la lista dalla fine, così `instAddNat` viene prima e non richiede nulla. Per un obiettivo più difficile la traccia arriva a centinaia di righe.

La tabella degli obiettivi è la modifica che Lean 4 ha apportato a questa ricerca [@selsam2020]. Senza di essa, un obiettivo raggiunto da molti percorsi viene risolto di nuovo su ciascun percorso, e un ciclo di istanze, come due classi che si danno a vicenda, manda la ricerca in un ciclo infinito.

Il programma di `examples/F4/instances` esegue questa ricerca su una piccola tabella di regole. Un termine è una testa con argomenti, e una testa che inizia con `?` è una variabile di una regola.

::: algorithm alg:cls-instance-search (Ricerca di istanze)
1. Se l'obiettivo $G$ è nella tabella degli obiettivi risolti, restituiscilo
2. Per ogni regola $r$, in ordine:
3. | confronta la testa di $r$ con $G$; se non c'è corrispondenza, passa alla regola successiva
4. | per ogni obiettivo che $r$ richiede, con le variabili della corrispondenza inserite, cercalo con questa procedura
5. | se ogni ricerca riesce, metti $G$ nella tabella e restituisci $r$ con le derivazioni dei suoi obiettivi
6. Segnala che $G$ non ha nessuna istanza
:::

Le regole del test sono una tabella giocattolo, con nomi nello stile di Mathlib:

```go file=examples/F4/instances/instances_test.go region=table
var table = []Rule{
    {"Real.instField", C("Field", real), nil},
    {"Rat.instField", C("Field", rat), nil},
    {"Int.instCommRing", C("CommRing", ints), nil},
    {"Field.toCommRing", C("CommRing", r), []*Term{C("Field", r)}},
    {"CommRing.toRing", C("Ring", r), []*Term{C("CommRing", r)}},
    {"Nat.instCommSemiring", C("CommSemiring", nat), nil},
    {"Ring.toSemiring", C("Semiring", r), []*Term{C("Ring", r)}},
    {"CommSemiring.toSemiring", C("Semiring", r), []*Term{C("CommSemiring", r)}},
    {"Ring.toAddCommGroup", C("AddCommGroup", r), []*Term{C("Ring", r)}},
    {"AddCommGroup.toAddCommMonoid", C("AddCommMonoid", m), []*Term{C("AddCommGroup", m)}},
    {"Semiring.toAddCommMonoid", C("AddCommMonoid", r), []*Term{C("Semiring", r)}},
    {"Semiring.toModule", C("Module", r, r), []*Term{C("Semiring", r)}},
    {"Pi.module", C("Module", r, Arrow(V("I"), m)),
        []*Term{C("Semiring", r), C("AddCommMonoid", m), C("Module", r, m)}},
}
```

La ricerca stessa è un ciclo sulle regole, con una chiamata ricorsiva per ogni obiettivo che una regola richiede:

```go file=examples/F4/instances/instances.go region=search
// Search finds a derivation of goal, or returns false when none exists.
func (s *Searcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *Searcher) search(goal *Term, depth int) (*Node, bool) {
    if s.solved[goal.String()] {
        return &Node{Goal: goal, Again: true}, true
    }
    if depth > MaxDepth {
        return nil, false
    }
    for _, r := range s.Rules {
        sub := map[string]*Term{}
        if !match(r.Head, goal, sub) {
            continue
        }
        s.Tried++
        node := &Node{Goal: goal, Rule: r.Name}
        ok := true
        for _, need := range r.Needs {
            kid, found := s.search(subst(need, sub), depth+1)
            if !found {
                ok = false
                break
            }
            node.Kids = append(node.Kids, kid)
        }
        if ok {
            s.solved[goal.String()] = true
            return node, true
        }
    }
    return nil, false
}
```

Per l'obiettivo del modulo di funzioni, stampa l'albero della @fig:cls-instance-chain:

```go file=examples/F4/instances/instances_test.go region=run
s := &Searcher{Rules: table}
node, ok := s.Search(C("Module", real, Arrow(fin3, real)))
if ok {
    node.Print(os.Stdout)
}
```

```text
Module ℝ (Fin 3 → ℝ)  by Pi.module
  Semiring ℝ  by Ring.toSemiring
    Ring ℝ  by CommRing.toRing
      CommRing ℝ  by Field.toCommRing
        Field ℝ  by Real.instField
  AddCommMonoid ℝ  by AddCommGroup.toAddCommMonoid
    AddCommGroup ℝ  by Ring.toAddCommGroup
      Ring ℝ  (found before)
  Module ℝ ℝ  by Semiring.toModule
    Semiring ℝ  (found before)
```

::: figure fig:cls-instance-chain {fig=f4-cls-instance-chain width=1.0}
La derivazione di `Module ℝ (Fin 3 → ℝ)` nella tabella giocattolo. Ogni casella è un obiettivo, con la regola che lo ha risolto. I due obiettivi nelle caselle chiare erano già stati risolti, e la tabella degli obiettivi risolti li dà subito. Anche la ricerca di Lean trova `Pi.Function.module (Fin 3) ℝ ℝ` nello stesso modo, con più classi in mezzo.
:::

Per `AddCommMonoid ℕ`, la prima regola chiede un gruppo, e i numeri naturali non formano un gruppo. La ricerca segue quella strada fino a `Field ℕ`, fallisce e torna indietro:

```go file=examples/F4/instances/instances_test.go region=backtrack
s := &Searcher{Rules: table}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 10
```

Dieci regole per una derivazione di tre passi. Per strada la ricerca ha provato `Ring ℕ` due volte, una volta sotto il gruppo e una volta sotto il semianello. Una tabella degli obiettivi falliti risparmierebbe il secondo tentativo; l'@exr:cls-search-fails ne aggiunge una.

## Rombi

Nella @fig:cls-instance-chain l'obiettivo `AddCommMonoid ℝ` ha due derivazioni: attraverso il gruppo, che è quella che la ricerca ha preso, e attraverso il semianello. I due percorsi formano un rombo. Mathlib è piena di rombi, e la @fig:cls-diamond ne mostra uno sui numeri interi.

::: figure fig:cls-diamond {fig=f4-cls-diamond width=0.85}
Un rombo. Dalla struttura di anello di `ℤ`, due percorsi di proiezioni portano a `AddCommMonoid ℤ`: attraverso il gruppo additivo e attraverso il semianello. I due valori sono uguali per `rfl`, così ogni lemma può usare indifferentemente uno dei due.
:::

I due percorsi devono dare lo stesso valore, e di più: lo stesso valore a meno di uguaglianza definizionale. Supponi che un lemma sui monoidi commutativi sia enunciato con l'istanza che viene dal gruppo, e che l'obiettivo abbia l'istanza che viene dal semianello. Per applicare il lemma, Lean deve unificare le due istanze. Se sono soltanto uguali per una dimostrazione, l'unificazione fallisce e l'errore dice che i tipi non corrispondono, con due termini che si stampano allo stesso modo. In Mathlib i due percorsi coincidono per `rfl`:

```lean
example : @AddCommGroup.toAddCommMonoid ℤ _ = @NonUnitalNonAssocSemiring.toAddCommMonoid ℤ _ := rfl
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
```

La seconda riga è un rombo di moduli. Ogni gruppo additivo è un modulo su `ℤ`, con $n \cdot x = x + \dots + x$, e ogni anello è un modulo su sé stesso. Per l'anello `ℤ` valgono entrambi, e le due moltiplicazioni scalari coincidono per `rfl`. Non è un caso. La classe `AddMonoid` ha un campo `nsmul` per il multiplo $n \cdot x$, così che l'istanza per `ℤ` possa metterci dentro la moltiplicazione di `ℤ`. Allora il modulo che viene dal gruppo e il modulo che viene dall'anello usano la stessa funzione. Questo progetto si chiama ereditarietà dimenticante [@affeldt2020], e l'@exr:cls-forgetful chiede perché sia necessaria.

::: check chk:cls-search
1. Quali istanze usa `#synth Module ℝ (Fin 3 → ℝ)` nella tabella giocattolo? Da' le regole nell'ordine in cui la ricerca le ha usate.
2. Perché la ricerca di `AddCommMonoid ℕ` prova `Ring ℕ` due volte?
3. Due istanze di `Add T` sono uguali per una dimostrazione, ma non per `rfl`. Che cosa va storto?
:::
