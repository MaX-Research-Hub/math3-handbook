---
title: "Le sezioni di un cono"
source: content/S24-precalculus/04-conic-sections/01-con-slices.md
source_hash: "30381be1"
translator: agent
reviewed_by: ""
---

Prendi due rette che si incontrano in un punto $V$ e falle ruotare una attorno all'altra. La retta che ruota descrive una superficie formata da due metà che si incontrano in $V$, come due coni da gelato uniti per la punta. Questa superficie è il cono a due falde. La retta fissa è il suo asse, $V$ è il suo vertice e ogni posizione della retta che ruota è una generatrice del cono. L'angolo $\alpha$ tra una generatrice e l'asse è la semiapertura del cono. In questa sezione l'asse è verticale e $0^\circ < \alpha < 90^\circ$.

::: definition def:con-conic (Sezione conica)
Una **sezione conica**, o conica, è la curva in cui un piano interseca un cono a due falde, purché il piano non passi per il vertice.
:::

I tagli per il vertice danno poche figure ridotte, che incontriamo a fine sezione. Tutti gli altri sono coniche, e la domanda è: quali coniche esistono?

## L'inclinazione del piano

Guarda il cono di lato, lungo una retta perpendicolare all'asse. Il cono diventa una X, cioè due generatrici che si incontrano in $V$, e un piano visto di taglio diventa una retta. La @fig:con-opening è stata disegnata in questo modo. Misura l'inclinazione $\theta$ del piano rispetto all'orizzontale, con $0^\circ \le \theta \le 90^\circ$. Le generatrici nella figura formano l'angolo $90^\circ - \alpha$ con l'orizzontale.

Si distinguono subito tre casi. Se $\theta < 90^\circ - \alpha$, il piano è meno inclinato delle generatrici e le attraversa tutte nella falda superiore del cono: il taglio è una curva chiusa. Se $\theta = 90^\circ - \alpha$, il piano è parallelo a una generatrice e non la incontra mai, e così il taglio si allunga senza fine in una direzione. Se $\theta > 90^\circ - \alpha$, il piano è più inclinato delle generatrici e incontra tutte e due le falde del cono, e così il taglio ha due pezzi. Per vedere che cosa sono queste curve, servono le loro equazioni.

## L'equazione di un taglio

Il piano passi per il punto $D$ dell'asse, all'altezza $d > 0$ sopra $V$. Nel piano, prendi $D$ come origine. L'asse $u$ segue la linea di massima pendenza del piano, e l'asse $v$ è orizzontale e perpendicolare all'asse $u$. Un punto $P$ del piano con coordinate $(u, v)$ si trova allora all'altezza
$$ z = d + u \sin\theta $$
sopra $V$. La sua distanza dall'asse del cono è l'ipotenusa di un triangolo rettangolo, con cateti $u \cos\theta$, nel piano della vista laterale, e $v$, perpendicolare a quel piano. Quindi il quadrato di questa distanza è $u^2 \cos^2\theta + v^2$.

Un punto all'altezza $z$ appartiene al cono esattamente quando la sua distanza dall'asse è $k|z|$, con $k = \tan\alpha$. È la definizione di semiapertura: una generatrice si allontana dall'asse di $\tan\alpha$ per ogni unità di altezza che guadagna. Elevando al quadrato si elimina il valore assoluto, e il punto $P$ appartiene al cono esattamente quando
$$ u^2 \cos^2\theta + v^2 = k^2 (d + u \sin\theta)^2. $$

::: proposition prop:con-cut (L'equazione di un taglio)
Nelle coordinate $(u, v)$ del piano che taglia, la conica ha equazione
$$ v^2 = A u^2 + B u + C, \qquad A = k^2 \sin^2\theta - \cos^2\theta, \quad B = 2k^2 d \sin\theta, \quad C = k^2 d^2. $$
Il numero $A$ è negativo quando $\theta < 90^\circ - \alpha$, nullo quando $\theta = 90^\circ - \alpha$ e positivo quando $\theta > 90^\circ - \alpha$.
:::

::: proof
Sviluppa $(d + u \sin\theta)^2 = d^2 + 2du\sin\theta + u^2 \sin^2\theta$ e porta il termine $u^2\cos^2\theta$ a destra: si ottiene l'equazione. Per il segno di $A$, osserva che sia $\theta$ sia $90^\circ - \alpha$ stanno tra $0^\circ$ e $90^\circ$, dove la tangente cresce. Se $\theta < 90^\circ$, allora $\cos\theta > 0$ e
$$ A = \cos^2\theta \left(k^2 \tan^2\theta - 1\right). $$
Poiché $k \tan\theta > 0$, $A$ ha lo stesso segno di $k\tan\theta - 1$, cioè di $\tan\theta - \tan(90^\circ - \alpha)$, perché $\tan(90^\circ - \alpha) = \frac{1}{\tan\alpha} = \frac{1}{k}$. Se $\theta = 90^\circ$, allora $A = k^2 > 0$, e $90^\circ > 90^\circ - \alpha$.
:::

Per $\theta = 0$ il piano è orizzontale, $A = -1$, $B = 0$, e l'equazione è $u^2 + v^2 = k^2 d^2$. Questa è una circonferenza di raggio $kd$ con centro in $D$, come ci si aspetta. Per le altre inclinazioni completiamo il quadrato in $u$. La @fig:con-curves mostra i quattro tagli della @fig:con-opening, disegnati nei rispettivi piani.

::: figure fig:con-curves {fig=s24-con-curves width=0.95}
I quattro tagli della @fig:con-opening nelle coordinate del piano che taglia, per la semiapertura $30^\circ$ e $d = 1$. (a) $\theta = 0^\circ$: la circonferenza $u^2 + v^2 = \frac{1}{3}$. (b) $\theta = 40^\circ$: una curva chiusa, più lunga lungo la pendenza. (c) $\theta = 60^\circ$: il coefficiente $A$ vale 0, e la curva è una parabola. (d) $\theta = 80^\circ$: due rami, uno per ciascuna falda del cono.
:::

::: example ex:con-three-cuts (Tre tagli di uno stesso cono)
Sia $\alpha = 30^\circ$, quindi $k^2 = \frac{1}{3}$, e sia $d = 1$.

Per $\theta = 60^\circ$ si ottiene $A = \frac{1}{3}\cdot\frac{3}{4} - \frac{1}{4} = 0$ e $B = \frac{2}{3}\cdot\frac{\sqrt{3}}{2} = \frac{1}{\sqrt{3}}$. L'equazione è $v^2 = \frac{u}{\sqrt{3}} + \frac{1}{3}$, cioè $u = \sqrt{3}\,v^2 - \frac{1}{\sqrt{3}}$. Questa è una parabola che si apre verso $u$ positivo, con vertice in $u = -\frac{1}{\sqrt{3}} \approx -0.58$. È la curva $y = ax^2$ di S15 con gli assi scambiati e traslata.

Per $\theta = 40^\circ$ si ottiene $A \approx -0.449$, un numero negativo. Completando il quadrato, $v^2 + 0.449\,(u - 0.477)^2 \approx 0.436$. Ognuno dei due quadrati è al massimo 0.436, quindi la curva è chiusa e limitata: $u$ varia da circa $-0.51$ a $1.46$, e $v$ da circa $-0.66$ a $0.66$.

Per $\theta = 80^\circ$ si ottiene $A \approx 0.293$, e completando il quadrato si ha $0.293\,(u + 1.120)^2 - v^2 \approx 0.034$. Ora $(u + 1.120)^2$ deve essere almeno circa $0.117$, quindi $u$ è almeno $-0.78$ oppure al massimo $-1.46$: due rami, con un vuoto in mezzo.
:::

Le tre equazioni dell'@ex:con-three-cuts sono i modelli di tutto il capitolo. Una somma di due quadrati uguale a un numero positivo, $p(u - u_0)^2 + v^2 = r$, dà una curva chiusa. Una differenza di due quadrati, $p(u - u_0)^2 - v^2 = r$, dà due rami. Un quadrato uguale a un'espressione lineare dà una parabola. Nelle tre sezioni seguenti diamo un nome alle prime due curve, l'ellisse e l'iperbole, e ne diamo definizioni che non parlano del cono.

::: pitfall pit:con-circle-only (Non ogni taglio chiuso è una circonferenza)
Il taglio di un cono fatto da un piano inclinato non è una circonferenza, anche se ogni taglio orizzontale lo è. Nell'@ex:con-three-cuts il taglio per $\theta = 40^\circ$ è lungo circa $1.97$ e largo $1.32$. Il suo centro, a metà lungo $u_0 \approx 0.477$, non è il punto $D$ in cui il piano incontra l'asse del cono.
:::

## Tagli per il vertice

Se il piano passa per $V$, allora $d = 0$ e l'equazione diventa $v^2 = A u^2$.

::: proposition prop:con-degenerate (Tagli per il vertice)
Un piano per il vertice interseca il cono a due falde in un singolo punto se $\theta < 90^\circ - \alpha$, in una retta se $\theta = 90^\circ - \alpha$, e in due rette che si incontrano in $V$ se $\theta > 90^\circ - \alpha$.
:::

::: proof
Se $A < 0$, allora $v^2 = Au^2$ impone $v^2 \le 0$ e $Au^2 \ge 0$, quindi $u = v = 0$. Se $A = 0$, allora $v = 0$, l'asse $u$. Se $A > 0$, allora $v = \pm\sqrt{A}\,u$, due rette per l'origine del piano, che è $V$.
:::

La @fig:con-degenerate mostra i tre casi. Sono i limiti delle quattro coniche quando il piano scivola verso il vertice. La circonferenza e l'ellisse si riducono a un punto, la parabola si chiude in una retta, e l'iperbole si appiattisce in una coppia di rette. Chiamiamo questi limiti coniche degeneri. Tornano nella @sec:con-general, dove un'equazione dall'aspetto di una conica si rivela una di queste.

::: figure fig:con-degenerate {fig=s24-con-degenerate width=0.85}
Piani per il vertice. (a) Un piano poco inclinato incontra il cono solo in $V$. (b) Un piano lungo una generatrice tocca il cono lungo quella retta. (c) Un piano più inclinato taglia tutte e due le falde in due rette per $V$.
:::

::: check chk:con-slices
1. Un cono a due falde ha semiapertura $45^\circ$. Per quali inclinazioni $\theta$ il taglio è un'ellisse, una parabola, un'iperbole?
2. Sia $\alpha = 45^\circ$, $d = 2$ e $\theta = 30^\circ$. Trova l'equazione del taglio e stabilisci che tipo di curva è.
3. Perché un taglio orizzontale di un cono è una circonferenza? Rispondi usando l'equazione e la figura.
4. Un piano per il vertice ha $\theta = 70^\circ$ e $\alpha = 30^\circ$. Che cosa è il taglio?
:::
