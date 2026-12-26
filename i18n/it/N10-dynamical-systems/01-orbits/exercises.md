---
title: Esercizi
source: content/N10-dynamical-systems/01-orbits/exercises.md
source_hash: "5c819bd7"
translator: agent
reviewed_by: ""
---

::: exercise exr:orb-squaring-orbits {level=1}
Sia $f(x) = x^2$ su $\mathbb{R}$. Per ogni $x \in \mathbb{R}$, descrivi l'orbita in avanti di $x$, stabilisci se $x$ è fisso, periodico o definitivamente periodico, e trova $\omega(x)$. Quali punti non hanno controimmagine, e quali ne hanno due?
:::

::: exercise exr:orb-quadratic-minus-one {level=1}
Sia $f(x) = x^2 - 1$.

1. Trova i punti fissi di $f$ e stabilisci se attirano o respingono.
2. Dimostra che $\{ 0, -1 \}$ è un $2$-ciclo e calcola il suo moltiplicatore.
3. Risolvi $f^2(x) = x$ e dimostra che $f$ non ha altri $2$-cicli.
:::

::: exercise exr:orb-classify {level=1}
Trova i punti fissi di ciascuna applicazione e classificali come attrattivi, repulsivi o neutri. Disegna una ragnatela a partire da un punto iniziale per ciascuna.

1. $x \mapsto \cos x$ su $\mathbb{R}$.
2. $x \mapsto x^3$ su $\mathbb{R}$.
3. $x \mapsto \frac12 x + \frac1x$ su $(0, \infty)$.
:::

::: exercise exr:orb-doubling-prime {level=2}
Sia $P_n$ il numero di punti di periodo minimo $n$ dell'applicazione di raddoppio.

1. Calcola $P_n$ per $n \le 8$ usando l'@eq:orb-divisor-sum.
2. Sia $p$ un primo. Dimostra che $P_p = 2^p - 2$ e che $P_p / p$ è il numero di cicli di periodo minimo $p$.
3. Deduci che $p$ divide $2^p - 2$. Questo è un caso del piccolo teorema di Fermat.
:::

::: exercise exr:orb-floyd {level=2}
1. Esegui a mano l'@alg:orb-orbit per l'applicazione di raddoppio con $x_0 = \frac{1}{10}$. Scrivi i valori di $k$, $\mu$ e $\lambda$.
2. Sia $x = p/q$ ridotto ai minimi termini con $q = 2^e q'$ e $q'$ dispari. Dimostra che $D^e(x)$ ha denominatore dispari e che $D^j(x)$ non lo ha per $j < e$. Concludi che il preperiodo di $x$ è $e$.
3. Dimostra che il periodo di $x$ è il minimo $\lambda \ge 1$ tale che $2^\lambda \equiv 1 \pmod{q'}$.
:::

::: exercise exr:orb-power-conjugacy {level=2}
Siano $f(x) = 2x$ e $g(x) = 3x$ su $[0, \infty)$.

1. Trova $\gamma > 0$ tale che $h(x) = x^\gamma$ sia una coniugazione da $f$ a $g$.
2. Dimostra che $h$ è un diffeomorfismo di $(0, \infty)$, ma che $h^{-1}$ non è derivabile in $0$.
3. Dimostra che nessuna coniugazione da $f$ a $g$ su $[0, \infty)$ è un diffeomorfismo. (Suggerimento: deriva $h \circ f = g \circ h$ in $0$.)
:::

::: exercise exr:orb-two-cycle-born {level=2}
Per l'applicazione logistica con $\mu > 3$, siano $q_1 < q_2$ il $2$-ciclo dell'@ex:orb-logistic-two-cycle.

1. Dimostra che $q_1$ e $q_2$ tendono al punto fisso $p_3 = \frac23$ per $\mu \to 3$.
2. Dimostra che il ciclo è repulsivo per $\mu > 1 + \sqrt6$, e che il suo moltiplicatore è $-1$ per $\mu = 1 + \sqrt6$.
3. Trova il $2$-ciclo e il suo moltiplicatore per $\mu = 4$, e confrontalo con l'immagine secondo $h$ del $2$-ciclo $\{ \frac25, \frac45 \}$ dell'applicazione a tenda.
:::

::: exercise exr:orb-degree-power {level=2}
Identifica la circonferenza $\mathbb{R}/\mathbb{Z}$ con la circonferenza unitaria di $\mathbb{C}$ con $x \mapsto e^{2\pi i x}$.

1. Dimostra che $z \mapsto z^d$, per un intero $d$, è l'applicazione della circonferenza $x \mapsto dx$, e trova il suo grado.
2. Trova il grado di $z \mapsto \bar z$ e di $z \mapsto z^2 \bar z^5$.
3. Dimostra che un'applicazione della circonferenza non suriettiva ha grado $0$.
:::

::: exercise exr:orb-degree-minus-one {level=2}
1. Dimostra che un'applicazione continua della circonferenza di grado $-1$ ha almeno due punti fissi. Trovali per la riflessione $x \mapsto -x$.
2. Dimostra che un omeomorfismo di grado $1$ può non avere punti fissi, oppure averne infiniti.
3. Sia $f$ un omeomorfismo di grado $-1$. Dimostra che $f^2$ ha grado $1$ e almeno due punti fissi.
:::

::: exercise exr:orb-suspension {level=2}
1. Dimostra che il flusso lineare $x' = 1$, $y' = \alpha$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$ ha come applicazione di Poincaré $R_\alpha$ sulla circonferenza $x = 0$, con tempo di ritorno $1$.
2. Dimostra che questo flusso è la sospensione di $R_\alpha$.
3. Usa il @thm:orb-irrational-rotation per dimostrare che per $\alpha$ irrazionale ogni orbita del flusso è densa nel toro.
:::

::: exercise exr:orb-count-periodic {level=2 compute=true}
Conta i punti di periodo $n$ dell'applicazione a tenda e dell'applicazione logistica $L(x) = 4x(1 - x)$, per $n = 1, \ldots, 14$.

1. Per l'applicazione a tenda, usa l'@alg:orb-periodic-count, con il pacchetto `iterate` o un tuo programma, e verifica il conteggio $2^n$.
2. Per $L$, conta i cambi di segno di $L^n(x) - x$ su una griglia di $N + 1$ punti equidistanti di $[0, 1]$, con $N = 10^5$ e $N = 10^6$, e confronta con $2^n$.
3. Spiega la differenza. In quali punti di $[0, 1]$ i tratti monotoni di $L^n$ sono più stretti, e quanto sono larghi?
:::

::: exercise exr:orb-lean {level=2 lean=true}
Dimostra in Lean che $0$ è un punto periodico di periodo $2$ di $f(x) = x^2 - 1$ su $\mathbb{R}$, nella forma `Function.IsPeriodicPt f 2 0` di Mathlib, con `norm_num`. Poi dimostra che $0$ non è fisso e che il suo periodo minimo `Function.minimalPeriod f 0` è $2$.
:::

::: exercise exr:orb-neutral-cases {level=3}
1. Dimostra che $0$ è un punto fisso attrattivo di $x \mapsto x - x^3$ e un punto fisso repulsivo di $x \mapsto x + x^3$, e trova il tasso con cui le orbite della prima applicazione tendono a $0$.
2. Dimostra che $0$ è attrattivo per $x \mapsto -x + x^3$ e repulsivo per $x \mapsto -x - x^3$, studiando le seconde iterate.
3. Sia $p$ un punto fisso di un'applicazione di classe $C^1$ di un intervallo. Dimostra che se $p$ è attrattivo allora $|f'(p)| \le 1$, e che se $p$ è repulsivo allora $|f'(p)| \ge 1$.
:::

::: exercise exr:orb-conjugacy-keeps {level=3}
Sia $h$ una coniugazione da $f \colon X \to X$ a $g \colon Y \to Y$.

1. Dimostra la parte 3 del @thm:orb-conjugacy-keeps: $h(\omega(x)) = \omega(h(x))$.
2. Dimostra la parte 4: $p$ è attrattivo per $f$ se e solo se $h(p)$ è attrattivo per $g$, e lo stesso vale per «repulsivo».
3. Sia $h$ solo una semiconiugazione. Dimostra che $h(\omega(x)) \subseteq \omega(h(x))$, con uguaglianza quando $X$ è compatto.
:::

::: exercise exr:orb-subgroup-rotation {level=3}
Questo esercizio dà una seconda dimostrazione della densità nel @thm:orb-irrational-rotation.

1. Sia $G$ un sottogruppo di $(\mathbb{R}, +)$ diverso da $\{ 0 \}$, e sia $a = \inf \{ g \in G : g > 0 \}$. Dimostra che $G = a\mathbb{Z}$ se $a > 0$, e che $G$ è denso in $\mathbb{R}$ se $a = 0$.
2. Sia $\alpha$ irrazionale. Dimostra che $\mathbb{Z} + \alpha \mathbb{Z}$ non è della forma $a\mathbb{Z}$, quindi è denso.
3. Deduci che l'orbita in avanti di $0$ rispetto a $R_\alpha$ è densa, e poi che ogni orbita in avanti lo è.
:::

::: exercise exr:orb-chebyshev {level=3}
Sia $C(x) = 2x^2 - 1$ su $[-1, 1]$.

1. Dimostra che $C(\cos \theta) = \cos 2\theta$ e che $k(x) = \cos \pi x$ è una coniugazione dall'applicazione a tenda a $C$.
2. Trova un'applicazione affine $a(x) = sx + t$ che coniughi $C$ all'applicazione logistica $L(x) = 4x(1 - x)$, e componi per ottenere una seconda dimostrazione della @prop:orb-tent-logistic.
3. Trova tutti i punti di periodo $3$ di $C$ in forma chiusa e raggruppali in cicli.
:::

::: exercise exr:orb-newton-doubling {level=4 source=devaney2003}
Il metodo di Newton per $g(x) = x^2 + 1$ è $N(x) = \frac12 (x - 1/x)$ su $\mathbb{R} \setminus \{ 0 \}$. Il libro di Devaney lo tratta come un sistema dinamico [@devaney2003].

1. Dimostra che $h(\theta) = \cot(\pi \theta)$ è un omeomorfismo da $(0, 1)$ su $\mathbb{R}$ tale che $N(h(\theta)) = h(2\theta \bmod 1)$ quando $2\theta \not\equiv 0$.
2. Prolunga $N$ a $\mathbb{R} \cup \{ \infty \}$ ponendo $N(0) = N(\infty) = \infty$, e dimostra che è coniugato all'applicazione di raddoppio della circonferenza.
3. Deduci che i punti periodici di $N$ sono densi in $\mathbb{R}$ e che $N$ ha un'orbita densa. Trova un $2$-ciclo di $N$ in forma chiusa.
4. Leggi il trattamento del metodo di Newton in Devaney e confronta il suo ragionamento con il tuo.
:::

::: exercise exr:orb-poincare-torus {level=4 source=poincare1885}
Nella terza parte della sua memoria sulle curve definite da equazioni differenziali [@poincare1885], Poincaré studia le curve integrali su un toro.

1. Leggi il capitolo sul toro. Lungo quale sezione Poincaré taglia il toro e come chiama l'immagine di un punto della sezione con l'applicazione di ritorno?
2. Poincaré dimostra che l'applicazione di ritorno conserva l'ordine ciclico dei punti sulla sezione. Spiega perché è vero, usando il fatto che due soluzioni non possono intersecarsi.
3. Poincaré introduce un numero che misura la rotazione media dell'applicazione di ritorno. Calcolalo per l'applicazione di ritorno $R_\alpha$ dell'@exr:orb-suspension e confronta le sue conclusioni per valori razionali e irrazionali con il @thm:orb-irrational-rotation.
:::
