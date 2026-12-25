---
title: "Le curve di Lissajous"
source: content/S24-precalculus/06-parametric-curves/04-pmc-lissajous.md
source_hash: "c8a8ebce"
translator: agent
reviewed_by: ""
---

Appendi un pendolo che possa oscillare in ogni direzione, spostalo di lato e lascialo andare con una spinta. Oscilla avanti e indietro in due direzioni insieme, e la sua traiettoria è un'ellisse. Ora fai oscillare le due direzioni a frequenze diverse, per esempio con un pendolo appeso a un secondo pendolo. La traiettoria diventa una curva che va e viene dentro un rettangolo. Ogni coordinata è un'onda, e la curva combina due onde perpendicolari.

::: definition def:pmc-lissajous (Curva di Lissajous)
Siano $a > 0$, $b > 0$ e $\varphi$ numeri reali. La **curva di Lissajous** con le frequenze $a$ e $b$ e la fase $\varphi$ è
$$ x = \sin(at + \varphi), \qquad y = \sin(bt). $$
:::

Entrambe le coordinate restano comprese tra $-1$ e 1, quindi la curva resta dentro il quadrato $-1 \le x \le 1$, $-1 \le y \le 1$. Il numero $a$ indica quante volte $x$ oscilla avanti e indietro, e $b$ quante volte lo fa $y$. Altre dimensioni e altri sfasamenti danno curve della stessa forma in un rettangolo, per le dilatazioni della @sec:nfo-transformations.

## Frequenze uguali

Quando $a = b = 1$, la curva $x = \sin(t + \varphi)$, $y = \sin t$ è un segmento, un'ellisse o una circonferenza, a seconda di $\varphi$. Per $\varphi = 0$ si ha $x = y$: il punto si muove avanti e indietro sulla diagonale del quadrato. Per $\varphi = \frac{\pi}{2}$ si ha $x = \cos t$, $y = \sin t$, la circonferenza goniometrica. In mezzo si ottiene un'ellisse.

::: proposition prop:pmc-equal (Frequenze uguali danno un'ellisse)
La curva $x = \sin(t + \varphi)$, $y = \sin t$ sta sulla curva
$$ x^2 - 2xy\cos\varphi + y^2 = \sin^2\varphi. $$
:::

::: proof
Per la formula di addizione, $x = \sin t\cos\varphi + \cos t\sin\varphi = y\cos\varphi + \cos t\sin\varphi$. Quindi $x - y\cos\varphi = \cos t\sin\varphi$, e $y\sin\varphi = \sin t\sin\varphi$. Eleviamo al quadrato tutte e due e sommiamo:
$$ (x - y\cos\varphi)^2 + y^2\sin^2\varphi = \sin^2\varphi. $$
Sviluppiamo il primo quadrato e usiamo $\cos^2\varphi + \sin^2\varphi = 1$ per ottenere il risultato.
:::

Per $\varphi = \frac{\pi}{4}$ si ha $x^2 - \sqrt{2}\,xy + y^2 = \frac{1}{2}$. Ha un termine $xy$, e $B^2 - 4AC = 2 - 4 < 0$, quindi per la regola in fondo alla @sec:con-general è un'ellisse, inclinata di $45^\circ$. È la prima curva della @fig:pmc-lissajous.

::: figure fig:pmc-lissajous {fig=s24-pmc-lissajous width=0.95}
Quattro curve di Lissajous $x = \sin(at + \varphi)$, $y = \sin(bt)$ nel quadrato $-1 \le x, y \le 1$. (a) $a = b = 1$, $\varphi = \frac{\pi}{4}$: un'ellisse. (b) $a = 1$, $b = 2$, $\varphi = 0$: una figura a otto. (c) $a = 3$, $b = 2$, $\varphi = 0$. (d) $a = 3$, $b = 4$, $\varphi = \frac{\pi}{4}$. Ciascuna curva tocca il lato sinistro e quello destro $a$ volte, e quello superiore e quello inferiore $b$ volte.
:::

## Il rapporto 1 : 2

Quando $b = 2a$, l'onda verticale è veloce il doppio di quella orizzontale. La fase cambia molto la forma. Per usare facilmente la formula di duplicazione, scrivi la curva come $x = \cos t$, $y = \cos(2t + \varphi)$, che è lo stesso tipo di curva con l'orologio avviato a un altro istante. La @fig:pmc-phases mostra tre fasi.

Per $\varphi = 0$ la curva è $x = \cos t$, $y = \cos 2t$, l'arco della parabola $y = 2x^2 - 1$ dell'@ex:pmc-double, percorso avanti e indietro. Per $\varphi = \frac{\pi}{2}$ si ha $y = \cos\left(2t + \frac{\pi}{2}\right) = -\sin 2t = -2\sin t\cos t$. Elevando al quadrato si ottiene
$$ y^2 = 4x^2(1 - x^2), $$
una figura a otto che attraversa sé stessa nell'origine. Per le fasi intermedie, la curva è una curva chiusa che attraversa sé stessa una volta.

::: figure fig:pmc-phases {fig=s24-pmc-phases width=0.95}
La curva $x = \cos t$, $y = \cos(2t + \varphi)$ per tre fasi. (a) $\varphi = 0$: un arco della parabola $y = 2x^2 - 1$, percorso avanti e indietro. (b) $\varphi = \frac{\pi}{4}$. (c) $\varphi = \frac{\pi}{2}$: la figura a otto $y^2 = 4x^2(1 - x^2)$.
:::

## Quando la curva si chiude?

La curva $x = \sin(at + \varphi)$, $y = \sin(bt)$ si chiude se il punto torna al punto di partenza, muovendosi nello stesso modo, così che da lì in poi ripete lo stesso movimento. Ogni coordinata è periodica: $x$ ha periodo $\frac{2\pi}{a}$, e $y$ ha periodo $\frac{2\pi}{b}$, per il @thm:wav-sinusoid. La curva si ripete a un istante $T > 0$ quando $T$ è un periodo di entrambe.

::: proposition prop:pmc-closed (Un rapporto razionale chiude la curva)
Sia $\frac{a}{b} = \frac{p}{q}$ con $p$ e $q$ interi positivi senza fattori comuni. Allora la curva di Lissajous si ripete con periodo
$$ T = \frac{2\pi p}{a} = \frac{2\pi q}{b}. $$
In un periodo, $x$ assume il valore 1 esattamente $p$ volte e il valore $-1$ esattamente $p$ volte, e $y$ assume ciascuno dei valori 1 e $-1$ esattamente $q$ volte.
:::

::: proof
Da $\frac{a}{b} = \frac{p}{q}$ si ha $qa = pb$, quindi $\frac{2\pi p}{a} = \frac{2\pi q}{b}$. Il tempo $T$ è $p$ periodi di $x$ e $q$ periodi di $y$, così entrambe le coordinate assumono gli stessi valori in $t$ e in $t + T$.

In un intervallo di tempo $t_0 \le t < t_0 + T$, l'angolo $at + \varphi$ percorre un intervallo di lunghezza $aT = 2\pi p$, che contiene esattamente $p$ numeri della forma $\frac{\pi}{2} + 2\pi k$ e $p$ numeri della forma $-\frac{\pi}{2} + 2\pi k$. In questi punti il seno vale 1 e $-1$. Allo stesso modo $bt$ percorre un intervallo di lunghezza $bT = 2\pi q$.
:::

La proposizione spiega a che cosa servono le curve di Lissajous. Un oscilloscopio disegna una curva muovendo un punto lateralmente con un segnale elettrico e verticalmente con un altro. Se i due segnali sono onde, lo schermo mostra una curva di Lissajous. Conta quante volte la curva tocca un lato verticale e un lato orizzontale del suo rettangolo: il rapporto tra i conteggi è il rapporto $a : b$ delle frequenze.

::: example ex:pmc-oscilloscope (Confrontare due frequenze)
Il segnale orizzontale di un oscilloscopio ha frequenza 300 hertz. La curva sullo schermo tocca il lato destro 3 volte e quello superiore 4 volte. Quindi $\frac{a}{b} = \frac{3}{4}$, e il segnale verticale ha frequenza $300 \cdot \frac{4}{3} = 400$ hertz. Questa è la curva (d) della @fig:pmc-lissajous.
:::

::: pitfall pit:pmc-retraced (Una curva percorsa avanti e indietro tocca meno i lati)
Per alcune fasi la curva si muove avanti e indietro lungo un arco, come nella @fig:pmc-phases (a). Gli estremi dell'arco si trovano allora nei vertici del quadrato, dove un contatto con un lato è anche un contatto con il lato superiore o inferiore. Contare i contatti sull'immagine può dare il rapporto sbagliato. Cambia un po' la fase: la curva si apre, e i contatti si possono contare.
:::

Se $\frac{a}{b}$ è irrazionale, nessun tempo $T > 0$ è un periodo di entrambe le coordinate, e la curva non si chiude mai. Continua a girare e riempie sempre di più il quadrato. L'@exr:pmc-never-closes dimostra una parte di questo fatto.

::: check chk:pmc-lissajous
1. Quale curva è $x = \sin\left(t + \frac{\pi}{2}\right)$, $y = \sin t$?
2. Trova il periodo di $x = \sin 4t$, $y = \sin 6t$.
3. Quante volte $x = \sin 2t$, $y = \sin 5t$ tocca il lato destro e quello superiore del suo quadrato in un periodo?
4. Un oscilloscopio mostra una curva che tocca il lato destro 4 volte e quello superiore 3 volte. Il segnale orizzontale ha frequenza 200 hertz. Qual è la frequenza di quello verticale?
:::
