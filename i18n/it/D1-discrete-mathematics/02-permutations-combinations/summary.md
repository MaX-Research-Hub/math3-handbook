---
title: Riepilogo
source: content/D1-discrete-mathematics/02-permutations-combinations/summary.md
source_hash: "0da777e5"
translator: agent
reviewed_by: ""
---

- Una permutazione di un insieme finito è una biiezione dall'insieme a se stesso (@def:permutation), e un insieme di $n$ elementi ne ha $n!$ (@thm:count-permutations). Le iniezioni da un insieme di $k$ elementi a un insieme di $n$ elementi, oppure le disposizioni di $k$ elementi su $n$, sono $n^{\underline{k}} = n (n-1) \cdots (n-k+1)$ (@def:falling-factorial, @thm:count-injections).
- Un programma elenca le permutazioni in ordine lessicografico: trova l'ultima ascesa, scambiala con l'elemento maggiore successivo, inverti la coda (@alg:next-permutation).
- Un sottoinsieme di $k$ elementi di un insieme di $n$ elementi è una $k$-combinazione (@def:combination), e ce ne sono $\binom{n}{k} = n^{\underline{k}}/k! = n!/(k!(n-k)!)$ (@thm:count-combinations). La dimostrazione ricorre al doppio conteggio delle coppie (disposizione, insieme delle sue lettere). I cammini reticolari verso $(m, n)$ sono $\binom{m+n}{m}$.
- Le selezioni con ripetizione sono multinsiemi (@def:multiset-selection). Stelle e barre contano i $k$-multinsiemi su $n$ elementi, e le soluzioni non negative di $x_1 + \dots + x_n = k$, come $\binom{n+k-1}{k}$ (@thm:stars-and-bars); le soluzioni positive sono $\binom{k-1}{n-1}$.
- Le parole con $k_i$ copie della lettera $i$ sono $\binom{n}{k_1, \dots, k_m} = n!/(k_1! \cdots k_m!)$ (@def:multinomial-coefficient, @thm:multinomial-count), e questi numeri sono i coefficienti del teorema multinomiale.
- La regola della divisione: se un insieme di $N$ oggetti è ripartito in classi di uguale dimensione $d$, le classi sono $N/d$ (@prop:sel-division-rule). Quindi $n$ persone sedute a un tavolo rotondo possono essere sistemate in $(n-1)!$ modi. La divisione non funziona quando le classi hanno dimensioni diverse, come per le collane, e il lemma di Burnside la corregge.
- Il metodo dei dodici modi classifica i conteggi di $k$ palline in $n$ scatole mediante tre domande. Le palline sono distinguibili? Le scatole sono distinguibili? Una scatola può contenere un numero qualsiasi di palline, al massimo una, oppure almeno una?

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $n^{\underline{k}}$ | il fattoriale decrescente $n (n-1) \cdots (n-k+1)$, con $k$ fattori | @sec:arrangements |
| $n!$ | il fattoriale di $n$, il prodotto dei numeri da 1 a $n$, con $0! = 1$ | @sec:arrangements |
| $\binom{n}{k}$ | il coefficiente binomiale $n$ su $k$, il numero dei sottoinsiemi di $k$ elementi di un insieme di $n$ elementi | @sec:selections |
| $\binom{n}{k_1, \dots, k_m}$ | il coefficiente multinomiale $n!/(k_1! \cdots k_m!)$ | @sec:multinomial-coefficients |
