---
title: Il coseno di una differenza
source: content/S19-trigonometry/09-addition-formulas/01-afm-difference.md
source_hash: "2e177b27"
translator: agent
reviewed_by: ""
---

Prendi gli angoli $a = 90^\circ$ e $b = 30^\circ$. Allora $\cos(a - b) = \cos 60^\circ = \frac12$. Ma $\cos 90^\circ - \cos 30^\circ = 0 - \frac{\sqrt3}{2}$, che è negativo. Quindi il coseno di una differenza non è la differenza dei coseni. In questa sezione troviamo la regola corretta.

## Due corde della stessa lunghezza

Siano $a$ e $b$ due angoli qualsiasi. Sulla circonferenza goniometrica all'angolo $a$ corrisponde il punto $P = (\cos a, \sin a)$ e all'angolo $b$ il punto $Q = (\cos b, \sin b)$. La corda $PQ$ li unisce. La sua lunghezza dipende solo dall'angolo $a - b$ tra i raggi $OP$ e $OQ$, non da dove si trovano i due punti sulla circonferenza. La @fig:afm-chords mostra l'idea.

::: figure fig:afm-chords {fig=s19-afm-chords width=1}
(a) I punti $P$ dell'angolo $a$ e $Q$ dell'angolo $b$, con la corda $PQ$. (b) La rotazione di $-b$ attorno a $O$ porta $Q$ in $A = (1, 0)$ e $P$ nel punto $P'$ dell'angolo $a - b$. Le due corde hanno la stessa lunghezza.
:::

Ruota tutta la figura attorno all'origine $O$ di un angolo $-b$. Per il Capitolo 5, la rotazione porta il punto dell'angolo $b$ nel punto dell'angolo $b - b = 0$, cioè $A = (1, 0)$. Porta il punto dell'angolo $a$ nel punto dell'angolo $a - b$, cioè $P' = \left(\cos(a - b), \sin(a - b)\right)$. Una rotazione è un'isometria, quindi conserva le distanze (@def:mov-rigid). Quindi la corda $PQ$ e la corda $P'A$ hanno la stessa lunghezza.

::: theorem thm:afm-cos-difference (Il coseno di una differenza)
Per tutti gli angoli $a$ e $b$,
$$ \cos(a - b) = \cos a \cos b + \sin a \sin b . $$ {#eq:afm-cos-difference}
:::

::: proof
Calcoliamo $PQ^2$ e $P'A^2$ con la formula della distanza @eq:pyt-distance. Per la prima,
$$ PQ^2 = (\cos a - \cos b)^2 + (\sin a - \sin b)^2 . $$
Sviluppiamo i due quadrati:
$$ PQ^2 = \cos^2 a + \sin^2 a + \cos^2 b + \sin^2 b - 2\cos a \cos b - 2\sin a \sin b . $$
Per il Capitolo 8, $\cos^2 a + \sin^2 a = 1$ e $\cos^2 b + \sin^2 b = 1$. Quindi
$$ PQ^2 = 2 - 2(\cos a \cos b + \sin a \sin b) . $$
Allo stesso modo, con $c = a - b$,
$$ P'A^2 = (\cos c - 1)^2 + (\sin c - 0)^2 = \cos^2 c + \sin^2 c - 2\cos c + 1 = 2 - 2\cos c . $$
Le due corde hanno la stessa lunghezza, quindi $PQ^2 = P'A^2$. Quindi $2 - 2(\cos a \cos b + \sin a \sin b) = 2 - 2\cos(a - b)$. Sottraiamo 2 da entrambi i membri e dividiamo per $-2$.
:::

La dimostrazione non considera in quali quadranti si trovano $a$ e $b$, e non richiede $a > b$. Vale per tutti gli angoli, in gradi o in radianti, perché la rotazione e la formula della distanza non dipendono dall'ampiezza degli angoli. Se $P = Q$, entrambe le corde hanno lunghezza 0 e la formula dà $\cos 0 = \cos^2 a + \sin^2 a = 1$, che è vero.

## Primi utilizzi

::: example ex:afm-cos-15 (Il coseno di $15^\circ$)
Poiché $15^\circ = 45^\circ - 30^\circ$, il @thm:afm-cos-difference dà
$$ \cos 15^\circ = \cos 45^\circ \cos 30^\circ + \sin 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} . $$
Una calcolatrice in modalità gradi dà $\cos 15^\circ \approx 0.9659$, e $\frac{\sqrt6 + \sqrt2}{4} \approx \frac{2.4495 + 1.4142}{4} \approx 0.9659$.
:::

Dalla formula ritroviamo anche le simmetrie del Capitolo 5. Usiamo i valori $\cos 0 = 1$, $\sin 0 = 0$, $\cos\frac{\pi}{2} = 0$ e $\sin\frac{\pi}{2} = 1$, che derivano dai punti $(1, 0)$ e $(0, 1)$.

::: proposition prop:afm-even-complement (Due simmetrie dalla formula)
Per ogni angolo $x$,

(a) $\cos(-x) = \cos x$;

(b) $\cos\left(\frac{\pi}{2} - x\right) = \sin x$ e $\sin\left(\frac{\pi}{2} - x\right) = \cos x$.
:::

::: proof
(a) Poniamo $a = 0$ e $b = x$ nell'@eq:afm-cos-difference: $\cos(0 - x) = \cos 0 \cos x + \sin 0 \sin x = \cos x$.

(b) Poniamo $a = \frac{\pi}{2}$ e $b = x$: $\cos\left(\frac{\pi}{2} - x\right) = 0 \cdot \cos x + 1 \cdot \sin x = \sin x$. Questo vale per ogni $x$, quindi vale anche per $\frac{\pi}{2} - x$ al posto di $x$: $\cos\left(\frac{\pi}{2} - \left(\frac{\pi}{2} - x\right)\right) = \sin\left(\frac{\pi}{2} - x\right)$. Il membro di sinistra è $\cos x$.
:::

Per angoli acuti, la parte (b) è la regola del Capitolo 1: il seno di un angolo è il coseno del suo complementare. Ora vale per tutti gli angoli.

::: pitfall pit:afm-open-bracket (Il seno non è una parentesi)
È sbagliato scrivere $\sin(a + b) = \sin a + \sin b$ oppure $\cos(a - b) = \cos a - \cos b$. Il seno e il coseno sono funzioni, non numeri che moltiplicano una parentesi. Verifica qualsiasi regola di questo tipo con due angoli di cui conosci i valori. Per $a = b = 45^\circ$, $\sin(a + b) = \sin 90^\circ = 1$, ma $\sin a + \sin b = \sqrt2 \approx 1.41$.
:::

::: check chk:afm-difference
1. Trova di nuovo $\cos 15^\circ$, ora usando $15^\circ = 60^\circ - 45^\circ$.
2. Usa @eq:afm-cos-difference per dimostrare che $\cos(x - \pi) = -\cos x$ per ogni $x$.
3. Siano $a = 100^\circ$ e $b = 40^\circ$. Verifica @eq:afm-cos-difference con una calcolatrice.
:::
