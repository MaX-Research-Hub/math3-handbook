---
title: Esercizi
source: content/F7-type-theory/13-strength/exercises.md
source_hash: "20a47ebc"
translator: agent
reviewed_by: ""
---

::: exercise exr:tstr-two-sets {level=1}
Sia $X = \{0, 1\}$. Elenca gli elementi di $[\![o \to o]\!]$ e di $[\![o \times o]\!]$, e conta gli elementi di $[\![(o \to o) \times o]\!]$ e di $[\![o \to o + o]\!]$ (@sec:tstr-set-model).
:::

::: exercise exr:tstr-stuck-double {level=1}
Esegui a mano l'@alg:tstr-canonical su `double (choice Nat (Nonempty.intro Nat 1))`. In quale giro si blocca, quanti `Nat.succ` conta, e quale costante lo blocca?
:::

::: exercise exr:tstr-stronger {level=1}
Per ciascuna coppia, indica quale teoria è più forte, oppure che sono equicoerenti. Nomina il risultato che usi. Le coppie sono aritmetica di Peano e $\mathsf{PA}_2$; ZFC e $\mathsf{ZFC}_1$; ZFC e Lean; $\mathsf{ZFC}_1$ e $\mathrm{CIC}_3$.
:::

::: exercise exr:tstr-count-functionals {level=2}
Su $X = \{0, 1\}$, conta gli elementi di $[\![(o \to o) \to o]\!]$ e di $[\![(o \to o) \to o \to o]\!]$. Quanti dei 256 elementi del secondo insieme sono valori di termini chiusi di tipo $N$ del Capitolo 2? Verifica i conti con `tstr -card`.
:::

::: exercise exr:tstr-canonicity-bool {level=2}
Dimostra la canonicità per `Bool` nel calcolo del @thm:cic-sn senza assiomi: ogni termine chiuso $t : \mathrm{Bool}$ è uguale per definizione a esattamente uno tra $\mathrm{Bool.true}$ e $\mathrm{Bool.false}$.
:::

::: exercise exr:tstr-propext-model {level=2}
Mostra che il tipo `∀ a b : Prop, (a ↔ b) → a = b` di `propext` ha valore $\{\emptyset\}$ nel modello insiemistico. Poi mostra che `∀ a : Prop, a = True ∨ a = False` ha un elemento nel modello.
:::

::: exercise exr:tstr-uip-model {level=2}
Prendi la teoria dei tipi di Martin-Löf con tipi identità in `Type`, senza irrilevanza delle dimostrazioni, come nel Capitolo 11. Nel suo modello insiemistico, leggi $\mathrm{Id}_A(a, b)$ come $\{\emptyset\}$ se $a = b$ e come $\emptyset$ altrimenti. Mostra che UIP ha un elemento in questo modello, e concludi che la negazione di UIP non ha dimostrazione. Con il @thm:idty-hofmann-streicher, che cosa dice questo su UIP?
:::

::: exercise exr:tstr-separate-k3 {level=2}
Per la @prop:tstr-finite-model, su $X = \{0, 1, 2\}$, quali coppie di numerali $\overline{m}, \overline{n}$ con $m < n \le 10$ hanno lo stesso valore? Per $\overline{2}$ e $\overline{8}$, verifica la regola sul ciclo di lunghezza 3 e sulla funzione $x \mapsto \min(x + 1, 2)$.
:::

::: exercise exr:tstr-existence {level=2}
Nel calcolo del @thm:cic-sn con `Exists` ed `Eq`, sia $p$ una dimostrazione chiusa di $\exists n : \mathrm{Nat},\ \mathrm{Nat.add}\,n\,n = \underline{6}$. Spiega come un programma trova il testimone, e qual è. Perché questo non funziona per una dimostrazione che usa `Classical.choice`?
:::

::: exercise exr:tstr-sound-compute {level=2 compute=true}
Esegui il modello insiemistico finito su ogni termine tipato del Capitolo 2 in `tstr.Terms`, con $k = 1, 2, 3$, e verifica che ogni termine e la sua forma normale ricevano valori uguali. Poi trova due termini con forme normali diverse che ricevono lo stesso valore con $k = 2$, e verifica che la @prop:tstr-finite-model lo prevede.
:::

::: exercise exr:tstr-lean-zfset {level=2 lean=true}
In Lean con Mathlib, esegui `#check ZFSet` e `#check @Cardinal.IsInaccessible.univ`. Leggi i livelli di universo nell'uscita: in quale universo vive `ZFSet.{u}`, e quale cardinale è inaccessibile secondo il teorema? Dimostra con Mathlib che `Cardinal.univ.{0, 1}` è inaccessibile ed è il cardinale di `Cardinal.{0}`, e mettilo in relazione con $\kappa_0$ della @fig:tstr-universes.
:::

::: lean exr:tstr-lean-zfset
:::

::: exercise exr:tstr-system-t {level=3}
Nel sistema T di Gödel dell'@exr:stlc-tait1967, dimostra che ogni termine chiuso normale di tipo $\mathbb{N}$ è un numerale $S(\cdots(S\,0))$. Con la normalizzazione del sistema T, ricava la canonicità per il sistema T. Poi spiega perché l'aritmetica di Peano dimostra, per ogni termine chiuso di tipo $\mathbb{N}$, che si riduce a un numerale, ma non lo dimostra per tutti i termini chiusi in una volta sola (@thm:indt-system-t-pa).
:::

::: exercise exr:tstr-set-model-sums {level=3}
Estendi il @thm:tstr-set-model a prodotti e somme. Definisci i valori di $\langle M, N \rangle$, $\mathrm{fst}\,M$, $\mathrm{snd}\,M$, $\mathrm{inl}\,M$, $\mathrm{inr}\,M$ e $\mathrm{case}$, e dimostra che ogni regola β conserva il valore.
:::

::: exercise exr:tstr-em-model {level=3}
Mostra direttamente che `∀ p : Prop, p ∨ ¬p` ha un elemento nel modello insiemistico, senza usare la @prop:tstr-axioms-sound. Spiega perché questo va d'accordo con il teorema di Diaconescu (@thm:lkern-diaconescu) e con gli assiomi del modello.
:::

::: exercise exr:tstr-quot-stuck {level=3}
Sia `r : Bool → Bool → Prop` la relazione che vale per tutte le coppie, e `h := Quot.sound (r := r) trivial : Quot.mk r true = Quot.mk r false`. Mostra che `@Eq.rec _ (Quot.mk r true) (fun _ _ => Nat) 5 _ h` è un termine chiuso di tipo `Nat` che non è uguale per definizione a un numerale, come nella @prop:tstr-choice-breaks-canonicity.
:::

::: exercise exr:tstr-infinite-faithful {level=3}
Mostra che nel modello su un insieme infinito $X$, numerali diversi $\overline{m} \ne \overline{n}$ hanno valori diversi. Poi mostra con la @prop:tstr-finite-model che due termini chiusi di tipo $N$ hanno lo stesso valore su ogni $X$ finito se e solo se sono βη-equivalenti.
:::

::: exercise exr:tstr-werner1997 {level=4 source=werner1997}
Werner codifica un insieme come termine del tipo induttivo `Set` con l'unico costruttore `sup : Π(A : Type). (A → Set) → Set`. Definisci uguaglianza e appartenenza su `Set` come nella @sec:tstr-weak, dimostra che l'uguaglianza è una relazione di equivalenza, e dimostra gli assiomi di estensionalità, insieme vuoto e coppia per questa codifica.
:::

::: exercise exr:tstr-aczel1978 {level=4 source=aczel1978}
Nell'interpretazione di Aczel, siano $\mathrm{en}\,0 = \emptyset$ e $\mathrm{en}\,(n + 1) = \mathrm{en}\,n \cup \{\mathrm{en}\,n\}$, e sia $\omega = \mathrm{sup}\,\mathrm{Nat}\,\mathrm{en}$. Dimostra che $\omega$ soddisfa l'assioma dell'infinito: $\emptyset \in \omega$, e $x \cup \{x\} \in \omega$ per ogni $x \in \omega$. In quale punto la dimostrazione usa che `Nat` sta nell'universo $U$?
:::
