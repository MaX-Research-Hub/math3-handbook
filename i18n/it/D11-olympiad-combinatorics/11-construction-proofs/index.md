---
title: Costruzioni e algoritmi come dimostrazioni
source: content/D11-olympiad-combinatorics/11-construction-proofs/index.md
source_hash: "5b5270d3"
translator: agent
reviewed_by: ""
---

Metti $n$ torri su una scacchiera $n \times n$, una in ogni riga e una in ogni colonna. Qualche blocco quadrato della scacchiera non contiene torri. Quanto grande è un blocco vuoto che troviamo di sicuro? Il Problema 2 delle Olimpiadi del 2014 chiede il più grande $k$ tale che ogni scacchiera di questo tipo abbia un quadrato vuoto $k \times k$. La @fig:cons-opening mostra le due metà della risposta, $k = \lfloor \sqrt{n - 1} \rfloor$. Nel primo riquadro un conteggio trova un quadrato vuoto $3 \times 3$ su una scacchiera con 10 torri. Nel secondo 9 torri sono disposte in modo che ogni quadrato $3 \times 3$ ne contenga una.

::: figure fig:cons-opening {fig=d11-cons-opening}
Primo riquadro: 10 torri su una scacchiera $10 \times 10$. Le tre righe ombreggiate contengono la torre della prima colonna. Le altre nove colonne si dividono in tre blocchi di tre, e le altre due torri di queste righe mancano in un blocco, quindi il quadrato scuro $3 \times 3$ è vuoto. Secondo riquadro: 9 torri con la torre della riga $3i + j$ nella colonna $3j + i$. Ogni quadrato $3 \times 3$ contiene una torre, e il più grande quadrato vuoto, ombreggiato, è $2 \times 2$.
:::

Molti problemi olimpici chiedono il valore massimo o il valore minimo di qualcosa, oppure chiedono se esiste un oggetto. Una risposta completa ha allora due parti. La prima parte è una dimostrazione che nessun oggetto fa meglio della risposta. La seconda parte è un oggetto che raggiunge la risposta. Questo capitolo riguarda la seconda parte. Un oggetto si costruisce con una regola: per induzione da un oggetto più piccolo, con la scelta migliore a ogni passo, o con una procedura che, come dimostriamo, si ferma.

La Sezione 1 mostra come la stima e l'esempio si incastrino insieme, con i re su una scacchiera e le torri del 2014. La Sezione 2 costruisce oggetti per induzione: il codice di Gray, che elenca tutte le parole binarie in modo che i vicini differiscano in una sola posizione, e le successioni di de Bruijn, che otteniamo da un circuito euleriano. La Sezione 3 fa scelte golose, con le frazioni egizie e le monete. La Sezione 4 dimostra l'esistenza con gli algoritmi: le sei scatole delle Olimpiadi del 2010 e le carte delle Olimpiadi del 2000. La Sezione 5 trova esempi estremali per il triangolo giapponese del 2023 e per i sassi del 2018.

## Obiettivi

Dopo questo capitolo saprai:

- scomporre un problema estremale in una stima e un esempio, e verificare che i due si accordino;
- costruire oggetti per induzione, ed elencare parole binarie come codice di Gray o successione di de Bruijn;
- usare una regola golosa, dimostrare che funziona, o trovare un caso in cui fallisce;
- scrivere una procedura che costruisce un oggetto, e dimostrare che termina con l'oggetto che si vuole;
- trovare esempi estremali per problemi olimpici in cui la risposta è una formula in $n$.

## Prerequisiti

Ti servono l'[[proof-by-induction|induzione]] e l'[[strong-induction|induzione forte]], il [[pigeonhole-principle|principio dei cassetti]], i monovarianti del Capitolo 3, con l'ordine lessicografico della @def:mono-lex. Da D1 ti servono l'[[hypercube-graph|ipercubo]] $Q_d$ della @def:graph-hypercube, il [[eulerian-circuit|circuito euleriano]] con il teorema di Eulero (@thm:euler-trail) e l'algoritmo di Hierholzer (@alg:hierholzer), e la [[greedy-coloring|colorazione golosa]] dell'@alg:greedy-coloring. La Sezione 2 usa grafi orientati, e diamo lì le definizioni.
