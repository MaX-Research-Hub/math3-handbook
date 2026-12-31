---
title: "Più gruppi e correlazione tra ranghi"
source: content/P2-statistics/08-rank-permutation-tests/06-perm-kruskal.md
source_hash: "4600fc81"
translator: agent
reviewed_by: ""
---

Il test della somma dei ranghi confronta due gruppi. La stessa idea confronta $k$ gruppi e misura anche come due variabili si muovono insieme. Questa sezione presenta il test di Kruskal e Wallis, le correlazioni tra ranghi di Spearman e Kendall e un test di permutazione per l'indipendenza.

## Il test di Kruskal-Wallis

Sia il gruppo $i$ formato da $n_i$ valori, per $i = 1, \dots, k$, con $N = n_1 + \dots + n_k$ in totale, e verifica l'ipotesi che tutti i gruppi provengano da un'unica legge continua. Assegna i ranghi agli $N$ valori dei due campioni e sia $\bar R_i$ il rango medio del gruppo $i$. Sotto $H_0$ ogni $\bar R_i$ è vicino al rango medio complessivo $\frac{N+1}{2}$.

::: definition def:perm-kruskal-wallis (Statistica di Kruskal-Wallis)
La **statistica di Kruskal-Wallis** è
$$ H = \frac{12}{N(N+1)} \sum_{i=1}^k n_i \Bigl(\bar R_i - \frac{N+1}{2}\Bigr)^2 . $$
Il **test di Kruskal-Wallis** rifiuta $H_0$ per valori grandi di $H$.
:::

::: lean def:perm-kruskal-wallis
:::

Per $k = 2$, $H$ è il quadrato della somma dei ranghi standardizzata, $\frac{(W - E W)^2}{\operatorname{Var} W}$. In generale $H$ è una statistica di rango, quindi la sua legge sotto l'ipotesi nulla è la stessa per ogni legge continua e un programma può calcolarla permutando i ranghi. Il suo valore medio e il suo limite sono semplici.

::: proposition prop:perm-kruskal-wallis-limit (Il valore medio e il limite di $H$) {lean="none: needs the central limit theorem for samples without replacement; Mathlib does not have it"}
Sotto $H_0$, se i valori sono tutti diversi, $E H = k - 1$. Quando ogni $n_i \to \infty$, $H$ converge in distribuzione alla [[chi-squared-distribution|legge chi-quadrato]] $\chi^2(k - 1)$.
:::

::: proof
Dimostriamo il valore medio ed enunciamo solo il limite [@kruskal1952]. I ranghi nel gruppo $i$ sono $n_i$ estrazioni senza reinserimento da $\{1, \dots, N\}$. Per la covarianza $-\frac{N+1}{12}$ di due ranghi, trovata nella dimostrazione della @prop:perm-rank-sum-moments,
$$ \operatorname{Var} \bar R_i = \frac{1}{n_i^2} \Bigl( n_i \frac{N^2-1}{12} - n_i (n_i - 1) \frac{N+1}{12} \Bigr) = \frac{(N+1)(N - n_i)}{12 \, n_i} . $$
Poiché $E \bar R_i = \frac{N+1}{2}$, questa è $E(\bar R_i - \frac{N+1}{2})^2$. Quindi $E H = \frac{12}{N(N+1)} \sum_i \frac{(N+1)(N - n_i)}{12} = \frac1N \sum_i (N - n_i) = k - 1$.
:::

::: example ex:perm-three-groups (Tre fertilizzanti)
Tom, Ana e Kenji provano ognuno un fertilizzante sulle loro aiuole di pomodori e annotano il raccolto di ogni aiuola in chilogrammi (simulato, seme 81):

- Tom: 21.1, 21.6, 18.6, 21.0, 22.5, 20.1;
- Ana: 24.7, 24.3, 21.5, 23.3, 23.2;
- Kenji: 26.2, 24.1, 19.9, 24.3, 24.9, 23.9.

I due valori 24.3 condividono il rango medio 13.5. Le somme dei ranghi sono 28, 53.5 e 71.5, quindi i ranghi medi sono 4.67, 10.70 e 11.92 rispetto al valore complessivo 9 (@fig:perm-kruskal). Allora $H = 6.99$ e la legge $\chi^2(2)$ dà il valore p $e^{-H/2} = 0.030$. Un test di permutazione Monte Carlo sui ranghi con $B = 9999$ (seme 82) dà 0.021.
:::

::: figure fig:perm-kruskal {fig=p2-perm-kruskal width=0.82}
I raccolti dei tre gruppi dell'@ex:perm-three-groups (a sinistra) e i loro ranghi nel campione complessivo di 17 (a destra). Le barre corte sono i ranghi medi 4.67, 10.70 e 11.92, e la linea tratteggiata è il rango medio complessivo 9.
:::

Il Capitolo 11 confronta le medie dei gruppi con il test $F$ dell'analisi della varianza. Il test di Kruskal-Wallis ne è la versione basata sui ranghi, con lo stesso uso e senza modello normale.

## Correlazione di rango

Per coppie $(X_1, Y_1), \dots, (X_n, Y_n)$, la [[correlation|correlazione]] misura quanto i punti sono vicini a una retta. I ranghi misurano qualcosa di più ampio: quanto la relazione è vicina a essere monotona. Sia $R_i$ il rango di $X_i$ tra i valori di $X$ e $S_i$ il rango di $Y_i$ tra i valori di $Y$.

::: definition def:perm-spearman (Correlazioni di rango di Spearman e Kendall)
La **correlazione tra ranghi di Spearman** $\rho_s$ è la correlazione delle coppie $(R_i, S_i)$. Chiama le coppie $i < j$ concordanti quando $(X_i - X_j)(Y_i - Y_j) > 0$ e discordanti quando è negativa. Con $C$ coppie concordanti e $D$ coppie discordanti, il **tau di Kendall** è $\tau = \frac{C - D}{n(n-1)/2}$.
:::

::: lean def:perm-spearman
:::

Tutti e due appartengono a $[-1, 1]$ e tutti e due valgono 1 quando $Y$ è una funzione crescente di $X$, anche quando la funzione è curva. Se i valori sono tutti diversi, $\sum_i R_i = \sum_i S_i = \frac{n(n+1)}{2}$ e $\sum_i R_i^2 = \sum_i S_i^2 = \frac{n(n+1)(2n+1)}{6}$. Ponendo $d_i = R_i - S_i$, questo dà la formula
$$ \rho_s = 1 - \frac{6 \sum_i d_i^2}{n(n^2 - 1)} . $$ {#eq:perm-spearman-d}

::: example ex:perm-curved (Una relazione curva)
Dieci coppie sono state simulate con $Y = e^X$ più rumore (seme 83). La correlazione è $r = 0.846$, $\rho_s$ di Spearman è $0.809$ e $\tau$ di Kendall è $0.674$ (@fig:perm-spearman). Il punto con $y = 33.9$ alza $r$. Nei ranghi è solo un passo più in alto del precedente.
:::

::: figure fig:perm-spearman {fig=p2-perm-spearman width=0.82}
A sinistra: le dieci coppie dell'@ex:perm-curved, una nube curva e crescente con un punto ben sopra gli altri. A destra: le stesse coppie come ranghi $(R_i, S_i)$, che salgono lungo la griglia $10 \times 10$ vicino alla diagonale. Il punto lontano è l'angolo in alto a destra, di un passo sopra il successivo.
:::

## Un test di permutazione per l'indipendenza

Se le coppie sono i.i.d. e $X$ è indipendente da $Y$, allora fissati i valori di $X$, i valori di $Y$ formano un campione i.i.d., quindi sono interscambiabili. Perciò ogni assegnazione dei valori di $Y$ ai valori di $X$ ha la stessa probabilità e il @thm:perm-exact-level si applica con permutazioni dei valori di $Y$. Come statistica va bene qualsiasi misura di dipendenza. Sotto $H_0$, $\rho_s$ ha valore medio 0 e varianza $\frac{1}{n-1}$ (@exr:perm-spearman-null). Per i dati dell'@ex:perm-curved, $9999$ permutazioni (seme 84) danno $|\rho_s| \ge 0.809$ in 67 casi, e $\hat p = \frac{68}{10\,000} = 0.0068$.

::: check chk:perm-kruskal
1. Tre gruppi di 2 valori hanno somme dei ranghi 3, 7 e 11. Calcola $H$.
2. Cinque coppie hanno i ranghi $(1, 2), (2, 1), (3, 3), (4, 5), (5, 4)$. Calcola $\rho_s$ con l'@eq:perm-spearman-d.
3. Per le coppie della domanda 2, trova $C$, $D$ e $\tau$.
:::
