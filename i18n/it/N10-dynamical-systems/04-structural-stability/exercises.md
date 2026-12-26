---
title: Esercizi
source: content/N10-dynamical-systems/04-structural-stability/exercises.md
source_hash: "4d32ecf3"
translator: agent
reviewed_by: ""
---

::: exercise exr:sst-c1-distance {level=1}
1. Calcola $d_1(f, g)$ su $[0, 1]$ per $f(x) = \frac x2$ e $g(x) = \frac x2 + 0.01 \sin 10x$.
2. Calcola $d_1(f, g)$ su $[0, 1]$ per $f(x) = x^2$ e $g(x) = x^2 + \delta x^2(1 - x)$ con $\delta > 0$.
3. Per le applicazioni della circonferenza con i sollevamenti $F(x) = 2x$ e $G(x) = 2x + 0.05 \sin 2\pi x + 1$, calcola $d_1(f, g)$.
:::

::: exercise exr:sst-cat-fixed {level=1}
Dimostra che $0$ è l'unico punto fisso dell'applicazione del gatto, risolvendo $(A - I)x \in \mathbb{Z}^2$ per $x \in [0, 1)^2$. Confronta con $|\det(A - I)|$.
:::

::: exercise exr:sst-cat-fifth {level=1}
Calcola l'orbita di $(\frac15, 0)$ rispetto all'applicazione del gatto e trova il suo periodo minimo. Quanti punti della griglia $G_5$ stanno su questa orbita?
:::

::: exercise exr:sst-linear-line {level=1}
Sia $f(x) = x + a x(1 - x)$ su $[0, 1]$ con $0 < |a| < 1$.

1. Dimostra che $f$ è un diffeomorfismo crescente di $[0, 1]$, e trova i suoi punti fissi e i relativi moltiplicatori.
2. Deduci dal @thm:sst-interval che $f$ è strutturalmente stabile. Quale estremo attrae le orbite quando $a > 0$?
3. Perché è escluso il caso $a = 0$?
:::

::: exercise exr:sst-cat-period-two {level=2}
1. Calcola $A^2 - I$ per l'applicazione del gatto e il suo determinante.
2. Trova le cinque soluzioni di $(A^2 - I)x \in \mathbb{Z}^2$ in $[0, 1)^2$.
3. Dimostra che le quattro soluzioni diverse da $0$ formano due orbite di periodo minimo $2$.
:::

::: exercise exr:sst-cubic {level=2}
Il punto fisso $0$ di $f(x) = x + x^3$ non è iperbolico. Per $\varepsilon \in \mathbb{R}$ sia $g_\varepsilon(x) = x + x^3 - \varepsilon x$.

1. Dimostra che $d_1(f, g_\varepsilon) = 2|\varepsilon|$ su $[-1, 1]$.
2. Per $0 < \varepsilon < 1$, trova i punti fissi di $g_\varepsilon$ in $[-1, 1]$ e dimostra che sono iperbolici. Quali attraggono?
3. Per $\varepsilon < 0$, dimostra che $0$ è l'unico punto fisso di $g_\varepsilon$ in $[-1, 1]$. Deduci che la tesi del @thm:sst-persistence non vale in $0$: il numero di punti fissi vicino a $0$ non è stabile.
:::

::: exercise exr:sst-pendulum-connection {level=2}
Sia $x' = y$, $y' = -\sin x - \varepsilon y$ con $\varepsilon \ge 0$, ed $E(x, y) = \frac12 y^2 - \cos x$.

1. Per $\varepsilon = 0$, dimostra che le curve $y = \pm 2\cos(x/2)$, $-\pi < x < \pi$, sono invarianti e che sono connessioni tra selle tra i punti di sella $(-\pi, 0)$ e $(\pi, 0)$.
2. Per $\varepsilon > 0$, dimostra che $\frac{d}{dt} E = -\varepsilon y^2$ e che non esiste alcuna orbita da $(-\pi, 0)$ a $(\pi, 0)$ né il contrario.
3. Il pendolo non smorzato è strutturalmente stabile in una regione contenente $[-\pi, \pi] \times [-2, 2]$?
:::

::: exercise exr:sst-doubling-first-order {level=2}
Sia $F_\varepsilon(x) = 2x + \varepsilon \sin 2\pi x$ per $\varepsilon$ piccolo, e sia $H_\varepsilon = I + u_\varepsilon$ la coniugazione del @thm:sst-expanding.

1. Scrivi $u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$ e dimostra dall'@eq:sst-expanding-equation che $2u_1(x) - u_1(2x) = \sin 2\pi x$.
2. Risolvi questa equazione con la serie $u_1(x) = \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+1} \pi x)$ e dimostra che la serie converge uniformemente.
3. Il massimo di $u_1$ è circa $0.665$. Confronta $0.12 \cdot 0.665$ con il massimo $0.0635$ di $h(x) - x$ nella @fig:sst-expanding e spiega la differenza.
:::

::: exercise exr:sst-gradient-torus {level=2}
Sia $V(x, y) = \cos 2\pi x + \cos 4\pi y$ sul toro.

1. Trova gli otto punti critici di $V$ e classificali come massimi, minimi e selle.
2. Trova le varietà stabile e instabile dei punti di sella del flusso gradiente.
3. Dimostra che il flusso gradiente è un sistema di Morse-Smale.
:::

::: exercise exr:sst-persistence-family {level=2}
Per la famiglia $f_\mu(x) = x + 0.2(\mu + x - x^3)$ dell'@ex:sst-fold-family:

1. Ricava $p'(\mu) = 1/(3p^2 - 1)$ dall'@eq:sst-branch e di nuovo derivando $\mu = p^3 - p$.
2. Per $\mu = 0$ il punto fisso $p = 1$ ha $L = (f'(1) - 1)^{-1}$. Usa l'@eq:sst-move per stimare quanto si sposta per $\mu = 0.01$ e confronta con $p'(0) \cdot 0.01$.
3. Dimostra che un punto fisso $p$ di $f_\mu$ è attrattivo se e solo se $1/\sqrt3 < |p| < \sqrt{11/3}$.
:::

::: exercise exr:sst-periodic-persistence {level=3}
Sia $f$ un'applicazione di classe $C^1$ di un aperto $U \subseteq \mathbb{R}^n$ con un punto periodico iperbolico $p$ di periodo minimo $k$.

1. Sia $K \subseteq U$ un compatto con $f^j(K) \subseteq U$ per $j < k$. Dimostra che per ogni $\eta > 0$ esiste $\varepsilon > 0$ tale che $d_1(f, g) < \varepsilon$ in un intorno di $K \cup f(K) \cup \cdots \cup f^{k-1}(K)$ implica $d_1(f^k, g^k) < \eta$ su $K$. Usa la regola della catena e la continuità uniforme di $Df$ sugli insiemi compatti.
2. Deduci che ogni $g$ abbastanza vicina a $f$ in norma $C^1$ vicino all'orbita di $p$ ha un punto periodico iperbolico di periodo minimo $k$ vicino a $p$.
:::

::: exercise exr:sst-homoclinic-dense {level=3}
Per l'applicazione del gatto, scrivi ogni $m \in \mathbb{Z}^2$ come $m = a(m) e_u + b(m) e_s$.

1. Dimostra che il punto $a(m) e_u$ della retta instabile è, modulo $\mathbb{Z}^2$, anche un punto della retta stabile per $0$. Quindi è un punto omoclinico di $0$, a meno che non sia $0$ in $T^2$.
2. Dimostra che $a(m) = \alpha m_1 + \beta m_2$ con $\alpha/\beta$ irrazionale e deduci che i numeri $a(m)$ sono densi in $\mathbb{R}$.
3. Usando la @prop:sst-cat-dense-lines, dimostra che i punti omoclinici di $0$ sono densi in $T^2$.
:::

::: exercise exr:sst-expanding-reversing {level=3}
Sia $f$ un'applicazione di classe $C^1$ della circonferenza con $f' < -1$, di grado $d \le -2$.

1. Dimostra che l'operatore $S$ della dimostrazione del @thm:sst-expanding è ancora una contrazione.
2. Dimostra che $H_n = F^n/d^n$ è crescente per ogni $n$ e completa la dimostrazione che $f$ è coniugata a $E_d$.
3. Per $d = -2$ e $F(0) = 0$, trova i due archi che prendono il posto di $[0, c)$ e $[c, 1)$ nell'@eq:sst-coding.
:::

::: exercise exr:sst-upright-torus {level=3}
Metti un toro in piedi, con l'altezza $V(\theta, \varphi) = (R + r\cos\varphi) \sin\theta$, $R > r > 0$, sul toro degli angoli $(\theta, \varphi)$. Considera il flusso gradiente $\theta' = -\partial_\theta V$, $\varphi' = -\partial_\varphi V$ in queste coordinate.

1. Trova i quattro punti critici di $V$, il valore e il tipo di ciascuno.
2. Dimostra che la circonferenza $\varphi = \pi$ è invariante e che è formata dalle due selle e dalle due connessioni tra selle.
3. Per $\delta \ne 0$ piccolo, sia $V_\delta = V + \delta \sin\varphi$, un'altezza leggermente inclinata. Dimostra che $V_\delta$ ha ancora quattro punti critici non degeneri e spiega perché il ragionamento della parte 2 non si applica più.
:::

::: exercise exr:sst-anosov {level=4 source=anosov1967}
La monografia di Anosov [@anosov1967] dimostra la stabilità strutturale dei sistemi che oggi portano il suo nome.

1. Esponi la definizione di Anosov di sistema U per un diffeomorfismo e per un flusso, e verifica che l'applicazione del gatto è un sistema U.
2. Trova il suo teorema sui flussi geodetici. Quale condizione sulla curvatura richiede e perché dà un sistema U?
3. Confronta la sua dimostrazione della stabilità strutturale con la dimostrazione del @thm:sst-cat-map. Quale passo sostituisce la periodicità del sollevamento?
:::

::: exercise exr:sst-peixoto-paper {level=4 source=peixoto1962}
L'articolo di Peixoto [@peixoto1962] dimostra il teorema enunciato nel @thm:sst-peixoto.

1. Esponi il suo teorema principale. Quali condizioni pone sui punti singolari, sulle orbite chiuse e sulle separatrici?
2. Quale topologia usa sullo spazio dei campi vettoriali e come si confronta con la distanza in norma $C^1$?
3. Peixoto dimostra la densità con piccole modifiche del campo. Descrivi la modifica che elimina una connessione tra selle e confrontala con la @prop:sst-saddle-connection.
:::

::: exercise exr:sst-compute-periods {level=2 compute=true}
Usa il pacchetto `torus`, oppure un tuo programma per l'@alg:sst-cat-period.

1. Calcola il periodo dell'applicazione del gatto sulla griglia $N \times N$ per $2 \le N \le 200$. Verifica che è uguale a metà del periodo di Pisano $\pi(N)$ per $N \ge 3$, e trova il periodo massimo e il valore di $N$ in cui è raggiunto.
2. Dimostra che $F_{m-1}^2 \equiv (-1)^m$ modulo $F_m$, dall'identità di Cassini $F_{m+1}F_{m-1} - F_m^2 = (-1)^m$. Deduci che $M^m \equiv F_{m-1} I$ modulo $F_m$, e che il periodo sulla griglia $F_m \times F_m$ divide $m$ se $m$ è pari e $2m$ se $m$ è dispari.
3. Calcola i periodi per $N = 55$, $89$, $144$, $233$ e $377$ e confronta con la parte 2.
:::

::: exercise exr:sst-lean {level=2 lean=true}
Definisci la matrice del gatto in Lean come `!![2, 1; 1, 1]` di tipo `Matrix (Fin 2) (Fin 2) ℤ`. Dimostra che il suo determinante è $1$ con `Matrix.det_fin_two_of`, che il suo quadrato è `!![5, 3; 3, 2]` con `Matrix.mul_fin_two`, e che $\det(A^2 - I) = -5$.
:::
