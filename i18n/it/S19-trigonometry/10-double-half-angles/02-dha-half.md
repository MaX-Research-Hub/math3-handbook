---
title: Quadrati e angoli metà
source: content/S19-trigonometry/10-double-half-angles/02-dha-half.md
source_hash: "0fb16a11"
translator: agent
reviewed_by: ""
---

La formula $\cos 2a = 2\cos^2 a - 1$ dà $\cos 2a$ a partire da $\cos a$. Letta al contrario, dà $\cos^2 a$ a partire da $\cos 2a$. Questo trasforma un quadrato in una prima potenza e fornisce il coseno della metà di un angolo.

## Riduzione di grado

::: proposition prop:dha-power (Quadrati del seno e del coseno)
Per ogni angolo $a$,
$$ \cos^2 a = \frac{1 + \cos 2a}{2} , \qquad \sin^2 a = \frac{1 - \cos 2a}{2} . $$ {#eq:dha-power}
:::

::: proof
Risolvi $\cos 2a = 2\cos^2 a - 1$ rispetto a $\cos^2 a$ e risolvi $\cos 2a = 1 - 2\sin^2 a$ rispetto a $\sin^2 a$.
:::

Sostituire il quadrato di un seno o di un coseno con il coseno dell'angolo doppio si chiama **riduzione di grado**. Rende facile disegnare i grafici di $\cos^2 x$ e $\sin^2 x$. Per l'@eq:dha-power, $\cos^2 x$ è l'onda $\cos 2x$, ridotta a metà dell'altezza e traslata di $\frac12$. Quindi è un'onda di periodo $\pi$ compresa tra 0 e 1, come mostra la @fig:dha-squares.

::: figure fig:dha-squares {fig=s19-dha-squares width=1}
I grafici di $y = \cos^2 x$ e $y = \sin^2 x$. Entrambi sono onde di periodo $\pi$ attorno alla retta tratteggiata $y = \frac12$. La loro somma è 1 per ogni $x$.
:::

::: example ex:dha-fourth (Una somma di quarte potenze)
Trova il valore massimo e il valore minimo di $\sin^4 x + \cos^4 x$.

Il quadrato di una somma dà $\left(\sin^2 x + \cos^2 x\right)^2 = \sin^4 x + \cos^4 x + 2\sin^2 x \cos^2 x$. Il membro di sinistra è 1, e $2\sin^2 x \cos^2 x = \frac12 \sin^2 2x$. Per l'@eq:dha-power con $a = 2x$,
$$ \sin^4 x + \cos^4 x = 1 - \frac12 \sin^2 2x = 1 - \frac{1 - \cos 4x}{4} = \frac{3 + \cos 4x}{4} . $$
Il valore di $\cos 4x$ varia da $-1$ a 1. Quindi l'espressione varia da $\frac12$ a 1. Vale 1 per $x = 0$ e $\frac12$ per $x = \frac{\pi}{4}$.
:::

## Angoli metà

Ora poni $a = \frac{x}{2}$ nell'@eq:dha-power. Allora $\cos^2 \frac{x}{2} = \frac{1 + \cos x}{2}$. Per trovare $\cos\frac{x}{2}$ estraiamo una radice quadrata e dobbiamo scegliere il segno.

::: theorem thm:dha-half (Formule di bisezione)
Per ogni angolo $x$,
$$ \cos\frac{x}{2} = \pm\sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac{x}{2} = \pm\sqrt{\frac{1 - \cos x}{2}} . $$ {#eq:dha-half}
Il segno è quello di $\cos\frac{x}{2}$ o di $\sin\frac{x}{2}$. Dipende dal quadrante della circonferenza in cui si trova l'angolo $\frac{x}{2}$.
:::

::: proof
Per l'@eq:dha-power con $a = \frac{x}{2}$, i quadrati dei due membri sono uguali. Due numeri con quadrati uguali sono uguali o opposti.
:::

Queste sono le **formule di bisezione**. Forniscono valori esatti per la metà di ogni angolo di cui si conosce il coseno.

::: example ex:dha-15 (Di nuovo il coseno di $15^\circ$)
L'angolo $15^\circ$ è la metà di $30^\circ$ ed è acuto, quindi il suo coseno è positivo:
$$ \cos 15^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \sqrt{\frac{2 + \sqrt3}{4}} = \frac{\sqrt{2 + \sqrt3}}{2} . $$
Il Capitolo 2 (@prop:spa-fifteen) e il Capitolo 9 (@ex:afm-cos-15) hanno trovato $\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$. I due numeri sono uguali: il quadrato di $\frac{\sqrt6 + \sqrt2}{4}$ è $\frac{6 + 2\sqrt{12} + 2}{16} = \frac{2 + \sqrt3}{4}$, ed entrambi i numeri sono positivi.
:::

::: example ex:dha-sign (Scegliere il segno)
Sia $\cos x = -\frac{7}{25}$ con $\pi < x < \frac{3\pi}{2}$. Trova $\sin\frac{x}{2}$ e $\cos\frac{x}{2}$.

Dimezza gli estremi: $\frac{\pi}{2} < \frac{x}{2} < \frac{3\pi}{4}$. Quindi $\frac{x}{2}$ è nel secondo quadrante, dove il seno è positivo e il coseno è negativo:
$$ \sin\frac{x}{2} = \sqrt{\frac{1 + \frac{7}{25}}{2}} = \sqrt{\frac{16}{25}} = \frac45 , \qquad \cos\frac{x}{2} = -\sqrt{\frac{1 - \frac{7}{25}}{2}} = -\sqrt{\frac{9}{25}} = -\frac35 . $$
Verifica: $2\cos^2\frac{x}{2} - 1 = \frac{18}{25} - 1 = -\frac{7}{25}$.
:::

::: pitfall pit:dha-half-sign (Il segno per l'angolo metà)
Il valore di $\cos x$ non determina il segno di $\cos\frac{x}{2}$. Per $x = 60^\circ$ e per $x = 300^\circ$, $\cos x = \frac12$. Ma $\cos 30^\circ = \frac{\sqrt3}{2}$ e $\cos 150^\circ = -\frac{\sqrt3}{2}$. Bisogna sapere dove si trova $x$, non solo il suo coseno.
:::

## La tangente dell'angolo metà

Per la tangente della metà di un angolo esiste una formula senza radice quadrata e senza segno da scegliere.

::: proposition prop:dha-tan-half (La tangente dell'angolo metà)
Se $\cos\frac{x}{2} \ne 0$, allora
$$ \tan\frac{x}{2} = \frac{\sin x}{1 + \cos x} . $$ {#eq:dha-tan-half}
Se inoltre $\sin x \ne 0$, allora $\tan\frac{x}{2} = \frac{1 - \cos x}{\sin x}$.
:::

::: proof
Poni $b = \frac{x}{2}$. Per l'@eq:dha-double, $\sin x = 2\sin b \cos b$, $1 + \cos x = 2\cos^2 b$ e $1 - \cos x = 2\sin^2 b$. Quindi
$$ \frac{\sin x}{1 + \cos x} = \frac{2\sin b \cos b}{2\cos^2 b} = \frac{\sin b}{\cos b} = \tan b , \qquad \frac{1 - \cos x}{\sin x} = \frac{2\sin^2 b}{2\sin b \cos b} = \tan b . $$
Nel primo rapporto $\cos b \ne 0$, e nel secondo anche $\sin b \ne 0$, poiché $\sin x \ne 0$.
:::

La @fig:dha-half mostra la prima formula nella circonferenza goniometrica, per $0 < x < \pi$. Sia $P$ il punto dell'angolo $x$ e sia $A = (-1, 0)$. Il triangolo $AOP$ è isoscele, poiché $OA = OP = 1$. L'angolo $x$ in $O$ è un angolo esterno di questo triangolo, quindi è la somma dei due angoli uguali in $A$ e in $P$. Quindi il segmento $AP$ forma l'angolo $\frac{x}{2}$ con l'asse $x$. La sua pendenza è il rapporto tra l'altezza $\sin x$ e il tratto orizzontale $1 + \cos x$. Questa è la costruzione del @lem:spa-half nel Capitolo 2, ora collocata nella circonferenza goniometrica, dove funziona anche per angoli maggiori di $90^\circ$.

::: figure fig:dha-half {fig=s19-dha-half width=0.7}
Il punto $P$ dell'angolo $x$ e il punto $A = (-1, 0)$. Il segmento $AP$ forma l'angolo $\frac{x}{2}$ con l'asse $x$. Nel triangolo rettangolo $AHP$, i cateti sono $AH = 1 + \cos x$ e $PH = \sin x$.
:::

::: example ex:dha-tan-15 (Due tangenti)
Con $x = 30^\circ$ e la seconda formula, $\tan 15^\circ = \frac{1 - \frac{\sqrt3}{2}}{\frac12} = 2 - \sqrt3 \approx 0.268$. Con $x = 45^\circ$, $\tan 22.5^\circ = \frac{1 - \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 - 1 \approx 0.414$. Entrambi coincidono con il Capitolo 2 (@eq:spa-tan-22), e qui non è stato necessario disegnare alcun triangolo.
:::

::: check chk:dha-half
1. Scrivi $\sin^2 3x$ e $\cos^2\frac{x}{2}$ usando solo coseni alla prima potenza.
2. Trova i valori esatti di $\sin 22.5^\circ$ e $\cos 22.5^\circ$.
3. Sia $\cos x = \frac{1}{9}$ con $\frac{3\pi}{2} < x < 2\pi$. Trova $\sin\frac{x}{2}$ e $\cos\frac{x}{2}$.
:::
