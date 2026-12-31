---
title: Riepilogo
source: content/D3-graph-theory/11-strongly-regular/summary.md
source_hash: "5722c856"
translator: agent
reviewed_by: ""
---

- Un grafo fortemente regolare con parametri $(n, k, a, c)$ è $k$-regolare, vertici adiacenti hanno $a$ vicini comuni e vertici non adiacenti ne hanno $c$. Esempi sono $C_5$, il grafo di Petersen $(10, 3, 0, 1)$, i grafi delle torri, $T(m)$, il grafo di Clebsch e i complementi di tutti questi.
- Un doppio conteggio dà $k(k - a - 1) = (n - k - 1)c$.
- La definizione è l'equazione matriciale $A^2 = kI + aA + c(J - I - A)$. Un grafo fortemente regolare connesso ha esattamente tre autovalori: $k$ una volta, e le radici $r$ e $s$ di $x^2 - (a - c)x - (k - c) = 0$. Le loro molteplicità $f$ e $g$ seguono da $1 + f + g = n$ e $k + fr + gs = 0$.
- Poiché $f$ e $g$ sono interi, o il grafo è un grafo di conferenza $(4c + 1, 2c, c - 1, c)$, oppure $r$ e $s$ sono interi. Le condizioni di Krein e la stima assoluta escludono ulteriori insiemi di parametri.
- Il grafo di Paley $P(p)$, per un primo $p \equiv 1 \pmod 4$, unisce $x$ e $y$ quando $x - y$ è un quadrato non nullo. È autocomplementare ed è un grafo di conferenza.
- Un grafo di grado massimo $k$ e diametro 2 ha al più $k^2 + 1$ vertici. I grafi di Moore raggiungono questa stima e sono fortemente regolari con $(k^2 + 1, k, 0, 1)$. Per Hoffman e Singleton, $k \in \{2, 3, 7, 57\}$. Il grafo di Petersen è l'unico con $k = 3$.
- Teorema dell'amicizia: un grafo finito in cui ogni coppia di vertici ha esattamente un vicino comune è un mulino a vento. Senza un centro, il grafo sarebbe fortemente regolare con $a = c = 1$, e le molteplicità non sarebbero intere.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T(m)$ | il grafo triangolare $T(m)$, il grafo delle linee del grafo completo $K_m$ | @sec:srg-definition |
| $P(p)$ | il grafo di Paley $P(p)$ di un primo $p$ con $p \equiv 1 \pmod 4$ | @sec:srg-paley |
