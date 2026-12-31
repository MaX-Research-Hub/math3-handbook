---
title: "Il test della somma dei ranghi"
source: content/P2-statistics/08-rank-permutation-tests/04-perm-rank-sum.md
source_hash: "a1713031"
translator: agent
reviewed_by: ""
---

Ora due campioni: $X_1, \dots, X_m$ da una legge continua $F$ e $Y_1, \dots, Y_n$ da una legge continua $G$, tutti indipendenti. L'ipotesi è $H_0 : F = G$. Sotto di essa gli $N = m + n$ valori formano un unico campione i.i.d. e per il @thm:perm-ranks-uniform ogni suddivisione dei ranghi $1, \dots, N$ nei due gruppi è ugualmente probabile.

## Due forme di una statistica

::: definition def:perm-rank-sum (Statistica della somma dei ranghi)
Assegna i ranghi agli $N$ valori del campione complessivo. La **statistica della somma dei ranghi** $W$ è la somma dei ranghi di $Y_1, \dots, Y_n$. La **statistica di Mann-Whitney** è il numero di coppie in cui la $Y$ è maggiore,
$$ U = \#\{(i, j) : X_i < Y_j\} . $$
Il **test della somma dei ranghi**, o test di Wilcoxon-Mann-Whitney, rifiuta $H_0$ quando $W$ è lontano dalla sua media $\frac{n(N+1)}{2}$.
:::

::: lean def:perm-rank-sum
:::

La @fig:perm-rank-sum mostra i ranghi di due campioni su una stessa linea, e la @fig:perm-u-grid mostra le coppie che $U$ conta.

::: proposition prop:perm-u-pairs (Somma dei ranghi e coppie)
Se i valori sono tutti diversi, $W = U + \frac{n(n+1)}{2}$.
:::

::: proof
Sia $Y_{(j)}$ il $j$-esimo valore più piccolo tra i valori $Y$. Sotto di esso, nel campione complessivo, ci sono $j - 1$ valori di $Y$ e gli $X_i$ con $X_i < Y_{(j)}$, quindi il suo rango è $j + \#\{i : X_i < Y_{(j)}\}$. Sommando su $j$ ottieni $W = \frac{n(n+1)}{2} + U$.
:::

::: lean prop:perm-u-pairs
:::

Le due forme hanno usi diversi. La somma dei ranghi è rapida da calcolare a mano. Il conteggio $U$ ha un significato: $\frac{U}{mn}$ è la quota di coppie con $X < Y$ e poiché $E \, 1\{X_i < Y_j\} = P(X < Y)$, è uno [[unbiased-estimator|stimatore non distorto]] di $P(X < Y)$. Sotto $H_0$ questa probabilità è $\frac12$.

::: figure fig:perm-rank-sum {fig=p2-perm-rank-sum width=0.82}
I tempi di attesa alla fermata dell'autobus di Lan (12 valori, vuoti) e Minh (15 valori, pieni) su una stessa linea, in unità di 10 minuti, con i rispettivi ranghi nel campione complessivo. I valori di Minh occupano la maggior parte dei ranghi alti.
:::

::: proposition prop:perm-rank-sum-moments (Media e varianza della somma dei ranghi)
Sotto $H_0$, $E W = \frac{n(N+1)}{2}$ e $\operatorname{Var} W = \frac{mn(N+1)}{12}$.
:::

::: proof
Per il @thm:perm-ranks-uniform ogni rango $R_i$ è uniforme su $\{1, \dots, N\}$, con media $\frac{N+1}{2}$ e varianza $\frac{N^2-1}{12}$. Tutte le coppie $R_i, R_j$ con $i \ne j$ hanno la stessa covarianza $c$. La somma di tutti gli $N$ ranghi è la costante $\frac{N(N+1)}{2}$, quindi
$$ 0 = \operatorname{Var} \sum_{i=1}^N R_i = N \frac{N^2 - 1}{12} + N(N-1) c , $$
e $c = -\frac{N+1}{12}$. Ora $W$ è una somma di $n$ ranghi, quindi $E W = \frac{n(N+1)}{2}$ e
$$ \operatorname{Var} W = n \frac{N^2-1}{12} - n(n-1) \frac{N+1}{12} = \frac{n(N+1)}{12} \bigl((N - 1) - (n - 1)\bigr) = \frac{mn(N+1)}{12} . $$
:::

::: lean prop:perm-rank-sum-moments
:::

## La legge esatta sotto l'ipotesi nulla

La legge di $U$ sotto $H_0$ è un conteggio. Tra gli $\binom{N}{n}$ ordinamenti ugualmente probabili delle $m$ lettere $x$ e delle $n$ lettere $y$, quanti ne hanno esattamente $u$ coppie con una $x$ davanti a una $y$? Guarda il valore massimo. Se è una $y$, sta dopo tutte le $m$ lettere $x$ e aggiunge $m$ coppie. Se è una $x$, non ne aggiunge nessuna.

::: algorithm alg:perm-rank-sum-null (La legge esatta di $U$ sotto l'ipotesi nulla)
1. Sia $c(i, j, u)$ il numero di ordinamenti di $i$ lettere $x$ e $j$ lettere $y$ con $u$ coppie $x$ davanti a $y$. Poni $c(i, 0, 0) = c(0, j, 0) = 1$.
2. Per $i = 1, \dots, m$ e $j = 1, \dots, n$, poni $c(i, j, u) = c(i, j-1, u-i) + c(i-1, j, u)$, ponendo il termine uguale a 0 quando il suo $u$ è fuori dai valori possibili.
3. Restituisci $P(U = u) = c(m, n, u) / \binom{N}{n}$ per $u = 0, \dots, mn$.
:::

```go file=examples/P2/rank/rank.go region=rank-sum-null
// c[i][j][u] counts the orders of i x's and j y's with u pairs x < y.
// The largest value is a y, which beats all i x's, or an x, which beats none.
c := make([][][]float64, m+1)
for i := range c {
    c[i] = make([][]float64, n+1)
    for j := range c[i] {
        c[i][j] = make([]float64, i*j+1)
        if i == 0 || j == 0 {
            c[i][j][0] = 1
            continue
        }
        for u := range c[i][j] {
            if u >= i {
                c[i][j][u] += c[i][j-1][u-i]
            }
            if u < len(c[i-1][j]) {
                c[i][j][u] += c[i-1][j][u]
            }
        }
    }
}
total := 0.0
for _, v := range c[m][n] {
    total += v
}
p := c[m][n]
for u := range p {
    p[u] /= total
}
return p
```

Mann e Whitney diedero questa ricorsione e le tavole della legge per campioni fino a 8 [@mann1947].

::: example ex:perm-bus-rank-sum (I tempi di attesa alla fermata)
Il Capitolo 9 ha confrontato i tempi di attesa alla fermata dell'autobus di Lan, $m = 12$ valori, e di Minh, $n = 15$ valori (@ex:boot-two-sample). I 27 valori sono tutti diversi. I ranghi di Minh danno $W = 252$, e $U = 132$ delle 180 coppie hanno il tempo di attesa di Lan più breve, quindi $\frac{U}{mn} = 0.733$ stima $P(X < Y)$. Sotto $H_0$, $E W = 210$ e $\operatorname{Var} W = \frac{12 \cdot 15 \cdot 28}{12} = 420$, una deviazione standard di 20.49. La legge esatta dell'@alg:perm-rank-sum-null dà il valore p bilaterale $2 P(U \ge 132) = 0.041$. L'approssimazione normale con la correzione di continuità dà $z = \frac{251.5 - 210}{20.49} = 2.03$ e il valore p 0.043.
:::

Il test della somma dei ranghi usa solo l'ordine dei valori, quindi l'attesa lunga di Minh, 6.39, conta come il rango più alto e niente di più. I test del Capitolo 9 su questi dati, basati sulle medie, hanno dato i valori p 0.051 e 0.088.

::: figure fig:perm-u-grid {fig=p2-perm-u-grid width=0.68}
La griglia $12 \times 15$ di coppie $(x_i, y_j)$ per i tempi di attesa alla fermata, con tutti e due i campioni ordinati. Una cella è ombreggiata quando $x_i < y_j$; 132 delle 180 celle sono ombreggiate. Sotto $H_0$ circa la metà lo sarebbe.
:::

## Valori uguali

I dati arrotondati contengono valori uguali. Assegna loro i ranghi medi (@def:perm-rank) e conta una coppia di valori uguali come un mezzo in $U$. Sotto $H_0$ i valori del campione complessivo sono ancora interscambiabili, quindi ogni suddivisione di questi ranghi medi nei due gruppi è ugualmente probabile. Il test esatto conta quindi le suddivisioni dei ranghi medi, cosa che un programma fa direttamente, e il suo livello resta esatto. Solo la formula della varianza cambia: ogni gruppo di $t$ valori uguali riduce $\operatorname{Var} W$ di $\frac{mn(t^3 - t)}{12 N(N-1)}$.

::: pitfall pit:perm-rank-sum-shape (Il test della somma dei ranghi non è un test di mediane)
Il test della somma dei ranghi scopre se $P(X < Y) \ne \frac12$. Quando $F$ e $G$ differiscono solo per una traslazione, questa è una differenza di mediane. Quando le loro forme differiscono, due leggi con la stessa mediana possono avere $P(X < Y)$ lontano da $\frac12$, e due leggi con mediane diverse possono avere $P(X < Y) = \frac12$. Chiarisci a quale domanda risponde il test prima di leggere il suo valore p come un'affermazione sulle mediane.
:::

::: check chk:perm-rank-sum
1. Campioni $x = (3.1, 5.4)$ e $y = (2.0, 4.2, 6.6)$. Trova $W$ e $U$, e verifica la @prop:perm-u-pairs.
2. Per $m = n = 10$, trova la media e la deviazione standard di $W$ sotto $H_0$.
3. Quanti ordinamenti di 2 lettere $x$ e 2 lettere $y$ hanno $U = 2$?
:::
