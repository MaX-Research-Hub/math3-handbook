---
title: "Il triangolo aureo: 18°, 36°, 54° e 72°"
source: content/S19-trigonometry/02-special-angles/04-spa-golden.md
source_hash: "0915d3b7"
translator: agent
reviewed_by: ""
---

La bisezione della Sezione 3 parte da $30^\circ$ oppure $45^\circ$. Non arriva mai a $36^\circ$ o $72^\circ$, gli angoli del pentagono regolare. Per questi angoli serve un nuovo triangolo. Una retta taglia questo triangolo in una copia più piccola di sé stesso e in un triangolo isoscele.

## Un triangolo che contiene una copia di sé stesso

Un **triangolo aureo** è un triangolo isoscele il cui angolo al vertice è $36^\circ$. I suoi angoli alla base sono uguali e la loro somma è $180^\circ - 36^\circ = 144^\circ$, quindi ciascuno è $72^\circ$. La @fig:spa-golden (a) mostra un triangolo aureo con i lati uguali di lunghezza 1.

::: figure fig:spa-golden {fig=s19-spa-golden width=0.95}
(a) Il triangolo aureo $ABC$ con $AB = AC = 1$ e l'angolo al vertice $36^\circ$. La bisettrice dell'angolo $B$ incontra $AC$ in $D$, e $AD = BD = BC = x$. (b) Un pentagono regolare $ABCDE$ con il lato 1. Le diagonali $AC$ e $AD$ formano l'angolo $36^\circ$ in $A$.
:::

::: theorem thm:spa-golden (La base del triangolo aureo)
In un triangolo aureo con i lati uguali di lunghezza 1, la base è
$$ x = \frac{\sqrt5 - 1}{2} \approx 0.618 . $$
:::

::: proof
Sia $ABC$ il triangolo, con $AB = AC = 1$ e $\angle A = 36^\circ$, come nella @fig:spa-golden (a). Sia $x = BC$. La bisettrice dell'angolo $B$ incontra $AC$ in $D$, e divide l'angolo $72^\circ$ in due angoli di $36^\circ$.

Nel triangolo $ABD$, gli angoli in $A$ e in $B$ sono entrambi $36^\circ$. Quindi $AD = BD$ (per il @thm:iso-converse).

Nel triangolo $BCD$, l'angolo in $B$ è $36^\circ$ e l'angolo in $C$ è $72^\circ$. Quindi l'angolo in $D$ è $180^\circ - 36^\circ - 72^\circ = 72^\circ$. Gli angoli in $C$ e in $D$ sono uguali, quindi $BD = BC = x$. Con il passo precedente, $AD = x$ e $DC = 1 - x$.

I triangoli $ABC$ e $BCD$ hanno gli stessi angoli $36^\circ$, $72^\circ$ e $72^\circ$, quindi sono simili per il criterio AA (per il @thm:smr-aa). In $ABC$ il rapporto tra la base e un lato uguale è $\frac{x}{1}$. In $BCD$ la base è $DC$, il lato opposto all'angolo $36^\circ$, e i lati uguali sono $BC = BD = x$. Quindi
$$ \frac{x}{1} = \frac{1 - x}{x}, \qquad x^2 = 1 - x, \qquad x^2 + x - 1 = 0 . $$
Con la formula risolutiva dell'equazione di secondo grado (per il @thm:qf-formula), $x = \frac{-1 \pm \sqrt5}{2}$. Una lunghezza è positiva, quindi $x = \frac{\sqrt5 - 1}{2}$.
:::

Hai incontrato questo triangolo nell'@exr:smr-golden della S16. Il numero $\frac{1}{x} = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618$ è il rapporto aureo di S15, Capitolo 7, che dà al triangolo il suo nome.

## I rapporti di 36° e 72°

Ogni triangolo isoscele nella @fig:spa-golden (a) si divide in due triangoli rettangoli. La retta dal vertice al punto medio della base è perpendicolare alla base (per il @cor:cgr-isosceles-half). Questo dà i rapporti.

::: corollary cor:spa-golden-values (I coseni di 36° e 72°)
$$ \cos 72^\circ = \sin 18^\circ = \frac{\sqrt5 - 1}{4} \approx 0.3090, \qquad \cos 36^\circ = \sin 54^\circ = \frac{\sqrt5 + 1}{4} \approx 0.8090 . $$
:::

::: proof
Sia $M$ il punto medio di $BC$. Il triangolo $ABM$ ha l'angolo retto in $M$, l'angolo $72^\circ$ in $B$ e l'ipotenusa $AB = 1$. Il cateto adiacente è $BM = \frac{x}{2}$. Quindi $\cos 72^\circ = \frac{x}{2} = \frac{\sqrt5 - 1}{4}$.

Inoltre, il triangolo $ABD$ è isoscele con $DA = DB = x$, la base $AB = 1$ e gli angoli alla base $36^\circ$. Sia $N$ il punto medio di $AB$. Il triangolo $ADN$ ha l'angolo retto in $N$, l'angolo $36^\circ$ in $A$, l'ipotenusa $AD = x$ e il cateto adiacente $AN = \frac12$. Quindi
$$ \cos 36^\circ = \frac{1/2}{x} = \frac{1}{2x} = \frac12 \cdot \frac{\sqrt5 + 1}{2} = \frac{\sqrt5 + 1}{4} . $$
I seni di $18^\circ$ e $54^\circ$ seguono dalla @prop:rtt-complement.
:::

Gli altri rapporti seguono dalla @prop:rtt-basic. Per esempio, $\sin^2 36^\circ = 1 - \frac{(\sqrt5 + 1)^2}{16} = 1 - \frac{6 + 2\sqrt5}{16} = \frac{10 - 2\sqrt5}{16}$, quindi
$$ \sin 36^\circ = \frac{\sqrt{10 - 2\sqrt5}}{4} \approx 0.5878 . $$
C'è una regola breve tra i due coseni:
$$ \cos 36^\circ - \cos 72^\circ = \frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac12 . $$ {#eq:spa-difference}

::: pitfall pit:spa-golden-order (A quale angolo appartiene ciascun valore)
I due coseni differiscono solo per un segno, quindi è facile scambiarli. Controlla con l'ordine di grandezza: $72^\circ$ è vicino a $90^\circ$, quindi il suo coseno è piccolo (per la @prop:rtt-increasing). Il valore minore $\frac{\sqrt5 - 1}{4} \approx 0.31$ appartiene a $72^\circ$.
:::

## Il pentagono regolare

Il triangolo aureo si trova in ogni pentagono regolare. Gli angoli di un pentagono regolare sono ciascuno di $108^\circ$ (per il @cor:pll-regular).

::: example ex:spa-pentagon (La diagonale di un pentagono regolare)
Un pentagono regolare $ABCDE$ ha il lato 1. Trova la lunghezza $d$ di una diagonale.

Il triangolo $ABC$ ha $BA = BC = 1$ e l'angolo $108^\circ$ in $B$, quindi i suoi angoli alla base sono $\frac{180^\circ - 108^\circ}{2} = 36^\circ$. Quindi $\angle BAC = 36^\circ$, e allo stesso modo $\angle EAD = 36^\circ$. L'angolo del pentagono in $A$ è $108^\circ$, quindi $\angle CAD = 108^\circ - 36^\circ - 36^\circ = 36^\circ$, come nella @fig:spa-golden (b).

I triangoli $ABC$ e $AED$ sono congruenti per il criterio LAL, quindi $AC = AD = d$. Ora $ACD$ è un triangolo aureo con i lati uguali $d$ e la base $CD = 1$. È $d$ volte più grande del triangolo aureo con i lati uguali di lunghezza 1, quindi $1 = d \cdot \frac{\sqrt5 - 1}{2}$. Quindi
$$ d = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618 . $$
La diagonale è il lato moltiplicato per il rapporto aureo. C'è un secondo modo di vederlo. L'altezza da $B$ divide il triangolo $ABC$ in due triangoli rettangoli con ipotenusa $BA = 1$, l'angolo $36^\circ$ in $A$ e il cateto adiacente $\frac{d}{2}$. Quindi $d = 2 \cos 36^\circ$, lo stesso numero.
:::

## Quali angoli hanno valori esatti

Ora abbiamo valori esatti per tutti i multipli di $15^\circ$ e di $18^\circ$ tra $0^\circ$ e $90^\circ$, e per $22.5^\circ$ e $67.5^\circ$. Il Capitolo 9 dà una regola per il seno di una differenza. Con questa regola, $\sin 3^\circ = \sin(18^\circ - 15^\circ)$ ha anch'esso un valore esatto con radici quadrate, e così ogni multiplo di $3^\circ$. L'angolo $1^\circ$ è diverso: il suo seno non ha un'espressione con interi e radici quadrate. Per questi angoli, la calcolatrice dà l'unico valore pratico.

::: check chk:spa-golden
1. Perché gli angoli alla base di un triangolo aureo sono $72^\circ$?
2. Usa $\cos 36^\circ = \frac{\sqrt5 + 1}{4}$ per trovare $\cos^2 36^\circ$, e verifica che $\cos^2 36^\circ = \frac{1 + \cos 72^\circ}{2}$.
3. Un pentagono regolare ha il lato di 10 cm. Quanto è lunga una diagonale, al millimetro più vicino?
:::
