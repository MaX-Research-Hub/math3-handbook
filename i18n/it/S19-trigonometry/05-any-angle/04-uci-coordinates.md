---
title: "Punti, pendenze e quarti di giro"
source: content/S19-trigonometry/05-any-angle/04-uci-coordinates.md
source_hash: "b08998dd"
translator: agent
reviewed_by: ""
---

La circonferenza goniometrica ha raggio 1, ma il sedile della ruota panoramica si muove su una circonferenza di raggio 10. Una nave vista da un faro si trova a una certa distanza e in una certa direzione. In questa sezione descriviamo un punto qualsiasi del piano mediante la sua distanza da $O$ e un angolo, e usiamo la stessa idea per la pendenza di una retta.

## Un punto da una distanza e un angolo

::: proposition prop:uci-point (Coordinate da una distanza e un angolo)
Sia $Q$ un punto alla distanza $r > 0$ da $O$, sul lato finale dell'angolo $\theta$. Allora
$$ Q = (r\cos\theta, r\sin\theta). $$
Viceversa, se $Q = (x, y) \ne O$ e $\theta$ è un angolo il cui lato finale è la semiretta $OQ$, allora $r = \sqrt{x^2 + y^2}$ e
$$ \cos\theta = \frac{x}{r}, \qquad \sin\theta = \frac{y}{r}, \qquad \tan\theta = \frac{y}{x} \quad \text{quando } x \ne 0. $$
:::

::: proof
Sia $Q = (x, y)$ e sia $P = \left(\frac{x}{r}, \frac{y}{r}\right)$. Il punto $P$ appartiene alla semiretta $OQ$, perché le sue coordinate sono quelle di $Q$ moltiplicate per il numero positivo $\frac1r$. La sua distanza da $O$ è $\frac1r\sqrt{x^2 + y^2} = \frac{r}{r} = 1$ per la formula della distanza @eq:pyt-distance. Quindi $P$ è il punto in cui la semiretta $OQ$ incontra la circonferenza goniometrica, cioè $P = P(\theta)$. Da ciò segue $\cos\theta = \frac{x}{r}$ e $\sin\theta = \frac{y}{r}$, quindi $x = r\cos\theta$ e $y = r\sin\theta$. Per la tangente, $\frac{y/r}{x/r} = \frac{y}{x}$.
:::

Nella dimostrazione, i triangoli che $P$ e $Q$ formano con l'asse $x$ sono simili, con rapporto $r$. È la similitudine del Capitolo 1 in un nuovo contesto. La @fig:uci-point lo mostra per $Q = (-3, 4)$.

::: figure fig:uci-point {fig=s19-uci-point width=0.55}
Il punto $Q(-3, 4)$ è alla distanza $r = 5$ da $O$. La semiretta $OQ$ incontra la circonferenza goniometrica in $P\left(-\frac35, \frac45\right)$, quindi $\cos\theta = -\frac35$ e $\sin\theta = \frac45$.
:::

::: example ex:uci-point (Due direzioni)
(a) Una barca si trova a 8 km da un porto $O$, nella direzione a $135^\circ$ dall'est, misurato in senso antiorario. Con l'est come asse $x$ positivo, la barca è nel punto $(8\cos 135^\circ, 8\sin 135^\circ) = \left(-4\sqrt2, 4\sqrt2\right) \approx (-5.66, 5.66)$, cioè circa 5.66 km a ovest e 5.66 km a nord del porto.

(b) Per $Q = (-3, 4)$ si ha $r = 5$, $\cos\theta = -\frac35$, $\sin\theta = \frac45$ e $\tan\theta = -\frac43$. L'angolo appartiene al secondo quadrante. L'angolo acuto con $\tan\theta' = \frac43$ è circa $53.13^\circ$, quindi $\theta \approx 180^\circ - 53.13^\circ = 126.87^\circ$.
:::

Ora possiamo rispondere alla domanda del capitolo. Il sedile della @fig:uci-opening è alla distanza 10 dal centro, sul lato finale di $\theta$. Quindi si trova a $10\sin\theta$ sopra il centro, e a $12 + 10\sin\theta$ sopra il suolo, per ogni angolo $\theta$. Dopo $150^\circ$ l'altezza è $12 + 10 \cdot \frac12 = 17$ m, e dopo $270^\circ$ è $12 - 10 = 2$ m, il punto più basso.

## La pendenza di una retta

Una retta non orizzontale incontra l'asse $x$. Lì forma un angolo con la direzione positiva dell'asse $x$.

::: definition def:uci-inclination (Angolo di inclinazione)
L'**angolo di inclinazione** di una retta è l'angolo $\alpha$ con $0^\circ \le \alpha < 180^\circ$ di cui la direzione positiva dell'asse $x$ deve ruotare in senso antiorario per diventare parallela alla retta. Una retta orizzontale ha angolo di inclinazione $0^\circ$.
:::

::: proposition prop:uci-slope (Pendenza e inclinazione)
Una retta non verticale, con angolo di inclinazione $\alpha$, ha pendenza $m = \tan\alpha$. Una retta verticale ha $\alpha = 90^\circ$ e nessuna pendenza.
:::

::: proof
La retta parallela passante per $O$ ha la stessa pendenza e lo stesso angolo di inclinazione. Il suo lato finale per l'angolo $\alpha$ contiene il punto $P(\alpha) = (\cos\alpha, \sin\alpha)$, e la retta contiene anche $O(0, 0)$. La pendenza della retta per questi due punti è $\frac{\sin\alpha - 0}{\cos\alpha - 0} = \tan\alpha$, purché $\cos\alpha \ne 0$. Per $0^\circ \le \alpha < 180^\circ$ il coseno è 0 solo per $\alpha = 90^\circ$, e allora la retta è l'asse $y$, che è verticale.
:::

La @fig:uci-incline mostra due rette. La retta $y = \frac{x}{2} + 1$ ha pendenza $\frac12$, quindi $\tan\alpha = \frac12$ e $\alpha \approx 26.57^\circ$. La retta $y = -x + 3$ ha pendenza $-1$. L'angolo in $[0^\circ, 180^\circ)$ con tangente $-1$ è $135^\circ$. Una retta decrescente ha angolo di inclinazione ottuso.

::: figure fig:uci-incline {fig=s19-uci-incline width=0.75}
L'angolo di inclinazione di $y = \frac{x}{2} + 1$ è $\alpha \approx 26.57^\circ$, e quello di $y = -x + 3$ è $135^\circ$.
:::

::: example ex:uci-road (Un cartello stradale)
Un cartello stradale indica che una strada sale all'$8\%$: si innalza di 8 m per ogni 100 m di avanzamento orizzontale. La sua pendenza è $0.08$, quindi il suo angolo di inclinazione è l'angolo acuto tale che $\tan\alpha = 0.08$, circa $4.57^\circ$. Una strada a $45^\circ$ salirebbe al $100\%$.
:::

## Un quarto di giro

::: proposition prop:uci-quarter (Un quarto di giro in più)
Per ogni angolo $\theta$, $\cos(\theta + 90^\circ) = -\sin\theta$ e $\sin(\theta + 90^\circ) = \cos\theta$.
:::

::: proof
Il quarto di giro attorno a $O$, in senso antiorario, trasforma il lato finale di $\theta$ nel lato finale di $\theta + 90^\circ$. Quindi trasforma $P(\theta) = (\cos\theta, \sin\theta)$ in $P(\theta + 90^\circ)$. Per la @prop:mov-quarter-turn trasforma $(x, y)$ in $(-y, x)$, quindi $P(\theta + 90^\circ) = (-\sin\theta, \cos\theta)$.
:::

La proposizione fornisce una seconda dimostrazione di un fatto di S14, Capitolo 5: due rette perpendicolari hanno pendenze il cui prodotto è $-1$. Se una retta ha angolo di inclinazione $\alpha$ con $0^\circ < \alpha < 90^\circ$, la retta perpendicolare ha angolo $\alpha + 90^\circ$. La sua pendenza è $\frac{\sin(\alpha + 90^\circ)}{\cos(\alpha + 90^\circ)} = \frac{\cos\alpha}{-\sin\alpha} = -\frac{1}{\tan\alpha}$.

::: pitfall pit:uci-arctan-quadrant (La calcolatrice dà un solo angolo)
Per $Q = (-3, -4)$ si ha $\tan\theta = \frac{-4}{-3} = \frac43$, e il tasto arcotangente di una calcolatrice dà circa $53.13^\circ$. Ma $Q$ appartiene al terzo quadrante, quindi $\theta \approx 180^\circ + 53.13^\circ = 233.13^\circ$. Il valore della tangente non distingue i due quadranti, perché $\tan(180^\circ + \theta) = \tan\theta$. Guarda prima i segni di $x$ e $y$.
:::

::: check chk:uci-coordinates
1. Un punto è alla distanza 6 da $O$ sul lato finale di $240^\circ$. Trova le sue coordinate.
2. Per $Q = (5, -12)$, trova $r$, $\sin\theta$, $\cos\theta$ e $\tan\theta$.
3. Trova l'angolo di inclinazione della retta $y = -\sqrt3\,x + 2$.
:::
