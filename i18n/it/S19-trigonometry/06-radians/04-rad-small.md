---
title: "Angoli piccoli"
source: content/S19-trigonometry/06-radians/04-rad-small.md
source_hash: "cfeb104a"
translator: agent
reviewed_by: ""
---

Per il pendolo della @fig:rad-opening, l'angolo $\frac{\pi}{9} \approx 0.349$ e il suo seno $\sin\frac{\pi}{9} \approx 0.342$ sono vicini. Per angoli più piccoli lo sono ancora di più. In questa sezione dimostriamo che il seno di un angolo positivo è minore dell'angolo espresso in radianti, e vediamo quanto è buona l'approssimazione $\sin x \approx x$.

## Tre aree

::: theorem thm:rad-squeeze (Seno, angolo e tangente)
Per ogni numero reale $x$ con $0 < x < \frac{\pi}{2}$,
$$ \sin x < x < \tan x . $$
:::

::: proof
Sia $A = (1, 0)$ e $P = P(x) = (\cos x, \sin x)$, che si trova nel primo quadrante. La semiretta $OP$ incontra la retta $x = 1$ nel punto $T$. Moltiplicando le coordinate di $P$ per $\frac{1}{\cos x}$ si ottiene $T = (1, \tan x)$. Osserva le tre figure della @fig:rad-squeeze.

Il triangolo $OAP$ ha per base $OA = 1$ e per altezza $\sin x$, quindi la sua area è $\frac12\sin x$. Il settore $OAP$ della circonferenza goniometrica ha area $\frac12 \cdot 1^2 \cdot x = \frac12 x$ per la @prop:rad-arc-sector. Il triangolo $OAT$ ha per base 1 e per altezza $\tan x$, quindi la sua area è $\frac12\tan x$.

Il triangolo $OAP$ è contenuto nel settore, e il settore è contenuto nel triangolo $OAT$. Ciascuna figura è più piccola della successiva di una regione di area positiva. Quindi $\frac12\sin x < \frac12 x < \frac12\tan x$. Moltiplica per 2.
:::

::: figure fig:rad-squeeze {fig=s19-rad-squeeze width=1}
(a) Il triangolo $OAP$ con area $\frac12\sin x$. (b) Il settore $OAP$ con area $\frac12 x$. (c) Il triangolo $OAT$ con area $\frac12\tan x$. Ciascuna figura è contenuta nella successiva.
:::

La dimostrazione richiede l'angolo in radianti, perché usa l'area $\frac12 x$ del settore. In gradi l'enunciato è falso: $\sin 30^\circ = 0.5$, che è molto minore di 30.

::: corollary cor:rad-sin-bound (Il seno è al più l'angolo)
Per ogni numero reale $x$, $|\sin x| \le |x|$, con uguaglianza solo per $x = 0$.
:::

::: proof
Per $x = 0$ entrambi i membri valgono 0. Per $0 < x < \frac{\pi}{2}$ usa il @thm:rad-squeeze. Per $x \ge \frac{\pi}{2}$ si ha $|\sin x| \le 1 < \frac{\pi}{2} \le x$. Per $x < 0$, $|\sin x| = |\sin(-x)|$ per la @prop:rad-symmetry, e $-x > 0$.
:::

Anche il coseno ha un limite di questo tipo. Sia $0 < x < \pi$. La corda $AP$ della circonferenza goniometrica è la base del triangolo isoscele $OAP$, con angolo $x$ in $O$. La bisettrice di questo angolo è perpendicolare ad $AP$ e lo dimezza. Ciascuna metà è il cateto opposto all'angolo $\frac{x}{2}$ in un triangolo rettangolo con ipotenusa 1. Quindi $AP = 2\sin\frac{x}{2}$, e questo è minore di $x$ per il @thm:rad-squeeze. La formula della distanza @eq:pyt-distance dà $AP^2 = (\cos x - 1)^2 + \sin^2 x = 2 - 2\cos x$, perché $\cos^2 x + \sin^2 x = 1$ per il punto $P$ della circonferenza goniometrica. Quindi $2 - 2\cos x < x^2$.

::: proposition prop:rad-cos-bound (Un limite per il coseno)
Per ogni numero reale $x \ne 0$,
$$ 1 - \frac{x^2}{2} < \cos x \le 1 . $$
:::

::: proof
La disuguaglianza di destra vale perché $\cos x$ è una coordinata di un punto della circonferenza goniometrica. Per $0 < x < \pi$ la disuguaglianza di sinistra è il risultato $2 - 2\cos x < x^2$ qui sopra. Per $x \ge \pi$, $1 - \frac{x^2}{2} \le 1 - \frac{\pi^2}{2} < -1 \le \cos x$. Per $x < 0$ usa $\cos(-x) = \cos x$.
:::

## L'approssimazione per angoli piccoli

Il @thm:rad-squeeze colloca $x$ tra $\sin x$ e $\tan x$, e la @fig:rad-small mostra i tre grafici vicino a 0. La tabella mostra quanto sono vicini.

| $x$ | $\sin x$ | $\tan x$ | $\cos x$ | $1 - \frac{x^2}{2}$ |
| --- | --- | --- | --- | --- |
| 0.5 | 0.479426 | 0.546302 | 0.877583 | 0.875000 |
| 0.2 | 0.198669 | 0.202710 | 0.980067 | 0.980000 |
| 0.1 | 0.099833 | 0.100335 | 0.995004 | 0.995000 |
| 0.05 | 0.049979 | 0.050042 | 0.998750 | 0.998750 |
| 0.01 | 0.010000 | 0.010000 | 0.999950 | 0.999950 |

::: figure fig:rad-small {fig=s19-rad-small width=0.45}
I grafici di $\sin x$, $x$ e $\tan x$ per $0 \le x \le 1.2$. La retta $y = x$ sta tra le due curve, e vicino a 0 i tre grafici quasi coincidono.
:::

Per un angolo piccolo $x$ in radianti possiamo usare l'**approssimazione per angoli piccoli**
$$ \sin x \approx x, \qquad \tan x \approx x, \qquad \cos x \approx 1 - \frac{x^2}{2} . $$
Per $x = 0.1$ l'errore di $\sin x \approx x$ è inferiore allo 0.2% di $x$, e per $x = 0.01$ è inferiore allo 0.002%. La tabella suggerisce che l'errore $x - \sin x$ è vicino a $\frac{x^3}{6}$. Questo è vero, e N1 lo dimostra.

::: example ex:rad-moon (Le dimensioni della Luna)
La Luna ha diametro 3474 km e dista dalla Terra circa 384 400 km. Dalla Terra, il diametro corrisponde quasi a un arco di circonferenza di raggio 384 400 km. Quindi la Luna occupa l'angolo $\theta \approx \frac{3474}{384\,400} \approx 0.00904$, che è circa $0.52^\circ$. Il Sole occupa quasi lo stesso angolo. È per questo che la Luna può coprire il Sole durante un'eclissi.
:::

::: example ex:rad-thumb (La larghezza di un pollice)
Un pollice è largo circa 2 cm. Alla distanza di un braccio, circa 60 cm dall'occhio, occupa l'angolo $\frac{2}{60} = \frac{1}{30}$, circa $1.9^\circ$. Supponi che un edificio distante 2 km occupi lo stesso angolo. La sua larghezza $w$ soddisfa $\frac{w}{2000} \approx \frac{1}{30}$, quindi $w \approx 67$ m.
:::

Questi esempi mostrano perché i radianti sono l'unità naturale. In radianti, $\frac{\sin x}{x}$ è vicino a 1 per $x$ piccolo. In gradi, $\sin 1^\circ \approx 0.017452$, che è vicino a $\frac{\pi}{180} \approx 0.017453$ ma non a 1. In N1 questo fatto diventa l'affermazione che il grafico di $y = \sin x$ ha pendenza 1 nell'origine, ma solo quando $x$ è in radianti.

::: pitfall pit:rad-small-large (L'approssimazione per angoli grandi)
La regola $\sin x \approx x$ vale solo per angoli piccoli in radianti. Per $x = 1$ dà 1, ma $\sin 1 \approx 0.841$, un errore di circa il 16%. Per $x = 3$ dà 3, un valore che il seno non assume mai.
:::

::: check chk:rad-small
1. Usa l'approssimazione per angoli piccoli per stimare $\sin 0.02$, $\tan 0.03$ e $\cos 0.1$. Verifica con una calcolatrice.
2. Una torre dista 1 km e la sua cima si vede a $2^\circ$ sopra l'orizzontale. Stima la sua altezza con $\tan x \approx x$.
3. Dimostra che $\sin x < x$ per $x = 1$, $x = 2$ e $x = 10$ con il @cor:rad-sin-bound, e verifica con una calcolatrice.
:::
