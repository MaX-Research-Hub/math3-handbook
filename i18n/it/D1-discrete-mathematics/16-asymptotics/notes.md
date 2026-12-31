---
title: Note
source: content/D1-discrete-mathematics/16-asymptotics/notes.md
source_hash: "13afb7db"
translator: agent
reviewed_by: ""
---

## Storia

P. Bachmann introdusse il simbolo $O$ in un libro di teoria dei numeri nel 1894, ed E. Landau lo usò così diffusamente che viene spesso chiamato simbolo di Landau. G. H. Hardy e J. E. Littlewood usarono $\Omega$ nel 1914 con un significato più debole, per «non $o$». D. E. Knuth propose nel 1976 i significati di $\Omega$ e $\Theta$ che l'informatica usa ancora oggi [@knuth1976]. J. Hartmanis e R. E. Stearns misurarono il costo di un calcolo come numero di passi in funzione della dimensione dell'input [@hartmanis1965], e questa divenne la misura standard della teoria della complessità.

L'ordinamento per fusione è tra i primi programmi scritti per un computer a programma memorizzato: J. von Neumann lo scrisse nel 1945. La ricerca binaria e l'ordinamento per inserimento compaiono nelle lezioni di J. Mauchly del 1946, la prima discussione pubblicata sull'ordinamento mediante computer. Il terzo volume di Knuth racconta questa storia [@knuth1998]. Nel 2006 J. Bloch segnalò che l'errore del @pit:asy-mid-overflow era presente nella libreria Java da anni.

Nel 1960 A. N. Kolmogorov congetturò in un seminario che moltiplicare due numeri di $n$ cifre richiede circa $n^2$ operazioni. Nel giro di una settimana A. Karatsuba, uno studente presente al seminario, trovò il metodo della Sezione 5 [@karatsuba1962]. V. Strassen fece lo stesso per le matrici nel 1969 [@strassen1969]. J. L. Bentley, D. Haken e J. B. Saxe enunciarono il teorema master nel 1980 [@bentley1980], e M. Akra e L. Bazzi risolsero le ricorrenze con parti di dimensioni diverse nel 1998 [@akra1998].

E. W. Dijkstra progettò il suo algoritmo nel 1956, in circa venti minuti in un caffè di Amsterdam, senza matita e carta, per mostrare la potenza di un nuovo computer. M. L. Fredman e R. E. Tarjan lo fecero funzionare in $O(m + n \log n)$ passi con gli heap di Fibonacci [@fredman1987]. Poiché l'algoritmo di Dijkstra ordina anche i vertici secondo le loro distanze, si credette a lungo che questo fosse il meglio possibile, finché R. Duan, J. Mao, X. Mao, X. Shu e L. Yin non trovarono un metodo più veloce per grafi orientati sparsi nel 2025 [@duan2025].

S. Cook definì la NP-completezza nel 1971 [@cook1971], e L. Levin trovò indipendentemente la stessa idea. Dal 2000, la questione se P sia uguale a NP è uno dei sette Problemi del Millennio del Clay Mathematics Institute.

## Dove porta

C2 continua questo capitolo. Tratta altri metodi di ordinamento, heap e altre strutture dati, algoritmi sui grafi come alberi ricoprenti minimi e flussi, programmazione dinamica, e le classi P e NP con riduzioni tra problemi. N1 «Analisi» definisce i limiti in generale, i simboli $o$ e $O$ in un punto, e dimostra la formula di Stirling.

## Altri libri

T. H. Cormen, C. E. Leiserson, R. L. Rivest e C. Stein [@cormen2022, Chapters 2-4, 8 and 22] è il manuale standard sugli algoritmi; tratta ogni argomento di questo capitolo in modo più esteso, incluso il teorema master generale. Il terzo volume di Knuth [@knuth1998, Sections 5.2 and 5.3] analizza l'ordinamento per inserimento, l'ordinamento per fusione e il numero minimo di confronti con grande precisione. R. L. Graham, D. E. Knuth e O. Patashnik [@graham1994, Chapter 9] danno una trattazione approfondita della notazione $O$, con somme, numeri armonici e la formula di Stirling.
