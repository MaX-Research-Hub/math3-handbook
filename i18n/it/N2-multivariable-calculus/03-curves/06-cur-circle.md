---
title: La lunghezza della circonferenza
source: content/N2-multivariable-calculus/03-curves/06-cur-circle.md
source_hash: "78f9f3c8"
translator: agent
reviewed_by: ""
---

N1 ha definito il seno e il coseno tramite serie di potenze (@def:sin, @def:cos), e il numero $\pi$ come doppio del primo zero positivo del coseno (@def:pi). A scuola, $\pi$ è il rapporto tra la lunghezza di una circonferenza e il suo diametro, e un angolo in radianti è una lunghezza d'arco. N1 ha promesso che le due visioni coincidono. Con la lunghezza d'arco possiamo ora dimostrarlo.

::: proposition prop:circle-arc-length (Lunghezza d'arco sulla circonferenza unitaria)
Per $0 \le \theta \le 2\pi$, l'arco della circonferenza unitaria $\mathbf{c}(t) = (\cos t, \sin t)$, $0 \le t \le \theta$, da $(1, 0)$ a $(\cos\theta, \sin\theta)$ ha lunghezza $\theta$. In particolare, la circonferenza unitaria è lunga $2\pi$.
:::

::: proof
Per il @thm:sin-cos-derivatives la velocità è $\mathbf{c}'(t) = (-\sin t, \cos t)$, e per la @prop:sin-sq-add-cos-sq la sua norma è $\sqrt{\sin^2 t + \cos^2 t} = 1$. La curva è di classe $C^1$, quindi il @thm:arc-length-integral dà la lunghezza $\int_0^\theta 1 \, dt = \theta$. Per la @prop:elem-circle l'applicazione $t \mapsto \mathbf{c}(t)$ su $[0, 2\pi)$ passa per ogni punto della circonferenza unitaria esattamente una volta. Così per $\theta = 2\pi$ la curva compie un giro completo attorno alla circonferenza, e la sua lunghezza $2\pi$ è la lunghezza della circonferenza.
:::

::: lean prop:circle-arc-length
:::

Quindi la curva $(\cos t, \sin t)$ ha già velocità unitaria: il parametro $t$ è la lunghezza d'arco da $(1, 0)$. Il numero $t$ della @prop:elem-circle è l'angolo in radianti nel senso scolastico, la lunghezza dell'arco che esso stacca dalla circonferenza unitaria, come nella @fig:cur-circle-arc (a). La circonferenza di raggio $r$, $(r\cos t, r\sin t)$, ha velocità scalare $r$, quindi il suo arco per l'angolo $\theta$ ha lunghezza $r\theta$ e la sua lunghezza totale è $2\pi r$. Il rapporto tra la lunghezza e il diametro è $\pi$ per ogni circonferenza.

L'angolo di A1 tra due vettori (@def:angle) è anch'esso una lunghezza. Se $\mathbf{u}$ e $\mathbf{v}$ sono vettori unitari nel piano con angolo $\theta \in [0, \pi]$, una rotazione porta $\mathbf{u}$ in $(1, 0)$ e $\mathbf{v}$ in $(\cos\theta, \pm\sin\theta)$. Così l'arco minore della circonferenza unitaria da $\mathbf{u}$ a $\mathbf{v}$ ha lunghezza $\theta$.

::: figure fig:cur-circle-arc {fig=n2-circle-arc width=0.9}
(a) L'arco della circonferenza unitaria da $(1, 0)$ a $(\cos 2, \sin 2)$ ha lunghezza 2, il parametro dell'estremo, con un poligono inscritto di 4 lati. (b) L'esagono regolare e il dodecagono regolare inscritti nella circonferenza unitaria, con perimetri 6 e circa 6.21. I perimetri degli $n$-agoni regolari inscritti aumentano fino a $2\pi \approx 6.28$.
:::

## Poligoni nella circonferenza

La definizione di lunghezza d'arco tramite poligoni fornisce ora il metodo di Archimede. L'$n$-agono regolare inscritto nella circonferenza unitaria ha i vertici $\mathbf{c}(2\pi k/n)$, $k = 0, \dots, n$. Ciascun lato sottende l'angolo $2\pi/n$, quindi la sua lunghezza è
$$ \lVert \mathbf{c}(2\pi/n) - \mathbf{c}(0) \rVert = \sqrt{(1 - \cos(2\pi/n))^2 + \sin^2(2\pi/n)} = \sqrt{2 - 2\cos(2\pi/n)} = 2\sin(\pi/n) . $$
Quindi il perimetro è $p_n = 2n\sin(\pi/n)$. Per la definizione di lunghezza d'arco, $p_n \le 2\pi$, e per la dimostrazione del @thm:arc-length-integral, $p_n$ tende a $2\pi$ quando la maglia $2\pi/n$ tende a 0. N1 ha ottenuto le stesse due informazioni da $\sin x < x$ e da $\sin x / x \to 1$.

Archimede usava anche i poligoni circoscritti alla circonferenza, i cui perimetri sono $2n\tan(\pi/n)$, e N1 ha dimostrato $n\sin(\pi/n) < \pi < n\tan(\pi/n)$ (@prop:elem-sin-x-tan). La tabella dà i due limiti per $\pi$ dagli $n$-agoni usati da Archimede, dall'esagono al 96-agono.

| $n$ | $n\sin(\pi/n)$ | $n\tan(\pi/n)$ |
| --- | --- | --- |
| 6 | 3.0000 | 3.4641 |
| 12 | 3.1058 | 3.2154 |
| 24 | 3.1326 | 3.1597 |
| 48 | 3.1394 | 3.1461 |
| 96 | 3.1410 | 3.1427 |

Dal 96-agono Archimede trovò $3\tfrac{10}{71} < \pi < 3\tfrac{1}{7}$, cioè $3.1408 < \pi < 3.1429$. L'intervallo si riduce di un fattore circa 4 a ogni raddoppio di $n$, come l'errore del poligono dell'@alg:arc-length.

::: check chk:cur-circle
1. Qual è la lunghezza dell'arco della circonferenza di raggio 3 da $(3, 0)$ a $(0, 3)$, in senso antiorario?
2. Il quadrato inscritto nella circonferenza unitaria ha perimetro $p_4$. Calcola $p_4$ e confrontalo con $2\pi$.
:::
