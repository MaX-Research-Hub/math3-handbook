---
title: Piccoli divisori
source: content/C8-classical-mechanics/11-perturbation-kam/04-kam-small-divisors.md
source_hash: "10a2d74e"
translator: agent
reviewed_by: ""
---

Il metodo della media funziona fino al tempo $1/\varepsilon$. Per tempi più lunghi vogliamo eliminare la perturbazione con un cambio di variabili. Questo porta a un'equazione lineare. La sua soluzione ha denominatori che possono essere piccoli quanto si vuole, e tutta la teoria ruota attorno a questo fatto.

## L'equazione omologica

Cerca un cambio di variabili simplettico vicino all'identità che renda $H_0 + \varepsilon H_1$ dipendente solo dalle azioni, a meno di termini dell'ordine $\varepsilon^2$. Per la @prop:hjac-generating puoi prendere la funzione generatrice $\langle\varphi, J\rangle + \varepsilon S(\varphi, J)$. Allora $I = J + \varepsilon\,\partial S/\partial\varphi$, e
$$ H_0(I) + \varepsilon H_1(\varphi, I) = H_0(J) + \varepsilon\Bigl( \bigl\langle\nu(J), \tfrac{\partial S}{\partial\varphi}\bigr\rangle + H_1(\varphi, J) \Bigr) + O(\varepsilon^2) . $$ {#eq:kam-first-order}
La parentesi grande non deve dipendere da $\varphi$. La sua media è la media di $H_1$. Per un $J$ fissato scrivi $h(\varphi) = H_1(\varphi, J)$, con coefficienti di Fourier $h_z$. Quindi la condizione è l'equazione omologica
$$ \Bigl\langle\nu, \frac{\partial S}{\partial\varphi}\Bigr\rangle = -(h - h_0) . $$ {#eq:kam-homological}
Prendi i coefficienti di Fourier nei due membri. Il coefficiente con indice $z \in \mathbb{Z}^n$ dà $i\langle z, \nu\rangle S_z = -h_z$ per $z \ne 0$.

::: proposition prop:kam-homological (Soluzione dell'equazione omologica)
Sia $\nu \in \mathbb{R}^n$ e sia $h$ una funzione continua su $T^n$.

1. Sia $h$ un polinomio trigonometrico. Esiste una soluzione $S$ di classe $C^1$ se e solo se $\langle z, \nu\rangle \ne 0$ per ogni $z \ne 0$ con $h_z \ne 0$. Allora una soluzione è
$$ S(\varphi) = -\sum_{z \ne 0,\, h_z \ne 0}\frac{h_z}{i\langle z, \nu\rangle}e^{i\langle z, \varphi\rangle} . $$ {#eq:kam-homological-series}

2. Supponi che $\lvert\langle z, \nu\rangle\rvert \ge \gamma\lvert z\rvert^{-\tau}$ per ogni $z \ne 0$, con $\gamma > 0$ e $\tau > 0$. Supponi inoltre che $\lvert h_z\rvert \le M(1 + \lvert z\rvert)^{-r}$ con $r > \tau + n + 1$. Allora la serie dell'@eq:kam-homological-series converge a una soluzione di classe $C^1$, e questa soluzione è unica a meno di una costante.
:::

::: proof
*Enunciato 1.* Sia $S$ una soluzione di classe $C^1$. L'integrazione per parti dà il coefficiente $iz_jS_z$ per $\partial S/\partial\varphi_j$. Quindi $i\langle z, \nu\rangle S_z = -h_z$ per $z \ne 0$ e $h_z \ne 0$ impone $\langle z, \nu\rangle \ne 0$. Se la condizione è soddisfatta, allora l'@eq:kam-homological-series è una somma finita e si può derivare termine per termine.

*Enunciato 2.* Qui $\lvert z\rvert$ è il maggiore dei numeri $\lvert z_j\rvert$. I termini della serie, e delle sue derivate prime, sono al più $\lvert z\rvert\cdot\lvert h_z\rvert\cdot\lvert z\rvert^\tau/\gamma \le (M/\gamma)\lvert z\rvert^{\tau + 1 - r}$. Al più $2n\,3^{n - 1}m^{n - 1}$ vettori $z$ hanno $\lvert z\rvert = m$. Quindi la somma su tutti gli $z$ è al più una costante per $\sum_mm^{\tau + n - r}$, e questa converge perché $\tau + n - r < -1$. Per la @prop:nsp-m-test la serie e la serie delle derivate convergono uniformemente, quindi $S$ è di classe $C^1$ e ha le derivate che ci si aspetta. La funzione $h$ ha una serie di Fourier assolutamente convergente, quindi è la somma di questa serie. Infatti la differenza è continua e ha tutti i coefficienti di Fourier uguali a $0$, quindi è $0$ per il @thm:sw-complex. Quindi $S$ risolve l'equazione.

La differenza $u$ di due soluzioni soddisfa $\langle\nu, \partial u/\partial\varphi\rangle = 0$. Quindi $u$ è costante su ogni orbita $\varphi + t\nu$. Poiché $\nu$ è non risonante, ogni orbita è densa per la @prop:larn-weyl, e $u$ è costante.
:::

::: example ex:kam-pendulum-first (Il pendolo veloce al secondo ordine)
Sia $n = 1$ e $H = \frac12I^2 + \varepsilon\cos\varphi$ con $I > 0$. Questo è un pendolo che compie giri completi. Qui $\nu(J) = J$, quindi $J\,\partial S/\partial\varphi = -\cos\varphi$ e $S = -\frac1J\sin\varphi$. Sostituisci $I = J - \frac\varepsilon J\cos\varphi$ in $H$:
$$ H = \frac{J^2}2 - \varepsilon\cos\varphi + \frac{\varepsilon^2\cos^2\varphi}{2J^2} + \varepsilon\cos\varphi = \frac{J^2}2 + \frac{\varepsilon^2}{2J^2}\cos^2\varphi . $$ {#eq:kam-pendulum-first}
Il termine del primo ordine è scomparso. La media del resto suggerisce $E = \frac12J^2 + \varepsilon^2/(4J^2)$ a meno di ordini superiori. L'azione vera conferma questo. È la media di $\sqrt{2(E - \varepsilon\cos\varphi)}$ rispetto a $\varphi$, e questa è $\sqrt{2E}\,\bigl( 1 - \varepsilon^2/(16E^2) + \cdots \bigr)$. Il divisore è $J$. Le formule sono inutili per $J$ piccolo, dove il pendolo oscilla e non compie giri completi.
:::

I numeri $\langle z, \nu\rangle$ sono i **piccoli divisori** del problema. Non sono mai $0$ per un $\nu$ non risonante. Ma si avvicinano a $0$, e la proposizione successiva dice quanto devono avvicinarsi.

La @fig:kam-divisors confronta un vettore non risonante con uno risonante.

::: figure fig:kam-divisors {fig=c8-kam-divisors width=0.95}
Il valore minimo di $\lvert\langle z, \nu\rangle\rvert$ per $0 < \lvert z\rvert \le m$, in scala logaritmica, per $\nu = (1, \alpha)$. (a) Per il numero aureo $\alpha = (\sqrt5 - 1)/2$ il valore minimo resta sopra la retta $0.38/m$. (b) Per il numero razionale $\alpha = 3/5$ è $0$ da $m = 5$ in poi, e lì il grafico si interrompe.
:::

## Frequenze diofantee

::: definition def:kam-diophantine (Condizione diofantea)
Un vettore $\nu \in \mathbb{R}^n$ soddisfa la **condizione diofantea** con le costanti $\gamma > 0$ e $\tau > 0$ se
$$ \lvert\langle z, \nu\rangle\rvert \ge \frac\gamma{\lvert z\rvert^\tau} \qquad \text{per ogni } z \in \mathbb{Z}^n , \; z \ne 0 , $$ {#eq:kam-diophantine}
dove $\lvert z\rvert = \max_j\lvert z_j\rvert$. Diciamo anche che $\nu$ è diofanteo.
:::

D'ora in poi $\tau$ è questo esponente. Non è il tempo lento della @sec:kam-averaging.

::: proposition prop:kam-dirichlet (Dirichlet: i piccoli divisori esistono sempre)
Sia $n \ge 2$, $\nu \in \mathbb{R}^n$ e $\lvert\nu\rvert_1 = \lvert\nu_1\rvert + \cdots + \lvert\nu_n\rvert$. Per ogni intero $N \ge 1$ esiste uno $z \in \mathbb{Z}^n$ con $0 < \lvert z\rvert \le N$ tale che
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-dirichlet}
Quindi nessun vettore soddisfa l'@eq:kam-diophantine con $\tau < n - 1$.
:::

::: proof
Prendi i $(N + 1)^n$ vettori $w$ con componenti in $\{0, 1, \dots, N\}$. I numeri $\langle w, \nu\rangle$ stanno in un intervallo di lunghezza $N\lvert\nu\rvert_1$. Dividilo in $(N + 1)^n - 1$ parti uguali. Due vettori distinti $w$ e $w'$ hanno i loro numeri nella stessa parte. Allora $z = w - w'$ non è $0$, $\lvert z\rvert \le N$, e
$$ \lvert\langle z, \nu\rangle\rvert \le \frac{N\lvert\nu\rvert_1}{(N + 1)^n - 1} \le \frac{N\lvert\nu\rvert_1}{N^n} = \frac{\lvert\nu\rvert_1}{N^{n - 1}} . $$ {#eq:kam-pigeonhole}
Se $\nu$ soddisfacesse l'@eq:kam-diophantine con $\tau < n - 1$, allora $\gamma N^{-\tau} \le \lvert\nu\rvert_1N^{-(n - 1)}$ per ogni $N$. Questo è falso per $N$ grande.
:::

::: proposition prop:kam-diophantine-measure (La maggior parte dei vettori è diofantea)
Sia $\tau > n - 1$. L'insieme di tutti i $\nu \in \mathbb{R}^n$ che non soddisfano l'@eq:kam-diophantine per nessun $\gamma > 0$ ha misura nulla.
:::

Lo dimostri nell'@exr:kam-diophantine-measure. Per uno $z$ fissato, i vettori cattivi stanno nello strato $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ attorno a un iperpiano. Gli strati sono infiniti e densi, ma il loro volume totale in una palla è al più una costante per $\gamma$. La @fig:kam-diophantine li mostra per $n = 2$.

::: figure fig:kam-diophantine {fig=c8-kam-diophantine width=0.7}
Il quadrato unitario dei vettori $\nu$ per $n = 2$. Ogni strato grigio contiene i vettori con $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ per un dato $z$, con $\gamma = 0.1$, $\tau = 1.5$ e $\lvert z\rvert \le 12$. Gli strati passano per $0$ e diventano sottili al crescere di $\lvert z\rvert$. Quello che resta è bianco. La retta in evidenza ha pendenza aurea e, lontano da $0$, passa nella parte bianca.
:::

L'unione di tutti gli strati è strana. È aperta e densa, poiché contiene un insieme denso di vettori risonanti, eppure la sua misura è piccola. Qui due significati di «la maggior parte» non coincidono.

::: example ex:kam-golden (Il numero aureo)
Sia $\nu = (1, \alpha)$ con $\alpha = (\sqrt5 - 1)/2$. Questo vettore è diofanteo con $\tau = n - 1 = 1$, il valore più piccolo che la @prop:kam-dirichlet consente. Dimostri nell'@exr:kam-golden che $\gamma = (3 - \sqrt5)/2 \approx 0.382$ è ammissibile. I record vengono dai numeri di Fibonacci.

| $\lvert z\rvert$ | 1 | 2 | 3 | 5 | 8 | 13 |
| --- | --- | --- | --- | --- | --- | --- |
| $z$ | $(1, -1)$ | $(-1, 2)$ | $(-2, 3)$ | $(-3, 5)$ | $(-5, 8)$ | $(-8, 13)$ |
| $\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.2361 | 0.1459 | 0.0902 | 0.0557 | 0.0344 |
| $\lvert z\rvert\cdot\lvert\langle z, \nu\rangle\rvert$ | 0.3820 | 0.4721 | 0.4377 | 0.4508 | 0.4458 | 0.4477 |
:::

## La serie di Lindstedt

Per una sola frequenza la condizione diofantea non serve. Ma l'idea di Lindstedt si vede già lì: sviluppare la frequenza in potenze di $\varepsilon$ insieme alla soluzione.

::: definition def:kam-lindstedt-series (Serie di Lindstedt)
Sia $x'' + x = \varepsilon f(x, x')$. Una **serie di Lindstedt** per la soluzione periodica con $x(0) = A$ e $x'(0) = 0$ è una coppia di serie di potenze
$$ x = x_0(s) + \varepsilon x_1(s) + \varepsilon^2x_2(s) + \cdots , \qquad \nu = 1 + \varepsilon\nu_1 + \varepsilon^2\nu_2 + \cdots , \qquad s = \nu t , $$ {#eq:kam-lindstedt}
che risolvono l'equazione a ogni ordine di $\varepsilon$, dove tutte le $x_k$ hanno periodo $2\pi$ in $s$.
:::

::: algorithm alg:kam-lindstedt (Un ordine della serie di Lindstedt)
*Input:* i termini $x_0, \dots, x_{k-1}$ e $\nu_1, \dots, \nu_{k-1}$.

1. Sostituisci l'@eq:kam-lindstedt in $\nu^2x_{ss} + x = \varepsilon f(x, \nu x_s)$ e raccogli i termini con $\varepsilon^k$. Questo dà $x_k'' + x_k = r_k(s)$, dove $r_k$ contiene il numero incognito $\nu_k$.
2. Scegli $\nu_k$ in modo che $r_k$ non abbia termini con $\cos s$. Se resta un termine con $\sin s$, fermati: non esiste una serie di questo tipo.
3. Risolvi per $x_k$ con $x_k(0) = 0$ e $x_k'(0) = 0$, un termine di Fourier alla volta.

*Output:* $\nu_k$ e $x_k$.
:::

Il passo 2 elimina i termini secolari. Una forza $\cos s$ su un oscillatore di frequenza $1$ dà la soluzione $\frac12s\sin s$, che non è periodica. Questo è il caso $\langle z, \nu\rangle = 0$ della @prop:kam-homological in un'altra forma.

::: proposition prop:kam-lindstedt-duffing (La frequenza dell'oscillatore di Duffing)
Sia $x'' + x + \varepsilon x^3 = 0$ con $x(0) = A$, $x'(0) = 0$, e sia $\delta = \varepsilon A^2 \ge 0$. La serie di Lindstedt inizia con
$$ \nu = 1 + \tfrac38\varepsilon A^2 + O(\varepsilon^2) , \qquad x = A\cos s + \varepsilon\,\frac{A^3}{32}(\cos 3s - \cos s) + O(\varepsilon^2) . $$ {#eq:kam-duffing-series}
La frequenza vera soddisfa
$$ 1 + \tfrac38\delta - \tfrac{57}{256}\delta^2 \le \nu \le 1 + \tfrac38\delta . $$ {#eq:kam-duffing-bounds}
:::

Lo dimostri nell'@exr:kam-duffing. Le due stime sono importanti: trasformano una serie formale in un enunciato sulla frequenza vera. Il pacchetto le verifica con l'integrale del periodo della @prop:phpl-period.

```go file=examples/C8/kam/kam.go region=duffing
force := func(x float64) float64 { return -x - eps*x*x*x }
step := func(x, v, h float64) (float64, float64) {
    k1, l1 := v, force(x)
    k2, l2 := v+h/2*l1, force(x+h/2*k1)
    k3, l3 := v+h/2*l2, force(x+h/2*k2)
    k4, l4 := v+h*l3, force(x+h*k3)
    return x + h/6*(k1+2*k2+2*k3+k4), v + h/6*(l1+2*l2+2*l3+l4)
}
t, x, v := math.Pi/2/(1+3*eps*a*a/8), a, 0.0
for i := 0; i < m; i++ {
    x, v = step(x, v, t/float64(m))
}
for i := 0; i < 20 && math.Abs(x) > 1e-14*a; i++ {
    s := -x / v
    x, v = step(x, v, s)
    t += s
}
return math.Pi / 2 / t
```

| $\varepsilon$ | $A$ | $\nu$ | $1 + \frac38\varepsilon A^2$ | differenza |
| --- | --- | --- | --- | --- |
| 0.01 | 1 | 1.003742 | 1.003750 | 0.000008 |
| 0.1 | 1 | 1.036717 | 1.037500 | 0.000783 |
| 0.1 | 2 | 1.138908 | 1.150000 | 0.011092 |
| 0.1 | 3 | 1.289811 | 1.337500 | 0.047689 |
| 1 | 1 | 1.317776 | 1.375000 | 0.057224 |

Il primo ordine è buono per la frequenza anche dove le curve si allontanano molto dal moto armonico, come mostra la @fig:kam-duffing.

::: figure fig:kam-duffing {fig=c8-kam-duffing width=0.95}
L'oscillatore di Duffing $x'' + x + \varepsilon x^3 = 0$. (a) La frequenza in funzione di $\varepsilon A^2$ (in evidenza), il primo ordine $1 + \frac38\varepsilon A^2$ (linea tratteggiata) e la stima dal basso dell'@eq:kam-duffing-bounds (in chiaro). (b) Per $\varepsilon = 0.1$ e $A = 3$, la soluzione (in evidenza), la curva $A\cos t$ con la frequenza errata $1$ (in chiaro), e $A\cos(\nu_*t)$ con $\nu_* = 1 + \frac38\varepsilon A^2$ (linea tratteggiata).
:::

Con due o più frequenze la serie di Lindstedt ha i denominatori della @prop:kam-homological a ogni ordine. Se queste serie convergessero su un insieme aperto di azioni, il sistema avrebbe $n$ integrali. Per un teorema di Poincaré questo è falso in generale [@poincare1892], e ne dimostri un caso nell'@exr:kam-poincare. Rimane la domanda se convergano per un vettore di frequenze diofanteo fissato.

::: check chk:kam-small-divisors
1. Risolvi l'@eq:kam-homological per $h = \cos\varphi_1 + \cos(\varphi_1 - \varphi_2)$ e $\nu = (1, \alpha)$. Per quali $\alpha$ non esiste soluzione?
2. $\nu = (1, \sqrt2, 1 + \sqrt2)$ è diofanteo?
3. Che cosa non va nell'@alg:kam-lindstedt per l'equazione smorzata $x'' + x = -\varepsilon x'$?
:::
