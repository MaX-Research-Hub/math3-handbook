---
title: "Che cosa le regole non decidono"
source: content/F7-type-theory/09-inductive-constructions/07-cic-limits.md
source_hash: "85decb00"
translator: agent
reviewed_by: ""
---

Il @thm:cic-decidable richiede normalizzazione e confluenza. Questa sezione mostra tre casi in cui le regole costano troppo o non bastano: il tempo di un test di conversione, la transitività dell'uguaglianza definizionale in Lean e la normalizzazione in Lean.

Primo, il tempo. Un test di conversione esegue un calcolo, quindi può richiedere tanto tempo quanto il calcolo stesso. Il sistema T definisce le funzioni che l'aritmetica di Peano dimostra essere totali (@thm:indt-system-t-pa), tra cui la funzione di Ackermann, e una dimostrazione con `rfl` di $f\,k = m$ per una di queste funzioni deve calcolare $f\,k$. Il kernel di Lean calcola `Nat.add`, `Nat.mul` e poche altre funzioni su numerali binari: così il costo sparisce per i numerali, ma non in generale.

Secondo, la transitività. Lean rende uguali per definizione due dimostrazioni di una stessa proposizione e permette alla proposizione `Acc r x` della @prop:indt-acc di eliminarsi in ogni sort. Insieme, le due regole fanno sì che l'uguaglianza definizionale di Lean non sia transitiva, mentre la relazione $\equiv$ della @def:cic-judgement è una congruenza e quindi transitiva. Prendi $F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Acc}\,r\,y) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Nat}) \to \mathrm{Nat}$, un punto $x$ e una variabile $h : \mathrm{Acc}\,r\,x$, e sia $f\,F\,x\,p$ uguale a $\mathrm{Acc.rec}\,F\,p$ con motivo $\lambda \_\,\_.\,\mathrm{Nat}$. Sia
$$ a = f\,F\,x\,h, \qquad b = f\,F\,x\,(\mathrm{Acc.intro}\,x\,h'), \qquad c = F\,x\,h'\,(\lambda y\,q.\,f\,F\,y\,(h'\,y\,q)), $$
dove $h' = \lambda y\,q.\,\mathrm{Acc.inv}\,h\,q$ fornisce le dimostrazioni di accessibilità dei punti sotto $x$.

::: proposition prop:cic-transitivity (L'uguaglianza definizionale in Lean non è transitiva, dopo Carneiro) {lean="none: the statement is about the checks that Lean accepts, which a statement in Lean cannot express"}
Nella teoria di Lean, $a \equiv b$ per l'irrilevanza delle dimostrazioni e $b \equiv c$ per un passo δ e un passo ι, ma Lean non accetta $a \equiv c$. L'uguaglianza definizionale con irrilevanza delle dimostrazioni, una regola esterna alla @def:cic-judgement, è indecidibile così come la definisce Lean [@carneiro2019].
:::

Lean 4.36.0 mostra la prima parte. Con `f` come sopra, `rfl` dimostra `f F x h = f F x (Acc.intro x fun _ hy => Acc.inv h hy)`, e così pure l'equazione tra `b` e `c`. Per `f F x h = c` la risposta è

```text
error: Not a definitional equality: the left-hand side
  f F x h
is not definitionally equal to the right-hand side
  F x ⋯ fun y hy => f F y ⋯
```

e `Eq.trans` delle due dimostrazioni dimostra l'equazione, come teorema e non per definizione. Il test confronta $a$ e $b$, entrambi applicazioni di `f`, argomento per argomento, e $h$ e $\mathrm{Acc.intro}\,x\,h'$ sono dimostrazioni della stessa proposizione. Per confrontare $a$ con $c$, deve ridurre $a$, e il ricursore in esso è bloccato sulla variabile $h$. Un kernel che trasformasse $h$ in $\mathrm{Acc.intro}\,x\,h'$ per eseguire il passo farebbe lo stesso con $h'\,y\,q$ e con le dimostrazioni al suo interno, senza fine. La @fig:cic-transitivity disegna i tre termini. Carneiro ha dimostrato l'indecidibilità per Lean 3 [@carneiro2019], e Lean 4 mantiene le due regole dell'esempio.

::: figure fig:cic-transitivity {fig=f7-cic-transitivity width=1.0}
Tre termini per cui l'uguaglianza definizionale di Lean non è transitiva. Il termine $a$ e il termine $b$ sono uguali per l'irrilevanza delle dimostrazioni, poiché $h$ e $\mathrm{Acc.intro}\,x\,h'$ dimostrano la stessa proposizione. Il termine $b$ e il termine $c$ sono uguali per un passo δ e un passo ι. Lean rifiuta $a \equiv c$, poiché il ricursore in $a$ è bloccato sulla variabile $h$.
:::

Terzo, la normalizzazione. Nel @thm:cic-sn il sort $*$ non ha l'irrilevanza delle dimostrazioni per definizione. Lean ce l'ha, e ha un'uguaglianza in `Prop` il cui ricursore calcola su qualsiasi dimostrazione $h : a = b$, purché $a \equiv b$.

::: proposition prop:cic-abel-coquand (Fallimento della normalizzazione, dopo Abel e Coquand) {lean="none: the term with no normal form needs a calculus with an impredicative Prop and a proof-irrelevant equality, which is not defined in Lean"}
In una teoria dei tipi con un sort impredicativo `Prop` di proposizioni e un'uguaglianza con l'irrilevanza delle dimostrazioni, come in Lean, esiste un termine tipato senza forma normale [@abel2020].
:::

Il termine adatta quello di Girard, senza forma normale, per il Sistema F con un operatore che decide l'uguaglianza dei tipi. Quindi il kernel di Lean non è completo: esistono giudizi che valgono per i quali il test di conversione non termina. Questi termini non toccano la coerenza: Carneiro ha dimostrato che Lean 3 è coerente rispetto alla teoria degli insiemi con cardinali inaccessibili, per mezzo di un modello [@carneiro2019]. Ma nessun teorema afferma che il test di conversione in Lean termini sempre.
