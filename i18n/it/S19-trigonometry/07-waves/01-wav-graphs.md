---
title: "I grafici del seno e del coseno"
source: content/S19-trigonometry/07-waves/01-wav-graphs.md
source_hash: "c9d6fe0e"
translator: agent
reviewed_by: ""
---

In questa sezione disegniamo i grafici del seno e del coseno e dimostriamo ciò che mostrano: le onde si ripetono, e assumono tutti i valori da $-1$ a 1.

## Dalla circonferenza al grafico

Al numero $t$ corrisponde il punto $P(t) = (\cos t, \sin t)$ sulla circonferenza goniometrica. Quando $t$ cresce da 0 a $2\pi$, il punto percorre un giro completo della circonferenza, in senso antiorario a partire da $(1, 0)$. La sua altezza $\sin t$ va da 0 fino a 1 per $t = \frac{\pi}{2}$, scende passando per 0 in $t = \pi$ fino a $-1$ in $t = \frac{3\pi}{2}$, e torna a 0 per $t = 2\pi$. Per disegnare il grafico di $y = \sin x$ srotoliamo la circonferenza: riportiamo l'arco $t$ sull'asse $x$ e conserviamo l'altezza, come nella @fig:wav-unwrap.

::: figure fig:wav-unwrap {fig=s19-wav-unwrap width=0.95}
Il punto $P(t)$ sulla circonferenza goniometrica e il punto $(t, \sin t)$ del grafico sono alla stessa altezza.
:::

I valori esatti del Capitolo 2 danno alcuni punti del grafico. In radianti:

| $x$ | 0 | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{6}$ | $\pi$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\sin x$ | 0 | 0.5 | 0.71 | 0.87 | 1 | 0.87 | 0.71 | 0.5 | 0 |
| $\cos x$ | 1 | 0.87 | 0.71 | 0.5 | 0 | $-0.5$ | $-0.71$ | $-0.87$ | $-1$ |

Per $\pi < x < 2\pi$ la regola $\sin(\pi + t) = -\sin t$ della @prop:rad-symmetry dà gli stessi valori con il segno opposto. Per la @prop:rad-repeat, i valori si ripetono dopo $2\pi$, verso destra e verso sinistra. La @fig:wav-sine mostra il grafico per $-2\pi \le x \le 2\pi$.

::: figure fig:wav-sine {fig=s19-wav-sine width=0.95}
Il grafico di $y = \sin x$. Si ripete dopo ogni intervallo di lunghezza $2\pi$.
:::

## Funzioni periodiche

::: definition def:wav-periodic (Funzione periodica)
Siano $f$ una funzione e $p > 0$ un numero. Supponiamo che per ogni $x$ del dominio di $f$ i numeri $x + p$ e $x - p$ appartengano al dominio e che $f(x + p) = f(x)$. Allora $f$ è una **funzione periodica**, e $p$ è un periodo di $f$. Se $f$ ha un più piccolo periodo positivo, lo chiamiamo il **periodo** di $f$.
:::

Se $p$ è un periodo di $f$, allora $f(x + 2p) = f(x + p) = f(x)$. Quindi anche $2p$, $3p$ e ogni multiplo intero di $p$ sono periodi. Una funzione periodica ha dunque molti periodi, e «il periodo» indica il più piccolo. Una funzione costante è periodica, e ogni $p > 0$ è un suo periodo. Non ha un periodo più piccolo degli altri, quindi non ha un periodo nel nostro senso.

::: theorem thm:wav-period (Il periodo del seno e del coseno)
Il seno e il coseno sono funzioni periodiche, e il periodo di ciascuna è $2\pi$.
:::

::: proof
Per la @prop:rad-repeat, $2\pi$ è un periodo di entrambe le funzioni. Sia $p > 0$ un periodo del seno. Allora $\sin\left(\frac{\pi}{2} + p\right) = \sin\frac{\pi}{2} = 1$. L'unico punto della circonferenza goniometrica ad altezza 1 è $(0, 1)$. Quindi $P\left(\frac{\pi}{2} + p\right) = P\left(\frac{\pi}{2}\right)$, e i due angoli sono coterminali. Per la @prop:uci-coterminal, scritta in radianti, $p = 2k\pi$ con $k$ intero. Poiché $p > 0$, si ha $k \ge 1$ e $p \ge 2\pi$.

Per il coseno, sia $p > 0$ un periodo. Allora $\cos p = \cos 0 = 1$. L'unico punto della circonferenza goniometrica con $x = 1$ è $(1, 0)$, quindi $P(p) = P(0)$ e di nuovo $p = 2k\pi$ con $k \ge 1$.
:::

## Valori, zeri e valore massimo

::: proposition prop:wav-range (Il seno e il coseno assumono tutti i valori da $-1$ a 1)
Per ogni numero $c$ con $-1 \le c \le 1$ esistono un numero $t$ con $-\frac{\pi}{2} \le t \le \frac{\pi}{2}$ e $\sin t = c$, e un numero $s$ con $0 \le s \le \pi$ e $\cos s = c$.
:::

::: proof
Sia $Q = \left(\sqrt{1 - c^2}, c\right)$. Per la formula della distanza, $OQ = \sqrt{1 - c^2 + c^2} = 1$, quindi $Q$ sta sulla circonferenza goniometrica. La sua prima coordinata non è negativa, quindi $Q$ sta sulla metà destra della circonferenza, da $(0, -1)$ a $(0, 1)$. L'arco da $(1, 0)$ a $Q$ è lungo al massimo $\frac{\pi}{2}$. Lo percorriamo in senso antiorario se $c \ge 0$ e in senso orario se $c < 0$. Otteniamo così un numero $t$ con $|t| \le \frac{\pi}{2}$ e $P(t) = Q$, quindi $\sin t = c$. Per il coseno usiamo il punto $\left(c, \sqrt{1 - c^2}\right)$ sulla metà superiore della circonferenza, che è $P(s)$ per un certo $s$ con $0 \le s \le \pi$.
:::

Per la @prop:uci-bounds i valori non escono mai da $[-1, 1]$. Quindi l'insieme dei valori del seno è l'intervallo $[-1, 1]$, e lo stesso vale per il coseno.

::: proposition prop:wav-zeros (Zeri e valori estremi)
Sia $k$ un intero qualsiasi.

(a) $\sin x = 0$ esattamente quando $x = k\pi$, e $\cos x = 0$ esattamente quando $x = \frac{\pi}{2} + k\pi$.

(b) $\sin x = 1$ esattamente quando $x = \frac{\pi}{2} + 2k\pi$, e $\sin x = -1$ esattamente quando $x = -\frac{\pi}{2} + 2k\pi$.

(c) $\cos x = 1$ esattamente quando $x = 2k\pi$, e $\cos x = -1$ esattamente quando $x = \pi + 2k\pi$.
:::

::: proof
(a) $\sin x = 0$ esattamente quando $P(x)$ sta sull'asse $x$, cioè quando $P(x) = (1, 0)$ oppure $P(x) = (-1, 0)$. Questi sono i punti degli angoli $2k\pi$ e $\pi + 2k\pi$, che insieme formano i multipli di $\pi$. Il coseno vale 0 nei punti $(0, \pm 1)$ degli angoli $\frac{\pi}{2} + 2k\pi$ e $-\frac{\pi}{2} + 2k\pi$, che insieme sono $\frac{\pi}{2} + k\pi$. Le parti (b) e (c) riguardano i quattro punti $(0, 1)$, $(0, -1)$, $(1, 0)$ e $(-1, 0)$, ciascuno con i suoi angoli coterminali.
:::

## Dove il seno cresce

::: proposition prop:wav-increasing (Il seno cresce da $-\frac{\pi}{2}$ a $\frac{\pi}{2}$)
Se $-\frac{\pi}{2} \le a < b \le \frac{\pi}{2}$, allora $\sin a < \sin b$.
:::

::: proof
Sia dapprima $0 \le a < b \le \frac{\pi}{2}$. Se $0 < a$ e $b < \frac{\pi}{2}$, entrambi sono angoli acuti, e la @prop:rtt-increasing dà $\sin a < \sin b$. Se $a = 0$, allora $\sin a = 0 < \sin b$, perché $P(b)$ sta sopra l'asse $x$. Se $b = \frac{\pi}{2}$, allora $\sin b = 1$ e $\sin a < 1$ per la @prop:wav-zeros. Quindi il seno cresce in $\left[0, \frac{\pi}{2}\right]$.

Sia ora $-\frac{\pi}{2} \le a < b \le 0$. Allora $0 \le -b < -a \le \frac{\pi}{2}$, quindi $\sin(-b) < \sin(-a)$. Il seno è dispari per la @prop:rad-symmetry, quindi $-\sin b < -\sin a$ e $\sin a < \sin b$. Infine, se $a < 0 < b$, allora $\sin a < 0 < \sin b$.
:::

Per la regola $\sin(\pi - x) = \sin x$, il grafico in $\left[\frac{\pi}{2}, \frac{3\pi}{2}\right]$ è l'immagine del grafico in $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ riflessa rispetto alla retta $x = \frac{\pi}{2}$. Quindi lì il seno decresce da 1 a $-1$. In un periodo il seno sale per mezzo periodo e scende per mezzo periodo.

## Il grafico del coseno

Per la regola (e) della @prop:rad-symmetry, $\cos x = \sin\left(x + \frac{\pi}{2}\right)$ per ogni $x$. Questa espressione è $\sin(x - h)$ con $h = -\frac{\pi}{2}$. Per il @thm:tr-horizontal, il grafico del coseno è il grafico del seno spostato di $\frac{\pi}{2}$ verso sinistra, come nella @fig:wav-cosine. I due grafici hanno quindi la stessa forma. Tutto ciò che abbiamo dimostrato per il seno si trasferisce al coseno: il coseno decresce da 1 a $-1$ in $[0, \pi]$ e cresce in $[\pi, 2\pi]$.

::: figure fig:wav-cosine {fig=s19-wav-cosine width=0.95}
Il grafico di $y = \cos x$ (linea continua) è il grafico di $y = \sin x$ (linea tratteggiata) spostato di $\frac{\pi}{2}$ verso sinistra.
:::

Il seno è dispari e il coseno è pari. Quindi per il @thm:eo-odd-graph il grafico del seno è simmetrico rispetto all'origine, e per il @thm:eo-even-graph il grafico del coseno è simmetrico rispetto all'asse $y$.

::: example ex:wav-compare (Confrontare senza calcolatrice)
Qual è maggiore, $\sin 1$ o $\sin 1.5$? Qual è maggiore, $\cos 2$ o $\cos 3$?

Sia 1 sia 1.5 stanno in $\left[0, \frac{\pi}{2}\right]$, dove il seno cresce. Quindi $\sin 1 < \sin 1.5$. Sia 2 sia 3 stanno in $[0, \pi]$, dove il coseno decresce. Quindi $\cos 2 > \cos 3$. La calcolatrice dà $0.841 < 0.997$ e $-0.416 > -0.990$.
:::

::: pitfall pit:wav-degrees (Gradi sull'asse)
Puoi disegnare $y = \sin x$ con $x$ in gradi, e l'onda ha il periodo $360$. Ma allora un'unità sull'asse $x$ è $\frac{1}{360}$ di giro, e l'onda è piatta e lunga. Con i radianti la pendenza del grafico nell'origine è 1, come suggerisce il @thm:rad-squeeze. In questo libro l'asse $x$ di un grafico trigonometrico è in radianti, a meno che non compaia il segno $^\circ$.
:::

::: check chk:wav-graphs
1. Trova tutti gli $x$ con $\sin x = 0$ e $0 \le x \le 4\pi$, e tutti gli $x$ con $\cos x = -1$ e $-2\pi \le x \le 2\pi$.
2. In quali intervalli di $[0, 2\pi]$ il coseno cresce? Dove è positivo?
3. $\frac{\pi}{2}$ è un periodo del seno? Motiva la risposta con un solo valore di $x$.
:::
