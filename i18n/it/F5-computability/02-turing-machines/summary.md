---
title: Riepilogo
source: content/F5-computability/02-turing-machines/summary.md
source_hash: "2dd24ff4"
translator: agent
reviewed_by: ""
---

- Turing analizzò una persona che calcola per regole su un numero finito di simboli, un numero finito di stati mentali, una visione limitata, un cambiamento alla volta e con spostamenti limitati (@sec:turm-analysis, @fig:turm-machine). Ciò che resta è una macchina con una tabella finita, un nastro senza fine e una sola testina.
- Una macchina di Turing ha un alfabeto del nastro con il simbolo vuoto $\sqcup$, un insieme finito di stati e una funzione di transizione parziale $\delta(q, a) = (b, D, p)$ (@def:turm-machine). Una configurazione $u\,q\,v$ è lo stato, il nastro e la cella sotto la testina, e un'esecuzione si ferma dove $\delta$ non è definita (@def:turm-configuration, @alg:turm-run). Una macchina calcola $f$ quando la sua esecuzione su $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$ si ferma esattamente quando $f(x) \downarrow$, con $1^{f(x)}$ a partire dalla testina e il resto vuoto (@def:turm-computable, @fig:turm-trace).
- Un diagramma spazio-tempo rappresenta un'esecuzione riga per riga (@fig:turm-opening, @fig:turm-copy). Succ aggiunge $1$ in binario in $2n + 2$ o $2n + 3$ passi (@eq:turm-succ, @prop:turm-binary-successor). Copy richiede $2(n + 1)^2$ passi e Pal decide i palindromi in al massimo $\frac{(n + 1)(n + 2)}{2} + 1$ passi (@prop:turm-palindromes, @fig:turm-state-diagram).
- Un nastro unidirezionale, due simboli e nastri multipli calcolano le stesse funzioni (@thm:turm-one-way, @prop:turm-two-symbols, @def:turm-multitape). Un singolo nastro simula $k$ nastri come binari, con un costo di $O((n + t)^2)$ passi per $t$ passi (@alg:turm-multitape, @thm:turm-multitape, @fig:turm-multitape, @fig:turm-slowdown).
- Una macchina di Turing esegue un programma a registri con i registri in unario sul suo nastro. Un programma a registri esegue una macchina di Turing con il nastro come due numeri in base $d$ (@thm:turm-simulates-regm, @thm:turm-regm-simulates, @fig:turm-regm-on-tape, @fig:turm-tape-as-numbers). Quindi le macchine di Turing e le macchine a registri calcolano le stesse funzioni parziali (@thm:turm-equivalence), e due registri bastano quando l'ingresso e l'uscita sono codificati (@prop:turm-two-counters).
- $\Sigma(n)$ e $S(n)$ sono il maggior numero di $1$ e il maggior numero di passi di una macchina con $n$ stati che si ferma sul nastro vuoto (@def:turm-busy-beaver). Una ricerca su tutte le $\bigl(4(n + 1)\bigr)^{2n}$ macchine fornisce limiti inferiori, e $\Sigma(3) = 6$, $S(3) = 21$ (@alg:turm-busy-beaver, @fig:turm-busy-beaver). Il Capitolo 6 dimostra che $\Sigma$ non è calcolabile.

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\sqcup$ | il simbolo vuoto di un nastro | @sec:turm-machine |
| $\Sigma(n)$ | il maggior numero di uni che una macchina con $n$ stati lascia sul nastro quando si ferma | @sec:turm-busy-beaver |
| $S(n)$ | il maggior numero di passi che una macchina con $n$ stati compie prima di fermarsi | @sec:turm-busy-beaver |
