---
title: Riassunto
source: content/N2-multivariable-calculus/10-multiple-integrals/summary.md
source_hash: "97cb3d64"
translator: agent
reviewed_by: ""
---

- Una scatola in $\mathbb{R}^n$ è un prodotto di $n$ intervalli chiusi, con volume $v(Q)$, il prodotto delle lunghezze dei lati (@def:box). Una partizione di una scatola taglia ogni lato, e le sottoscatole hanno volumi la cui somma è $v(Q)$ (@def:box-partition, @lem:mult-volume-sum).
- Le somme inferiore e superiore, l'integrale inferiore e superiore e il criterio di Riemann si estendono da N1 senza cambiare nulla (@def:riemann-integral-box, @prop:mult-riemann-criterion). Una funzione continua su una scatola è integrabile, e le sue somme di Riemann convergono all'integrale al diminuire delle sottoscatole (@thm:continuous-integrable-box).
- Un insieme ha contenuto nullo se un numero finito di scatole di volume totale piccolo a piacere lo ricopre (@def:content-zero). I grafici di funzioni continue hanno contenuto nullo (@prop:content-zero-graph). Una funzione limitata i cui punti di discontinuità appartengono a un insieme di contenuto nullo è integrabile (@thm:mult-integrable-content-zero).
- Un insieme limitato è di Jordan misurabile se il suo bordo ha contenuto nullo (@def:jordan-measurable). L'integrale su una regione $D$ di questo tipo è l'integrale su una scatola della funzione che vale 0 fuori da $D$ (@def:integral-over-region), e il volume di $D$ è l'integrale di 1.
- Il teorema di Fubini calcola un integrale multiplo come integrale iterato, una variabile alla volta, in entrambi gli ordini quando $f$ è continua (@thm:fubini-box). Su una regione compresa tra due grafici, gli estremi dell'integrale interno sono i due grafici (@thm:fubini-region). Cambiare l'ordine di integrazione può trasformare un integrale impossibile in uno facile, e richiede una nuova descrizione della regione (@pit:mult-order-bounds).
- Per funzioni non limitate gli integrali iterati possono essere diversi (@pit:mult-fubini-unbounded).
- Il centro di massa e il momento d'inerzia di un corpo sono integrali delle coordinate e del quadrato della distanza da un asse, pesati per la densità (@def:centre-of-mass, @def:moment-of-inertia).
- Una regola prodotto su una scatola usa $k^n$ punti, e la regola del punto medio ha un errore dell'ordine di $k^{-2} = N^{-2/n}$ con $N$ punti (@alg:cubature, @prop:mult-midpoint-error). Il metodo di Monte Carlo ha errore $\sigma \, v(Q)/\sqrt N$ in ogni dimensione (@alg:monte-carlo-integral), quindi conviene in dimensione elevata.
- Gli integrali impropri di funzioni non negative sono limiti su regioni crescenti, e ogni famiglia di regioni che riempie il piano dà lo stesso limite. L'integrale sul piano di $e^{-x^2 - y^2}$ è $\pi$ (@ex:mult-gaussian). Per funzioni di entrambi i segni, il limite e l'ordine di integrazione possono contare (@pit:mult-improper-sign). L'integrale di Lebesgue elimina la maggior parte di questi limiti (@rem:mult-lebesgue).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $v(Q)$ | il volume di una scatola $Q$, il prodotto delle lunghezze dei suoi lati; per un insieme di Jordan misurabile $D$, il suo volume | @sec:mult-boxes |
| $\int_Q f$ | l'integrale di $f$ su una scatola o su un insieme di Jordan misurabile $Q$ di $\mathbb{R}^n$ | @sec:mult-boxes |
| $\iint_D f \, dA$ | l'integrale doppio di $f$ su un insieme $D$ del piano | @sec:mult-boxes |
| $\iiint_D f \, dV$ | l'integrale triplo di $f$ su un insieme $D$ dello spazio | @sec:mult-boxes |
| $\bar{\mathbf{x}}$ | il centro di massa di un corpo | @sec:mult-mass |
| $I$ | il momento d'inerzia di un corpo rispetto a un asse | @sec:mult-mass |
