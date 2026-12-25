---
title: Soluzioni
source: content/S16-euclidean-geometry/12-coordinate-proofs/solutions.md
source_hash: "284dd6b0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cop-axes
1. $\left( \frac{-3 + 7}{2}, \frac{5 - 1}{2} \right) = (2, 2)$.
2. Per l'@eq:cop-section con $m = 2$ e $n = 1$: $\left( \frac{0 + 2 \cdot 9}{3}, \frac{0 + 2 \cdot 6}{3} \right) = (6, 4)$.
3. I piedi esistono per il @thm:pll-perpendicular-exists. La dimostrazione del @thm:cop-coordinates usa l'assioma delle parallele attraverso il @cor:pll-perp-to-parallel: una retta perpendicolare all'asse $y$ incontra ogni retta verticale e le è perpendicolare.
:::

::: answer chk:cop-lines
1. Il coefficiente angolare è $\frac{-4 - 4}{3 - (-1)} = -2$, e la retta è $y - 4 = -2(x + 1)$, cioè $y = -2x + 2$.
2. La seconda retta è $y = -\frac32 x + \frac52$. Il prodotto dei coefficienti angolari è $\frac23 \cdot \left( -\frac32 \right) = -1$, quindi le rette sono perpendicolari.
3. Se $m_1 = m_2$, le rette sono parallele o coincidenti, e non è detto che si incontrino. La dimostrazione richiede un punto comune $P$.
:::

::: answer chk:cop-choosing
1. Un rettangolo è determinato da due lati adiacenti una volta scelti gli assi, quindi servono 2 lettere, per esempio $A = (0, 0)$, $B = (a, 0)$, $C = (a, c)$, $D = (0, c)$. Un quadrato richiede 1 lettera.
2. La collocazione ha solo 2 lettere e ha un angolo retto in $A$. Quindi lo studente ha dimostrato il fatto solo per i rettangoli.
3. Per l'@eq:cop-median, $AD^2 = \frac{2 \cdot 16 + 2 \cdot 36 - 64}{4} = 10$, quindi $AD = \sqrt{10} \approx 3.16$.
4. $p = 4$, $q = 1$, $u = 1$, $v = 3$, quindi l'area è $\frac12 |12 - 1| = \frac{11}{2}$.
:::

::: answer chk:cop-centres
1. $\left( \frac{-2 + 4 + 1}{3}, \frac{1 - 3 + 8}{3} \right) = (1, 2)$.
2. $H = \left( 0, -\frac{(-1) \cdot 4}{2} \right) = (0, 2)$, $O = \left( \frac32, \frac{4 - 4}{4} \right) = \left( \frac32, 0 \right)$ e $G = \left( 1, \frac23 \right)$. Allora $\frac13 (0 + 3) = 1$ e $\frac13 (2 + 0) = \frac23$. Qui $H = A$ e $O$ è il punto medio di $BC$: il triangolo ha un angolo retto in $A$.
3. La retta $BC$ è l'asse $x$, quindi la sua perpendicolare per $A$ è la retta verticale per $A$, cioè l'asse $y$.
:::

::: answer chk:cop-circles
1. $(x + 4)^2 + (y - 1)^2 = 16 + 1 - 8 = 9$, quindi il centro è $(-4, 1)$ e il raggio è 3.
2. Per l'@eq:cop-tangent, $x - 3y = 10$.
3. Sostituisci $y = 4 - x$: $x^2 + (4 - x)^2 = 4$ dà $x^2 - 4x + 6 = 0$, con discriminante $16 - 24 < 0$. Quindi la retta non incontra la circonferenza.
:::

::: answer chk:cop-compare
1. Molte risposte sono possibili. Per esempio, il teorema di Varignon riesce meglio con le coordinate, perché la dimostrazione sta in due righe e copre tutti i quadrilateri. Il teorema dell'angolo alla circonferenza riesce meglio in modo sintetico, perché riguarda gli angoli.
2. Gli strumenti di questo capitolo possono solo verificare se un angolo è retto, tramite i coefficienti angolari. Non possono confrontare due angoli che non sono retti.
3. Il Capitolo 3. Questo capitolo lo ha usato nella dimostrazione del @thm:cop-coordinates, attraverso il @cor:pll-perp-to-parallel, e quindi in ogni risultato successivo.
:::

## Esercizi

::: solution exr:cop-midpoints
(a) $(2, 1)$.

(b) $AB = \sqrt{8^2 + 4^2} = \sqrt{80} = 4\sqrt5 \approx 8.94$.

(c) $AP = \frac14 AB$, quindi $t = \frac14$ nella @prop:cop-section: $P = (-2 + 2, 3 - 1) = (0, 2)$.
:::

::: solution exr:cop-slopes-classify
(a) La seconda retta è $y = 3x - \frac72$. Entrambi i coefficienti angolari valgono 3, quindi le rette sono parallele.

(b) Il prodotto dei coefficienti angolari è $-1$, quindi sono perpendicolari.

(c) I coefficienti angolari sono $-\frac23$ e $\frac32$, con prodotto $-1$, quindi sono perpendicolari.

(d) I coefficienti angolari sono $2$ e $-2$, con prodotto $-4$. Non sono né parallele né perpendicolari.
:::

::: solution exr:cop-circle-centre
(a) $(x + 1)^2 + (y - 2)^2 = 9$.

(b) $x^2 + (y - 5)^2 = 25$: il centro è $(0, 5)$ e il raggio è 5.

(c) La circonferenza è $(x - 2)^2 + (y + 1)^2 = 9$. Per $(4, 1)$ il membro di sinistra vale $4 + 4 = 8 < 9$, quindi il punto è più vicino al centro di 3, ed è interno.
:::

::: solution exr:cop-right-check
Sia $P = (1, 1)$, $Q = (5, 3)$ e $R = (3, 7)$. Allora $PQ^2 = 16 + 4 = 20$, $QR^2 = 4 + 16 = 20$ e $PR^2 = 4 + 36 = 40$. Poiché $PQ^2 + QR^2 = PR^2$, il @thm:pyt-converse dà un angolo retto in $Q$. Con i coefficienti angolari: $PQ$ ha coefficiente angolare $\frac{2}{4} = \frac12$ e $QR$ ha coefficiente angolare $\frac{4}{-2} = -2$, con prodotto $-1$ (@thm:cop-perpendicular). Poiché $PQ = QR$, il triangolo è anche isoscele.
:::

::: solution exr:cop-tangent-line
Per l'@eq:cop-tangent, $3x - 4y = 25$ in $(3, -4)$, e $-5x = 25$, cioè $x = -5$, in $(-5, 0)$.
:::

::: solution exr:cop-centroid-numbers
(a) $(2, 3)$.

(b) $x_C = 3 \cdot 1 - 2 + 1 = 2$ e $y_C = 3 \cdot 2 - 5 - 1 = 0$, quindi $C = (2, 0)$.
:::

::: solution exr:cop-parallelogram-fourth
Le diagonali $AC$ e $BD$ hanno lo stesso punto medio, quindi $x_D = x_A + x_C - x_B = 2$ e $y_D = y_A + y_C - y_B = 6$: $D = (2, 6)$. Verifica: $AB$ e $DC$ hanno coefficiente angolare $\frac14$, e $BC$ e $AD$ hanno coefficiente angolare 4.
:::

::: solution exr:cop-rhombus-diagonals
Con $A = (0, 0)$, $B = (a, 0)$, $D = (b, c)$ e $C = (a + b, c)$, la condizione $AB = AD$ è $a^2 = b^2 + c^2$. Se $b = a$ oppure $b = -a$, allora $c = 0$, il che è falso. Quindi $AC$ ha coefficiente angolare $\frac{c}{a + b}$ e $BD$ ha coefficiente angolare $\frac{c}{b - a}$. Il prodotto è $\frac{c^2}{b^2 - a^2} = \frac{c^2}{-c^2} = -1$, quindi $AC \perp BD$.
:::

::: solution exr:cop-rectangle-diagonals
Con lo stessa collocazione, $AC^2 = (a + b)^2 + c^2$ e $BD^2 = (b - a)^2 + c^2$. Sono uguali quando $4ab = 0$, quindi $b = 0$ poiché $a > 0$. Allora $D = (0, c)$ e $C = (a, c)$. I lati $AB$ e $DC$ sono orizzontali e i lati $AD$ e $BC$ sono verticali, quindi tutti e quattro gli angoli sono retti (@thm:cop-perpendicular), e $ABCD$ è un rettangolo. Questo dimostra di nuovo il @thm:pgm-rectangle-rhombus (a).
:::

::: solution exr:cop-parallelogram-law
Con lo stessa collocazione, $AC^2 + BD^2 = (a + b)^2 + c^2 + (b - a)^2 + c^2 = 2a^2 + 2(b^2 + c^2) = 2\,AB^2 + 2\,AD^2$. Secondo modo: le diagonali si dimezzano a vicenda in $M$, quindi $AM$ è una mediana del triangolo $ABD$, con $AM = \frac12 AC$ e $BM = \frac12 BD$. Per il @thm:cop-apollonius, $AB^2 + AD^2 = 2 \cdot \frac14 AC^2 + 2 \cdot \frac14 BD^2$. Moltiplica per 2.
:::

::: solution exr:cop-isosceles-medians
Il punto medio di $AC$ è $(b, h)$, quindi il quadrato della mediana da $B$ è $(3b)^2 + h^2$. Il punto medio di $AB$ è $(-b, h)$, quindi anche il quadrato della mediana da $C$ è $(3b)^2 + h^2$. La collocazione è lecito perché il teorema riguarda solo i triangoli isosceli. Ogni triangolo isoscele può essere posizionato così: poni $BC$ sull'asse $x$ e l'origine nel punto medio di $BC$. Allora $A$ sta sull'asse del segmento $BC$ (@thm:iso-perp-bisector), che è l'asse $y$.
:::

::: solution exr:cop-perp-bisector-equation
Il punto medio è $(3, 3)$, e $AB$ ha coefficiente angolare $\frac12$. Quindi l'asse ha coefficiente angolare $-2$: $y - 3 = -2(x - 3)$, cioè $2x + y = 9$. Secondo modo: $(x - 1)^2 + (y - 2)^2 = (x - 5)^2 + (y - 4)^2$ dà $-2x - 4y + 5 = -10x - 8y + 41$, quindi $8x + 4y = 36$, cioè $2x + y = 9$.
:::

::: solution exr:cop-centres-numbers
Qui $a = 4$, $b = -2$ e $c = 6$. Quindi $H = \left( 0, \frac{12}{4} \right) = (0, 3)$, $O = \left( 2, \frac{16 - 12}{8} \right) = \left( 2, \frac12 \right)$ e $G = \left( \frac43, \frac43 \right)$. Allora $OA^2 = 4 + \frac{49}{4}$, $OB^2 = 16 + \frac14$ e $OC^2 = 16 + \frac14$, tutti uguali a $\frac{65}{4}$. Inoltre $\frac13 (0 + 4) = \frac43$ e $\frac13 (3 + 1) = \frac43$.
:::

::: solution exr:cop-enlargement
(a) Un punto $(X, Y)$ dell'immagine è $(3x, 3y)$ con $y = 2x + 1$. Quindi $\frac{Y}{3} = 2 \cdot \frac{X}{3} + 1$, cioè $Y = 2X + 3$. L'immagine è la retta $y = 2x + 3$, parallela alla prima retta.

(b) Allo stesso modo $\left( \frac{X}{3} \right)^2 + \left( \frac{Y}{3} \right)^2 = 4$, quindi l'immagine è la circonferenza $x^2 + y^2 = 36$, con raggio 6.
:::

::: solution exr:cop-line-circle
(a) $x^2 + (2x - 5)^2 = 10$ dà $5x^2 - 20x + 15 = 0$, cioè $x^2 - 4x + 3 = 0$. Quindi $x = 1$ oppure $x = 3$, e i punti sono $(1, -3)$ e $(3, 1)$.

(b) $x^2 + (2x + k)^2 = 5$ dà $5x^2 + 4kx + k^2 - 5 = 0$. Il discriminante è $16k^2 - 20(k^2 - 5) = 100 - 4k^2$. È nullo quando $k = 5$ oppure $k = -5$. Verifica: per l'@exr:cop-distance-line la distanza dall'origine alla retta $2x - y = -k$ è $\frac{|k|}{\sqrt5} = \sqrt5$, che è il raggio.
:::

::: solution exr:cop-trapezoid-midsegment
Poni $A = (0, 0)$, $B = (2a, 0)$, $D = (2c, 2h)$ e $C = (2b, 2h)$, con $a > 0$, $h \ne 0$ e $b > c$. Allora $DC$ è orizzontale, quindi $DC \parallel AB$. I punti medi sono $M = (c, h)$ e $N = (a + b, h)$. Quindi $MN$ è orizzontale e parallela ad $AB$, e $MN = a + b - c = \frac12 (2a + (2b - 2c)) = \frac12 (AB + DC)$. La collocazione ha 4 lettere: 4 punti richiedono $2 \cdot 4 - 3 = 5$, e la condizione $AB \parallel DC$ ne elimina una.
:::

::: solution exr:cop-shoelace
(a) $p = 5$, $q = 2$, $u = 2$, $v = 7$, quindi l'area è $\frac12 |35 - 4| = \frac{31}{2}$.

(b) I quattro numeri $x_i y_{i+1} - x_{i+1} y_i$ sono $2 - 7 = -5$, $42 - 12 = 30$, $30 - 12 = 18$ e $2 - 5 = -3$. La loro somma è 40, quindi l'area è 20.
:::

::: solution exr:cop-thales-converse
Sia $P = (x, y)$. Allora $P \ne A$ e $P \ne B$. Se $PA$ fosse verticale, allora $PB$ sarebbe orizzontale per il @thm:cop-perpendicular, quindi $y = 0$ e $x = -r$, e $P = A$, il che è falso. Quindi $PA$ non è verticale, e allo stesso modo $PB$ non è verticale. Per il @thm:cop-perpendicular,
$$ \frac{y}{x + r} \cdot \frac{y}{x - r} = -1 , $$
quindi $y^2 = r^2 - x^2$, e $x^2 + y^2 = r^2$.
:::

::: hint exr:cop-outside
(a) Usa l'@eq:cop-distance per ottenere $AP = t \cdot AB$, $BP = (t - 1) \cdot AB$ e quindi $AB + BP = AP$. I punti soddisfano l'equazione della retta $AB$ data dalla @prop:cop-line. Poi usa la @def:prf-between. (b) $P = (1 + 3 \cdot 2, 1 + 3 \cdot 1) = (7, 4)$.
:::

::: hint exr:cop-varignon-line
Il passo da $P$ a $Q$ è $\frac12$ del passo da $A$ a $C$, e il passo da $Q$ a $R$ è $\frac12$ del passo da $B$ a $D$. Tre punti $P$, $Q$, $R$ con $P \ne Q$ sono allineati esattamente quando i due passi sono verticali o hanno la stesso coefficiente angolare (@prop:cop-line). Per l'esempio prendi $A = (0, 0)$, $B = (0, 1)$, $C = (1, 0)$ e $D = (1, 1)$: allora $P$, $Q$, $R$, $S$ stanno tutti sulla retta $y = \frac12$.
:::

::: hint exr:cop-distance-line
(a) Verifica che $F$ soddisfa l'equazione di $\ell$, e che $OF \perp \ell$: se $p$ e $q$ non sono 0, i coefficienti angolari sono $\frac{q}{p}$ e $-\frac{p}{q}$. Allora $OF^2 = \frac{(p^2 + q^2) r^2}{(p^2 + q^2)^2}$. Per il @thm:iso-shortest, $OF$ è la distanza. (b) Nelle coordinate con origine in $(x_0, y_0)$ e le stesse direzioni, le nuove coordinate sono $X = x - x_0$ e $Y = y - y_0$, e $\ell$ diventa $pX + qY = r - p x_0 - q y_0$. Per l'@ex:cop-foot, la retta $2x - y = 1$ e il punto $(6, 1)$ danno $\frac{|12 - 1 - 1|}{\sqrt5} = 2\sqrt5$.
:::

::: hint exr:cop-line-points
$X_t$ sta su $\ell$ perché $tv = m \cdot tu$. Allora $P X_t^2 = t^2 (u^2 + v^2) = t^2$. Un punto di $\ell$ con ascissa $x$ è $X_t$ per $t = \frac{x - p}{u}$, e per nessun altro $t$.
:::

::: hint exr:cop-euler-isosceles
$AB^2 = a^2 + b^2$ e $AC^2 = a^2 + c^2$, e $b^2 = c^2$ con $b \ne c$ significa $c = -b$. Allora $x_O = x_G = x_H = 0$. La retta di Eulero è l'asse di simmetria del triangolo, la retta per $A$ e il punto medio di $BC$.
:::

::: hint exr:cop-incentre
(a) La distanza da $(x, y)$ all'asse $x$ è $|y|$, e dall'asse $y$ è $|x|$. Il terzo lato è la retta $3x + 4y = 12$, quindi $\frac{|7s - 12|}{5} = s$. Poiché $I$ è interno al triangolo, $7s < 12$, e $s = 1$. (b) $a = 5$, $b = 3$, $c = 4$, e $\frac{5 \cdot (0, 0) + 3 \cdot (4, 0) + 4 \cdot (0, 3)}{12} = (1, 1)$. In generale $a$, $b$ e $c$ sono radici quadrate dalla formula della distanza, e il calcolo con le radici è lungo.
:::

::: hint exr:cop-nine-point
(a) Fai la media delle coordinate di $O$ e $H$, con $y_H = -\frac{2bc}{2a}$. (b) I tre punti sono $D = \left( \frac{b + c}{2}, 0 \right)$, $(0, 0)$ e $\left( 0, \frac{a^2 - bc}{2a} \right)$. Per ciascuno, le differenze delle coordinate rispetto a $N$ sono $\pm\frac{b + c}{4}$ e $\pm\frac{a^2 - bc}{4a}$. (c) Dimostra che $R^2 - 4\,ND^2 = \frac{(c - b)^2 - (b + c)^2}{4} + \frac{(a^2 + bc)^2 - (a^2 - bc)^2}{4a^2} = -bc + bc = 0$. (d) Il punto $N$ e il numero $R$ non dipendono dalle coordinate. Poni ogni lato, a turno, sull'asse $x$.
:::
