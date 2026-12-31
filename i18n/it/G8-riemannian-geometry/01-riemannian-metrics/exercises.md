---
title: Esercizi
source: content/G8-riemannian-geometry/01-riemannian-metrics/exercises.md
source_hash: "3793da76"
translator: agent
reviewed_by: ""
---

::: exercise exr:rmet-sphere-matrix {level=1}
Calcola la matrice $(g_{ij})$ della metrica rotonda di $S^2$ nelle coordinate sferiche $(\theta, \varphi) \mapsto (\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta)$. Passa alle coordinate stereografiche $u + iv = \cot\frac{\theta}{2} \, e^{i\varphi}$ con l'@eq:rmet-change.
:::

::: exercise exr:rmet-three-circles {level=1}
Calcola la lunghezza della circonferenza dei punti alla distanza $1$ da un punto in $S^2$, in $\mathbb{R}^2$ e in $\mathbb{H}^2$.
:::

::: exercise exr:rmet-saddle {level=1}
Il grafico di $z = xy$ in $\mathbb{R}^3$ induce una metrica su $\mathbb{R}^2$ con $(x, y) \mapsto (x, y, xy)$. Trova $(g_{ij})$ e la densità $\sqrt{\det(g_{ij})}$.
:::

::: exercise exr:rmet-double-sine {level=1}
La metrica $dr^2 + \sin^2(2r) \, d\theta^2$, $0 < r < \frac{\pi}{2}$, è liscia in $r = 0$? A quale cono assomiglia vicino a $r = 0$?
:::

::: exercise exr:rmet-inversion {level=2}
Sia $\iota(x) = \frac{x}{|x|^2}$ su $\mathbb{R}^n \setminus \{0\}$ e sia $\bar{g}$ la metrica piatta. Dimostra che $\iota^*\bar{g} = |x|^{-4} \bar{g}$. Trova una funzione $u$ su $\mathbb{R}^n \setminus \{ 0 \}$ per cui $\iota$ è un'isometria di $e^{2u}\bar{g}$.
:::

::: exercise exr:rmet-ball-volume {level=2}
Dimostra che una palla di raggio $r$ in $\mathbb{H}^3$ ha volume $\pi(\sinh 2r - 2r)$. Confrontalo con quello della palla in $\mathbb{R}^3$ per $r$ piccolo e per $r = 2$.
:::

::: exercise exr:rmet-lens-volume {level=2}
Dimostra che lo spazio lenticolare $L(p, q)$, con la metrica della @sec:rmet-quotients, ha volume $\frac{2\pi^2}{p}$. Concludi che $L(p, q)$ e $L(p', q')$ non sono isometrici se $p \ne p'$.
:::

::: exercise exr:rmet-product-composition {level=2}
1. Siano $\pi_i \colon M_i \to N_i$, $i = 1, 2$, submersioni riemanniane. Dimostra che $\pi_1 \times \pi_2$ è una submersione riemanniana per le metriche prodotto.
2. Siano $\pi \colon M \to N$ e $\rho \colon N \to P$ submersioni riemanniane. Dimostra che $\rho \circ \pi$ è una submersione riemanniana.
:::

::: exercise exr:rmet-hopf-volume {level=2}
Su $S^3$ usa le coordinate $(z_1, z_2) = (\cos\chi \, e^{i\alpha}, \sin\chi \, e^{i\beta})$ con $0 < \chi < \frac{\pi}{2}$ e $0 < \alpha, \beta < 2\pi$. Trova la metrica e il volume di $S^3$. Poi calcola l'area di $\mathbb{C}P^1$ nelle coordinate $\chi$ e $\alpha - \beta$, e verifica la @prop:rmet-submersion-volume per l'applicazione di Hopf.
:::

::: exercise exr:rmet-torus-isometries {level=3}
Sia $\Lambda \subset \mathbb{R}^2$ un reticolo con base ridotta $a, b$ (@eq:rmet-reduced) tale che $0 < 2\langle a, b \rangle < |a|^2 < |b|^2$. Dimostra che ogni isometria di $\mathbb{R}^2/\Lambda$ viene da un'applicazione $x \mapsto \pm x + c$. Che cosa cambia per un reticolo rettangolare, con $\langle a, b \rangle = 0$, e per uno rombico, con $2\langle a, b \rangle = |a|^2$ oppure $|a| = |b|$?
:::

::: exercise exr:rmet-sl2 {level=3}
Dimostra che $SL(2, \mathbb{R})$ non ha una metrica riemanniana biinvariante.
:::

::: exercise exr:rmet-so3-invariant {level=3}
Sia $g$ una metrica riemanniana su $S^2$ tale che ogni rotazione di $SO(3)$ sia un'isometria. Dimostra che $g$ è un multiplo costante della metrica rotonda.
:::

::: exercise exr:rmet-berger {level=3}
Siano $X_1 = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$, $X_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $X_3 = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$, una base dello spazio tangente di $SU(2)$ nell'elemento neutro.

1. Dimostra che ogni metrica invariante a sinistra su $SU(2)$ è isometrica a una metrica invariante a sinistra per cui $X_1, X_2, X_3$ sono ortogonali.
2. Le metriche di Berger sono quelle per cui $X_1, X_2, X_3$ sono ortogonali con $|X_1| = \epsilon$ e $|X_2| = |X_3| = 1$. Dimostra che le traslazioni a destra per le matrici diagonali di $SU(2)$ sono isometrie, e che $\frac12 H$ è una submersione riemanniana su $S^2(\frac12)$ per ogni $\epsilon$. Trova la lunghezza delle fibre.
:::

::: exercise exr:rmet-cpn-isotropic {level=3}
Dimostra che ogni matrice di $U(n + 1)$ induce un'isometria di $\mathbb{C}P^n$, e che queste isometrie sono transitive sui versori tangenti. Quindi $\mathbb{C}P^n$ è omogenea e isotropa.
:::

::: exercise exr:rmet-isothermal {level=4 source=gauss1825}
Sia $g = E \, dx^2 + 2F \, dx \, dy + G \, dy^2$ una metrica a coefficienti analitici reali vicino a $0 \in \mathbb{R}^2$, e sia $W = \sqrt{EG - F^2}$. Dimostra che esistono coordinate $(u, v)$ vicino a $0$ in cui $g = \lambda(du^2 + dv^2)$ con una funzione positiva $\lambda$. Puoi usare il fatto che un'equazione differenziale $\frac{dx}{dy} = \varphi(x, y)$ con $\varphi$ analitica complessa ha soluzioni vicino a $0$ che dipendono in modo analitico da $y$ e dal valore iniziale.
:::

::: exercise exr:rmet-revolution {level=4 source=engman2004}
Sia $g = dr^2 + f(r)^2 d\theta^2$, $0 < r < L$, una metrica che si chiude in una metrica liscia su $S^2$, come nella @sec:rmet-warped. Per una funzione liscia $z$ su $(0, L)$ sia $F(r, \theta) = (f(r)\cos\theta, f(r)\sin\theta, z(r))$.

1. Dimostra che $F$ induce la metrica $g$ esattamente quando $z'^2 = 1 - f'^2$. Quindi $|f'| \le 1$ è una condizione necessaria per una superficie così.
2. Supponi che $K > 0$ in tutti e due i poli. Dimostra che esiste un'$F$ con $z' > 0$ che induce $g$ e la cui immagine, insieme ai due poli, è una superficie compatta liscia, esattamente quando $|f'| < 1$ su $(0, L)$.
3. Dimostra che $\int_{r < s} K \, dV_g = 2\pi(1 - f'(s))$. Dai un esempio di metrica $g$ per cui non esiste un'$F$.
:::

::: exercise exr:rmet-grid-error {level=2 compute=true}
Calcola la distanza da $(-1, 1)$ a $(1, 1)$ nel semipiano con l'@alg:rmet-length-grid con $m = 5$ e le griglie della @sec:rmet-computing. Confronta con $\operatorname{arcosh} 3$. Poi prendi $m = 10$ con $200$ passi. Di quale fattore si riduce l'errore?
:::

::: exercise exr:rmet-lean-speed {level=2 lean=true}
La curva $c(t) = \big( \frac{2t}{1 + t^2}, \frac{1 - t^2}{1 + t^2} \big)$ percorre la circonferenza unitaria. Dimostra a mano che la sua velocità è $\frac{2}{1 + t^2}$. Poi verifica in Lean le due derivate e la somma dei loro quadrati.
:::

## Approfondimento

- Un animale vive su un toro piatto e può misurare lunghezze e angoli entro un metro. Può scoprire che il suo mondo non è un piano? Quanto deve camminare?
- Quali delle metriche di questo capitolo puoi vedere come superfici nella stanza in cui sei? Quali devi invece immaginare?
