---
title: Riepilogo
source: content/N3-real-analysis/05-continuous-maps/summary.md
source_hash: "6f1b58cd"
translator: agent
reviewed_by: ""
---

- Un'applicazione $f \colon X \to Y$ tra spazi metrici è continua in $x$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $d(f(x'), f(x)) < \varepsilon$ ogni volta che $d(x', x) < \delta$ (@def:mcont-continuous). Ciò vale esattamente quando $f$ manda ogni successione che converge a $x$ in una che converge a $f(x)$ (@prop:mcont-sequential), e le composizioni di applicazioni continue sono continue (@prop:mcont-composition). La distanza da un punto, le coordinate e la valutazione in un punto di $C[a, b]$ con $d_\infty$ sono continue. La valutazione non è continua per $d_1$ (@ex:mcont-evaluation).
- Un'applicazione è continua esattamente quando la controimmagine di ogni insieme aperto è aperta, ed esattamente quando la controimmagine di ogni insieme chiuso è chiusa (@thm:mcont-open-preimage). Quindi gli insiemi di livello di funzioni continue sono chiusi, e la continuità dipende solo dagli insiemi aperti (@cor:mcont-equivalent-metrics).
- Un omeomorfismo è una biiezione continua con inversa continua (@def:mcont-homeomorphism). L'intervallo $(-1, 1)$ è omeomorfo a $\mathbb{R}$ (@ex:mcont-line-homeomorphism), e l'applicazione $t \mapsto (\cos t, \sin t)$ da $[0, 2\pi)$ alla circonferenza è una biiezione continua la cui inversa non è continua (@ex:mcont-circle-bijection). Gli omeomorfismi conservano la convergenza, gli insiemi aperti, chiusi e densi, i punti isolati, la separabilità e la compattezza (@prop:mcont-topological), ma possono non conservare la completezza o la limitatezza.
- Un'applicazione continua manda insiemi compatti in insiemi compatti (@thm:mcont-compact-image). Quindi una funzione reale continua su uno spazio compatto non vuoto ammette un valore massimo e un valore minimo (@thm:mcont-extreme-value), e un insieme compatto non vuoto ha un punto più vicino a ciascun punto (@cor:mcont-nearest-point). Una biiezione continua da uno spazio compatto a uno spazio metrico è un omeomorfismo (@thm:mcont-compact-bijection).
- Un'applicazione è uniformemente continua quando per ogni $\varepsilon$ un solo $\delta$ va bene per tutti i punti (@def:mcont-uniformly-continuous), e ogni applicazione continua su uno spazio compatto lo è (@thm:mcont-heine-cantor). Le applicazioni lipschitziane (@def:mcont-lipschitz) e hölderiane (@def:mcont-holder) sono uniformemente continue, e $x^\alpha$ è hölderiana con esponente $\alpha$ su $[0, \infty)$ (@ex:mcont-powers).
- Il modulo di continuità $\omega_f(\delta)$ è la massima variazione di $f$ su un passo di lunghezza al più $\delta$ (@def:mcont-modulus). L'applicazione è uniformemente continua esattamente quando $\omega_f(\delta) \to 0$, ed è hölderiana esattamente quando $\omega_f(\delta) \le C\delta^\alpha$ (@prop:mcont-modulus). Per $\sqrt{x}$ su $[0, 1]$ il modulo è $\sqrt{\delta}$ (@ex:mcont-sqrt-modulus). La finestra mobile dell'@alg:mcont-modulus calcola il modulo di dati campionati in tempo lineare.
- Per insiemi chiusi non vuoti e disgiunti $A$ e $B$, la funzione $d(x, A)/(d(x, A) + d(x, B))$ è continua, uguale a $0$ esattamente su $A$ e a $1$ esattamente su $B$ (@prop:mcont-urysohn). Quindi ogni insieme chiuso è l'insieme degli zeri di una funzione continua, e insiemi chiusi disgiunti sono contenuti in insiemi aperti disgiunti (@cor:mcont-closed-sets).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\omega_f(\delta)$ | il modulo di continuità di $f$, l'estremo superiore di $d(f(x), f(y))$ al variare di $d(x, y) \le \delta$ | @sec:mcont-uniform |
