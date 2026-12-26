---
title: La formula di Jensen
source: content/N5-complex-analysis/11-entire/05-ent-jensen.md
source_hash: "9ba9ecfe"
translator: agent
reviewed_by: ""
---

Un polinomio di grado $n$ cresce come $|z|^n$ e ha $n$ zeri. Per le funzioni intere vale lo stesso legame in una forma più debole: molti zeri impongono una crescita rapida. La formula di Jensen lo rende preciso. È la [[mean-value-property|proprietà del valor medio]] per $\log |f|$, corretta dagli zeri.

## La formula

Per $|a| < r$ la trasformazione di Möbius
$$ \beta_a(z) = \frac{r (z - a)}{r^2 - \bar a z} $$
ha lo zero $a$, il polo $r^2/\bar a$ esterno al disco chiuso $\bar D(0, r)$ e modulo $1$ sulla circonferenza $|z| = r$. Infatti, per $|z| = r$ si ha $r^2 = z \bar z$, quindi $r^2 - \bar a z = z (\bar z - \bar a)$, e $|r^2 - \bar a z| = r |z - a|$. Per $r = 1$ queste sono le applicazioni $\varphi_a$ dell'@eq:conf-phi.

::: theorem thm:ent-jensen (Formula di Jensen)
Sia $f$ olomorfa su un insieme aperto che contiene $\bar D(0, r)$, con $f(0) \ne 0$ e senza zeri sulla circonferenza $|z| = r$. Siano $a_1, \dots, a_N$ gli zeri di $f$ in $D(0, r)$, contati con le loro molteplicità. Allora
$$ \log |f(0)| + \sum_{k=1}^{N} \log \frac{r}{|a_k|} = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt . $$ {#eq:ent-jensen}
:::

::: proof
Sia $g = f / (\beta_{a_1} \cdots \beta_{a_N})$. Ogni zero di $f$ nel disco si semplifica con uno zero di un fattore $\beta_{a_k}$, quindi $g$ ha in quei punti singolarità eliminabili (@prop:cif-factor). I poli dei $\beta_{a_k}$ danno zeri di $g$ esterni a $\bar D(0, r)$. La circonferenza è compatta, quindi $g$ è olomorfa e senza zeri su un disco $D(0, R)$ con $R > r$. Per il @cor:cint-log-simply-connected, lì $g = e^{h}$, e $\log |g| = \operatorname{Re} h$ è armonica. Per il teorema del valor medio per le funzioni armoniche (@thm:harm-mean-value),
$$ \log |g(0)| = \frac{1}{2\pi} \int_0^{2\pi} \log |g(re^{it})| \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt , $$
poiché $|\beta_{a_k}| = 1$ sulla circonferenza. Nel centro, $|\beta_{a_k}(0)| = |a_k|/r$, quindi $\log |g(0)| = \log |f(0)| + \sum_k \log \frac{r}{|a_k|}$.
:::

::: lean thm:ent-jensen
:::

La **formula di Jensen** @eq:ent-jensen vale anche quando $f$ ha zeri sulla circonferenza; in tal caso l'integrale è improprio ma converge (@exr:ent-jensen-proof). Per $f$ senza zeri nel disco è la proprietà del valor medio della funzione armonica $\log |f|$. Ciascuno zero aggiunge al primo membro il termine positivo $\log(r/|a_k|)$.

Per un polinomio la formula si riduce a un solo fatto: la media di $\log |z - a|$ sulla circonferenza $|z| = r$ è $\log \max(r, |a|)$. La @fig:ent-jensen mostra un esempio con due zeri dentro la circonferenza unitaria e uno fuori.

::: figure fig:ent-jensen {fig=n5-ent-jensen width=0.84 panels=2}
(a) Gli zeri $\frac{1}{2}$ e $-0.3i$ di $p(z) = (z - \frac{1}{2})(z + 0.3i)(z - 2)$ dentro la circonferenza unitaria, e lo zero $2$ fuori. (b) La funzione $\log |p(e^{it})|$ per $0 \le t \le 2\pi$, e la sua media $\log 2 = 0.693$ (tratteggiata). Il primo membro dell'@eq:ent-jensen è $\log 0.3 + \log 2 + \log \frac{10}{3} = \log 2$.
:::

## Contare gli zeri

Sia $n(t)$ il numero di zeri di $f$ in $D(0, t)$, contati con le loro molteplicità. È la [funzione di conteggio]{.idx} degli zeri. Uno zero $a_k$ con $|a_k| < r$ viene contato in $n(t)$ per $|a_k| < t < r$, quindi
$$ \int_0^r \frac{n(t)}{t} \, dt = \sum_{|a_k| < r} \int_{|a_k|}^{r} \frac{dt}{t} = \sum_{|a_k| < r} \log \frac{r}{|a_k|} . $$
La formula di Jensen prende la forma
$$ \int_0^r \frac{n(t)}{t} \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt - \log |f(0)| . $$ {#eq:ent-jensen-counting}
Il secondo membro è al più $\log M(r) - \log |f(0)|$, dove $M(r) = \max_{|z| = r} |f(z)|$. Quindi una stima della crescita di $f$ limita il numero degli zeri. La @sec:ent-order trasforma questo fatto nella @prop:ent-zero-count.

 Allo stesso modo, se $|f| \le 1$ su $\mathbb{D}$ e $f(0) \ne 0$, allora l'@eq:ent-jensen dà $\sum_{|a_k| < r} \log \frac{r}{|a_k|} \le -\log |f(0)|$ per ogni $r < 1$. La @sec:ent-blaschke usa questa stima.

## Verificare la formula

Il metodo dei trapezi su $m$ punti equidistanti della circonferenza calcola la media a secondo membro dell'@eq:ent-jensen.

::: algorithm alg:ent-jensen (Entrambi i membri della formula di Jensen)
Input: un polinomio $p(z) = c \prod_k (z - a_k)$ con $c \ne 0$ e $p(0) \ne 0$, un raggio $r$ senza radici sulla circonferenza $|z| = r$, e un numero $m$ di nodi.

1. Per $j = 0, \dots, m - 1$ poni $z_j = re^{2\pi ij/m}$. La media è $\frac{1}{m} \sum_j \log |p(z_j)|$.
2. Il primo membro è $\log |p(0)|$ più $\log(r/|a_k|)$ per ciascuna radice con $|a_k| < r$.
:::

```go file=examples/N5/products/products.go region=jensen
for k := 0; k < m; k++ {
    z := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(m))
    mean += math.Log(cmplx.Abs(p.Eval(z)))
}
mean /= float64(m)
right = math.Log(cmplx.Abs(p.Eval(0)))
for _, a := range p.Roots {
    if cmplx.Abs(a) < r {
        right += math.Log(r / cmplx.Abs(a))
    }
}
return mean, right, nil
```

Per il polinomio della @fig:ent-jensen e $r = 1$, gli errori della media sono $9.9 \cdot 10^{-4}$, $1.9 \cdot 10^{-6}$ e $1.5 \cdot 10^{-11}$ per $m = 8$, $16$ e $32$. Decrescono come $2^{-m}$. Il motivo è la serie $\log |e^{it} - a| = -\operatorname{Re} \sum_{k \ge 1} \frac{a^k e^{-ikt}}{k}$ per $|a| < 1$: il metodo con $m$ nodi integra esattamente i termini con $k < m$. Le radici $\frac{1}{2}$ e $2$ producono entrambe errori dell'ordine di $\frac{2^{-m}}{m}$.

::: check chk:ent-jensen
1. Verifica l'@eq:ent-jensen per $f(z) = z - a$ con $0 < |a| < r$.
2. Sia $f$ intera con $f(0) = 1$ e $|f(z)| \le e^{|z|}$. Dimostra che $f$ ha al più $er$ zeri in $D(0, r)$, per ogni $r > 0$. Suggerimento: limita dal basso $\int_r^{er} \frac{n(t)}{t} \, dt$ con $n(r)$.
3. Dove nella dimostrazione del @thm:ent-jensen usiamo che $f$ non ha zeri sulla circonferenza?
:::
