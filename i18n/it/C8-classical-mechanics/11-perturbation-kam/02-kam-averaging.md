---
title: Il metodo della media
source: content/C8-classical-mechanics/11-perturbation-kam/02-kam-averaging.md
source_hash: "543dffe1"
translator: agent
reviewed_by: ""
---

Una variabile lenta percepisce un'oscillazione veloce solo attraverso la sua media. Questa sezione rende precisa questa affermazione, dà una stima dell'errore e spiega così perché un pendolo scosso può stare a testa in giù.

## Il teorema

Considera l'equazione $x' = \varepsilon f(x, t)$, dove $f$ ha periodo $2\pi$ in $t$. In un periodo $x$ si muove di circa $\varepsilon$. Quindi $f$ vede quasi lo stesso $x$ per tutto un periodo, e puoi aspettarti che conti solo la media:
$$ \bar f(x) = \frac1{2\pi}\int_0^{2\pi}f(x, t)\,dt . $$ {#eq:kam-mean}

::: theorem thm:kam-averaging (Teorema della media)
Sia $D \subseteq \mathbb{R}^m$ aperto e sia $f \colon D \times \mathbb{R} \to \mathbb{R}^m$ di classe $C^1$ e di periodo $2\pi$ in $t$, con $\lvert f\rvert \le B$ e $\lVert\partial f/\partial x\rVert \le L$ per costanti $B, L > 0$. Sia $Y$ la soluzione di $Y' = \bar f(Y)$, $Y(0) = x_0$ su $[0, T]$, e $D$ contenga le palle chiuse di raggio $\rho > 0$ attorno a tutti i punti $Y(\tau)$. Poni
$$ C = 2\pi B(1 + LT)e^{LT} . $$ {#eq:kam-averaging-constant}
Allora per $0 < \varepsilon < \rho/C$ la soluzione di $x' = \varepsilon f(x, t)$, $x(0) = x_0$ esiste su $[0, T/\varepsilon]$, e
$$ \lvert x(t) - Y(\varepsilon t)\rvert \le C\varepsilon \qquad \text{per } 0 \le t \le \frac T\varepsilon . $$ {#eq:kam-averaging-bound}
:::

Lo dimostri nell'@exr:kam-averaging. Il punto chiave è breve. Sia $y(t) = Y(\varepsilon t)$ e $g = f - \bar f$. L'integrale $G(x, t) = \int_0^tg(x, s)\,ds$ è periodico in $t$, perché $g$ ha media $0$. Quindi resta limitato, anche se il tempo è lungo. Il punto $y(s)$ si muove con velocità al più $\varepsilon B$, e questo aggiunge un secondo termine limitato. Quindi $\varepsilon\int_0^tg(y(s), s)\,ds$ è dell'ordine di $\varepsilon$, e la disuguaglianza di Gronwall conclude la dimostrazione la dimostrazione. Bisogna anche mostrare che $x$ non esce da $D$ prima del tempo $T/\varepsilon$.

Il teorema controlla tempi dell'ordine di $1/\varepsilon$, non tempi più lunghi. La costante cresce con $T$ come $Te^{LT}$.

::: example ex:kam-averaging (Un decadimento con increspature)
Sia $x' = -\varepsilon x(1 + 2\cos t)$ e $x(0) = 1$. L'equazione mediata è $Y' = -Y$. Tutte e due hanno una formula esplicita:
$$ x(t) = e^{-\varepsilon(t + 2\sin t)} , \qquad Y(\varepsilon t) = e^{-\varepsilon t} . $$ {#eq:kam-ripples}
La differenza è al più $e^{2\varepsilon} - 1$, e questa è minore di $3\varepsilon$ per $0 < \varepsilon \le 0.1$. Qui la stima vale per ogni $t \ge 0$, ma è fortuna: tutte e due le soluzioni tendono a $0$. La @fig:kam-averaging mostra le due curve e la differenza divisa per $\varepsilon$.
:::

::: figure fig:kam-averaging {fig=c8-kam-averaging width=0.95}
L'equazione $x' = -\varepsilon x(1 + 2\cos t)$. (a) La soluzione (in colore) e la sua media $e^{-\varepsilon t}$ (linea tratteggiata) per $\varepsilon = 0.1$, fino al tempo $30$. (b) La differenza divisa per $\varepsilon$, in funzione di $\varepsilon t$, per $\varepsilon = 0.1$ e $\varepsilon = 0.02$ (in chiaro). Tutte e due le curve restano tra $-3$ e $3$. Il programma lo verifica.
:::

::: example ex:kam-van-der-pol (Il ciclo limite di van der Pol)
Sia $x'' + x = \varepsilon(1 - x^2)x'$. Per $\varepsilon = 0$ le soluzioni sono $x = r\cos(t + \theta)$, $x' = -r\sin(t + \theta)$ con $r$ e $\theta$ costanti. Per $\varepsilon > 0$ usa le stesse formule con $r$ e $\theta$ variabili. Da $r^2 = x^2 + x'^2$ ottieni $rr' = \varepsilon(1 - x^2)x'^2$, quindi con $\beta = t + \theta$
$$ r' = \varepsilon r\sin^2\beta\,(1 - r^2\cos^2\beta) , \qquad \theta' = \varepsilon\sin\beta\cos\beta\,(1 - r^2\cos^2\beta) . $$ {#eq:kam-van-der-pol}
Le medie in $t$ sono $\frac r2\bigl( 1 - \frac{r^2}4 \bigr)$ e $0$. Il raggio mediato risolve $R' = \frac R2\bigl( 1 - \frac{R^2}4 \bigr)$, quindi
$$ R(\tau)^2 = \frac4{1 + (4/R(0)^2 - 1)e^{-\tau}} . $$ {#eq:kam-van-der-pol-radius}
Ogni soluzione con $R(0) > 0$ tende a $R = 2$. Quindi fino al tempo $T/\varepsilon$ l'oscillatore resta a meno di $C\varepsilon$ da un moto la cui ampiezza tende a $2$, qualunque fosse la condizione iniziale. Il @thm:kam-averaging si applica con una regione $D$ dove $r$ è limitata e resta lontana da $0$.
:::

## Diversi angoli veloci

Nell'@eq:kam-equations le variabili veloci sono gli angoli, e sono $n$. La media nel tempo si sostituisce con la media sul toro.

::: definition def:kam-averaging-principle (Principio della media)
Considera $\varphi' = \nu(I) + \varepsilon f(\varphi, I)$, $I' = \varepsilon g(\varphi, I)$ su $T^n \times D$. Il **principio della media** è la regola che sostituisce la seconda equazione, fino a tempi dell'ordine di $1/\varepsilon$, con
$$ J' = \varepsilon\,\bar g(J) , \qquad \bar g(J) = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}g(\varphi, J)\,d\varphi_1 \cdots d\varphi_n . $$ {#eq:kam-torus-mean}
:::

Questo è un principio, non un teorema. Per un $\nu$ non risonante, la @prop:larn-weyl lo rende plausibile: le medie nel tempo sono medie sul toro. Per $n = 1$ e $\nu(I) \ge \nu_0 > 0$ è un teorema. Si può prendere l'angolo come nuovo tempo, e allora il @thm:kam-averaging si applica a meno di termini dell'ordine di $\varepsilon^2$ in $dI/d\varphi$. Per $n \ge 2$ può essere falso.

::: example ex:kam-averaging-fails (Una risonanza)
Sia $n = 2$, $\nu = (1, 1)$ e sia $I' = \varepsilon(1 + \cos(\varphi_1 - \varphi_2))$ per una variabile lenta. La media sul toro è $1$, quindi il principio dà $J' = \varepsilon$. Ma $\varphi_1 - \varphi_2$ è costante. Se vale $0$, allora $I' = 2\varepsilon$, e se vale $\pi$, allora $I' = 0$. Al tempo $1/\varepsilon$ l'errore è dell'ordine di $1$.
:::

Per un sistema hamiltoniano $g = -\partial H_1/\partial\varphi$. La sua media sul toro è $0$, perché $H_1$ è periodica in ogni angolo. Quindi il principio dice che le azioni non cambiano di una quantità finita fino al tempo $1/\varepsilon$. La stima dell'@eq:kam-trivial è allora di gran lunga troppo grande. Le eccezioni sono le risonanze, e ci torneremo nella @sec:kam-resonances.

## Il pendolo scosso

Nel Capitolo 4 abbiamo visto che un pendolo può stare in equilibrio a testa in giù se il suo punto di appoggio si muove su e giù abbastanza velocemente. Quella dimostrazione valeva per angoli piccoli ed era il calcolo di una traccia. Il metodo della media dà il motivo, e vale per tutti gli angoli.

Sia $\phi$ l'angolo dalla posizione verticale, e sia il punto di appoggio ad altezza $d\cos\Omega t$. Per l'@eq:sosc-pivot
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}\ell\sin\phi . $$ {#eq:kam-kapitza}
Manteniamo fissa la velocità massima $a = d\,\Omega$ del punto di appoggio e facciamo crescere $\Omega$. Allora l'ampiezza $d = a/\Omega$ è piccola. Il termine con $\Omega^2$ non è piccolo, ma è una derivata. Quindi usiamo
$$ w = \phi' + \frac a\ell\sin\Omega t\sin\phi $$ {#eq:kam-kapitza-w}
al posto di $\phi'$. Nel tempo $s = \Omega t$ il termine grande scompare:
$$ \frac{d\phi}{ds} = \frac1\Omega\Bigl( w - \frac a\ell\sin s\sin\phi \Bigr) , \qquad \frac{dw}{ds} = \frac1\Omega\Bigl( \frac g\ell\sin\phi + \frac a\ell\sin s\cos\phi\,\bigl( w - \frac a\ell\sin s\sin\phi \bigr) \Bigr) . $$ {#eq:kam-kapitza-system}
Questa ha la forma del @thm:kam-averaging con $\varepsilon = 1/\Omega$.

::: proposition prop:kam-kapitza (Il potenziale mediato)
Fissa $g, \ell, a > 0$, $T > 0$ e i valori $\phi(0)$ e $\phi'(0)$. Sia $\psi$ la soluzione di
$$ \psi'' = -V'(\psi) , \qquad V(\psi) = \frac g\ell\cos\psi + \frac{a^2}{4\ell^2}\sin^2\psi , $$ {#eq:kam-kapitza-potential}
con $\psi(0) = \phi(0)$ e $\psi'(0) = \phi'(0)$.

1. Esistono $C$ e $\Omega_0$ tali che $\lvert\phi(t) - \psi(t)\rvert \le C/\Omega$ per $0 \le t \le T$ e $\Omega \ge \Omega_0$.
2. Se $d^2\Omega^2 > 2g\ell$, allora $V$ ha un minimo locale stretto in $\psi = 0$, e i massimi più vicini sono in $\cos\psi = 2g\ell/(d^2\Omega^2)$.
3. Se $d^2\Omega^2 \le 2g\ell$, allora $V$ ha un massimo locale stretto in $\psi = 0$.
:::

Lo dimostri nell'@exr:kam-kapitza. La condizione è quella della @prop:sosc-kapitza. Il nuovo termine ha un significato. La parte veloce di $\phi'$ è $-\frac a\ell\sin\Omega t\sin\phi$, e metà della media del suo quadrato è $\frac{a^2}{4\ell^2}\sin^2\phi$. Quindi il potenziale mediato è l'energia potenziale più l'energia cinetica media del moto veloce, tutte e due divise per $m\ell^2$. Questa energia vale $0$ in $\phi = 0$ ed è grande per un pendolo orizzontale. Spinge il pendolo verso la verticale.

La @fig:kam-kapitza mostra il potenziale dalle due parti della soglia $a^2 = 2g\ell$.

::: figure fig:kam-kapitza {fig=c8-kam-kapitza width=0.95}
Il pendolo mediato per $g/\ell = \ell = 1$. (a) Il potenziale $V$. Per $a = 1$ (in chiaro) la posizione verticale $\psi = 0$ è un massimo, e per $a = 2$ è un minimo tra massimi in $\pm60^\circ$. (b) L'angolo $\phi$ per $a = 2$, $\Omega = 20$ e $\phi(0) = 0.5$ (in colore), e la sua media $\psi$ (linea tratteggiata).
:::

::: example ex:kam-kapitza (Un pendolo a testa in giù)
Sia $g/\ell = \ell = 1$ e $a = 2$. Allora $V = \cos\psi + \sin^2\psi$. I massimi sono in $\cos\psi = \frac12$, quindi in $\pm60^\circ$, con $V = 1.25$ contro $V(0) = 1$. Lascia partire il pendolo da fermo con $\phi(0) = 0.5$. La differenza massima tra $\phi$ e $\psi$ per $0 \le t \le 10$ è, da una simulazione con il metodo di Runge-Kutta:

| $\Omega$ | 20 | 40 | 80 | 160 |
| --- | --- | --- | --- | --- |
| $d$ | 0.1 | 0.05 | 0.025 | 0.0125 |
| $\max\lvert\phi - \psi\rvert$ | 0.124 | 0.064 | 0.033 | 0.016 |

Si dimezza quando $\Omega$ raddoppia, come afferma la parte 1. La @fig:kam-kapitza mostra la prima di queste simulazioni.
:::

La proposizione è un enunciato per un tempo fisso $T$. Non dice che la posizione verticale sia stabile per ogni tempo. Una dimostrazione di stabilità per ogni tempo richiede curve invarianti, come quelle del @thm:kam-twist.

::: check chk:kam-averaging
1. Fai la media di $x' = \varepsilon x^2\cos^2t$ e risolvi l'equazione mediata con $x(0) = 1$. Per quali $T$ puoi usare il @thm:kam-averaging?
2. Dove si usa che $f$ ha un periodo? Considera $x' = \varepsilon f(t)$ con una $f$ limitata che non ha valore medio.
3. Un'asta di lunghezza $\ell = 0.2$ m ha un punto di appoggio con $d\,\Omega = 3$ m/s. Di quanto può inclinarsi rispetto alla verticale e sentire ancora una forza mediata che la riporta lì? Prendi $g = 9.81$ m/s$^2$.
:::
