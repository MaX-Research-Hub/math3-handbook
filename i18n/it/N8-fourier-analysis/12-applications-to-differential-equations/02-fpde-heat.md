---
title: L'equazione del calore su tutto lo spazio
source: content/N8-fourier-analysis/12-applications-to-differential-equations/02-fpde-heat.md
source_hash: "687c8af0"
translator: agent
reviewed_by: ""
---

Risolviamo $u_t = \Delta u$ su $\mathbb{R}^n$ per $t > 0$ con $u = f$ per $t = 0$. Il fattore della tabella è la trasformata della gaussiana nell'@eq:ftr-gauss-kernel con $\delta = 4\pi t$.

::: definition def:fpde-heat-kernel (Nucleo del calore)
Il **nucleo del calore** su $\mathbb{R}^n$ è la famiglia di funzioni
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad t > 0 , \qquad \text{con }  \hat K_t(\xi) = e^{-4\pi^2 t |\xi|^2} . $$ {#eq:fpde-heat-kernel}
:::

::: lean def:fpde-heat-kernel
:::

::: proposition prop:fpde-heat-good-kernel (Il nucleo del calore è un buon nucleo)
1. $K_t > 0$ e $\int_{\mathbb{R}^n} K_t = 1$ per ogni $t > 0$.
2. Per ogni $\delta > 0$, $\int_{|x| \ge \delta} K_t(x) \, dx \to 0$ per $t \to 0$.
3. $K_s * K_t = K_{s + t}$ per $s, t > 0$.
4. Come funzione di $x$ e $t > 0$, $K_t$ ha derivate di ogni ordine, e $\partial_t K_t = \Delta K_t$.
:::

::: proof
L'integrale è $\hat K_t(0) = 1$. Nella parte 2 la sostituzione $x = \sqrt t \, z$ dà $\int_{|z| \ge \delta/\sqrt t} K_1(z) \, dz$, la coda di una funzione integrabile. Per la parte 3, entrambi i membri hanno trasformata $e^{-4\pi^2 (s + t) |\xi|^2}$ per il @thm:ftr-convolution, ed entrambi i membri sono continui, quindi il @cor:ftr-injective dà l'uguaglianza ovunque. Per la parte 4, $\partial_j^2 K_t = \big( \frac{x_j^2}{4t^2} - \frac{1}{2t} \big) K_t$, e la somma su $j$ è $\big( \frac{|x|^2}{4t^2} - \frac{n}{2t} \big) K_t = \partial_t K_t$.
:::

::: lean prop:fpde-heat-good-kernel
:::

La @fig:fpde-heat mostra il nucleo sulla retta. La sua ampiezza cresce come $\sqrt t$.

::: figure fig:fpde-heat {fig=n8-fpde-heat width=0.8}
Il nucleo del calore su $\mathbb{R}$ ai tempi $t = 0.01$, $0.1$ e $1$. Le altezze in $0$ sono $2.821$, $0.892$ e $0.282$, e ogni area è $1$.
:::

Il lemma successivo estende la @prop:lsp-mollify ai nuclei senza supporto compatto. Qui serve con $K = K_1$ e $\varepsilon = \sqrt t$, poiché $K_t(x) = \varepsilon^{-n} K_1(x/\varepsilon)$.

::: lemma lem:fpde-means (Medie con un nucleo positivo) {lean="none: Mathlib has no Lp and uniform convergence of means with a general positive kernel"}
Sia $K \ge 0$ su $\mathbb{R}^n$ con $\int K = 1$, e sia $K_\varepsilon(x) = \varepsilon^{-n} K(x/\varepsilon)$ per $\varepsilon > 0$.

1. Sia $f \in L^p(\mathbb{R}^n)$ con $1 \le p < \infty$. Allora $\lVert K_\varepsilon * f \rVert_p \le \lVert f \rVert_p$, e $K_\varepsilon * f \to f$ in $L^p$ per $\varepsilon \to 0$.
2. Sia $f$ limitata e misurabile. Allora $|K_\varepsilon * f| \le \sup |f|$. Se $f$ è continua in $x_0$, allora $(K_\varepsilon * f)(x) \to f(x_0)$ per $(x, \varepsilon) \to (x_0, 0)$. Se $f$ è uniformemente continua, allora $K_\varepsilon * f \to f$ uniformemente.
:::

::: proof
Parte 1. La maggiorazione è la disuguaglianza di Young. Con $y = \varepsilon z$ ottieni $(K_\varepsilon * f)(x) - f(x) = \int K(z) \big( f(x - \varepsilon z) - f(x) \big) \, dz$. Qui $K(z) \, dz$ è una misura di probabilità, quindi per la disuguaglianza di Jensen e il teorema di Tonelli $\lVert K_\varepsilon * f - f \rVert_p^p$ è al più $\int K(z) \, \lVert f(\cdot - \varepsilon z) - f \rVert_p^p \, dz$. Per ogni $z$ la norma tende a $0$ (@prop:lsp-translation), e la sua $p$-esima potenza è al più $2^p \lVert f \rVert_p^p$. La convergenza dominata conclude la dimostrazione.

Parte 2. Vale $|(K_\varepsilon * f)(x) - f(x_0)| \le \int K(z) \, |f(x - \varepsilon z) - f(x_0)| \, dz$. La funzione integranda è al più $2 \sup |f| \, K(z)$, e per ogni $z$ tende a $0$ per $(x, \varepsilon) \to (x_0, 0)$. Puoi applicare la convergenza dominata lungo ogni successione. Se $f$ è uniformemente continua, allora $\sup_x |f(x - \varepsilon z) - f(x)|$ tende a $0$ per ogni $z$, e lo stesso ragionamento dà la convergenza uniforme.
:::

## La soluzione

Per $f \in \mathcal{S}'(\mathbb{R}^n)$ la convoluzione $K_t * f$ è la funzione $x \mapsto f(K_t(x - \cdot))$ del Capitolo 8. Se $f \in L^p$, è l'integrale $\int K_t(x - y) f(y) \, dy$.

::: theorem thm:fpde-heat (L'equazione del calore su tutto lo spazio) {lean="none: Mathlib has no heat equation and no convolution of a tempered distribution with the heat kernel"}
Sia $f \in \mathcal{S}'(\mathbb{R}^n)$ e $u(\cdot, t) = K_t * f$ per $t > 0$.

1. La funzione $u$ ha derivate di ogni ordine su $\mathbb{R}^n \times (0, \infty)$, $u_t = \Delta u$, e $u(\cdot, t)$ ha trasformata $e^{-4\pi^2 t |\xi|^2} \hat f$.
2. Per $t \to 0$, $u(\cdot, t) \to f$ in $\mathcal{S}'(\mathbb{R}^n)$. Se $f \in \mathcal{S}(\mathbb{R}^n)$, allora $u(\cdot, t) \to f$ in $\mathcal{S}(\mathbb{R}^n)$.
3. Se $f \in L^p(\mathbb{R}^n)$ con $1 \le p < \infty$, allora $\lVert u(\cdot, t) \rVert_p \le \lVert f \rVert_p$, e $u(\cdot, t) \to f$ in $L^p$.
4. Se $f \in L^\infty(\mathbb{R}^n)$, allora $|u| \le \lVert f \rVert_\infty$, e $u(x, t) \to f(x_0)$ per $(x, t) \to (x_0, 0)$ in ogni punto $x_0$ dove $f$ è continua. Se $f$ è limitata e uniformemente continua, allora $u(\cdot, t) \to f$ uniformemente.
:::

::: proof
Nella parte 1 spostiamo tutte le derivate sul nucleo, dimostriamo la parte 2 nelle frequenze, e ricaviamo le parti 3 e 4 dal lemma.

Parte 1. Sia $k(x, t; y) = K_t(x - y)$. Ogni derivata di $k$ rispetto a $x$, $t$ e $y$ è un polinomio in $x - y$ e potenze di $\frac1t$, moltiplicato per $k$. Quindi per $(x, t)$ in un compatto $M \subset \mathbb{R}^n \times (0, \infty)$ è in modulo al più $C_m (1 + |y|)^{-m}$, per ogni $m$. Per la formula di Taylor i rapporti incrementali di $k$ rispetto a $x_j$ e a $t$ tendono alle derivate in $\mathcal{S}(\mathbb{R}^n)$, come funzioni di $y$. Il funzionale $f$ è continuo su $\mathcal{S}(\mathbb{R}^n)$. Quindi $u(x, t) = f(k(x, t; \cdot))$ ha derivate parziali $f(\partial_{x_j} k)$ e $f(\partial_t k)$. Lo stesso passaggio vale per queste derivate, quindi $u$ ha derivate di ogni ordine. In particolare $u_t - \Delta u = f(\partial_t k - \Delta_x k) = 0$. La trasformata si trova con la parte 3 della @prop:tdis-rules.

Parte 2. Sia $\psi \in \mathcal{S}(\mathbb{R}^n)$. Affermiamo che $\hat K_t \psi \to \psi$ in $\mathcal{S}(\mathbb{R}^n)$. Per $0 < t \le 1$ vale $|\hat K_t(\xi) - 1| \le 4\pi^2 t |\xi|^2$. Ogni derivata di $\hat K_t$ di ordine almeno $1$ è $t \, \hat K_t$ moltiplicato per un polinomio in $t$ e $\xi$. Quindi tutte le derivate di $\hat K_t - 1$ sono in modulo al più $t$ moltiplicato per una potenza di $1 + |\xi|$, a meno di una costante, e la regola di Leibniz dà la tesi. Per $f \in \mathcal{S}(\mathbb{R}^n)$ questo dà $\hat u(\cdot, t) = \hat K_t \hat f \to \hat f$ in $\mathcal{S}(\mathbb{R}^n)$, e lì la trasformata inversa è continua (parte 1 del @thm:ftr-inversion). Per $f \in \mathcal{S}'(\mathbb{R}^n)$ dà $(\hat K_t \hat f)(\psi) = \hat f(\hat K_t \psi) \to \hat f(\psi)$, e basta applicare il @thm:tdis-isomorphism.

Le parti 3 e 4 sono il @lem:fpde-means con $K = K_1$ e $\varepsilon = \sqrt t$. Una modifica di $f$ su un insieme di misura nulla non cambia $K_t * f$, quindi $\sup |f|$ può essere sostituito con $\lVert f \rVert_\infty$.
:::

La parte 3 non vale per $p = \infty$. Ogni $u(\cdot, t)$ è continua, e un limite uniforme di funzioni continue è continuo. Quindi l'indicatrice di $[-1, 1]$ non è il limite delle sue $u(\cdot, t)$ in $L^\infty$.

::: corollary cor:fpde-heat-smoothing (Regolarizzazione) {lean="none: Mathlib has no convolution of a tempered distribution with the heat kernel"}
Sia $t > 0$.

1. Per ogni $f \in \mathcal{S}'(\mathbb{R}^n)$, $K_t * f$ è una funzione a crescita temperata, con derivate di ogni ordine.
2. Se $f \in L^p(\mathbb{R}^n)$ con $1 \le p \le \infty$, allora $|(K_t * f)(x)| \le (4\pi t)^{-n/(2p)} \lVert f \rVert_p$ per ogni $x$.
3. Se $f \ge 0$ è limitata o integrabile e non è $0$ quasi ovunque, allora $(K_t * f)(x) > 0$ per ogni $x$.
:::

::: proof
La parte 1 è la @prop:tdis-convolution-smooth. Per la parte 2 sia $q$ l'esponente coniugato di $p$. Se $q < \infty$, allora $\int K_t^q \le (\sup K_t)^{q - 1} \int K_t = (4\pi t)^{-n(q - 1)/2}$. Quindi $\lVert K_t \rVert_q \le (4\pi t)^{-n/(2p)}$, anche per $q = \infty$, e la disuguaglianza di Hölder conclude. Nella parte 3 la funzione integranda $K_t(x - y) f(y)$ è positiva su un insieme di misura positiva.
:::

::: example ex:fpde-heat-box (Un segmento caldo)
Sia $f = \mathbf{1}_{[-1, 1]}$ sulla retta. Allora
$$ u(x, t) = \int_{-1}^{1} K_t(x - y) \, dy = \frac{1}{\sqrt \pi} \int_{(x - 1)/(2\sqrt t)}^{(x + 1)/(2\sqrt t)} e^{-s^2} \, ds . $$
Nell'estremo $x = 1$ il limite per $t \to 0$ è $\frac12$, la media dei due lati. Al centro, $u(0, 0.1) = 0.975$ e $u(0, 1) = 0.520$. Per $x = 3$ e $t = 0.01$ la temperatura è circa $10^{-45}$, ma non $0$: il calore non ha una velocità massima. La @fig:fpde-heat-solution mostra le curve.
:::

::: figure fig:fpde-heat-solution {fig=n8-fpde-heat-solution width=0.8}
La temperatura che parte dall'indicatrice di $[-1, 1]$ (linea sottile), a $t = 0.01$, $0.1$ e $1$. I valori in $x = 0$ sono $1.000$, $0.975$ e $0.520$. Tutte le curve hanno area $2$.
:::

## Unicità

::: proposition prop:fpde-heat-uniqueness (Unicità per crescita polinomiale) {lean="none: Mathlib has no heat equation and no uniqueness for it"}
Sia $T > 0$, e sia $u$ continua su $\mathbb{R}^n \times [0, T]$. Siano $u_t$ e le derivate di $u$ rispetto a $x$ fino all'ordine $2$ continue su $\mathbb{R}^n \times (0, T)$, dove $u_t = \Delta u$. Supponi che
$$ |u(x, t)| \le C (1 + |x|)^N \qquad \text{per ogni }  x \in \mathbb{R}^n , \ 0 \le t \le T . $$ {#eq:fpde-growth}
Allora $u(\cdot, t) = K_t * f$ per $0 < t \le T$, dove $f = u(\cdot, 0)$.
:::

::: proof
Passiamo alle trasformate, e le applichiamo a una soluzione che va indietro nel tempo.

Sia $u(t)$ la distribuzione temperata $\psi \mapsto \int u(x, t) \psi(x) \, dx$. Per l'@eq:fpde-growth queste distribuzioni formano una famiglia limitata su $[0, T]$, e $t \mapsto u(t)(\psi)$ è continua per convergenza dominata.

Prima sia $\psi \in C_c^\infty(\mathbb{R}^n)$. Per $0 < t < T$ deriviamo sotto il segno di integrale e integriamo per parti: $\frac{d}{dt} u(t)(\psi) = \int \Delta u \, \psi \, dx = u(t)(\Delta \psi)$. Quindi $u(t)(\psi) = u(0)(\psi) + \int_0^t u(s)(\Delta \psi) \, ds$ per $0 \le t \le T$. Entrambi i membri sono maggiorati da una costante moltiplicata per qualche $q_m(\psi)$, e $C_c^\infty(\mathbb{R}^n)$ è densa in $\mathcal{S}(\mathbb{R}^n)$ (@lem:tdis-dense). Quindi la formula vale per ogni $\psi \in \mathcal{S}(\mathbb{R}^n)$, e così pure la formula per la derivata. Per le trasformate questo dice che $\hat u'(t) = -4\pi^2 |\xi|^2 \, \hat u(t)$.

Ora sia $\chi \in C_c^\infty(\mathbb{R}^n)$ e $\varphi_t = e^{4\pi^2 t |\xi|^2} \chi$. Il fattore cresce rapidamente, ma $\chi$ ha supporto compatto, quindi $\varphi_t \in C_c^\infty(\mathbb{R}^n)$ e $\varphi_t' = 4\pi^2 |\xi|^2 \varphi_t$. Per il @lem:fpde-product la derivata di $\hat u(t)(\varphi_t)$ su $(0, T)$ è $\hat u(t)(-4\pi^2 |\xi|^2 \varphi_t + \varphi_t') = 0$. Questa funzione è continua anche in $0$ e $T$: in $\hat u(t)(\varphi_t - \varphi_s) + (\hat u(t) - \hat u(s))(\varphi_s)$ entrambi i termini tendono a $0$ per $t \to s$, poiché la famiglia è limitata. Quindi $\hat u(t)(\varphi_t) = \hat f(\chi)$. Per un dato $t$, ogni $\theta \in C_c^\infty(\mathbb{R}^n)$ è $\varphi_t$ con la scelta $\chi = e^{-4\pi^2 t |\xi|^2} \theta$. Quindi $\hat u(t) = e^{-4\pi^2 t |\xi|^2} \hat f$ su $C_c^\infty(\mathbb{R}^n)$, e per densità su $\mathcal{S}(\mathbb{R}^n)$. Quindi $u(\cdot, t) = K_t * f$ come distribuzioni. Entrambe sono funzioni continue, quindi sono uguali ovunque.
:::

Senza una maggiorazione come l'@eq:fpde-growth, l'unicità non vale. Tychonoff trovò una funzione $u$ su $\mathbb{R} \times \mathbb{R}$ con derivate di ogni ordine tale che $u_t = u_{xx}$, $u = 0$ per $t \le 0$, e $u \ne 0$ in alcuni punti con $t > 0$ [@tychonoff1935b]. Per la proposizione $u$ non soddisfa nessuna maggiorazione della forma dell'@eq:fpde-growth. Qui il fatto è enunciato senza dimostrazione; l'@exr:fpde-tychonoff guida a una dimostrazione, e N9, *Equazioni alle derivate parziali*, dà la dimostrazione completa. Lo stesso articolo mostra che sulla retta una maggiorazione $|u(x, t)| \le C e^{a x^2}$ per $0 \le t \le T$, con qualsiasi $a$ e $T$, garantisce comunque l'unicità.

## Il programma

Su un computer si usa un intervallo grande $[-\frac L2, \frac L2)$ e $N$ campioni. La trasformata discreta (@def:fagr-fourier) tratta la funzione come se avesse periodo $L$, quindi le sue frequenze sono i multipli di $\frac1L$.

::: algorithm alg:fpde-heat (L'equazione del calore su un intervallo grande)
1. in ingresso $N$ campioni $f_j = f(x_j)$ con $x_j = -\frac L2 + \frac{jL}{N}$, $N$ potenza di $2$, e un tempo $t > 0$
2. $c \leftarrow$ la trasformata rapida di $f_0, \dots, f_{N - 1}$
3. Per $k = 0, \dots, N - 1$: $\xi \leftarrow \frac kL$ se $k \le \frac N2$, altrimenti $\frac{k - N}{L}$; $c_k \leftarrow e^{-4\pi^2 t \xi^2} c_k$
4. Restituisci la trasformata rapida inversa di $c$
:::

```go file=examples/N8/pde/pde.go region=heat
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= complex(math.Exp(-4*math.Pi*math.Pi*t*xi*xi), 0)
}
u := Backward(c)
```

Il programma risolve l'equazione per la funzione di periodo $L$ che coincide con $f$ sull'intervallo. Se $f$ è vicina a $0$ fuori dall'intervallo, il risultato è quasi $\sum_m f(x + mL)$, e l'errore è il calore che entra dalle copie vicine di $f$. L'@exr:fpde-heat-compute lo misura.

::: check chk:fpde-heat
1. Sia $f = K_1$. Trova $K_t * f$ senza un integrale.
2. Sia $f(x) = x^2$ sulla retta. Dimostra che $u = x^2 + 2t$ risolve l'equazione del calore. Perché è $K_t * f$?
3. In che senso $K_t$ stesso tende a $\delta$ per $t \to 0$? Questa convergenza è in $L^1$?
:::
