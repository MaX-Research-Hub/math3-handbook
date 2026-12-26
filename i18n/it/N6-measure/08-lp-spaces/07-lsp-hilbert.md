---
title: Lo spazio $L^2$ e il teorema di proiezione
source: content/N6-measure/08-lp-spaces/07-lsp-hilbert.md
source_hash: "e176d0a0"
translator: agent
reviewed_by: ""
---

Quale costante $c$ è più vicina a $f(x) = x$ in $L^2[0, 1]$? Abbiamo $\lVert x - c \rVert_2^2 = \int_0^1 (x - c)^2 \, dx = \frac13 - c + c^2$, che è minima per $c = \frac12$, la media di $f$. L'errore $x - \frac12$ soddisfa $\int_0^1 (x - \frac12) \cdot 1 \, dx = 0$: è ortogonale alle costanti, come il piede della perpendicolare nel piano. Questa sezione spiega questa geometria.

## Il prodotto scalare di $L^2$

Per $f, g \in L^2(\mu)$, la disuguaglianza $|f g| \le \frac12 (f^2 + g^2)$ mostra che $f g$ è integrabile. Poniamo
$$ \langle f, g \rangle = \int f g \, d\mu . $$
Questo è un prodotto scalare su $L^2(\mu)$ (@def:inner-product): è simmetrico e lineare, e $\langle f, f \rangle = \lVert f \rVert_2^2$ è $0$ solo per lo zero di $L^2$. La sua disuguaglianza di Cauchy-Schwarz $|\langle f, g \rangle| \le \lVert f \rVert_2 \lVert g \rVert_2$ è la disuguaglianza di Hölder per $p = 2$.

Uno **spazio di Hilbert** è uno spazio con prodotto scalare (@def:inner-product-space) che è completo rispetto alla distanza $\lVert x - y \rVert = \langle x - y, x - y \rangle^{1/2}$. Per il @thm:lsp-riesz-fischer, $L^2(\mu)$ è uno spazio di Hilbert. Lo sono anche $\ell^2$, rispetto alla misura di conteggio su $\mathbb{N}$, e $\mathbb{R}^n$ con il prodotto scalare.

Sviluppando $\langle x \pm y, x \pm y \rangle$ si ottiene la legge del parallelogramma
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$ {#eq:lsp-parallelogram}
Per $p \ne 2$ la norma $\lVert \cdot \rVert_p$ non la soddisfa, appena esistono due insiemi disgiunti di misura finita positiva. Per $f = \mathbf{1}_{[0, 1]}$ e $g = \mathbf{1}_{[1, 2]}$ in $L^1(\mathbb{R})$, il primo membro è $2^2 + 2^2 = 8$ e il secondo è $2 + 2 = 4$. Quindi la norma di $L^1$ non deriva da alcun prodotto scalare.

## Il punto più vicino

Un insieme $C$ è convesso quando contiene il segmento che unisce due suoi punti qualsiasi. La @fig:lsp-projection mostra un punto $x$ e il suo punto più vicino in un insieme convesso chiuso del piano.

::: figure fig:lsp-projection {fig=n6-lsp-projection width=0.6}
Un insieme convesso chiuso $C$ del piano, un punto esterno $x$ e il punto $y_0$ di $C$ più vicino a $x$. Per ogni $y \in C$, l'angolo in $y_0$ tra $x - y_0$ e $y - y_0$ è retto o ottuso. L'arco tratteggiato è la circonferenza di centro $x$ passante per $y_0$, e $C$ sta fuori da questa circonferenza.
:::

::: theorem thm:lsp-projection (Teorema di proiezione)
Sia $H$ uno spazio di Hilbert, $C \subseteq H$ un insieme convesso chiuso non vuoto e $x \in H$.

1. Esiste un solo $y_0 \in C$ tale che $\lVert x - y_0 \rVert = \inf_{y \in C} \lVert x - y \rVert$.
2. È l'unico punto di $C$ tale che $\langle x - y_0, y - y_0 \rangle \le 0$ per ogni $y \in C$.
3. Se $C$ è un sottospazio chiuso $M$, allora $y_0$ è l'unico punto di $M$ tale che $x - y_0 \in M^{\perp}$, dove $M^\perp = \{ z \in H : \langle z, u \rangle = 0 \text{ per ogni } u \in M \}$.
:::

::: proof
1. Sia $d$ l'estremo inferiore, e scegliamo $y_n \in C$ con $\lVert x - y_n \rVert^2 < d^2 + \frac1n$. Applichiamo l'@eq:lsp-parallelogram a $x - y_n$ e $x - y_m$. Il punto medio $\frac12 (y_n + y_m)$ appartiene a $C$, quindi $\lVert x - \frac12 (y_n + y_m) \rVert \ge d$, e
$$ \lVert y_n - y_m \rVert^2 = 2 \lVert x - y_n \rVert^2 + 2 \lVert x - y_m \rVert^2 - 4 \big\lVert x - \tfrac12 (y_n + y_m) \big\rVert^2 < \tfrac2n + \tfrac2m . $$
Quindi $(y_n)$ è una successione di Cauchy. Poiché $H$ è completo e $C$ è chiuso, converge a un $y_0 \in C$, e $\lVert x - y_0 \rVert = d$. Se $y_0'$ fosse un altro punto più vicino, la stessa identità con $y_0$ e $y_0'$ al posto di $y_n$ e $y_m$ darebbe $\lVert y_0 - y_0' \rVert^2 \le 0$.
2. Sia $y \in C$ e $0 < t \le 1$. Il punto $y_0 + t (y - y_0)$ appartiene a $C$, quindi la sua distanza da $x$ è almeno $d$:
$$ \lVert x - y_0 \rVert^2 - 2t \langle x - y_0, y - y_0 \rangle + t^2 \lVert y - y_0 \rVert^2 \ge \lVert x - y_0 \rVert^2 . $$
Semplifica, dividi per $t$ e fai tendere $t$ a $0$. Viceversa, se $z \in C$ soddisfa $\langle x - z, y - z \rangle \le 0$ per ogni $y \in C$, allora $\lVert x - y \rVert^2 = \lVert x - z \rVert^2 - 2 \langle x - z, y - z \rangle + \lVert y - z \rVert^2 \ge \lVert x - z \rVert^2$, quindi $z$ è il punto più vicino.
3. Per $C = M$, i punti $y = y_0 \pm u$ con $u \in M$ appartengono a $M$, e la parte 2 dà $\langle x - y_0, u \rangle = 0$.
:::

Nella parte 3, $y_0$ è la proiezione ortogonale di $x$ su $M$, e $x = y_0 + (x - y_0)$ scrive $x$ come vettore di $M$ più un vettore di $M^\perp$. Nel primo esempio, $M$ è la retta delle costanti e $y_0 = \frac12$.

## I funzionali lineari su $L^2$

Fissa $g \in L^2$. Allora $\Lambda f = \langle f, g \rangle$ è lineare in $f$, e $|\Lambda f| \le \lVert g \rVert_2 \lVert f \rVert_2$. Per esempio, $\Lambda f = \int_0^{1/2} f$ su $L^2[0, 1]$ deriva da $g = \mathbf{1}_{[0, 1/2]}$. Ogni funzionale lineare limitato si ottiene così.

::: proposition prop:lsp-l2-functional (Rappresentazione di Riesz su $L^2$)
Sia $H$ uno spazio di Hilbert e sia $\Lambda : H \to \mathbb{R}$ lineare con $|\Lambda x| \le A \lVert x \rVert$ per ogni $x$. Allora esiste un solo $g \in H$ tale che $\Lambda x = \langle x, g \rangle$ per ogni $x \in H$. Per $H = L^2(\mu)$ questo significa $\Lambda f = \int f g \, d\mu$.
:::

::: proof
Se $\Lambda = 0$, prendi $g = 0$. Altrimenti il nucleo $M = \{\Lambda = 0\}$ è un sottospazio chiuso, poiché $\Lambda$ è continuo, e $M \ne H$. Prendi $x_1 \notin M$ e sia $y_0$ la sua proiezione su $M$ (@thm:lsp-projection). Allora $z = x_1 - y_0$ è ortogonale a $M$, e $z \notin M$, quindi $\Lambda z \ne 0$. Per ogni $x$, il vettore $x - \frac{\Lambda x}{\Lambda z} z$ appartiene a $M$, quindi è ortogonale a $z$:
$$ \langle x, z \rangle = \frac{\Lambda x}{\Lambda z} \lVert z \rVert^2 , \qquad \text{cioè} \qquad \Lambda x = \Big\langle x, \frac{\Lambda z}{\lVert z \rVert^2} z \Big\rangle . $$
Se $g$ e $g'$ vanno bene entrambi, allora $\langle x, g - g' \rangle = 0$ per ogni $x$. Prendi $x = g - g'$.
:::

Questa è la **rappresentazione di Riesz di un funzionale su $L^2$**. Il Capitolo 9 la usa per costruire le densità delle misure.

::: check chk:lsp-hilbert
1. Trova la costante più vicina a $x^2$ in $L^2[0, 1]$ e la distanza.
2. Verifica che l'@eq:lsp-parallelogram non vale per $x = (1, 0)$ e $y = (0, 1)$ con la norma $\lVert \cdot \rVert_\infty$ di $\mathbb{R}^2$.
3. Quale $g$ rappresenta $\Lambda f = \int_0^1 x f(x) \, dx$ su $L^2[0, 1]$? Trova la migliore costante $A$ per questo $\Lambda$.
:::
