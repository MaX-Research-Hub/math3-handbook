---
title: Congiunzione, disgiunzione e falsità
source: content/F7-type-theory/03-curry-howard/03-cuho-connectives.md
source_hash: "fa939877"
translator: agent
reviewed_by: ""
---

Questa sezione aggiunge gli altri connettivi alla corrispondenza. Lean scrive gli stessi termini con i nomi usati in F4.

## Le regole come costruttori di termini

Le regole di F2 (@def:pnd-rule) sono quelle della @fig:pnd-rule-chart, e le regole di tipizzazione dei prodotti e delle somme sono quelle della @sec:stlc-rules. Se scriviamo $A \wedge B$ per $A \times B$ e $A \vee B$ per $A + B$, allora ogni regola logica è una regola di tipizzazione da cui sono cancellati i termini:

| Regola di F2 | Termine della conclusione | Le premesse danno |
| --- | --- | --- |
| ipotesi $A$ con etichetta $n$ | $x_n$ | |
| ${\to}\mathrm{I}^{n}$ | $\lambda x_n{:}A.M$ | $M : B$ |
| ${\to}\mathrm{E}$ | $M N$ | $M : A \to B$, $N : A$ |
| ${\wedge}\mathrm{I}$ | $\langle M, N \rangle$ | $M : A$, $N : B$ |
| ${\wedge}\mathrm{E}$, sinistra | $\operatorname{fst} M$ | $M : A \wedge B$ |
| ${\wedge}\mathrm{E}$, destra | $\operatorname{snd} M$ | $M : A \wedge B$ |
| ${\vee}\mathrm{I}$, sinistra | $\operatorname{inl}_B M$ | $M : A$ |
| ${\vee}\mathrm{I}$, destra | $\operatorname{inr}_A M$ | $M : B$ |
| ${\vee}\mathrm{E}^{m,n}$ | $\operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2$ | $M : A \vee B$, $N_1 : C$, $N_2 : C$ |
| ${\bot}\mathrm{E}$ | $\operatorname{abort}_A M$ | $M : \bot$ |
| RAA | nessuno | |

La regola ${\vee}\mathrm{E}$ scarica due insiemi di ipotesi. Nella derivazione del primo $C$ scarica quelle di $A$ con etichetta $m$, e nella derivazione del secondo quelle di $B$ con etichetta $n$. Il termine case lega due variabili nello stesso modo, $x_m$ in $N_1$ e $x_n$ in $N_2$.

Il tipo $\bot$ non ha una regola di introduzione e nessuna riduzione lo riguarda. È il tipo vuoto. Il termine $\operatorname{abort}_A M$ dice che una dimostrazione $M$ di $\bot$ può essere trasformata in una dimostrazione di qualsiasi formula $A$. Poiché $\bot$ non ha termini chiusi, come dimostra la @sec:cuho-normalization, nel contesto vuoto non accade mai.

La RAA non ha un costruttore di termini. Nessun termine del calcolo con tipi semplici ha tipo $\neg\neg p \to p$, e la @sec:cuho-inhabitation e la @sec:cuho-kripke lo dimostrano in due modi.

## I casi della dimostrazione

La dimostrazione della @prop:cuho-proof-to-term nella @sec:cuho-correspondence ha dato i casi dell'implicazione. I nuovi casi seguono la tabella, e ne presentiamo due.

Se $D$ termina con ${\vee}\mathrm{E}^{m,n}$, le derivazioni delle premesse $D_0$ di $A \vee B$, $D_1$ di $C$ e $D_2$ di $C$ danno i termini $M$, $N_1$ e $N_2$ per ipotesi induttiva. Le ipotesi aperte di $D_1$ con etichetta $m$ hanno formula $A$, quindi $N_1$ ha tipo $C$ nel contesto $\Delta, x_m : A$, e $N_2$ allo stesso modo in $\Delta, x_n : B$. l'indebolimento e la regola di tipizzazione per case danno $\Delta \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2 : C$. Nella direzione opposta, un termine case diventa la regola ${\vee}\mathrm{E}$ con le etichette delle sue due variabili legate.

Se $D$ termina con ${\bot}\mathrm{E}$ con conclusione $A$, la derivazione della premessa $\bot$ dà $\Delta \vdash M : \bot$, e la regola ${\bot}\mathrm{E}$ per termini dà $\Delta \vdash \operatorname{abort}_A M : A$. I casi di ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$ e ${\vee}\mathrm{I}$ non scaricano ipotesi e procedono come il caso di ${\to}\mathrm{E}$. Quindi la @prop:cuho-proof-to-term e il @thm:cuho-curry-howard valgono per tutti i connettivi.

## Tre estrazioni

Il pacchetto di F2 scrive le regole come `andI`, `andE1`, `andE2`, `orI1`, `orI2`, `orE` e `botE`, e `Extract` ha un caso per ciascuna. Ecco tre derivazioni in quel formato e i termini che `Extract` ne ricava:

```text
(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q})
  (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))
λx1:p ∨ q.case x1 of inl x2 ⇒ inr[q] x2 | inr x3 ⇒ inl[p] x3 : p ∨ q → q ∨ p

(impI 1 {((p → q) ∧ (q → r)) → (p → r)} (impI 2 {p → r} (impE {r}
  (andE2 {q → r} (hyp 1 {(p → q) ∧ (q → r)}))
  (impE {q} (andE1 {p → q} (hyp 1 {(p → q) ∧ (q → r)})) (hyp 2 {p})))))
λx1:(p → q) ∧ (q → r).λx2:p.snd x1 (fst x1 x2) : (p → q) ∧ (q → r) → p → r

(impI 1 {p → (¬p → q)} (impI 2 {¬p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 1 {p})))))
λx1:p.λx2:¬p.abort[q] (x2 x1) : p → ¬p → q
```

Il primo è lo scambio del Capitolo 2 su una somma, con le etichette $2$ e $3$ di ${\vee}\mathrm{E}$ come nomi delle variabili legate. Il secondo si legge così: data una coppia $x_1$ formata da una dimostrazione di $p \to q$ e una dimostrazione di $q \to r$, e una dimostrazione $x_2$ di $p$, applica la prima componente a $x_2$ e la seconda al risultato. Il terzo è la regola ex falso quodlibet di F2 come termine: $x_2$ applicato a $x_1$ è una dimostrazione di $\bot$, e abort la trasforma in una dimostrazione di $q$.

## Gli stessi termini in Lean

F4 ha letto le proposizioni come tipi (@def:typ-propositions-as-types) e ha conservato ogni dimostrazione come un termine (@def:tac-proof-term). In Lean, `A ∧ B` è la struttura `And A B` con il costruttore `And.intro` e le proiezioni `And.left` e `And.right`, scritte `h.1` e `h.2`. La disgiunzione `A ∨ B` è `Or A B` con i costruttori `Or.inl` e `Or.inr` e l'eliminatore `Or.elim`. La proposizione `False` non ha costruttore e ha l'eliminatore `False.elim`, e `¬A` è definita come `A → False`. I comandi

```lean
#check @And.intro
#check @Or.elim
#check @False.elim
#check @absurd
```

stampano i tipi di questi costruttori:

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
@False.elim : {C : Sort u_1} → False → C
@absurd : {a : Prop} → {b : Sort u_1} → a → ¬a → b
```

`Or.elim h f g` è il termine case con i due rami dati come funzioni, e `absurd a na` è il termine $\operatorname{abort}_B(na\,a)$ della terza estrazione. I tre termini qui sopra, e il termine di $\neg\neg(A \vee \neg A)$ della @sec:cuho-bhk, sono termini Lean con questi nomi:

```lean
variable (A B C : Prop)
example : A ∨ B → B ∨ A := fun h => h.elim (fun a => Or.inr a) (fun b => Or.inl b)
example : (A → B) ∧ (B → C) → A → C := fun h a => h.2 (h.1 a)
example : A → ¬A → B := fun a na => absurd a na
example : ¬¬(A ∨ ¬A) := fun k => k (Or.inr (fun a => k (Or.inl a)))
```

Lean verifica ciascuno di essi. Non richiede i tipi sui legatori, che ricava dal tipo dopo i due punti, né su `Or.inl` e `Or.inr`, perché ricava la metà mancante della somma dal tipo atteso.

I tipi `And`, `Or` e `False` non sono integrati in Lean. Sono tipi induttivi, definiti nella libreria con i mezzi del Capitolo 8, e i loro eliminatori sono i ricursori di quel capitolo. Un teorema conserva il suo termine, e `#print` lo mostra. Per `theorem syl : (A → B) → (B → C) → A → C := fun f g a => g (f a)`, `#print syl` dà `fun A B C f g a => g (f a)`, e `#print axioms syl` dice che non dipende da nessun assioma.

::: check chk:cuho-connectives
1. Dai il termine di prova della derivazione `(impI 1 {(p ∧ q) → p} (andE1 {p} (hyp 1 {p ∧ q})))`.
2. Dai un termine chiuso di tipo $(p \vee q \to r) \to (p \to r) \wedge (q \to r)$.
3. In Lean, quale tra `h.1`, `Or.inl`, `False.elim` useresti per il ${\vee}\mathrm{I}$ sinistro, e quale per ${\bot}\mathrm{E}$?
:::
