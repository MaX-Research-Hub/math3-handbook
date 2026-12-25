---
title: L'equazione di Bessel
source: content/N4-ordinary-differential-equations/06-series-solutions/06-frob-bessel.md
source_hash: "3dea63bb"
translator: agent
reviewed_by: ""
---

L'equazione
$$ x^2 y'' + x y' + (x^2 - \nu^2) \, y = 0 , \qquad x > 0 , $$ {#eq:frob-bessel}
con una costante $\nu \ge 0$ è l'**equazione di Bessel** di ordine $\nu$. Per questa equazione è usuale scrivere $x$ per la variabile. Compare ogni volta che l'operatore di Laplace viene separato in coordinate polari o cilindriche, per esempio per il tamburo vibrante della @sec:frob-bessel-zeros. Il suo unico punto singolare in $\mathbb{R}$ è $0$, un punto singolare regolare secondo l'@ex:frob-singular-kinds, con polinomio indiciale $F(r) = r^2 - \nu^2$ ed esponenti $\pm \nu$.

## Le funzioni di Bessel di prima specie

Qui $p = 1$ e $q = x^2 - \nu^2$, quindi $q_2 = 1$ è l'unico coefficiente oltre a $p_0$ e $q_0$. La ricorrenza @eq:frob-frobenius-recurrence per l'esponente $r$ è
$$ F(r + k) \, a_k = -a_{k-2} , \qquad F(r + k) = (r + k)^2 - \nu^2 , $$
con $a_{-1} = 0$. Per $r = \nu$ si ottiene $F(\nu + 1) a_1 = 0$ con $F(\nu + 1) = 2\nu + 1 > 0$, quindi $a_1 = 0$ e tutti i coefficienti dispari si annullano. Per quelli pari $F(\nu + 2m) = 4m(m + \nu)$, quindi
$$ a_{2m} = -\frac{a_{2m-2}}{4 m (m + \nu)} = \frac{(-1)^m \, a_0}{4^m \, m! \, (\nu + 1)(\nu + 2) \cdots (\nu + m)} . $$
Il prodotto $(\nu + 1) \cdots (\nu + m)$ è $\Gamma(\nu + m + 1)/\Gamma(\nu + 1)$, per $\Gamma(s + 1) = s \Gamma(s)$. La scelta $a_0 = 1/(2^\nu \Gamma(\nu + 1))$ rende semplice la formula.

::: definition def:frob-bessel (Funzione di Bessel di prima specie)
Per $\nu$ reale la **funzione di Bessel** di prima specie di ordine $\nu$ è
$$ J_\nu(x) = \sum_{m \ge 0} \frac{(-1)^m}{m! \, \Gamma(m + \nu + 1)} \Big( \frac{x}{2} \Big)^{2m + \nu} , \qquad x > 0 , $$ {#eq:frob-bessel-series}
dove $1/\Gamma(m + \nu + 1)$ si legge $0$ quando $m + \nu + 1$ è $0$ o un intero negativo.
:::

::: lean def:frob-bessel
:::

La convenzione per $1/\Gamma$ è coerente con il limite, poiché $|\Gamma(s)| \to \infty$ quando $s$ tende a $0$ o a un intero negativo. Per $\nu = 0$ e $\nu = 1$,
$$ J_0(x) = 1 - \frac{x^2}{4} + \frac{x^4}{64} - \frac{x^6}{2304} + \cdots , \qquad J_1(x) = \frac{x}{2} - \frac{x^3}{16} + \frac{x^5}{384} - \cdots . $$

::: theorem thm:frob-bessel-series (La serie delle funzioni di Bessel)
Per ogni $\nu$ reale la serie @eq:frob-bessel-series converge per ogni $x > 0$, e $J_\nu$ risolve l'equazione di Bessel @eq:frob-bessel di ordine $|\nu|$. Se $\nu \ge 0$ non è intero, allora $J_\nu$ e $J_{-\nu}$ formano un sistema fondamentale su $(0, \infty)$. Per un intero $n$, $J_{-n} = (-1)^n J_n$.
:::

::: proof
Scriviamo $J_\nu = \sum_m d_m x^{2m + \nu}$ con $d_m = (-1)^m / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$. Dove $d_m \ne 0$ e $d_{m+1} \ne 0$, $|d_{m+1}/d_m| = 1/(4(m + 1)(m + \nu + 1))$, che tende a $0$, quindi la serie converge per ogni $x$ per il criterio del rapporto. Termine per termine,
$$ x^2 J_\nu'' + x J_\nu' - \nu^2 J_\nu = \sum_m \big( (2m + \nu)^2 - \nu^2 \big) d_m x^{2m + \nu} = \sum_m 4m(m + \nu) \, d_m x^{2m+\nu} , $$
e $x^2 J_\nu = \sum_m d_{m-1} x^{2m + \nu}$. Quindi l'equazione è soddisfatta se $4m(m + \nu) d_m = -d_{m-1}$ per $m \ge 1$. Per $m + \nu \ne 0$ ciò segue da $\Gamma(m + \nu + 1) = (m + \nu) \Gamma(m + \nu)$. Se $m + \nu = 0$, allora $1/\Gamma(m + \nu) = 0$, quindi $d_{m-1} = 0$ ed entrambi i membri sono $0$. L'ordine dell'equazione è $|\nu|$, poiché in essa compare solo $\nu^2$.

Sia $\nu > 0$ non intero. Allora $\Gamma(1 - \nu)$ è finita e diversa da $0$, e per $x \to 0$,
$$ J_\nu(x) \sim \frac{(x/2)^\nu}{\Gamma(\nu + 1)} \to 0 , \qquad J_{-\nu}(x) \sim \frac{(x/2)^{-\nu}}{\Gamma(1 - \nu)} \to \pm \infty . $$
Una funzione limitata e una funzione non limitata non sono una multipla dell'altra, quindi le due soluzioni sono indipendenti. Per $\nu = -n$ i termini con $m < n$ si annullano, e con $m = n + l$,
$$ J_{-n}(x) = \sum_{l \ge 0} \frac{(-1)^{n + l}}{(n + l)! \, l!} \Big( \frac{x}{2} \Big)^{2l + n} = (-1)^n J_n(x) . $$
:::

Quando $\nu$ non è intero ma gli esponenti $\pm\nu$ differiscono di un intero, cioè per $\nu = \frac12, \frac32, \dots$, il teorema fornisce due soluzioni indipendenti senza logaritmo. Questo è il caso $c = 0$ della @prop:frob-log-case: i coefficienti dispari si annullano, e il passo $k = 2\nu$, che è dispari, ha $0$ in entrambi i membri.

Il caso $\nu = \frac12$ è elementare. L'@exr:lvar-normal-form ha trovato le soluzioni $x^{-1/2} \sin x$ e $x^{-1/2} \cos x$, e la serie dà i fattori.

::: proposition prop:frob-bessel-half (Funzioni di Bessel di ordine un mezzo)
Per $x > 0$,
$$ J_{1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \sin x , \qquad J_{-1/2}(x) = \sqrt{\frac{2}{\pi x}} \, \cos x . $$
:::

::: proof
Dimostriamo la prima formula; la seconda è l'@exr:frob-bessel-half. Da $\Gamma(\frac12) = \sqrt{\pi}$ e $\Gamma(s + 1) = s \Gamma(s)$,
$$ \Gamma\big( m + \tfrac32 \big) = \tfrac{2m + 1}{2} \cdot \tfrac{2m - 1}{2} \cdots \tfrac12 \sqrt{\pi} = \frac{(2m + 1)!}{2^{2m+1} \, m!} \sqrt{\pi} , $$
poiché $(2m + 1)(2m - 1) \cdots 1 = (2m + 1)!/(2^m m!)$. Quindi $m! \, \Gamma(m + \frac32) = (2m + 1)! \sqrt{\pi} / 2^{2m+1}$, e il termine $m$ dell'@eq:frob-bessel-series con $\nu = \frac12$ è
$$ \frac{(-1)^m \, 2^{2m+1}}{(2m + 1)! \sqrt{\pi}} \cdot \frac{x^{2m + 1/2}}{2^{2m + 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m+1}}{(2m + 1)!} . $$
La somma su $m$ è $\sqrt{2/(\pi x)} \sin x$.
:::

## Ricorrenze

::: proposition prop:frob-bessel-recurrence (Ricorrenze delle funzioni di Bessel)
Per $\nu$ reale e $x > 0$,
$$ \big( x^\nu J_\nu(x) \big)' = x^\nu J_{\nu - 1}(x) , \qquad \big( x^{-\nu} J_\nu(x) \big)' = -x^{-\nu} J_{\nu + 1}(x) . $$ {#eq:frob-bessel-derivative}
Di conseguenza
$$ J_{\nu - 1} + J_{\nu + 1} = \frac{2\nu}{x} J_\nu , \qquad J_{\nu - 1} - J_{\nu + 1} = 2 J_\nu' , $$ {#eq:frob-bessel-three-term}
e in particolare $J_0' = -J_1$.
:::

::: proof
Per l'@eq:frob-bessel-series, $x^\nu J_\nu = \sum_m (-1)^m x^{2m + 2\nu} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$. Derivando il termine $m$ si ottiene il fattore $2(m + \nu)$, e $(m + \nu)/\Gamma(m + \nu + 1) = 1/\Gamma(m + \nu)$, anche quando $m + \nu = 0$. Quindi
$$ \big( x^\nu J_\nu \big)' = \sum_m \frac{(-1)^m \, x^{2m + 2\nu - 1}}{2^{2m + \nu - 1} \, m! \, \Gamma(m + \nu)} = x^\nu \sum_m \frac{(-1)^m}{m! \, \Gamma(m + \nu)} \Big( \frac{x}{2} \Big)^{2m + \nu - 1} = x^\nu J_{\nu - 1} . $$
Allo stesso modo $x^{-\nu} J_\nu = \sum_m (-1)^m x^{2m} / (2^{2m + \nu} m! \, \Gamma(m + \nu + 1))$. Il termine $m = 0$ è costante, e per $m \ge 1$ la derivata del termine è
$$ \frac{(-1)^m \, x^{2m - 1}}{2^{2m + \nu - 1} (m - 1)! \, \Gamma(m + \nu + 1)} = -x^{-\nu} \frac{(-1)^{m-1}}{(m - 1)! \, \Gamma(m - 1 + \nu + 2)} \Big( \frac{x}{2} \Big)^{2(m-1) + \nu + 1} , $$
il termine $m - 1$ di $-x^{-\nu} J_{\nu + 1}$. Sostituendo le derivate nell'@eq:frob-bessel-derivative si ottiene $J_\nu' + \frac{\nu}{x} J_\nu = J_{\nu - 1}$ e $J_\nu' - \frac{\nu}{x} J_\nu = -J_{\nu + 1}$. La somma e la differenza di queste due equazioni danno l'@eq:frob-bessel-three-term. Per $\nu = 0$ la seconda dà $J_0' = -J_1$.
:::

La prima relazione dell'@eq:frob-bessel-three-term calcola $J_{n+1}$ a partire da $J_n$ e $J_{n-1}$. Con la @prop:frob-bessel-half dà tutte le $J_{n + 1/2}$ in termini di $\sin$, $\cos$ e potenze di $x$. La @fig:frob-bessel-j mostra $J_0$, $J_1$ e $J_2$.

::: figure fig:frob-bessel-j {fig=n4-frob-bessel-j width=0.9}
Le funzioni di Bessel $J_0$ (linea continua), $J_1$ (tratteggiato) e $J_2$ (punteggiato) per $0 \le x \le 20$. $J_0(0) = 1$, mentre $J_n$ inizia come $(x/2)^n / n!$ per $n \ge 1$. Le ampiezze decrescono come $x^{-1/2}$, e la distanza tra zeri consecutivi tende a $\pi$.
:::

## La funzione generatrice

::: example ex:frob-generating (La funzione generatrice)
Per $x > 0$ e $z \ne 0$,
$$ \exp\Big( \frac{x}{2} \Big( z - \frac{1}{z} \Big) \Big) = \sum_{n = -\infty}^{\infty} J_n(x) \, z^n . $$ {#eq:frob-generating}
Per vederlo, moltiplichiamo le serie $e^{xz/2} = \sum_{j \ge 0} (x/2)^j z^j / j!$ e $e^{-x/(2z)} = \sum_{m \ge 0} (-1)^m (x/2)^m z^{-m} / m!$. Entrambe convergono assolutamente, quindi il prodotto può essere ordinato per potenze di $z$. Per $n \ge 0$ la potenza $z^n$ proviene da $j = n + m$, con coefficiente
$$ \sum_{m \ge 0} \frac{(-1)^m}{m! \, (n + m)!} \Big( \frac{x}{2} \Big)^{n + 2m} = J_n(x) . $$
Per $n < 0$, sostituendo $z$ con $-1/z$ il primo membro non cambia, quindi il coefficiente di $z^{n}$ è $(-1)^n J_{-n} = J_n$. Con $z = 1$ il primo membro è $1$. I termini dispari si annullano a coppie, poiché $J_{-n} = -J_n$ per $n$ dispari, e
$$ 1 = J_0(x) + 2 J_2(x) + 2 J_4(x) + 2 J_6(x) + \cdots . $$ {#eq:frob-bessel-sum}
:::

## Calcolo di $J_n$

La serie @eq:frob-bessel-series è buona per $x$ piccolo. Per $x = 20$ il suo termine più grande è circa $7.6 \cdot 10^6$, mentre $J_0(20) = 0.167$, quindi l'aritmetica in virgola mobile perde circa sette cifre. La ricorrenza @eq:frob-bessel-three-term evita questo problema, ma deve essere eseguita nella direzione giusta.

::: pitfall pit:frob-forward-recurrence (La ricorrenza ascendente)
La relazione $J_{n+1} = \frac{2n}{x} J_n - J_{n-1}$ è una ricorrenza lineare del secondo ordine in $n$, e anche le funzioni di Bessel di seconda specie qui sotto la soddisfano. Per $n > x$ le funzioni $J_n(x)$ decrescono rapidamente quando $n$ cresce, mentre le soluzioni di seconda specie crescono. Un errore in $J_0$ e $J_1$ è un piccolo multiplo di una soluzione crescente, e sommerge $J_n$. Per $x = 1$, calcolata a partire dai valori esatti di $J_0(1)$ e $J_1(1)$ in doppia precisione, la ricorrenza ascendente dà $J_8(1)$ con sole tre cifre corrette, e $J_{10}(1) = -6.9 \cdot 10^{-9}$ al posto di $2.6 \cdot 10^{-10}$, con il segno sbagliato.
:::

In discesa i ruoli si invertono: quando $n$ diminuisce le funzioni $J_n$ crescono e le altre decrescono. Si comincia quindi da un $m$ grande con $J_{m+1} = 0$ e $J_m$ uguale a un numero piccolissimo, si esegue la ricorrenza verso il basso fino a $n = 0$, e si ottengono numeri quasi proporzionali a $J_m(x), \dots, J_0(x)$. Il fattore incognito si ricava dall'@eq:frob-bessel-sum.

::: algorithm alg:frob-bessel (Funzioni di Bessel mediante la ricorrenza discendente)
1. ingressi: l'ordine $n \ge 0$ e $x > 0$
2. se $x^2 < 4(n + 1)$: restituisci la somma dell'@eq:frob-bessel-series, fino a un termine inferiore all'errore di arrotondamento
3. scegli un $m$ pari ben maggiore di $\max(n, x)$, e poni $f_{m+1} = 0$ e $f_m = 10^{-300}$
4. per $k = m, m - 1, \dots, 1$: poni $f_{k-1} = \frac{2k}{x} f_k - f_{k+1}$, e se i numeri diventano maggiori di $10^{250}$, dividi tutti i numeri memorizzati per $10^{250}$
5. restituisci $f_n / (f_0 + 2 f_2 + 2 f_4 + \cdots + 2 f_m)$
:::

La funzione `BesselJ` del pacchetto `series` prende $m = \max(n, x) + 20 + \sqrt{40 \max(n, x)}$, arrotondato per eccesso a un numero pari, e conserva solo gli ultimi due valori, il valore $f_n$ e la somma corrente:

```go file=examples/N4/series/series.go region=bessel
m := int(math.Max(float64(n), x)) + 20 + int(math.Sqrt(40*math.Max(float64(n), x)))
m += m % 2
next, cur := 0.0, 1e-300
norm, jn := 0.0, 0.0
for k := m; k > 0; k-- {
    prev := 2*float64(k)/x*cur - next
    next, cur = cur, prev
    if k-1 == n {
        jn = cur
    }
    if (k-1)%2 == 0 && k-1 > 0 {
        norm += 2 * cur
    }
    if math.Abs(cur) > 1e250 {
        next, cur, norm, jn = next*1e-250, cur*1e-250, norm*1e-250, jn*1e-250
    }
}
norm += cur
return jn / norm
```

I suoi test confrontano $J_n(x)$ per $n \le 5$ e $x \le 20$ con valori calcolati mediante la serie in aritmetica esatta con $60$ cifre. Tutti concordano a meno di $10^{-14}$.

## La seconda soluzione per ordine intero

Per $\nu = n$ intero gli esponenti $\pm n$ differiscono di un intero $2n$, mentre per $n = 0$ coincidono. Per la @prop:frob-log-case la seconda soluzione contiene $J_n(x) \ln x$. Per $n = 0$ la forma è $y_2 = J_0 \ln x + \sum_{k \ge 1} b_k x^k$, e nell'@exr:frob-bessel-y0 si trovano $b_2 = \frac14$ e $b_4 = -\frac{3}{128}$. La scelta usuale aggiunge un multiplo di $J_0$ e un fattore:
$$ Y_0(x) = \frac{2}{\pi} \Big[ \Big( \ln \frac{x}{2} + \gamma \Big) J_0(x) + \sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} \Big( \frac{x}{2} \Big)^{2m} \Big] , $$ {#eq:frob-y0}
dove $H_m = 1 + \frac12 + \cdots + \frac1m$ e $\gamma = 0.5772\ldots$ è la costante di Eulero [@olver2026, 10.8.2]. Le costanti rendono $Y_0(x)$ vicino a $\sqrt{2/(\pi x)} \sin(x - \pi/4)$ per $x$ grande, una copia traslata della forma asintotica di $J_0$ per $x$ grande nella @sec:frob-bessel-zeros.

La derivata di una soluzione di ordine $0$ risolve l'equazione di ordine $1$. Infatti, se $x y'' + y' + x y = 0$, derivando si ottiene $x y''' + 2 y'' + x y' + y = 0$, e ponendo $u = y'$ e $y = -u' - u/x$ dall'equazione stessa,
$$ x u'' + u' + \Big( x - \frac{1}{x} \Big) u = 0 , $$
che è l'@eq:frob-bessel con $\nu = 1$ divisa per $x$. Per $y = J_0$ questo restituisce $-J_1$. La funzione $Y_1 = -Y_0'$ è una seconda soluzione di ordine $1$. Si comporta come $-2/(\pi x)$ vicino a $0$, quindi è indipendente da $J_1$. In generale $Y_n$ è definita mediante una formula come l'@eq:frob-y0, e le $Y_n$ soddisfano le stesse ricorrenze delle $J_n$ [@olver2026, 10.8]. Queste sono le funzioni di Bessel di seconda specie. La @fig:frob-bessel-y mostra $Y_0$ e $Y_1$.

::: figure fig:frob-bessel-y {fig=n4-frob-bessel-y width=0.9}
Le funzioni di Bessel di seconda specie $Y_0$ (linea continua) e $Y_1$ (tratteggiato) per $0 < x \le 20$. Vicino a $0$, $Y_0$ tende a $-\infty$ come $\frac{2}{\pi} \ln x$ e $Y_1$ come $-\frac{2}{\pi x}$. Per $x$ più grande oscillano come $J_0$ e $J_1$, traslate di un quarto di periodo.
:::

::: check chk:frob-bessel
1. Trova i primi tre termini di $J_2$ dall'@eq:frob-bessel-series e verifica $J_0 + J_2 = \frac{2}{x} J_1$ fino all'ordine $x^2$.
2. Usa l'@eq:frob-bessel-derivative per dimostrare che $\int x J_0(x) \, dx = x J_1(x) + C$.
3. Trova tutti gli zeri positivi di $J_{1/2}$ e di $J_{-1/2}$, e verifica che si alternano.
:::
