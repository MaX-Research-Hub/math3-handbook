---
title: Esercizi
source: content/N5-complex-analysis/03-cauchy-theorem/exercises.md
source_hash: "5293bf19"
translator: agent
reviewed_by: ""
---

::: exercise exr:cint-compute-integrals {level=1}
1. Calcola $\int_{[0, 2 + i]} (z^2 + 1) \, dz$ e $\int_{[1, i]} \bar z \, dz$.
2. Calcola $\oint_{C(0, 2)} (z^3 - 4z + 1) \, dz$ e $\oint_{C(i, 1)} \frac{dz}{z - i}$.
3. Calcola $\oint_\gamma \frac{dz}{z}$, dove $\gamma$ è il bordo del quadrato con vertici $\pm 1 \pm i$, percorso in senso antiorario. Calcola l'integrale lungo il lato destro $[1 - i, 1 + i]$ con $\int_{-1}^{1} \frac{i \, dy}{1 + iy}$, e usa la simmetria del quadrato per gli altri tre lati.
:::

::: exercise exr:cint-length-estimates {level=1}
1. Dimostra che $\big| \oint_{C(0, 2)} \frac{e^z}{z^2 + 1} \, dz \big| \le \frac{4\pi e^2}{3}$.
2. Dimostra che $\big| \int_{[i, 2 + i]} \frac{dz}{z^4} \big| \le 2$.
3. Sia $S_R$ la semicirconferenza superiore di $C(0, R)$, da $R$ a $-R$. Dimostra che $\int_{S_R} \frac{dz}{z^2 + 4} \to 0$ per $R \to \infty$ e trova con quale rapidità.
:::

::: exercise exr:cint-indices-picture {level=1}
1. Disegna la curva $\gamma(t) = e^{it} + \frac12 e^{-it}$, $0 \le t \le 2\pi$, e trova $n(\gamma, 0)$ e $n(\gamma, 2)$.
2. Disegna la lumaca di Pascal $\gamma(t) = (1 + 2\cos t) e^{it}$, $0 \le t \le 2\pi$. Leggi dall'immagine gli indici rispetto a $0.5$, $2$ e $-1$ con la regola della semiretta della @sec:cint-index.
3. Sia $\gamma$ il ciclo che percorre due volte $C(0, 1)$ e una volta $-C(2, \frac12)$. Trova l'indice rispetto a ciascun punto di $\mathbb{C} \setminus \gamma^*$.
:::

::: exercise exr:cint-reverse-join {level=1}
Sia $\gamma_1 = [0, 1]$, $\gamma_2 = [1, 1 + i]$ e $\gamma_3 = [1 + i, 0]$.

1. Calcola $\int f$ lungo $\gamma_1 + \gamma_2$ e lungo $-\gamma_3$ per $f(z) = z$ e per $f(z) = \bar z$.
2. Spiega perché i due risultati coincidono per $z$ e differiscono per $\bar z$.
3. Trova la lunghezza della curva composta $\gamma_1 + \gamma_2 + \gamma_3$.
:::

::: exercise exr:cint-conjugate-area {level=2}
1. Dimostra che $\oint_{C(c, r)} \bar z \, dz = 2\pi i r^2$.
2. Sia $\gamma$ il bordo di una regione $D$ su cui vale il teorema di Green (@thm:green-general), percorso in senso antiorario. Dimostra che $\oint_\gamma \bar z \, dz = 2i \operatorname{Area}(D)$, con la @prop:cint-green.
3. Verifica il punto 2 sul triangolo con vertici $0$, $1$ e $i$, dove la @sec:cint-goursat ha trovato il valore $i$.
:::

::: exercise exr:cint-primitive-gauss {level=2}
1. Trova una primitiva di $z e^{z^2}$ su $\mathbb{C}$, e calcola il suo integrale lungo la semicirconferenza superiore di $C(0, 1)$ da $1$ a $-1$.
2. Calcola $\int_\gamma z e^{z^2} \, dz$ per la curva $\gamma(t) = t + i t^2 (1 - t)$, $0 \le t \le 1$.
3. Dimostra che $e^{z^2}$ ammette una primitiva su $\mathbb{C}$, e che nessuna primitiva ha la forma $p(z) e^{z^2}$ con $p$ polinomio.
:::

::: exercise exr:cint-two-paths {level=2}
1. Calcola $\int \frac{dz}{z}$ da $-i$ a $i$ lungo la semicirconferenza destra di $C(0, 1)$ con il logaritmo principale, e lungo la semicirconferenza sinistra con una parametrizzazione.
2. Sul piano tagliato lungo il semiasse reale positivo, trova un ramo $L$ del logaritmo tale che $L(-1) = \pi i$. Usa $L$ per ricalcolare l'integrale lungo la semicirconferenza sinistra.
3. Sia $\gamma(t) = e^{it}$ su $[-\frac{\pi}{2}, \frac{5\pi}{2}]$, che va da $-i$ a $i$ girando una volta e mezzo attorno a $0$. Calcola $\int_\gamma \frac{dz}{z}$, e trova tutti i valori di $\int \frac{dz}{z}$ lungo curve lisce a tratti da $-i$ a $i$ in $\mathbb{C} \setminus \{0\}$.
:::

::: exercise exr:cint-index-components {level=2}
1. Sia $\gamma$ una curva chiusa liscia a tratti e $a \notin \gamma^*$. Dimostra che
$$ \frac{n(\gamma, a + h) - n(\gamma, a)}{h} = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a - h)(z - a)} , $$
e che questo rapporto tende a $\frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a)^2}$ per $h \to 0$.
2. Dimostra che questo limite è $0$, così che $a \mapsto n(\gamma, a)$ ha derivata complessa $0$ su $\mathbb{C} \setminus \gamma^*$.
3. Concludi che l'indice è costante su ogni componente di $\mathbb{C} \setminus \gamma^*$ e verificalo sulla lumaca di Pascal dell'@exr:cint-indices-picture con il programma dell'@alg:cint-index.
:::

::: exercise exr:cint-exp-series {level=2}
1. Calcola $\oint_{C(0, 1)} \frac{e^z}{z} \, dz$ dalla serie di potenze di $e^z$ e dalla @prop:cint-uniform-limit.
2. Scrivi l'integrale con $z = e^{it}$, e deduci $\int_0^{2\pi} e^{\cos t} \cos(\sin t) \, dt = 2\pi$ e $\int_0^{2\pi} e^{\cos t} \sin(\sin t) \, dt = 0$.
3. Trova $\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt$ nello stesso modo, a partire da $\oint_{C(0, 1)} \frac{e^z}{z^2} \, dz$.
:::

::: exercise exr:cint-trapezoid-compute {level=2 compute=true}
Usa il programma dell'@alg:cint-trapezoid.

1. Calcola $T_N$ per $\oint_{C(0, 1)} \frac{dz}{z - 2}$ con $N = 5, 10, 20, 40$ e confronta con l'errore esatto $-2\pi i/(2^N - 1)$.
2. Calcola $\frac{1}{2\pi i} T_N$ per $\oint_{C(0, 1)} \frac{e^z}{z^{k+1}} \, dz$ con $N = 32$ e $k = 0, \dots, 10$ e confronta con $1/k!$ come nell'@ex:cint-coefficients.
3. Ripeti il punto 1 con $\frac{1}{z - 1.1}$ e spiega dall'@eq:cint-trapezoid-error perché l'errore decresce più lentamente.
:::

::: exercise exr:cint-lean {level=2 lean=true}
Mathlib scrive l'integrale su $C(c, R)$ come `∮ z in C(c, R), f z`.

1. Usa `circleIntegral.integral_sub_center_inv` per dimostrare che $\oint_{C(c, 1)} \frac{dz}{z - c} = 2\pi i$ per ogni $c \in \mathbb{C}$.
2. Usa `circleIntegral.integral_sub_zpow_of_ne` per dimostrare che $\oint_{C(c, R)} (z - c)^2 \, dz = 0$, con esponente intero.
3. Perché il secondo lemma non richiede alcuna condizione su $R$?
:::

::: lean exr:cint-lean
:::

::: exercise exr:cint-goursat-rectangle {level=3}
Sia $f$ olomorfa su un insieme aperto $U$, e sia $Q \subseteq U$ un rettangolo chiuso con lati paralleli agli assi.

1. Dividi $Q$ in quattro rettangoli con le rette per il suo centro. Dimostra che l'integrale lungo $\partial Q$ è la somma dei quattro integrali lungo i bordi delle parti.
2. Dimostra che $\oint_{\partial Q} f(z) \, dz = 0$, seguendo la dimostrazione del @thm:cint-goursat. Quali due numeri prendono il posto del diametro e del perimetro di un triangolo?
3. Deduci il risultato per i triangoli da quello per i rettangoli, con la primitiva dell'@exr:cint-primitive-rectangles.
:::

::: exercise exr:cint-primitive-rectangles {level=3}
Sia $f$ continua su un disco $D = D(c, R)$, con $\oint_{\partial Q} f = 0$ per ogni rettangolo $Q \subseteq D$ con lati paralleli agli assi.

1. Per $z \in D$, sia $\sigma_z$ il cammino da $c$ che va prima in orizzontale fino a $\operatorname{Re} z + i \operatorname{Im} c$ e poi in verticale fino a $z$. Dimostra che $\sigma_z$ è contenuto in $D$, e definisci $F(z) = \int_{\sigma_z} f$.
2. Dimostra che $F(z + h) - F(z) = \int_{[z, z + h]} f$ per $h$ reale e per $h$ immaginario puro sufficientemente piccoli.
3. Deduci che $\partial F/\partial x = f$ e $\partial F/\partial y = i f$, e che $F$ è olomorfa con $F' = f$, dalle equazioni di Cauchy-Riemann (@thm:hol-cr-sufficient).
:::

::: exercise exr:cint-close-curves {level=3}
Sia $f$ olomorfa su un insieme aperto $U$, e siano $\gamma_0, \gamma_1 \colon [0, 1] \to U$ curve chiuse lisce a tratti. Sia $\delta > 0$ tale che $D(\gamma_0(s), \delta) \subseteq U$ per ogni $s$, e supponi che $|\gamma_0(s) - \gamma_1(s)| < \delta$ per ogni $s$.

1. Sia $\eta = \delta - \max_s |\gamma_0(s) - \gamma_1(s)|$. Scegli $n$ tale che entrambe le curve si muovano di meno di $\eta / 2$ su ogni intervallo $[\frac{j}{n}, \frac{j + 1}{n}]$. Dimostra che i tratti di entrambe le curve su questo intervallo sono contenuti nel disco $D(\gamma_0(\frac{j}{n}), \delta)$.
2. Usa le primitive di $f$ su questi dischi per dimostrare che $\oint_{\gamma_0} f = \oint_{\gamma_1} f$.
3. Sia $a \notin \gamma_0^*$, e sia $\delta$ la distanza da $a$ a $\gamma_0^*$. Deduci che $n(\gamma_0, a) = n(\gamma_1, a)$ se $|\gamma_0(s) - \gamma_1(s)| < \delta$ per ogni $s$. Applicalo a un poligono passante per $N$ punti di una curva chiusa regolare.
:::

::: exercise exr:cint-square-root {level=3}
Sia $U$ una regione semplicemente connessa e $f$ olomorfa su $U$ senza zeri.

1. Dimostra che esiste una funzione olomorfa $h$ su $U$ con $h^2 = f$, dal @cor:cint-log-simply-connected. Dimostra che ce ne sono esattamente due.
2. La regione $\mathbb{C} \setminus [-1, 1]$ non è semplicemente connessa. Dimostra che $z^2 - 1$ ammette comunque una radice quadrata olomorfa su questa regione, precisamente $z \sqrt{1 - 1/z^2}$ con la radice quadrata principale. Dimostra prima che $1 - 1/z^2$ non assume alcun valore in $(-\infty, 0]$ per $z \notin [-1, 1]$.
3. Dimostra che $z$ non ha radice quadrata olomorfa su $\mathbb{C} \setminus \{0\}$. Se $h^2 = z$, confronta $\oint_{C(0, 1)} \frac{h'(z)}{h(z)} \, dz$, che è $2\pi i$ volte l'indice della curva $h \circ C(0, 1)$ attorno a $0$, con $\frac12 \oint_{C(0, 1)} \frac{dz}{z}$.
:::

::: exercise exr:cint-fresnel {level=3}
Integra $e^{-z^2}$ lungo il bordo del settore $\{ re^{i\theta} : 0 \le r \le R, \ 0 \le \theta \le \frac{\pi}{4} \}$.

1. Mostra che l'integrale lungo l'arco tende a $0$ per $R \to \infty$, usando $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$ su $[0, \frac{\pi}{4}]$ e una stima più fine della stima con la lunghezza.
2. Deduci che $\int_0^\infty e^{-i t^2} \, dt = \frac{\sqrt{\pi}}{2} e^{-i\pi/4}$.
3. Concludi che $\int_0^\infty \cos(t^2) \, dt = \int_0^\infty \sin(t^2) \, dt = \frac12 \sqrt{\frac{\pi}{2}}$, gli integrali di Fresnel.
:::

::: exercise exr:cint-dixon {level=4 source=dixon1971}
Questo esercizio segue la dimostrazione di Dixon del @thm:cint-general. Sia $f$ olomorfa su $U$ e $\Gamma$ un ciclo in $U$ con $n(\Gamma, a) = 0$ per $a \notin U$. Usa i risultati del Capitolo 4 sui dischi.

1. Sia $g(z, w) = \frac{f(z) - f(w)}{z - w}$ per $z \ne w$ e $g(w, w) = f'(w)$. Dimostra che $g$ è continua su $U \times U$.
2. Sia $V = \{ w \notin \Gamma^* : n(\Gamma, w) = 0 \}$. Definisci $h(w) = \oint_\Gamma g(z, w) \, dz$ per $w \in U$ e $h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz$ per $w \in V$. Dimostra che le due formule coincidono su $U \cap V$ e che $U \cup V = \mathbb{C}$.
3. Dimostra che $h$ è intera e tende a $0$ all'infinito, così che $h = 0$ per il teorema di Liouville. Deduci la formula integrale $n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$, e poi l'@eq:cint-general applicandola a $(z - w) f(z)$.
:::

::: exercise exr:cint-pringsheim {level=4 source=goursat1900}
L'articolo di Goursat del 1900 usava quadrati, e Pringsheim [@pringsheim1901] diede la dimostrazione con i triangoli.

1. Lemma di Goursat: dimostra che per ogni $\varepsilon > 0$ un quadrato $Q \subseteq U$ può essere diviso in un numero finito di quadratini $Q_j$, tali che ogni $Q_j$ ha un punto $z_j$ con $|f(z) - f(z_j) - f'(z_j)(z - z_j)| < \varepsilon |z - z_j|$ per ogni $z \in Q_j$. Ragiona per assurdo con quadrati incapsulati.
2. Deduci $\oint_{\partial Q} f = 0$ dal punto 1, con la stima $4\varepsilon \, \operatorname{diam}(Q_j) \, s_j$ su ogni quadratino di lato $s_j$.
3. Spiega perché la dimostrazione con i triangoli del @thm:cint-goursat evita il ragionamento con il ricoprimento del punto 1, e perché i triangoli si adattano meglio alle primitive del @cor:cint-primitive-star.
:::
