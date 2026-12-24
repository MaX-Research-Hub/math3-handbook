---
title: Le quattro formule
source: content/S19-trigonometry/09-addition-formulas/02-afm-sum.md
source_hash: "279296e3"
translator: agent
reviewed_by: ""
---

Con la formula per $\cos(a - b)$ a disposizione, le altre formule richiedono solo poche righe ciascuna. Sostituiamo $b$ con $-b$, oppure un angolo con il suo complementare, e usiamo le simmetrie della @prop:afm-even-complement.

## Il seno è dispari

Prima ci serve la regola per $\sin(-x)$. Nel Capitolo 5 l'abbiamo trovata con la simmetria rispetto all'asse $x$. Qui segue dalla formula.

::: proposition prop:afm-sine-odd (Il seno è dispari)
Per ogni angolo $x$, $\sin(-x) = -\sin x$.
:::

::: proof
Per la @prop:afm-even-complement (b) con $-x$ al posto di $x$, $\sin(-x) = \cos\left(\frac{\pi}{2} + x\right) = \cos\left(x - \left(-\frac{\pi}{2}\right)\right)$. Per l'@eq:afm-cos-difference questo vale $\cos x \cos\left(-\frac{\pi}{2}\right) + \sin x \sin\left(-\frac{\pi}{2}\right)$. L'angolo $-\frac{\pi}{2}$ ha per punto $(0, -1)$, quindi $\cos\left(-\frac{\pi}{2}\right) = 0$ e $\sin\left(-\frac{\pi}{2}\right) = -1$. Quindi $\sin(-x) = -\sin x$.
:::

## Le formule

::: theorem thm:afm-addition (Le formule di addizione e sottrazione)
Per tutti gli angoli $a$ e $b$,
$$ \begin{aligned} \cos(a + b) &= \cos a \cos b - \sin a \sin b , \\ \cos(a - b) &= \cos a \cos b + \sin a \sin b , \\ \sin(a + b) &= \sin a \cos b + \cos a \sin b , \\ \sin(a - b) &= \sin a \cos b - \cos a \sin b . \end{aligned} $$ {#eq:afm-addition}
:::

::: proof
La seconda riga è il @thm:afm-cos-difference. Per la prima riga, scrivi $a + b = a - (-b)$ e usa la seconda riga con $-b$:
$$ \cos(a + b) = \cos a \cos(-b) + \sin a \sin(-b) = \cos a \cos b - \sin a \sin b , $$
per la @prop:afm-even-complement (a) e la @prop:afm-sine-odd. Per la terza riga, usa due volte la @prop:afm-even-complement (b):
$$ \sin(a + b) = \cos\left(\left(\tfrac{\pi}{2} - a\right) - b\right) = \cos\left(\tfrac{\pi}{2} - a\right)\cos b + \sin\left(\tfrac{\pi}{2} - a\right)\sin b = \sin a \cos b + \cos a \sin b . $$
Per l'ultima riga, usa la terza riga con $-b$ al posto di $b$, e ancora le due simmetrie.
:::

Le quattro formule sono le **formule di addizione e sottrazione**. Imparale a coppie. Le formule con il coseno tengono insieme i coseni e insieme i seni, e il segno in mezzo è opposto al segno nell'angolo. Le formule con il seno mescolano un seno con un coseno, e il segno in mezzo è il segno nell'angolo.

::: example ex:afm-sin-75 (Il seno di $75^\circ$)
Per la terza formula,
$$ \sin 75^\circ = \sin 45^\circ \cos 30^\circ + \cos 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} \approx 0.966 . $$
È lo stesso numero di $\cos 15^\circ$ nell'@ex:afm-cos-15, come deve essere, poiché $75^\circ$ e $15^\circ$ sono complementari. È la risposta alla domanda iniziale.
:::

::: example ex:afm-shift-pi (Traslazioni di $\pi$ e di $\frac{\pi}{2}$)
Per ogni $x$,
$$ \sin(x + \pi) = \sin x \cos\pi + \cos x \sin\pi = -\sin x , \qquad \cos\left(x + \tfrac{\pi}{2}\right) = \cos x \cdot 0 - \sin x \cdot 1 = -\sin x . $$
La seconda regola dice che il grafico del coseno, traslato di $\frac{\pi}{2}$ verso sinistra, è il grafico del seno riflesso rispetto all'asse $x$. Puoi verificarlo sui grafici del Capitolo 7.
:::

::: example ex:afm-from-values (Una somma da valori assegnati)
Siano $a$ e $b$ angoli acuti con $\sin a = \frac35$ e $\cos b = \frac{5}{13}$. Trova $\sin(a + b)$ e $\cos(a + b)$.

Per un angolo acuto il seno e il coseno sono positivi. Quindi $\cos a = \sqrt{1 - \frac{9}{25}} = \frac45$ e $\sin b = \sqrt{1 - \frac{25}{169}} = \frac{12}{13}$. Allora
$$ \sin(a + b) = \frac35 \cdot \frac{5}{13} + \frac45 \cdot \frac{12}{13} = \frac{63}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{5}{13} - \frac35 \cdot \frac{12}{13} = -\frac{16}{65} . $$
Il coseno è negativo, quindi $a + b$ è maggiore di $90^\circ$. Verifica: $\left(\frac{63}{65}\right)^2 + \left(\frac{16}{65}\right)^2 = \frac{3969 + 256}{4225} = 1$.
:::

## Un disegno per gli angoli acuti

La dimostrazione precedente vale per tutti gli angoli. Per due angoli acuti con somma acuta esiste anche un disegno che mostra subito la formula per $\sin(a + b)$: è nella @fig:afm-rectangle.

::: figure fig:afm-rectangle {fig=s19-afm-rectangle width=0.8}
Un triangolo rettangolo $OPQ$ con ipotenusa $OQ = 1$ e l'angolo $b$ in $O$ poggia su un triangolo rettangolo $ORP$ con l'angolo $a$ in $O$. Allora $OP = \cos b$ e $PQ = \sin b$. L'altezza di $Q$ è $\sin(a + b)$, ed è la somma delle due altezze $\sin a \cos b$ e $\cos a \sin b$.
:::

Nel triangolo $OPQ$, $OP = \cos b$ e $PQ = \sin b$. Il punto $P$ ha altezza $OP \sin a = \sin a \cos b$. Il segmento $PQ$ forma l'angolo $a$ con la verticale, perché $PQ$ è perpendicolare a $OP$ e la verticale è perpendicolare all'asse $x$. Quindi $Q$ sta più in alto di $P$ di $PQ \cos a = \cos a \sin b$. L'altezza di $Q$ è $\sin(a + b)$, poiché $OQ = 1$ e $OQ$ forma l'angolo $a + b$ con l'asse $x$. Ritroviamo così la formula.

::: check chk:afm-sum
1. Trova in modo esatto $\cos 75^\circ$ e $\sin 15^\circ$.
2. Semplifica $\sin 50^\circ \cos 10^\circ + \cos 50^\circ \sin 10^\circ$ e $\cos 80^\circ \cos 20^\circ + \sin 80^\circ \sin 20^\circ$.
3. Dimostra che $\sin\left(x + \frac{\pi}{2}\right) = \cos x$ e $\cos(x + \pi) = -\cos x$.
:::
