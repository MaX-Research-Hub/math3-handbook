---
title: "La parabola da un punto e una retta"
source: content/S24-precalculus/05-focus-directrix/01-fdx-parabola.md
source_hash: "845e4c2f"
translator: agent
reviewed_by: ""
---

In S15 una parabola era il grafico di $y = ax^2$ e delle sue traslazioni, e nel Capitolo 4 era una sezione di un cono e il limite di una famiglia di ellissi. Nessuna di queste descrizioni dice dove si trova il fuoco di un'antenna parabolica, né perché debba esistere. Questa sezione dà della parabola una terza descrizione, con un punto e una retta: è quella che serve all'antenna.

## Distanza da una retta

La distanza da un punto $P$ a una retta $\ell$ è la distanza minima da $P$ a un punto di $\ell$. Per S16 è la lunghezza $PD$, dove $D$ è il [[foot-of-perpendicular|piede della perpendicolare]] da $P$ a $\ell$. Qualsiasi altro punto $E$ di $\ell$ è più lontano, poiché $PE$ è l'ipotenusa del triangolo rettangolo $PDE$. Indichiamo con $d(P, \ell)$ questa distanza.

Per una retta orizzontale il calcolo è facile. La distanza da $P = (x, y)$ alla retta $y = c$ è $|y - c|$, la differenza delle quote, poiché il piede della perpendicolare è $(x, c)$. Allo stesso modo la distanza da $(x, y)$ alla retta verticale $x = c$ è $|x - c|$.

::: pitfall pit:fdx-distance-line (Distanza perpendicolare)
La distanza da un punto a una retta si misura lungo la perpendicolare, mai lungo un segmento obliquo. Il punto $(3, 4)$ dista 5 dal punto $(0, 0)$ dell'asse $x$, ma dista 4 dall'asse $x$ stesso.
:::

## Fuoco e direttrice

::: definition def:fdx-parabola (Parabola con fuoco e direttrice)
Siano $F$ un punto e $\ell$ una retta che non passa per $F$. La parabola di fuoco $F$ e **direttrice** $\ell$ è l'insieme dei punti $P$ tali che
$$ PF = d(P, \ell). $$
:::

Quindi un punto appartiene alla parabola quando dista dal fuoco quanto dalla direttrice. La @fig:fdx-definition mostra un punto $P$ con la sua proiezione $D$ su $\ell$, per cui $PF = PD$. Il punto della parabola più vicino a $\ell$ è il punto medio $V$ tra $F$ e la proiezione di $F$ su $\ell$: è il vertice. La retta per $F$ perpendicolare a $\ell$ è un asse di simmetria, poiché la riflessione rispetto a questa retta lascia al loro posto $F$ e $\ell$ e conserva tutte le distanze.

::: figure fig:fdx-definition {fig=s24-fdx-definition width=0.7}
La parabola $x^2 = 4y$ con fuoco $F = (0, 1)$ e direttrice $\ell$, la retta $y = -1$. Il punto $P = (2.5, 1.5625)$ ha $PF = PD = 2.5625$, dove $D$ è la sua proiezione su $\ell$. Il vertice $V$ è a metà tra $F$ e $\ell$.
:::

Per trovare l'equazione, mettiamo il vertice nell'origine e il fuoco sull'asse $y$. Se il fuoco è $F = (0, f)$, la direttrice è la retta $y = -f$, dall'altra parte di $V$, alla stessa distanza.

::: theorem thm:fdx-parabola-equation (Equazione di una parabola)
Sia $f \neq 0$. La parabola di fuoco $(0, f)$ e direttrice $y = -f$ è la curva
$$ x^2 = 4fy, \qquad \text{cioè} \qquad y = \frac{x^2}{4f}. $$
:::

::: proof
Per $P = (x, y)$, la [[distance-formula|formula della distanza]] dà $PF = \sqrt{x^2 + (y - f)^2}$, e $d(P, \ell) = |y + f|$. Nessuna delle due è negativa, quindi sono uguali esattamente quando lo sono i loro quadrati:
$$ x^2 + (y - f)^2 = (y + f)^2. $$
Sviluppiamo entrambi i quadrati: $x^2 + y^2 - 2fy + f^2 = y^2 + 2fy + f^2$. Cancelliamo $y^2$ e $f^2$ da entrambe le parti, e l'equazione diventa $x^2 = 4fy$. Ogni passo è invertibile, quindi i punti con $PF = d(P, \ell)$ sono esattamente i punti di $x^2 = 4fy$.
:::

Per $f > 0$ la parabola si apre verso l'alto, verso il fuoco; per $f < 0$ il fuoco è sotto il vertice e la parabola si apre verso il basso. Il numero $|f|$ è la distanza dal vertice al fuoco e dal vertice alla direttrice. Lo chiamiamo distanza focale.

Questo va d'accordo con quello che avevamo trovato prima. In S15, l'@exr:par-focus aveva trovato il punto $\left(0, \frac{1}{4}\right)$ e la retta $y = -\frac{1}{4}$ per $y = x^2$, e il Capitolo 4 aveva trovato il fuoco $(f, 0)$ di $y^2 = 4fx$ nell'@ex:con-parabola-family come limite di una famiglia di ellissi. Ruotata di un quarto di giro, il @thm:fdx-parabola-equation dice la stessa cosa: la parabola $y^2 = 4fx$ ha fuoco $(f, 0)$ e direttrice $x = -f$. Il fuoco del Capitolo 4 ha ora un significato proprio, senza bisogno di ellissi.

::: example ex:fdx-x-squared (La parabola $y = x^2$)
Qui $4f = 1$, quindi $f = \frac{1}{4}$. Il fuoco è $\left(0, \frac{1}{4}\right)$ e la direttrice è $y = -\frac{1}{4}$. Verifichiamo con un punto, $P = (1, 1)$: $PF = \sqrt{1 + \frac{9}{16}} = \frac{5}{4}$, e $d(P, \ell) = 1 + \frac{1}{4} = \frac{5}{4}$.
:::

## Vertice qualsiasi, apertura qualsiasi

Una parabola in [[vertex-form|forma canonica]] è una traslazione di $y = ax^2$. Con la traslazione, fuoco e direttrice si spostano insieme alla curva.

::: proposition prop:fdx-vertex-form (Il fuoco dalla forma canonica)
La parabola $y - k = a(x - h)^2$ con $a \neq 0$ ha fuoco $\left(h, k + \frac{1}{4a}\right)$ e direttrice $y = k - \frac{1}{4a}$. La sua distanza focale è $\frac{1}{4|a|}$.
:::

::: proof
L'equazione $y = ax^2$ è $x^2 = \frac{1}{a}y = 4fy$ con $f = \frac{1}{4a}$, quindi per il @thm:fdx-parabola-equation ha fuoco $(0, f)$ e direttrice $y = -f$. La traslazione di $h$ verso destra e $k$ verso l'alto porta $y = ax^2$ in $y - k = a(x - h)^2$. Porta il fuoco in $(h, k + f)$ e la direttrice in $y = k - f$, e conserva le distanze, quindi la curva traslata ha fuoco e direttrice traslati.
:::

::: example ex:fdx-complete (Prima si completa il quadrato)
Trova il fuoco e la direttrice di $y = 2x^2 - 8x + 5$. Completa il quadrato: $y = 2(x^2 - 4x + 4) - 8 + 5 = 2(x - 2)^2 - 3$. Quindi $h = 2$, $k = -3$ e $a = 2$, con $\frac{1}{4a} = \frac{1}{8}$. Il fuoco è $\left(2, -\frac{23}{8}\right)$ e la direttrice è $y = -\frac{25}{8}$. Il fuoco dista solo $\frac{1}{8}$ dal vertice: una parabola stretta ha un fuoco vicino al vertice.
:::

::: example ex:fdx-from-focus (Dal fuoco e dalla direttrice)
Trova la parabola di fuoco $(1, 2)$ e direttrice $y = -2$. Il vertice è a metà strada, in $(1, 0)$, e il fuoco sta più in alto, alla distanza $f = 2$. Quindi la parabola è $(x - 1)^2 = 8y$. Oppure direttamente: $(x - 1)^2 + (y - 2)^2 = (y + 2)^2$ dà $(x - 1)^2 = 8y$ dopo aver cancellato i quadrati di $y$.
:::

La corda per il fuoco parallela alla direttrice ha una lunghezza semplice. Su $x^2 = 4fy$, con $f > 0$, poni $y = f$: allora $x^2 = 4f^2$ e $x = \pm 2f$. Quindi questa corda ha lunghezza $4f$, il doppio della distanza dal fuoco alla direttrice. Così hai altri due punti per un disegno rapido: disegna il vertice, i punti $(\pm 2f, f)$ alla stessa quota del fuoco, e la curva per i tre punti.

::: pitfall pit:fdx-focal-distance (La distanza focale non è $a$)
Per $y = ax^2$ la distanza focale è $\frac{1}{4a}$, non $a$. Un valore grande di $a$ dà una parabola stretta con il fuoco vicino al vertice; un valore piccolo di $a$ ne dà una larga con il fuoco lontano. Per $y = \frac{x^2}{100}$ il fuoco dista 25 unità dal vertice.
:::

::: check chk:fdx-parabola
1. Trova il fuoco e la direttrice di $x^2 = 20y$ e di $y^2 = 6x$.
2. Trova la parabola di fuoco $(0, -2)$ e direttrice $y = 2$.
3. Trova il fuoco e la direttrice di $y = -x^2 + 2x$.
4. Verifica che il punto $(6, 9)$ di $x^2 = 4y$ disti dal fuoco quanto dalla direttrice.
:::
