---
title: Applicazioni a torsione
source: content/N10-dynamical-systems/12-area-preserving/04-apm-twist.md
source_hash: "2aba3246"
translator: agent
reviewed_by: ""
---

Per $K = 0$ l'applicazione $T_0(\theta, r) = (\theta + r, r)$ manda ogni circonferenza $r = c$ in se stessa e la ruota dell'angolo $c$. Le circonferenze con $r$ più grande ruotano più in fretta, quindi un segmento radiale si inclina, sempre di più a ogni passo. Lo mostra la @fig:apm-twist, e si vede anche che un $K$ piccolo curva le immagini senza cambiare la direzione dell'inclinazione.

::: figure fig:apm-twist {fig=n10-apm-twist panels=2 width=1.0}
Il segmento $V$ da $(1, 0.4)$ a $(1, 2.4)$ e le sue immagini $T_K V$ e $T_K^2 V$ nel piano. (a)~$K = 0$: le immagini sono segmenti inclinati verso destra, il secondo il doppio. (b)~$K = 0.97$: le immagini sono curve, ma lungo ognuna l'angolo cresce sempre con $r$, quindi ognuna incontra ogni retta verticale al più una volta.
:::

::: definition def:apm-twist-map (Applicazione a torsione)
Sia $I$ un intervallo. Una **applicazione a torsione** del cilindro $\mathbb{S} \times I$ è un'applicazione che conserva l'area il cui sollevamento $F(\theta, r) = (\theta', r')$ soddisfa $\partial\theta' / \partial r > 0$ in ogni punto. Se $I$ è chiuso, $F$ manda anche ogni retta del bordo $r = c$ di $\mathbb{R} \times I$ in se stessa.
:::

La condizione dice che $\theta'$ cresce lungo ogni segmento radiale, come mostra la @fig:apm-twist.

::: definition def:apm-standard-map (Applicazione standard)
Per $K \in \mathbb{R}$ l'**applicazione standard** è l'applicazione $T_K$ dell'@eq:apm-standard, sul cilindro $\mathbb{S} \times \mathbb{R}$ o sul toro $\mathbb{S} \times \mathbb{S}$.
:::

Dall'@eq:apm-jacobian, $\partial\theta'/\partial r = 1$, quindi $T_K$ è un'applicazione a torsione del cilindro. Il nome è dovuto a Chirikov [@chirikov1979], che dimostrò che molti sistemi, vicino a una risonanza, si riducono a questa applicazione. La @fig:apm-standard mostra come cambia il suo ritratto di fase quando $K$ varia.

::: figure fig:apm-standard {fig=n10-apm-standard panels=3 width=1.0}
L'applicazione standard sul toro per $K = 0.5$, $0.97$ e $2$. Di $20$ orbite di $800$ passi, quelle lungo cui un vettore tangente cresce lentamente sono scure: $19$, $11$ e $9$ nei tre casi. Le celle chiare di una griglia di $90$ per $90$ sono visitate dall'orbita di $(0.001, 0.001)$ in $10^5$ passi. Riempiono meno del $5$ per cento delle celle a $K = 0.5$ e più della metà a $K = 2$.
:::

## Funzioni generatrici

Due angoli determinano un tratto di orbita. Dati $\theta$ e $\theta'$ del sollevamento, la formula di $T_K$ dà $r' = \theta' - \theta$ e $r = \theta' - \theta - K\sin\theta$. Con
$$ h(\theta, \theta') = \tfrac12 (\theta' - \theta)^2 - K\cos\theta $$ {#eq:apm-standard-h}
le due formule diventano $r = -\partial_1 h(\theta, \theta')$ e $r' = \partial_2 h(\theta, \theta')$, dove $\partial_1$ e $\partial_2$ sono le derivate parziali nelle due variabili. Una funzione con questa proprietà si chiama funzione generatrice dell'applicazione.

::: theorem thm:apm-generating-function (Funzioni generatrici)
Sia $h$ di classe $C^2$ su un aperto di coppie $(x, x')$ con $\partial_1 \partial_2 h < 0$. Supponi che $F(x, y) = (x', y')$ sia definita da
$$ y = -\partial_1 h(x, x') , \qquad y' = \partial_2 h(x, x') . $$ {#eq:apm-generating}

1. $\det DF = 1$, quindi $F$ conserva l'area dove è iniettiva, e $\partial x'/\partial y = -1/\partial_1\partial_2 h > 0$.
2. Una successione $(x_k, y_k)$ con $y_k = -\partial_1 h(x_k, x_{k+1})$ per ogni $k$ è un'orbita di $F$ se e solo se
$$ \partial_2 h(x_{k-1}, x_k) + \partial_1 h(x_k, x_{k+1}) = 0 \quad \text{per ogni } k . $$ {#eq:apm-euler-lagrange}
:::

::: proof
1. Scrivi $h_{ij}$ per le derivate seconde in $(x, x')$. La derivata di $y = -\partial_1 h(x, x')$, con $x$ o $y$ fissato, dà $\partial x'/\partial y = -1/h_{12}$ e $\partial x'/\partial x = -h_{11}/h_{12}$. Allora $y' = \partial_2 h(x, x')$ dà $\partial y'/\partial y = -h_{22}/h_{12}$ e $\partial y'/\partial x = h_{12} - h_{11}h_{22}/h_{12}$. Il determinante di $DF$ è
$$ \frac{h_{11}h_{22}}{h_{12}^2} + \frac{1}{h_{12}} \Big( h_{12} - \frac{h_{11}h_{22}}{h_{12}} \Big) = 1 . $$
2. La successione è un'orbita quando $y_k = \partial_2 h(x_{k-1}, x_k)$, la seconda metà dell'@eq:apm-generating per il passo da $k - 1$ a $k$. Poiché $y_k = -\partial_1 h(x_k, x_{k+1})$, questo equivale all'@eq:apm-euler-lagrange.
:::

La parte 2 dice che la somma $\sum_{k=a}^{b-1} h(x_k, x_{k+1})$ ha un punto critico rispetto alle variabili $x_{a+1}, \dots, x_{b-1}$, con gli estremi fissati. Quindi le orbite sono i punti critici di un'azione discreta, come nel principio variazionale della meccanica. Per l'applicazione standard $\partial_1\partial_2 h = -1$, e l'@eq:apm-euler-lagrange diventa
$$ \theta_{k+1} - 2\theta_k + \theta_{k-1} = K\sin\theta_k , $$ {#eq:apm-lagrange}
una forma discreta dell'equazione del pendolo $\theta'' = K\sin\theta$. Un'orbita è una successione di angoli, e le altezze sono $r_k = \theta_k - \theta_{k-1}$.

## Orbite periodiche come punti critici

Un'orbita del sollevamento ha tipo $p/q$, con $q \ge 1$ e $p$ intero, se $\theta_{k+q} = \theta_k + 2\pi p$ e $r_{k+q} = r_k$ per ogni $k$. Dà un'orbita periodica di periodo $q$ sul cilindro, lungo cui l'angolo compie $p$ giri. Queste orbite sono i punti critici di
$$ W(\theta_0, \dots, \theta_{q-1}) = \sum_{k=0}^{q-1} h(\theta_k, \theta_{k+1}) , \qquad \theta_q = \theta_0 + 2\pi p . $$ {#eq:apm-action}
Infatti $h(\theta + 2\pi, \theta' + 2\pi) = h(\theta, \theta')$, quindi $\partial W/\partial\theta_k = 0$ è l'@eq:apm-lagrange in $k$, anche per $k = 0$.

La funzione $W$ non cambia quando ogni $\theta_k$ cresce di $2\pi$, e $W \ge \frac12 \sum (\theta_{k+1} - \theta_k)^2 - q|K|$. Quindi $W$ tende a $+\infty$ quando gli angoli si allontanano, e ha un minimo. L'applicazione standard ha un'orbita periodica di tipo $p/q$ per ogni $p$ e ogni $q \ge 1$. Un altro punto critico di $W$, una sella, dà una seconda orbita. Per $K = 0.8$ e il tipo $1/3$ il minimo è l'orbita che passa per $\theta = 0$, che è iperbolica, e la sella è l'orbita che passa per $\theta = \pi$, che è ellittica (@fig:apm-birkhoff).

La funzione `PeriodicOrbit` del pacchetto `symplectic` trova queste orbite con il metodo di Newton sull'@eq:apm-lagrange, partendo dagli angoli $c + 2\pi pk/q$ con $c = 0$ o $c = \pi$. La sua matrice è l'hessiana di $W$, tridiagonale con due elementi in più negli angoli: $2 + K\cos\theta_k$ sulla diagonale e $-1$ ai lati.

::: algorithm alg:apm-standard-map (Orbite dell'applicazione standard)
1. In ingresso: $K$, un punto iniziale $(\theta, r)$ e il numero di passi $n$.
2. Poni $M \leftarrow I$; riduci $\theta$ e $r$ modulo $2\pi$.
3. Ripeti $n$ volte: $M \leftarrow DT_K(\theta) \, M$ (@eq:apm-jacobian); $r \leftarrow r + K\sin\theta$; $\theta \leftarrow \theta + r$; riduci i due valori modulo $2\pi$ e annota $(\theta, r)$.
4. In uscita: i punti e $M = DT_K^n$ nel punto iniziale, che deve avere determinante $1$.
:::

La funzione `Orbit` segue l'algoritmo. Il prodotto $M$ è la derivata di $T_K^n$ per la regola della catena, e serve a controllare i calcoli.

```go file=examples/N10/symplectic/symplectic.go region=standard
pts := make([][2]float64, 0, n+1)
M := Identity
theta, r = Mod2Pi(theta), Mod2Pi(r)
pts = append(pts, [2]float64{theta, r})
for k := 0; k < n; k++ {
    M = Jacobian(K, theta).Mul(M) // the chain rule
    theta, r = Standard(K, theta, r)
    theta, r = Mod2Pi(theta), Mod2Pi(r) // the map has period 2 pi in both
    pts = append(pts, [2]float64{theta, r})
}
return pts, M
```

Per $K = 0.97$ e $50$ passi da $(1, 2)$ l'elemento più grande di $M$ ha modulo $8.58$, e $\det M = 0.999999999999943$. Il determinante si allontana da $1$ solo per l'arrotondamento, poiché ogni fattore ha determinante esattamente $1$.

::: check chk:apm-twist
1. È $(\theta, r) \mapsto (\theta - r, r)$ un'applicazione a torsione nel senso della @def:apm-twist-map? E la sua inversa?
2. Trova una funzione generatrice per $T_0$, e le orbite di $T_0$ dall'@eq:apm-euler-lagrange.
3. Trova le orbite di tipo $0/1$ e $1/1$ di $T_K$ sul cilindro, per $0 < K < 2\pi$.
:::
