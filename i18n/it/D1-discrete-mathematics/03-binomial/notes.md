---
title: Note
source: content/D1-discrete-mathematics/03-binomial/notes.md
source_hash: "e7c45f41"
translator: agent
reviewed_by: ""
---

## Storia

Il triangolo dei coefficienti binomiali è molto più antico di B. Pascal. In India, i commentari alle regole metriche di Pingala, tra cui quello di Halayudha del X secolo, lo costruirono per contare le sillabe lunghe e brevi di un metro. In Persia al-Karaji e poi Omar Khayyam lo conoscevano intorno al 1000-1100, e in Cina Jia Xian lo usò nell'XI secolo per estrarre radici. Yang Hui lo stampò nel 1261 e Zhu Shijie nel 1303. In Europa appare a stampa a partire dal 1527. Il *Trattato sul triangolo aritmetico* di Pascal, scritto nel 1654 e stampato nel 1665, ne dimostrò accuratamente le proprietà e lo usò per problemi di probabilità, e il triangolo prese il suo nome. [@knuth2011, Sezione 7.2.1.7] racconta questa storia in dettaglio.

L'identità del @thm:vandermonde porta il nome di A.-T. Vandermonde, che la pubblicò nel 1772, ma Zhu Shijie l'aveva enunciata nel 1303. Il nome «mazza da hockey» è recente e deriva dalla forma della @fig:pascal-identities.

J. Bertrand pose il problema del ballottaggio nel 1887 e lo risolse con una ricorrenza. Nello stesso anno D. André diede una dimostrazione diretta contando gli ordini di voto sfavorevoli. La dimostrazione per riflessione della Sezione 5 è spesso chiamata metodo della riflessione di André, ma [@renault2008] mostra che il ragionamento di André usava una permutazione dei voti, non una riflessione dei cammini. W. Feller fece del principio di riflessione uno strumento standard della probabilità [@feller1968, Capitolo III], dove serve per le passeggiate aleatorie.

E. Lucas dimostrò il teorema della Sezione 6 in una lunga memoria del 1878 [@lucas1878]. E. Kummer aveva trovato nel 1852 una regola affine: la più grande potenza di $p$ che divide $\binom{n}{k}$ è $p^c$, dove $c$ è il numero di riporti quando si sommano $k$ e $n - k$ in base $p$. Il motivo della @fig:sierpinski-pascal è il triangolo di Sierpiński, che prende il nome da W. Sierpiński, che lo studiò nel 1915 come una curva con proprietà singolari.

Le stime della @prop:central-binomial-bounds e i primi che dividono $\binom{2n}{n}$ risalgono a P. Chebyshev, che dimostrò nel 1852 che esiste sempre un primo tra $n$ e $2n$. Nel 1932 P. Erdős trovò una dimostrazione breve che usa solo il coefficiente binomiale centrale e la stima dell'@exr:bin-primes-product. [@aigner2018, Capitolo 2] dà questa dimostrazione.

## Dove porta

Il Capitolo 5 usa le somme alternate della Sezione 3 per il principio di inclusione-esclusione. Il Capitolo 7 tratta i coefficienti di $(1 + x)^n$ come primo caso di funzioni generatrici; conta inoltre i numeri di Catalan della Sezione 5 in molti altri modi. Il Capitolo 8 esprime le potenze come somme di coefficienti binomiali con i numeri di Stirling, come aveva fatto la Sezione 2 per $j^2$. Il Capitolo 16 confronta la crescita di fattoriali e potenze, con stime simili a quelle della Sezione 4. P1 Probabilità trasforma le righe della @fig:binomial-rows nella distribuzione binomiale e dimostra il teorema di de Moivre-Laplace. Il principio di riflessione è uno strumento fondamentale per le passeggiate aleatorie in P1, e il teorema di Lucas ritorna nella teoria dei numeri e nello studio dei campi finiti.

## Altri libri

[@graham1994, Capitolo 5] è il riferimento standard per le identità binomiali, con molte altre identità e un metodo per trovarle. [@lovasz2003, Capitolo 3] tratta il triangolo di Tartaglia e i cammini reticolari con lo stesso livello di questo capitolo. [@stanley2012, Capitolo 1] colloca i coefficienti nella combinatoria enumerativa. [@feller1968, Capitolo III] tratta i cammini reticolari, la riflessione e il problema del ballottaggio come parte della probabilità.
