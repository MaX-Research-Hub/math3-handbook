---
title: Esercizi
source: content/F7-type-theory/09-inductive-constructions/exercises.md
source_hash: "204cf49a"
translator: agent
reviewed_by: ""
---

::: exercise exr:cic-which-rule {level=1}
Nell'ambiente del capitolo, scrivi la derivazione di ogni giudizio della @def:cic-judgement e indica la regola a ogni nodo.

1. $\mathcal{E}; \cdot \vdash \mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$
2. $\mathcal{E}; \cdot \vdash \lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$
3. $\mathcal{E}; \cdot \vdash \Pi A{:}\mathrm{Prop}.\,A : \mathrm{Prop}$
:::

::: exercise exr:cic-delta-step {level=1}
La definizione `double` è $\lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$. Scrivi il suo passo δ e i passi che trasformano $\mathrm{double}\,1$ nella sua forma normale debole di testa. Poi completa i passi fino al numerale $2$ e confronta i nomi dei passi con l'uscita di `cic -conv 'double 1' -with 2`.
:::

::: exercise exr:cic-is-nested {level=1}
Per ogni dichiarazione, di' se è annidata nel senso della @def:cic-nested e, se lo è, se è ammissibile.

1. `inductive Tm | var : Nat → Tm | app : Tm → List Tm → Tm`
2. `inductive T | mk : (Nat → T) → T`
3. `inductive T | mk : List Nat → T → T`
4. `inductive T | mk : Option T → T`
5. `inductive T | mk : (List T → Nat) → T`
:::

::: exercise exr:cic-universe-check {level=1}
Quali di queste dichiarazioni soddisfano la condizione 5 della @def:cic-inductive?

1. `inductive Box : Type 1 | mk : Type → Box`
2. `inductive P : Prop | mk : Type → P`
3. `inductive S : Type | mk : (α : Type) → α → S`
4. `inductive Wrap (α : Type 1) : Type 1 | mk : α → Wrap α`
:::

::: exercise exr:cic-even-odd {level=2}
Scrivi `Even` e `Odd` della @sec:cic-inductives come un'unica famiglia `EO : Bool → Nat → Prop` con tre costruttori, come nella @prop:cic-mutual mantenendo l'indice `n`. Definisci `Even n` come `EO true n` e `Odd n` come `EO false n`, dimostra `Even 2` con i costruttori e scrivi il tipo di `EO.rec`. Quale parte di esso dà i due motivi di `Even.rec` in Lean?
:::

::: exercise exr:cic-rose-rec {level=2}
Con il ricursore `Rose.rec` che la @sec:cic-inductives stampa, definisci `size : Rose → Nat`, il numero di nodi, con entrambi i motivi uguali a `fun _ => Nat`. Calcola `size (Rose.node [Rose.node [], Rose.node []])` per passi ι e verifica il risultato in Lean con `rfl`.
:::

::: exercise exr:cic-four-reductions {level=2}
Mostra a mano che
$$ \mathcal{E}; \cdot \vdash \mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,(\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.add}\,x\,1), $$
e indica il nome di ogni passo della conversione. Quali delle quattro specie della @def:cic-judgement usi, e in quale ordine le usa l'@alg:cic-defeq?
:::

::: exercise exr:cic-guard-fail {level=2}
Quali di questi punti fissi soddisfano la condizione di guardia della @def:cic-guard? Per ciascuno che non la soddisfa, indica la chiamata che fallisce.

1. `fix half (n : nat) : nat := match n with O => O | S O => O | S (S k) => S (half k) end`
2. `fix f (n : nat) : nat := match n with O => O | S k => f (pred (S k)) end`
3. `fix g (n m : nat) {struct n} : nat := match n with O => m | S k => g k (S m) end`
4. `fix loop (n : nat) : nat := loop n`

Il punto fisso del punto 2 termina su ogni ingresso?
:::

::: exercise exr:cic-imax {level=2}
Trova il sort di ogni tipo con la regola per Π della @def:cic-judgement.

1. $\Pi A{:}\mathrm{Type}.\,A \to A$
2. $\Pi P{:}\mathrm{Prop}.\,P \to P$
3. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Eq}\,\mathrm{Nat}\,n\,n$
4. $\mathrm{Nat} \to \mathrm{Prop}$
5. $\Pi \alpha{:}\mathrm{Type}\,1.\,\alpha \to \mathrm{Prop}$

Quali risposte cambiano se si sostituisce $\mathrm{imax}$ con $\max$?
:::

::: exercise exr:cic-lazy-delta {level=2}
Aggiungi la definizione $\mathrm{quad} := \lambda (n : \mathrm{Nat}).\,\mathrm{double}\,(\mathrm{double}\,n)$ all'ambiente del capitolo. Di' le altezze di `Nat.add`, `double` e `quad`. Segui l'@alg:cic-defeq su $\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$ e su $\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$ e scrivi i passi. Su $\mathrm{quad}\,1 \equiv 4$ il kernel compie 32 passi. Perché lì la riduzione δ pigra non può risparmiare nessun passo?
:::

::: exercise exr:cic-compute {level=2 compute=true}
Esegui `cic -env`, che stampa l'ambiente del capitolo e le dichiarazioni che rifiuta. Confronta ogni ricursore con l'uscita di `#print T.rec` in Lean 4.36.0 per la stessa dichiarazione e spiega ogni differenza.
:::

::: exercise exr:cic-lean {level=2 lean=true}
In Lean, esegui `#print Nat.rec` e `#check @Nat.add` e leggi il motivo, le premesse secondarie e le due regole. Dimostra `Nat.add n 0 = n` con `rfl`. Poi dimostra `Nat.add 0 n = n` con `Nat.rec` e di' perché lì `rfl` non basta.
:::

::: lean exr:cic-lean
:::

::: exercise exr:cic-vec-iota {level=3}
Verifica a mano il caso ι della dimostrazione del @thm:cic-subject-reduction per il ricursore `Vec.rec.{1}` che `cic -env` stampa, con premessa principale `Vec.cons α a n v`. Scrivi il tipo di ogni parte, il tipo del membro di sinistra, il membro di destra del passo ι e il suo tipo, e la conversione che rende uguali i due tipi.
:::

::: exercise exr:cic-defeq-ends {level=3}
Supponiamo che $\mathcal{E}$ contenga solo assiomi e definizioni, e lasciamo da parte η. Dimostra che l'@alg:cic-defeq termina su due termini $a$ e $b$ che sono fortemente normalizzanti. Usa la relazione $s \succ s'$, che vale quando $s \to s'$ oppure $s'$ è una parte propria di $s$: non ha catene discendenti infinite a partire da un termine fortemente normalizzante.
:::

::: exercise exr:cic-nested-twice {level=3}
Supponiamo che `T` abbia l'unico costruttore `node : List (List T) → T`. Scrivi la dichiarazione mutua di `T'`, `L1` e `L2` che sostituisce `List T` con `L1` e `List (List T)` con `L2`. Definisci le applicazioni $\varphi_1 : L1 \to \mathrm{List}\,T'$ e $\varphi_2 : L2 \to \mathrm{List}\,(\mathrm{List}\,T')$ e le loro inverse, e dimostra per esse una delle quattro equazioni del @thm:cic-nested-reduction.
:::

::: exercise exr:cic-kernel-complete {level=3}
L'ambiente $\mathcal{E}$ contenga `Nat` con i suoi costruttori e nessuna definizione. Chiamiamo frammento l'insieme dei termini costruiti con variabili, `Nat.zero`, `Nat.succ`, astrazioni $\lambda x{:}A.t$ e applicazioni, dove ogni tipo $A$ è costruito da `Nat` e $\to$. Dimostra che l'@alg:cic-kernel accetta ogni giudizio $\mathcal{E}; \Gamma \vdash t : A$ che vale, con $t$ nel frammento e con $A$ e i tipi in $\Gamma$ costruiti da `Nat` e $\to$. Perché la dimostrazione ha bisogno di qualcosa in più quando si aggiunge $\mathrm{Nat.rec}.\{1\}$?
:::

::: exercise exr:cic-coquand1990 {level=4 source=coquand1990}
Coquand e Paulin aggiunsero i tipi induttivi al calcolo delle costruzioni. Confronta i due modi di avere i numeri. Sia $N = \Pi X{:}*.\,X \to (X \to X) \to X$ nel calcolo delle costruzioni, con zero, successore e iterazione. (1) Definisci il predecessore su $N$ con le coppie e conta i passi che richiede sul numerale $n$. Definiscilo con `Nat.rec` e conta i passi. (2) Con `Nat` induttivo e $\mathrm{Nat.rec}.\{1\}$, dimostra $\mathrm{Eq}\,\mathrm{Nat}\,0\,1 \to \mathrm{False}$. (3) Mostra che il calcolo delle costruzioni non dimostra $\neg(\mathrm{Eq}\,N\,0\,1)$, con l'uguaglianza di Leibniz, con un modello in cui ogni tipo di sort $*$ ha al massimo un elemento.
:::

::: exercise exr:cic-werner1994 {level=4 source=werner1994}
Il @thm:cic-sn ammette ricursori con valori in $\square$ solo per i tipi induttivi i cui costruttori non prendono argomenti di un tipo in $\square$. Sia `U : Prop` il tipo con l'unico costruttore `mk : Prop → U`. (1) Supponiamo che `U` abbia un ricursore con valori in `Type`. Definisci $\mathrm{El} : U \to \mathrm{Prop}$ con $\mathrm{El}\,(\mathrm{mk}\,A) \equiv A$. (2) In una teoria in cui due dimostrazioni di una proposizione sono uguali per definizione, come in Lean, ricava un termine di tipo `False` con la regola di conversione. (3) Quale condizione del @thm:cic-sn esclude `U`, e quale motivo dà Lean a `U.rec`?
:::
