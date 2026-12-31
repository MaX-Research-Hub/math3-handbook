---
title: Il test di Kolmogorov-Smirnov
source: content/P2-statistics/08-rank-permutation-tests/07-perm-ks.md
source_hash: "67b44015"
translator: agent
reviewed_by: ""
---

I test visti finora riguardavano un centro. A volte la domanda riguarda tutta la legge: questi dati provengono dalla legge $F_0$? La [[empirical-distribution-function|funzione di ripartizione empirica]] $F_n$ (@def:desc-ecdf) stima tutta la legge, e la sua distanza massima da $F_0$ dà un [[goodness-of-fit-test|test di adattamento]] la cui legge sotto l'ipotesi nulla è la stessa per ogni $F_0$ continua. A differenza del test chi-quadrato della @prop:hyt-pearson-lr, non richiede di raggruppare i dati in classi.

## La statistica

::: definition def:perm-ks (Statistica di Kolmogorov-Smirnov)
Per un campione i.i.d. con funzione di ripartizione empirica $F_n$ e una funzione di ripartizione continua $F_0$, la **statistica di Kolmogorov-Smirnov** è
$$ D_n = \sup_x |F_n(x) - F_0(x)| . $$
Il **test di Kolmogorov-Smirnov** di $H_0$: «la legge è $F_0$» rifiuta per $D_n$ grandi.
:::

::: lean def:perm-ks
:::

Per il [[glivenko-cantelli-theorem|teorema di Glivenko-Cantelli]], $D_n \to 0$ quasi certamente sotto $H_0$ (@thm:desc-glivenko-cantelli). Sotto un'altra legge $F$, $D_n$ tende a $\sup_x |F(x) - F_0(x)| > 0$. P1 diceva che la legge di $D_n$ sotto $H_0$ non dipende da $F_0$ (@prop:sim-ks-free) e lasciava la dimostrazione come esercizio. Ecco la dimostrazione, con una formula che calcola $D_n$ in $n$ passi.

::: theorem thm:perm-ks-distribution-free (La statistica non dipende da $F_0$)
Siano $X_1, \dots, X_n$ i.i.d. con una funzione di ripartizione continua $F_0$. Allora
$$ D_n = \max_{1 \le i \le n} \max\Bigl(\frac in - F_0(X_{(i)}), \; F_0(X_{(i)}) - \frac{i-1}{n}\Bigr) , $$
e $D_n$ ha la legge della stessa espressione con $F_0(X_{(i)})$ sostituito dalle statistiche d'ordine $U_{(i)}$ di $n$ variabili uniformi i.i.d. su $[0, 1]$.
:::

::: proof
Poni $x_{(0)} = -\infty$ e $x_{(n+1)} = \infty$, con $F_0(x_{(0)}) = 0$ e $F_0(x_{(n+1)}) = 1$. Su $[x_{(i)}, x_{(i+1)})$ la funzione $F_n$ vale $\frac in$, e $F_0$ cresce da $F_0(x_{(i)})$ fino al suo limite sinistro $F_0(x_{(i+1)})$, per continuità. Quindi l'estremo superiore di $|F_n - F_0|$ lì è il maggiore tra $|\frac in - F_0(x_{(i)})|$ e $|F_0(x_{(i+1)}) - \frac in|$. Ognuno tra $\pm(\frac in - F_0(x_{(i)}))$ e $\pm(F_0(x_{(i+1)}) - \frac in)$ è al più un termine della formula, poiché $F_0(x_{(i)}) - \frac in < F_0(x_{(i)}) - \frac{i-1}{n}$ e $\frac in - F_0(x_{(i+1)}) < \frac{i+1}{n} - F_0(x_{(i+1)})$. Viceversa ogni termine della formula è un valore o un limite sinistro di $F_n - F_0$ o $F_0 - F_n$. Quindi $D_n$ è il massimo dei termini.

Sia $U_i = F_0(X_i)$. Per $u \in (0, 1)$, sia $q = \max\{x : F_0(x) = u\}$, che esiste poiché $F_0$ è continua e tende a 0 e 1. Allora $F_0(x) \le u$ esattamente quando $x \le q$, quindi $P(U_i \le u) = F_0(q) = u$: ogni $U_i$ è uniforme su $[0, 1]$, e le $U_i$ sono indipendenti. Poiché $F_0$ è non decrescente, $F_0(X_{(i)})$ è la $i$-esima più piccola delle $U_j$. Quindi $D_n$ è la stessa funzione di $U_{(1)}, \dots, U_{(n)}$ per ogni $F_0$ continua.
:::

::: lean thm:perm-ks-distribution-free
:::

```go file=examples/P2/rank/ks.go region=ks
xs := slices.Sorted(slices.Values(x))
n := float64(len(xs))
d := 0.0
for i, v := range xs {
    u := F(v)
    // F_n jumps from i/n to (i+1)/n at xs[i]
    d = max(d, float64(i+1)/n-u, u-float64(i)/n)
}
return d
```

La legge esatta di $D_n$ per piccoli $n$ si ottiene dalle statistiche d'ordine uniformi, per simulazione o con un algoritmo esatto. Per $n$ grandi Kolmogorov trovò il limite [@kolmogorov1933b]: per $t > 0$,
$$ P(\sqrt n \, D_n \le t) \to K(t) = 1 - 2 \sum_{k=1}^\infty (-1)^{k-1} e^{-2k^2 t^2} . $$ {#eq:perm-kolmogorov}
Enunciamo il risultato senza dimostrazione. Poiché $K(1.36) = 0.9505$ e $K(1.224) = 0.900$, il test rifiuta al livello 0.05 quando $\sqrt n \, D_n > 1.36$. La @fig:perm-kolmogorov mostra quanto poco la legge di $\sqrt n D_n$ sia diversa da $K$ già per $n = 50$. Smirnov pubblicò una tavola di $K$ nel 1948 [@smirnov1948].

::: figure fig:perm-kolmogorov {fig=p2-perm-kolmogorov width=0.68}
La funzione di ripartizione empirica di 5000 valori simulati di $\sqrt n D_n$ per $n = 50$ punti uniformi (seme 87), con il limite di Kolmogorov $K(t)$ come curva tratteggiata.
:::

::: example ex:perm-lan-ks (Le attese di Lan confrontate con una legge esponenziale)
La legge delle 12 attese dell'autobus di Lan (@ex:perm-bus-rank-sum) è esponenziale di media 1, cioè con un'attesa media di 10 minuti? Qui $F_0(x) = 1 - e^{-x}$. Le attese ordinate sono 0.02, 0.05, 0.11, 0.21, 0.29, 0.42, 0.49, 0.59, 0.60, 0.88, 1.09 e 2.66. Il massimo dei 24 termini della formula si ha in $x_{(9)} = 0.60$, dove $F_0(0.60) = 0.451$ e $F_n(0.60) = \frac{9}{12}$, quindi $D_{12} = 0.75 - 0.451 = 0.299$. La legge limite dà $1 - K(\sqrt{12} \cdot 0.299) = 1 - K(1.035) = 0.234$, e la legge esatta dà 0.191. Il test non rifiuta (@fig:perm-ks).
:::

::: figure fig:perm-ks {fig=p2-perm-ks width=0.68}
La funzione di ripartizione empirica delle 12 attese di Lan (gradini) confrontata con la funzione di ripartizione esponenziale di media 1 (curva). Il segmento verticale in $x = 0.60$ indica la distanza massima, $D_{12} = 0.299$.
:::

::: pitfall pit:perm-ks-estimated (Parametri stimati sugli stessi dati)
La legge sotto l'ipotesi nulla di $D_n$ suppone che $F_0$ sia fissata prima di vedere i dati. Supponi di stimare la media e la varianza di una legge normale sui dati e poi di calcolare $D_n$ rispetto alla legge stimata. Allora $F_0$ segue i dati, $D_n$ risulta più piccolo, e la tavola di $K$ dà valori p troppo grandi. Calcola la legge sotto l'ipotesi nulla per simulazione dal modello stimato, come fa il bootstrap parametrico del Capitolo 9 (@def:boot-parametric).
:::

## Due campioni

Per i campioni $X_1, \dots, X_m$ e $Y_1, \dots, Y_n$ con funzioni di ripartizione empiriche $F_m$ e $G_n$, la statistica per due campioni è $D_{m,n} = \sup_t |F_m(t) - G_n(t)|$. Tutte e due le funzioni cambiano solo nei punti dei dati, e i gradini dipendono solo dall'ordine dei valori dei due campioni. Quindi $D_{m,n}$ è una statistica di rango, e sotto $H_0 : F = G$ con $F$ continua la sua legge è la stessa per ogni $F$ (@thm:perm-ranks-uniform). Per $m, n \to \infty$, $\sqrt{mn/(m+n)} \, D_{m,n}$ ha anch'essa legge limite $K$.

Per le attese dell'autobus, $D_{12,15} = \frac{29}{60} = 0.483$, raggiunto in $t = 0.60$, dove $F_{12}(t) = \frac{9}{12}$ e $G_{15}(t) = \frac{4}{15}$. Il valore p esatto bilaterale, un conteggio sulle $\binom{27}{12}$ suddivisioni, è 0.061, e la legge limite dà $1 - K(1.248) = 0.089$. Per questi campioni piccoli il limite è una guida imprecisa.

::: check chk:perm-ks
1. Una singola osservazione $x_1$ viene confrontata con la legge uniforme su $[0, 1]$. Dimostra che $D_1 = \max(u, 1 - u)$ con $u = x_1$, e trova $P(D_1 \le 0.9)$.
2. Per $n = 400$, quali valori di $D_n$ fanno rifiutare il test al livello 0.05?
3. Perché $D_{m,n}$ è una statistica di rango?
:::
