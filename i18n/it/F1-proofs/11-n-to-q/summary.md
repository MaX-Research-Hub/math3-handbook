---
title: Riepilogo
source: content/F1-proofs/11-n-to-q/summary.md
source_hash: "d46133d4"
translator: agent
reviewed_by: ""
---

- Un sistema di Peano è un insieme con un elemento iniziale $z$ e un passo iniettivo $s$, tale che $z$ non è un valore di $s$ e vale l'assioma di induzione (@def:peano-system). Ogni assioma è necessario: eliminandone uno si ottengono i sistemi dell'@ex:nq-not-peano.
- Il teorema di ricorsione (@thm:recursion-theorem) afferma che per ogni $a \in X$ e ogni $g \colon X \to X$ esiste un unico $f \colon \mathbb{N} \to X$ tale che $f(0) = a$ e $f(s(n)) = g(f(n))$. La sua dimostrazione prende l'insieme più piccolo di coppie che le due regole impongono e mostra che è il grafico di una funzione.
- L'addizione e la moltiplicazione su $\mathbb{N}$ derivano dal teorema di ricorsione: $m + s(n) = s(m + n)$ e $m \cdot s(n) = mn + m$ (@eq:nq-add, @eq:nq-mul). Le loro regole, come la commutatività e la legge di cancellazione, seguono per induzione (@prop:nat-add-comm, @prop:nq-add-cancel, @prop:nq-mul-rules). L'ordine $m \leq n$, che significa $n = m + k$, è un ordine totale senza numeri tra $m$ e $s(m)$ (@prop:nq-nat-order).
- Gli interi sono le classi di coppie $(a, b)$ di numeri naturali rispetto alla relazione $a + d = b + c$. Il prodotto $[(a, b)] \cdot [(c, d)] = [(ac + bd, ad + bc)]$ è ben definito (@prop:nq-int-mul) e $\mathbb{Z}$ è un anello commutativo senza divisori di zero e con un ordine totale (@prop:nq-int-rules). Meno per meno è più per questa definizione.
- I numeri razionali sono le classi di coppie in $\mathbb{Z} \times \mathbb{Z}^{*}$ rispetto alla relazione $ad = bc$ (@def:rat-pair). Le regole per le frazioni sono ben definite e $\mathbb{Q}$ è un campo ordinato (@prop:rat-pair-field-ops). Ogni razionale ha esattamente una coppia ai minimi termini (@prop:nq-lowest-terms) e il suo sviluppo decimale è periodico, per il principio dei cassetti (@prop:nq-decimal-repeats).
- L'insieme dei razionali il cui quadrato è minore di 2 è limitato superiormente. Non ha un elemento massimo e i suoi maggioranti non hanno un minimo, quindi non ha un estremo superiore in $\mathbb{Q}$ (@prop:rationals-gap). L'applicazione $N(b) = \frac{b^2 + 2}{2b}$ fornisce maggioranti razionali che convergono a $\sqrt2$.
- I numeri reali devono formare un campo ordinato completo che contiene $\mathbb{Q}$. N1 lo prende come assioma, e si può costruire da $\mathbb{Q}$ mediante tagli di Dedekind o classi di successioni di Cauchy. Ogni passo della catena $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$ aggiunge un'operazione o una proprietà e ne perde un'altra.
- In Lean, un tipo induttivo con i costruttori `zero` e `succ` è un sistema di Peano, una definizione ricorsiva è una funzione per pattern matching, e una dimostrazione per induzione è la tattica `induction`. Il `ℚ` di Mathlib memorizza ogni razionale ai minimi termini.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{N}$ | l'insieme dei numeri naturali 0, 1, 2, e così via | @sec:peano-axioms |
| $\mathbb{Z}$ | l'insieme degli interi ..., -2, -1, 0, 1, 2, e così via | @sec:integer-pairs |
| $\mathbb{Z}^{*}$ | l'insieme degli interi diversi da 0 | @sec:rationals |
| $\mathbb{Q}$ | il campo dei numeri razionali | @sec:rationals |
