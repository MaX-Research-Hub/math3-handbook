---
title: Note
source: content/G5-algebraic-topology/10-cup-products/notes.md
source_hash: "b2b4db36"
translator: agent
reviewed_by: ""
---

## Storia

Künneth calcolò i numeri di Betti di un prodotto di varietà nel 1923 [@kunneth1923] e la sua torsione nel 1924 [@kunneth1924], nella forma omologica del @thm:cup-kunneth. Il prodotto sulla coomologia arrivò solo dopo la coomologia. Alexander lo definì nel 1936 [@alexander1936], con un prodotto su quello che chiamò anello di connessione. L'articolo di Whitney del 1938 [@whitney1938b] diede la formula dell'@eq:cup-cup con facce anteriori e posteriori, il prodotto cap e il nome prodotto cup.

Hopf definì il suo invariante di applicazioni $S^3 \to S^2$ nel 1931 [@hopf1931], come numero di allacciamento delle controimmagini di due punti. Dimostrò che la sua applicazione ha invariante $1$, la prima applicazione tra sfere di dimensioni diverse non nullomotopa. La definizione con il quadrato cup in $C_f$ arrivò dopo i prodotti cup. Borsuk dimostrò il teorema sui punti antipodali nel 1933 [@borsuk1933], e osservò che la congettura era di Ulam. Stone e Tukey dimostrarono il teorema del panino con il prosciutto per misure in tutte le dimensioni nel 1942 [@stonetukey1942].

## Dove porta

Il Capitolo 11 accoppia il prodotto cup con il prodotto cap dell'@exr:cup-whitney1938b e dimostra la dualità di Poincaré. Lì il prodotto $H^k \times H^{n-k} \to H^n$ di una varietà chiusa orientabile è un accoppiamento perfetto, come mostra la @prop:cup-surfaces per $M_g$, e il prodotto cup diventa l'intersezione di cicli della @fig:cup-intersection. Su una varietà differenziabile il prodotto esterno di forme differenziali induce il prodotto cup con coefficienti reali [@bott1982].

In Mathlib [@mathlib2026], l'algebra esterna della @prop:cup-tn è `ExteriorAlgebra`, e la regola $\alpha_i^2 = 0$ è `ExteriorAlgebra.ι_sq_zero`, che l'@exr:cup-lean-square usa. La graduazione di $H^*(X; R)$ è un caso di `GradedAlgebra`, una decomposizione in somma diretta interna di un anello. Quella classe non ha una regola per i segni, quindi la commutatività graduata va enunciata a parte. La coomologia singolare e il prodotto cup, la formula di Künneth e i teoremi sugli spazi proiettivi, sulle applicazioni antipodali e sull'invariante di Hopf non sono ancora in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 3.2] tratta il prodotto cup come fa questo capitolo, e dimostra la formula di Künneth e la sua forma Tor nella Sezione 3.B. La sua Sezione 4.B tratta l'invariante di Hopf. Massey [@massey1991] definisce i prodotti con le catene cellulari, con molti calcoli su superfici e spazi proiettivi. Bott e Tu [@bott1982] costruiscono l'anello dalle forme differenziali, dove i prodotti sono i prodotti esterni di A2.
