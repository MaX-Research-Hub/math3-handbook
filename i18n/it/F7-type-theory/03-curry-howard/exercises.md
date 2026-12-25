---
title: Esercizi
source: content/F7-type-theory/03-curry-howard/exercises.md
source_hash: "09a78864"
translator: agent
reviewed_by: ""
---

::: exercise exr:cuho-term-of-derivation {level=1}
Scrivi i termini di prova di queste derivazioni nel formato di testo di F2, con l'@alg:cuho-extract, e dai il tipo di ogni termine. Controlla le tue risposte con `cuho -extract`.

1. `(impI 1 {(p → q) → ((p ∧ r) → (q ∧ r))} (impI 2 {(p ∧ r) → (q ∧ r)} (andI {q ∧ r} (impE {q} (hyp 1 {p → q}) (andE1 {p} (hyp 2 {p ∧ r}))) (andE2 {r} (hyp 2 {p ∧ r})))))`
2. `(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q}) (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))`
3. `(impI 1 {¬¬(p ∨ ¬p)} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI2 {p ∨ ¬p} (impI 2 {¬p} (impE {⊥} (hyp 1 {¬(p ∨ ¬p)}) (orI1 {p ∨ ¬p} (hyp 2 {p})))))))`
:::

::: exercise exr:cuho-derivation-of-term {level=1}
Disegna le derivazioni di questi termini chiusi, con un'etichetta su ogni ipotesi e sulla regola che la scarica.

1. $\lambda x{:}p \to q \to r.\lambda y{:}q.\lambda z{:}p.x z y$
2. $\lambda f{:}p \to q.\lambda a{:}p.(\lambda g{:}p \to q.\lambda b{:}p.g b) f ((\lambda c{:}p.c) a)$

Il secondo termine ha redex. Trova le deviazioni che essi creano nella sua derivazione e scrivi la sua forma normale.
:::

::: exercise exr:cuho-three-p {level=1}
1. Elenca i termini chiusi in forma normale del tipo $p \to p \to p$. Quante derivazioni in forma normale ha la formula, a meno dei nomi delle etichette?
2. Dimostra che il tipo $(p \to p) \to p \to p$ ha infiniti termini chiusi in forma normale. Quale lemma del Capitolo 2 li elenca?
:::

::: exercise exr:cuho-de-morgan {level=2}
1. Trova termini chiusi dei tipi $\neg(p \vee q) \to \neg p \wedge \neg q$, $\neg p \wedge \neg q \to \neg(p \vee q)$ e $\neg p \vee \neg q \to \neg(p \wedge q)$.
2. Trova un modello di Kripke con tre mondi che confuti $\neg(p \wedge q) \to \neg p \vee \neg q$. Controllalo con `cuho -kripke`.
:::

::: exercise exr:cuho-remove-detour {level=2}
Sia $M$ il termine
$$ \begin{aligned} &(\lambda f{:}(p \to p) \vee q \to q \vee (p \to p).f(\operatorname{inl}_q(\lambda y{:}p.y))) \\ &\quad (\lambda s{:}(p \to p) \vee q.\operatorname{case} s \operatorname{of} \operatorname{inl} u \Rightarrow \operatorname{inr}_q u \mid \operatorname{inr} v \Rightarrow \operatorname{inl}_{p \to p} v). \end{aligned} $$

1. Trova il tipo di $M$ e disegna la sua derivazione.
2. Normalizza $M$ con l'@alg:cuho-normalize. Indica il tipo di ogni deviazione e la derivazione dopo ogni passo.
3. Quale lato della disgiunzione dimostra la forma normale? Controlla la traccia con `cuho -normalize`.
:::

::: exercise exr:cuho-search-by-hand {level=2}
Esegui a mano l'@alg:cuho-inhabit su $((p \to q) \to r) \to q \to r$ e su $\neg\neg(\neg\neg p \to p)$. Disegna i due alberi di ricerca, dai i termini e confrontali con l'uscita di `cuho -inhabit`. Nel secondo albero, quali obiettivi falliscono e perché?
:::

::: exercise exr:cuho-kripke-refute {level=2}
Per ogni formula trova un modello di Kripke che la confuti e indica quale mondo non la forza.

1. $(p \to q) \vee (q \to p)$
2. $((p \wedge q) \to r) \to (p \to r) \vee (q \to r)$
3. $\neg\neg(p \vee q) \to \neg\neg p \vee \neg\neg q$
4. $(\neg\neg p \to p) \to p \vee \neg p$

Controlla ogni modello con `cuho -kripke`.
:::

::: exercise exr:cuho-disjunction-use {level=2}
1. Usa la @prop:cuho-disjunction e le tavole di verità per dimostrare che $\nvdash_{\mathrm{i}} (p \to q) \vee (q \to p)$ e $\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$, benché entrambe le formule siano tautologie classiche.
2. Lo stesso argomento può dimostrare che $\nvdash_{\mathrm{i}} \neg\neg p \to p$? Quale metodo di questo capitolo lo dimostra?
:::

::: exercise exr:cuho-twenty {level=2 compute=true}
Esegui `cuho -twenty`, che stampa un termine o un contromodello per ciascuna di venti formule.

1. Controlla a mano che i contromodelli di $(\neg q \to \neg p) \to p \to q$ e $((p \to q) \to q) \to (q \to p) \to p$ le confutino.
2. Controlla a mano che i termini di $\neg\neg\neg p \to \neg p$ e $(\neg\neg p \to \neg\neg q) \to \neg\neg(p \to q)$ abbiano questi tipi.
3. Ognuna delle cinque formule senza un termine è una tautologia classica. Dimostra che la sua doppia negazione è abitata, nel caso di $(\neg p \to p) \to p$, con un termine o con `cuho -inhabit`.
:::

::: exercise exr:cuho-lean-terms {level=2 lean=true}
In Lean, dimostra queste proposizioni con termini, non con tattiche. Usa `fun`, il costruttore anonimo `⟨_, _⟩`, `.1`, `.2`, `Or.inl`, `Or.inr`, `Or.elim` e `absurd`.

1. `(p → q) ∧ (q → r) → p → r`
2. `p ∨ q → q ∨ p`
3. `¬(p ∨ q) → ¬p ∧ ¬q` e `¬p ∨ ¬q → ¬(p ∧ q)`
4. `p → ¬p → q`

Usa `#print axioms` per controllare che nessuna dimostrazione usi un assioma. Poi dimostra `¬¬p → p` con `Classical.byContradiction` e di' che cosa stampa `#print axioms` in questo caso e perché.
:::

::: lean exr:cuho-lean-terms
:::

::: exercise exr:cuho-negative-compute {level=2 compute=true}
1. Calcola $(p \wedge \neg q)^{\mathrm{N}}$, $(\neg\neg p \to p)^{\mathrm{N}}$ e $(p \vee \neg p)^{\mathrm{N}}$ tramite la @def:cuho-negative e controllali con `Negative`.
2. Il termine di $(\neg\neg p \to p)^{\mathrm{N}}$ nella @sec:cuho-classical contiene un $\operatorname{abort}$. Trova un termine chiuso più breve dello stesso tipo senza $\operatorname{abort}$.
3. Perché la ricerca dell'@alg:cuho-inhabit trova prima il termine più lungo?
:::

::: exercise exr:cuho-stable-facts {level=2}
Trova termini chiusi di questi tipi, dove $C$ e $D$ sono formule. I primi due sono i fatti della dimostrazione del @lem:cuho-stable per i quali il testo non dà un termine.

1. $\neg\neg(C \wedge D) \to \neg\neg C$
2. $\neg\neg(C \to D) \to C \to \neg\neg D$
3. $\neg\neg C \wedge \neg\neg D \to \neg\neg(C \wedge D)$
:::

::: exercise exr:cuho-glue {level=3}
Questo esercizio dimostra la proprietà della disgiunzione (@prop:cuho-disjunction) con modelli di Kripke.

1. Sia $w$ un mondo di un modello di Kripke $K$ e sia $K_w$ il modello con i mondi $v \geq w$, l'ordine e la funzione $V$ di $K$. Dimostra che $v \Vdash A$ in $K_w$ se e solo se $v \Vdash A$ in $K$, per ogni mondo $v$ di $K_w$.
2. Supponiamo che $\nvdash_{\mathrm{i}} A$ e $\nvdash_{\mathrm{i}} B$. Prendi modelli finiti $K_1$ e $K_2$ con radici $r_1 \nVdash A$ e $r_2 \nVdash B$, usando la parte 1 e il @thm:cuho-kripke-complete. Costruisci un modello $K$ a partire dai due, senza mondi in comune, e una nuova radice $r$ sotto entrambi, con $V(r) = \emptyset$. Dimostra che $K$ è un modello di Kripke e che $r \nVdash A \vee B$.
3. Concludi che $\nvdash_{\mathrm{i}} A \vee B$.
:::

::: exercise exr:cuho-unravel {level=3}
Sia $K = (W, \leq, V)$ un modello di Kripke finito e $w \in W$. Sia $T$ l'insieme delle sequenze finite $(w_0, w_1, \dots, w_k)$ con $w_0 = w$ e $w_0 < w_1 < \dots < w_k$ in $K$. Ordina $T$ con la relazione «è un prefisso di» e a ogni sequenza assegna le variabili $V(w_k)$ del suo ultimo mondo.

1. Dimostra che $T$ è un modello di Kripke finito il cui ordine è un albero con radice $(w)$.
2. Dimostra che una sequenza forza $A$ in $T$ se e solo se il suo ultimo mondo forza $A$ in $K$.
3. Concludi che una formula con un contromodello finito ha un contromodello il cui ordine è un albero finito.
:::

::: exercise exr:cuho-glivenko {level=3}
1. Sia $w$ un mondo massimale di un modello di Kripke: nessun altro mondo sta sopra di esso. Dimostra che $w \Vdash A$ se e solo se $A$ è vera sotto la valutazione $V(w)$ di F2.
2. Dimostra che in un modello di Kripke finito ogni mondo ha un mondo massimale sopra di esso.
3. Dimostra il teorema di Glivenko: se $A$ è una tautologia classica, allora $\vdash_{\mathrm{i}} \neg\neg A$. Usa la parte 2 e il @thm:cuho-kripke-complete.
4. Per $A = \neg\neg p \to p$ e $A = p \vee \neg p$, confronta la formula $\neg\neg A$ del teorema di Glivenko con la traduzione $A^{\mathrm{N}}$ della @prop:cuho-double-negation.
:::

::: exercise exr:cuho-linear {level=3}
1. Dimostra che $(p \to q) \vee (q \to p)$ è forzata in ogni mondo di ogni modello di Kripke il cui ordine è lineare.
2. Chiamiamo *diretto* un modello di Kripke se due mondi qualsiasi sopra un mondo $w$ hanno un mondo comune sopra di essi. Dimostra che $\neg p \vee \neg\neg p$ è forzata in ogni mondo di un modello diretto.
3. Quali dei modelli della @fig:cuho-kripke sono lineari e quali sono diretti?
:::

::: exercise exr:cuho-howard1980 {level=4 source=howard1980}
Howard estese la corrispondenza alla logica del primo ordine. Aggiungi ai termini di prova l'astrazione $\lambda x.M$ su una variabile individuale $x$, l'applicazione $M t$ a un termine $t$ del linguaggio, la coppia $\langle t, M \rangle$ e $\operatorname{let} \langle x, y \rangle = M \operatorname{in} N$.

1. Scrivi regole di tipizzazione per questi termini che corrispondano alle regole di F2 per $\forall$ ed $\exists$ (@def:fnd-forall-rules, @def:fnd-exists-rules), con la condizione sulla variabile propria della @def:fnd-eigenvariable.
2. Trova le deviazioni dei tipi $\forall$ ed $\exists$ e i loro ridotti, e dimostra che i ridotti mantengono il tipo.
3. Nella regola per $M t$, il tipo del termine dipende dal termine $t$. Spiega perché ciò rende i tipi della logica del primo ordine tipi dipendenti nel senso del Capitolo 7.
:::

::: exercise exr:cuho-statman1979 {level=4 source=statman1979}
Questo esercizio mostra che il problema dell'abitabilità per $\to$ da solo è PSPACE-difficile. La dimostrazione di Statman codifica formule booleane quantificate; qui la riduzione è più semplice, ma dello stesso genere. Sia $\Phi$ una formula booleana quantificata chiusa in cui ogni variabile è legata una volta e in cui $\neg$ compare solo davanti a variabili. Per ogni variabile $p$, prendi due atomi $t_p$ e $f_p$, e per ogni occorrenza di una sottoformula $\varphi$ un atomo $a_\varphi$. Sia $\Gamma$ l'insieme di queste formule:

1. $t_p \to a_\varphi$ se $\varphi$ è $p$, e $f_p \to a_\varphi$ se $\varphi$ è $\neg p$;
2. $a_\psi \to a_\chi \to a_\varphi$ se $\varphi = \psi \wedge \chi$, e $a_\psi \to a_\varphi$ e $a_\chi \to a_\varphi$ se $\varphi = \psi \vee \chi$;
3. $(t_p \to a_\psi) \to (f_p \to a_\psi) \to a_\varphi$ se $\varphi = \forall p.\psi$;
4. $(t_p \to a_\psi) \to a_\varphi$ e $(f_p \to a_\psi) \to a_\varphi$ se $\varphi = \exists p.\psi$.

Dimostra che $\Phi$ è vera se e solo se $\Gamma \vdash_{\mathrm{i}} a_\Phi$. Procedi per induzione su $\varphi$ e la forma dei termini in forma normale (@lem:cuho-normal-shape), con un insieme $\Delta$ che contiene $t_p$ o $f_p$ per ogni variabile legata sopra $\varphi$. Concludi che il problema è PSPACE-difficile, poiché la verità delle formule booleane quantificate è PSPACE-completa.
:::
