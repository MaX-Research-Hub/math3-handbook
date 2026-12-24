---
title: "Seno e coseno di un numero reale"
source: content/S19-trigonometry/06-radians/03-rad-real.md
source_hash: "e0e3e613"
translator: agent
reviewed_by: ""
---

Ogni numero reale è la misura in radianti di un unico angolo in posizione normale, con il suo verso e il suo numero di giri. Quindi il seno e il coseno del Capitolo 5 diventano funzioni di numeri reali. In questa sezione descriviamo queste funzioni e scriviamo le regole del Capitolo 5 in radianti.

## Avvolgere la retta dei numeri

Prendi la retta verticale $x = 1$, che tocca la circonferenza goniometrica in $A = (1, 0)$, e mettici sopra una retta dei numeri con 0 in $A$. Avvolgi la retta attorno alla circonferenza, come un filo attorno a un rocchetto, come nella @fig:rad-wrap. La semiretta positiva si avvolge in senso antiorario e quella negativa in senso orario. Il numero $t$ va nel punto $P(t)$ alla distanza $|t|$ da $A$ lungo la circonferenza. Per la @def:rad-radian, questo è il punto dell'angolo $t$ in radianti.

::: figure fig:rad-wrap {fig=s19-rad-wrap width=0.45}
La retta dei numeri $x = 1$ avvolta attorno alla circonferenza goniometrica. I numeri 1, 2 e 3 vanno rispettivamente nel primo, nel secondo e ancora nel secondo quadrante. Il numero $-1$ va nel quarto quadrante.
:::

La circonferenza ha lunghezza $2\pi \approx 6.28$. Quindi i numeri $t$ e $t + 2\pi$ vanno nello stesso punto. Il numero 3 va poco prima di $(-1, 0)$, che è il punto di $\pi \approx 3.14$.

::: definition def:rad-trig (Le funzioni goniometriche)
Per ogni numero reale $t$, sia $P(t)$ il punto della circonferenza goniometrica corrispondente all'angolo $t$ in radianti. Le sue coordinate sono $\cos t$ e $\sin t$:
$$ P(t) = (\cos t, \sin t) . $$
Dove $\cos t \ne 0$, poniamo $\tan t = \frac{\sin t}{\cos t}$. Il seno, il coseno e la tangente, come funzioni di un numero reale, sono le **funzioni goniometriche**.
:::

Il seno e il coseno sono definiti per ogni numero reale. Il coseno è 0 esattamente nei punti $(0, 1)$ e $(0, -1)$, cioè per $t = \frac{\pi}{2} + k\pi$ con $k$ intero. Quindi il dominio della tangente è l'insieme di tutti i numeri reali eccetto $\frac{\pi}{2} + k\pi$. Per la @prop:uci-bounds, il seno e il coseno assumono valori da $-1$ a 1.

::: example ex:rad-values (Valori esatti)
(a) $\frac{5\pi}{6}$ è $150^\circ$, con angolo di riferimento $\frac{\pi}{6}$ nel secondo quadrante. Quindi $\sin\frac{5\pi}{6} = \frac12$ e $\cos\frac{5\pi}{6} = -\frac{\sqrt3}{2}$.

(b) $-\frac{\pi}{4}$ sta nel quarto quadrante, quindi $\cos\left(-\frac{\pi}{4}\right) = \frac{\sqrt2}{2}$ e $\tan\left(-\frac{\pi}{4}\right) = -1$.

(c) $7\pi = \pi + 3 \cdot 2\pi$, quindi $P(7\pi) = P(\pi) = (-1, 0)$. Allora $\sin 7\pi = 0$, $\cos 7\pi = -1$ e $\tan 7\pi = 0$.
:::

## Le regole in radianti

In radianti un giro completo è $2\pi$, mezzo giro è $\pi$ e un quarto di giro è $\frac{\pi}{2}$. Con questi valori le regole del Capitolo 5 si scrivono come segue.

::: proposition prop:rad-repeat (Ripetizione)
Per ogni numero reale $t$ e ogni intero $k$,
$$ \sin(t + 2k\pi) = \sin t, \qquad \cos(t + 2k\pi) = \cos t , $$
e $\tan(t + k\pi) = \tan t$ dove $\tan t$ è definita.
:::

::: proof
Gli angoli $t$ e $t + 2k\pi$ differiscono di $k$ giri completi. Quindi sono coterminali e hanno lo stesso punto sulla circonferenza goniometrica. Per la tangente, $\tan(t + \pi) = \tan t$ per la regola su $180^\circ + \theta$ del @thm:uci-symmetry. Usala $|k|$ volte, in avanti o all'indietro.
:::

::: proposition prop:rad-symmetry (Simmetrie in radianti)
Per ogni numero reale $t$:

(a) $\sin(-t) = -\sin t$ e $\cos(-t) = \cos t$;

(b) $\sin(\pi - t) = \sin t$ e $\cos(\pi - t) = -\cos t$;

(c) $\sin(\pi + t) = -\sin t$ e $\cos(\pi + t) = -\cos t$;

(d) $\sin\left(\frac{\pi}{2} - t\right) = \cos t$ e $\cos\left(\frac{\pi}{2} - t\right) = \sin t$;

(e) $\sin\left(t + \frac{\pi}{2}\right) = \cos t$ e $\cos\left(t + \frac{\pi}{2}\right) = -\sin t$.
:::

::: proof
Le regole da (a) a (d) sono le regole del @thm:uci-symmetry, e la regola (e) è la @prop:uci-quarter, con $180^\circ = \pi$ e $90^\circ = \frac{\pi}{2}$.
:::

La regola (a) dice che il seno è una funzione dispari (@def:eo-odd) e il coseno è una funzione pari (@def:eo-even). Il loro dominio, l'insieme di tutti i numeri reali, è simmetrico. Il Capitolo 7 mostra questi fatti sui grafici.

::: proposition prop:rad-turn (Una rotazione sposta i punti lungo la circonferenza)
La rotazione attorno a $O$ di angolo $\varphi$ porta il punto $P(t)$ nel punto $P(t + \varphi)$, per tutti i numeri reali $t$ e $\varphi$.
:::

::: proof
Un punto che parte da $A = (1, 0)$ si ferma in $P(t)$ dopo una rotazione di angolo $t$. La rotazione di angolo $\varphi$ porta $A$ in $P(\varphi)$. Esegui le due rotazioni una dopo l'altra: prima di angolo $\varphi$, poi di angolo $t$. Il punto che parte da $A$ va in $P(\varphi)$ e poi percorre un ulteriore tratto di lunghezza $t$ lungo la circonferenza, con il segno di $t$. In tutto, percorre la distanza orientata $\varphi + t$, quindi si ferma in $P(t + \varphi)$. Le rotazioni attorno a uno stesso centro commutano, quindi l'ordine delle due rotazioni non conta.
:::

## Valori con la calcolatrice

In modalità radianti una calcolatrice dà $\sin 1 \approx 0.841$ e $\cos 1 \approx 0.540$. L'angolo 1 sta nel primo quadrante, poiché $0 < 1 < \frac{\pi}{2} \approx 1.571$, quindi entrambi i valori sono positivi. Prima di usare una calcolatrice, trova il quadrante: ti dice i segni.

::: example ex:rad-order (Qual è il più grande?)
Metti in ordine $\sin 1$, $\sin 2$ e $\sin 3$ senza calcolatrice.

Per la regola (b), $\sin 2 = \sin(\pi - 2)$ e $\sin 3 = \sin(\pi - 3)$, dove $\pi - 2 \approx 1.14$ e $\pi - 3 \approx 0.14$. I tre numeri 0.14, 1 e 1.14 stanno tra 0 e $\frac{\pi}{2}$. Lì il seno cresce, per la @prop:rtt-increasing. Quindi $\sin 3 < \sin 1 < \sin 2$. Una calcolatrice dà $0.141 < 0.841 < 0.909$.
:::

::: pitfall pit:rad-pi-180 (Il numero $\pi$ non è 180)
L'angolo $\pi$ è mezzo giro, e mezzo giro è $180^\circ$. Ma il numero $\pi$ vale circa 3.14, non 180. Quindi $\sin\pi = \sin 180^\circ = 0$, ma $\sin 180$, il seno di 180 radianti, vale circa $-0.801$. Scrivi «$\pi = 180^\circ$» solo con il simbolo dei gradi.
:::

::: check chk:rad-real
1. Trova i valori esatti: $\sin\frac{4\pi}{3}$, $\cos\frac{7\pi}{4}$, $\tan\left(-\frac{\pi}{6}\right)$, $\cos 5\pi$.
2. In quale quadrante sta $P(4)$? Indica i segni di $\sin 4$, $\cos 4$ e $\tan 4$.
3. Semplifica $\sin(t + 4\pi) + \sin(-t)$ e $\cos(\pi - t) + \cos t$.
:::
