---
title: La curvatura in coordinate polari
source: content/G3-curves-and-surfaces/08-geodesics/07-geo-polar-curvature.md
source_hash: "8bca906f"
translator: agent
reviewed_by: ""
---

In coordinate polari geodetiche la prima forma fondamentale ha un solo coefficiente $G$, e la formula di $K$ in coordinate ortogonali diventa un'equazione differenziale per $\sqrt{G}$ lungo ogni geodetica radiale. I suoi valori iniziali sono gli stessi su tutte le superfici. Quindi la curvatura gaussiana ci dice con quanta rapidità crescono le circonferenze geodetiche, e una superficie piatta è localmente un pezzo del piano.

## L'equazione di Jacobi

::: theorem thm:geo-jacobi-polar (La metrica in coordinate polari)
In coordinate polari geodetiche rispetto a $\mathbf{p}$, poniamo $E = 1$, $F = 0$ e $g = \sqrt{G}$. Allora, con $K$ calcolata nel punto $\mathbf{x}(\rho, \theta)$,
$$ g_{\rho\rho} + K\,g = 0 , $$ {#eq:geo-jacobi}
e per ogni $\theta$ vale $g \to 0$ e $g_\rho \to 1$ per $\rho \to 0$. Vale anche $g = \rho\,h$ con una funzione liscia $h(\rho, \theta)$ su $(-\varepsilon, \varepsilon) \times \mathbb{R}$ tale che $h(0, \theta) = 1$.
:::

::: proof
Con $u = \rho$, $v = \theta$, $E = 1$ e $\sqrt{EG} = g$, l'@eq:egr-orthogonal diventa
$$ K = -\frac{1}{2g} \Big( \frac{G_\rho}{g} \Big)_\rho = -\frac{1}{2g}\,(2g_\rho)_\rho = -\frac{g_{\rho\rho}}{g} , $$
perché $G_\rho = 2g\,g_\rho$. Questa è l'@eq:geo-jacobi.

Per i limiti, siano $\mathbf{u}(\theta) = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$ e $\mathbf{u}^\perp(\theta) = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$. Per la regola della catena, $\mathbf{x}_\theta = \rho\,d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp)$. Sia $h(\rho, \theta) = \lVert d(\exp_{\mathbf{p}})_{\rho\mathbf{u}}(\mathbf{u}^\perp) \rVert$ per $\lvert \rho \rvert < \varepsilon$. Il vettore dentro la norma è una funzione liscia di $(\rho, \theta)$ e non è nullo, perché $\exp_{\mathbf{p}}$ è un diffeomorfismo su $B_\varepsilon(\mathbf{0})$. Quindi $h$ è liscia, e $h(0, \theta) = \lVert \mathbf{u}^\perp \rVert = 1$ per il @thm:geo-exp-diffeo. Per $\rho > 0$ vale $g = \lVert \mathbf{x}_\theta \rVert = \rho h$. Allora $g \to 0$ e $g_\rho = h + \rho h_\rho \to 1$.
:::

L'@eq:geo-jacobi è l'**equazione di Jacobi** lungo una geodetica radiale. Quando $K$ è costante ha coefficienti costanti, e la sua soluzione con i due limiti è $\sin(\sqrt{K}\rho)/\sqrt{K}$, $\rho$ oppure $\sinh(\sqrt{-K}\rho)/\sqrt{-K}$, per $K > 0$, $K = 0$ o $K < 0$. Sulla sfera unitaria questo dà $\sqrt{G} = \sin\rho$, come abbiamo trovato alla fine della @sec:geo-exponential.

## La lunghezza di una circonferenza geodetica

La funzione $g = \rho h$ è liscia in $(\rho, \theta)$ fino a $\rho = 0$, quindi lì ha uno sviluppo di Taylor in $\rho$. Vale $g(0, \theta) = 0$ e $g_\rho(0, \theta) = 1$. Per l'@eq:geo-jacobi e per continuità, $g_{\rho\rho}(0, \theta) = -K(\mathbf{p}) \cdot 0 = 0$. La derivata dell'@eq:geo-jacobi rispetto a $\rho$ è $g_{\rho\rho\rho} = -(K \circ \mathbf{x})_\rho\,g - (K \circ \mathbf{x})\,g_\rho$. Qui $(K \circ \mathbf{x})_\rho = dK(\mathbf{x}_\rho)$ è limitata, perché $\lVert \mathbf{x}_\rho \rVert = 1$, e $g \to 0$, quindi $g_{\rho\rho\rho}(0, \theta) = -K(\mathbf{p})$. Il teorema di Taylor, con una maggiorazione della derivata quarta su un compatto $[0, \varepsilon/2] \times [0, 2\pi]$, dà
$$ g(\rho, \theta) = \rho - \frac{K(\mathbf{p})}{6}\,\rho^3 + R(\rho, \theta) , \qquad \lvert R(\rho, \theta) \rvert \le M\rho^4 , $$ {#eq:geo-g-taylor}
con una costante $M$ che non dipende da $\theta$.

::: theorem thm:geo-circumference (Bertrand, Diguet e Puiseux)
Sia $C(r)$ la lunghezza della circonferenza geodetica di raggio $r$ centrata in $\mathbf{p}$. Allora
$$ C(r) = 2\pi r - \frac{\pi}{3}\,K(\mathbf{p})\,r^3 + O(r^4) , \qquad K(\mathbf{p}) = \lim_{r \to 0} \frac{3}{\pi} \cdot \frac{2\pi r - C(r)}{r^3} . $$ {#eq:geo-circumference}
:::

::: proof
Integriamo l'@eq:geo-g-taylor su $0 \le \theta \le 2\pi$ con $\rho = r$, e usiamo l'@eq:geo-circle-length.
:::

::: lean thm:geo-circumference
:::

Un insetto su una superficie può misurare $K(\mathbf{p})$ con una corda. Cammina per una distanza $r$ da $\mathbf{p}$ in tutte le direzioni, segna i punti e misura la lunghezza della curva chiusa che li congiunge. Se la curva è più corta di $2\pi r$, la curvatura è positiva; se è più lunga, la curvatura è negativa. Questo mostra in un altro modo che $K$ è intrinseca, e non serve nessuna carta. Nello stesso modo l'area del disco geodetico di raggio $r$ è $\pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$ (@exr:geo-area-proof). La @fig:geo-circumference confronta le tre superfici a curvatura costante.

::: figure fig:geo-circumference {fig=g3-geo-circumference width=0.75}
Il rapporto $C(r)/(2\pi r)$ tra la lunghezza di una circonferenza geodetica di raggio $r$ e la lunghezza della circonferenza dello stesso raggio nel piano, su superfici con curvatura costante $K = 1$, $0$ e $-1$. I rapporti sono $\sin r/r$, $1$ e $\sinh r/r$. Le curve tratteggiate sono i primi termini $1 - Kr^2/6$ dell'@eq:geo-circumference. Il computer ha risolto l'@eq:geo-jacobi con il metodo di Runge-Kutta e ha verificato le espressioni chiuse con una precisione di $10^{-10}$.
:::

## Superfici piatte

Una superficie con $K = 0$ in tutti i punti è una **superficie piatta**. Il Capitolo 7 ha dimostrato che una superficie localmente isometrica al piano è piatta. Ora dimostriamo il viceversa.

::: corollary cor:geo-flat (Le superfici piatte sono localmente piani)
Se $K = 0$ in tutti i punti di una superficie $S$, allora ogni punto $\mathbf{p}$ ha un intorno $V$ isometrico a un disco aperto del piano.
:::

::: proof
Sia $V$ un intorno normale di $\mathbf{p}$ di raggio $\varepsilon$. Con $K = 0$, l'@eq:geo-jacobi dice che $g_{\rho\rho} = 0$, quindi $g = a(\theta)\rho + b(\theta)$ per $0 < \rho < \varepsilon$. I due limiti del @thm:geo-jacobi-polar danno $b = 0$ e $a = 1$, quindi $G = \rho^2$. Sia $\boldsymbol{\iota} \colon T_{\mathbf{p}}S \to \mathbb{R}^2$ l'isometria lineare con $\boldsymbol{\iota}(\mathbf{e}_1) = (1, 0)$ e $\boldsymbol{\iota}(\mathbf{e}_2) = (0, 1)$, e sia $\boldsymbol{\psi} = \boldsymbol{\iota} \circ \exp_{\mathbf{p}}^{-1} \colon V \to B_\varepsilon(\mathbf{0})$. È un diffeomorfismo e manda $\mathbf{x}(\rho, \theta)$ in $(\rho\cos\theta, \rho\sin\theta)$. Su ogni insieme $\theta_0 < \theta < \theta_0 + 2\pi$, sia $\mathbf{x}$ sia la carta polare del piano hanno $E = 1$, $F = 0$, $G = \rho^2$ (@ex:egr-polar), quindi $\boldsymbol{\psi}$ conserva la prima forma fondamentale in ogni punto di $V \setminus \{\mathbf{p}\}$ per il @thm:ffm-isometry-criterion. In $\mathbf{p}$ il suo differenziale è $\boldsymbol{\iota}$, per il @thm:geo-exp-diffeo, che conserva i prodotti scalari. Quindi $\boldsymbol{\psi}$ è un'isometria.
:::

Il cilindro e il cono privo del vertice sono piatti, quindi ogni loro piccolo pezzo si può distendere sul piano senza deformarlo. Il Capitolo 12 dimostra il teorema di Minding nello stesso modo: due superfici con la stessa curvatura costante sono localmente isometriche.

::: check chk:geo-polar-curvature
1. Verifica l'@eq:geo-jacobi per $g = \sin\rho$ sulla sfera unitaria.
2. Su una superficie, la circonferenza geodetica di raggio $0.1$ centrata in $\mathbf{p}$ ha lunghezza $0.6280$. Stima $K(\mathbf{p})$.
3. Una metrica $d\rho^2 + G\,d\theta^2$ con $\sqrt{G} = \rho + \rho^2$ è assegnata vicino a $\rho = 0$. Perché non è la metrica in coordinate polari geodetiche di una superficie regolare?
:::
