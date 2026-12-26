---
title: Dopo Burnside
source: content/A8-representations-of-finite-groups/07-burnside-paqb/07-bpq-after.md
source_hash: "11e36a3d"
translator: agent
reviewed_by: ""
---

Burnside pubblicò il teorema nel 1904 [@burnside1904] e lo inserì nella seconda edizione del suo libro [@burnside1911]. La sua dimostrazione usava i caratteri, come fa la dimostrazione di questo capitolo. Questa sezione elenca ciò che è arrivato dopo e ciò che il teorema non afferma.

## Dimostrazioni senza caratteri

Goldschmidt diede nel 1970 una dimostrazione con la sola teoria dei gruppi per due primi dispari [@goldschmidt1970]. Bender ne diede una per tutte le coppie di primi nel 1972 [@bender1972]. Matsuyama trattò il primo $2$ nel 1973 [@matsuyama1973], e insieme all'articolo di Goldschmidt ciò fornisce una seconda dimostrazione senza caratteri. Queste dimostrazioni lavorano con un gruppo più piccolo di ordine $p^aq^b$ che non è risolubile, e studiano in dettaglio i suoi sottogruppi. La dimostrazione con i caratteri di questo capitolo è più breve.

## Ordine dispari

Il passo più grande oltre Burnside è il teorema di Feit e Thompson [@feitthompson1963]: ogni gruppo di ordine dispari è risolubile (@thm:solv-feit-thompson). La sua dimostrazione si estende per più di $250$ pagine, e i caratteri sono uno dei suoi strumenti. Con il @lem:solv-simple, afferma che ogni gruppo semplice non abeliano ha ordine pari.

## Ciò che il teorema non afferma

Il viceversa non vale. Il gruppo ciclico $C_{30}$ è risolubile, e il suo ordine ha tre fattori primi. Un gruppo di ordine $p^aq^b$ non deve necessariamente avere un sottogruppo di Sylow normale: $S_4$ ha ordine $2^3 \cdot 3$, e né i suoi $2$-sottogruppi di Sylow né i suoi $3$-sottogruppi di Sylow sono normali. Quindi il teorema dà la risolubilità, ma non una ricetta per i sottogruppi normali. Per i casi piccoli $pq$ e $p^2q$, la teoria dei gruppi dà di più. L'@exr:bpq-pq tratta i gruppi di ordine $pq$ con i caratteri, e il @cor:solv-pq dimostra la loro risolubilità con i sottogruppi di Sylow.
