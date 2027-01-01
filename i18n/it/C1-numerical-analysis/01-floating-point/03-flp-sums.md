---
title: Somme e prodotti
source: content/C1-numerical-analysis/01-floating-point/03-flp-sums.md
source_hash: "70906d1a"
translator: agent
reviewed_by: ""
---

Aggiungi $1$ e poi mille copie di $u = 2^{-53}$ in doppia precisione, da sinistra a destra. Ogni somma parziale $1 + u$ è un caso di parità, e viene arrotondata a $1$, quindi ogni termine va perso e la somma calcolata è $1$. Nell'altro ordine la somma $1000u$ dei termini piccoli è esatta, e l'ultima addizione dà $1.000000000000111$, il valore in doppia precisione più vicino a $1 + 1000u$. L'ordine conta, e questa sezione misura quanto.

## Somma ricorsiva

Il ciclo semplice aggiunge i termini uno alla volta a una somma corrente. È la somma ricorsiva.

```go file=examples/C1/floating/floating.go region=sum-recursive
s := 0.0
for _, xi := range x {
    s += xi // one rounding error at each step
}
return s
```

Sia $s_k = x_1 + \dots + x_k$ la somma parziale esatta e $\hat{s}_k$ quella calcolata, con $\hat{s}_1 = x_1$. Per l'@eq:flp-model ogni passo è
$$ \hat{s}_k = (\hat{s}_{k - 1} + x_k)(1 + \delta_k) , \qquad \lvert \delta_k \rvert \le u , \quad k = 2, \dots, n . $$ {#eq:flp-sum-step}

::: theorem thm:flp-recursive-sum (Errore della somma ricorsiva)
Siano $x_1, \dots, x_n$ numeri di $F$ con $nu < 1$, e sia $\hat{s}$ la loro somma calcolata da sinistra a destra nel modello standard. Allora
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \qquad \lvert \theta_1 \rvert \le \gamma_{n - 1} , \quad \lvert \theta_i \rvert \le \gamma_{n - i + 1} \ (i \ge 2) , $$ {#eq:flp-sum-backward}
e quindi
$$ \lvert \hat{s} - s \rvert \le \gamma_{n - 1} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-sum-forward}
:::

::: proof
Applica più volte l'@eq:flp-sum-step. Il termine $x_1$ entra in $\hat{s}_1$ e viene moltiplicato per $1 + \delta_k$ a ogni passo $k = 2, \dots, n$, quindi per $n - 1$ fattori. Il termine $x_i$ con $i \ge 2$ entra al passo $i$ e viene moltiplicato per $1 + \delta_k$ per $k = i, \dots, n$, quindi per $n - i + 1$ fattori. Quindi
$$ \hat{s} = x_1 \prod_{k = 2}^{n} (1 + \delta_k) + \sum_{i = 2}^{n} x_i \prod_{k = i}^{n} (1 + \delta_k) . $$
Per il @lem:nla-gamma un prodotto di $m$ fattori di questo tipo è $1 + \theta$ con $\lvert \theta \rvert \le \gamma_m$, il che dà l'@eq:flp-sum-backward. Poi $\hat{s} - s = \sum_i x_i \theta_i$, e ogni $\lvert \theta_i \rvert \le \gamma_{n - 1}$ perché $\gamma_m$ cresce con $m$. La disuguaglianza triangolare dà l'@eq:flp-sum-forward.
:::

::: lean thm:flp-recursive-sum
:::

Quindi la somma calcolata è la somma esatta di termini modificati di quantità relative al più $\gamma_{n - 1} \approx (n - 1) u$, un piccolo errore all'indietro nel senso della @sec:flp-stability. Il limite dell'@eq:flp-sum-forward è relativo a $\sum \lvert x_i \rvert$, non a $\lvert s \rvert$. Per termini di uno stesso segno le due quantità coincidono; se i termini si cancellano, l'errore relativo può essere grande.

La seconda forma del modello, $\hat{s}_k (1 + \eta_k) = \hat{s}_{k - 1} + x_k$, mostra l'effetto dell'ordine. Sommando $\hat{s}_k = \hat{s}_{k - 1} + x_k - \eta_k \hat{s}_k$ per $k = 2, \dots, n$ ottieni
$$ \lvert \hat{s} - s \rvert = \Bigl\lvert \sum_{k = 2}^{n} \eta_k \hat{s}_k \Bigr\rvert \le u \sum_{k = 2}^{n} \lvert \hat{s}_k \rvert . $$ {#eq:flp-sum-partial}
Somme parziali piccole danno un errore piccolo, quindi conviene aggiungere i termini di uno stesso segno dal più piccolo al più grande.

## Somma a coppie

Nella somma ricorsiva i primi termini passano attraverso quasi $n$ arrotondamenti. La somma a coppie somma i termini a due a due, poi somma a due a due i risultati, come nei turni di un torneo.

::: proposition prop:flp-pairwise (Errore della somma a coppie) {lean="none: the proof is long: an induction on the two halves of the sum in the standard model of this library"}
Sia $n \le 2^{r}$, e sia $\hat{s}$ la somma di $x_1, \dots, x_n$ calcolata dividendo i termini in due metà, sommando ciascuna metà nello stesso modo e aggiungendo i due risultati. Se $ru < 1$, allora
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_r , \qquad \lvert \hat{s} - s \rvert \le \gamma_{r} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-pairwise}
:::

::: proof
Per induzione su $r$, ciascun $x_i$ raggiunge $\hat{s}$ moltiplicato per al più $r$ fattori $1 + \delta$. Per $r = 0$ non c'è arrotondamento. Per $r \ge 1$ ciascuna metà ha al più $2^{r - 1}$ termini, quindi i suoi termini portano al più $r - 1$ fattori, e l'addizione finale ne aggiunge uno. Allora il @lem:nla-gamma e la disuguaglianza triangolare danno l'@eq:flp-pairwise.
:::

Quindi la somma a coppie sostituisce $\gamma_{n - 1}$ con $\gamma_{\lceil \log_2 n \rceil}$, a parità di $n - 1$ addizioni. La funzione Go aggiunge blocchi di al più 8 termini da sinistra a destra, per ridurre le chiamate. Ogni termine passa quindi attraverso al più 7 arrotondamenti nel proprio blocco e $\lceil \log_2 n \rceil - 3$ al di sopra, per cui il limite è $\gamma_{\lceil \log_2 n \rceil + 4}$.

```go file=examples/C1/floating/floating.go region=sum-pairwise
if len(x) <= 8 { // a short block: add from left to right
    s := 0.0
    for _, xi := range x {
        s += xi
    }
    return s
}
m := len(x) / 2
return SumPairwise(x[:m]) + SumPairwise(x[m:])
```

## Somma compensata

L'errore di arrotondamento di una singola addizione si può calcolare esattamente. Un algoritmo di W. Kahan usa questo fatto [@kahan1965].

::: lemma lem:flp-two-sum (L'errore di una somma appartiene al sistema) {lean="none: this library has no rounding to nearest in a binary system yet, and the standard model alone does not give the statement"}
Siano $a$ e $b$ numeri di un sistema $F$ con $\beta = 2$, e supponi che $\operatorname{fl}(a + b)$ non vada in overflow. Allora l'errore $e = a + b - \operatorname{fl}(a + b)$ appartiene a $F$, e $\lvert e \rvert \le \min(\lvert a \rvert, \lvert b \rvert)$.
:::

::: proof
Sia $s = \operatorname{fl}(a + b)$. Poiché $a$ appartiene a $F$, $\lvert e \rvert \le \lvert a + b - a \rvert = \lvert b \rvert$, e analogamente $\lvert e \rvert \le \lvert a \rvert$. Sia $0 < \lvert b \rvert \le \lvert a \rvert$ e sia $k$ l'esponente di $b$. Allora $a$, $b$ e $s$ sono multipli interi di $2^{k - p + 1}$, poiché il passo cresce solo con l'esponente, e lo è anche $e$. Con $\lvert e \rvert \le \lvert b \rvert < 2^{k + 1}$ questo dà $e = m 2^{k - p + 1}$ con $\lvert m \rvert < 2^{p}$, quindi $e$ appartiene a $F$.
:::

Il metodo di Kahan mantiene una correzione $c$, la parte della somma persa dall'ultimo arrotondamento, e la sottrae dal termine successivo. Questa è la **somma compensata**, detta anche somma di Kahan.

::: algorithm alg:flp-kahan (Somma compensata)
1. $s \leftarrow 0$, $c \leftarrow 0$
2. per $i = 1, \dots, n$
3. | $y \leftarrow x_i - c$
4. | $t \leftarrow s + y$
5. | $c \leftarrow (t - s) - y$
6. | $s \leftarrow t$
7. restituisci $s$
:::

In aritmetica esatta $c = 0$. In virgola mobile, $t - s$ è la parte di $y$ che è entrata nella somma, e $(t - s) - y$ è l'opposto della parte che è andata persa.

```go file=examples/C1/floating/floating.go region=sum-kahan
s, c := 0.0, 0.0 // the sum and the correction
for _, xi := range x {
    y := xi - c     // the term with the lost part of the last step
    t := s + y      // the new sum, rounded
    c = (t - s) - y // what the rounding added; minus the lost part
    s = t
}
return s
```

Per un risultato di T. Dekker [@knuth1997, Sezione 4.2.2; @muller2018, Capitolo 4], se $\lvert s \rvert \ge \lvert y \rvert$ allora le righe 4 e 5 danno $c = t - (s + y)$ esattamente: l'errore della riga 4, che appartiene a $F$ per il @lem:flp-two-sum.

::: theorem thm:flp-kahan (Errore della somma compensata) {lean="none: this library has no rounding to nearest in a binary system yet, and the proof of the bound is long"}
Sia $\hat{s}$ la somma di $x_1, \dots, x_n$ calcolata con l'@alg:flp-kahan in aritmetica binaria con arrotondamento al più vicino. Allora
$$ \lvert \hat{s} - s \rvert \le \bigl( 2u + O(nu^2) \bigr) \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-kahan}
:::

La dimostrazione completa è una lunga distinzione di casi [@goldberg1991, Teorema 8; @higham2002, Sezione 4.3]. Noi dimostriamo il termine del primo ordine nel caso principale, in cui la riga 5 è esatta.

::: proof
Siano $s_i$, $c_i$, $y_i$ e $t_i = s_i$ i valori dopo il passo $i$, con $s_0 = c_0 = 0$, e supponi che la riga 5 sia esatta, quindi $c_i = t_i - s_{i - 1} - y_i$. La riga 3 dà $y_i = (x_i - c_{i - 1})(1 + \eta_i)$ con $\lvert \eta_i \rvert \le u$. Poni $S_i = s_i - c_i$. Allora
$$ S_i = s_{i - 1} + y_i = S_{i - 1} + c_{i - 1} + (x_i - c_{i - 1})(1 + \eta_i) = S_{i - 1} + x_i + \eta_i (x_i - c_{i - 1}) . $$
Somma su $i$ con $S_0 = 0$: $S_n = s + \sum_i \eta_i (x_i - c_{i - 1})$. Il risultato è $\hat{s} = s_n = S_n + c_n$, quindi
$$ \lvert \hat{s} - s \rvert \le \lvert c_n \rvert + u \sum_{i = 1}^{n} \lvert x_i \rvert + u \sum_{i = 1}^{n} \lvert c_{i - 1} \rvert . $$
Ogni $c_i$ è un errore di arrotondamento della riga 4, quindi $\lvert c_i \rvert \le u \lvert s_i \rvert \le u (1 + O(nu)) \sum_k \lvert x_k \rvert$. Questo dà l'@eq:flp-kahan.
:::

La costante $2u$ non dipende da $n$ finché $nu$ è piccolo, al costo di quattro operazioni per termine invece di una. Sui termini dell'introduzione l'esempio Go stampa le somme ricorsiva, a coppie e compensata:

```text
1 1.0000000000001106 1.000000000000111
```

La @fig:flp-summation confronta i tre metodi su termini casuali in precisione singola.

::: figure fig:flp-summation {fig=c1-flp-summation width=0.9}
L'errore relativo della somma di $n$ termini casuali in $[0, 1]$ in precisione singola, $u = 2^{-24}$, in scala logaritmica sui due assi. La somma ricorsiva (punti) cresce approssimativamente come $\sqrt{n} \, u$, ben al di sotto del suo limite $(n - 1) u$ (tratteggio superiore). La somma a coppie resta vicina a $u$. La somma compensata non supera $u$ (tratteggio inferiore) per ogni $n$.
:::

Il limite suppone che ogni errore di arrotondamento abbia la grandezza massima e lo stesso segno. Errori casuali si cancellano in parte, quindi la loro somma cresce come $\sqrt{n} \, u$ [@higham2002, Sezione 2.8]. Questa è una regola empirica, non un teorema.

## Prodotti e quozienti

Un prodotto di $n$ numeri, in qualsiasi ordine, è $x_1 \cdots x_n (1 + \theta)$ con $\lvert \theta \rvert \le \gamma_{n - 1}$, poiché ogni moltiplicazione o divisione aggiunge un fattore $1 + \delta$ (@exr:flp-product). Quindi le catene di prodotti e quozienti conservano un errore relativo piccolo. Solo le somme di numeri di segno diverso possono rovinarlo, ed è l'argomento della prossima sezione.

::: pitfall pit:flp-reassociate
Non lasciare che un compilatore riordini una somma in virgola mobile. In aritmetica esatta $(t - s) - y = 0$ nell'@alg:flp-kahan, e un compilatore che ne tiene conto elimina la correzione. Go non riordina mai le addizioni, ma alcuni compilatori C lo fanno con opzioni per l'aritmetica veloce.
:::

::: check chk:flp-sums
1. Trova il limite dell'@eq:flp-sum-forward per $n = 10^{6}$ in doppia precisione.
2. In quale ordine si dovrebbero aggiungere i termini $1, 2^{-60}, 2^{-60}, \ldots$, e perché?
3. Esegui l'@alg:flp-kahan a mano su $1, u, u$ in doppia precisione. Quali sono $c$ e $s$ dopo ogni passo?
:::
