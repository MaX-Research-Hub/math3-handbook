---
title: "La forza di Lean"
source: content/F7-type-theory/13-strength/04-tstr-strength.md
source_hash: "b15a621f"
translator: agent
reviewed_by: ""
---

Il modello insiemistico di Lean richiede un insieme per ogni universo. Questa sezione mostra perché per questi insiemi servono cardinali inaccessibili e confronta Lean con la teoria degli insiemi.

## Agli universi servono gli inaccessibili

Un universo del modello insiemistico deve essere un insieme $U$ chiuso rispetto alle regole di Lean. Se $A \in U$ e $B(a) \in U$ per ogni $a \in A$, allora $\prod_{a \in A} B(a) \in U$. Inoltre $U$ contiene $\mathbb{N}$ e i tipi W sui suoi elementi. Carneiro osserva che un insieme così è un universo di Grothendieck e che uno stadio $V_\lambda$ della gerarchia cumulativa ha queste proprietà quando $\lambda$ è un cardinale inaccessibile [@carneiro2019]. La @fig:tstr-universes mostra gli stadi.

::: figure fig:tstr-universes {fig=f7-tstr-universes width=1.0}
Gli universi di Lean come stadi della gerarchia cumulativa. `Prop` è l'insieme dei due valori di verità. `Type 0` è $V_{\kappa_0}$ e `Type 1` è $V_{\kappa_1}$, con $\kappa_0 < \kappa_1$ cardinali inaccessibili. Un prodotto di meno di $\kappa_0$ elementi di $V_{\kappa_0}$ resta in $V_{\kappa_0}$, quindi `Type 0` è chiuso rispetto a Π. Lo stadio $V_\omega$ degli insiemi finiti non basta, poiché non contiene $\mathbb{N}$.
:::

Gli inaccessibili non si possono evitare. Lean dimostra $\mathrm{Con}_{\mathsf{ZFC}}$, come afferma più avanti la @prop:tstr-lean-zfc. Se ZFC dimostrasse che Lean ha un modello insiemistico corretto, dimostrerebbe che ogni enunciato aritmetico dimostrato da Lean è vero. Quindi dimostrerebbe $\mathrm{Con}_{\mathsf{ZFC}}$, contro il @thm:inc-second se ZFC è coerente. Quindi un modello insiemistico di Lean richiede un assioma oltre ZFC.

## Il teorema di Werner

Scriviamo $\mathsf{ZFC}_n$ per ZFC con l'assioma che esistono $n$ cardinali inaccessibili. Werner numera gli universi a partire da $\mathrm{Type}_1$, con $\mathrm{Prop} : \mathrm{Type}_1$, quindi il suo $\mathrm{Type}_1$ è il `Type 0` di Lean. Scriviamo $\mathrm{CIC}_n$ per il calcolo delle costruzioni induttive con gli $n$ universi $\mathrm{Type}_1, \ldots, \mathrm{Type}_n$. Werner confrontò le due gerarchie nei due versi, con il terzo escluso e due assiomi della teoria dei tipi, uno di descrizione (TTDA) e uno di scelta (TTCA) [@werner1997].

::: theorem thm:tstr-werner (Insiemi nei tipi, tipi negli insiemi, secondo Werner) {lean="none: the statement needs models of CIC in ZFC with inaccessible cardinals, which are not defined in Lean"}
1. Se $\mathsf{ZFC}_{n-1}$ è coerente, allora lo è anche $\mathrm{CIC}_n$ con il terzo escluso, TTDA e TTCA, per $n \ge 1$.
2. ZFC si può codificare in $\mathrm{CIC}_3$ con il terzo escluso, TTDA e TTCA.
:::

Enunciamo il teorema senza dimostrarlo. La parte 1 è un modello insiemistico, come nella @sec:tstr-set-model, con gli universi letti come stadi $V_{\kappa}$ con $\kappa$ cardinale inaccessibile (Teorema 16 di Werner). La parte 2 codifica un insieme come un albero ben fondato, con il metodo di Aczel (@sec:tstr-weak), e Werner la verificò in Coq (Teorema 19). Werner osserva che la codifica usa solo due universi, quindi $\mathrm{CIC}_2$ con questi assiomi basta per ZFC. Per $n$ inaccessibili, Werner copia la codifica in un universo inferiore e afferma che $\mathsf{ZFC}_n$ si può codificare in $\mathrm{CIC}_{n+2}$ con il terzo escluso e TTDA (Teorema 20). Questo risultato è solo annunciato: la dimostrazione che la copia dà un inaccessibile non fu completata in Coq. La @fig:tstr-werner mostra i due versi.

::: figure fig:tstr-werner {fig=f7-tstr-werner width=1.0}
I due versi del @thm:tstr-werner. A sinistra, le teorie degli insiemi $\mathsf{ZFC}_0, \mathsf{ZFC}_1, \mathsf{ZFC}_2$, e a destra, le teorie dei tipi $\mathrm{CIC}_1$ fino a $\mathrm{CIC}_4$. Una freccia da $\mathsf{ZFC}_n$ a $\mathrm{CIC}_{n+1}$ è un modello insiemistico. Una freccia da $\mathrm{CIC}_{n+2}$ a $\mathsf{ZFC}_n$ è una codifica, che Werner annuncia per $n \ge 1$. Se le frecce annunciate valgono, le due scale si intrecciano, quindi le loro unioni sono equicoerenti.
:::

## Il modello di Lean di Carneiro

Carneiro ha scritto per esteso la teoria dei tipi di Lean 3 e ne ha costruito il modello insiemistico [@carneiro2019].

::: theorem thm:tstr-carneiro (Il modello insiemistico di Lean, secondo Carneiro) {lean="none: the set model of Lean with strong limit cardinals is not defined in Lean"}
Siano $\kappa_0 < \kappa_1 < \cdots$ cardinali limite forti, abbastanza dei quali inaccessibili. Leggere `Prop` come $\{\emptyset, \{\emptyset\}\}$ e `Type u` come $V_{\kappa_u}$ dà un modello corretto di ogni derivazione nella teoria dei tipi di Lean 3 con i suoi tre assiomi. Quindi Lean è coerente se lo è ZFC con gli assiomi che esistono $n$ cardinali inaccessibili, per ogni $n$ (Corollario 6.8).
:::

Enunciamo il teorema senza dimostrarlo; è la parte 1 del @thm:lkern-carneiro. Una dimostrazione di $\bot$ usa solo un numero finito di universi, quindi le basta un numero finito di inaccessibili. Carneiro non fissa il numero esatto di inaccessibili.

::: proposition prop:tstr-lean-zfc (Lean è più forte di ZFC)
Lean dimostra la coerenza di ZFC. Più precisamente, Lean con $n + 2$ universi dimostra $\mathrm{Con}_{\mathsf{ZFC}_n}$.
:::

::: lean prop:tstr-lean-zfc
:::

Enunciamo la proposizione senza dimostrarla. Carneiro la afferma perché la codifica di Werner della teoria degli insiemi è stata rifatta in Lean con piccole modifiche [@carneiro2019]. Con il @thm:tstr-carneiro, questo colloca Lean sulla scala della @fig:tstr-opening.

## Mathlib

Mathlib costruisce il modello degli insiemi dentro Lean. Il tipo `PSet.{u}` è un tipo induttivo con il costruttore `PSet.mk`, che prende un tipo `α : Type u` e una funzione `α → PSet.{u}`. È un tipo W di alberi, e `ZFSet.{u}` è il suo quoziente per l'uguaglianza estensionale. Il teorema `Cardinal.IsInaccessible.univ` afferma che il cardinale `Cardinal.univ.{u, v}` è inaccessibile. Questo cardinale è il numero dei cardinali di `Type u`, visto da un universo superiore. Nel modello insiemistico è l'inaccessibile $\kappa_u$. L'@exr:tstr-lean-zfset legge i due nomi con i loro livelli di universo.

::: check chk:tstr-strength
1. Perché `ZFSet.{0}` vive in `Type 1` e non in `Type 0`?
2. Per il @thm:tstr-werner, quali inaccessibili usa un modello insiemistico di $\mathrm{CIC}_3$?
:::
