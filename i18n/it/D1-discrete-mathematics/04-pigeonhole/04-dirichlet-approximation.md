---
title: Il teorema di approssimazione di Dirichlet
source: content/D1-discrete-mathematics/04-pigeonhole/04-dirichlet-approximation.md
source_hash: "a1afbe44"
translator: agent
reviewed_by: ""
---

La frazione $22/7 = 3.142857\ldots$ è vicina a $\pi = 3.141592\ldots$; l'errore è circa $0.0013$. Per un denominatore $q$, le frazioni $p/q$ sono distanziate di $1/q$, quindi qualche frazione con denominatore $q$ è a distanza minore di $1/(2q)$ da ogni numero reale. Per $q = 7$ ciò garantisce un errore al massimo di $1/14 \approx 0.07$, e $22/7$ fa cinquanta volte meglio. È fortuna? Il principio dei cassetti mostra che per ogni numero reale ci sono sempre denominatori con cui si fa molto meglio di $1/(2q)$.

Per un numero reale $\alpha$ e un intero $k$, poni
$$ f_k = k\alpha - \lfloor k\alpha \rfloor $$
la parte frazionaria di $k\alpha$. Essa appartiene a $[0, 1)$, e $k\alpha - f_k = \lfloor k\alpha \rfloor$ è un intero.

::: theorem thm:dirichlet-approximation (Teorema di approssimazione di Dirichlet)
Sia $\alpha$ un numero reale e $n \ge 1$ un intero. Allora esistono interi $p$ e $q$ con $1 \le q \le n$ tali che
$$ \lvert q\alpha - p \rvert \le \frac{1}{n + 1} . $$ {#eq:pig-dirichlet}
:::

::: lean thm:dirichlet-approximation
:::

Questo è il **teorema di approssimazione di Dirichlet**. La dimostrazione mette $n + 2$ numeri in $n + 1$ scatole.

::: proof
Considera gli $n + 2$ numeri
$$ 0 = f_0, \ f_1, \ f_2, \ \dots, \ f_n, \ 1 . $$
Ciascuno di essi ha la forma $k\alpha - p_k$ per un intero $k$ con $0 \le k \le n$ e un intero $p_k$: il numero $f_k$ è $k\alpha - \lfloor k\alpha \rfloor$, e $1 = 0 \cdot \alpha - (-1)$. Tutti appartengono a $[0, 1]$. Dividi $[0, 1]$ nelle $n + 1$ scatole
$$ \Bigl[0, \frac{1}{n+1}\Bigr), \ \Bigl[\frac{1}{n+1}, \frac{2}{n+1}\Bigr), \ \dots, \ \Bigl[\frac{n}{n+1}, 1\Bigr] , $$
ciascuna di lunghezza $1/(n + 1)$. Per il @thm:pigeonhole due degli $n + 2$ numeri stanno nella stessa scatola, quindi la loro distanza è al massimo $1/(n + 1)$.

I due numeri non sono 0 e 1, perché 0 sta nella prima scatola e 1 nell'ultima, e queste sono diverse poiché $n \ge 1$. Quindi i due numeri sono $k\alpha - p_k$ e $l\alpha - p_l$ con $k \ne l$. Supponi $k > l$, e poni $q = k - l$ e $p = p_k - p_l$. Allora $1 \le q \le n$ e
$$ \lvert q\alpha - p \rvert = \bigl\lvert (k\alpha - p_k) - (l\alpha - p_l) \bigr\rvert \le \frac{1}{n + 1} . $$
:::

Dividi l'@eq:pig-dirichlet per $q$: la frazione $p/q$ soddisfa $\lvert \alpha - p/q \rvert \le 1/(q(n + 1))$. Poiché $q \le n < n + 1$, questo è minore di $1/q^2$. Quindi l'errore è al massimo circa il quadrato della distanza $1/q$, non la distanza stessa.

Per $\alpha = \pi$ e $n = 7$ gli otto numeri $f_0, \dots, f_7$ sono circa $0, 0.14, 0.28, 0.42, 0.57, 0.71, 0.85, 0.99$. Insieme a 1 sono nove numeri in otto scatole di lunghezza $1/8$, e i due che stanno nella stessa scatola sono $f_7 \approx 0.991$ e $1$. Qui $f_7 = 7\pi - 21$, quindi la dimostrazione dà $q = 7$, $p = 22$ e $\lvert 7\pi - 22 \rvert \approx 0.0088 \le 1/8$.

La @fig:dirichlet-circle mostra un secondo modo di vedere la dimostrazione. Piega $[0, 1]$ in una circonferenza di lunghezza 1, così che 0 e 1 diventino un solo punto. Gli $n + 1$ punti $f_0, \dots, f_n$ dividono la circonferenza in $n + 1$ archi di lunghezza totale 1, quindi qualche arco ha lunghezza al massimo $1/(n + 1)$ per la @prop:pig-average. Gli estremi di quell'arco danno gli stessi $p$ e $q$ di prima.

::: figure fig:dirichlet-circle {fig=d1-dirichlet-circle width=0.5}
Le parti frazionarie $f_k$ di $k\pi$ per $k = 0, \dots, 7$, su una circonferenza di lunghezza 1, in senso orario a partire dal punto più alto. Le tacche dividono la circonferenza in otto archi di lunghezza $1/8$. I punti per $k = 0$ e $k = 7$ sono la coppia più vicina, a distanza $\lvert 7\pi - 22 \rvert \approx 0.0088$.
:::

La dimostrazione fornisce anche un algoritmo: calcola i numeri, metti ciascuno nella sua scatola e fermati alla prima scatola colpita due volte. Il programma in `examples/D1/lis` fa questo; il suo test verifica la stima per diversi numeri $\alpha$ e tutti gli $n \le 300$, e trova $22/7$ per $\pi$ e $n = 10$.

```go file=examples/D1/lis/lis.go region=dirichlet
type point struct{ q, p int } // the number q*alpha - p in [0, 1]
box := make([]*point, n+1)
put := func(x float64, pt point) (int, int, bool) {
    b := min(int(x*float64(n+1)), n) // the box [b/(n+1), (b+1)/(n+1)), and 1 goes in the last box
    if old := box[b]; old != nil {
        dq, dp := pt.q-old.q, pt.p-old.p
        if dq < 0 {
            dq, dp = -dq, -dp
        }
        return dp, dq, true
    }
    box[b] = &pt
    return 0, 0, false
}
if p, q, ok := put(1, point{0, -1}); ok {
    return p, q
}
for k := 0; k <= n; k++ {
    fl := math.Floor(float64(k) * alpha)
    if p, q, ok := put(float64(k)*alpha-fl, point{k, int(fl)}); ok {
        return p, q
    }
}
panic("unreachable: n + 2 numbers in n + 1 boxes")
```

## Infinite buone frazioni

::: corollary cor:pig-dirichlet-infinite (Infinite buone frazioni)
Sia $\alpha$ un numero irrazionale. Allora esistono infinite frazioni $p/q$, con $p$ e $q \ge 1$ interi, tali che
$$ \Bigl\lvert \alpha - \frac{p}{q} \Bigr\rvert < \frac{1}{q^2} . $$
:::

::: proof
Supponi che solo un numero finito di razionali $r_1, \dots, r_s$ abbia questa proprietà. Poiché $\alpha$ è irrazionale, $\alpha \ne r_i$ per ogni $i$, quindi la distanza minima $\delta = \min_i \lvert \alpha - r_i \rvert$ è positiva. (Se non c'è nessun $r_i$, poni $\delta = 1$.) Scegli $n$ con $1/(n + 1) < \delta$. Per il @thm:dirichlet-approximation esistono $p$ e $1 \le q \le n$ con $\lvert \alpha - p/q \rvert \le 1/(q(n+1)) < 1/q^2$, quindi $p/q$ ha la proprietà. Ma $\lvert \alpha - p/q \rvert \le 1/(n + 1) < \delta$, quindi $p/q$ non è nessuno degli $r_i$. Questa è una contraddizione.
:::

::: lean cor:pig-dirichlet-infinite
:::

Per un numero razionale $\alpha = a/b$ il corollario non vale: solo un numero finito di frazioni soddisfa la disuguaglianza, come mostra l'@exr:pig-rational-dirichlet. Quindi il corollario fornisce un criterio di irrazionalità, e la teoria dei numeri lo usa in questo modo. Mathlib enuncia il @thm:dirichlet-approximation come `Real.exists_int_int_abs_mul_sub_le`.

::: check chk:pig-dirichlet
1. Prendi $\alpha = \sqrt{2}$ e $n = 5$. Calcola $f_1, \dots, f_5$ con due cifre decimali, e trova $p$ e $q$ come nella dimostrazione.
2. Verifica che $\lvert \sqrt{2} - 7/5 \rvert < 1/25$ e $\lvert \sqrt{2} - 17/12 \rvert < 1/144$.
3. Perché la dimostrazione ha bisogno del numero 1 nella lista, e non solo di $f_0, \dots, f_n$?
:::
