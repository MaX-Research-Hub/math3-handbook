---
title: Riepilogo
source: content/F2-logic/11-incompleteness/summary.md
source_hash: "92e6cf36"
translator: agent
reviewed_by: ""
---

- Una numerazione di Gödel assegna a ogni simbolo, formula e derivazione di $\mathcal{L}_A$ un numero, tramite potenze di primi (@def:inc-godel-number). La codifica è iniettiva (@prop:inc-coding-injective), i programmi codificano e decodificano (@alg:inc-encode, @alg:inc-decode), e un programma verifica le derivazioni tramite i loro codici (@prop:inc-derivation-check).
- La funzione $\beta$ di Gödel codifica una successione finita con due numeri usando solo $+$ e $\cdot$ (@def:inc-beta, @thm:inc-beta, @alg:inc-beta). Con essa, le formule definiscono funzioni date per ricorsione.
- Una formula rappresenta una funzione in $\mathsf{Q}$ quando $\mathsf{Q}$ dimostra ciascuno dei suoi valori (@def:inc-representable). Ogni funzione calcolabile e ogni insieme decidibile è rappresentabile (@prop:inc-representability, enunciata qui e dimostrata in F5).
- Il lemma diagonale dà, per ogni $\psi(y)$, un enunciato $\sigma$ tale che $\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ (@thm:inc-diagonal).
- La verità in $\mathfrak{N}$ non è definibile in $\mathfrak{N}$ (@thm:inc-tarski).
- Primo teorema di incompletezza: una teoria coerente che contiene $\mathsf{Q}$ e ha un insieme decidibile di assiomi non dimostra il suo enunciato $G_T$, che è vero, e una teoria $\omega$-coerente non lo confuta (@thm:inc-first). La coerenza basta con l'enunciato di Rosser (@cor:inc-rosser).
- Secondo teorema di incompletezza: con le condizioni di derivabilità (@prop:inc-derivability-conditions), una teoria coerente che contiene $\mathsf{PA}$ e ha un insieme decidibile di assiomi non dimostra $\mathrm{Con}_T$ (@thm:inc-second).
- La dimostrabilità in una teoria coerente che contiene $\mathsf{Q}$ non è decidibile, e nemmeno la validità in $\mathcal{L}_A$ (@cor:inc-church).
