---
title: "Utilizzo delle identità"
source: content/S19-trigonometry/08-identities/04-idn-simplify.md
source_hash: "f50fa74b"
translator: agent
reviewed_by: ""
---

Le identità sono strumenti. Con le identità possiamo scrivere un'espressione in forma più breve e trovare il valore massimo e il valore minimo di una funzione. Trasformano inoltre la descrizione di una curva con un parametro in un'equazione in $x$ e $y$. In questa sezione facciamo ciascuna di queste cose.

## Semplificazione

Per semplificare un'espressione, scrivila con il minor numero possibile di funzioni goniometriche, usando le identità che conosciamo. Le regole della @prop:rad-symmetry eliminano i numeri $-x$, $\pi - x$, $\frac{\pi}{2} - x$ e simili dall'interno delle funzioni.

::: example ex:idn-simplify (Tre semplificazioni)
(a) Per $\cos x \ne 0$: $\dfrac{1 - \sin^2 x}{\cos x} = \dfrac{\cos^2 x}{\cos x} = \cos x$.

(b) Per ogni $x$: $\sin(\pi - x)\sin x + \cos(-x)\cos(2\pi - x) = \sin x \cdot \sin x + \cos x \cdot \cos x = 1$. Qui $\sin(\pi - x) = \sin x$, $\cos(-x) = \cos x$ e $\cos(2\pi - x) = \cos(-x) = \cos x$.

(c) Per $\cos x \ne 0$: $\cos^2 x\,(1 + \tan^2 x) = \cos^2 x \cdot \dfrac{1}{\cos^2 x} = 1$, per l'@eq:idn-tangent.
:::

## L'immagine di una funzione

::: proposition prop:idn-fourth (La somma di quarte potenze)
Per ogni $x$,
$$ \sin^4 x + \cos^4 x = 1 - 2\sin^2 x\cos^2 x , $$
e i valori di $\sin^4 x + \cos^4 x$ sono compresi tra $\frac12$ e 1. Il valore $\frac12$ si ottiene in $x = \frac{\pi}{4}$ e il valore 1 in $x = 0$.
:::

::: proof
Eleva al quadrato l'identità fondamentale:
$$ 1 = (\sin^2 x + \cos^2 x)^2 = \sin^4 x + 2\sin^2 x\cos^2 x + \cos^4 x . $$
Da qui si ricava la formula. Ora poni $s = \sin^2 x$, quindi $\cos^2 x = 1 - s$ con $0 \le s \le 1$. Allora $\sin^2 x\cos^2 x = s(1 - s)$. Questa quantità non è negativa e
$$ \frac14 - s(1 - s) = s^2 - s + \frac14 = \left(s - \frac12\right)^2 \ge 0 . $$
Quindi $0 \le \sin^2 x\cos^2 x \le \frac14$, e $\frac12 \le 1 - 2\sin^2 x\cos^2 x \le 1$. In $x = \frac{\pi}{4}$ si ha $s = \frac12$ e il valore è $\frac12$. In $x = 0$ si ha $s = 0$ e il valore è 1.
:::

La @fig:idn-fourth mostra il grafico. È un'onda compresa tra $\frac12$ e 1, con periodo $\frac{\pi}{2}$. Con le formule del Capitolo 10 diventa la sinusoide $\frac34 + \frac14\cos 4x$.

::: figure fig:idn-fourth {fig=s19-idn-fourth width=0.75}
Il grafico di $y = \sin^4 x + \cos^4 x$. Resta compreso tra le rette tratteggiate $y = \frac12$ e $y = 1$.
:::

## Eliminazione di un parametro

Un punto che si muove nel piano può essere descritto da due funzioni del tempo $t$: $x = f(t)$ e $y = g(t)$. La variabile $t$ è un parametro. Spesso un'identità elimina $t$ e fornisce un'equazione in $x$ e $y$ per il percorso.

::: example ex:idn-ellipse (Un percorso ovale)
Un punto si muove in modo che al tempo $t$ si trovi in $(3\cos t, 2\sin t)$. Trova un'equazione del suo percorso.

Si ha $\frac{x}{3} = \cos t$ e $\frac{y}{2} = \sin t$. Per l'@eq:idn-pythagorean,
$$ \frac{x^2}{9} + \frac{y^2}{4} = \cos^2 t + \sin^2 t = 1 . $$
Viceversa, sia $(x, y)$ un punto che soddisfa questa equazione. Allora $\left(\frac{x}{3}\right)^2 + \left(\frac{y}{2}\right)^2 = 1$, e la @prop:idn-converse fornisce un $t$ con $\frac{x}{3} = \cos t$ e $\frac{y}{2} = \sin t$. Quindi il percorso è esattamente l'insieme dei punti con $\frac{x^2}{9} + \frac{y^2}{4} = 1$. È la circonferenza goniometrica dilatata del fattore 3 nella direzione dell'asse $x$ e del fattore 2 nella direzione dell'asse $y$, come nella @fig:idn-ellipse. Questa curva è un'ellisse, che incontrerai di nuovo nello studio delle sezioni coniche.
:::

::: figure fig:idn-ellipse {fig=s19-idn-ellipse width=0.55}
Il percorso del punto $(3\cos t, 2\sin t)$, con la circonferenza goniometrica al suo interno.
:::

## Una prima equazione

Le identità trasformano anche un'equazione con due funzioni in un'equazione con una sola. Il Capitolo 12 studia le equazioni goniometriche in generale. Ecco un esempio.

::: example ex:idn-equation (Una funzione invece di due)
Trova tutti gli $x$ con $0 \le x < 2\pi$ tali che $2\sin^2 x + \cos x = 1$.

Sostituisci $\sin^2 x$ con $1 - \cos^2 x$: $2 - 2\cos^2 x + \cos x = 1$, cioè $2\cos^2 x - \cos x - 1 = 0$. Con $c = \cos x$ l'equazione diventa $(2c + 1)(c - 1) = 0$, quindi $\cos x = 1$ oppure $\cos x = -\frac12$. In $[0, 2\pi)$, $\cos x = 1$ solo per $x = 0$, per la @prop:wav-zeros. Il coseno vale $-\frac12$ nei due punti della circonferenza con prima coordinata $-\frac12$: $x = \frac{2\pi}{3}$ e $x = \frac{4\pi}{3}$. Quindi le soluzioni sono 0, $\frac{2\pi}{3}$ e $\frac{4\pi}{3}$.
:::

::: check chk:idn-simplify
1. Semplifica $\dfrac{\sin^2 x}{1 - \cos x}$ per $\cos x \ne 1$.
2. Semplifica $\cos\left(\frac{\pi}{2} - x\right)\sin x - \cos(\pi - x)\cos x$.
3. Un punto si trova in $(\cos t, 5\sin t)$ al tempo $t$. Trova un'equazione del suo percorso.
:::
