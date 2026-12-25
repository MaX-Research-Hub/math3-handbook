---
title: Note
source: content/F1-proofs/04-sets/notes.md
source_hash: "ef5c2c66"
translator: agent
reviewed_by: ""
---

## Storia

Georg Cantor creò la teoria degli insiemi tra il 1874 e il 1897. Giunse a essa da una domanda sulla convergenza delle serie trigonometriche, che lo portò a studiare insieme di punti della retta e a confrontare insiemi infiniti. La sua ultima esposizione della teoria si apre con una descrizione di che cos'è un insieme: una raccolta di oggetti determinati e distinti della nostra intuizione o del nostro pensiero riuniti in un tutto [@cantor1895]. La nostra @def:set gli è vicina.

Le leggi della @sec:set-algebra sono anteriori alla teoria degli insiemi. George Boole scrisse le leggi di «e», «o» e «non» nel 1847 e nel 1854 come algebra delle classi, e Augustus De Morgan enunciò negli stessi anni le leggi che portano il suo nome. John Venn disegnò le classi di tale algebra come curve chiuse sovrapposte nel 1880 [@venn1880]. Egli mostrò anche come disegnare quattro o più classi con curve che non sono cerchi.

Gottlob Frege costruì l'aritmetica sulla logica nelle sue «Leggi fondamentali dell'aritmetica», il cui primo volume apparve nel 1893. Il suo sistema ammetteva un insieme per ogni proprietà. Nel giugno 1902, mentre il secondo volume era in stampa, Bertrand Russell gli scrisse riguardo alla contraddizione del @thm:russell. Frege rispose in pochi giorni che la lettera aveva scosso le fondamenta su cui egli intendeva costruire l'aritmetica. Entrambe le lettere sono tradotte nella raccolta di fonti di van Heijenoort [@vanheijenoort1967, pagine 124-128]. Ernst Zermelo trovò la stessa contraddizione in modo indipendente, poco prima di Russell. Nel 1908 diede la prima lista di assiomi per gli insiemi, con l'assioma di separazione della @sec:russell-paradox [@zermelo1908]. Gli assiomi che la maggior parte dei matematici usa oggi, gli assiomi di Zermelo-Fraenkel, estendono la sua lista.

Nello stesso 1908 Russell pubblicò la sua teoria dei tipi, l'altra risposta della @sec:russell-paradox. Grazie al lavoro di Alonzo Church nel 1940 e di molti autori successivi, essa portò alle teorie dei tipi degli assistenti di dimostrazione moderni come Lean.

## Dove porta questo capitolo

Ogni capitolo successivo di questo volume usa gli insiemi. Il Capitolo 5 definisce una funzione da $A$ a $B$ come un sottoinsieme di $A \times B$ con una coppia per ogni elemento di $A$. Il Capitolo 6 definisce una relazione come un qualsiasi sottoinsieme di $A \times B$, e una relazione di equivalenza suddivide un insieme in classi disgiunte la cui unione è l'intero insieme. Il Capitolo 7 dimostra la @prop:sets-power-set-size per induzione. Il Capitolo 10 confronta la grandezza degli insiemi infiniti e dimostra il teorema di Cantor, $\mathcal{P}(A)$ è più grande di $A$, con la diagonale della @fig:russell-table. Nel volume di algebra lineare, uno spazio vettoriale è un sottoinsieme chiuso rispetto a somme e multipli, e l'insieme delle soluzioni di un sistema lineare è un'intersezione di iperpiani. In analisi gli insiemi aperti e chiusi della retta sono costruiti a partire dagli intervalli, con le unioni e le intersezioni di famiglie della @sec:indexed-families. La probabilità tratta gli eventi come sottoinsiemi di un insieme di esiti, e le leggi di questo capitolo diventano le regole per «o», «e» e «non» degli eventi. Gli assiomi di Zermelo e la teoria dei tipi tornano nel volume su logica e fondamenti.

## Altri libri

[@halmos1960] è un corso breve e amichevole sugli insiemi a partire dagli assiomi di Zermelo, e i suoi primi capitoli approfondiscono gli argomenti di questo. [@velleman2019, Capitolo 1] collega le operazioni sugli insiemi alla logica dei connettivi nello stesso modo della @sec:set-algebra. [@hammack2018, Capitoli 1 e 8] dà molti esempi di insiemi e molte dimostrazioni per elementi, ed è consultabile gratuitamente.
