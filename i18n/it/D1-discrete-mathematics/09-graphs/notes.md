---
title: Note
source: content/D1-discrete-mathematics/09-graphs/notes.md
source_hash: "86b2ac6b"
translator: agent
reviewed_by: ""
---

## Storia

La teoria dei grafi nasce dall'articolo di Eulero sui ponti di Königsberg, presentato nel 1736 e pubblicato nel 1741 [@euler1741]. Eulero non disegnò un grafo. Indicò le zone di terra con lettere e scrisse ogni passeggiata come una parola. [@biggs1986] ripubblica l'articolo in inglese insieme a molti altri testi d'epoca, ed è il posto migliore in cui leggere la storia dei primi duecento anni.

La parola «graph» viene dalla chimica. Nel 1878 Sylvester paragonò le formule dei chimici, che disegnano gli atomi come lettere e i legami come linee, con gli invarianti dell'algebra, e chiamò «graph» un disegno di questo tipo [@sylvester1878]. Il grafo di Petersen appare in un articolo di Kempe del 1886. Petersen lo usò nel 1898 come esempio di un grafo cubico senza partizione dei suoi archi in tre accoppiamenti perfetti, un'idea che spiega il Capitolo 12. Il primo libro sui grafi fu scritto da Kőnig nel 1936.

Il criterio del @thm:graph-havel-hakimi fu trovato due volte: da Havel nel 1955 [@havel1955] e da Hakimi nel 1962 [@hakimi1962]. Erdős e Gallai diedero le disuguaglianze dell'@exr:graph-erdos-gallai nel 1960. Molte dimostrazioni brevi del loro teorema sono note. La soluzione dell'esercizio segue la dimostrazione di Choudum del 1986 [@choudum1986].

L'isomorfismo di grafi è uno dei pochi problemi naturali della classe NP di cui non si sa se stanno in P né se sono NP-completi. L'algoritmo di Babai del 2016 [@babai2016] funziona in tempo quasipolinomiale.

## Dove porta

Il Capitolo 10 studia passeggiate, cammini e grafi connessi, e dimostra il teorema di Eulero per i ponti. Il Capitolo 11 studia gli alberi, i grafi connessi con il minor numero di archi, e usa il tipo di grafo dell'@alg:graph-type per trovare reti economiche. Il Capitolo 12 studia gli accoppiamenti nei grafi bipartiti, il problema dell'assegnazione dei lavori della @sec:graphs-as-models. Il Capitolo 13 colora i vertici di un grafo, come nel problema degli esami, e disegna grafi nel piano. Il Capitolo 14 dimostra che ogni grafo con 6 vertici ha un triangolo, oppure ce l'ha il suo complementare, e molto altro. A1 usa la matrice di adiacenza per contare le passeggiate, e P1 lascia un camminatore muoversi a caso su un grafo. D3 Teoria dei grafi approfondisce tutti questi argomenti.

## Altri libri

[@west2001, Capitolo 1] tratta gli argomenti di questo capitolo con esercizi aggiuntivi, molti dei quali più difficili. [@bondy2008, Capitolo 1] e [@diestel2017, Capitolo 1] sono testi universitari; il primo capitolo di Diestel è breve e denso. [@lovasz2003, Capitolo 7] è un inizio più graduale, basato su rompicapi. [@levin2019, Capitolo 4] è disponibile gratuitamente online e tratta i grafi nell'ambito della matematica discreta, come fa questo volume.
