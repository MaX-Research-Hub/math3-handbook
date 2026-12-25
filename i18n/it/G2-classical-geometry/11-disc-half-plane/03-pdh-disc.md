---
title: Il disco di Poincaré
source: content/G2-classical-geometry/11-disc-half-plane/03-pdh-disc.md
source_hash: "d08de66c"
translator: agent
reviewed_by: ""
---

La proiezione stereografica porta la sfera nel piano e conserva gli angoli (@thm:sph-stereographic-conformal). La stessa idea, con l'iperboloide al posto della sfera, dà una carta piana di $\mathbf{H}^2$ con angoli veri.

::: definition def:pdh-disc (Disco di Poincaré)
Sia $\mathbb{D} = \{ z \in \mathbb{C} : |z| < 1 \}$. L'applicazione $\sigma \colon \mathbf{H}^2 \to \mathbb{D}$ è
$$\sigma(x) = \frac{x_1 + i x_2}{1 + x_3}.$$
Il **disco di Poincaré** è $\mathbb{D}$ con la distanza $d(\sigma x, \sigma y) = d(x, y)$ della @def:hyb-distance, e con le immagini delle rette iperboliche come sue rette.
:::

::: lean def:pdh-disc
:::

Il punto $\sigma(x)$ è dove il segmento da $(0, 0, -1)$ a $x$ incontra il piano $x_3 = 0$, come nella @fig:pdh-projection. Poiché $x_3 \ge 1$ e $x_1^2 + x_2^2 = x_3^2 - 1$, si ha $|\sigma(x)|^2 = (x_3 - 1)/(x_3 + 1) < 1$. L'applicazione è una biiezione su $\mathbb{D}$, con inversa
$$\sigma^{-1}(z) = \frac{1}{1 - |z|^2} \big( 2 \operatorname{Re} z, \ 2 \operatorname{Im} z, \ 1 + |z|^2 \big).$$
Per verificarlo, osserva che per il vettore a destra $\langle x, x \rangle = (4|z|^2 - (1 + |z|^2)^2)/(1 - |z|^2)^2 = -1$ e $x_3 > 0$, e che $1 + x_3 = 2/(1 - |z|^2)$.

::: figure fig:pdh-projection {fig=g2-pdh-projection width=0.62}
La sezione $x_2 = 0$ dell'iperboloide. Il segmento da $(0, 0, -1)$ a un punto $x$ di $\mathbf{H}^2$ incontra il piano $x_3 = 0$ in $\sigma(x)$, dentro il disco unitario. I punti lontani sull'iperboloide si avvicinano alla circonferenza unitaria, e gli asintoti vanno nei suoi due punti $\pm 1$.
:::

L'origine $e_3$ va in $0$, e il punto $p(t) = (\sinh t, 0, \cosh t)$ va in $\sinh t / (1 + \cosh t) = \tanh(t/2)$. Quindi
$$d(0, r) = 2 \operatorname{artanh} r = \ln \frac{1 + r}{1 - r} \qquad (0 \le r < 1),$$
e la circonferenza unitaria è infinitamente lontana da $0$. Quando $x$ tende all'infinito lungo la semiretta di un vettore di tipo luce $\ell$, il punto $\sigma(x)$ tende a $(\ell_1 + i \ell_2)/\ell_3$. Quindi i punti ideali della @def:hyb-ideal-point diventano i punti della circonferenza unitaria, come aveva mostrato l'applicazione $\kappa$ del Capitolo 10.

## Distanza e rette

::: proposition prop:pdh-distance-disc (Distanza nel disco) {lean="none: this library has not stated it yet"}
Per $z$ e $w$ in $\mathbb{D}$,
$$\cosh d(z, w) = 1 + \frac{2 |z - w|^2}{(1 - |z|^2)(1 - |w|^2)}.$$
:::

::: proof
Con $x = \sigma^{-1} z$ e $y = \sigma^{-1} w$,
$$-\langle x, y \rangle = \frac{(1 + |z|^2)(1 + |w|^2) - 4 \operatorname{Re}(z \overline{w})}{(1 - |z|^2)(1 - |w|^2)}.$$
Il numeratore meno $(1 - |z|^2)(1 - |w|^2)$ è $2|z|^2 + 2|w|^2 - 4 \operatorname{Re}(z \overline{w}) = 2 |z - w|^2$.
:::

Poiché $\cosh d - 1 = 2 \sinh^2(d/2)$, la formula è anche $\sinh(d/2) = |z - w| / \sqrt{(1 - |z|^2)(1 - |w|^2)}$.

Sia $n$ un versore di tipo spazio, così che $L_n = \mathbf{H}^2 \cap n^{\perp}$ è una retta (@prop:hyb-line-normal). Per $x = \sigma^{-1}(z)$,
$$(1 - |z|^2) \langle x, n \rangle = 2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z - n_3 (1 + |z|^2).$$
Con $B = n_1 + i n_2$ si ha $2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z = \overline{B} z + B \overline{z}$. Quindi $\sigma(L_n)$ è la parte in $\mathbb{D}$ della circonferenza generalizzata con terna
$$C_n = (-n_3, \ n_1 + i n_2, \ -n_3), \qquad |B|^2 - AC = n_1^2 + n_2^2 - n_3^2 = 1.$$
Qui $A = C$, quindi $C_n$ è ortogonale alla circonferenza unitaria per il @lem:pdh-power-of-point. Viceversa, una circonferenza generalizzata ortogonale alla circonferenza unitaria ha terna $(A, B, A)$, che si può scalare in modo che $|B|^2 - A^2 = 1$, e allora la dà $n = (\operatorname{Re} B, \operatorname{Im} B, -A)$. Quindi le rette di $\mathbb{D}$ sono i diametri, per $n_3 = 0$, e gli archi di circonferenza che incontrano la circonferenza unitaria ad angoli retti, come nella @fig:pdh-disc-lines.

::: figure fig:pdh-disc-lines {fig=g2-pdh-disc-lines width=0.5}
Rette di $\mathbb{D}$. Per il punto $P$ passano due parallele limite alla retta $\ell$ (in evidenza), che hanno un estremo in comune con lei, e molte altre rette che non incontrano $\ell$.
:::

## Riflessioni e isometrie

::: theorem thm:pdh-disc-isometric (Le riflessioni sono inversioni) {lean="none: the proof is long and is left to a later pass"}
L'inversione $\iota$ rispetto alla circonferenza generalizzata $C_n$ manda $\mathbb{D}$ in sé stesso e conserva la distanza della @prop:pdh-distance-disc. Corrisponde alla riflessione iperbolica rispetto a $L_n$: $\sigma(r_n(x)) = \iota(\sigma(x))$ per ogni $x$ in $\mathbf{H}^2$.
:::

::: proof
Se $C_n$ è una retta per $0$, allora $\iota$ è una riflessione euclidea, che conserva $|z|$ e $|z - w|$. Altrimenti $C_n$ è la circonferenza di centro $a$ e raggio $\rho$, e $|a|^2 = 1 + \rho^2$ poiché è ortogonale alla circonferenza unitaria. Per la @prop:pdh-inversion-complex, $\iota(z) = a + \rho^2 u / |u|^2$ con $u = z - a$. Sviluppiamo $|z|^2 = |a|^2 + 2 \operatorname{Re}(\overline{a} u) + |u|^2$ e $|\iota z|^2$ nello stesso modo, e usiamo $1 - |a|^2 = -\rho^2$. Si ottiene
$$1 - |\iota z|^2 = \frac{\rho^2 (1 - |z|^2)}{|z - a|^2}, \qquad |\iota z - \iota w| = \frac{\rho^2 |z - w|}{|z - a| \, |w - a|}.$$
La seconda identità vale poiché $\iota z - \iota w = \rho^2 (\overline{w} - \overline{z}) / ((\overline{z} - \overline{a})(\overline{w} - \overline{a}))$. La prima mostra che $\iota$ manda $\mathbb{D}$ in sé stesso. Mettiamole entrambe nella @prop:pdh-distance-disc: i fattori $\rho^2$, $|z - a|$ e $|w - a|$ si semplificano, quindi $\iota$ conserva la distanza.

Quindi $f = \sigma^{-1} \iota \sigma$ è un'isometria iperbolica, e per il @thm:hyb-isometries è una matrice $A$ in $\mathrm{O}^+(2,1)$. Fissa ogni punto di $L_n$, poiché $\iota$ fissa ogni punto di $C_n$. La retta $L_n$ genera il piano $n^{\perp}$, quindi $A$ fissa $n^{\perp}$ punto per punto e manda $n$ in un versore ortogonale a $n^{\perp}$, che è $n$ o $-n$. Nel primo caso $A = I$, ma $\iota$ non è l'identità su $\mathbb{D}$. Quindi $A n = -n$, e $A = r_n$.
:::

Per il @thm:hyb-three-reflections ogni isometria di $\mathbb{D}$ è un prodotto di al massimo tre inversioni rispetto a circonferenze ortogonali alla circonferenza unitaria, e quindi è un'applicazione di Möbius o anti-Möbius (@thm:pdh-inversive-mobius). Queste applicazioni conservano gli angoli euclidei, e danno anche gli angoli iperbolici della @def:hyb-angle. In $e_3$ il segmento con direzione $u$ è $\cosh t \, e_3 + \sinh t \, u$, e $\sigma$ lo manda nella semiretta $\tanh(t/2) (u_1 + i u_2)$. Quindi in $0$ l'angolo iperbolico tra due segmenti è il loro angolo euclideo. Un'isometria porta ogni punto in $0$ (@lem:hyb-transitive) e conserva entrambi i tipi di angolo, quindi l'angolo iperbolico coincide con l'angolo euclideo in ogni punto di $\mathbb{D}$.

::: theorem thm:pdh-disc-isometries (Le isometrie del disco) {lean="none: the proof is long and is left to a later pass"}
Le isometrie di $\mathbb{D}$ sono le applicazioni
$$z \mapsto e^{i\theta} \frac{z - a}{1 - \overline{a} z} \qquad \text{e} \qquad z \mapsto e^{i\theta} \frac{\overline{z} - a}{1 - \overline{a} \, \overline{z}},$$
con $\theta$ reale e $|a| < 1$. Quelle del primo tipo conservano l'orientamento.
:::

::: proof
Sia $\varphi_a(z) = (z - a)/(1 - \overline{a} z)$. Un breve calcolo dà
$$|1 - \overline{a} z|^2 - |z - a|^2 = (1 - |a|^2)(1 - |z|^2), \qquad \varphi_a(z) - \varphi_a(w) = \frac{(1 - |a|^2)(z - w)}{(1 - \overline{a} z)(1 - \overline{a} w)}.$$
La prima identità dà $1 - |\varphi_a(z)|^2 = (1 - |a|^2)(1 - |z|^2)/|1 - \overline{a} z|^2$, quindi $\varphi_a$ manda $\mathbb{D}$ in sé. Con la seconda, i fattori si semplificano nella @prop:pdh-distance-disc come nella dimostrazione del @thm:pdh-disc-isometric, quindi $\varphi_a$ è un'isometria. Le rotazioni $z \mapsto e^{i\theta} z$ e la riflessione $z \mapsto \overline{z}$ non cambiano $|z|$ e $|z - w|$, così tutte le applicazioni dell'elenco sono isometrie.

Viceversa, siano $f$ un'isometria e $b = f(0)$. Allora $g = \varphi_b \circ f$ fissa $0$. Attraverso $\sigma$ è una matrice che fissa $e_3$, quindi $g = \operatorname{diag}(Q, 1)$ con $Q$ in $\mathrm{O}(2)$ (@lem:hyb-transitive). Poiché $\sigma$ commuta con $\operatorname{diag}(Q, 1)$, $g$ è $z \mapsto e^{i\theta} z$ oppure $z \mapsto e^{i\theta} \overline{z}$. Ora $\varphi_b^{-1} = \varphi_{-b}$, e con $a = -e^{-i\theta} b$,
$$\varphi_{-b}(e^{i\theta} z) = \frac{e^{i\theta} z + b}{1 + \overline{b} e^{i\theta} z} = e^{i\theta} \frac{z - a}{1 - \overline{a} z}.$$
Il caso $g(z) = e^{i\theta} \overline{z}$ dà la seconda forma. Le applicazioni del primo tipo sono applicazioni di Möbius, e quelle del secondo tipo sono applicazioni anti-Möbius.
:::

::: example ex:pdh-disc-distance (Una distanza nel disco)
Per $z = 1/2$ e $w = i/2$, $|z - w|^2 = 1/2$ e $1 - |z|^2 = 1 - |w|^2 = 3/4$. Quindi $\cosh d = 1 + 1/(9/16) = 25/9$, e $d \approx 1.681$. Possiamo verificarlo con il Capitolo 10. Ciascuno dei due punti è alla distanza $\ln 3$ da $0$, e l'angolo in $0$ è $\pi/2$, poiché l'angolo iperbolico in $0$ è l'angolo euclideo. Quindi il teorema di Pitagora iperbolico (@thm:hyb-pythagoras) dà ancora $\cosh d = \cosh^2(\ln 3) = (5/3)^2 = 25/9$.
:::

::: check chk:pdh-disc
1. Calcola la distanza in $\mathbb{D}$ da $0$ a $0.9$ e da $0$ a $0.99$.
2. Trova la terna della retta di $\mathbb{D}$ con normale $n = (\sqrt{2}, 0, 1)$, e il suo centro e raggio.
3. Trova l'isometria di $\mathbb{D}$ che conserva l'orientamento, manda $1/2$ in $0$ e fissa il punto $1$ della circonferenza unitaria.
:::
