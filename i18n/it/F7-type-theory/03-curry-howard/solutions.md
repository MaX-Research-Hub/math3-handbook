---
title: Soluzioni
source: content/F7-type-theory/03-curry-howard/solutions.md
source_hash: "4357b9e7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cuho-correspondence
1. $\lambda x_1{:}p.\lambda x_2{:}q.x_1$, di tipo $p \to q \to p$.
2. Non esiste una derivazione. In $f(f x)$ la regola ${\to}\mathrm{E}$ assegna a $f x$ il tipo $q$, ma la $f$ esterna richiede un argomento di tipo $p$. Il programma dice `(→E) f needs p, but f x has type q`.
3. Tre termini, $\lambda x{:}p.\lambda y{:}p.\lambda z{:}p.x$ e lo stesso con $y$ oppure $z$ come corpo. Un termine chiuso senza redex di questo tipo è formato da tre $\lambda$ attorno a una variabile di tipo $p$, poiché nessuna variabile di tipo $p$ può essere applicata. Esistono anche tre derivazioni: tre regole ${\to}\mathrm{I}$ sotto un'unica ipotesi $p$, scaricata da una delle tre.
:::

::: answer chk:cuho-connectives
1. $\lambda x_1{:}p \wedge q.\operatorname{fst} x_1$.
2. $\lambda h{:}p \vee q \to r.\langle \lambda x{:}p.h(\operatorname{inl}_q x), \lambda y{:}q.h(\operatorname{inr}_p y) \rangle$.
3. `Or.inl` per il ${\vee}\mathrm{I}$ sinistro e `False.elim` per il ${\bot}\mathrm{E}$. Il termine `h.1` è l'${\wedge}\mathrm{E}$ sinistro.
:::

::: answer chk:cuho-normalization
1. Si tratta di una deviazione del tipo $\bot$: l'eliminazione $\operatorname{snd}$ ha un abort come parte principale. Il suo ridotto è $\operatorname{abort}_q f$.
2. Tre passi. Il passo del tipo $\to$ dà $\lambda a{:}p.\lambda b{:}q.\langle \operatorname{snd} \langle a, b \rangle, \operatorname{fst} \langle a, b \rangle \rangle$, e due passi del tipo $\wedge$ danno la forma normale $\lambda a{:}p.\lambda b{:}q.\langle b, a \rangle$.
3. Entrambi i termini sono normali. In ciascuno l'unica eliminazione è il case, e la sua parte principale è la variabile $x$, che non è un'introduzione, né un abort, né un case.
:::

::: answer chk:cuho-inhabitation
1. L'obiettivo $(p \to q \to r) \to q \to p \to r$ produce tre $\lambda$, con $x_1 : p \to q \to r$, $x_2 : q$ e $x_3 : p$. Per l'obiettivo $r$, solo $x_1$ ha un cammino che termina in $r$, e il cammino richiede argomenti di tipo $p$ e $q$, che sono $x_3$ e $x_2$. Il termine è $\lambda x_1{:}p \to q \to r.\lambda x_2{:}q.\lambda x_3{:}p.x_1 x_3 x_2$.
2. Ci sono quattro cammini. Il cammino vuoto termina in $p \wedge (q \to r)$, il cammino $\operatorname{fst}$ termina in $p$, il cammino $\operatorname{snd}$ termina in $q \to r$, e il cammino $\operatorname{snd}$ seguito da un'applicazione termina in $r$. Solo l'ultimo richiede un argomento, di tipo $q$.
3. L'obiettivo è la variabile $q$. I cammini di $(p \to q) \to p$ terminano in $(p \to q) \to p$ e in $p$, e il cammino di $p$ termina in $p$. Nessun cammino termina in $q$ o in $\bot$, quindi il passo 5 dell'@alg:cuho-inhabit non trova nulla.
:::

::: answer chk:cuho-kripke
1. Nessun mondo forza $\neg p$, poiché $w_1$ forza $p$ ed è sopra entrambi i mondi. Quindi entrambi i mondi forzano $\neg\neg p$, ed entrambi forzano $p \to \neg\neg p$.
2. Prendi $w_0 \leq w_1$ con $V(w_0) = \{p\}$ e $V(w_1) = \{p, q\}$. Nessun mondo forza $\neg q$, poiché $w_1$ forza $q$, quindi entrambi i mondi forzano $\neg q \to \neg p$. Ma $w_0$ forza $p$ e non $q$, quindi $w_0 \nVdash p \to q$. Quindi $w_0$ non forza la formula.
3. In un modello con un solo mondo, il forcing coincide con la verità rispetto alla valutazione del mondo, e una tautologia classica è vera sotto ogni valutazione.
:::

::: answer chk:cuho-classical
1. $\neg(\neg(\neg\neg p \to \neg\neg q) \wedge \neg\neg\neg r)$.
2. $\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$ e $\lambda k{:}\neg\neg\neg p.\lambda c{:}p.k(\lambda j{:}\neg p.j c)$.
3. No. `#print axioms t` stampa che `t` non dipende da nessun assioma. Il termine è il termine della @sec:cuho-bhk con i nomi di Lean.
:::

## Esercizi

::: solution exr:cuho-term-of-derivation
1. $\lambda x_1{:}p \to q.\lambda x_2{:}p \wedge r.\langle x_1(\operatorname{fst} x_2), \operatorname{snd} x_2 \rangle$, di tipo $(p \to q) \to p \wedge r \to q \wedge r$.
2. $\lambda x_1{:}p \vee q.\operatorname{case} x_1 \operatorname{of} \operatorname{inl} x_2 \Rightarrow \operatorname{inr}_q x_2 \mid \operatorname{inr} x_3 \Rightarrow \operatorname{inl}_p x_3$, di tipo $p \vee q \to q \vee p$.
3. $\lambda x_1{:}\neg(p \vee \neg p).x_1(\operatorname{inr}_p(\lambda x_2{:}p.x_1(\operatorname{inl}_{\neg p} x_2)))$, di tipo $\neg\neg(p \vee \neg p)$.
:::

::: solution exr:cuho-derivation-of-term
`cuho -derive` stampa le derivazioni con la conclusione di ogni regola dopo il suo nome e le premesse rientrate di un passo:

```text
→I 1  (p → q → r) → q → p → r
  →I 2  q → p → r
    →I 3  p → r
      →E  r
        →E  q → r
          [1]  p → q → r
          [3]  p
        [2]  q
```

```text
→I 1  (p → q) → p → q
  →I 2  p → q
    →E  q
      →E  p → q
        →I 3  (p → q) → p → q
          →I 4  p → q
            →E  q
              [3]  p → q
              [4]  p
        [1]  p → q
      →E  p
        →I 5  p → p
          [5]  p
        [2]  p
```

La seconda derivazione ha due deviazioni, una per ciascun redex. La regola ${\to}\mathrm{I}^{3}$ è la premessa principale dell'${\to}\mathrm{E}$ superiore con conclusione $p \to q$, e ${\to}\mathrm{I}^{5}$ è la premessa principale dell'${\to}\mathrm{E}$ con conclusione $p$. `cuho -normalize` elimina la prima, che produce la nuova deviazione $(\lambda b{:}p.f b)((\lambda c{:}p.c) a)$; in tutto servono tre passi del tipo $\to$. La forma normale è $\lambda f{:}p \to q.\lambda a{:}p.f a$.
:::

::: solution exr:cuho-three-p
1. $\lambda x{:}p.\lambda y{:}p.x$ e $\lambda x{:}p.\lambda y{:}p.y$. Come nel @chk:cuho-correspondence, un termine chiuso in forma normale di questo tipo è formato da due $\lambda$ attorno a una variabile. Quindi ci sono due derivazioni in forma normale: l'ipotesi $p$ è scaricata dalla regola ${\to}\mathrm{I}$ inferiore oppure da quella superiore.
2. I termini $\lambda f{:}p \to p.\lambda x{:}p.f^n x$, con $n$ applicazioni di $f$, e $\lambda f{:}p \to p.f$ sono chiusi e normali, e sono tutti diversi tra loro. Per il @lem:stlc-closed-normal, con il tipo base $p$ al posto di $o$, questi sono tutti i termini chiusi in forma normale di quel tipo. Quindi $(p \to p) \to p \to p$ ha infinite derivazioni in forma normale, una per ogni numerale di Church.
:::

::: solution exr:cuho-de-morgan
1. I tre termini sono
$$ \lambda k{:}\neg(p \vee q).\langle \lambda x{:}p.k(\operatorname{inl}_q x), \lambda y{:}q.k(\operatorname{inr}_p y) \rangle, $$
$$ \lambda h{:}\neg p \wedge \neg q.\lambda d{:}p \vee q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow \operatorname{fst} h\,x \mid \operatorname{inr} y \Rightarrow \operatorname{snd} h\,y, $$
$$ \lambda d{:}\neg p \vee \neg q.\lambda c{:}p \wedge q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow x(\operatorname{fst} c) \mid \operatorname{inr} y \Rightarrow y(\operatorname{snd} c). $$
2. Prendi una radice $w_0$ con $V(w_0) = \emptyset$ e due mondi $w_1$ e $w_2$ sopra di essa, con $V(w_1) = \{p\}$ e $V(w_2) = \{q\}$. Nessun mondo forza $p \wedge q$, quindi ogni mondo forza $\neg(p \wedge q)$. Il mondo $w_0$ non forza $\neg p$, a causa di $w_1$, e non forza $\neg q$, a causa di $w_2$. Quindi $w_0 \nVdash \neg p \vee \neg q$, e $w_0$ non forza l'implicazione. `cuho -kripke` stampa questo modello.
:::

::: solution exr:cuho-remove-detour
1. $M$ ha tipo $q \vee (p \to p)$. `cuho -derive` stampa la derivazione:

```text
→E  q ∨ (p → p)
  →I 1  ((p → p) ∨ q → q ∨ (p → p)) → q ∨ (p → p)
    →E  q ∨ (p → p)
      [1]  (p → p) ∨ q → q ∨ (p → p)
      ∨I1  (p → p) ∨ q
        →I 2  p → p
          [2]  p
  →I 3  (p → p) ∨ q → q ∨ (p → p)
    ∨E 4,5  q ∨ (p → p)
      [3]  (p → p) ∨ q
      ∨I2  q ∨ (p → p)
        [4]  p → p
      ∨I1  q ∨ (p → p)
        [5]  q
```

2. La traccia ha tre passi:

```text
0  → detour   (λf:(p → p) ∨ q → q ∨ (p → p).f (inl[q] (λy:p.y))) (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v)
1  → detour   (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v) (inl[q] (λy:p.y))
2  ∨ detour   case inl[q] (λy:p.y) of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v
3  normal     inr[q] (λy:p.y)
```

Il primo passo mette al posto dell'ipotesi $[1]$ la derivazione della funzione, la ${\to}\mathrm{I}^{3}$. Il secondo passo mette al posto dell'ipotesi $[3]$ la derivazione ${\vee}\mathrm{I1}$ di $(p \to p) \vee q$, e ora la regola ${\vee}\mathrm{E}$ ha un'introduzione come premessa principale. Il terzo passo prende il ramo sinistro, con la derivazione di $p \to p$ al posto di $[4]$. La derivazione normale è l'ipotesi $[2]$ $p$, sotto di essa ${\to}\mathrm{I}^{2}$ con conclusione $p \to p$, e sotto ancora ${\vee}\mathrm{I2}$ con conclusione $q \vee (p \to p)$.
3. La forma normale $\operatorname{inr}_q(\lambda y{:}p.y)$ dimostra il lato destro, $p \to p$.
:::

::: solution exr:cuho-search-by-hand
Gli alberi di `cuho -inhabit` sono:

```text
⊢ ((p → q) → r) → q → r   λx1
  (p → q) → r ⊢ q → r   λx2
    (p → q) → r, q ⊢ r   try x1: x1 (λx3:p.x2)
      (p → q) → r, q ⊢ p → q   λx3
        (p → q) → r, p, q ⊢ q   try x2: x2
term: λx1:(p → q) → r.λx2:q.x1 (λx3:p.x2)
```

```text
⊢ ¬¬(¬¬p → p)   λx1
  ¬(¬¬p → p) ⊢ ⊥   try x1: x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
    ¬(¬¬p → p) ⊢ ¬¬p → p   λx2
      ¬(¬¬p → p), ¬¬p ⊢ p   try x2: abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3)))
        ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx3
          p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   try x2, then x1: x1 (λx4:¬¬p.x3)
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx4: fail
              p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬¬p → p   λx4
              p, ¬(¬¬p → p), ¬¬p ⊢ p   try x4, then x3: x3
                p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx5: fail
                  p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
term: λx1:¬(¬¬p → p).x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
```

Nel secondo albero, l'obiettivo $p, \neg(\neg\neg p \to p), \neg\neg p \vdash \bot$ è soddisfatto da $x_1$. La ricerca prova prima $x_2 : \neg\neg p$, che richiede $\neg p$. Questo obiettivo produce una $\lambda$ per $p$ e, poiché $p$ è già nell'insieme, il nuovo obiettivo è uguale a uno soprastante, quindi fallisce al passo 2. Lo stesso accade più in basso, dove la ricerca prova $x_4 : \neg\neg p$ per l'obiettivo $p$, e richiede $\neg p$. Questi sono gli unici fallimenti. Il termine si legge come segue. Sia $x_1$ una confutazione di $\neg\neg p \to p$. Una dimostrazione $x_3$ di $p$ fornisce la dimostrazione $\lambda x_4.x_3$ di $\neg\neg p \to p$, che contraddice $x_1$; quindi $\neg p$ vale. Poi da $x_2 : \neg\neg p$ si ottiene $\bot$, e $p$ con abort. Questo dimostra $\neg\neg p \to p$, che contraddice di nuovo $x_1$.
:::

::: solution exr:cuho-kripke-refute
Nei primi tre casi, prendi la radice $w_0$ con $V(w_0) = \emptyset$ e due mondi sopra di essa, $w_1$ con $V(w_1) = \{p\}$ e $w_2$ con $V(w_2) = \{q\}$. In ogni caso $w_0$ non forza la formula.

1. $w_0 \nVdash p \to q$, perché $w_1$ forza $p$ e non $q$, e $w_0 \nVdash q \to p$, a causa di $w_2$.
2. Nessun mondo forza $p \wedge q$, quindi ogni mondo forza $(p \wedge q) \to r$. Come nella parte 1, $w_0 \nVdash p \to r$ a causa di $w_1$, e $w_0 \nVdash q \to r$ a causa di $w_2$.
3. Ogni mondo ha $w_1$ o $w_2$ sopra di esso, quindi nessun mondo forza $\neg(p \vee q)$, e $w_0 \Vdash \neg\neg(p \vee q)$. Ma $w_2 \Vdash \neg p$, quindi $w_0 \nVdash \neg\neg p$, e $w_1 \Vdash \neg q$, quindi $w_0 \nVdash \neg\neg q$.
4. Prendi $w_0$ con due mondi sopra di esso, $w_1$ con $V(w_1) = \{p\}$ e $w_2$ con $V(w_2) = \emptyset$. Il mondo $w_2$ forza $\neg p$, quindi $w_0$ e $w_2$ non forzano $\neg\neg p$, e l'unico mondo che forza $\neg\neg p$ è $w_1$, che forza $p$. Quindi $w_0 \Vdash \neg\neg p \to p$. Ma $w_0 \nVdash p$, e $w_0 \nVdash \neg p$ a causa di $w_1$.

`cuho -kripke` stampa questi modelli.
:::

::: solution exr:cuho-disjunction-use
1. Se $\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$, allora per la @prop:cuho-disjunction si ha $\vdash_{\mathrm{i}} p \to q$ oppure $\vdash_{\mathrm{i}} q \to p$. Una derivazione intuizionistica è anche una derivazione classica, quindi una delle due sarebbe una tautologia. Ma $p \to q$ è falsa quando $p$ è vera e $q$ è falsa, e $q \to p$ è falsa nell'altro caso. Allo stesso modo, $\neg p$ è falsa quando $p$ è vera e $\neg\neg p$ è falsa quando $p$ è falsa, quindi $\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$.
2. No. La formula non è una disgiunzione, quindi la proprietà della disgiunzione non dice nulla al riguardo. La legge di Peirce e $\neg\neg p \to p$ richiedono la ricerca della @sec:cuho-inhabitation o un modello di Kripke, come il modello con due mondi della @sec:cuho-kripke.
:::

::: solution exr:cuho-twenty
1. Il modello per $(\neg q \to \neg p) \to p \to q$ è il modello del @chk:cuho-kripke, parte 2. Il modello per $((p \to q) \to q) \to (q \to p) \to p$ ha $w_0 \leq w_1$, con $V(w_0) = \emptyset$ e $V(w_1) = \{p\}$. Nessun mondo forza $q$, quindi entrambi i mondi forzano $q \to p$. Nessun mondo forza $p \to q$, poiché $w_1$ forza $p$ e non $q$, quindi entrambi i mondi forzano $(p \to q) \to q$. Ma $w_0 \nVdash p$.
2. In $\lambda x_1{:}\neg\neg\neg p.\lambda x_2{:}p.x_1(\lambda x_3{:}\neg p.x_3 x_2)$, l'applicazione $x_3 x_2$ ha tipo $\bot$, quindi $\lambda x_3{:}\neg p.x_3 x_2 : \neg\neg p$, e $x_1$ applicato a esso ha tipo $\bot$. Le due $\lambda$ danno $\neg\neg\neg p \to \neg p$. Nel termine
$$ \lambda x_1{:}\neg\neg p \to \neg\neg q.\lambda x_2{:}\neg(p \to q).x_2(\lambda x_3{:}p.\operatorname{abort}_q(x_1(\lambda x_4{:}\neg p.x_4 x_3)(\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)))), $$
il termine $\lambda x_4{:}\neg p.x_4 x_3$ ha tipo $\neg\neg p$, quindi $x_1$ applicato a esso ha tipo $\neg\neg q$. Il termine $\lambda x_5{:}p.x_4$ ha tipo $p \to q$, quindi $\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)$ ha tipo $\neg q$. L'applicazione del primo al secondo ha tipo $\bot$, l'abort dà $q$, e $\lambda x_3$ dà $p \to q$, che è l'argomento di $x_2$.
3. `cuho -inhabit` trova
$$ \lambda x_1{:}\neg((\neg p \to p) \to p).x_1(\lambda x_2{:}\neg p \to p.x_2(\lambda x_3{:}p.x_1(\lambda x_4{:}\neg p \to p.x_3))). $$
Sotto l'ipotesi $x_1$ che $(\neg p \to p) \to p$ sia confutata, una dimostrazione $x_3$ di $p$ dà la dimostrazione $\lambda x_4.x_3$ della formula e quindi una contraddizione; così vale $\neg p$, e $x_2$ la trasforma in $p$.
:::

::: solution exr:cuho-lean-terms
```lean
theorem syl' (p q r : Prop) : (p → q) ∧ (q → r) → p → r := fun h a => h.2 (h.1 a)
theorem orSwap (p q : Prop) : p ∨ q → q ∨ p := fun h => h.elim Or.inr Or.inl
theorem deMorgan1 (p q : Prop) : ¬(p ∨ q) → ¬p ∧ ¬q :=
  fun k => ⟨fun a => k (Or.inl a), fun b => k (Or.inr b)⟩
theorem deMorgan2 (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun d c => d.elim (fun n => n c.1) (fun n => n c.2)
theorem efq (p q : Prop) : p → ¬p → q := fun a n => absurd a n
theorem dne (p : Prop) : ¬¬p → p := fun h => Classical.byContradiction h
#print axioms syl'
#print axioms orSwap
#print axioms deMorgan1
#print axioms deMorgan2
#print axioms efq
#print axioms dne
```

`#print axioms` stampa che i primi cinque non dipendono da nessun assioma. Per `dne` stampa `[propext, Classical.choice, Quot.sound]`. La dimostrazione di `Classical.byContradiction` usa il terzo escluso, che Lean dimostra da `Classical.choice`, come dice la @sec:cuho-classical. Un assioma serve: il tipo $\neg\neg p \to p$ non ha nessun termine chiuso nel λ-calcolo di questo capitolo, come mostrano la ricerca e il modello con due mondi.
:::

::: solution exr:cuho-negative-compute
1. $(p \wedge \neg q)^{\mathrm{N}} = \neg\neg p \wedge \neg\neg\neg q$, $(\neg\neg p \to p)^{\mathrm{N}} = \neg\neg\neg\neg p \to \neg\neg p$ e $(p \vee \neg p)^{\mathrm{N}} = \neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$.
2. $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_1(\lambda x_3{:}\neg\neg p.x_3 x_2)$. Qui $x_3 x_2 : \bot$, quindi l'argomento di $x_1$ ha tipo $\neg\neg\neg p$.
3. Dopo le due $\lambda$, l'obiettivo è $\bot$, con $x_1 : \neg\neg\neg\neg p$ e $x_2 : \neg p$. La ricerca prova prima la variabile più recente, e $x_2$ ha un cammino verso $\bot$ che richiede $p$. Per l'obiettivo $p$, i cammini di $x_2$ e $x_1$ terminano in $\bot$, quindi la ricerca prova gli abort, prima $x_2$. Il cammino di $x_2$ richiede di nuovo $p$, un obiettivo che si ripete, e fallisce. Il cammino di $x_1$ richiede $\neg\neg\neg p$, e la ricerca lì ha successo: costruisce $\lambda x_3$, applica $x_3$, che richiede $\neg p$, e costruisce $\lambda x_4$. All'obiettivo $\bot$ con $x_4 : p$ prova prima $x_3 : \neg\neg p$, che fallisce per un obiettivo ripetuto, e poi $x_2$ con argomento $x_4$. Il termine è $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$. La ricerca restituisce il primo termine che trova, quindi non prova mai $x_1$ per l'obiettivo $\bot$.
:::

::: solution exr:cuho-stable-facts
1. $\lambda k{:}\neg\neg(C \wedge D).\lambda n{:}\neg C.k(\lambda x{:}C \wedge D.n(\operatorname{fst} x))$.
2. $\lambda k{:}\neg\neg(C \to D).\lambda c{:}C.\lambda n{:}\neg D.k(\lambda f{:}C \to D.n(f c))$.
3. $\lambda h{:}\neg\neg C \wedge \neg\neg D.\lambda n{:}\neg(C \wedge D).\operatorname{fst} h(\lambda c{:}C.\operatorname{snd} h(\lambda d{:}D.n \langle c, d \rangle))$.

In ogni termine, l'applicazione più interna ha tipo $\bot$. Per $C = p$ e $D = q$, `TypeOf` controlla i tre termini.
:::

::: solution exr:cuho-glue
1. Per induzione su $A$. I casi delle variabili, $\bot$, $\wedge$ e $\vee$ guardano solo il mondo $v$, oppure seguono dall'ipotesi induttiva. Per $A \to B$, i mondi $u \geq v$ di $K$ sono tutti in $K_w$, poiché $u \geq v \geq w$, e sono i mondi $u \geq v$ di $K_w$. Quindi il punto della definizione su $\to$ pone la stessa domanda in entrambi i modelli, e l'ipotesi induttiva dà le stesse risposte per $A$ e $B$.
2. Per il @thm:cuho-kripke-complete esiste un modello finito con un mondo $w_1 \nVdash A$, e per la parte 1 il modello $K_{w_1}$ è finito, ha radice $w_1$, e $w_1 \nVdash A$ in esso. Questo è $K_1$, e $K_2$ si ottiene nello stesso modo. Sia $K$ il modello con i mondi di $K_1$, quelli di $K_2$ e $r$, con gli ordini di $K_1$ e $K_2$, e con $r \leq u$ per ogni mondo $u$. Questo è un ordine parziale, e $V$ è monotona, poiché $V(r)$ è vuoto. I mondi sopra $r_1$ in $K$ sono quelli di $K_1$, quindi per la parte 1, $r_1 \nVdash A$ in $K$. Se $r \Vdash A$, allora $r_1 \Vdash A$ per il @lem:cuho-persistence, il che è falso. Quindi $r \nVdash A$, nello stesso modo $r \nVdash B$, e dunque $r \nVdash A \vee B$.
3. Per la @prop:cuho-kripke-sound, ogni mondo di ogni modello forza una formula derivabile. Quindi $\nvdash_{\mathrm{i}} A \vee B$. Questo dimostra la @prop:cuho-disjunction nella forma: se $\vdash_{\mathrm{i}} A \vee B$, allora $\vdash_{\mathrm{i}} A$ oppure $\vdash_{\mathrm{i}} B$.
:::

::: solution exr:cuho-unravel
1. Una sequenza in $T$ è una catena $w_0 < \dots < w_k$ di mondi distinti, quindi $k < |W|$, e $T$ è finita. La relazione «è un prefisso di» è un ordine parziale. Le sequenze sotto una data sequenza sono i suoi prefissi, che formano una catena, e $(w)$ è un prefisso di ogni sequenza, quindi l'ordine è un albero con radice $(w)$. Se $s$ è un prefisso di $s'$, l'ultimo mondo di $s$ sta sotto l'ultimo mondo di $s'$ o coincide con esso, quindi la funzione $V$ di $T$ è monotona.
2. Per induzione su $A$. Sia $s$ una sequenza con ultimo mondo $u$. I casi diversi da $\to$ sono diretti. Sia $u \Vdash A \to B$ in $K$, e sia $s' \geq s$ una sequenza che forza $A$ in $T$. L'ultimo mondo $u'$ di $s'$ è $\geq u$ e forza $A$ per l'ipotesi induttiva, quindi forza $B$, e $s' \Vdash B$. Viceversa, sia $s \Vdash A \to B$ in $T$, e sia $v \geq u$ un mondo che forza $A$ in $K$. Se $v = u$, prendi $s' = s$; altrimenti $u < v$, e $s'$ è $s$ seguita da $v$. In entrambi i casi $s' \geq s$ e $s'$ forza $A$ per l'ipotesi induttiva, quindi $s' \Vdash B$ e $v \Vdash B$.
3. Se $w \nVdash A$ in $K$, allora $(w) \nVdash A$ in $T$ per la parte 2, e $T$ è un albero finito.
:::

::: solution exr:cuho-glivenko
1. Per induzione su $A$. L'unico mondo $v \geq w$ è $w$, quindi $w \Vdash B \to C$ vale se e solo se $w \Vdash B$ implica $w \Vdash C$, che è la tavola di verità di $\to$. Gli altri casi sono le tavole di verità di $\wedge$ e $\vee$, e $\bot$ è falso.
2. Si parte da $w$ e, finché c'è un mondo strettamente sopra quello corrente, ci si sposta su di esso. I mondi lungo il cammino sono distinti, quindi il cammino si ferma dopo meno di $|W|$ passi, in un mondo massimale sopra $w$.
3. Supponiamo $\nvdash_{\mathrm{i}} \neg\neg A$. Per il @thm:cuho-kripke-complete qualche modello finito ha un mondo $w \nVdash \neg\neg A$, quindi qualche $v \geq w$ forza $\neg A$. Sia $u$ un mondo massimale sopra $v$. Allora $u \Vdash \neg A$ per persistenza, quindi $u \nVdash A$, e per la parte 1 la formula $A$ è falsa sotto la valutazione $V(u)$. Quindi $A$ non è una tautologia.
4. Per $A = \neg\neg p \to p$, Glivenko dà $\neg\neg(\neg\neg p \to p)$, e la traduzione è $\neg\neg\neg\neg p \to \neg\neg p$. Per $A = p \vee \neg p$, Glivenko dà $\neg\neg(p \vee \neg p)$, e la traduzione è $\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$. Glivenko mette una doppia negazione davanti alla formula intera, mentre la traduzione mette doppie negazioni sulle variabili e sulle disgiunzioni. Per la logica del primo ordine solo la traduzione funziona: per il teorema classico $\forall x.(P x \vee \neg P x)$, la formula $\neg\neg \forall x.(P x \vee \neg P x)$ non è derivabile nella logica intuizionistica, mentre la traduzione di Gödel e Gentzen si estende con $(\forall x.A)^{\mathrm{N}} = \forall x.A^{\mathrm{N}}$.
:::

::: solution exr:cuho-linear
1. Sia $w$ un mondo e supponiamo $w \nVdash p \to q$ e $w \nVdash q \to p$. Allora qualche $v \geq w$ forza $p$ e non $q$, e qualche $u \geq w$ forza $q$ e non $p$. L'ordine è lineare, quindi $v \leq u$ oppure $u \leq v$. Se $v \leq u$, allora $u \Vdash p$ per persistenza, che è falso. Se $u \leq v$, allora $v \Vdash q$, il che è falso. Quindi $w$ forza una delle due implicazioni.
2. Sia $w \nVdash \neg p$. Allora qualche $v \geq w$ forza $p$. Per ogni $u \geq w$, il modello ha un mondo $t$ sopra $u$ e $v$, e $t \Vdash p$ per persistenza, quindi $u \nVdash \neg p$. Nessun mondo sopra $w$ forza $\neg p$, e quindi $w \Vdash \neg\neg p$.
3. Il modello di sinistra è lineare e quindi diretto. Il modello centrale e quello di destra non sono lineari né diretti, poiché i loro due mondi superiori non hanno un mondo comune sopra di essi. Il modello centrale confuta $\neg p \vee \neg\neg p$, quindi per la parte 2 non può essere diretto.
:::

::: solution exr:cuho-howard1980
1. In ogni regola, $x$ è una variabile individuale e $t$ un termine del linguaggio:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \lambda x.M : \forall x.A}\ {\forall}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \forall x.A}{\Gamma \vdash M t : A[x := t]}\ {\forall}\mathrm{E} $$
$$ \dfrac{\Gamma \vdash M : A[x := t]}{\Gamma \vdash \langle t, M \rangle : \exists x.A}\ {\exists}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \exists x.A \quad \Gamma, y : A \vdash N : C}{\Gamma \vdash \operatorname{let} \langle x, y \rangle = M \operatorname{in} N : C}\ {\exists}\mathrm{E} $$
In ${\forall}\mathrm{I}$, $x$ non è libera nelle formule di $\Gamma$. In ${\exists}\mathrm{E}$, $x$ non è libera in $C$ né nelle formule di $\Gamma$. Queste sono le condizioni sulla variabile propria.
2. Le deviazioni sono $(\lambda x.M) t \to M[x := t]$, di tipo $\forall$, e $\operatorname{let} \langle x, y \rangle = \langle t, M \rangle \operatorname{in} N \to N[x := t][y := M]$, di tipo $\exists$. Un'eliminazione di un $\operatorname{let}$ dà una conversione di commutazione, come nel caso di case. Le dimostrazioni usano un lemma: se $\Gamma \vdash M : A$, allora $\Gamma[x := t] \vdash M[x := t] : A[x := t]$, dove $\Gamma[x := t]$ sostituisce $t$ a $x$ in ogni formula di $\Gamma$. Vale per induzione sulla derivazione, poiché ogni regola resta una regola dopo che $t$ è sostituito a $x$. Per $\forall$, $x$ non è libera in $\Gamma$, quindi la premessa $\Gamma \vdash M : A$ di ${\forall}\mathrm{I}$ e il lemma danno $\Gamma \vdash M[x := t] : A[x := t]$. Per $\exists$, il lemma applicato a $\Gamma, y : A \vdash N : C$ dà $\Gamma, y : A[x := t] \vdash N[x := t] : C$, poiché $x$ non è libera in $\Gamma$ né in $C$, e la @prop:stlc-substitution con $\Gamma \vdash M : A[x := t]$ dà $\Gamma \vdash N[x := t][y := M] : C$.
3. Una dimostrazione $M$ di $\forall x.A$ è una funzione che prende un termine $t$ e restituisce una dimostrazione di $A[x := t]$, e il tipo del risultato cambia con l'argomento. Questo è il tipo delle funzioni dipendenti, il tipo $\Pi$ del Capitolo 7. Una dimostrazione $\langle t, M \rangle$ di $\exists x.A$ è una coppia in cui il tipo $A[x := t]$ della seconda componente dipende dalla prima, il tipo $\Sigma$ del Capitolo 7. In Lean, `∀ x, A x` è un tipo $\Pi$, e il costruttore `Exists.intro` di `∃ x, A x` prende una tale coppia.
:::

::: solution exr:cuho-statman1979
Per una valutazione $v$ delle variabili legate in un'occorrenza $\varphi$, sia $\Delta_v$ l'insieme che contiene $t_p$ se $v(p)$ è vera e $f_p$ se $v(p)$ è falsa. Queste variabili includono le variabili libere di $\varphi$. Dimostriamo che $\varphi$ è vera rispetto a $v$ se e solo se $\Gamma, \Delta_v \vdash_{\mathrm{i}} a_\varphi$, per induzione su $\varphi$. Per $\varphi = \Phi$ l'insieme $\Delta_v$ è vuoto, e questa è la tesi.

Se $\varphi$ è vera sotto $v$: per una variabile $p$, $t_p \in \Delta_v$, e la formula $t_p \to a_\varphi$ dà $a_\varphi$; per $\neg p$ vale lo stesso con $f_p$. Per $\psi \wedge \chi$ e $\psi \vee \chi$, si usano l'ipotesi induttiva e le formule del caso. Per $\forall p.\psi$, $\psi$ è vera sotto $v$ con $p$ vera e con $p$ falsa, quindi l'ipotesi induttiva dà $\Gamma, \Delta_v, t_p \vdash a_\psi$ e $\Gamma, \Delta_v, f_p \vdash a_\psi$. Allora ${\to}\mathrm{I}$ dà $t_p \to a_\psi$ e $f_p \to a_\psi$, e la formula del caso dà $a_\varphi$. Per $\exists p.\psi$, una delle due basta.

Se $\Gamma, \Delta_v \vdash a_\varphi$: per il @thm:cuho-normalization esiste un termine in forma normale di $a_\varphi$. Il tipo è un atomo e non ci sono $\wedge$, $\vee$ né $\bot$, quindi per il @lem:cuho-normal-shape il termine è una spina $x\,N_1 \cdots N_k$, e il cammino nel tipo di $x$ termina in $a_\varphi$. Un cammino in un'implicazione termina nell'implicazione stessa o a destra di una delle sue frecce. L'atomo $a_\varphi$ è l'ultimo atomo solo nelle formule di $\Gamma$ per l'occorrenza $\varphi$, e compare nelle altre formule solo a sinistra di una freccia. Quindi $x$ è una delle formule per $\varphi$, e le $N_i$ sono i suoi argomenti. Se $\varphi = p$, allora $N_1$ è un termine di $t_p$. Nessuna formula di $\Gamma$ termina in $t_p$, quindi la testa di $N_1$ sta in $\Delta_v$, e $t_p \in \Delta_v$: $p$ è vera. Il caso $\neg p$ è analogo. Per $\wedge$ e $\vee$, gli argomenti danno termini di $a_\psi$, oppure di $a_\chi$, oppure di entrambi, e l'ipotesi induttiva si applica. Per $\forall p.\psi$, gli argomenti hanno tipi $t_p \to a_\psi$ e $f_p \to a_\psi$. Applicati a una nuova variabile, danno $\Gamma, \Delta_v, t_p \vdash a_\psi$ e $\Gamma, \Delta_v, f_p \vdash a_\psi$. Poiché $p$ è legata una volta sola, $\Delta_v$ non contiene né $t_p$ né $f_p$, quindi questi sono gli insiemi $\Delta$ delle due valutazioni che estendono $v$. L'ipotesi induttiva dice che $\psi$ è vera in entrambe, quindi $\varphi$ è vera. Il caso $\exists p.\psi$ è analogo con un solo argomento.

L'insieme $\Gamma$ contiene al massimo due formule per ogni occorrenza di una sottoformula, ciascuna con al massimo cinque atomi. Quindi la formula $C_1 \to \dots \to C_m \to a_\Phi$, con le formule $C_i$ di $\Gamma$, ha una dimensione lineare nella dimensione di $\Phi$. Questa formula è abitata se e solo se $\Phi$ è vera. Ogni formula booleana quantificata può essere portata nella forma dell'esercizio in tempo polinomiale, rinominando le variabili legate e spostando $\neg$ verso l'interno. La verità delle formule booleane quantificate è PSPACE-completa, quindi il problema dell'abitabilità per $\to$ è PSPACE-difficile.
:::
