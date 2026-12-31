---
title: Riepilogo
source: content/D1-discrete-mathematics/03-binomial/summary.md
source_hash: "36375f95"
translator: agent
reviewed_by: ""
---

- Il coefficiente binomiale $\binom{n}{k}$ della regola di Tartaglia conta i sottoinsiemi di dimensione $k$ di un insieme di dimensione $n$ (@thm:choose-counts-subsets). La dimostrazione fissa un elemento e chiede se un sottoinsieme lo contiene. Quindi $\binom{n}{k} = n!/(k!\,(n-k)!)$, e la riga $n$ ha somma $2^n$ (@cor:bin-row-sum).
- Un coefficiente binomiale ha tre letture: un conteggio, una voce del triangolo di Tartaglia e il coefficiente di $x^k$ in $(1+x)^n$ (@prop:bin-expansion). Ciascuna lettura fornisce uno stile di dimostrazione.
- Il conteggio dimostra la simmetria (@prop:bin-symmetry), l'identità della mazza da hockey $\sum_{j=k}^{n}\binom{j}{k} = \binom{n+1}{k+1}$ (@thm:hockey-stick) e l'identità di Vandermonde $\sum_j \binom{m}{j}\binom{n}{k-j} = \binom{m+n}{k}$ (@thm:vandermonde), con la somma dei quadrati $\sum_j \binom{n}{j}^2 = \binom{2n}{n}$ come caso particolare.
- I valori di $x$ e le derivate di $(1 + x)^n$ danno le somme alternate (@prop:bin-partial-alternating) e $\sum_k k\binom{n}{k} = n 2^{n-1}$ (@prop:bin-moments). Una riga ha il suo peso intorno a $n/2$, in una finestra di ampiezza circa $\sqrt{n}$.
- Ciascuna riga cresce fino al centro e poi decresce (@prop:bin-unimodal). Il coefficiente binomiale centrale $\binom{2n}{n}$ (@def:central-binomial) è compreso tra $4^n/(2n+1)$ e $4^n$ (@prop:central-binomial-bounds), ed è circa $4^n/\sqrt{\pi n}$.
- Il principio di riflessione mette in corrispondenza i cammini reticolari da $A$ a $B$ che toccano una retta con tutti i cammini dall'immagine speculare di $A$ a $B$ (@def:lattice-path, @thm:reflection-principle). Conta i cammini sotto la diagonale (@cor:bin-paths-below) e risolve il problema del ballottaggio: $A$ rimane in vantaggio con probabilità $(a - b)/(a + b)$ (@thm:ballot).
- Modulo un primo $p$, $(1 + x)^p \equiv 1 + x^p$ (@prop:bin-prime-row). Modulo 2 il triangolo si ripete in blocchi di $2^j$ righe (@prop:pascal-mod-2), e la riga $n$ ha $2^{s(n)}$ voci dispari (@cor:bin-odd-entries). Il teorema di Lucas dà $\binom{n}{k}$ modulo $p$ dalle cifre in base $p$ di $n$ e $k$ (@thm:lucas).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\binom{n}{k}$ | il coefficiente binomiale, il numero di sottoinsiemi di cardinalità $k$ di un insieme di $n$ elementi, 0 quando $k < 0$ o $k > n$ | @sec:two-meanings |
| $\binom{2n}{n}$ | il coefficiente binomiale centrale | @sec:central-binomial |
| $a \equiv b \pmod{n}$ | $a$ e $b$ sono congruenti modulo $n$; per i polinomi, coefficiente per coefficiente | @sec:binomial-mod-p |
