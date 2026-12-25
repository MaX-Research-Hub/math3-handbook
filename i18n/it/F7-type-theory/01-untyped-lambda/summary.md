---
title: Riepilogo
source: content/F7-type-theory/01-untyped-lambda/summary.md
source_hash: "f6d426c1"
translator: agent
reviewed_by: ""
---

- La scrittura $\lambda x.M$ di Church indica la funzione che in $x$ vale $M$, e $F A$ applica $F$ ad $A$ (@sec:ulc-rules). Una funzione di più argomenti è una funzione di un solo argomento i cui valori sono funzioni. Il calcolo puro conserva solo variabili, applicazione e $\lambda$, e la sua unica regola di calcolo, β, mette l'argomento al posto della variabile legata.
- I λ-termini puri sono alberi formati da variabili mediante applicazione e astrazione (@def:ulc-term, @fig:ulc-tree). $\operatorname{FV}(M)$ è l'insieme delle variabili libere di $M$ (@def:ulc-free-variables). I termini che differiscono solo per i nomi delle loro variabili legate sono α-equivalenti e si trattano come uguali (@def:ulc-alpha, @prop:ulc-alpha).
- La sostituzione $M[x := N]$ sostituisce le occorrenze libere di $x$ con $N$ e rinomina una $\lambda$ che catturerebbe una variabile libera di $N$ (@def:ulc-substitution, @fig:ulc-capture). Due sostituzioni si possono scambiare grazie al lemma di sostituzione quando $x \notin \operatorname{FV}(L)$ (@thm:ulc-substitution-lemma).
- Con gli indici di de Bruijn una variabile legata è il numero di nodi $\lambda$ che la separano dal suo legatore (@def:ulc-de-bruijn, @fig:ulc-de-bruijn). Lo spostamento e la sostituzione sugli indici non richiedono di rinominare nulla (@def:ulc-shift, @alg:ulc-subst, @prop:ulc-shift). Due termini sono α-equivalenti esattamente quando le loro traduzioni sono uguali, e la sostituzione commuta con la traduzione (@alg:ulc-parse, @thm:ulc-de-bruijn). Il kernel di Lean conserva le variabili legate in questo modo.
- La β-riduzione contrae $(\lambda x.M) N$ in $M[x := N]$ ovunque in un termine, e la η-riduzione contrae $\lambda x.M x$ in $M$ quando $x \notin \operatorname{FV}(M)$ (@def:ulc-beta-eta). Un termine è debolmente normalizzante se ha una forma normale e fortemente normalizzante se non ammette riduzioni infinite (@def:ulc-normalizing). $\Omega$ non ha forma normale, mentre $(\lambda x.y)\,\Omega$ ha una forma normale e una riduzione infinita (@prop:ulc-omega, @fig:ulc-omega).
- Una relazione è confluente quando i suoi passi in sequenza hanno la proprietà del rombo (@def:ulc-confluent). I passi β non hanno la proprietà del rombo, nemmeno ammettendo zero passi (@prop:ulc-diamond-fails, @fig:ulc-diamond). La riduzione parallela ce l'ha (@def:ulc-parallel, @lem:ulc-parallel), poiché ogni ridotto parallelo di $M$ raggiunge lo sviluppo completo $M^*$ in un solo passo parallelo (@def:ulc-development, @thm:ulc-triangle, @fig:ulc-development, @fig:ulc-triangle). Con il lemma del mosaico (@lem:ulc-tiling) questo dimostra il teorema di Church-Rosser (@thm:ulc-church-rosser). Quindi un termine ha al massimo una forma normale e il calcolo è coerente (@prop:ulc-unique-normal-form). Anche η è confluente (@prop:ulc-eta-confluent).
- L'ordine normale contrae il redex più a sinistra, mentre l'ordine applicativo contrae quello più a sinistra e più interno (@alg:ulc-reduce, @fig:ulc-strategies). L'ordine normale raggiunge la forma normale ogni volta che esiste (@thm:ulc-normalization), mentre l'ordine applicativo può girare all'infinito su un argomento che la funzione cancella. Il `whnf` di Lean si ferma alla forma normale debole di testa, e `#reduce` prosegue fino alla forma normale.
- Il calcolo non tipato calcola ogni funzione calcolabile, con i numerali di Church e il combinatore di punto fisso $Y$. Quindi alcuni termini non hanno forma normale, e una logica costruita sul calcolo, come il sistema di Church del 1932, è incoerente (vedi la sezione di collegamento alla fine di questo capitolo). I tipi, dal Capitolo 2 in poi, sono la cura.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{FV}(M)$ | l'insieme delle variabili libere di un λ-termine | @sec:ulc-terms |
| $M[x := N]$ | il termine $M$ con $N$ posto al posto delle occorrenze libere di $x$, rinominando le variabili legate per evitare catture | @sec:ulc-substitution |
| $\ulcorner M \urcorner$ | la traduzione di un termine con nomi negli indici di de Bruijn | @sec:ulc-de-bruijn |
| $\mathrm{shift}^d_c(M)$ | il termine con $d$ aggiunto a ogni indice di $M$ che è almeno $c$ | @sec:ulc-de-bruijn |
| $M \to_\beta N$ | un passo β-riduzione | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\beta N$ | β-riduzione in zero o più passi | @sec:ulc-beta-eta |
| $M \to_\eta N$ | un passo di η-riduzione | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\eta N$ | η-riduzione in zero o più passi | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_{\beta\eta} N$ | βη-riduzione in zero o più passi | @sec:ulc-beta-eta |
| $\mathrm{SN}$ | l'insieme dei termini fortemente normalizzanti | @sec:ulc-beta-eta |
| $\nu(M)$ | la lunghezza della riduzione più lunga di un termine fortemente normalizzante | @sec:ulc-beta-eta |
| $M \Rightarrow N$ | riduzione parallela, un insieme qualsiasi di redex contratti insieme | @sec:ulc-confluence |
| $M^*$ | lo sviluppo completo di $M$, con ogni redex di $M$ contratto | @sec:ulc-confluence |
