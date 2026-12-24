---
title: "La circonferenza goniometrica"
source: content/S19-trigonometry/05-any-angle/02-uci-unit-circle.md
source_hash: "4d404601"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 il seno di un angolo acuto derivava da un triangolo rettangolo, e il rapporto non dipendeva dalle dimensioni del triangolo. Possiamo quindi prendere il triangolo con ipotenusa 1. Allora il seno è il cateto opposto e il coseno è il cateto adiacente. Se l'ipotenusa è un raggio di una circonferenza con centro $O$, questi due lati sono le coordinate dell'estremo del raggio. Questa idea funziona per ogni angolo.

## La definizione

::: definition def:uci-unit-circle (Circonferenza goniometrica)
La **circonferenza goniometrica** è la circonferenza con centro $O(0, 0)$ e raggio 1. Per la formula della distanza @eq:pyt-distance, è l'insieme dei punti $(x, y)$ tali che $x^2 + y^2 = 1$.
:::

Il lato finale di un angolo $\theta$ in posizione normale è una semiretta da $O$. Incontra la circonferenza goniometrica in un solo punto, che chiamiamo $P(\theta)$.

::: definition def:uci-sin-cos (Seno, coseno e tangente di un angolo qualsiasi)
Sia $P(\theta) = (x, y)$ il punto in cui il lato finale dell'angolo $\theta$ incontra la circonferenza goniometrica. Allora
$$ \cos\theta = x, \qquad \sin\theta = y, \qquad \tan\theta = \frac{y}{x} \quad \text{quando } x \ne 0. $$
Quindi $P(\theta) = (\cos\theta, \sin\theta)$. Quando $x = 0$, la tangente di $\theta$ non è definita.
:::

Il **coseno** di $\theta$ è la prima coordinata di $P(\theta)$, e il **seno** è la seconda. La **tangente** è il loro quoziente, $\tan\theta = \frac{\sin\theta}{\cos\theta}$. La @fig:uci-unit-circle mostra il punto per $\theta = 140^\circ$. La sua prima coordinata è negativa, quindi $\cos 140^\circ < 0$, e la sua seconda coordinata è positiva, quindi $\sin 140^\circ > 0$.

::: figure fig:uci-unit-circle {fig=s19-uci-unit-circle width=0.55}
Il punto $P(\theta)$ sulla circonferenza goniometrica per $\theta = 140^\circ$. Le sue coordinate sono $\cos\theta$ e $\sin\theta$.
:::

## La vecchia definizione e quella nuova

Una nuova definizione deve coincidere con la vecchia dove entrambe si applicano. Per un angolo acuto è così.

::: proposition prop:uci-agree (Concordanza con il triangolo rettangolo)
Sia $0^\circ < \theta < 90^\circ$. Allora $\sin\theta$, $\cos\theta$ e $\tan\theta$ della @def:uci-sin-cos sono i rapporti della @def:rtt-trig per l'angolo acuto $\theta$.
:::

::: proof
Il punto $P(\theta) = (x, y)$ appartiene al primo quadrante, quindi $x > 0$ e $y > 0$. Sia $Q = (x, 0)$. Il triangolo $OQP$ ha un angolo retto in $Q$, l'ipotenusa $OP = 1$ e l'angolo $\theta$ in $O$. Il suo cateto opposto a $\theta$ è $QP = y$, e il suo cateto adiacente a $\theta$ è $OQ = x$. Per il Capitolo 1, il seno di $\theta$ è $\frac{y}{1} = y$, il coseno è $\frac{x}{1} = x$ e la tangente è $\frac{y}{x}$. Questi sono i valori della @def:uci-sin-cos.
:::

Per gli angoli compresi tra $0^\circ$ e $180^\circ$, la definizione coincide anche con quella del Capitolo 4, che usava le coordinate di un punto sul lato finale nello stesso modo. Da ora in poi c'è un solo seno, un solo coseno e una sola tangente, definiti per tutti gli angoli. Una calcolatrice calcola questi valori per ogni angolo: prova $\sin 140^\circ \approx 0.643$ e $\cos 140^\circ \approx -0.766$.

## Valori sugli assi e tra essi

I quattro angoli quadrantali danno punti sugli assi, e possiamo leggere i loro valori dalla figura:

| $\theta$ | $0^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ |
|---|---|---|---|---|
| $P(\theta)$ | $(1, 0)$ | $(0, 1)$ | $(-1, 0)$ | $(0, -1)$ |
| $\cos\theta$ | 1 | 0 | $-1$ | 0 |
| $\sin\theta$ | 0 | 1 | 0 | $-1$ |
| $\tan\theta$ | 0 | non definita | 0 | non definita |

::: proposition prop:uci-bounds (Limiti e periodi)
Per ogni angolo $\theta$:

(a) $-1 \le \sin\theta \le 1$ e $-1 \le \cos\theta \le 1$;

(b) $\sin(\theta + k \cdot 360^\circ) = \sin\theta$ e $\cos(\theta + k \cdot 360^\circ) = \cos\theta$ per ogni intero $k$, e lo stesso vale per la tangente dove è definita.
:::

::: proof
(a) Il punto $(\cos\theta, \sin\theta)$ appartiene alla circonferenza goniometrica, quindi $\cos^2\theta + \sin^2\theta = 1$. Un quadrato non è mai negativo, quindi $\sin^2\theta \le 1$, e $-1 \le \sin\theta \le 1$. Lo stesso ragionamento vale per il coseno.

(b) Gli angoli $\theta$ e $\theta + k \cdot 360^\circ$ sono coterminali per la @prop:uci-coterminal. Hanno lo stesso lato finale, quindi danno lo stesso punto $P$ e le stesse coordinate.
:::

L'equazione $\cos^2\theta + \sin^2\theta = 1$ della dimostrazione vale per ogni angolo. Il Capitolo 8 parte da qui.

## Segni nei quattro quadranti

Il segno di $\cos\theta$ è il segno della prima coordinata di $P(\theta)$, e il segno di $\sin\theta$ è il segno della seconda. La tangente è positiva quando le due coordinate hanno lo stesso segno. La @fig:uci-signs raccoglie i segni.

::: figure fig:uci-signs {fig=s19-uci-signs width=0.5}
I segni del seno, del coseno e della tangente nei quattro quadranti. Nel primo quadrante tutti e tre sono positivi. In ciascuno degli altri quadranti esattamente uno è positivo.
:::

::: example ex:uci-signs (Lettura dei segni)
(a) $250^\circ$ appartiene al terzo quadrante, quindi $\sin 250^\circ < 0$, $\cos 250^\circ < 0$ e $\tan 250^\circ > 0$.

(b) Se $\sin\theta > 0$ e $\tan\theta < 0$, allora $\theta$ appartiene al secondo quadrante: il seno è positivo nel primo e nel secondo quadrante, e tra questi due, la tangente è negativa solo nel secondo.
:::

::: example ex:uci-wheel (L'altezza del sedile)
Metti il centro $C$ della ruota panoramica della @fig:uci-opening nell'origine, con il sedile $A$ sull'asse $x$ positivo. La ruota ha raggio 10, quindi il sedile si muove sulla circonferenza di raggio 10. Dopo una rotazione di $\theta$, il sedile si trova sul lato finale di $\theta$, alla distanza 10 da $C$. Nella Sezione 4 dimostreremo che si trova nel punto $(10\cos\theta, 10\sin\theta)$. Quindi la sua altezza sopra il suolo è $12 + 10\sin\theta$. Per $\theta = 210^\circ$ una calcolatrice dà $\sin 210^\circ = -0.5$ e l'altezza $12 - 5 = 7$ m.
:::

::: pitfall pit:uci-tan-ninety (La tangente di 90 gradi)
$P(90^\circ) = (0, 1)$, e il rapporto $\frac{1}{0}$ non ha valore. Quindi $\tan 90^\circ$ non esiste, così come non esiste $\tan 270^\circ$ né la tangente di alcun angolo coterminale con essi. Una calcolatrice mostra un errore per $\tan 90$. Non significa che la tangente sia «infinita»: lì non ha valore.
:::

::: check chk:uci-unit-circle
1. Trova $\sin\theta$, $\cos\theta$ e $\tan\theta$ per $\theta = 180^\circ$, $-90^\circ$ e $450^\circ$.
2. In quale quadrante: $\cos\theta < 0$ e $\tan\theta > 0$?
3. Il punto $\left(-\frac{5}{13}, -\frac{12}{13}\right)$ è $P(\theta)$. Verifica che appartiene alla circonferenza goniometrica, e trova $\sin\theta$, $\cos\theta$ e $\tan\theta$.
:::
