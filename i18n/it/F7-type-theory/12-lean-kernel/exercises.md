---
title: Esercizi
source: content/F7-type-theory/12-lean-kernel/exercises.md
source_hash: "5d6f7dcc"
translator: agent
reviewed_by: ""
---

::: exercise exr:lkern-expr-succ {level=1}
Scrivi l'espressione del kernel di `fun x : Nat => x + 1` come albero dei costruttori della @def:lkern-expression, con gli argomenti che l'elaboratore rende espliciti (@sec:lkern-expressions). Quali nodi sono `const`, qual è `bvar` e quali sono `lit`? Verifica il tuo albero con `set_option pp.all true` e `#check`.
:::

::: exercise exr:lkern-beta-rfl {level=1}
Quale passo della @def:lkern-whnf rende `(fun x => x) 3 ≡ 3` e quale rende `(let y := 3; y) ≡ 3`? In quale passo della @def:lkern-defeq il kernel li usa?
:::

::: exercise exr:lkern-print-small {level=1}
Senza Lean, prevedi che cosa stampa `#print axioms` per `theorem t1 (p q : Prop) (hp : p) : p ∨ q := Or.inl hp` e per `theorem t2 (p : Prop) (h : ¬¬p) : p := (Classical.em p).elim id (fun hn => absurd hn h)`. Poi verifica in Lean.
:::

::: exercise exr:lkern-heights {level=1}
Prendi `def a : Nat := 1`, `def b : Nat := a + a` e `def c : Nat := b`. Quale delle tre ha l'altezza maggiore? Nel controllo di `c ≡ b`, quale definizione espande per prima il kernel, e arriva mai a espandere `a`?
:::

::: exercise exr:lkern-eta-pair {level=2}
Per `p : Nat × Nat`, elenca i passi della @def:lkern-defeq che dimostrano `p ≡ (p.1, p.2)` e i passi che dimostrano `(fun q : Nat × Nat => q) ≡ (fun q => (q.1, q.2))`. Quale passo richiede η per le funzioni e quale η per strutture?
:::

::: exercise exr:lkern-axioms-std {level=2}
`#print axioms Nat.add_comm` stampa che non dipende da nessun assioma e `#print axioms Classical.em` stampa i tre. Spiega entrambe le risposte a partire dalle dimostrazioni: come è dimostrato `Nat.add_comm` e dove entra ciascun assioma in `Classical.em`?
:::

::: exercise exr:lkern-funext-steps {level=2}
Siano `f := fun n : Nat => 0 + n` e `g := fun n : Nat => n`, e sia `h : ∀ n, f n = g n` la dimostrazione `Nat.zero_add`. `f` e `g` sono uguali per definizione? Scrivi il termine `funext h` come nel @thm:lkern-funext ed elenca i passi con cui il kernel verifica che il suo tipo è `f = g`.
:::

::: exercise exr:lkern-quot-iota {level=2}
Siano `r x y := x % 2 = y % 2` su `Nat` e `F := Quot.lift (fun n => n % 2) (fun x y h => h)`. Riduci `F (Quot.mk r 7)` passo per passo. Perché Lean accetta `F (Quot.mk r 7) = 1` con `rfl` ma rifiuta `F q = 1` con `rfl` per una variabile `q : Quot r`?
:::

::: exercise exr:lkern-read-export {level=2}
Le righe seguenti fanno parte dell'esportazione di `Tiny.lean` (@sec:lkern-print-axioms), dove le espressioni 4, 5, 10, 16 e 22 sono `P`, `z`, `bvar 0`, `s` e `two`. Ricostruisci il tipo e il valore del teorema come alberi e di' quale teorema è.

```text
{"app":{"arg":5,"fn":16},"ie":19}
{"app":{"arg":19,"fn":16},"ie":20}
{"app":{"arg":20,"fn":4},"ie":21}
{"app":{"arg":22,"fn":4},"ie":23}
{"forallE":{"binderInfo":"default","body":23,"name":16,"type":21},"ie":24}
{"ie":25,"lam":{"binderInfo":"default","body":10,"name":16,"type":21}}
{"thm":{"all":[15],"levelParams":[],"name":15,"type":24,"value":25}}
```
:::

::: exercise exr:lkern-native-decide {level=2}
Un teorema `nd` è dimostrato con `native_decide`. Che cosa stampa `#print axioms nd` in Lean 4.36.0 e qual è il tipo dell'assioma? Perché `checkaxioms` di math3-lean rifiuta `nd` (@prop:m3l-axioms-check), benché l'enunciato sia vero? Dai un enunciato falso che `native_decide` dimostra, e indica quale attributo lo rende possibile.
:::

::: exercise exr:lkern-compute-axioms {level=2 compute=true}
Scrivi un file Lean con tre teoremi: uno dimostrato con `rfl`, uno con `funext` e uno con `Classical.em`. Esportalo con `leanexport` e i nomi dei tre teoremi, esegui `lkern -axioms` sull'esportazione e confronta ogni riga con `#print axioms` in Lean. Poi esegui `lkern -check` e di' dove si ferma e perché.
:::

::: exercise exr:lkern-diaconescu-lean {level=2 lean=true}
Scrivi la dimostrazione del @thm:lkern-diaconescu in Lean con `Classical.choose` e `Classical.choose_spec`, non con `Classical.em`, e verifica con `#print axioms` che dipende da `propext`, `Classical.choice` e `Quot.sound`.
:::

::: lean exr:lkern-diaconescu-lean
:::

::: exercise exr:lkern-diaconescu-bool {level=3}
Dimostra il @thm:lkern-diaconescu con i predicati $U\,b := (b = \mathrm{true}) \vee p$ e $V\,b := (b = \mathrm{false}) \vee p$ su `Bool` al posto di `Prop`. Quali passi cambiano? `propext` è ancora necessario?
:::

::: exercise exr:lkern-funext-proof {level=3}
Dimostra il @thm:lkern-funext in un kernel senza η per le funzioni (senza il passo 8 della @def:lkern-defeq): mostra che lo stesso termine dimostra allora $(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$. Mostra che in un kernel così `funext` vale per tutte le $f$ e $g$ se e solo se $f = \lambda x.\,f\,x$ è dimostrabile per ogni $f$.
:::

::: exercise exr:lkern-axiom-closure-go {level=3}
Dimostra che l'@alg:lkern-axioms assegna a ogni dichiarazione $d$ di un'esportazione l'insieme $D(d)$ della @def:lkern-axiom-dependency. Usa il fatto che il metodo di Tarjan completa ogni componente fortemente connessa dopo le componenti a cui ha archi.
:::

::: exercise exr:lkern-eta-structure-proof {level=3}
La dimostrazione della @prop:lkern-eta-structure suppone che il controllo arrivi al passo 9 con $t$ così com'è. Dimostra la proposizione per un termine $t$ con una definizione in testa, per induzione sul numero di passi δ che il controllo compie su $t$. Dimostrala anche per un $t$ la cui forma normale debole è un costruttore applicato $S.\mathrm{mk}\,\vec{p}\,\vec{a}$.
:::

::: exercise exr:lkern-diaconescu1975 {level=4 source=diaconescu1975}
Diaconescu dimostrò che un topos in cui vale l'assioma della scelta è booleano. Scrivi il suo argomento nella teoria degli insiemi: per un enunciato $p$, sia $A = \{x \in \{0, 1\} \mid x = 0 \vee p\}$ e $B = \{x \in \{0, 1\} \mid x = 1 \vee p\}$, e prendi una funzione di scelta su $\{A, B\}$. Dimostra $p \vee \neg p$ e di' quale assioma della teoria degli insiemi prende il posto di `propext` e di `funext`.
:::

::: exercise exr:lkern-carneiro2019 {level=4 source=carneiro2019}
Carneiro mostra che il controllo del kernel, usato nella regola di conversione al posto dell'uguaglianza definizionale, fa perdere la conservazione del tipo. Siano $\alpha$, $\beta$ e $\gamma$ tipi con $\alpha \Leftrightarrow \beta$ e $\beta \Leftrightarrow \gamma$ nel controllo ma non $\alpha \Leftrightarrow \gamma$, come nella @sec:cic-limits, e sia $e : \gamma$. Usando $\mathrm{id}_\alpha$ e $\mathrm{id}_\beta$, costruisci un termine che il controllo accetta al tipo $\alpha$ e che si riduce a un termine che rifiuta al tipo $\alpha$.
:::
