---
title: L'integrale di Riemann e l'integrale di N3
source: content/N6-measure/05-lebesgue-integral/05-lint-riemann.md
source_hash: "064eb121"
translator: agent
reviewed_by: ""
---

Riemann suddivide il dominio in piccoli intervalli e somma valori per lunghezze. Lebesgue suddivide l'immagine in piccole fasce e somma altezze per misure. La @fig:lint-riemann-lebesgue mostra entrambe le somme per una funzione. Per una funzione continua su $[a, b]$ entrambe le somme tendono allo stesso numero. Questa sezione dimostra che i due integrali coincidono ogni volta che esiste l'integrale di Riemann.

::: figure fig:lint-riemann-lebesgue {fig=n6-lint-riemann-lebesgue width=0.95}
La funzione $f(x) = 1 + \sin(3x)/2 + x/4$ su $[0, 3]$. A sinistra: una somma di Riemann con $12$ colonne di larghezza $\frac14$, ciascuna alta quanto il valore minimo di $f$ sulla colonna. A destra: una somma di Lebesgue con fasce di altezza $\frac14$. L'insieme sotto ogni fascia è l'insieme dove $f$ supera il bordo superiore della fascia, quindi le fasce stanno sotto il grafico, e alcuni di questi insiemi sono unioni di due intervalli.
:::

## Funzioni integrabili secondo Riemann

::: theorem thm:lint-riemann (Funzioni integrabili secondo Riemann)
Sia $f : [a, b] \to \mathbb{R}$ integrabile secondo Riemann. Allora $f$ è misurabile secondo Lebesgue e integrabile su $[a, b]$ rispetto alla misura di Lebesgue, e
$$ \int_{[a, b]} f \, dm = \int_a^b f(x) \, dx . $$
:::

::: proof
Una funzione integrabile secondo Riemann è limitata, quindi $f + c \ge 0$ per una costante $c$. La costante ha lo stesso integrale in entrambi i sensi, quindi per il @thm:lint-linear possiamo assumere $f \ge 0$. Sia $P_n$ una partizione di $[a, b]$ in $2^n$ parti uguali, e sia $s_n$ l'estremo inferiore di $f$ su ogni parte aperta, uguale a $f$ nei punti di $P_n$. Come nella dimostrazione del @thm:leb-riemann-agree, le $s_n$ sono funzioni a gradini, $0 \le s_1 \le s_2 \le \dots \le f$, e $\int_a^b s_n = L(f, P_n) \to \int_a^b f$. Una funzione a gradini è semplice, e il suo integrale rispetto a $m$ è il suo integrale di Riemann.

In ogni punto dove $f$ è continua e che non appartiene ad alcuna $P_n$ si ha $s_n(x) \to f(x)$. Per il criterio di Lebesgue (@thm:leb-criterion) l'insieme dei punti di discontinuità ha misura nulla, e l'unione dei punti delle $P_n$ è numerabile. Quindi $s_n \to f$ tranne che su un insieme di misura nulla $N$. Allora $f$ è misurabile secondo Lebesgue per la @prop:mfn-ae-change, poiché la misura di Lebesgue è completa. Le funzioni semplici $s_n \mathbf{1}_{N^c}$ crescono verso $f \mathbf{1}_{N^c}$ in ogni punto. Per il @thm:lint-simple-increasing e la @prop:lint-zero-ae,
$$ \int f \, dm = \int f \mathbf{1}_{N^c} \, dm = \lim_n \int s_n \mathbf{1}_{N^c} \, dm = \lim_n L(f, P_n) = \int_a^b f(x) \, dx . $$
:::

Quindi manteniamo la notazione $\int_a^b f(x) \, dx$ per l'integrale su $[a, b]$ rispetto alla misura di Lebesgue. I punti hanno misura $0$, quindi gli integrali su $[a, b]$, $(a, b)$ e $[a, b)$ sono uguali.

L'integrale di N3 coincide anche con questo. Una funzione superiore $u$ della @def:leb-upper-function è il limite quasi ovunque di funzioni a gradini $\varphi_n \uparrow u$ con integrali limitati. Le funzioni semplici $\varphi_n - \varphi_1 \ge 0$ crescono fino a $u - \varphi_1$ quasi ovunque. Come nella dimostrazione precedente, il @thm:lint-simple-increasing dà $\int (u - \varphi_1) \, dm = \lim \int_a^b (\varphi_n - \varphi_1)$, che è finito. Quindi $u$ è integrabile e $\int u \, dm$ è l'integrale di N3. Una funzione integrabile secondo Lebesgue nel senso di N3 è quasi ovunque una differenza di due funzioni superiori (@def:leb-integrable), quindi anche i suoi due integrali coincidono.

## Integrali impropri

Un integrale improprio è un limite di integrali su $[a, b]$ per $b \to \infty$. Per una funzione non negativa, l'integrale di Lebesgue su $[a, \infty)$ è questo limite.

::: theorem thm:lint-improper (Integrali impropri)
Sia $f : [a, \infty) \to \mathbb{R}$ integrabile secondo Riemann su ogni $[a, b]$. Allora $f$ è integrabile su $[a, \infty)$ rispetto alla misura di Lebesgue esattamente quando $\int_a^\infty |f(x)| \, dx$ converge. In tal caso
$$ \int_{[a, \infty)} f \, dm = \int_a^\infty f(x) \, dx = \lim_{b \to \infty} \int_a^b f(x) \, dx . $$
Lo stesso vale in un estremo dove $f$ non è limitata, come in $\int_0^1$ per $f$ su $(0, 1]$.
:::

::: proof
La funzione $f$ è misurabile su ogni $[a, n]$ per il @thm:lint-riemann, quindi è misurabile sulla loro unione $[a, \infty)$. Supponiamo prima che $g \ge 0$ sia misurabile su $[a, \infty)$. Mostriamo che $\int g \, dm = \lim_{b \to \infty} \int g \mathbf{1}_{[a, b]} \, dm$. Il secondo membro è minore o uguale al primo, ed è il limite di una funzione crescente in $b$. Sia $\varphi \le g$ semplice. La misura $\nu(E) = \int \varphi \mathbf{1}_E \, dm$ della @sec:lint-simple è continua, quindi $\int \varphi \mathbf{1}_{[a, b]} \, dm \to \int \varphi \, dm$ al crescere di $b$ lungo gli interi. Ciascun termine è al più $\int g \mathbf{1}_{[a, b]} \, dm$. Quindi $\int \varphi \, dm$ è minore o uguale al secondo membro, e lo è anche l'estremo superiore $\int g \, dm$.

Applichiamo questo a $g = |f|$, usando il @thm:lint-riemann su ogni $[a, b]$: $\int |f| \, dm = \lim_b \int_a^b |f(x)| \, dx$. Questo è finito esattamente quando l'integrale improprio di $|f|$ converge. In tal caso applichiamo lo stesso passaggio a $f^+$ e $f^-$, e sottraiamo. La funzione $f^+ = \max(f, 0)$ è continua ovunque lo sia $f$, quindi è integrabile secondo Riemann su ogni $[a, b]$ per il @thm:leb-criterion, e lo è anche $f^-$. Il caso di un estremo dove $f$ non è limitata è analogo, con $[c, 1]$ e $c \to 0^+$ al posto di $[a, b]$.
:::

Quindi l'integrale di Lebesgue vede soltanto gli integrali impropri che convergono assolutamente. Gli altri vanno perduti, come mostra l'esempio seguente. La @fig:lint-sinc lo illustra.

::: figure fig:lint-sinc {fig=n6-lint-sinc width=0.9}
La funzione $\sin x / x$ su $(0, 4\pi]$ e, tratteggiata, $|\sin x| / x$. Le gobbe di $\sin x / x$ hanno segni alterni e sono sempre più piccole, quindi l'integrale improprio converge. Le gobbe di $|\sin x| / x$ stanno tutte sopra l'asse. La gobba su $[(n - 1)\pi, n\pi]$ ha area almeno $2/(n\pi)$, e questi numeri hanno somma infinita.
:::

::: proposition prop:lint-sinc (La funzione sin x / x)
L'integrale improprio di Riemann $\int_0^\infty \frac{\sin x}{x} \, dx$ converge, ma $\frac{\sin x}{x}$ non è integrabile su $(0, \infty)$ rispetto alla misura di Lebesgue.
:::

::: proof
N1 mostra che l'integrale improprio converge (@exr:tech-sin-over-x). Su $[(n - 1)\pi, n\pi]$ si ha $x \le n\pi$, quindi
$$ \int_{(n - 1)\pi}^{n\pi} \frac{|\sin x|}{x} \, dx \ge \frac{1}{n\pi} \int_{(n - 1)\pi}^{n\pi} |\sin x| \, dx = \frac{2}{n\pi} . $$
Quindi $\int_0^{N\pi} \frac{|\sin x|}{x} \, dx \ge \frac{2}{\pi} \sum_{n=1}^N \frac1n \to \infty$, e il @thm:lint-improper dimostra che $\frac{\sin x}{x}$ non è integrabile.
:::

Sia $\int (\sin x / x)^+ \, dm$ sia $\int (\sin x / x)^- \, dm$ valgono $\infty$. Quindi l'integrale di Lebesgue di $\sin x / x$ su $(0, \infty)$ non esiste, benché l'integrale improprio valga $\pi/2$. Questo è il prezzo di una teoria in cui l'integrale di una somma di funzioni è sempre la somma dei loro integrali, e in cui un riordinamento non cambia il valore.

## Le somme di Lebesgue al calcolatore

::: algorithm alg:lint-level-sum (Una somma di Lebesgue e una somma di Riemann)
1. data $f$ su $[0, 1]$, un'altezza di strato $2^{-n}$ e $M$ celle uguali con punti medi $x_i$
2. per ogni $i$ aggiungi $1/M$ alla misura dello strato $k = \lfloor 2^n f(x_i) \rfloor$
3. restituisci la somma di Lebesgue $\sum_k k \, 2^{-n} \cdot (\text{misura dello strato } k)$ e la somma di Riemann $\frac1M \sum_i f(x_i)$
:::

Le misure delle fasce nel passo 2 sono stimate sulla griglia. Quindi la somma di Lebesgue è l'integrale della funzione semplice $2^{-n} \lfloor 2^n f \rfloor$, che arrotonda $f$ per difetto sulla griglia delle fasce, rispetto alla misura che assegna il peso $1/M$ a ogni punto medio. Il passo 2 e il passo 3 sono

```go file=examples/N6/integral/integral.go region=levels
h := math.Ldexp(1, -n) // the height 2^-n of a slab
count := map[int]int{} // slab k = [k h, (k + 1) h) -> number of cells
for i := 0; i < m; i++ {
    x := (float64(i) + 0.5) / float64(m)
    count[int(math.Floor(f(x)/h))]++
}
sum := 0.0
for k, c := range count {
    sum += float64(k) * h * float64(c) / float64(m)
}
return sum
```

I test usano $f(x) = x \sin(1/x)$, il cui integrale esatto su $[0, 1]$ è $\frac12 \sin 1 + \frac12 (\cos 1 - \frac{\pi}{2} + \operatorname{Si}(1)) \approx 0.37853$, dove $\operatorname{Si}(1) = \int_0^1 \frac{\sin t}{t} \, dt$. Con $M = 2^{20}$ la somma di Riemann dista meno di $10^{-5}$ da questo valore, e per ogni $n$ la somma di Lebesgue è minore della somma di Riemann, con uno scarto minore di $2^{-n}$. L'@exr:lint-level-compute chiede gli errori.

::: check chk:lint-riemann
1. La funzione $\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ è integrabile secondo Riemann? È integrabile secondo Lebesgue, e con quale integrale?
2. L'integrale $\int_1^\infty \frac{\cos x}{x^2} \, dx$ esiste come integrale di Lebesgue?
3. Perché la somma di Lebesgue dell'@alg:lint-level-sum è minore della somma di Riemann sulla stessa griglia?
:::
