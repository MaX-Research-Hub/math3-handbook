---
title: Note
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/notes.md
source_hash: "470c8b11"
translator: agent
reviewed_by: ""
---

## Storia

Pierre Rémond de Montmort stampò il suo libro sui giochi di azzardo nel 1708 [@oconnor2015mo]. La seconda edizione del 1713 studia il gioco di carte called treize [@montmort1713]. Un giocatore gira le carte di un mazzo una alla volta e chiama i numeri 1, 2, 3 e così via. La domanda è quale sia la probabilità che nessuna carta corrisponda al numero chiamato, cioè il conteggio delle dismutazioni nella @sec:inx-derange. La stessa edizione stampa le lettere di Montmort e Nikolaus Bernoulli, che cominciarono a scriversi nel 1710 e lavorarono a questo problema e ad altri [@oconnor2015mo].

John Venn introdusse i suoi diagrammi a curve chiuse sovrapposte in un articolo del luglio 1880 [@venn1880]. Li usò per dimostrare proposizioni logiche. Il nome «diagramma di Venn» arrivò dopo, da altri autori, come John Neville Keynes nel 1884 [@miller2026v].

## Dove porta questo capitolo

Il Capitolo 7 trasforma i conteggi di questo capitolo in probabilità: la regola per $|A \cup B|$ diventa la regola della somma per $P(A \cup B)$, e il complementare dà $P(A^{c}) = 1 - P(A)$. Il Capitolo 8 e il Capitolo 9 usano intersezioni di eventi, e il Capitolo 10 suddivide uno spazio campionario in parti che non si sovrappongono. Il Capitolo 5 di D1, *Matematica discreta*, dimostra il principio di inclusione-esclusione per un numero qualsiasi di insiemi finiti e lo usa per contare le funzioni suriettive e i numeri coprimi con $n$. La frazione $\frac{1}{e}$ della @sec:inx-derange deriva dalla serie per $e$, che il volume N1, *Analisi*, dimostra.

## Altri libri

Patrick [@patrick2007] ha molti problemi di gara sul conteggio con il complementare e su due o tre insiemi che si sovrappongono. Feller [@feller1968, capitolo IV] dimostra il principio di inclusione-esclusione per eventi e risolve il problema delle corrispondenze, che è il problema delle dismutazioni. Graham, Knuth e Patashnik [@graham1994] trovano i numeri $D_n$ con ricorrenze e somme. Engel [@engel1998] propone problemi di conteggio più difficili, a livello di olimpiadi.
