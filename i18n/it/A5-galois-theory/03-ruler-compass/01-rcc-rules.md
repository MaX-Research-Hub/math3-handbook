---
title: Le regole del gioco
source: content/A5-galois-theory/03-ruler-compass/01-rcc-rules.md
source_hash: "42e00eee"
translator: agent
reviewed_by: ""
---

In S16 abbiamo visto le regole della riga e del compasso (@sec:cns-rules). Partiamo da alcuni punti dati. Ogni passo traccia una retta per due punti che abbiamo, oppure una circonferenza con un centro che abbiamo e un raggio uguale alla distanza tra due punti che abbiamo. I nuovi punti sono quelli in cui si incontrano due delle rette e circonferenze tracciate fino a quel momento. La riga non ha tacche, e una costruzione termina dopo un numero finito di passi.

## I punti come numeri complessi

Per usare l'algebra introduciamo le coordinate nel piano e identifichiamo il punto $(x, y)$ con il numero complesso $x + iy$. Partiamo dai due punti 0 e 1. Fissano un'unità di lunghezza e una direzione, e nient'altro è dato.

::: definition def:rcc-constructible-number (Numero costruibile)
Un numero complesso $z$ è un **numero costruibile** quando il punto $z$ può essere raggiunto dai punti 0 e 1 mediante un numero finito di passi con riga e compasso. Un numero reale è costruibile quando è costruibile come numero complesso.
:::

::: lean def:rcc-constructible-number
:::

Nel piano serve un secondo asse, e possiamo disegnarlo. La retta per 0 e 1 è l'asse reale, e la sua perpendicolare in 0 è l'asse immaginario (@prop:cns-perpendiculars). La circonferenza di centro 0 passante per 1 incontra l'asse immaginario in $i$ e $-i$, quindi $i$ è un numero costruibile. Da un punto $z = x + iy$ tracciamo le perpendicolari ai due assi. Otteniamo i punti $x$ e $iy$, e la circonferenza di centro 0 passante per $iy$ dà $y$ sull'asse reale. Per tornare da $x$ e $y$ a $z$, tracciamo le perpendicolari in $x$ e in $iy$ e prendiamo il loro punto d'incontro. Perciò:

::: proposition prop:rcc-coordinates (Coordinate) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Un numero complesso $x + iy$ con $x, y \in \mathbb{R}$ è costruibile esattamente quando i numeri reali $x$ e $y$ sono costruibili. Un numero reale positivo è costruibile esattamente quando è una lunghezza costruibile nel senso di S16 (@def:cns-constructible).
:::

La seconda frase vale perché il compasso trasporta una lunghezza da qualsiasi luogo al segmento da 0 lungo l'asse reale, e viceversa. D'ora in poi usiamo «costruibile» nel senso della @def:rcc-constructible-number, per i numeri reali e per quelli complessi.

## Che cosa può produrre un passo

La @fig:rcc-moves mostra i tre modi di ottenere un nuovo punto. Due rette si incontrano in al più un punto. Una retta e una circonferenza si incontrano in al più due punti, e lo stesso vale per due circonferenze. La sezione seguente trasforma ogni figura in un'equazione e ne determina il grado.

::: figure fig:rcc-moves {fig=a5-rcc-moves width=0.95}
I tre modi di produrre un nuovo punto. A sinistra: due rette si incontrano in un punto, il che equivale a risolvere due equazioni lineari. Al centro: una retta e una circonferenza si incontrano in al più due punti, il che equivale a risolvere un'equazione di secondo grado. A destra: due circonferenze si incontrano in al più due punti; sottraendo le loro equazioni si ottiene la retta per i due punti, la corda comune, quindi questo caso si riduce a quello centrale.
:::

## I tre problemi

Con questo linguaggio, i tre problemi dei Greci [@heath1921v1, Capitolo VII] diventano domande su singoli numeri.

1. Raddoppio del cubo. Un cubo di spigolo 1 ha volume 1, e un cubo di volume 2 ha spigolo $\sqrt[3]{2}$. Il numero $\sqrt[3]{2}$ è costruibile?
2. Trisezione dell'angolo. Un angolo $\theta$ è dato dai punti 0, 1 ed $e^{i\theta}$. Per trisecare ogni angolo dovremmo costruire $e^{i\theta/3}$ a partire da 0, 1 ed $e^{i\theta}$. Per $\theta = 60^\circ$ il punto $e^{i\pi/3} = \frac12 + \frac{\sqrt 3}{2}i$ è costruibile. Lo è anche $e^{i\pi/9}$, cioè lo è $\cos 20^\circ$?
3. Quadratura del cerchio. Un cerchio di raggio 1 ha area $\pi$, e un quadrato di lato $s$ ha area $s^2$. Il numero $\sqrt\pi$ è costruibile?

Le domande riguardano i punti che si ottengono da 0 e 1. Una costruzione generale può partire da più punti, come un angolo $e^{i\theta}$. La teoria delle due sezioni seguenti funziona con qualsiasi insieme finito di punti iniziali, purché si sostituisca $\mathbb{Q}$ con il campo generato dai punti iniziali (@exr:rcc-trisect-criterion).

::: pitfall pit:rcc-approximate (Vicino non è esatto)
Una costruzione che dà $\sqrt[3]{2}$ con sei cifre decimali esatte non raddoppia il cubo. La domanda riguarda costruzioni esatte, e la risposta è un teorema sui numeri esatti. Ogni numero reale è limite di numeri costruibili, poiché i razionali sono costruibili. Perciò nessuna misurazione può distinguere una costruzione esatta da una buona approssimazione.
:::

::: check chk:rcc-rules
1. Dimostra che $1 + i$ e $\frac12$ sono costruibili.
2. Il punto $z$ è costruibile. Dimostra che il suo complesso coniugato $\bar z$ e $-z$ sono costruibili.
3. Due circonferenze hanno equazioni $x^2 + y^2 = 4$ e $(x - 2)^2 + y^2 = 4$. Sottraile e trova la corda comune. Dove si incontrano le circonferenze?
:::
