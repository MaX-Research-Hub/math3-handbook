---
title: "Senso e coseno"
source: content/S24-precalculus/01-twelve-functions/03-twf-waves.md
source_hash: "2a17d18b"
translator: agent
reviewed_by: ""
---

Il seno e il coseno descrivono molte cose che si ripetono. Esempi sono l'oscillazione di un pendolo, l'altezza di un sedile su una ruota panoramica, la tensione di una presa elettrica, la durata del giorno nel corso dell'anno. Questa sezione richiama i loro grafici da S19 e dimostra il legame tra i due.

## Dalla circonferenza all'onda

In questo libro gli angoli sono misurati in radianti, come in S19, e $x$ è un numero reale, non un numero di gradi. Percorri la distanza $t$ lungo la circonferenza goniometrica, in senso antiorario a partire dal punto $(1, 0)$. Arrivi in un punto, le cui coordinate sono $(\cos t, \sin t)$. Quando $t$ è negativo, vai in senso orario. Quindi $\sin t$ è l'altezza del punto e $\cos t$ è la sua distanza a destra dell'asse $y$, con un segno.

La @fig:twf-circle-wave porta l'altezza dalla circonferenza a un grafico. Al crescere di $t$ da 0 a $2\pi$, il punto compie un giro completo. La sua altezza traccia un'onda del grafico di $\sin x$: sale da 0 a 1, scende fino a $-1$ passando per 0, e torna a 0.

::: figure fig:twf-circle-wave {fig=s24-twf-circle-wave width=0.95}
L'altezza $\sin t$ del punto $(\cos t, \sin t)$ sulla circonferenza goniometrica è l'altezza del grafico di $y = \sin x$ in $x = t$. Qui $t = 2$, un angolo di circa $115°$.
:::

Il punto $(\cos t, \sin t)$ appartiene alla circonferenza goniometrica, quindi $\cos^2 t + \sin^2 t = 1$. Ciascuna coordinata di un punto della circonferenza è compresa tra $-1$ e 1. Quindi il seno e il coseno sono definiti per ogni numero reale, e i loro valori sono compresi tra $-1$ e 1. Ogni valore tra $-1$ e 1 è l'altezza di qualche punto della circonferenza. Quindi l'immagine di ciascuna funzione è l'intervallo chiuso $-1 \le y \le 1$.

## Periodo e zeri

Dopo un altro giro completo, il percorso di lunghezza $t + 2\pi$ termina nello stesso punto del percorso di lunghezza $t$. Quindi
$$ \sin(x + 2\pi) = \sin x \quad \text{e} \quad \cos(x + 2\pi) = \cos x \quad \text{per ogni } x. $$
Nelle parole di S19, le due funzioni sono periodiche, e il loro periodo è $2\pi$: nessun numero positivo più piccolo ha questa proprietà. Il grafico di ciascuna funzione si ripete dopo ogni intervallo di lunghezza $2\pi$.

Il punto della circonferenza ha altezza 0 quando si trova sull'asse $x$, in $(1, 0)$ o $(-1, 0)$. Questo accade dopo un numero intero di mezzi giri, cioè dopo $0$, $\pi$, $2\pi$, ..., in uno dei due versi. Quindi $\sin x = 0$ esattamente quando $x = k\pi$ per un intero $k$. Allo stesso modo, $\cos x = 0$ quando il punto si trova sull'asse $y$, cioè esattamente quando $x = \frac{\pi}{2} + k\pi$ per un intero $k$.

## Simmetria

::: proposition prop:twf-sin-odd (Il seno è dispari e il coseno è pari)
Per ogni reale $x$, $\sin(-x) = -\sin x$ e $\cos(-x) = \cos x$.
:::

::: proof
Il percorso di lunghezza $-x$ copre la stessa distanza del percorso di lunghezza $x$, ma in senso orario. Quindi termina nel simmetrico, rispetto all'asse $x$, del punto finale del percorso di lunghezza $x$. La riflessione rispetto all'asse $x$ manda $(a, b)$ in $(a, -b)$. Quindi $(\cos(-x), \sin(-x)) = (\cos x, -\sin x)$.
:::

## Il coseno è un seno traslato

I grafici di $\sin x$ e $\cos x$ nella @fig:twf-waves hanno la stessa forma. Il coseno raggiunge il suo massimo in $x = 0$, un quarto di periodo prima del seno, che raggiunge il suo massimo in $x = \frac{\pi}{2}$.

::: proposition prop:twf-shift (Il coseno come seno traslato)
Per ogni reale $x$, $\cos x = \sin\left(x + \frac{\pi}{2}\right)$. Quindi il grafico di $\cos x$ è il grafico di $\sin x$ traslato a sinistra di $\frac{\pi}{2}$.
:::

::: proof
Per la formula di addizione di S19,
$$ \sin\left(x + \frac{\pi}{2}\right) = \sin x \cos \frac{\pi}{2} + \cos x \sin \frac{\pi}{2} = \sin x \cdot 0 + \cos x \cdot 1 = \cos x. $$
Da S17, il grafico di $y = f(x + c)$ con $c > 0$ è il grafico di $y = f(x)$ traslato a sinistra di $c$.
:::

::: figure fig:twf-waves {fig=s24-twf-waves width=1.0}
I grafici di $y = \sin x$ e $y = \cos x$ da $-2\pi$ a $2\pi$. La freccia mostra la traslazione di $\frac{\pi}{2}$ che porta il massimo del seno sul massimo del coseno. La graffa indica un periodo.
:::

## Onde dilatate

S19 ha dilatato la sinusoide in due direzioni. Il grafico di $y = A \sin(Bx)$ con $A > 0$ e $B > 0$ ha ampiezza $A$: i suoi valori variano da $-A$ ad $A$. Il suo periodo è $\frac{2\pi}{B}$, perché $B x$ percorre un intervallo di lunghezza $2\pi$ quando $x$ percorre un intervallo di lunghezza $\frac{2\pi}{B}$.

::: example ex:twf-stretch (Un'onda dilatata)
La funzione $3 \sin 2x$ ha ampiezza 3 e periodo $\frac{2\pi}{2} = \pi$. I suoi zeri sono dove $2x = k\pi$, cioè in $x = \frac{k\pi}{2}$. Raggiunge il suo valore massimo 3 dove $2x = \frac{\pi}{2} + 2k\pi$, cioè in $x = \frac{\pi}{4} + k\pi$.
:::

Ogni funzione della forma $A \sin(Bx + C) + D$ è una sinusoide, secondo S19. Il Capitolo 2 costruisce queste onde a partire da $\sin x$ passo dopo passo, con le trasformazioni di S17.

::: pitfall pit:twf-degrees (Radianti, non gradi)
Una calcolatrice in modalità gradi dà $\sin 30 = 0.5$. In questo libro $\sin 30$ è il seno di 30 radianti, e $\sin 30 \approx -0.988$. Le formule di questo capitolo, come il periodo $2\pi$, valgono solo in radianti. Prima di calcolare, controlla la modalità della calcolatrice.
:::

::: check chk:twf-waves
1. Trova tutti gli $x$ con $\cos x = 0$ tra $-2\pi$ e $2\pi$, e segnalali sulla @fig:twf-waves.
2. Determina l'ampiezza, il periodo e gli zeri di $2 \cos 3x$.
3. Usa la @prop:twf-shift per dimostrare che $\sin x = \cos\left(x - \frac{\pi}{2}\right)$. Poi usa la @prop:twf-sin-odd per dimostrare che $\sin x = \cos\left(\frac{\pi}{2} - x\right)$.
:::
