---
title: Il test dei ranghi con segno di Wilcoxon
source: content/P2-statistics/08-rank-permutation-tests/03-perm-signed-rank.md
source_hash: "ac946811"
translator: agent
reviewed_by: ""
---

Il test dei segni scarta le grandezze dei valori. Quando la legge è simmetrica, anche i ranghi delle grandezze portano informazioni, e un test può usarli con lo stesso controllo esatto del livello. Questa sezione calcola la legge sotto l'ipotesi nulla di quel test con una [[probability-generating-function|funzione generatrice]] e ne ricava uno stimatore.

## La statistica e la sua legge sotto l'ipotesi nulla

Siano $X_1, \dots, X_n$ un campione i.i.d. da una legge continua simmetrica rispetto a $\theta$, e testa $H_0 : \theta = 0$. Ordina le grandezze $|X_1|, \dots, |X_n|$ e sia $R_i^+$ il rango di $|X_i|$.

::: definition def:perm-signed-rank (Statistica dei ranghi con segno)
La **statistica dei ranghi con segno** è la somma dei ranghi delle grandezze dei valori positivi,
$$ W^+ = \sum_{i : X_i > 0} R_i^+ . $$
Il **test dei ranghi con segno di Wilcoxon** per $H_0 : \theta = 0$ rifiuta quando $W^+$ è lontano da $\frac{n(n+1)}{4}$.
:::

::: lean def:perm-signed-rank
:::

::: theorem thm:perm-signed-rank-null (La legge sotto l'ipotesi nulla della statistica dei ranghi con segno)
Sotto $H_0$, $W^+$ ha la legge di $\sum_{k=1}^n k B_k$, dove $B_1, \dots, B_n$ sono variabili di Bernoulli indipendenti con parametro $\frac12$. La sua funzione generatrice di probabilità è
$$ E z^{W^+} = 2^{-n} \prod_{k=1}^n (1 + z^k) , $$
e la sua legge è simmetrica rispetto a $\frac{n(n+1)}{4}$.
:::

::: proof
Supponi che $X$ abbia una legge continua simmetrica rispetto a 0, e sia $t \ge 0$. La simmetria dà $P(0 < X \le t) = P(-t \le X < 0)$, e $P(X = 0) = 0$, quindi $P(X > 0, |X| \le t) = \frac12 P(|X| \le t)$. Così il segno di $X$ è indipendente da $|X|$ ed è positivo con probabilità $\frac12$. Per il campione, i segni sono allora monete equilibrate indipendenti, indipendenti dal vettore delle grandezze.

Sia $D_k$ l'indice del valore la cui grandezza ha rango $k$, e $B_k = 1$ quando $X_{D_k} > 0$. Gli indici $D_k$ dipendono solo dalle grandezze, quindi date le grandezze, $B_1, \dots, B_n$ sono monete indipendenti ed equilibrate. La loro legge non dipende dalle grandezze, quindi sono monete indipendenti ed equilibrate anche senza condizione. Ora $W^+ = \sum_k k B_k$. La funzione generatrice di $k B_k$ è $\frac{1 + z^k}{2}$ e la funzione generatrice di una somma di termini indipendenti è il prodotto (@thm:pgf-sum-independent). Sostituire ogni $B_k$ con $1 - B_k$ mantiene la legge e trasforma $W^+$ in $\frac{n(n+1)}{2} - W^+$, e questo dà la simmetria.
:::

::: lean thm:perm-signed-rank-null
:::

La legge non dipende dalla legge simmetrica dei dati. Sviluppando il prodotto la si ottiene: il coefficiente di $z^w$ conta i sottoinsiemi di $\{1, \dots, n\}$ con somma $w$. Per $n = 3$, $(1 + z)(1 + z^2)(1 + z^3) = 1 + z + z^2 + 2z^3 + z^4 + z^5 + z^6$, quindi $P(W^+ = 3) = \frac{2}{8}$.

::: proposition prop:perm-signed-rank-moments (Media e varianza)
Sotto $H_0$, $E W^+ = \frac{n(n+1)}{4}$ e $\operatorname{Var} W^+ = \frac{n(n+1)(2n+1)}{24}$.
:::

::: proof
Per il @thm:perm-signed-rank-null, $E W^+ = \sum_k \frac k2 = \frac{n(n+1)}{4}$, e per indipendenza $\operatorname{Var} W^+ = \sum_k \frac{k^2}{4} = \frac{n(n+1)(2n+1)}{24}$.
:::

::: lean prop:perm-signed-rank-moments
:::

Per $n$ grande, $W^+$ ha una legge vicina a quella normale con questi momenti. La forma del prodotto dà un algoritmo esatto, che moltiplica un fattore $1 + z^k$ alla volta.

::: algorithm alg:perm-signed-rank-null (La legge esatta sotto l'ipotesi nulla di $W^+$)
1. Poni $c(0) = 1$ e $c(w) = 0$ per $w = 1, \dots, \frac{n(n+1)}{2}$.
2. Per $k = 1, \dots, n$, e per $w$ da $\frac{k(k+1)}{2}$ scendendo fino a $k$, poni $c(w) \leftarrow c(w) + c(w - k)$.
3. Restituisci $P(W^+ = w) = 2^{-n} c(w)$.
:::

Il ciclo su $w$ va all'indietro, così ogni $c(w - k)$ è ancora il conteggio prima dell'ingresso del rango $k$. Il lavoro è dell'ordine di $n^3$. In Go:

```go file=examples/P2/rank/rank.go region=signed-rank-null
c := make([]float64, n*(n+1)/2+1) // c[w] = number of sign patterns with W+ = w
c[0] = 1
for k := 1; k <= n; k++ { // give rank k a sign
    for w := k * (k + 1) / 2; w >= k; w-- {
        c[w] += c[w-k] // rank k positive adds k to W+
    }
}
scale := math.Pow(2, -float64(n))
for w := range c {
    c[w] *= scale
}
return c
```

Per $n = 10$ l'algoritmo dà $P(W^+ \le 8) = \frac{25}{1024} = 0.024$ e $P(W^+ \le 10) = \frac{43}{1024} = 0.042$. Un test unilaterale al livello 0.05 rifiuta quando $W^+ \le 10$, e un test bilaterale al livello 0.05 rifiuta quando $W^+ \le 8$ oppure $W^+ \ge 47$. La @fig:perm-signed-rank-null confronta la legge esatta con l'approssimazione normale.

::: figure fig:perm-signed-rank-null {fig=p2-perm-signed-rank-null width=0.68}
La legge esatta sotto l'ipotesi nulla di $W^+$ per $n = 10$ (barre), con la densità normale di media 27.5 e varianza 96.25 (curva).
:::

::: example ex:perm-darwin (Il mais di Darwin)
Darwin coltivò 15 coppie di piante di mais in vasi, in ogni coppia una pianta nata da impollinazione incrociata e una da autoimpollinazione, e ne misurò le altezze. Fisher analizzò le differenze, incrociata meno autoimpollinata, in ottavi di pollice [@fisher1935, Sezione 21]:
$$ 49, \; -67, \; 8, \; 16, \; 6, \; 23, \; 28, \; 41, \; 14, \; 29, \; 56, \; 24, \; 75, \; 60, \; -48 . $$
I valori sono quelli dell'insieme di dati ZeaMays nel pacchetto R HistData. Due differenze sono negative. Le loro grandezze 67 e 48 hanno i ranghi 14 e 10 tra le 15 grandezze, quindi $W^- = 24$ e $W^+ = 120 - 24 = 96$. Per l'@alg:perm-signed-rank-null, $P(W^+ \ge 96) = P(W^+ \le 24) = \frac{676}{32768} = 0.021$, e il valore p bilaterale è 0.041. L'approssimazione normale, con media 60 e deviazione standard 17.61, dà $\Phi\bigl(\frac{24.5 - 60}{17.61}\bigr) = 0.022$ per un lato. Il test $t$ dà $t = 2.15$ e il valore p bilaterale 0.050.
:::

## Lo stimatore di Hodges-Lehmann

Un test dà uno stimatore: prendi il valore di $\theta$ che il test trova più accettabile. Per il test dei ranghi con segno serve una seconda descrizione di $W^+$. Le **medie di Walsh** del campione sono le $\frac{n(n+1)}{2}$ medie $\frac{X_i + X_j}{2}$ con $i \le j$.

::: lemma lem:perm-walsh (La statistica dei ranghi con segno conta le medie di Walsh)
Se le grandezze sono tutte diverse, $W^+$ è il numero di medie di Walsh positive.
:::

::: proof
Una media di Walsh $\frac{X_i + X_j}{2}$ è positiva quando il valore con la grandezza maggiore è positivo. Un $X_j$ positivo la cui grandezza ha rango $r$ è quello con la grandezza maggiore in esattamente $r$ coppie $\{i, j\}$, contando la coppia con $i = j$. Sommando sui valori positivi ottieni $W^+$.
:::

::: lean lem:perm-walsh
:::

Quindi il test di $H_0 : \theta = \theta_0$ usa il numero di medie di Walsh sopra $\theta_0$. Sotto l'ipotesi, questo numero ha il centro in metà delle medie. Il valore di $\theta_0$ che mette metà delle medie di Walsh da ogni parte è la loro mediana.

::: definition def:perm-hodges-lehmann (Stimatore di Hodges-Lehmann)
Lo **stimatore di Hodges-Lehmann** del centro $\theta$ di una legge simmetrica è la mediana delle medie di Walsh $\frac{X_i + X_j}{2}$, $1 \le i \le j \le n$.
:::

::: lean def:perm-hodges-lehmann
:::

Per i dati di Darwin, le 120 medie di Walsh hanno mediana 25 ottavi di pollice, che è 3.1 pollici (@fig:perm-walsh). La media è 20.9 e la mediana 24. La stima 25 è un po' sopra tutte e due. Come la mediana, lo stimatore resiste a qualche valore anomalo, e come la media, usa tutti i dati. Hodges e Lehmann lo proposero nel 1963 [@hodges1963].

::: figure fig:perm-walsh {fig=p2-perm-walsh width=0.82}
Le 15 differenze di Darwin (riga superiore) e le loro 120 medie di Walsh (punti sotto, impilate in classi di ampiezza 4). La linea tratteggiata è la mediana delle medie di Walsh, 25, la stima di Hodges-Lehmann.
:::

Invertendo il test nello stesso modo si ottiene un intervallo di confidenza per $\theta$ tra due statistiche d'ordine delle medie di Walsh. Con $n = 15$ e $P(W^+ \le 25) = 0.024$, l'intervallo dalla 26ª media di Walsh più piccola alla 26ª più grande ha livello di confidenza $1 - 2 \cdot 0.024 = 0.952$. Per i dati di Darwin è $[4.0, 41.5]$ ottavi di pollice.

::: check chk:perm-signed-rank
1. Trova la legge sotto l'ipotesi nulla di $W^+$ per $n = 2$.
2. Per il campione $-1.5, 0.4, 2.2, 3.1$, trova $W^+$ e le quattro medie di Walsh che coinvolgono $-1.5$.
3. Perché il test dei ranghi con segno richiede una legge simmetrica, mentre il test dei segni no?
:::
