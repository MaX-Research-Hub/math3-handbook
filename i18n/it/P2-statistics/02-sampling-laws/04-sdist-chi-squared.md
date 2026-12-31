---
title: La legge chi-quadrato
source: content/P2-statistics/02-sampling-laws/04-sdist-chi-squared.md
source_hash: "d0a44733"
translator: agent
reviewed_by: ""
---

P1 ha definito la legge chi-quadrato $\chi^2(k)$ come la legge gamma $\operatorname{Gamma}(\frac{k}{2}, \frac12)$ (@def:cl-chi-squared). Questa sezione dimostra che è la legge di una somma di quadrati di $k$ variabili normali standard indipendenti. Dimostra di più: il quadrato della lunghezza della proiezione di un vettore normale standard su un sottospazio di dimensione $r$ ha legge $\chi^2(r)$.

## Somme di quadrati

Sia $V \sim \chi^2(k)$. La sua densità è
$$ f_k(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 . $$ {#eq:sdist-chi-squared-density}

::: proposition prop:sdist-chi-squared-mgf (La funzione generatrice dei momenti della legge chi-quadrato)
Sia $V \sim \chi^2(k)$. Allora $M_V(t) = (1 - 2t)^{-k/2}$ per $t < \frac12$, e $\mathbb{E}[V] = k$, $\operatorname{Var}(V) = 2k$.
:::

::: proof
Per $t < \frac12$, poni $c = \frac12 - t > 0$. L'integrale gamma $\int_0^\infty x^{a - 1} e^{-cx} \, dx = \Gamma(a) \, c^{-a}$ con $a = \frac{k}{2}$ dà
$$ M_V(t) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \int_0^\infty x^{k/2 - 1} e^{-(1/2 - t)x} \, dx = \frac{(1/2 - t)^{-k/2}}{2^{k/2}} = (1 - 2t)^{-k/2} . $$
Le derivate in 0 sono $M_V'(0) = k$ e $M_V''(0) = k(k + 2)$. Quindi $\mathbb{E}[V] = k$ e $\operatorname{Var}(V) = k(k + 2) - k^2 = 2k$. Questo è coerente con la media $\frac{a}{\lambda}$ e la varianza $\frac{a}{\lambda^2}$ della legge gamma (@thm:gamma-mean-variance) per $a = \frac{k}{2}$ e $\lambda = \frac12$.
:::

::: lean prop:sdist-chi-squared-mgf
:::

::: proposition prop:sdist-chi-squared-additive (Somme di variabili chi-quadrato)
1. Se $U \sim \chi^2(k)$ e $V \sim \chi^2(m)$ sono indipendenti, allora $U + V \sim \chi^2(k + m)$.
2. Se $Z_1, \ldots, Z_k$ sono indipendenti e normali standard, allora $Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$.
:::

::: proof
Per la parte 1, la funzione generatrice dei momenti di una somma di variabili indipendenti è il prodotto delle loro funzioni generatrici dei momenti (@thm:mgf-sum-independent), quindi $M_{U+V}(t) = (1 - 2t)^{-k/2}(1 - 2t)^{-m/2} = (1 - 2t)^{-(k+m)/2}$ per $t < \frac12$. Questa è la funzione generatrice dei momenti di $\chi^2(k + m)$, e il teorema di unicità (@thm:mgf-uniqueness) determina la legge.

Per la parte 2 con $k = 1$, sia $Z$ normale standard, con densità $\varphi$ e funzione di ripartizione $\Phi$. Per $x > 0$,
$$ \mathbb{P}(Z^2 \le x) = \mathbb{P}(-\sqrt x \le Z \le \sqrt x) = 2\Phi(\sqrt x) - 1 . $$
La derivata è $2\varphi(\sqrt x) \cdot \frac{1}{2\sqrt x} = \frac{1}{\sqrt{2\pi}} x^{-1/2} e^{-x/2}$. Poiché $\Gamma(\frac12) = \sqrt\pi$, questa è $f_1(x)$ dell'@eq:sdist-chi-squared-density, quindi $Z^2 \sim \chi^2(1)$. I quadrati $Z_1^2, \ldots, Z_k^2$ sono indipendenti, come funzioni di variabili indipendenti (@prop:jd-functions-independent), e la parte 1 con induzione su $k$ dà il caso generale.
:::

::: lean prop:sdist-chi-squared-additive
:::

Quindi $\chi^2(k)$ è la legge del quadrato della lunghezza $\lVert \mathbf{Z} \rVert^2$ di un vettore normale standard in $\mathbb{R}^k$. Il numero $k$ si chiama gradi di libertà: il numero di quadrati indipendenti nella somma. La @fig:sdist-chi-squared mostra le densità. Per $k = 1$ la densità è infinita in 0, per $k = 2$ è la densità esponenziale $\frac12 e^{-x/2}$, e per $k \ge 3$ cresce da 0 fino a un massimo in $x = k - 2$.

::: figure fig:sdist-chi-squared {fig=p2-sdist-chi-squared width=1}
Le densità di $\chi^2(k)$ per $k = 1, 2, 3, 5, 10$. La densità di $\chi^2(1)$ tende a infinito in 0 e la densità di $\chi^2(2)$ è $\frac12 e^{-x/2}$. Per $k \ge 3$ il massimo è in $x = k - 2$, indicato con un punto. La media è $k$ e la deviazione standard è $\sqrt{2k}$, quindi la legge si sposta a destra e si allarga al crescere di $k$.
:::

::: example ex:sdist-darts (Quanto lontano dal centro?)
Kenji tira freccette a un bersaglio. Il punto in cui cade una freccetta è $(X, Y)$ con $X$ e $Y$ indipendenti e $\mathcal{N}(0, \sigma^2)$, dove $\sigma = 3$ cm. Il quadrato della distanza dal centro è $R^2 = X^2 + Y^2$, e $\frac{R^2}{\sigma^2} = (\frac{X}{\sigma})^2 + (\frac{Y}{\sigma})^2 \sim \chi^2(2)$. Questa è la legge esponenziale con media 2, quindi
$$ \mathbb{P}(R > r) = \mathbb{P}\Big(\chi^2(2) > \frac{r^2}{\sigma^2}\Big) = e^{-r^2 / (2\sigma^2)} . $$
Una freccetta cade a più di $2\sigma = 6$ cm dal centro con probabilità $e^{-2} \approx 0.135$. Il cerchio che contiene il 95% delle freccette ha raggio $r$ con $e^{-r^2/18} = 0.05$, quindi $r = 3\sqrt{2 \ln 20} \approx 7.34$ cm.
:::

## Proiezioni di vettori normali

::: theorem thm:sdist-projection-chi-squared (Il quadrato della lunghezza di un vettore normale proiettato)
Sia $\mathbf{Z}$ un vettore normale standard in $\mathbb{R}^n$ e sia $P$ la matrice di proiezione su un sottospazio $L$ di dimensione $r$, con $1 \le r < n$. Allora

1. $\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$ e $\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - r)$;
2. $P\mathbf{Z}$ e $(I - P)\mathbf{Z}$ sono indipendenti, e lo sono anche i quadrati delle loro lunghezze;
3. $r = \operatorname{rank} P = \operatorname{tr} P$.
:::

::: proof
Scegli una base ortonormale $\mathbf{u}_1, \ldots, \mathbf{u}_r$ di $L$ e completala a una base ortonormale $\mathbf{u}_1, \ldots, \mathbf{u}_n$ di $\mathbb{R}^n$ (@cor:orth-basis-exists). Sia $W_i = \mathbf{u}_i^{\mathsf T}\mathbf{Z}$. Per l'@eq:sdist-coordinates, $W_1, \ldots, W_n$ sono indipendenti e normali standard. La proiezione mantiene le coordinate lungo $L$ ed elimina le altre:
$$ P\mathbf{Z} = \sum_{i=1}^r W_i \mathbf{u}_i , \qquad (I - P)\mathbf{Z} = \sum_{i=r+1}^n W_i \mathbf{u}_i . $$
Gli $\mathbf{u}_i$ sono ortonormali, quindi $\lVert P\mathbf{Z} \rVert^2 = W_1^2 + \cdots + W_r^2$, che è $\chi^2(r)$ per la @prop:sdist-chi-squared-additive. Allo stesso modo $\lVert (I - P)\mathbf{Z} \rVert^2 = W_{r+1}^2 + \cdots + W_n^2 \sim \chi^2(n - r)$. Poiché $P$ è simmetrica e $P^2 = P$, si ha anche $\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P^{\mathsf T}P\mathbf{Z} = \mathbf{Z}^{\mathsf T}P\mathbf{Z}$. Questo dimostra la parte 1.

Il vettore $P\mathbf{Z}$ è una funzione di $(W_1, \ldots, W_r)$ e $(I - P)\mathbf{Z}$ è una funzione di $(W_{r+1}, \ldots, W_n)$. Questi due gruppi di variabili indipendenti non hanno elementi in comune, quindi le due funzioni sono indipendenti (@prop:jd-functions-independent). Questa è la parte 2.

Per la parte 3, il rango di $P$ è la dimensione $r$ della sua immagine $L$ (@def:rank). Nella base $\mathbf{u}_1, \ldots, \mathbf{u}_n$, $P$ è diagonale con $r$ elementi uguali a 1 e $n - r$ elementi uguali a 0, e matrici simili hanno la stessa traccia (@prop:similar-trace). Quindi $\operatorname{tr} P = r$.
:::

::: lean thm:sdist-projection-chi-squared
:::

## Calcolo della funzione di ripartizione

Indica con $\chi^2_{k,\alpha}$ il quantile superiore di $\chi^2(k)$: il numero tale che $\mathbb{P}(V > \chi^2_{k,\alpha}) = \alpha$. Allo stesso modo $z_\alpha$ è il quantile superiore di $\mathcal{N}(0, 1)$, con $1 - \Phi(z_\alpha) = \alpha$. Poiché $\chi^2(1)$ è la legge di $Z^2$, $\chi^2_{1,\alpha} = z_{\alpha/2}^2$: per esempio $\chi^2_{1,0.05} = 1.95996^2 = 3.84146$. Per $k = 2$ la legge è esponenziale, e $\chi^2_{2,\alpha} = -2\ln\alpha$. Gli altri valori di $k$ richiedono la funzione di ripartizione.

La sostituzione $t = \frac{u}{2}$ nell'integrale della densità dà
$$ \mathbb{P}(V \le x) = \frac{1}{\Gamma(k/2)} \int_0^{x/2} t^{k/2 - 1} e^{-t} \, dt = P\Big(\frac{k}{2}, \frac{x}{2}\Big) , $$
dove $P$ è la funzione gamma incompleta regolarizzata
$$ P(a, x) = \frac{1}{\Gamma(a)} \int_0^x t^{a - 1} e^{-t} \, dt , \qquad Q(a, x) = 1 - P(a, x) , \qquad a > 0 , \ x \ge 0 . $$ {#eq:sdist-incomplete-gamma}
Integrando per parti ottieni $\int_0^x t^{a-1}e^{-t} \, dt = \frac{x^a e^{-x}}{a} + \frac1a \int_0^x t^a e^{-t} \, dt$. Ripeti l'operazione sull'ultimo integrale, ancora e ancora, e dividi per $\Gamma(a)$:
$$ P(a, x) = \frac{x^a e^{-x}}{\Gamma(a + 1)} \sum_{n=0}^\infty \frac{x^n}{(a + 1)(a + 2) \cdots (a + n)} . $$ {#eq:sdist-gamma-series}
Il rapporto tra due termini consecutivi è $\frac{x}{a + n}$, quindi la serie converge per ogni $x$. Per $x < a + 1$, da 20 a 40 termini danno la precisione completa di un float64. Per un $x$ grande, $P$ è vicino a 1 e $Q = 1 - P$ perde la sua precisione relativa. In quel caso, la frazione continua di Legendre [@olver2026, §8.9] dà direttamente $Q$:
$$ Q(a, x) = \frac{x^a e^{-x}}{\Gamma(a)} \cdot \cfrac{1}{x + 1 - a - \cfrac{1 \cdot (1 - a)}{x + 3 - a - \cfrac{2 \cdot (2 - a)}{x + 5 - a - \cdots}}} . $$ {#eq:sdist-gamma-fraction}
Converge in fretta per $x > a + 1$. La calcoliamo dall'alto verso il basso con il metodo modificato di Lentz [@press2007, §5.2]. Il metodo conserva i rapporti $C_n$ e $D_n$ tra numeratori e denominatori consecutivi delle ridotte, quindi non richiede numeri grandi, e si ferma quando la ridotta non cambia più.

::: algorithm alg:sdist-incomplete-gamma (La funzione gamma incompleta regolarizzata)
In ingresso: $a > 0$ e $x \ge 0$. In uscita: $P(a, x)$ e $Q(a, x)$, ognuno con un piccolo errore relativo.

1. Se $x = 0$, restituisci $P = 0$ e $Q = 1$. Calcola il fattore davanti $w = \exp(a\ln x - x - \ln\Gamma(a))$.
2. Se $x < a + 1$: poni $\tau = \frac1a$ e $s = \tau$.
3. | Per $n = 1, 2, \ldots$: poni $\tau = \tau \cdot \frac{x}{a + n}$ e $s = s + \tau$. Fermati quando $|\tau| < \varepsilon |s|$.
4. | Restituisci $P = sw$ e $Q = 1 - P$.
5. Altrimenti: poni $b = x + 1 - a$, $C = 10^{300}$, $D = \frac1b$ e $h = D$.
6. | Per $n = 1, 2, \ldots$: poni $a_n = -n(n - a)$, $b = b + 2$, $D = \frac{1}{a_nD + b}$, $C = b + \frac{a_n}{C}$ e $h = hCD$. Fermati quando $|CD - 1| < \varepsilon$.
7. | Restituisci $Q = hw$ e $P = 1 - Q$.
:::

La tolleranza è $\varepsilon = 10^{-15}$. Ecco la serie in Go; la frazione si programma nello stesso modo, con i passi da 5 a 7:

```go file=examples/P2/dist/incgamma.go region=incgamma-series
term := 1 / a // the term n = 0, divided by a for Gamma(a + 1) = a Gamma(a)
sum := term
for n := 1; n < maxIter; n++ {
    term *= x / (a + float64(n))
    sum += term
    if math.Abs(term) < eps*math.Abs(sum) {
        break
    }
}
return sum * gammaFront(a, x)
```

Quindi `ChiSquaredCDF(x, k)` restituisce $P(\frac k2, \frac x2)$ e `ChiSquaredSF(x, k)` restituisce $Q(\frac k2, \frac x2)$. La @sec:sdist-f inverte queste funzioni per ottenere i quantili superiori.

::: check chk:sdist-chi-squared
1. Siano $Z_1, Z_2, Z_3$ indipendenti e normali standard. Determina la legge, la media e la varianza di $Z_1^2 + Z_2^2 + Z_3^2$.
2. Sia $P$ la matrice di proiezione sul piano $x_1 + x_2 + x_3 + x_4 = 0$ in $\mathbb{R}^4$. Qual è la legge di $\mathbf{Z}^{\mathsf T}P\mathbf{Z}$, e quanto vale $\operatorname{tr} P$?
3. Calcola $\chi^2_{2,0.01}$ e verifica che $\chi^2_{1,0.05}$ è il quadrato di $z_{0.025} = 1.96$.
:::
