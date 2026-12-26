---
title: L'equazione delle onde
source: content/N8-fourier-analysis/12-applications-to-differential-equations/03-fpde-wave.md
source_hash: "1b8d7119"
translator: agent
reviewed_by: ""
---

L'**equazione delle onde** è $u_{tt} = \Delta u$ per una funzione $u(x, t)$ con $x \in \mathbb{R}^n$ e $t \in \mathbb{R}$. Descrive una corda per $n = 1$, una membrana per $n = 2$ e il suono per $n = 3$, in unità in cui la velocità delle onde è $1$. I dati sono la posizione $u = f$ e la velocità $u_t = g$ in $t = 0$. Per ogni frequenza la soluzione è $\hat u(\cdot, t) = C_t \hat f + S_t \hat g$, dove
$$ C_t(\xi) = \cos(2\pi t |\xi|) , \qquad S_t(\xi) = \frac{\sin(2\pi t |\xi|)}{2\pi |\xi|} , \qquad S_t(0) = t . $$ {#eq:fpde-wave-factors}

## La soluzione

La funzione $|\xi|$ non ha derivata in $0$, ma $C_t$ e $S_t$ hanno derivate di ogni ordine. Le loro serie di potenze sono
$$ C_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi t)^{2j}}{(2j)!} \, |\xi|^{2j} , \qquad S_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi)^{2j} t^{2j + 1}}{(2j + 1)!} \, |\xi|^{2j} . $$
Contengono solo potenze pari di $|\xi|$, e $|\xi|^2 = \xi_1^2 + \dots + \xi_n^2$ è un polinomio. Per $|\xi| \ge 1$ ogni derivata di $|\xi|$ di ordine almeno $1$ è limitata. Quindi ogni derivata di $C_t$ e $S_t$ in $\xi$ è limitata, uniformemente per $|t| \le T$. Perciò $C_t$ e $S_t$ hanno crescita temperata e agiscono su $\mathcal{S}'(\mathbb{R}^n)$.

::: theorem thm:fpde-wave (L'equazione delle onde) {lean="none: Mathlib has no wave equation for tempered distributions"}
Siano $f, g \in \mathcal{S}'(\mathbb{R}^n)$.

1. Esiste una e una sola famiglia $u(t) \in \mathcal{S}'(\mathbb{R}^n)$, $t \in \mathbb{R}$, con $u''(t) = \Delta u(t)$, $u(0) = f$ e $u'(0) = g$, tale che $u(t)$ e $u'(t)$ siano famiglie limitate su ogni intervallo $[-T, T]$. È data da $\hat u(t) = C_t \hat f + S_t \hat g$.
2. Se $f, g \in \mathcal{S}(\mathbb{R}^n)$, allora $u$ è una funzione con derivate di ogni ordine su $\mathbb{R}^n \times \mathbb{R}$, $u_{tt} = \Delta u$, e $u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$ per ogni $t$.
:::

::: proof
Spostiamo $C_t$ e $S_t$ sulla funzione test, e dimostriamo l'unicità con una funzione test che è una soluzione all'indietro nel tempo.

Esistenza. Sia $\psi \in \mathcal{S}(\mathbb{R}^n)$. Per le stime precedenti, $q_N(C_t \psi)$ e $q_N(S_t \psi)$ sono al più $C q_N(\psi)$ per $|t| \le T$. Per la formula di Taylor in $t$, $C_t \psi$ e $S_t \psi$ hanno derivate rispetto a $t$ in $\mathcal{S}(\mathbb{R}^n)$, cioè $-4\pi^2 |\xi|^2 S_t \psi$ e $C_t \psi$. Quindi $\hat u(t)(\psi) = \hat f(C_t \psi) + \hat g(S_t \psi)$ ha derivata seconda $\hat u(t)(-4\pi^2 |\xi|^2 \psi)$, con valori $\hat f(\psi)$ e $\hat g(\psi)$ della funzione e della sua derivata in $t = 0$. La trasformata inversa dà $u$, con $u$ e $u'$ limitate su $[-T, T]$.

Unicità. Sia $u$ una famiglia qualsiasi di questo tipo, fissa $t$ e poni $\varphi_s = S_{t - s} \psi$. Allora $\varphi_s' = -C_{t - s} \psi$ e $\varphi_s'' = -4\pi^2 |\xi|^2 \varphi_s$. Per il @lem:fpde-product la funzione $G(s) = \hat u'(s)(\varphi_s) - \hat u(s)(\varphi_s')$ ha derivata $\hat u''(s)(\varphi_s) - \hat u(s)(\varphi_s'') = \hat u(s)(-4\pi^2 |\xi|^2 \varphi_s + 4\pi^2 |\xi|^2 \varphi_s) = 0$. In $s = t$ vale $\varphi_t = 0$ e $\varphi_t' = -\psi$, quindi $G(t) = \hat u(t)(\psi)$. In $s = 0$ ottieni $G(0) = \hat g(S_t \psi) + \hat f(C_t \psi)$. Poiché $G(t) = G(0)$, i dati determinano $\hat u(t)$.

Parte 2. Ora $\hat u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$, quindi $u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$ e $u(x, t) = \int \hat u(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$. Tutte le derivate in $x$ e $t$ possono essere scambiate con l'integrale (@thm:mct-parameter-derivative).
:::

## Una dimensione

::: proposition prop:fpde-dalembert (Formula di d'Alembert) {lean="none: Mathlib has no d'Alembert formula for the wave equation"}
Sia $n = 1$, sia $f$ di classe $C^2$ e $g$ di classe $C^1$ su $\mathbb{R}$. Allora
$$ u(x, t) = \frac{f(x + t) + f(x - t)}{2} + \frac12 \int_{x - t}^{x + t} g(y) \, dy $$ {#eq:fpde-dalembert}
è di classe $C^2$, ed è l'unica soluzione $C^2$ di $u_{tt} = u_{xx}$ su $\mathbb{R}^2$ con $u(x, 0) = f(x)$ e $u_t(x, 0) = g(x)$. Per $f, g \in \mathcal{S}(\mathbb{R})$ è la soluzione del @thm:fpde-wave.
:::

::: proof
Due derivazioni mostrano che l'@eq:fpde-dalembert è una soluzione con questi dati. Sia $u$ una qualsiasi soluzione $C^2$ e poni $w = u_t + u_x$. Allora $w_t - w_x = u_{tt} - u_{xx} = 0$. Quindi $w$ è costante sulle rette dove $x + t$ è costante, e $w(x, t) = h(x + t)$ con $h = g + f'$. Su una retta $x = a + s$, $t = s$, la funzione $u$ ha derivata $w = h(a + 2s)$ in $s$. Integra da $0$ a $t$, con $a = x - t$:
$$ u(x, t) = f(x - t) + \int_0^t h(x - t + 2s) \, ds = f(x - t) + \frac12 \int_{x - t}^{x + t} \big( g(y) + f'(y) \big) \, dy . $$
Questa è l'@eq:fpde-dalembert. La funzione del @thm:fpde-wave è anche una soluzione $C^2$, quindi coincide con questa.
:::

I moltiplicatori dicono lo stesso: $C_t(\xi) = \frac12 (e^{2\pi i t \xi} + e^{-2\pi i t \xi})$ è la semisomma dei fattori di due traslazioni, e $S_t$ è la trasformata di $\frac12 \mathbf{1}_{[-t, t]}$ per $t > 0$. La @fig:fpde-wave mostra i due termini.

::: figure fig:fpde-wave {fig=n8-fpde-wave width=0.95}
Le due parti della formula di d'Alembert in $t = 0$ (linea sottile), $1$ e $2.5$. A sinistra: $f = e^{-\pi x^2}$, $g = 0$. La gobba si divide in due gobbe alte la metà. A destra: $f = 0$, $g = e^{-\pi x^2}$. La soluzione sale quasi fino a $\frac12$, e tra i due fronti resta a quel valore.
:::

Per $t > 0$ il valore $u(x, t)$ dipende solo dai dati in $[x - t, x + t]$. Quindi un segnale viaggia al più con velocità $1$. L'equazione delle onde non regolarizza: se $g = 0$ e $f$ ha un punto angoloso, allora $u$ ha due punti angolosi a ogni istante $t \ne 0$.

## Energia

::: proposition prop:fpde-wave-energy (L'energia è costante) {lean="none: Mathlib has no wave equation and no conservation of energy"}
Siano $f \in H^1(\mathbb{R}^n)$, $g \in L^2(\mathbb{R}^n)$ e sia $u$ la soluzione del @thm:fpde-wave. Allora $u(t) \in H^1(\mathbb{R}^n)$ e $u'(t) \in L^2(\mathbb{R}^n)$ per ogni $t$, e l'energia
$$ E(t) = \frac12 \int_{\mathbb{R}^n} \big( |u'(t)|^2 + |\nabla u(t)|^2 \big) \, dx $$
non dipende da $t$.
:::

::: proof
Poni $a(t) = 2\pi |\xi| \, \hat u(t)$, $b(t) = \hat u'(t)$ e $\alpha = 2\pi t |\xi|$. Per l'@eq:fpde-wave-factors,
$$ a(t) = \cos \alpha \; a(0) + \sin \alpha \; b(0) , \qquad b(t) = -\sin \alpha \; a(0) + \cos \alpha \; b(0) . $$
Qui $a(0) = 2\pi|\xi| \hat f$ e $b(0) = \hat g$ stanno in $L^2(\mathbb{R}^n)$, quindi anche $a(t)$ e $b(t)$. Inoltre $\hat u(t) \in L^2(\mathbb{R}^n)$, perché $|C_t| \le 1$ e $|S_t| \le |t|$. La matrice è una rotazione, quindi $|a(t)|^2 + |b(t)|^2 = |a(0)|^2 + |b(0)|^2$ per quasi ogni $\xi$. Per il teorema di Plancherel $\int |\nabla u(t)|^2 = \int |a(t)|^2$ e $\int |u'(t)|^2 = \int |b(t)|^2$. Integra in $\xi$.
:::

## Tre dimensioni

Per $n = 3$ sia $M_t h(x)$ la media di $h$ sulla sfera $|y - x| = t$. Se $f$ è di classe $C^3$ e $g$ di classe $C^2$, allora per $t > 0$ la soluzione è data dalla formula di Kirchhoff
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_t f(x) \big) + t \, M_t g(x) . $$ {#eq:fpde-kirchhoff}
Qui la enunciamo soltanto [@kirchhoff1883], [@evans2010, Sezione 2.4.1]. L'@exr:fpde-kirchhoff la ricava per dati in $\mathcal{S}(\mathbb{R}^3)$, e N9 la dimostra in generale con le medie sulle sfere.

Siano $f$ e $g$ nulle fuori dalla palla di raggio $r$ centrata in $0$. La sfera di raggio $t$ centrata in $x$ incontra questa palla solo se $t - r \le |x| \le t + r$. Quindi fuori da questo guscio $u(x, t) = 0$ (@fig:fpde-light-cone). Questo è il *fronte netto*: un ascoltatore in $x$ sente un suono breve come un suono breve.

::: figure fig:fpde-light-cone {fig=n8-fpde-light-cone width=0.75}
Onde in $\mathbb{R}^3$ da dati nella palla di raggio $r = \frac12$, sulla sezione $x_2 = x_3 = 0$. La soluzione può essere non nulla solo nell'insieme $t - r \le |x| \le t + r$. Le linee tratteggiate sono $|x| = t$. Un ascoltatore in $x_1 = 2$ sente l'onda da $t = 1.5$ a $t = 2.5$.
:::

Il fronte non è netto in ogni dimensione. Per $n = 1$ il termine della velocità nell'@eq:fpde-dalembert lascia dietro il fronte il valore $\frac12 \int g$, come a destra nella @fig:fpde-wave. Per $n = 2$ la soluzione usa i dati in tutto il disco $|y - x| \le t$, e un'onda su una membrana lascia una coda. In ogni dimensione la velocità è al più $1$. Per $n \ge 2$ questi fatti sono qui soltanto enunciati, e N9 li dimostra.

::: algorithm alg:fpde-wave (L'equazione delle onde con due fattori)
1. in ingresso campioni $f_j$ e $g_j$ su $[-\frac L2, \frac L2)$ come nell'@alg:fpde-heat, e un istante $t$
2. $c, d \leftarrow$ le trasformate rapide di $f$ e $g$
3. Per ogni $k$ con la sua frequenza $\xi$: $w \leftarrow 2\pi|\xi|$; $s \leftarrow \sin(wt)/w$ se $w > 0$, altrimenti $t$; $c_k \leftarrow \cos(wt) \, c_k + s \, d_k$
4. Restituisci la trasformata rapida inversa di $c$
:::

```go file=examples/N8/pde/pde.go region=wave
c, d := Forward(f), Forward(g)
for k := range c {
    w := 2 * math.Pi * math.Abs(Freq(k, len(c), length))
    s := t
    if w > 0 {
        s = math.Sin(w*t) / w
    }
    c[k] = complex(math.Cos(w*t), 0)*c[k] + complex(s, 0)*d[k]
}
u := Backward(c)
```

La risposta è corretta purché non sia arrivata nessuna onda da una copia vicina. Un solo passo raggiunge qualsiasi istante $t$.

::: check chk:fpde-wave
1. Sia $n = 1$, $f = 0$ e sia $g$ l'indicatrice di $[-1, 1]$. Calcola $u(0, t)$ per $t > 0$.
2. Perché $\sin(2\pi t|\xi|)$ senza il denominatore non ha crescita temperata?
3. Sia $f \in L^2(\mathbb{R}^n)$ e $g = 0$. Dimostra che $\lVert u(t) \rVert_2 \le \lVert f \rVert_2$. Può valere l'uguaglianza?
:::
