---
title: Esercizi
source: content/N5-complex-analysis/09-conformal/exercises.md
source_hash: "44b059c3"
translator: agent
reviewed_by: ""
---

::: exercise exr:conf-images {level=1}
1. Trova l'immagine della retta $\operatorname{Im} z = 1$ tramite $z \mapsto \frac{1}{z}$.
2. Trova l'immagine della circonferenza unitaria tramite $T(z) = \frac{z + 1}{z - 2}$, e quella del disco $\mathbb{D}$.
3. Trova l'immagine dell'asse immaginario tramite $T(z) = \frac{z - 1}{z + 1}$.
:::

::: exercise exr:conf-zero-one-inf {level=1}
Trova la trasformazione di Möbius che manda $0, 1, \infty$ in

1. $i, -1, -i$;
2. $\infty, 0, 1$;
3. $1, 2, 3$.

In ogni caso scrivi la matrice con determinante $1$.
:::

::: exercise exr:conf-fixed-types {level=1}
Trova i punti fissi e il tipo di ciascuna applicazione, e il moltiplicatore in un punto fisso.

1. $T(z) = \frac{z}{2z + 1}$.
2. $T(z) = \frac{3z - 1}{z + 1}$.
3. $T(z) = \frac{iz + 1}{z + i}$.
4. $T(z) = 2z + 3$.
:::

::: exercise exr:conf-concyclic {level=2}
Siano $z, z_1, z_2, z_3$ punti distinti di $\mathbb{C}$.

1. Dimostra che $\arg (z, z_1, z_2, z_3) = \arg \frac{z - z_1}{z - z_3} - \arg \frac{z_2 - z_1}{z_2 - z_3}$ modulo $2\pi$.
2. Usa il teorema dell'angolo alla circonferenza per dimostrare senza il @thm:conf-circles che il birapporto è reale quando i quattro punti stanno su una circonferenza.
3. Dimostra che il birapporto è reale quando i quattro punti stanno su una retta.
:::

::: exercise exr:conf-half-plane-disc {level=2}
1. Dimostra che le applicazioni conformi di $\mathbb{H}$ su $\mathbb{D}$ che mandano $i$ in $0$ sono le applicazioni $e^{i\theta} \frac{z - i}{z + i}$.
2. Trova l'applicazione conforme di $\mathbb{H}$ su $\mathbb{D}$ con $f(i) = 0$ e $f'(i) > 0$.
3. Trova un'applicazione conforme del semipiano destro su $\mathbb{D}$ che manda $1$ in $0$.
:::

::: exercise exr:conf-sector-power {level=2}
1. Trova l'immagine del settore $0 < \arg z < \frac{\pi}{4}$ tramite $z^3$, e quella dello stesso settore privato del disco $\overline{\mathbb{D}}$.
2. Trova un'applicazione conforme del settore $0 < \arg z < \frac{\pi}{4}$ su $\mathbb{D}$ che manda $e^{i\pi/8}$ in $0$.
3. Trova un'applicazione conforme di $\mathbb{C} \setminus [0, \infty)$ su $\mathbb{D}$.
:::

::: exercise exr:conf-distance-zero-r {level=2}
1. Dimostra che $\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r}$ per $0 \le r < 1$, e che questa è $d(0, r)$.
2. Dimostra che $d(0, z) = d(0, |z|)$, e calcola $d(0, \frac{i}{2})$ e $d(\frac12, \frac{i}{2})$.
3. Dimostra che $d(0, r) + d(r, s) = d(0, s)$ per $0 < r < s < 1$.
:::

::: exercise exr:conf-finite-order {level=2}
1. Sia $T$ ellittica con moltiplicatore $e^{i\alpha}$. Dimostra che $T^n$ è l'identità esattamente quando $n \alpha$ è un multiplo di $2\pi$.
2. Dimostra che $T(z) = \frac{1}{1 - z}$ soddisfa $T^3 = \operatorname{id}$, e trova i suoi punti fissi e la sua traccia.
3. Dimostra che una trasformazione di Möbius con matrice reale di determinante $1$ e traccia $\tau$ con $|\tau| < 2$ è coniugata a una rotazione tramite una trasformazione di Möbius.
:::

::: exercise exr:conf-sine-rectangle {level=2}
1. Dimostra che $\sin$ manda il segmento $\{ x + iy : -\frac{\pi}{2} \le x \le \frac{\pi}{2} \}$ con $y > 0$ fisso sulla metà superiore di un'ellisse con fuochi $\pm 1$.
2. Trova l'immagine tramite $\sin$ del rettangolo $\{ -\frac{\pi}{2} < x < \frac{\pi}{2}, \ 0 < y < 1 \}$.
3. Dimostra che $J(z) = z + \frac1z$ manda la corona circolare $\{ 1 < |z| < 2 \}$ sull'interno di un'ellisse privato del segmento $[-2, 2]$.
:::

::: exercise exr:conf-harmonic-measure {level=2}
Sia $u(z) = \frac{1}{\pi} \big( \arg (z - 1) - \arg (z + 1) \big)$ su $\mathbb{H}$, con gli argomenti in $(0, \pi)$.

1. Dimostra che $u$ è armonica, limitata, e ha limite $1$ su $(-1, 1)$ e $0$ su $|x| > 1$.
2. Dimostra che le curve di livello di $u$ sono archi di circonferenza passanti per $-1$ e $1$.
:::

::: exercise exr:conf-schwarz-general {level=3}
Dimostra le seguenti forme del @thm:conf-schwarz-lemma.

1. Se $f \colon \mathbb{D} \to \mathbb{D}$ è olomorfa e ha uno zero di ordine $m$ in $0$, allora $|f(z)| \le |z|^m$.
2. Se $f$ è olomorfa nel disco $|z| < R$, con $|f| \le M$ e $f(0) = 0$, allora $|f(z)| \le \frac{M |z|}{R}$ e $|f'(0)| \le \frac{M}{R}$.
3. Deduci il teorema di Liouville (@thm:cif-liouville) dal punto 2.
:::

::: exercise exr:conf-automorphisms-proof {level=3}
Svolgi una seconda dimostrazione del @thm:conf-disc-automorphisms.

1. Sia $g$ un automorfismo di $\mathbb{D}$ con $g(0) = 0$. Applica $|g'(0)| \le 1$ a $g$ e a $g^{-1}$, e dimostra che $|g'(0)| = 1$.
2. Concludi con il caso di uguaglianza per $f'(0)$ nel lemma di Schwarz, e completa la dimostrazione come nel testo.
3. Dimostra che gli automorfismi di $\mathbb{D}$ che fissano un punto $a$ sono le applicazioni $\varphi_{-a} \circ (e^{i\theta} \varphi_a)$.
:::

::: exercise exr:conf-schwarz-pick-proof {level=3}
1. Dimostra il @thm:conf-schwarz-pick in dettaglio, incluso il caso di uguaglianza.
2. Sia $f \colon \mathbb{H} \to \mathbb{H}$ olomorfa. Dimostra che $\frac{|f'(z)|}{\operatorname{Im} f(z)} \le \frac{1}{\operatorname{Im} z}$ usando la trasformazione di Cayley.
3. Sia $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa con $f(0) = \frac12$. Dimostra che $|f(z)| \le \frac{|z| + \frac12}{1 + \frac12 |z|}$.
:::

::: exercise exr:conf-symmetry-orthogonal {level=3}
Sia $C$ la circonferenza $|z - c| = R$, e sia $z \ne c$ un punto esterno a $C$.

1. Dimostra che una circonferenza con centro $m$ e raggio $\rho$ interseca $C$ ad angolo retto esattamente quando $|m - c|^2 = R^2 + \rho^2$.
2. Dimostra che ogni circonferenza passante per $z$ e per $z^* = c + \frac{R^2}{\overline{z - c}}$ interseca $C$ ad angolo retto, e che $z^*$ è l'unico punto diverso da $z$ con questa proprietà.
3. Dimostra di nuovo il @thm:conf-symmetry, dal punto 2 e dal fatto che le trasformazioni di Möbius conservano circonferenze e angoli.
:::

::: exercise exr:conf-lorentz {level=4 source=needham2023}
Identifica un punto $(t, x, y, w)$ dello spazio-tempo con la matrice ermitiana $X = \begin{pmatrix} t + w & x + iy \\ x - iy & t - w \end{pmatrix}$, in modo che $\det X = t^2 - x^2 - y^2 - w^2$.

1. Sia $A$ una matrice complessa $2 \times 2$ con $\det A = 1$. Dimostra che $X \mapsto A X A^*$ è un'applicazione lineare delle matrici ermitiane che conserva il determinante, una trasformazione di Lorentz.
2. Un raggio di luce dall'origine è una matrice $X = \binom{\xi}{\eta} \binom{\xi}{\eta}^*$ di determinante $0$. Dimostra che $A$ agisce su questi raggi come la trasformazione di Möbius $T_A$ agisce su $\frac{\xi}{\eta} \in \hat{\mathbb{C}}$, così che ogni trasformazione di Lorentz agisce sul cielo, la sfera delle direzioni, come una trasformazione di Möbius.
:::

::: exercise exr:conf-lemniscate {level=4 source=driscolltrefethen2002}
Sia $\varpi = 2 \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$, la costante della lemniscata.

1. Dimostra che $f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^4}}$ manda i segmenti $[0, 1]$ e $[0, i]$ rispettivamente su $[0, \frac{\varpi}{2}]$ e $[0, \frac{i\varpi}{2}]$, e che $f(iz) = i f(z)$.
2. La forma a disco della formula di Schwarz-Christoffel ha $f'(z) = A \prod (1 - \frac{z}{z_k})^{-\alpha_k}$ con prevertici $z_k$ sulla circonferenza unitaria. Usa questa formula per spiegare perché $f$ manda $\mathbb{D}$ su un quadrato con vertici $\pm \frac{\varpi}{2}$ e $\pm \frac{i\varpi}{2}$.
3. Scrivi entrambi gli integrali con $t = \sin u$, e dimostra che $K(\frac{1}{\sqrt2}) = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}} = \frac{\varpi}{\sqrt2}$, dove $K$ è l'@eq:conf-k. Calcola $\varpi = 2.6221$ con il programma dell'@alg:conf-schwarz-christoffel.
:::

::: exercise exr:conf-three-points-compute {level=2 compute=true}
Usa il programma dell'@alg:conf-three-points.

1. Trova la matrice dell'applicazione che manda $1, i, -1$ in $0, 1, \infty$, e verifica i suoi valori nei tre punti.
2. Calcola $(z, 1, i, -1)$ per $z = -i$, $z = 2$ e $z = \frac{1 + i}{2}$, e stabilisci quali di questi punti stanno sulla circonferenza unitaria.
3. Prendi una trasformazione di Möbius casuale $T$ e quattro punti casuali, e verifica numericamente il @thm:conf-cross-ratio. Quanto è grande l'errore di arrotondamento?
:::

::: exercise exr:conf-lean {level=2 lean=true}
Mathlib enuncia il lemma di Schwarz come `Complex.norm_le_norm_of_mapsTo_ball`: se `f` è derivabile in senso complesso su `ball 0 R`, lo manda in `closedBall 0 R`, e `f 0 = 0`, allora `‖f z‖ ≤ ‖z‖` per `‖z‖ < R`.

1. Enuncia il @thm:conf-schwarz-lemma per $R = 1$ in Lean e dimostralo con questo lemma.
2. Perché basta che $f$ mandi il disco aperto nel disco chiuso?
3. Enuncia e dimostra $|f'(0)| \le 1$ con `Complex.norm_deriv_le_one_of_mapsTo_ball`.
:::

::: lean exr:conf-lean
:::
