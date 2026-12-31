---
title: Riepilogo
source: content/P1-probability/05-discrete-distributions/summary.md
source_hash: "8c66fe46"
translator: agent
reviewed_by: ""
---

- Una variabile di Bernoulli assume il valore 1 con probabilità $p$ e 0 negli altri casi. Il numero di successi in $n$ prove indipendenti è $\operatorname{Bin}(n, p)$, con media $np$ e varianza $np(1-p)$ (@def:binomial, @thm:binomial-mean-variance). Le probabilità binomiali crescono fino a $\lfloor (n+1)p \rfloor$ e poi decrescono (@prop:dl-binomial-mode).
- Il numero $T$ della prova con il primo successo è $\operatorname{Geom}(p)$, con $\mathbb{P}(T > n) = (1-p)^n$, media $1/p$ e varianza $(1-p)/p^2$ (@def:geometric, @prop:dl-geometric-mean-variance). È senza memoria ed è l'unica legge senza memoria su $\{1, 2, \ldots\}$ (@thm:geometric-memoryless, @exr:dl-memoryless-characterization).
- Il numero della prova con l'$r$-esimo successo è $\operatorname{NegBin}(r, p)$, una somma di $r$ attese geometriche indipendenti, con media $r/p$ (@def:negative-binomial, @prop:dl-negative-binomial-sum).
- Le estrazioni senza reimmissione danno $\operatorname{Hyp}(N, K, n)$. La sua media è $np$ con $p = K/N$, come nel caso con reimmissione, e la sua varianza è minore del fattore $\frac{N-n}{N-1}$ (@def:hypergeometric, @prop:dl-hypergeometric-mean-variance). Per un'urna grande è vicina alla legge binomiale (@prop:hypergeometric-binomial-limit).
- $\operatorname{Poisson}(\lambda)$ ha $\mathbb{P}(X = k) = e^{-\lambda} \lambda^k / k!$, e la sua media e la sua varianza sono tutte e due $\lambda$ (@def:poisson, @thm:poisson-mean-variance).
- La legge degli eventi rari: se $np_n \to \lambda$, allora $\operatorname{Bin}(n, p_n)$ tende a $\operatorname{Poisson}(\lambda)$ (@thm:poisson-limit). Momenti casuali nel tempo danno conteggi di Poisson negli intervalli e attese con coda $e^{-\lambda t}$ (@prop:dl-slots-limit).
- Una legge di Poisson si adatta ai dati dei calci di cavallo di Bortkiewicz: la media 0.61 e la varianza 0.608 sono quasi uguali, e i conteggi previsti sono vicini ai conteggi osservati (@sec:dl-rare-events).
- La tabella della @sec:dl-table raccoglie le sei leggi, e la @fig:dl-law-table mostra come sono legate tra loro con somme, casi particolari e limiti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Ber}(p)$ | la distribuzione di Bernoulli con probabilità di successo $p$ | @sec:dl-binomial |
| $\operatorname{Bin}(n, p)$ | la distribuzione binomiale del numero di successi in $n$ prove indipendenti | @sec:dl-binomial |
| $\operatorname{Geom}(p)$ | la distribuzione geometrica della prova del primo successo | @sec:dl-geometric |
| $\operatorname{NegBin}(r, p)$ | la distribuzione binomiale negativa della prova dell'$r$-esimo successo | @sec:dl-geometric |
| $\operatorname{Hyp}(N, K, n)$ | la distribuzione ipergeometrica del numero di palline rosse in $n$ estrazioni senza reimmissione | @sec:dl-hypergeometric |
| $\operatorname{Poisson}(\lambda)$ | la distribuzione di Poisson con media $\lambda$ | @sec:dl-poisson |
