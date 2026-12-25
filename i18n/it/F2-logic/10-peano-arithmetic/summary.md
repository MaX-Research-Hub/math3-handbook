---
title: Riepilogo
source: content/F2-logic/10-peano-arithmetic/summary.md
source_hash: "076b49b2"
translator: agent
reviewed_by: ""
---

- L'assioma di induzione di un sistema di Peano riguarda tutti i sottoinsiemi. La logica del primo ordine può enunciare l'induzione solo per gli insiemi definiti da formule, un assioma per ogni formula (@def:pa-induction-schema).
- L'aritmetica di Robinson $\mathsf{Q}$ ha otto assiomi su $0$, $S$, $+$, $\cdot$ e $<$ (@def:pa-robinson). Calcola con i numerali (@prop:pa-numerals), ma non dimostra leggi generali come $x + y = y + x$ (@prop:pa-q-not-commutative).
- L'aritmetica di Peano $\mathsf{PA}$ è $\mathsf{Q}$ con lo schema di induzione (@def:pa-peano-arithmetic). Dimostra le leggi dell'aritmetica e dell'ordine, il principio del minimo e la divisione con resto (@prop:pa-add-commutative, @prop:pa-order, @prop:pa-least-number, @prop:pa-division).
- $\mathsf{Q}$ decide ogni enunciato limitato (@prop:pa-delta-zero-absolute) e dimostra ogni enunciato $\Sigma_1$ vero. Una ricerca limitata calcola la verità di una formula limitata (@alg:pa-delta-zero).
- Ogni insieme di enunciati veri in $\mathfrak{N}$ ha un modello non standard numerabile (@thm:pa-nonstandard-exists). La sua parte standard è un segmento iniziale (@prop:pa-standard-initial) e il suo tipo d'ordine è $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$ (@thm:pa-order-type).
- Overspill: una formula vera per ogni elemento standard è vera anche per un elemento non standard (@thm:pa-overspill). Perciò la parte standard non è definibile (@prop:pa-standard-not-definable) ed esiste un elemento non standard divisibile per ogni numero standard (@prop:pa-divisible-element).
- L'aritmetica di Presburger, la teoria dell'addizione senza moltiplicazione, è completa e decidibile (@thm:pa-presburger-complete). La moltiplicazione non è definibile con l'addizione (@prop:pa-mul-not-definable).
- Il teorema di Goodstein e il teorema di Paris-Harrington sono veri in $\mathfrak{N}$ ma non dimostrabili in $\mathsf{PA}$ (@thm:pa-goodstein). Nessun modello non standard di $\mathsf{PA}$ ha operazioni calcolabili (@thm:pa-tennenbaum).
