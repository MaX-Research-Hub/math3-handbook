---
title: Esercizi
source: content/F7-type-theory/08-inductive-types/exercises.md
source_hash: "f81b12b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:indt-bool-rec {level=1}
Scrivi il tipo di `Bool.rec` per la @def:indt-recursor, e le sue due regole ι. Dimostra che con il motivo `fun _ => A` è il condizionale.
:::

::: exercise exr:indt-iota-tree {level=1}
Sia `t = Tree.node Tree.leaf 7 Tree.leaf`. Scrivi il termine dopo un passo ι di `Tree.rec z s t`, e il termine senza ricursori a cui arrivano i passi ι. Il numero di passi è quello previsto dalla la @prop:indt-iota?
:::

::: exercise exr:indt-which-positive {level=1}
Quali di questi costruttori di `T` sono strettamente positivi? Per ciascuno che non lo è, indica l'occorrenza problematica.

1. `c : (Nat → T) → T`
2. `c : (T → Nat) → T`
3. `c : ((Nat → T) → Nat) → T`
4. `c : (n : Nat) → Fin n → T → T`
5. `c : Prod T T → T`
:::

::: exercise exr:indt-cases-on {level=1}
Definisci `casesOn : {motive : Nat → Sort u} → (n : Nat) → motive 0 → ((k : Nat) → motive (k + 1)) → motive n` a partire da `Nat.rec`, e verifica le sue due regole ι. Usa la definizione per il predecessore.
:::

::: exercise exr:indt-add-mul {level=2}
Scrivi l'addizione e la moltiplicazione come termini $\mathit{add}$ e $\mathit{mul}$ del sistema T che ricorrono sul secondo argomento, come fa $\mathit{pred}$ nella @sec:indt-system-t. Conta i passi β e i passi ι che il valutatore di `examples/F7/indt` esegue su $\mathit{add}\,\underline{m}\,\underline{n}$ e su $\mathit{mul}\,\underline{m}\,\underline{n}$, in funzione di $m$ e $n$, e confronta con `indt -t`.
:::

::: exercise exr:indt-tree-rec {level=2}
Definisci con `Tree.rec` il numero di nodi `size : Tree α → Nat` e l'immagine simmetrica `mirror : Tree α → Tree α`, che scambia i due sottoalberi in ogni nodo. Dimostra `size (mirror t) = size t` con `Tree.rec` in `Prop`.
:::

::: exercise exr:indt-nat-w-bool {level=2}
Sia $A = \mathrm{Bool}$, $B\,\mathrm{false} = \mathrm{Empty}$ e $B\,\mathrm{true} = \mathrm{Unit}$, e sia $N = \mathrm{W}_{a : A}\,B\,a$.

1. Definisci $\mathrm{zero}, \mathrm{succ}$ e, con $\mathrm{W.rec}$, una funzione $\mathit{dbl} : N \to N$ tale che $\mathit{dbl}\,\mathrm{zero} = \mathrm{zero}$ e $\mathit{dbl}\,(\mathrm{succ}\,w) = \mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$.
2. Calcola $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$ per passi ι.
3. Dimostra che $\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f)$ e $\mathrm{zero}$ sono uguali per definizione per ogni $f : \mathrm{Empty} \to N$, ma che $\mathrm{sup}\,\mathrm{false}\,f$ e $\mathrm{zero}$ non lo sono, e che l'estensionalità funzionale li dimostra uguali.
:::

::: exercise exr:indt-ev {level=2}
Per la famiglia `Ev` della @sec:indt-families:

1. Scrivi il tipo di `Ev.rec` secondo la ricetta con gli indici.
2. Dimostra `Ev n → ∃ k, n = k + k` con `Ev.rec`.
3. Dimostra `¬ Ev 3` con `Ev.rec` e un motivo che è falso per l'indice 3.
:::

::: exercise exr:indt-sigma {level=2}
La coppia dipendente `Sigma β`, per `β : α → Type`, ha l'unico costruttore `mk : (a : α) → β a → Sigma β`. Definisci le sue proiezioni con la @prop:indt-projection, scrivi il motivo di ciascuna e spiega perché la seconda proiezione ha bisogno della regola ι della prima per avere un tipo.
:::

::: exercise exr:indt-acc-nat {level=2}
Dimostra `∀ n : Nat, Acc (· < ·) n` con `Nat.rec`. Usa il motivo `fun n => ∀ m, m < n → Acc (· < ·) m`.
:::

::: exercise exr:indt-compute {level=2 compute=true}
Esegui `indt -all`, che controlla le sedici dichiarazioni di `Chapter` e stampa il ricursore e le regole ι di ciascuna valida. Confronta ogni tipo di ricursore con l'uscita di `#check @T.rec` in Lean, e spiega ogni differenza.
:::

::: exercise exr:indt-lean-wtype {level=2 lean=true}
Con gli alberi binari `WTree α` della @sec:indt-w-types, definisci `WTree.size : WTree α → Nat`, il numero di nodi, con `WType.elim`. Dimostra `WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1` con `rfl`, e calcola la dimensione dell'albero della @fig:indt-w-tree. Poi leggi `#check @WType.equivSigma`, e dimostra che la sua inversa manda `⟨a, f⟩` in `WType.mk a f`.
:::

::: lean exr:indt-lean-wtype
:::

::: exercise exr:indt-family-rec-type {level=3}
Estendi il @thm:indt-recursor-type alle famiglie induttive della @def:indt-family: scrivi la premessa secondaria di un costruttore con indici, e mostra che ogni regola ι conserva il tipo. Verifica il passo di `Vec.rec` su `Vec.cons a v` in dettaglio.
:::

::: exercise exr:indt-negative-bool {level=3}
Sia `E` l'unico costruttore `mk : (E → Bool) → E`, e sia `unmk : E → E → Bool` la sua analisi per casi, con il passo `unmk (mk f) → f`. Dimostra che se ne segue `False`. Nota che `E` vive in `Type`.
:::

::: exercise exr:indt-w-initial-list {level=3}
Enuncia il @thm:indt-w-initial per `List α`, con il funtore $X \mapsto 1 + \alpha \times X$, e dimostralo con `List.rec`. Mostra che l'unicità qui non richiede l'estensionalità funzionale.
:::

::: exercise exr:indt-compile-alt {level=3}
Compila `alt` della @sec:indt-compile a mano: dai `motive` e `F` come nella @prop:indt-compile, in modo che $g$ soddisfi le equazioni di `alt`, e calcola $g\,[5, 3, 2]$ da $b_l$.
:::

::: exercise exr:indt-dybjer1994 {level=4 source=dybjer1994}
Dybjer dà uno schema di regole per le famiglie induttive. Scrivilo per un indice di tipo $I$: un costruttore prende argomenti non ricorsivi $\vec{a}$ e argomenti ricorsivi $(\vec{y} : \vec{B}) \to T\,(e(\vec{a}, \vec{y}))$, e restituisce $T\,(e_0(\vec{a}))$. Ricava le regole di eliminazione e di uguaglianza, verifica che `Vec`, `Fin` ed `Ev` rientrano nello schema, e spiega perché un indice non può usare un argomento ricorsivo.
:::

::: exercise exr:indt-paulinmohring1993 {level=4 source=paulinmohring1993}
Nel calcolo delle costruzioni induttive, una proposizione induttiva con due costruttori si elimina solo nelle proposizioni. Mostra perché: con un eliminatore di `Or` in `Type`, definisci `f : A ∨ A → Bool` con `f (Or.inl a) = true` e `f (Or.inr a) = false`, e usa l'irrilevanza delle dimostrazioni per dimostrare `False` da una dimostrazione di `A`. Quali proposizioni induttive si possono eliminare in `Type` senza questo difetto?
:::
