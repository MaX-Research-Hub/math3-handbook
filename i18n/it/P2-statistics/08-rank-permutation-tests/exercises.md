---
title: Esercizi
source: content/P2-statistics/08-rank-permutation-tests/exercises.md
source_hash: "4a6e40eb"
translator: agent
reviewed_by: ""
---

::: exercise exr:perm-sign-small {level=1}
Kenji confronta due percorsi per la scuola in 12 giorni, e ogni giorno cronometra tutti e due. Il nuovo percorso è più veloce in 9 giorni e più lento in 3.

1. Trova il valore p bilaterale del test dei segni per «nessuna differenza nella mediana».
2. Quanti giorni su 12 devono favorire un percorso perché il test dei segni bilaterale rifiuti al livello 0.05? Trova il livello esatto di questo test.
:::

::: exercise exr:perm-rank-sum-small {level=1}
Due campioni sono $x = (1.8, 3.1, 2.4)$ e $y = (2.9, 4.0, 3.6, 5.2)$.

1. Assegna i ranghi ai 7 valori insieme. Trova la somma dei ranghi $W$ del campione $y$ e il numero $U$ di coppie con $x_i < y_j$, e verifica la @prop:perm-u-pairs.
2. Trova la somma dei ranghi $W_x$ del campione $x$. Elenca i sottoinsiemi di 3 ranghi tra 7 la cui somma è al più $W_x$, e trova il valore p unilaterale esatto per «$y$ tende a essere più grande».
:::

::: exercise exr:perm-spearman-five {level=1}
Cinque studenti dichiarano le loro ore di studio, $x = (2, 3, 5, 6, 8)$, e i loro voti, $y = (61, 58, 70, 66, 79)$.

1. Trova $\rho_s$ e il $\tau$ di Kendall.
2. La correlazione di Pearson dei dati è $r = 0.901$. Un errore di battitura trasforma il voto 79 in 790. Quali tra $r$, $\rho_s$ e $\tau$ cambiano?
:::

::: exercise exr:perm-signed-rank-four {level=2}
1. Elenca gli 16 schemi di segni per $n = 4$ e mostra che la legge sotto l'ipotesi nulla di $W^+$ su $0, 1, \dots, 10$ è $\frac{1}{16}(1, 1, 1, 2, 2, 2, 2, 2, 1, 1, 1)$.
2. Verifica la media e la varianza della @prop:perm-signed-rank-moments per questa legge.
3. Mostra che con $n = 4$ nessun test dei ranghi con segno bilaterale di livello 0.05 rifiuta mai. Qual è il più piccolo $n$ per cui può succedere?
:::

::: exercise exr:perm-rank-moments {level=2}
Sia $(R_1, \dots, R_N)$ uniforme sulle permutazioni di $1, \dots, N$, come nel @thm:perm-ranks-uniform.

1. Mostra che $E R_i = \frac{N+1}{2}$ e $\operatorname{Var} R_i = \frac{N^2 - 1}{12}$.
2. Usa $\sum_i R_i = \frac{N(N+1)}{2}$ per mostrare che $\operatorname{Cov}(R_i, R_j) = -\frac{N+1}{12}$ per $i \ne j$.
3. Deduci la media e la varianza della somma dei ranghi $W$ dalla @prop:perm-rank-sum-moments.
:::

::: exercise exr:perm-hodges-lehmann {level=2}
Cinque differenze accoppiate sono $1.1, -0.4, 2.3, 0.7, 1.5$.

1. Elenca le 15 medie di Walsh e trova la stima di Hodges-Lehmann. Confrontala con la media e la mediana.
2. Trova $W^+$ e il valore p unilaterale esatto del test dei ranghi con segno per $\theta = 0$ contro $\theta > 0$.
:::

::: exercise exr:perm-median-interval {level=2}
1. Per $n = 15$, mostra che $[X_{(4)}, X_{(12)}]$ è un intervallo di confidenza per la mediana con livello di confidenza $0.965$, e che $[X_{(5)}, X_{(11)}]$ ha livello di confidenza $0.882$.
2. Trova il primo intervallo per le differenze di Darwin dell'@ex:perm-darwin, e confrontalo con l'intervallo del test dei ranghi con segno.
:::

::: exercise exr:perm-two-sample-three {level=2}
Due campioni di 3 sono $x = (12, 15, 19)$ e $y = (8, 10, 11)$.

1. Trova i valori p di permutazione unilaterale e bilaterale per $\bar x - \bar y$.
2. Mostra che il test della somma dei ranghi dà qui gli stessi valori p. Spiega perché nessun test bilaterale basato sulle 20 suddivisioni può raggiungere un valore p inferiore a 0.1.
:::

::: exercise exr:perm-kw-two-groups {level=2}
Prendi $k = 2$ gruppi nella @def:perm-kruskal-wallis, con dimensioni $m$ e $n$ e $N = m + n$. Sia $W$ la somma dei ranghi del secondo gruppo.

1. Mostra che $n_1 (\bar R_1 - \frac{N+1}{2}) + n_2 (\bar R_2 - \frac{N+1}{2}) = 0$.
2. Deduci che $H = \frac{(W - E W)^2}{\operatorname{Var} W}$, con i momenti della @prop:perm-rank-sum-moments. Quindi per due gruppi il test di Kruskal-Wallis coincide con il test della somma dei ranghi bilaterale con approssimazione normale.
:::

::: exercise exr:perm-ks-small {level=2}
1. Per $m = n = 2$, elenca i 6 ordinamenti del campione complessivo e trova la legge sotto l'ipotesi nulla di $D_{2,2}$.
2. Per $m = n = 3$, mostra che $P(D_{3,3} = 1) = \frac{2}{20}$, $P(D_{3,3} = \frac23) = \frac{10}{20}$ e $P(D_{3,3} = \frac13) = \frac{8}{20}$.
:::

::: exercise exr:perm-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/rank`.

1. Per $n = 8, 10, 15, 20$, usa `SignedRankNull` per trovare il più grande $c$ tale che $P(W^+ \le c) \le 0.025$. Confronta $c$ con il valore normale $\frac{n(n+1)}{4} - 1.96 \sqrt{\frac{n(n+1)(2n+1)}{24}}$.
2. Fai lo stesso per $U$ con `RankSumNull(m, m)` per $m = 5, 8, 10$.
3. Genera 2000 coppie di campioni normali di dimensione 5 con la stessa legge, ed esegui `PermutationTest` con `AbsDiffMeans` e $B = 99$ su ognuna. Stima la probabilità che $\hat p \le 0.05$.
:::

::: exercise exr:perm-spearman-null {level=3}
Siano $X$ e $Y$ indipendenti, con leggi continue, e siano $(X_i, Y_i)$ copie i.i.d.

1. Mostra che $\rho_s = \frac{12}{n(n^2 - 1)} \sum_i \bigl(R_i - \frac{n+1}{2}\bigr)\bigl(S_i - \frac{n+1}{2}\bigr)$, e che sotto indipendenza i ranghi $S$ sono uniformi e indipendenti dai ranghi $R$.
2. Usa l'@exr:perm-rank-moments per mostrare che $E \rho_s = 0$ e $\operatorname{Var} \rho_s = \frac{1}{n - 1}$.
3. Per i dati dell'@ex:perm-curved, con $n = 10$, confronta $\rho_s \sqrt{n - 1}$ con il quantile normale e con il valore p di permutazione $0.0068$.
:::

::: exercise exr:perm-randomized-level {level=3}
Il test dei segni bilaterale con $n = 9$ ha livelli $0.039$ e $0.180$ (@pit:perm-discrete-level).

1. Trova $\gamma$ tale che il test che rifiuta per $S \in \{0, 1, 8, 9\}$, e con probabilità $\gamma$ per $S \in \{2, 7\}$, abbia livello esattamente $0.05$.
2. Mostra che un [[randomized-test|test randomizzato]] (@def:hyt-randomized) di questo tipo esiste per ogni $\alpha$ e ogni $n$.
3. Due analisti con gli stessi dati possono arrivare a decisioni diverse con questo test. Discuti se il livello esatto vale questo prezzo.
:::

::: exercise exr:perm-are-laplace {level=3}
Usa la @prop:perm-are-sign e l'@eq:perm-are-wilcoxon.

1. Per la densità di Laplace $f(x) = \frac12 e^{-|x|}$, mostra che l'efficienza del test dei segni rispetto al test $t$ è 2, e quella del test di Wilcoxon è $\frac32$.
2. Per la densità uniforme su $[-\frac12, \frac12]$, mostra che le due efficienze sono $\frac13$ e 1.
3. Per la densità logistica del @chk:perm-efficiency, $\int f^2 = \frac16$. Trova l'efficienza del test di Wilcoxon.
:::

::: exercise exr:perm-wilcoxon1945 {level=4 source=wilcoxon1945}
Wilcoxon introdusse il test della somma dei ranghi per due campioni della stessa dimensione $n$ e trovò la sua legge sotto l'ipotesi nulla contando [@wilcoxon1945].

1. Mostra che la legge sotto l'ipotesi nulla della somma dei ranghi di uno dei campioni è simmetrica rispetto a $\frac{n(2n+1)}{2}$.
2. Per $n = 5$, conta i sottoinsiemi di 5 ranghi tra 10 con somma al più 17, e al più 19. Trova i valori p unilaterali.
3. Wilcoxon assegnò ai valori uguali la media dei loro ranghi. Mostra che i ranghi medi mantengono la somma $\frac{N(N+1)}{2}$ di tutti i ranghi, e che riducono la varianza del rango di un singolo valore.
:::

::: exercise exr:perm-mann-whitney {level=4 source=mann1947}
Mann e Whitney trovarono la legge sotto l'ipotesi nulla di $U$ per campioni di dimensioni diverse con una ricorsione e dimostrarono che $U$ è asintoticamente normale [@mann1947]. Sia $p_{m,n}(u) = P(U = u)$ sotto $H_0$, con $U = \#\{(i, j) : X_i < Y_j\}$.

1. Condiziona al fatto che il più grande tra gli $N = m + n$ valori sia un $X$ o un $Y$ per mostrare che
$$ p_{m,n}(u) = \frac{m}{N} \, p_{m-1,n}(u) + \frac{n}{N} \, p_{m,n-1}(u - m) . $$
2. Usa la ricorsione e l'induzione su $N$ per dimostrare che $E U = \frac{mn}{2}$ e $\operatorname{Var} U = \frac{mn(N+1)}{12}$.
3. Confronta la ricorsione con quella dell'@alg:perm-rank-sum-null.
:::

::: exercise exr:perm-hodges-lehmann-source {level=4 source=hodges1956}
Hodges e Lehmann dimostrarono la maggiorazione del @thm:perm-hodges-lehmann-bound e si chiesero quanto grande possa essere l'efficienza [@hodges1956].

1. Sia $f_c = (1 - \varepsilon)\varphi + \varepsilon \varphi_c$, dove $\varphi$ è la densità normale standard, $\varphi_c(x) = \frac1c \varphi(\frac xc)$ e $0 < \varepsilon < 1$. Mostra che $\int f_c^2 \ge \frac{(1 - \varepsilon)^2}{2\sqrt\pi}$.
2. Deduci che l'efficienza del test di Wilcoxon rispetto al test $t$ tende a infinito per $c \to \infty$.
3. Mostra che l'efficienza del test di Wilcoxon rispetto al test dei segni è $\frac{3 (\int f^2)^2}{f(0)^2}$, e calcolala per le leggi normale e uniforme.
:::

## Approfondimento

- Un test dei ranghi scarta le grandezze dei valori e conserva solo il loro ordine. Discuti un studio in cui le grandezze sono così importanti che un test dei ranghi porterebbe fuori strada, e uno in cui l'ordine è l'unica cosa affidabile.
- Il test di permutazione dei fagioli di Sara si basa sulla sua scelta casuale delle piante. Discuti che cosa cambierebbe se avesse messo il fertilizzante sulle 4 piante più vicine alla finestra.
- Due test sugli stessi dati danno valori p pari a 0.041 e 0.075. Discuti che cosa dovrebbe dire una relazione, e perché il test va scelto prima di guardare i dati.
