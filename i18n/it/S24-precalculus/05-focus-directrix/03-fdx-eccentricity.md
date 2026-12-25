---
title: "Un'unica definizione per tutte e tre le curve"
source: content/S24-precalculus/05-focus-directrix/03-fdx-eccentricity.md
source_hash: "9822b252"
translator: agent
reviewed_by: ""
---

La parabola è l'insieme dei punti equidistanti da un fuoco e da una direttrice. E se le due distanze non sono uguali ma sono in un rapporto fisso? Un punto che dista dal fuoco il doppio di quanto dista dalla retta, oppure la metà, descrive un'altra curva. Questa sezione mostra che le curve che si ottengono sono le ellissi e le iperboli del Capitolo 4, quindi un'unica definizione copre tutte e tre le coniche.

## Il rapporto $e$

::: definition def:fdx-conic (Conica mediante fuoco e direttrice)
Siano $F$ un punto, $\ell$ una retta che non passa per $F$ ed $e > 0$ un numero. La conica con fuoco $F$, direttrice $\ell$ ed **eccentricità** $e$ è l'insieme dei punti $P$ tali che
$$ PF = e \cdot d(P, \ell). $$
:::

Per $e = 1$ si ottiene la parabola della @def:fdx-parabola. Per $e = \frac{1}{2}$, ogni punto dista da $F$ la metà di quanto dista da $\ell$, quindi la curva resta vicina a $F$. Per $e = 2$, ogni punto dista da $F$ il doppio di quanto dista da $\ell$, e la curva può avvicinarsi a $\ell$ restando ancora lontana da $F$. La @fig:fdx-family mostra quattro curve con lo stesso fuoco e la stessa direttrice.

::: figure fig:fdx-family {fig=s24-fdx-family width=0.6}
Le coniche con fuoco $F = (0, 0)$, direttrice $\ell$ data da $x = -1$ ed eccentricità $0.5$, $0.8$, $1$ e $1.5$. Le prime due sono ellissi, la terza è una parabola e l'ultima è il ramo più vicino di un'iperbole.
:::

::: theorem thm:fdx-eccentricity (I tre tipi di conica)
La conica di eccentricità $e$ è un'ellisse se $e < 1$, una parabola se $e = 1$ e un'iperbole se $e > 1$. Per $e \neq 1$, il punto $F$ è uno dei fuochi ed $e = \frac{c}{a}$, dove $a$ è la metà della distanza tra i vertici e $c$ è la distanza dal centro a un fuoco.
:::

::: proof
Ruota e trasla il piano in modo che $F = (0, 0)$ e $\ell$ sia la retta $x = -p$ con $p > 0$; questo non cambia le distanze. Per $P = (x, y)$, $PF = \sqrt{x^2 + y^2}$ e $d(P, \ell) = |x + p|$, e poiché nessuno dei due membri è negativo, la condizione è equivalente al suo quadrato:
$$ x^2 + y^2 = e^2(x + p)^2, \qquad\text{cioè}\qquad (1 - e^2)x^2 - 2e^2px + y^2 = e^2p^2. $$
Se $e = 1$, si ottiene $y^2 = 2px + p^2$, una parabola. Siano $e \neq 1$ e $x_0 = \frac{e^2p}{1 - e^2}$. [[completing-the-square|Completando il quadrato]] in $x$ si ha
$$ (1 - e^2)(x - x_0)^2 + y^2 = e^2p^2 + \frac{e^4p^2}{1 - e^2} = \frac{e^2p^2}{1 - e^2}. $$
Se $e < 1$, entrambi i coefficienti a sinistra e il secondo membro sono positivi. Dividiamo per il secondo membro:
$$ \frac{(x - x_0)^2}{a^2} + \frac{y^2}{b^2} = 1, \qquad a = \frac{ep}{1 - e^2}, \quad b = \frac{ep}{\sqrt{1 - e^2}}. $$
Questa è un'ellisse con centro $(x_0, 0)$. Poiché $a^2 - b^2 = \frac{e^2p^2}{(1 - e^2)^2}\left(1 - (1 - e^2)\right) = \frac{e^4p^2}{(1 - e^2)^2}$, i suoi fuochi si trovano alla distanza $c = \frac{e^2p}{1 - e^2} = x_0$ dal centro. Quindi il fuoco sinistro è $(x_0 - c, 0) = (0, 0) = F$, e $\frac{c}{a} = e$.

Se $e > 1$, allora $1 - e^2 < 0$ e $x_0 = -\frac{e^2p}{e^2 - 1}$ è negativo. Moltiplichiamo per $-1$ e dividiamo:
$$ \frac{(x - x_0)^2}{a^2} - \frac{y^2}{b^2} = 1, \qquad a = \frac{ep}{e^2 - 1}, \quad b = \frac{ep}{\sqrt{e^2 - 1}}. $$
Questa è un'iperbole di centro $(x_0, 0)$. Qui $a^2 + b^2 = \frac{e^2p^2}{(e^2 - 1)^2}\left(1 + (e^2 - 1)\right)$, quindi $c = \frac{e^2p}{e^2 - 1} = -x_0$. Il fuoco destro è $(x_0 + c, 0) = F$ e di nuovo $\frac{c}{a} = e$.
:::

Le curve del Capitolo 4 erano definite mediante due fuochi, e le equazioni nella dimostrazione sono proprio quelle del @thm:con-ellipse-equation e del @thm:con-hyperbola-equation, traslate in modo che il centro sia $(x_0, 0)$. Quindi le coniche definite mediante fuoco e direttrice sono le stesse curve. La dimostrazione spiega anche il nome del numero $e$. Per un'ellisse, $e = \frac{c}{a}$ misura quanto i fuochi sono scostati dal centro: una circonferenza ha i fuochi nel centro, $c = 0$, e un valore di $e$ vicino a 0 corrisponde a un'ellisse quasi circolare.

::: example ex:fdx-half (Un'ellisse da $e = \frac{1}{2}$)
Prendi $F = (0, 0)$, la direttrice $x = -3$ ed $e = \frac{1}{2}$. La condizione è $x^2 + y^2 = \frac{1}{4}(x + 3)^2$. Moltiplica per 4: $4x^2 + 4y^2 = x^2 + 6x + 9$, quindi $3x^2 - 6x + 4y^2 = 9$. Completa il quadrato: $3(x - 1)^2 + 4y^2 = 12$, cioè
$$ \frac{(x - 1)^2}{4} + \frac{y^2}{3} = 1. $$
Quindi $a = 2$, $b = \sqrt{3}$ e $c = \sqrt{4 - 3} = 1$. Il centro è $(1, 0)$, i fuochi sono $(0, 0)$ e $(2, 0)$, e $\frac{c}{a} = \frac{1}{2} = e$, come afferma il @thm:fdx-eccentricity.
:::

::: pitfall pit:fdx-ratio (Un rapporto, non una differenza)
L'eccentricità confronta le due distanze mediante un rapporto: $PF = e \cdot d(P, \ell)$, quindi $e = \frac{PF}{d(P, \ell)}$ per ogni punto della curva. Una curva con $PF - d(P, \ell)$ costante è un'altra curva, e solo per il valore 0 si tratta di una conica.
:::

## L'eccentricità determina la forma

Il Capitolo 4 ha mostrato che tutte le parabole sono simili (@prop:con-parabolas-similar), mentre le ellissi hanno molte forme diverse. L'eccentricità spiega entrambi i fatti.

::: proposition prop:fdx-same-shape (Stessa eccentricità, stessa forma)
Due coniche con la stessa eccentricità sono figure simili.
:::

::: proof
Traslada ogni conica in modo che il fuoco sia $(0, 0)$ e la direttrice sia $x = -p$, ciascuna con il suo $p > 0$. Diventa allora la curva $x^2 + y^2 = e^2(x + p)^2$. L'omotetia $(x, y) \mapsto (kx, ky)$ con $k > 0$ la trasforma in $X^2 + Y^2 = e^2(X + kp)^2$, poiché ogni termine si moltiplica per $k^2$. Quindi la conica con $e$ e $p$ è un'omotetia della conica con $e$ e $1$, di fattore $p$. Due coniche con lo stesso $e$ sono entrambe omotetiche della stessa curva.
:::

Tutte le parabole hanno $e = 1$, quindi sono tutte simili: è di nuovo la @prop:con-parabolas-similar. La @sec:fdx-ellipse-hyperbola mostra il viceversa: l'eccentricità si può leggere dalla forma, come il rapporto $\frac{b}{a}$.

## Uno sguardo in avanti: un'unica equazione in forma polare

La dimostrazione dà anche l'equazione della conica in termini della distanza $r = PF$ e dell'angolo $\theta$ dall'asse $x$ positivo a $FP$. Allora $x = r\cos\theta$, e la condizione $r = e(x + p)$ diventa $r = e(r\cos\theta + p)$. Risolvi rispetto a $r$:
$$ r = \frac{ep}{1 - e\cos\theta}. $$
Un'unica equazione dà l'ellisse, la parabola e l'iperbole, a seconda di $e$. Per $e < 1$ il denominatore non è mai 0 e $r$ resta limitato; per $e \geq 1$ il denominatore arriva a 0 e la curva si allontana senza limite. È così che è stata disegnata la @fig:fdx-family, e il Capitolo 7 riprenderà il ragionamento con le coordinate polari.

::: check chk:fdx-eccentricity
1. Trova la conica con fuoco $(0, 0)$, direttrice $x = -1$ ed $e = 1$, e di' che tipo è.
2. Trova la conica con fuoco $(0, 0)$, direttrice $x = -4$ ed $e = \frac{1}{2}$, il suo centro e l'altro fuoco.
3. Una conica ha $PF = 3\,d(P, \ell)$ per tutti i suoi punti. Che tipo è?
4. Due ellissi hanno eccentricità 0.6, e la distanza dal fuoco alla direttrice è 2 per una e 5 per l'altra. Che relazione c'è tra loro?
:::
