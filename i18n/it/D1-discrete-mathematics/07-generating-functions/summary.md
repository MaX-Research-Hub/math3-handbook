---
title: Riepilogo
source: content/D1-discrete-mathematics/07-generating-functions/summary.md
source_hash: "6403a50b"
translator: agent
reviewed_by: ""
---

- Una serie formale di potenze $A(x) = \sum a_n x^n$ è una successione con le regole dei polinomi per somme e prodotti (@def:formal-power-series). Il prodotto è la convoluzione $c_n = \sum_k a_k b_{n-k}$ (@prop:convolution-product). La funzione generatrice ordinaria di una successione è la sua serie (@def:ordinary-generating-function), e $[x^n] A(x)$ è il suo coefficiente di $x^n$.
- Una serie ha un inverso esattamente quando il suo termine noto non è 0 (@prop:gf-inverse). La serie geometrica dà $\frac{1}{1 - x} = \sum x^n$ (@thm:geometric-series-formal), e $\frac{1}{(1 - cx)^k}$ ha coefficienti $\binom{n + k - 1}{k - 1} c^n$ (@prop:gf-negative-powers). Sostituisci solo una serie con termine noto 0 (@pit:gf-substitute).
- Una successione soddisfa una ricorrenza lineare a coefficienti costanti esattamente quando la sua serie è $P(x)/Q(x)$ con $Q(x) = 1 - c_1 x - \dots - c_k x^k$ (@thm:gf-rational). I fratti semplici danno poi $a_n$ (@rem:gf-partial-fractions). La serie dei modi di pagare con monete di valori $d_1, \dots, d_m$ è $\prod_i \frac{1}{1 - x^{d_i}}$ (@prop:gf-change).
- I numeri di Catalan soddisfano $C_{n+1} = \sum_k C_k C_{n-k}$ (@def:catalan-number). La loro serie risolve $C(x) = 1 + x C(x)^2$ (@prop:gf-catalan-equation), e $C_n = \frac{1}{n + 1} \binom{2n}{n}$ (@thm:catalan-formula). Contano alberi binari, cammini di Dyck (@prop:gf-dyck-count), disposizioni di parentesi e triangolazioni di un poligono convesso (@prop:gf-triangulations).
- Una partizione di un intero $n$ è una lista non crescente di interi positivi con somma $n$ (@def:integer-partition), e $p(n)$ è il numero delle partizioni. Il prodotto di Eulero dà $\sum p(n) x^n = \prod_{k \ge 1} \frac{1}{1 - x^k}$ (@thm:euler-partition-product). Le partizioni in parti dispari sono tante quelle in parti distinte (@thm:odd-equals-distinct), con le serie o con la biiezione di Glaisher.
- L'@alg:partition-numbers calcola $p(0), \dots, p(n)$ con circa $n^2/2$ addizioni, un fattore alla volta del prodotto di Eulero. I numeri $p(n)$ crescono come $\exp(\pi \sqrt{2n/3})$ a meno di un fattore dell'ordine di $1/n$.
- La funzione generatrice esponenziale di $(a_n)$ è $\sum a_n \frac{x^n}{n!}$ (@def:exponential-generating-function). Il suo prodotto conta i modi di dividere un insieme etichettato in due parti con una struttura su ciascuna (@prop:gf-binomial-convolution). La serie $E(x) = \sum \frac{x^n}{n!}$ soddisfa $E(ax) E(bx) = E((a + b) x)$ (@prop:gf-exp-add). Dà la serie $\frac{E(-x)}{1 - x}$ delle dismutazioni e la serie delle suriezioni (@prop:gf-surjection-egf).
- Usa una serie ordinaria per oggetti senza etichette, come monete e partizioni, e una serie esponenziale per oggetti etichettati, come permutazioni e partizioni di insiemi. Con gli strumenti di N1, una serie con raggio di convergenza positivo è una funzione, e il raggio dice quanto rapidamente crescono i suoi coefficienti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[x^n]$ | il coefficiente di $x^n$ in una serie formale di potenze, come in $[x^n] A(x)$ | @sec:formal-power-series |
| $C_n$ | il numero di Catalan $C_n$, il numero di alberi binari con $n$ nodi | @sec:catalan-numbers |
| $p(n)$ | il numero di partizioni di $n$ | @sec:integer-partitions |
| $E(x)$ | la serie esponenziale, la somma di $x^n/n!$ su $n$ | @sec:exponential-gf |
