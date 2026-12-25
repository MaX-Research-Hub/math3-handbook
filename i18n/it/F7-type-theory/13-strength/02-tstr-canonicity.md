---
title: "Normalizzazione e canonicità"
source: content/F7-type-theory/13-strength/02-tstr-canonicity.md
source_hash: "5087dc13"
translator: agent
reviewed_by: ""
---

La normalizzazione dice anche che cos'è un termine chiuso di un tipo induttivo: un costruttore applicato ad argomenti. Per `Nat` è un numerale. Questa sezione lo dimostra per il calcolo del Capitolo 9, e mostra come gli assiomi di Lean rompono questa proprietà.

## Canonicità

Scriviamo $\underline{k}$ per il numerale $\mathrm{Nat.succ}\,(\cdots(\mathrm{Nat.succ}\,\mathrm{Nat.zero}))$ con $k$ copie di $\mathrm{Nat.succ}$.

::: definition def:tstr-canonicity (Canonicità)
Una teoria dei tipi ha la **canonicità** per `Nat` quando ogni termine chiuso $t : \mathrm{Nat}$ è uguale per definizione a un numerale $\underline{k}$. Più in generale, ha la canonicità per un tipo induttivo $T$ quando ogni termine chiuso di tipo $T$ è uguale per definizione a un costruttore di $T$ applicato ad argomenti.
:::

::: lean def:tstr-canonicity
:::

Con la canonicità, una funzione $f : \mathrm{Nat} \to \mathrm{Nat}$ è un programma: la riduzione trova il numerale di $f\,\underline{k}$.

::: theorem thm:tstr-canonicity (Canonicità del calcolo del Capitolo 9) {lean="none: the proof needs the strong normalization of the calculus, which is not yet in Lean"}
Nel calcolo del @thm:cic-sn, senza assiomi nell'ambiente, ogni termine chiuso $t : \mathrm{Nat}$ è uguale per definizione a esattamente un numerale.
:::

::: proof
Per il @thm:cic-sn, $t$ si riduce a una forma normale $t'$, che è chiusa. Per il @thm:cic-subject-reduction, $t' : \mathrm{Nat}$. Dimostriamo il lemma sulla forma: un termine chiuso in forma normale $u$ il cui tipo è un tipo induttivo $T$ è un costruttore $c$ di $T$ applicato ad argomenti. La dimostrazione è per induzione sulla dimensione di $u$.

Scriviamo $u = h\,a_1 \cdots a_k$, dove $h$ non è un'applicazione. La testa $h$ non è una variabile, poiché $u$ è chiusa. Non è un sort né un tipo Π, poiché i loro tipi sono sort. Non è un tipo induttivo, perché allora il tipo di $u$ sarebbe un sort o un tipo Π, che non è convertibile con $T$ per la parte 1 del @thm:cic-confluence. Non è una λ: se $k > 0$ allora $u$ è un redex β, e se $k = 0$ allora il tipo di $u$ è un tipo Π, che non è convertibile con $T$ per la parte 1 del @thm:cic-confluence. Non è una definizione, perché si applicherebbe un passo δ, e non è un assioma, perché non ce ne sono. Se $h$ è un ricursore $T'.\mathrm{rec}$, il suo tipo è un tipo Π finché non sono stati dati tutti i suoi argomenti, quindi la premessa principale $a_j$ è presente. È un termine chiuso in forma normale di un tipo induttivo, e più piccolo di $u$. Per induzione, è un costruttore applicato ad argomenti, quindi un passo ι si applica a $u$, contro la normalità. Quindi $h$ è un costruttore.

Per $T = \mathrm{Nat}$, o $t' = \mathrm{Nat.zero}$ oppure $t' = \mathrm{Nat.succ}\,a$ con $a$ termine chiuso in forma normale di tipo `Nat`. Per induzione sulla dimensione, $t'$ è un numerale. Due numerali diversi sono forme normali distinte, quindi per il @thm:cic-confluence non sono uguali per definizione.
:::

La stessa dimostrazione dà le proprietà delle dimostrazioni chiuse che il Capitolo 3 trovava per il calcolo con tipi semplici (@prop:cuho-disjunction). Una dimostrazione chiusa di $A \vee B$ si normalizza in $\mathrm{Or.inl}\,a$ oppure $\mathrm{Or.inr}\,b$, quindi $A$ o $B$ ha una dimostrazione chiusa. È la proprietà della disgiunzione. Una dimostrazione chiusa di $\exists n : \mathrm{Nat},\ P\,n$ si normalizza in $\mathrm{Exists.intro}\,m\,p$ con $p : P\,m$, e $m$ è un numerale $\underline{k}$ per la canonicità. È la proprietà di esistenza: una dimostrazione chiusa di un enunciato di esistenza contiene un testimone, e un calcolo lo trova.

## Gli assiomi di Lean

Lean aggiunge tre assiomi al suo kernel: `propext`, `Quot.sound` e `Classical.choice` (@sec:lkern-axioms). Un assioma è una costante senza nessuna regola di riduzione. Quindi la dimostrazione di prima fallisce in un passo: la testa $h$ può essere un assioma. Un termine con un assioma in testa è normale, e per lui il lemma sulla forma non vale.

::: proposition prop:tstr-choice-breaks-canonicity (Gli assiomi di Lean rompono la canonicità) {lean="none: the statement is about the definitional equality that Lean checks, which a statement in Lean cannot express"}
In Lean con i suoi assiomi, questi termini chiusi di tipo `Nat` non sono uguali per definizione a un numerale:

1. `Classical.choice ⟨0⟩`, dove `⟨0⟩ : Nonempty Nat`;
2. `@Eq.rec Prop (True ∧ True) (fun _ _ => Nat) 5 True h`, dove `h : (True ∧ True) = True` è una dimostrazione con `propext`.
:::

::: proof
Per la parte 1, la testa del termine è l'assioma `Classical.choice`, applicato a tutti i suoi argomenti. Nessuna regola di riduzione ha in testa questa costante, quindi ogni ridotto del termine è `Classical.choice` applicato a ridotti degli argomenti. Ogni ridotto di un numerale è il numerale stesso. Gli assiomi non aggiungono regole, quindi la parte 1 del @thm:cic-confluence vale ancora, e il termine non ha un ridotto comune con un numerale. L'irrilevanza delle dimostrazioni e η per strutture non si applicano, poiché `Nat` non è né una proposizione né una struttura. Quindi il termine non è uguale per definizione a un numerale.

Per la parte 2, un passo ι su `Eq.rec` richiede che la premessa principale `h` si riduca a `Eq.refl`. La testa di `h` è `propext`, un assioma, quindi non succede. Lean accetta anche un passo ι quando il tipo della premessa principale ha indici uguali, cioè quando `True ∧ True ≡ True`. Questi due termini sono normali, con teste diverse `And` e `True`, quindi non sono uguali per definizione. Quindi il termine è bloccato e, come nella parte 1, non è un numerale.
:::

In Lean 4.36.0, con i due termini chiamati `c0` ed `e`, `#reduce` stampa `Classical.choice c0._proof_1` e `tt ▸ 5`, dove `tt` è la dimostrazione con `propext`. Su `e = 5` falliscono sia `rfl` sia `decide`. La proposizione è comunque vera, e `simp [e]` la dimostra: un trasporto in una famiglia costante conserva il valore. Gli assiomi rompono la canonicità, ma non la coerenza: la @sec:tstr-set-model dà un modello in cui valgono tutti e tre gli assiomi. La @fig:tstr-canonicity mostra un termine che calcola e un termine che si ferma.

::: figure fig:tstr-canonicity {fig=f7-tstr-canonicity width=1.0}
Due termini chiusi di tipo `Nat` nel kernel del Capitolo 9 con l'assioma `choice`. In alto, `double 2` si riduce al numerale $4$ con cinque messe in forma normale debole di testa. In basso, `Nat.add (choice Nat p) 1`, con $p$ la dimostrazione `Nonempty.intro Nat 0`, dà un `Nat.succ`, e poi il suo argomento è l'assioma `choice` applicato ai suoi argomenti, che nessuna regola riduce.
:::

## Eseguire termini chiusi

L'algoritmo successivo legge il numerale di un termine chiuso di tipo `Nat`, oppure trova il punto in cui un assioma lo blocca.

::: algorithm alg:tstr-canonical (Il numerale di un termine chiuso)
Ingressi: un ambiente e un termine chiuso $t : \mathrm{Nat}$. Uscita: un numerale $\underline{k}$ con $t \equiv \underline{k}$, oppure il numero di $\mathrm{Nat.succ}$ trovati e il termine che non si riduce.

1. Poni $k := 0$.
2. Metti $t$ in forma normale debole di testa con l'@alg:cic-whnf.
3. Se il risultato è $\mathrm{Nat.zero}$, restituisci $\underline{k}$.
4. Se è $\mathrm{Nat.succ}\,a$, poni $k := k + 1$ e $t := a$, e passa al passo 2.
5. Altrimenti restituisci $k$ e il risultato. Se la sua testa è un ricursore, la costante che lo blocca è la testa della sua premessa principale.
:::

::: lean alg:tstr-canonical
:::

```go file=examples/F7/tstr/canonical.go region=tstr-canonical
// Canonical evaluates a closed term of type Nat in the kernel k: it puts
// the term in weak head normal form, counts a Nat.succ and goes on with its
// argument, and ends at Nat.zero or at a head that is neither.
func Canonical(k *cic.Kernel, t cic.Term) Result {
    var r Result
    for round := 1; ; round++ {
        var steps []string
        w := k.Whnf(t, &steps)
        name, as := head(w)
        if len(steps) == 0 {
            steps = []string{"no step"}
        }
        shape := cic.Show(w)
        switch {
        case name == "Nat.zero" && len(as) == 0:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.zero", round, strings.Join(steps, ", ")))
            r.Done = true
            return r
        case name == "Nat.succ" && len(as) == 1:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.succ ·", round, strings.Join(steps, ", ")))
            r.N++
            t = as[0]
        default:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  %s", round, strings.Join(steps, ", "), shape))
            r.Stuck, r.Blocked = w, blocker(k, w)
            return r
        }
    }
}
```

Per il @thm:tstr-canonicity, in un ambiente senza assiomi il ciclo finisce al passo 3. Ogni giro toglie un $\mathrm{Nat.succ}$, e il @thm:cic-sn limita i passi di ciascun giro. L'ambiente del Capitolo 9 con `double`, esteso con un tipo induttivo `Nonempty` in `Prop` e l'assioma `choice : Π(α : Type). Nonempty α → α`, dà due esecuzioni. Il comando `tstr -canon 'double 2'` stampa

```text
1  δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec, β, β  ⇒  Nat.succ ·
3  ι Nat.rec  ⇒  Nat.succ ·
4  no step  ⇒  Nat.succ ·
5  no step  ⇒  Nat.zero
numeral 4
```

e per `Nat.add (choice Nat (Nonempty.intro Nat 0)) 1` stampa

```text
1  δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec  ⇒  choice Nat (Nonempty.intro Nat 0)
stuck after 1 succ: choice blocks the reduction
```

Il ricursore di `Nonempty` si elimina solo in `Prop`, quindi nessun termine senza l'assioma può ricavare il numero dalla dimostrazione `Nonempty.intro Nat 0`.

::: check chk:tstr-canonicity
1. Nella dimostrazione del @thm:tstr-canonicity, in quale punto si usa che l'ambiente non ha assiomi?
2. Il termine `(λ(x : Nat). 3) (choice Nat (Nonempty.intro Nat 0))` contiene l'assioma `choice`. È uguale per definizione a un numerale?
:::
