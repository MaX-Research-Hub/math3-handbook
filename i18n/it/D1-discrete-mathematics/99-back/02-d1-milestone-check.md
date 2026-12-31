---
title: Verifica intermedia
source: content/D1-discrete-mathematics/99-back/02-d1-milestone-check.md
source_hash: "de769651"
translator: agent
reviewed_by: ""
---

Questa verifica misura il traguardo raggiunto nel libro. Al traguardo sai contare oggetti finiti e dimostrare i primi teoremi sui grafi. Sai anche misurare il costo di un algoritmo con il teorema master e dimostrare che l'algoritmo di Dijkstra è corretto. Comprende 17 domande, una per ogni capitolo e due per l'ultimo capitolo, nelle quattro parti del libro. Rispondile a matita e usa i programmi del libro solo per controllare una risposta. La maggior parte delle persone ha bisogno di circa 90 minuti. Le risposte si trovano nella @sec:d1-milestone-answers e ogni risposta indica le sezioni da rileggere.

## Conteggio

1. Una password ha 6 caratteri, ciascuno una lettera tra le 26 dell'alfabeto o una cifra tra le 10 cifre. Quante password contengono almeno una cifra? Indica le regole che usi.
2. Quante parole si possono formare con tutte e nove le lettere di COMMITTEE? Quante soluzioni ha $x_1 + x_2 + x_3 = 15$ in interi con $x_1 \ge 2$, $x_2 \ge 3$ e $x_3 \ge 0$?
3. Dimostra per conteggio che $\sum_{k=0}^{n} k^2 \binom{n}{k} = n(n + 1) \, 2^{n-2}$ per $n \ge 2$. Poi conta i cammini reticolari da $(0, 0)$ a $(5, 3)$ con passi unitari a destra e in alto, e quanti tra essi non passano per $(2, 2)$.
4. Dimostra che ogni successione di 17 numeri reali distinti ha una sottosuccessione crescente o decrescente di lunghezza 5. Dai una successione di 16 numeri distinti che non ha nessuna delle due.
5. Calcola il numero $D_5$ di dismutazioni di $[5]$. Quanti interi in $\{1, \dots, 105\}$ sono divisibili per nessuno di 3, 5 e 7?

## Ricorrenze e funzioni generatrici

6. Risolvi la ricorrenza $a_n = 5a_{n-1} - 6a_{n-2}$ con $a_0 = 1$ e $a_1 = 4$. Poi risolvi $b_n = 4b_{n-1} - 4b_{n-2}$ con $b_0 = 1$ e $b_1 = 4$. Verifica ogni formula in $n = 2$.
7. In quanti modi si può dividere un poligono convesso con 7 vertici in triangoli mediante diagonali che non si intersecano? Poi elenca le partizioni di 7 in parti distinte e le partizioni di 7 in parti dispari, e indica il teorema che afferma che i due conteggi coincidono.
8. Calcola $S(6, 4)$ con la ricorrenza per i numeri di Stirling di seconda specie. Conta le suriezioni da $[6]$ a $[4]$ per inclusione-esclusione e spiega perché la risposta è $4! \, S(6, 4)$. Qual è il numero di Bell $B_5$?

## Grafi

9. Usa il criterio di Havel-Hakimi per stabilire se le liste $(6, 6, 5, 4, 3, 2, 2)$ e $(4, 3, 3, 2, 2)$ sono liste di gradi di grafi semplici. Disegna un grafo per ciascuna lista che lo è.
10. $K_{2,3}$ ha un circuito euleriano, una passeggiata euleriana, un ciclo hamiltoniano o un cammino hamiltoniano? Dimostra ogni risposta.
11. Trova il codice di Prüfer dell'albero su $[6]$ con archi $12$, $13$, $34$, $35$ e $56$. Quale albero su $[6]$ ha il codice $(4, 4, 4, 4)$? Quanti alberi ci sono sull'insieme dei vertici $[5]$?
12. Il grafo bipartito $G$ ha le parti $\{x_1, x_2, x_3, x_4\}$ e $\{y_1, y_2, y_3, y_4\}$, e gli archi $x_1 y_1$, $x_1 y_2$, $x_2 y_1$, $x_3 y_1$, $x_4 y_2$, $x_4 y_3$ e $x_4 y_4$. Trova un insieme che non soddisfa la condizione di Hall. Trova un accoppiamento massimo e una copertura minima dei vertici, e verifica il teorema di Kőnig su di essi.
13. Un grafo piano connesso ha 8 vertici e ogni sua faccia è delimitata da un triangolo. Quanti archi e quante facce ha? Dimostra che se $G$ è un grafo semplice con 11 vertici, allora $G$ o il suo complementare non è planare. La ruota $W_n$ è il ciclo $C_n$ con un vertice in più unito a tutti gli $n$ vertici del ciclo. Trova i numeri cromatici di $W_5$ e $W_6$.
14. Dimostra che $R(3, 3) = 6$. Poi usa la divisione in un vertice per dimostrare che $R(3, 4) \le 10$.

## Probabilità e costo

15. Una moneta equilibrata viene lanciata 10 volte. Trova il valore atteso del numero di $i \in \{1, \dots, 9\}$ tali che i lanci $i$ e $i + 1$ diano entrambi testa. Poi sia $X$ il numero di teste in 100 lanci e usa la disuguaglianza di Chebyshev per limitare $\mathbb{P}(\lvert X - 50 \rvert \ge 10)$.
16. Usa il teorema master per determinare la crescita di $T(n)$ nei casi $T(n) = 4T(n/2) + n^2$, $T(n) = 3T(n/2) + n$, $T(n) = 2T(n/2) + n^2$ e $T(n) = T(n/2) + 1$. Quale di questi è il costo della ricerca binaria?
17. Il grafo ha vertici $s, a, b, c, t$ e archi $sa$, $sb$, $ab$, $ac$, $bc$, $at$ e $ct$, con pesi $w(sa) = 4$, $w(sb) = 1$, $w(ab) = 2$, $w(ac) = 1$, $w(bc) = 5$, $w(at) = 6$ e $w(ct) = 3$. Esegui l'algoritmo di Dijkstra da $s$. Indica l'ordine in cui l'algoritmo conclude i vertici, le distanze e un cammino minimo da $s$ a $t$. Quale passaggio della dimostrazione di correttezza usa il fatto che i pesi non sono negativi?

## Da dove cominciare

Se ne hai fatte giuste 14 o più, hai raggiunto il traguardo. Continua pure con i libri nella @sec:d1-where-next. Se sbagli delle domande in una parte, rileggi le sezioni indicate nelle relative risposte e rifai le domande di quella parte una settimana dopo.
