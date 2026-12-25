---
title: Riepilogo
source: content/F1-proofs/10-cardinality/summary.md
source_hash: "a9d96c69"
translator: agent
reviewed_by: ""
---

- Due insiemi sono equinumerosi, $A \approx B$, quando esiste una biiezione fra essi (@def:equinumerous). La relazione $\approx$ è riflessiva, simmetrica e transitiva (@prop:card-equinumerous-equivalence). Un insieme infinito può essere equinumeroso a un sottoinsieme proprio di sé, come $\mathbb{N}$ lo è ai numeri pari e come l'albergo dell'apertura del capitolo lo è alle sue stanze dopo uno spostamento.
- Un insieme è finito quando è equinumeroso a qualche $\{1, \dots, n\}$ (@def:finite-set). Non esiste un'iniezione da $\{1, \dots, n + 1\}$ in $\{1, \dots, n\}$ (@thm:no-injection-succ), quindi il numero di elementi $\lvert A \rvert$ è ben definito e vale il principio dei cassetti (@cor:card-pigeonhole). Un insieme finito non è equinumeroso a un suo sottoinsieme proprio, e un insieme in cui si può iniettare $\mathbb{N}$ è infinito.
- Un insieme è numerabile quando è finito o equinumeroso a $\mathbb{N}$ (@def:countable). Per un insieme non vuoto, ciò vale esattamente quando esiste un'iniezione in $\mathbb{N}$, ed esattamente quando esiste una suriezione da $\mathbb{N}$ (@prop:countable-iff-injection). I sottoinsiemi e le immagini di insiemi numerabili sono numerabili.
- L'accoppiamento di Cantor $\pi(m, n) = T(m + n) + n$ è una biiezione $\mathbb{N} \times \mathbb{N} \to \mathbb{N}$ (@prop:card-pairing), e l'@alg:pairing la calcola insieme alla sua inversa. Gli insiemi $\mathbb{Z}$ e $\mathbb{Q}$ sono numerabili (@thm:rationals-countable), e l'albero di Calkin-Wilf elenca i razionali positivi senza ripetizioni (@prop:card-calkin-wilf).
- I prodotti finiti, le unioni numerabili e le liste finite di un insieme numerabile sono numerabili (@prop:card-product-countable, @prop:card-countable-union, @prop:card-finite-sequences). La dimostrazione per le unioni numerabili usa la scelta numerabile.
- Un insieme è più che numerabile quando non è numerabile (@def:uncountable). Il ragionamento diagonale dimostra che l'insieme $\{0, 1\}^{\mathbb{N}}$ delle successioni di 0 e 1 è più che numerabile (@thm:cantor-diagonal). Con l'indicatrice $\chi_S$, lo è anche $\mathcal{P}(\mathbb{N})$, e lo è anche $\mathbb{R}$.
- Nessuna funzione $A \to \mathcal{P}(A)$ è suriettiva (@thm:cantor-power-set), quindi $A \prec \mathcal{P}(A)$ per ogni insieme $A$ (@cor:card-power-larger), e non esiste una cardinalità massima. La dimostrazione è il paradosso di Russell trasformato in teorema.
- Se $A \preceq B$ e $B \preceq A$, allora $A \approx B$ (@thm:schroeder-bernstein). Le iniezioni in entrambe le direzioni sono spesso più facili da trovare di una biiezione. Per esempio $[0, 1] \approx (0, 1)$ e $\mathbb{R} \approx \mathcal{P}(\mathbb{N})$.
- La cardinalità di $\mathbb{N}$ è $\aleph_0$. L'ipotesi del continuo, secondo cui nessun insieme ha grandezza strettamente compresa fra $\mathbb{N}$ e $\mathbb{R}$, non può essere né dimostrata né confutata dagli assiomi abituali degli insiemi. L'assioma della scelta rende confrontabili due insiemi qualsiasi.
- In Lean una biiezione è un'equivalenza `α ≃ β`, una funzione insieme alla sua inversa. Mathlib contiene `Countable`, `Nat.pair`, `Function.cantor_surjective` e `Function.Embedding.schroeder_bernstein`, e il ragionamento diagonale e il teorema di Cantor occupano ciascuno poche righe.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \approx B$ | $A$ è equinumeroso a $B$: esiste una biiezione da $A$ a $B$ | @sec:same-size |
| $\lvert A \rvert$ | il numero di elementi di un insieme finito $A$ | @sec:finite-sets |
| $\chi_S$ | la funzione indicatrice di un sottoinsieme $S$, con valore 1 su $S$ e 0 fuori da $S$ | @sec:diagonal-argument |
| $A \preceq B$ | $A$ è grande al più quanto $B$: esiste un'iniezione da $A$ a $B$ | @sec:cantor-theorem |
| $A \prec B$ | $A$ è più piccolo di $B$: $A \preceq B$ e $A$ non è equinumeroso a $B$ | @sec:cantor-theorem |
| $\aleph_0$ | alef zero, la cardinalità di $\mathbb{N}$ e di ogni insieme infinito numerabile | @sec:continuum-choice |
