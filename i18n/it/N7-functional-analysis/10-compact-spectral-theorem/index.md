---
title: 'Il teorema spettrale per gli operatori compatti autoaggiunti'
source: content/N7-functional-analysis/10-compact-spectral-theorem/index.md
source_hash: "bb04b813"
translator: agent
reviewed_by: ""
---

Una matrice simmetrica ha una base ortonormale di autovettori e in questa base è una matrice diagonale. Una corda fissata ai due estremi ha i modi $\sin(n \pi x)$, e ogni forma della corda è una somma di modi. La @fig:cst-opening mostra i primi quattro. Questo capitolo dimostra che i due fatti sono un unico teorema. Un operatore compatto autoaggiunto su uno spazio di Hilbert è diagonale rispetto a un sistema ortonormale di autovettori, e i suoi autovalori tendono a $0$. L'operatore $K$ della corda è un operatore di questo tipo, e i suoi autovettori sono i modi.

::: figure fig:cst-opening {fig=n7-cst-opening width=0.8}
I primi quattro modi $\sin(n \pi x)$ della corda su $[0, 1]$, per $n = 1, 2, 3, 4$.
:::

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare il teorema spettrale per gli operatori compatti autoaggiunti;
- caratterizzare gli autovalori con il principio min-max e stimarli con funzioni di prova e con il metodo di Rayleigh-Ritz;
- definire funzioni di un operatore compatto autoaggiunto, la radice quadrata di uno positivo e i valori singolari di un operatore compatto;
- identificare gli operatori di Hilbert-Schmidt su $L^2$ con gli operatori integrali a nucleo quadraticamente integrabile;
- sviluppare un nucleo di Mercer con il teorema di Mercer e calcolare la traccia del suo operatore;
- risolvere equazioni integrali con autofunzioni e dimostrare il teorema di sviluppo per i problemi di Sturm-Liouville di N4.

## Prerequisiti

Da A1 e da A2 ti servono i teoremi spettrali per le matrici (@thm:spectral-real, @thm:spec-complex), il quoziente di Rayleigh (@thm:rayleigh), le radici quadrate (@thm:spec-square-root) e il teorema di Courant-Fischer (@thm:man-courant-fischer). Da N3 ti servono gli operatori compatti (@def:asc-compact-operator) e il teorema di Dini (@prop:nsp-dini), e da N6 il teorema di Fubini (@thm:fub-fubini). Dai capitoli precedenti ti servono i sistemi ortonormali completi (@thm:hilb-parseval), gli operatori $V$, $M$ e $K$ del Capitolo 3 (@sec:bop-examples), l'insieme numerico (@thm:sptr-self-adjoint, @prop:sptr-numerical-norm) e gli operatori compatti con i loro spettri (@prop:fred-ideal, @thm:fred-spectrum).

In questo capitolo $H$ è uno spazio di Hilbert su $\mathbb{K} = \mathbb{R}$ o $\mathbb{C}$, e i teoremi valgono in entrambi i casi. Il prodotto scalare $\langle x, y \rangle$ è lineare in $y$ e semilineare in $x$. Gli spazi $L^2[0, 1]$ e $L^2([0, 1]^2)$ hanno la misura di Lebesgue. Le lettere $V$, $M$ e $K$ hanno il significato del Capitolo 3. Gli autovalori non nulli di un operatore compatto autoaggiunto sono $\mu_1, \mu_2, \ldots$, e $e_1, e_2, \ldots$ sono i loro autovettori ortonormali.
