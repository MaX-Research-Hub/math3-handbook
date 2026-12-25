---
title: Soluzioni
source: content/S24-precalculus/07-polar-curves/solutions.md
source_hash: "a8eaaf12"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:plr-coordinates
1. $\left(2\cos\frac{\pi}{6}, 2\sin\frac{\pi}{6}\right) = (\sqrt{3}, 1)$, poi $(-3, 0)$ e $\left(\sqrt{2} \cdot \left(-\frac{\sqrt{2}}{2}\right), \sqrt{2} \cdot \left(-\frac{\sqrt{2}}{2}\right)\right) = (-1, -1)$.
2. $\left(\sqrt{2}, -\frac{\pi}{4}\right)$; poi $r = 2$ nel secondo quadrante con $\tan\theta = -\frac{1}{\sqrt{3}}$, quindi $\left(2, \frac{5\pi}{6}\right)$; e $\left(5, \frac{\pi}{2}\right)$.
3. $d^2 = 4 + 4 - 8\cos\left(-\frac{2\pi}{3}\right) = 8 + 4 = 12$, quindi $d = 2\sqrt{3}$.
:::

::: answer chk:plr-names
1. Per esempio $\left(3, \frac{9\pi}{4}\right)$ e $\left(-3, \frac{5\pi}{4}\right)$.
2. $\left(-4\cos\frac{\pi}{2}, -4\sin\frac{\pi}{2}\right) = (0, -4)$.
3. $r^2 = 6r\sin\theta$, quindi $r = 6\sin\theta$. È la circonferenza di centro $(0, 3)$ e raggio 3.
4. $P$ è il punto cartesiano $(-2, 0)$. Il suo nome $(2, \pi)$ soddisfa $r = 2$, quindi $P$ appartiene alla circonferenza. Il suo nome $(-2, 0)$ soddisfa $\theta = 0$, quindi $P$ appartiene anche a quella curva, che è tutto l'asse $x$.
:::

::: answer chk:plr-curves
1. $r^2 = 4r\cos\theta$ dà $x^2 + y^2 = 4x$, cioè $(x - 2)^2 + y^2 = 4$: il centro $(2, 0)$ e il raggio 2.
2. La distanza è $2\pi \cdot 3 = 6\pi$. La spirale interseca per la prima volta il semiasse $y$ positivo per $\theta = \frac{\pi}{2}$, nel punto $\left(0, \frac{3\pi}{2}\right)$.
3. $r = 3$ dà $\left(\frac{3}{2}, \frac{3\sqrt{3}}{2}\right)$ e $r = 1$ dà $\left(-\frac{1}{2}, \frac{\sqrt{3}}{2}\right)$.
4. Il piede della perpendicolare, $\left(2, \frac{\pi}{4}\right)$, cioè $(\sqrt{2}, \sqrt{2})$. La retta è $x\cos\frac{\pi}{4} + y\sin\frac{\pi}{4} = 2$, cioè $x + y = 2\sqrt{2}$.
:::

::: answer chk:plr-roses
1. 12, 7 e 4.
2. Solo il secondo: $f(\pi - \theta) = 1 + \sin\theta = f(\theta)$, mentre $f(-\theta) = f(\theta + \pi) = 1 - \sin\theta$.
3. $\frac{\pi}{4 \cdot 3} = \frac{\pi}{12}$. La rosa $r = 2\cos 2\theta$ è $r = \cos 2\theta$ ingrandita di 2, quindi un petalo ha area $4 \cdot \frac{\pi}{8} = \frac{\pi}{2}$.
4. $\sin 3\theta = \cos 3\left(\theta - \frac{\pi}{6}\right)$, quindi ruotata di $\frac{\pi}{6}$.
:::

::: answer chk:plr-conics
1. $r = \frac{3}{1 - \frac{1}{2}\cos\theta}$, quindi $e = \frac{1}{2}$ e $ep = 3$, $p = 6$. È un'ellisse.
2. Per $\theta = \pi$, $r = \frac{4}{4} = 1$, il punto $(-1, 0)$. Per $\theta = 0$, $r = \frac{4}{-2} = -2$, e il nome $(-2, 0)$ dà il punto $(-2, 0)$. Il secondo ha $r$ negativo.
3. $a(1 - e^2) = 227.9 \times 0.9914 \approx 225.9$, quindi $r = \frac{225.9}{1 - 0.093\cos\theta}$ milioni di km.
:::

## Esercizi

::: solution exr:plr-convert
(a) $(-3\sqrt{3}, 3)$, $(\sqrt{2}, -\sqrt{2})$ e $(5, 0)$. (b) $\left(2\sqrt{2}, -\frac{3\pi}{4}\right)$; poi $r = \sqrt{9 + 27} = 6$ nel quarto quadrante, quindi $\left(6, -\frac{\pi}{3}\right)$; e $(4, \pi)$.
:::

::: solution exr:plr-names
Il punto è $\left(3, \frac{\pi}{2}\right)$, quindi per la @prop:plr-names i suoi nomi sono $\left(3, \frac{\pi}{2}\right)$, $\left(3, -\frac{3\pi}{2}\right)$, $\left(-3, \frac{3\pi}{2}\right)$ e $\left(-3, -\frac{\pi}{2}\right)$. Il punto di nome $\left(-1, \frac{\pi}{6}\right)$ è $\left(-\frac{\sqrt{3}}{2}, -\frac{1}{2}\right)$ e il punto di nome $\left(-3, -\frac{\pi}{2}\right)$ è $(0, 3)$.
:::

::: solution exr:plr-equations
(a) $x^2 + y^2 = 25$, una circonferenza. (b) $y = \sqrt{3}\,x$, la retta intera, poiché $r$ può essere negativo. (c) $x^2 + (y - 3)^2 = 9$, una circonferenza. (d) $y = 2$, una retta. (e) $r = 4\cos\theta$. (f) $r\cos\theta = 3$. (g) $\theta = -\frac{\pi}{4}$.
:::

::: solution exr:plr-table
I valori di $r$ sono $2$, $2 + \sqrt{2} \approx 3.41$, $4$, $3.41$, $2$, $2 - \sqrt{2} \approx 0.59$, $0$ e $0.59$. Poiché $\sin\theta = \cos\left(\theta - \frac{\pi}{2}\right)$, è la cardioide $r = 2(1 + \cos\theta)$ ruotata di $\frac{\pi}{2}$, per la @prop:plr-turn.
:::

::: solution exr:plr-petals
5, 8 e 20. Per esempio $r = \cos 4\theta$ ha 8 petali e $r = \cos 9\theta$ ne ha 9.
:::

::: solution exr:plr-triangle
Prendi $OP_1 = r_1$ come base. L'altezza è la distanza da $P_2$ alla retta $OP_1$, cioè $r_2|\sin(\theta_2 - \theta_1)|$. Per vederlo, ruota la figura di $-\theta_1$. Allora $P_1$ sta sul semiasse $x$ positivo e $P_2$ ha nome $(r_2, \theta_2 - \theta_1)$, quindi la @prop:plr-convert dà la sua altezza. Per i numeri, due lati sono 4 e 6, e per la @prop:plr-distance il terzo ha quadrato $16 + 36 - 48\cos\frac{\pi}{3} = 28$, quindi è $2\sqrt{7}$. L'area è $\frac{1}{2} \cdot 4 \cdot 6 \cdot \sin\frac{\pi}{3} = 6\sqrt{3}$.
:::

::: solution exr:plr-circle-general
Moltiplica per $r$: $r^2 = 2ar\cos\theta + 2br\sin\theta$, cioè $x^2 + y^2 = 2ax + 2by$, ossia $(x - a)^2 + (y - b)^2 = a^2 + b^2$. Questa è la circonferenza di centro $(a, b)$ e raggio $\sqrt{a^2 + b^2}$, che passa per $O$. Quindi ogni punto con un nome che soddisfa l'equazione appartiene alla circonferenza. Viceversa, sia $P \neq O$ un punto della circonferenza e prendi il suo nome $(s, \varphi)$ con $s = OP > 0$. Allora $s^2 = 2as\cos\varphi + 2bs\sin\varphi$, e dividendo per $s$ si vede che questo nome soddisfa l'equazione. Il polo la soddisfa con un angolo $\theta$ per cui $(\cos\theta, \sin\theta)$ è perpendicolare a $(a, b)$.
:::

::: solution exr:plr-directrix-right
Per la direttrice $x = p$ la distanza da $P = (x, y)$ è $|p - x|$, e un nome $(s, \varphi)$ soddisfa $r = \frac{ep}{1 + e\cos\theta}$ esattamente quando $s = e(p - s\cos\varphi) = e(p - x)$. Il resto della dimostrazione del @thm:plr-conic non cambia, con $p - x$ al posto di $x + p$. Per la direttrice $y = -p$ usa $|y + p|$ e $s = e(s\sin\varphi + p) = e(y + p)$.
:::

::: solution exr:plr-identify
(a) $r = \frac{2}{1 + \frac{3}{4}\cos\theta}$: $e = \frac{3}{4}$, $p = \frac{8}{3}$, un'ellisse con direttrice $x = \frac{8}{3}$. I vertici sono per $\theta = 0$, $r = \frac{8}{7}$, e per $\theta = \pi$, $r = 8$: i punti $\left(\frac{8}{7}, 0\right)$ e $(-8, 0)$.

(b) $r = \frac{5/2}{1 - \cos\theta}$: $e = 1$, $p = \frac{5}{2}$, una parabola con direttrice $x = -\frac{5}{2}$ e vertice $\left(-\frac{5}{4}, 0\right)$.

(c) $e = 2$ e $ep = 3$, quindi $p = \frac{3}{2}$: un'iperbole con direttrice $x = \frac{3}{2}$. Per $\theta = 0$, $r = 1$, il punto $(1, 0)$; per $\theta = \pi$, $r = -3$, e $(-3, \pi)$ è il punto $(3, 0)$. Questi sono i due vertici, sui due lati della direttrice.
:::

::: solution exr:plr-cardioid-chord
La retta per $O$ abbia le direzioni $\theta$ e $\theta + \pi$. Poiché $r \ge 0$ sulla cardioide, il suo unico punto diverso da $O$ sulla semiretta di angolo $\theta$ è a distanza $a(1 + \cos\theta)$ da $O$, e sulla semiretta opposta è a distanza $a(1 + \cos(\theta + \pi)) = a(1 - \cos\theta)$. I due punti stanno da parti opposte rispetto a $O$, quindi la corda ha lunghezza $a(1 + \cos\theta) + a(1 - \cos\theta) = 2a$. Per $\theta = 0$ un estremo è il polo stesso, e la lunghezza è comunque $2a$.
:::

::: solution exr:plr-mercury
$a(1 - e^2) = 57.9 \times 0.9576 \approx 55.4$, quindi $r = \frac{55.4}{1 - 0.206\cos\theta}$ milioni di km. La distanza minima è $a(1 - e) \approx 46.0$ e la massima $a(1 + e) \approx 69.8$ milioni di km. Come nella @sec:plr-conics, nel punto più vicino Mercurio gira attorno al Sole più velocemente, di un fattore $\left(\frac{1.206}{0.794}\right)^2 \approx 2.31$.
:::

::: hint exr:plr-lemniscate
In coordinate polari $F_2 = (a, 0)$ e $F_1 = (a, \pi)$. Usa la @prop:plr-distance per $PF_1^2$ e $PF_2^2$, e moltiplica.
:::

::: solution exr:plr-lemniscate
Per $P$ con nome $(r, \theta)$, la @prop:plr-distance dà $PF_2^2 = r^2 + a^2 - 2ar\cos\theta$ e $PF_1^2 = r^2 + a^2 + 2ar\cos\theta$. Poiché entrambi i membri sono almeno 0, $PF_1 \cdot PF_2 = a^2$ è equivalente a
$$ (r^2 + a^2)^2 - 4a^2r^2\cos^2\theta = a^4, \quad\text{oppure}\quad r^2\left(r^2 + 2a^2 - 4a^2\cos^2\theta\right) = 0. $$
Poiché $4\cos^2\theta - 2 = 2\cos 2\theta$, ciò significa $r = 0$ oppure $r^2 = 2a^2\cos 2\theta$. Per $P \neq O$ ogni nome ha $r \neq 0$, e il polo soddisfa $r^2 = 2a^2\cos 2\theta$ con $\theta = \frac{\pi}{4}$. Quindi l'insieme è la curva $r^2 = 2a^2\cos 2\theta$. Poiché $\cos 2\theta$ non cambia quando $\theta$ viene sostituito con $-\theta$, $\pi - \theta$ oppure $\theta + \pi$, la dimostrazione della @prop:plr-symmetry dà tutte e tre le simmetrie.
:::

::: hint exr:plr-cardioid-area
Scrivi $(1 + \cos\theta)^2 = \frac{3}{2} + 2\cos\theta + \frac{1}{2}\cos 2\theta$, e usa due volte il @thm:moivre-cos-sum.
:::

::: solution exr:plr-cardioid-area
Con il suggerimento,
$$ S_N = \frac{\pi}{N}\sum_{i = 0}^{N - 1}\left(\frac{3}{2} + 2\cos\theta_i + \frac{1}{2}\cos 2\theta_i\right) = \frac{\pi}{N}\left(\frac{3N}{2} + 2\sum_{i = 0}^{N - 1}\cos\frac{2\pi i}{N} + \frac{1}{2}\sum_{i = 0}^{N - 1}\cos\frac{4\pi i}{N}\right). $$
La prima somma è 0 per il @cor:moivre-full-turn. La seconda è 0 per il @thm:moivre-cos-sum con l'angolo $\frac{4\pi}{N}$, che non è multiplo di $2\pi$ per $N \ge 3$, mentre $\sin\frac{N}{2} \cdot \frac{4\pi}{N} = \sin 2\pi = 0$. Quindi $S_N = \frac{3\pi}{2}$. La cardioide è disegnata una volta sola in un giro completo, quindi la sua area è $\frac{3\pi}{2}$, e il suo ingrandimento di fattore $a$ ha area $\frac{3}{2}\pi a^2$.
:::

::: hint exr:plr-rose-cartesian
Per ogni nome, $r^2\cos 2\theta = x^2 - y^2$. Per il viceversa, poni $\rho = OP$, e tratta separatamente i casi $x^2 - y^2 \ge 0$ e $x^2 - y^2 < 0$.
:::

::: solution exr:plr-rose-cartesian
Per ogni nome $(r, \theta)$ di $P = (x, y)$, $r^2\cos 2\theta = r^2\cos^2\theta - r^2\sin^2\theta = x^2 - y^2$. Se un nome soddisfa $r = \cos 2\theta$, allora $r^3 = r^2\cos 2\theta = x^2 - y^2$, ed elevando al quadrato si ottiene $(x^2 + y^2)^3 = r^6 = (x^2 - y^2)^2$.

Viceversa, sia $(x^2 + y^2)^3 = (x^2 - y^2)^2$, e poni $\rho = OP$, quindi $\rho^3 = |x^2 - y^2|$. Il polo appartiene alla rosa, per $\theta = \frac{\pi}{4}$. Per $P \neq O$ prendi un nome $(\rho, \theta)$, per cui $x^2 - y^2 = \rho^2\cos 2\theta$. Se $x^2 - y^2 \ge 0$, allora $\rho^3 = \rho^2\cos 2\theta$ e $\rho = \cos 2\theta$. Se $x^2 - y^2 < 0$, allora $-\rho = \cos 2\theta = \cos 2(\theta + \pi)$, quindi il nome $(-\rho, \theta + \pi)$ soddisfa $r = \cos 2\theta$.
:::

::: hint exr:plr-asymptotes
Per un punto lontano $(x, y)$ dell'iperbole $\frac{(x - x_0)^2}{a^2} - \frac{y^2}{b^2} = 1$, confronta $\frac{y}{x}$ con $\frac{y}{x - x_0}$.
:::

::: solution exr:plr-asymptotes
Da $\cos\alpha = \frac{1}{e}$ si ricava $\sin\alpha = \sqrt{1 - \frac{1}{e^2}} = \frac{\sqrt{e^2 - 1}}{e}$, quindi $\tan\alpha = \sqrt{e^2 - 1}$. Per il @thm:fdx-eccentricity, $a = \frac{ep}{e^2 - 1}$ e $b = \frac{ep}{\sqrt{e^2 - 1}}$, quindi $\frac{b}{a} = \sqrt{e^2 - 1} = \tan\alpha$.

Il valore $|r|$ è grande esattamente quando $\theta$ è vicino a $\pm\alpha$, quindi i punti lontani dell'iperbole sono visti da $O$ in direzioni vicine a $\pm\alpha$ o a quelle opposte. Per un punto lontano, $\frac{y^2}{(x - x_0)^2} = \frac{b^2}{a^2}\left(1 - \frac{a^2}{(x - x_0)^2}\right)$ è vicino a $\frac{b^2}{a^2}$, e $\frac{x}{x - x_0}$ è vicino a 1. Quindi la pendenza di $OP$ è vicina a $\pm\frac{b}{a} = \pm\tan\alpha$, le pendenze degli asintoti. N1 rende tutto esatto con i limiti.
:::

::: hint exr:plr-doubling-spiral
Qui $r > 0$ per ogni $\theta$. Per (b) usa la @prop:plr-turn, e osserva che l'ingrandimento di fattore $c > 0$ dal polo porta il punto di nome $(s, \varphi)$ nel punto di nome $(cs, \varphi)$.
:::

::: solution exr:plr-doubling-spiral
(a) Poiché $r > 0$, i punti della spirale sulla semiretta di angolo $\alpha$ hanno nome $(2^{\theta/(2\pi)}, \theta)$ con $\theta = \alpha + 2\pi k$ per ogni intero $k$. Le loro distanze sono $2^{\alpha/(2\pi)} \cdot 2^k$, che raddoppiano dal punto precedente al successivo e che si avvicinano a 0 quando $k$ vale $-1, -2, -3, \dots$.

(b) Per la @prop:plr-turn la spirale ruotata è $r = 2^{(\theta - \beta)/(2\pi)} = c \cdot 2^{\theta/(2\pi)}$ con $c = 2^{-\beta/(2\pi)}$. Questo è l'insieme dei punti di nome $(cs, \theta)$ con $s = 2^{\theta/(2\pi)}$, cioè l'ingrandimento della spirale di fattore $c$.
:::
