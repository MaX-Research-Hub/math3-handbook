---
title: Soluzioni
source: content/S14-linear-functions/11-half-planes/solutions.md
source_hash: "9c47a5d7"
translator: agent
reviewed_by: ""
---

::: answer chk:hpl-above
1. Per $(0, 0)$: $0 > -1$, è una soluzione. Per $(1, 5)$: $5 > 1$, è una soluzione. Per $(2, 3)$: $3 > 3$ è falso, quindi non è una soluzione. Si trova sulla retta di confine.
2. I punti sulla retta orizzontale $y = 3$ o sotto la retta: è un semipiano chiuso.
3. $y > 2x + 1$.
4. Continua per $y \geq x - 4$, tratteggiata per $y < 5x$.
:::

::: answer chk:hpl-test
1. $0 + 0 \geq 4$ è falso, quindi le soluzioni stanno dal lato della retta $x + 2y = 4$ che non contiene $(0, 0)$, sopra la retta.
2. $2y < 8 - 4x$, quindi $y < -2x + 4$. Le soluzioni stanno sotto la retta di confine.
3. I punti a sinistra della retta verticale $x = -1$. La retta è tratteggiata, perché la disequazione è stretta.
4. Qui $q = 3 > 0$, quindi $-x + 3y \leq 6$ darebbe il lato inferiore. La disequazione ha $\geq$, quindi le soluzioni sono nell'altro lato, sulla retta o sopra di essa. Direttamente: $3y \geq x + 6$ dà $y \geq \frac{1}{3}x + 2$.
:::

::: answer chk:hpl-systems
1. Per $(2, 2)$: $2 \geq 1$, $2 \leq 3$ e $4 \leq 7$, quindi è una soluzione. Per $(5, 3)$: $5 + 3 = 8$, e $8 \leq 7$ è falso, quindi non lo è.
2. $(0, 0)$, $(8, 0)$ e $(0, 4)$. Gli ultimi due sono i punti in cui $x + 2y = 8$ interseca gli assi.
3. No. Per una soluzione dovrebbe valere $2x + 1 \leq y \leq 2x - 3$, quindi $1 \leq -3$, che è falso.
4. Sì, per la @prop:hpl-midpoint. Il punto medio è $(3, 2)$, e $3 + 2 = 5 \leq 5$.
:::

::: answer chk:hpl-stories
1. $3x + 5y \leq 60$, $x \geq 0$ e $y \geq 0$, con $x$ e $y$ numeri interi.
2. Il punto medio è $(4, 8)$, con un guadagno di $120 + 160 = 280$. È $240 + \frac{1}{2} \times (320 - 240)$, come afferma la @prop:hpl-segment per $t = \frac{1}{2}$.
3. Il guadagno $10x + 30y$ nei vertici è 0, 100 in $(10, 0)$, 200 in $(8, 4)$ e 360 in $(0, 12)$. Il vertice migliore è $(0, 12)$: nessun tavolo e 12 sedie.
4. Nei vertici, $x + 2y$ vale 0, 6, 10 e 10. Il valore massimo è 10, in $(4, 3)$ e in $(0, 5)$, e per la @prop:hpl-segment anche in ogni punto del lato che li unisce.
:::

::: solution exr:hpl-points
Per $(0, 0)$: $0 \leq -2$ è falso. Per $(1, 1)$: $1 \leq 1$ è vero. Per $(2, 5)$: $5 \leq 4$ è falso. Per $(3, 0)$: $0 \leq 7$ è vero. Quindi $(1, 1)$ e $(3, 0)$ sono soluzioni.
:::

::: solution exr:hpl-solid-dashed
1. Tratteggiata, sotto.
2. Continua, sopra.
3. Tratteggiata, a destra della retta verticale $x = 4$.
4. Continua, sotto.
:::

::: solution exr:hpl-graph1
Per $y > x - 2$, disegna tratteggiata la retta per $(0, -2)$ e $(2, 0)$ e ombreggia la regione sopra la retta. Per $y \leq 3$, disegna continua la retta orizzontale $y = 3$ e ombreggia la regione sotto la retta.
:::

::: solution exr:hpl-write
La pendenza è $\frac{0 - 2}{4 - 0} = -\frac{1}{2}$ e l'intercetta è 2. Quindi la disequazione è $y \leq -\frac{1}{2}x + 2$, oppure $x + 2y \leq 4$.
:::

::: solution exr:hpl-solve-y
1. $3y < 9 - 6x$, quindi $y < -2x + 3$.
2. $-2y \geq 8 + 4x$. Dividendo per $-2$ si inverte il verso della disequazione: $y \leq -2x - 4$.
:::

::: solution exr:hpl-test1
Per $5x - y \geq 10$: $0 \geq 10$ è falso, quindi le soluzioni stanno dal lato che non contiene $(0, 0)$, sulla retta o sotto di essa. Per $x + y < 3$: $0 < 3$ è vero, quindi le soluzioni stanno dal lato di $(0, 0)$.
:::

::: solution exr:hpl-bag
$2x + y \leq 12$ con $x \geq 0$ e $y \geq 0$. Per 4 libri e 3 bottiglie, $8 + 3 = 11 \leq 12$, quindi sì. Per 5 libri e 3 bottiglie, $10 + 3 = 13$, quindi no.
:::

::: solution exr:hpl-count
La regione è il triangolo con vertici $(0, 0)$, $(5, 0)$ e $(0, 5)$. Per $y = 0, 1, 2, 3, 4, 5$ ci sono $6, 5, 4, 3, 2, 1$ punti a coordinate intere, quindi 21 in tutto.
:::

::: solution exr:hpl-corners
La regione è sulla retta $y = x - 2$ o sopra, sulla retta $y = 4$ o sotto, e sulla retta $x = 0$ o a destra. Le rette $y = x - 2$ e $y = 4$ si incontrano in $(6, 4)$. La retta $y = x - 2$ interseca $x = 0$ in $(0, -2)$, e $y = 4$ interseca $x = 0$ in $(0, 4)$. La regione è il triangolo con questi tre vertici.
:::

::: solution exr:hpl-empty
1. Nessuna soluzione: servirebbe $2x + 3 < y < 2x + 1$, quindi $3 < 1$.
2. Le soluzioni sono i punti strettamente compresi tra le rette parallele $y = 2x + 1$ e $y = 2x + 3$, una striscia.
3. Le soluzioni sono i punti della retta $x + y = 2$.
:::

::: solution exr:hpl-from-corners
Il lato da $(6, 0)$ a $(0, 3)$ giace sulla retta $x + 2y = 6$. Il triangolo è la regione definita da $x \geq 0$, $y \geq 0$ e $x + 2y \leq 6$.
:::

::: solution exr:hpl-strip
$y > x$ e $y < x + 4$. Il punto $(1, 3)$ è una soluzione, perché $3 > 1$ e $3 < 5$. Il punto $(1, 6)$ non lo è, perché $6 < 5$ è falso.
:::

::: solution exr:hpl-midpoint
$2 + 7 = 9 \leq 10$ e $10 + 0 = 10 \leq 10$. Il punto medio è $\left(3, \frac{7}{2}\right)$, e $6 + \frac{7}{2} = \frac{19}{2} \leq 10$.
:::

::: solution exr:hpl-tickets
$10x + 4y \leq 120$, $x \geq 2$ e $y \geq 0$. I vertici sono $(2, 0)$, $(12, 0)$ dove $10x = 120$, e $(2, 25)$ dove $20 + 4y = 120$. Per 6 adulti e 15 bambini, $60 + 60 = 120 \leq 120$ e $6 \geq 2$, quindi sì, possono andare, e usano tutto il budget.
:::

::: solution exr:hpl-workshop2
I vertici sono gli stessi: $(0, 0)$, $(10, 0)$, $(8, 4)$ e $(0, 12)$. Il guadagno $40x + 10y$ vale 0, 400, 360 e 120. Il piano migliore è 10 tavoli e nessuna sedia, con un guadagno di 400.
:::

::: solution exr:hpl-segment
$v_A = 0 + 12 = 12$ e $v_B = 12 + 3 = 15$. Il punto a un terzo del tratto da $A$ a $B$ è $\left(0 + \frac{1}{3} \times 6, 4 + \frac{1}{3} \times (-3)\right) = (2, 3)$, dove $v = 4 + 9 = 13$. Per la @prop:hpl-segment, $v = 12 + \frac{1}{3} \times (15 - 12) = 13$, lo stesso risultato.
:::

::: solution exr:hpl-garden
Le disequazioni sono $x + y \leq 20$, $3x + y \leq 36$, $x \geq 0$ e $y \geq 0$. I vertici sono $(0, 0)$, $(12, 0)$ dove $3x = 36$, $(0, 20)$ dove $y = 20$, e il punto d'incontro di $x + y = 20$ e $3x + y = 36$. Sottraendo si ottiene $2x = 16$, quindi $x = 8$ e $y = 12$.

Il valore $5x + 3y$ nei vertici è 0, 60, 60 e $40 + 36 = 76$. Il piano migliore è 8 metri quadrati di pomodori e 12 di fagioli, con una resa di 76.
:::

::: hint exr:hpl-cross
Per la prima parte, considera $x = 0$. Per la seconda parte, trova un $x$ tale che $nx + c$ sia maggiore di $mx + b$ di 1.
:::

::: solution exr:hpl-cross
Per $x = 0$ le due disequazioni dicono $y > b$ e $y > c$. Il punto $(0, k)$, dove $k$ supera di 1 il maggiore tra $b$ e $c$, soddisfa entrambe.

Per $y > mx + b$ e $y < nx + c$ con $m \neq n$, calcola la differenza $(nx + c) - (mx + b) = (n - m)x + (c - b)$. La differenza vale 1 in $x_1 = \frac{1 - (c - b)}{n - m}$, poiché $n - m \neq 0$. Poni $y_1 = mx_1 + b + \frac{1}{2}$. Allora $y_1 > mx_1 + b$, e $y_1 < mx_1 + b + 1 = nx_1 + c$. Quindi $(x_1, y_1)$ è un punto comune, e la risposta è sì. Per $m = n$ la risposta dipende da $b$ e $c$, come nell'@exr:hpl-empty.
:::

::: hint exr:hpl-band
Per il primo sistema, prova $x = 0$. Per il secondo, combina le due disequazioni.
:::

::: solution exr:hpl-band
Il punto $\left(0, \frac{c + d}{2}\right)$ dà $y - mx = \frac{c + d}{2}$. Poiché $c < d$, si ha $c < \frac{c + d}{2} < d$, quindi risolve il primo sistema.

Una soluzione del secondo sistema darebbe $d < y - mx < c$, quindi $d < c$. Questo è falso, poiché $c < d$. Quindi il secondo sistema non ha soluzioni.
:::

::: hint exr:hpl-whole-corner
Usa la formula per la soluzione di un sistema di equazioni del Capitolo 8.
:::

::: solution exr:hpl-whole-corner
Poiché $ae - bd \neq 0$, la formula del Capitolo 8 dà l'unico punto d'incontro:
$$x = \frac{ce - bf}{ae - bd}, \qquad y = \frac{af - cd}{ae - bd}.$$
I numeratori sono interi e il denominatore è 1 oppure $-1$. Quindi $x$ e $y$ sono interi.

Per il primo laboratorio, $2x + y = 20$ e $x + y = 12$ danno $ae - bd = 2 \times 1 - 1 \times 1 = 1$, quindi il vertice $(8, 4)$ ha coordinate intere. Per il secondo, $3x + y = 20$ e $x + 2y = 16$ danno $3 \times 2 - 1 \times 1 = 5$. La formula divide quindi per 5, e il vertice $\left(\frac{24}{5}, \frac{28}{5}\right)$ non ha coordinate intere.
:::
