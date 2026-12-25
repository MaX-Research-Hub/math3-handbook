---
title: "Le direttrici dell'ellisse e dell'iperbole"
source: content/S24-precalculus/05-focus-directrix/04-fdx-ellipse-hyperbola.md
source_hash: "ab97424a"
translator: agent
reviewed_by: ""
---

Il @thm:fdx-eccentricity partiva da un fuoco e una direttrice e trovava un'ellisse o un'iperbole. Questa sezione fa il percorso inverso. Parte dalle ellissi e dalle iperboli del Capitolo 4, con il centro nell'origine, e trova le loro eccentricità e direttrici. Per simmetria ciascuna ha due fuochi, quindi ha anche due direttrici.

## L'ellisse

Prendi l'ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ con $a > b > 0$, i suoi fuochi $F_1 = (-c, 0)$ e $F_2 = (c, 0)$, e $c^2 = a^2 - b^2$. Sia $e = \frac{c}{a}$. Poiché $0 < c < a$, il numero $e$ è compreso tra 0 e 1.

::: theorem thm:fdx-ellipse-directrix (Direttrici di un'ellisse)
L'ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ è l'insieme dei punti $P$ tali che $PF_2 = e \cdot d(P, \ell_2)$, dove $\ell_2$ è la retta $x = \frac{a}{e}$. Allo stesso modo è l'insieme dei punti tali che $PF_1 = e \cdot d(P, \ell_1)$, dove $\ell_1$ è la retta $x = -\frac{a}{e}$. Quindi la sua eccentricità è $e = \frac{c}{a}$ e le sue direttrici sono le rette $x = \pm\frac{a}{e} = \pm\frac{a^2}{c}$.
:::

::: proof
La condizione $PF_2 = e\left|x - \frac{a}{e}\right| = |ex - a|$ è equivalente al suo quadrato, $(x - c)^2 + y^2 = (ex - a)^2$. Sviluppa entrambi i membri, usando $ea = c$ ed $e^2 = \frac{c^2}{a^2}$:
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
I termini $-2cx$ si cancellano. Raccogliamo: $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$, cioè $\frac{b^2}{a^2}x^2 + y^2 = b^2$. Dividiamo per $b^2$ per ottenere $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Ogni passo è invertibile. Il fuoco sinistro e la direttrice sinistra seguono per la riflessione $x \mapsto -x$, che manda l'ellisse in sé stessa.
:::

Il risultato va d'accordo con il @thm:con-ellipse-equation, che dava $PF_2 = a - \frac{c}{a}x = a - ex$ per ogni punto dell'ellisse. Scritta come $PF_2 = e\left(\frac{a}{e} - x\right)$, dice che la distanza dal fuoco è $e$ volte la distanza dalla retta $x = \frac{a}{e}$. Poiché $e < 1$, la direttrice $x = \frac{a}{e}$ è oltre il vertice $(a, 0)$: le direttrici di un'ellisse stanno fuori dalla curva.

::: example ex:fdx-ellipse-numbers (L'ellisse $\frac{x^2}{25} + \frac{y^2}{9} = 1$)
Qui $a = 5$, $b = 3$ e $c = 4$, quindi $e = \frac{4}{5}$ e le direttrici sono $x = \pm\frac{25}{4}$. Prendi il punto $P = \left(3, \frac{12}{5}\right)$ dell'ellisse, mostrato nella @fig:fdx-ellipse-dir. La sua distanza da $F_2 = (4, 0)$ è $\sqrt{1 + 5.76} = 2.6$. La sua distanza dalla direttrice destra è $PQ = 6.25 - 3 = 3.25$, e infatti $0.8 \times 3.25 = 2.6$.
:::

::: figure fig:fdx-ellipse-dir {fig=s24-fdx-ellipse-dir width=0.75}
L'ellisse $\frac{x^2}{25} + \frac{y^2}{9} = 1$ con $e = 0.8$ e le sue direttrici $x = \pm 6.25$. Per il punto $P$, la distanza $PF_2 = 2.6$ è $0.8$ volte la distanza $PQ = 3.25$ dalla direttrice destra.
:::

## L'iperbole

Prendi l'iperbole $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ con i fuochi $(\pm c, 0)$ e $c^2 = a^2 + b^2$. Sia $e = \frac{c}{a}$; ora $c > a$, quindi $e > 1$.

::: proposition prop:fdx-hyperbola-directrix (Direttrici di un'iperbole)
L'iperbole $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ è l'insieme dei punti $P$ tali che $PF_2 = e \cdot d(P, \ell_2)$, dove $\ell_2$ è la retta $x = \frac{a}{e}$, e anche l'insieme dei punti tali che $PF_1 = e \cdot d(P, \ell_1)$, dove $\ell_1$ è la retta $x = -\frac{a}{e}$. La sua eccentricità è $e = \frac{c}{a} > 1$.
:::

::: proof
L'algebra è la stessa che per l'ellisse. Eleviamo al quadrato $PF_2 = |ex - a|$ e sviluppiamo, con $ea = c$:
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
Raccogliamo: $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$. Ora $a^2 - c^2 = -b^2$, quindi si ha $-\frac{b^2}{a^2}x^2 + y^2 = -b^2$. Dividiamo per $-b^2$ per ottenere $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$. Il fuoco sinistro e la direttrice sinistra seguono per simmetria.
:::

Questo coincide con la formula $PF_2 = \left|\frac{c}{a}x - a\right|$ del @thm:con-hyperbola-equation. Poiché $e > 1$, la direttrice $x = \frac{a}{e}$ sta tra il centro e il vertice $(a, 0)$: le direttrici di un'iperbole stanno tra i suoi rami.

::: example ex:fdx-hyperbola-numbers (L'iperbole $\frac{x^2}{16} - \frac{y^2}{9} = 1$)
Qui $a = 4$, $b = 3$ e $c = 5$, quindi $e = \frac{5}{4}$ e le direttrici sono $x = \pm\frac{16}{5} = \pm 3.2$. Il punto $P = \left(5, \frac{9}{4}\right)$ appartiene all'iperbole, poiché $\frac{25}{16} - \frac{81}{144} = \frac{25}{16} - \frac{9}{16} = 1$. Si trova proprio sopra $F_2 = (5, 0)$, quindi $PF_2 = 2.25$. La sua distanza dalla direttrice destra è $PQ = 5 - 3.2 = 1.8$, e $1.25 \times 1.8 = 2.25$. La @fig:fdx-hyperbola-dir lo mostra.
:::

::: figure fig:fdx-hyperbola-dir {fig=s24-fdx-hyperbola-dir width=0.75}
L'iperbole $\frac{x^2}{16} - \frac{y^2}{9} = 1$ con $e = 1.25$ e le sue direttrici $x = \pm 3.2$, tra i rami. Per il punto $P$, la distanza $PF_2 = 2.25$ è $1.25$ volte la distanza $PQ = 1.8$.
:::

::: pitfall pit:fdx-ae (Fuochi in $\pm ae$, direttrici in $\pm\frac{a}{e}$)
I fuochi di entrambe le curve sono in $x = \pm c = \pm ae$, e le direttrici in $x = \pm\frac{a}{e}$. Le due quantità sono facili da scambiare. Un modo per ricordarlo: il prodotto delle loro distanze dal centro è $ae \cdot \frac{a}{e} = a^2$, quindi il vertice $(a, 0)$ sta tra il fuoco destro e la direttrice destra, per entrambe le curve.
:::

## Leggere la forma da $e$

L'eccentricità fissa il rapporto $\frac{b}{a}$, che determina la forma. Per un'ellisse, $b^2 = a^2 - c^2 = a^2(1 - e^2)$, e per un'iperbole, $b^2 = c^2 - a^2 = a^2(e^2 - 1)$, quindi
$$ \frac{b}{a} = \sqrt{1 - e^2} \quad\text{(ellisse)}, \qquad \frac{b}{a} = \sqrt{e^2 - 1} \quad\text{(iperbole)}. $$
Quindi $\frac{b}{a}$ determina $e$, ed $e$ determina $\frac{b}{a}$. Questo dimostra il viceversa della @prop:fdx-same-shape: ellissi simili hanno lo stesso rapporto $\frac{b}{a}$, quindi lo stesso $e$. La tabella mostra come un'ellisse si appiattisce al crescere di $e$.

| $e$ | 0 | 0.3 | 0.6 | 0.8 | 0.95 | 0.99 |
|---|---|---|---|---|---|---|
| $\frac{b}{a}$ | 1 | 0.954 | 0.8 | 0.6 | 0.312 | 0.141 |

Un'ellisse con $e = 0.3$ è difficile da distinguere da una circonferenza, poiché è meno del 5% più stretta che lunga. L'appiattimento diventa visibile solo per $e$ superiore a circa 0.6. Per un'iperbole, $e = \sqrt{2}$ dà $b = a$, con gli asintoti $y = \pm x$ ad angolo retto: questa è la forma di $xy = 1$ del Capitolo 4.

::: example ex:fdx-from-directrix (Un'ellisse da un fuoco e una direttrice)
Trova la conica con fuoco $(2, 0)$, direttrice $x = 8$ ed $e = \frac{1}{2}$. La condizione è $(x - 2)^2 + y^2 = \frac{1}{4}(x - 8)^2$. Moltiplica per 4 e sviluppa: $4x^2 - 16x + 16 + 4y^2 = x^2 - 16x + 64$. I termini in $x$ si cancellano, e $3x^2 + 4y^2 = 48$, cioè $\frac{x^2}{16} + \frac{y^2}{12} = 1$. Verifica: $a = 4$, $c = \sqrt{16 - 12} = 2$, $e = \frac{2}{4}$, e $\frac{a}{e} = 8$.
:::

::: check chk:fdx-ellipse-hyperbola
1. Trova l'eccentricità e le direttrici di $\frac{x^2}{100} + \frac{y^2}{36} = 1$.
2. Trova l'eccentricità e le direttrici di $\frac{x^2}{9} - \frac{y^2}{16} = 1$.
3. Un'ellisse ha $a = 10$ ed $e = 0.6$. Trova $b$, i fuochi e le direttrici.
4. Una direttrice di un'ellisse può intersecare l'ellisse? Una direttrice di un'iperbole può intersecare l'iperbole?
:::
