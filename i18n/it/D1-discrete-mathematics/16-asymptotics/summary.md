---
title: Riepilogo
source: content/D1-discrete-mathematics/16-asymptotics/summary.md
source_hash: "c4c7ee58"
translator: agent
reviewed_by: ""
---

- Il tempo di esecuzione di un algoritmo è il numero massimo di passi su un input di dimensione $n$ (@def:running-time). Un invariante di ciclo vale prima e dopo ogni passaggio di un ciclo e, insieme alla condizione di arresto, dimostra la correttezza del ciclo (@def:loop-invariant). La ricerca binaria esegue al massimo $\lfloor \log_2 n \rfloor + 1$ giri (@prop:asy-binary-search).
- $f(n) = O(g(n))$ significa $|f(n)| \le C |g(n)|$ per ogni $n \ge n_0$ (@def:big-o). $\Omega$ dà la stima dal basso (@def:big-omega) e $\Theta$ dà entrambe le stime (@def:big-theta). Le regole per costanti, somme, prodotti, catene e somme di termini danno la maggior parte delle stime senza costanti (@thm:big-o-rules) e un polinomio di grado $d$ con coefficiente direttivo positivo è $\Theta(n^d)$ (@cor:asy-polynomial).
- I logaritmi crescono più lentamente delle potenze, le potenze più lentamente degli esponenziali e gli esponenziali più lentamente di $n!$ (@prop:growth-hierarchy). I numeri armonici soddisfano $\ln(n + 1) \le H_n \le 1 + \ln n$ (@prop:harmonic-log) e $\log_2 n! = \Theta(n \log n)$ (@eq:asy-log-factorial).
- L'ordinamento per inserimento è corretto ed esegue tra $I$ e $I + n - 1$ confronti su una lista con $I$ inversioni, $\binom{n}{2}$ nel caso peggiore e circa $n^2/4$ in media (@prop:asy-insertion-cost).
- L'ordinamento per fusione è corretto (@thm:merge-sort-correct) ed esegue al massimo $n \lceil \log_2 n \rceil$ confronti (@prop:asy-merge-cost). I tempi misurati sul nostro server crescono con gli esponenti 2,09 e 0,98 (@fig:timing-plot).
- Il teorema master risolve $T(n) = a T(n/b) + c n^d$: il risultato è $\Theta(n^d)$, $\Theta(n^d \log n)$ oppure $\Theta(n^{\log_b a})$ a seconda che $a$ sia minore, uguale o maggiore di $b^d$ (@thm:master-theorem). Dà $\Theta(n^{\log_2 3})$ per la moltiplicazione di Karatsuba.
- L'algoritmo di Dijkstra trova le distanze da un vertice in un grafo con pesi non negativi (@thm:dijkstra-correct). Non funziona con pesi negativi (@pit:asy-negative-weights). Con un heap binario richiede $O((n + m) \log n)$ passi.
- Un ordinamento per confronti è un albero decisionale (@def:asy-decision-tree) e richiede almeno $\lceil \log_2 n! \rceil$ confronti nel caso peggiore, quindi $\Omega(n \log n)$ (@thm:comparison-lower-bound).
- La classe P contiene i problemi con algoritmi a tempo di esecuzione polinomiale, e NP quelli le cui risposte sì hanno certificati verificabili in tempo polinomiale. La 3-colorazione dei grafi e il ciclo hamiltoniano sono NP-completi, e se P coincida con NP è ancora aperto.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $O(g(n))$ | una successione che è al più una costante per il valore assoluto di $g(n)$ per ogni $n$ abbastanza grande | @sec:big-o |
| $\Omega(g(n))$ | una successione che è almeno una costante positiva per il valore assoluto di $g(n)$ per ogni $n$ abbastanza grande | @sec:big-o |
| $\Theta(g(n))$ | una successione che è sia $O(g(n))$ sia $\Omega(g(n))$ | @sec:big-o |
| $H_{n}$ | l'$n$-esimo numero armonico $1 + 1/2 + \dots + 1/n$ | @sec:comparing-growth |
