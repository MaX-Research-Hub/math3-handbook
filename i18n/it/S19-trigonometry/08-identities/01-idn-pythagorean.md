---
title: "L'identità fondamentale"
source: content/S19-trigonometry/08-identities/01-idn-pythagorean.md
source_hash: "d62ab0a1"
translator: agent
reviewed_by: ""
---

Il seno e il coseno dello stesso numero non sono indipendenti. Se conosci uno dei due, conosci l'altro a meno del segno. In questa sezione dimostriamo l'equazione che li collega, e due equazioni che ne derivano.

## Seno e coseno insieme

::: theorem thm:idn-pythagorean (L'identità fondamentale)
Per ogni numero reale $t$,
$$ \sin^2 t + \cos^2 t = 1 . $$ {#eq:idn-pythagorean}
:::

::: proof
Per la @def:rad-trig, il punto $P(t) = (\cos t, \sin t)$ appartiene alla circonferenza goniometrica. Quindi la sua distanza da $O = (0, 0)$ è 1. Per la formula della distanza @eq:pyt-distance,
$$ 1 = OP(t) = \sqrt{(\cos t - 0)^2 + (\sin t - 0)^2} = \sqrt{\cos^2 t + \sin^2 t} . $$
Eleviamo al quadrato entrambi i membri.
:::

L'equazione @eq:idn-pythagorean è l'**identità fondamentale**. In inglese si chiama identità pitagorica, per via della dimostrazione: la formula della distanza è il teorema di Pitagora per il triangolo rettangolo nella @fig:idn-opening, con cateti $|\cos t|$ e $|\sin t|$ e ipotenusa 1. Per $0 < t < \frac{\pi}{2}$ si tratta della parte (c) della @prop:rtt-basic. Ora vale per ogni numero reale. In gradi si scrive $\sin^2\theta + \cos^2\theta = 1$ per ogni angolo $\theta$.

::: example ex:idn-check (Una verifica con valori esatti)
Per $t = \frac{5\pi}{6}$, $\sin t = \frac12$ e $\cos t = -\frac{\sqrt3}{2}$. Allora $\sin^2 t + \cos^2 t = \frac14 + \frac34 = 1$. Il segno meno del coseno non conta, perché il quadrato di un numero negativo è positivo.
:::

Sono utili tre altre forme dell'identità:
$$ \sin^2 t = 1 - \cos^2 t, \qquad \cos^2 t = 1 - \sin^2 t, \qquad (1 - \cos t)(1 + \cos t) = \sin^2 t . $$
La terza forma usa la differenza di due quadrati @thm:sp-difference-squares: $(1 - \cos t)(1 + \cos t) = 1 - \cos^2 t$.

## La tangente

Dividiamo l'identità per $\cos^2 t$. Questo è lecito dove $\cos t \ne 0$, cioè dove $\tan t$ è definita.

::: corollary cor:idn-tangent (La tangente e il coseno)
Per ogni numero reale $t$ con $\cos t \ne 0$,
$$ 1 + \tan^2 t = \frac{1}{\cos^2 t} . $$ {#eq:idn-tangent}
:::

::: proof
Dividiamo entrambi i membri dell'@eq:idn-pythagorean per $\cos^2 t$:
$$ \frac{\sin^2 t}{\cos^2 t} + 1 = \frac{1}{\cos^2 t} . $$
Il primo termine è $\left(\frac{\sin t}{\cos t}\right)^2 = \tan^2 t$.
:::

Quindi una tangente grande corrisponde a un coseno piccolo. Per esempio, $\tan t = 3$ dà $\cos^2 t = \frac{1}{10}$, e $|\cos t| = \frac{1}{\sqrt{10}} \approx 0.316$. Allo stesso modo, dividendo per $\sin^2 t$ con $\sin t \ne 0$ si ottiene
$$ \frac{1}{\tan^2 t} + 1 = \frac{1}{\sin^2 t} \quad \text{dove } \sin t \ne 0 \text{ e } \cos t \ne 0 . $$

## Ogni punto della circonferenza

L'identità fondamentale dice che il punto $(\cos t, \sin t)$ appartiene alla circonferenza goniometrica. Vale anche il viceversa: ogni punto della circonferenza goniometrica ha questa forma.

::: proposition prop:idn-converse (Due numeri la cui somma dei quadrati è 1)
Siano $a$ e $b$ numeri con $a^2 + b^2 = 1$. Allora esiste un numero $t$ tale che $\cos t = a$ e $\sin t = b$. Esiste esattamente un tale $t$ con $0 \le t < 2\pi$.
:::

::: proof
Il punto $Q = (a, b)$ ha distanza $\sqrt{a^2 + b^2} = 1$ da $O$, quindi appartiene alla circonferenza goniometrica. Sia $t$ la lunghezza dell'arco da $(1, 0)$ a $Q$, percorso in senso antiorario. Allora $0 \le t < 2\pi$ e $P(t) = Q$, quindi $\cos t = a$ e $\sin t = b$. Due numeri in $[0, 2\pi)$ danno punti diversi sulla circonferenza, poiché non sono coterminali. Quindi $t$ è unico in questo intervallo.
:::

Per esempio, $\left(\frac35\right)^2 + \left(\frac45\right)^2 = 1$. Quindi esiste un numero $t$ con $\cos t = \frac35$ e $\sin t = \frac45$. È compreso tra 0 e $\frac{\pi}{2}$, e una calcolatrice dà $t \approx 0.927$. Ogni terna pitagorica $a^2 + b^2 = c^2$ fornisce un tale punto $\left(\frac{a}{c}, \frac{b}{c}\right)$.

::: example ex:idn-sum-abs (Una disuguaglianza)
Dimostra che $|\sin t| + |\cos t| \ge 1$ per ogni $t$.

Entrambi i membri sono positivi o nulli, quindi basta confrontare i loro quadrati. Per l'@eq:idn-pythagorean,
$$ \big(|\sin t| + |\cos t|\big)^2 = \sin^2 t + 2|\sin t \cos t| + \cos^2 t = 1 + 2|\sin t\cos t| \ge 1 . $$
L'uguaglianza vale esattamente quando $\sin t = 0$ oppure $\cos t = 0$, cioè nei multipli di $\frac{\pi}{2}$.
:::

::: check chk:idn-pythagorean
1. Verifica l'identità fondamentale per $t = \frac{4\pi}{3}$ con valori esatti.
2. Calcola $\cos^2 t$ quando $\tan t = \frac12$.
3. Esiste un numero $t$ con $\sin t = 0.6$ e $\cos t = 0.7$? Giustifica la risposta.
:::
