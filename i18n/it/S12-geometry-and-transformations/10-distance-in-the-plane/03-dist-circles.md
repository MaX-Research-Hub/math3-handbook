---
title: L'equazione della circonferenza
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/03-dist-circles.md
source_hash: "14acf6ec"
translator: agent
reviewed_by: ""
---

Una [[circle|circonferenza]] è l'insieme di tutti i punti che hanno la stessa distanza da un punto fisso. Il punto fisso è il [[centre-of-circle|centro]], e la distanza è il [[radius|raggio]]. Con la formula della distanza, questa frase diventa un'equazione in $x$ e $y$.

## Dalla distanza all'equazione

Prendi il centro $C(a, b)$ e il raggio $r$. Un punto $P(x, y)$ sta sulla circonferenza quando $CP = r$. La @fig:dist-circle mostra il triangolo rettangolo con i cateti $x - a$ e $y - b$ e l'ipotenusa $r$.

::: figure fig:dist-circle {fig=s12-dist-circle width=0.45}
La circonferenza con centro $C(a, b)$ e raggio $r$. Il punto $P(x, y)$ sulla circonferenza forma un triangolo rettangolo con cateti $x - a$ e $y - b$ e ipotenusa $r$.
:::

::: theorem thm:dist-circle (L'equazione della circonferenza)
Il punto $P(x, y)$ sta sulla circonferenza con centro $C(a, b)$ e raggio $r$ esattamente quando
$$
(x - a)^2 + (y - b)^2 = r^2 .
$$
:::

::: proof
Per il @thm:dist-formula, $CP^2 = (x - a)^2 + (y - b)^2$. Se $P$ sta sulla circonferenza, allora $CP = r$, quindi $CP^2 = r^2$, e l'equazione è vera. Ora supponiamo che l'equazione sia vera. Allora $CP^2 = r^2$, e $r^2$ non è 0, quindi $P$ non è $C$. Le lunghezze $CP$ e $r$ sono numeri positivi con lo stesso quadrato, quindi $CP = r$ per il @thm:sqr-one-root. Quindi $P$ sta sulla circonferenza.
:::

L'equazione nel @thm:dist-circle è l'**equazione della circonferenza**. I punti della circonferenza sono esattamente i punti le cui coordinate rendono vera l'equazione. Quando il centro è l'origine, $a = b = 0$, e l'equazione è $x^2 + y^2 = r^2$. Per esempio, $x^2 + y^2 = 13$ è la circonferenza con centro $O$ e raggio $\sqrt{13}$, per la @prop:dist-origin.

::: example ex:dist-circle-read (Leggere l'equazione)
Trova il centro e il raggio della circonferenza $(x - 2)^2 + (y + 1)^2 = 9$. Il punto $(2, 2)$ sta sulla circonferenza? Trova altri tre punti della circonferenza.

Soluzione. Scrivi $y + 1$ come $y - (-1)$. Allora l'equazione ha la forma del @thm:dist-circle con $a = 2$, $b = -1$ e $r^2 = 9$. Quindi il centro è $(2, -1)$ e il raggio è 3. Per il punto $(2, 2)$, il membro di sinistra è $(2 - 2)^2 + (2 + 1)^2 = 0 + 9 = 9$. Quindi $(2, 2)$ sta sulla circonferenza. Si trova 3 unità sopra il centro. I punti a 3 unità sotto, a sinistra e a destra del centro stanno anch'essi sulla circonferenza: $(2, -4)$, $(-1, -1)$ e $(5, -1)$, come nella @fig:dist-circle-example.
:::

::: figure fig:dist-circle-example {fig=s12-dist-circle-example width=0.45}
La circonferenza $(x - 2)^2 + (y + 1)^2 = 9$ con centro $(2, -1)$ e raggio 3. I quattro punti a 3 unità sopra, sotto, a sinistra e a destra del centro le appartengono.
:::

::: pitfall pit:dist-circle-signs (Segni e quadrati nell'equazione)
In $(x + 3)^2 + (y - 4)^2 = 16$, il centro non è $(3, -4)$. Scrivi $x + 3 = x - (-3)$: il centro è $(-3, 4)$. Nemmeno il raggio è 16. Il membro di destra è il quadrato del raggio, quindi il raggio è $\sqrt{16} = 4$.
:::

Una circonferenza può passare per punti che non sono esattamente sopra o accanto al centro. La @fig:dist-lattice mostra la circonferenza $x^2 + y^2 = 25$. Passa per il punto $(3, 4)$, perché $9 + 16 = 25$. Le immagini simmetriche $(\pm 3, \pm 4)$ e $(\pm 4, \pm 3)$ le appartengono anch'esse, come $(\pm 5, 0)$ e $(0, \pm 5)$. Sono 12 punti con coordinate intere.

::: figure fig:dist-lattice {fig=s12-dist-lattice width=0.45}
La circonferenza $x^2 + y^2 = 25$ e i suoi 12 punti con coordinate intere. Il punto $(3, 4)$ viene dalla terna 3, 4, 5.
:::

## Dentro, sulla circonferenza o fuori

Un punto $P$ è dentro la circonferenza quando $CP < r$, e fuori quando $CP > r$. Per numeri positivi, il numero più grande ha il quadrato più grande (@prop:sqr-root-order). Quindi puoi confrontare i quadrati ed evitare le radici.

::: proposition prop:dist-inside (Dentro, sulla circonferenza o fuori)
Sia $P(x, y)$ un punto, e confronta $(x - a)^2 + (y - b)^2$ con $r^2$. Se è minore, $P$ è dentro la circonferenza con centro $(a, b)$ e raggio $r$. Se è uguale, $P$ sta sulla circonferenza. Se è maggiore, $P$ è fuori.
:::

::: example ex:dist-mast (Un ripetitore telefonico)
Su una mappa con una griglia di 1 km, un ripetitore telefonico si trova in $M(2, -1)$. Copre tutti i punti fino a 10 km di distanza. Quali dei villaggi $A(8, 7)$, $B(-5, 4)$ e $D(10, -8)$ hanno il segnale?

Soluzione. Confronta ogni quadrato della distanza con $10^2 = 100$.

- Per $A$: $(8 - 2)^2 + (7 + 1)^2 = 36 + 64 = 100$. Il villaggio è sulla circonferenza, esattamente a 10 km, e ha ancora il segnale.
- Per $B$: $(-5 - 2)^2 + (4 + 1)^2 = 49 + 25 = 74$. Questo è minore di 100, quindi $B$ è dentro e ha il segnale.
- Per $D$: $(10 - 2)^2 + (-8 + 1)^2 = 64 + 49 = 113$. Questo è maggiore di 100, quindi $D$ è fuori e non ha il segnale.

La @fig:dist-mast mostra i tre villaggi. Non è servita nessuna radice.
:::

::: figure fig:dist-mast {fig=s12-dist-mast width=0.5}
La circonferenza con centro $M(2, -1)$ e raggio 10. Il villaggio $A$ sta sulla circonferenza, $B$ è dentro e $D$ è fuori.
:::

::: check chk:dist-circles
1. Scrivi l'equazione della circonferenza con centro $(-1, 3)$ e raggio 5.
2. Trova il centro e il raggio della circonferenza $(x - 4)^2 + y^2 = 7$.
3. Il punto $(1, 1)$ è dentro, sulla circonferenza o fuori dalla circonferenza $x^2 + (y + 2)^2 = 9$?
:::
