---
title: Scegliere gli assi
source: content/S16-euclidean-geometry/12-coordinate-proofs/03-cop-choosing.md
source_hash: "3929e40d"
translator: agent
reviewed_by: ""
---

Ora usiamo le coordinate per dimostrare teoremi. Il lavoro ha due parti: mettere la figura sugli assi, poi calcolare. Una buona scelta degli assi rende breve il calcolo. Una scelta cattiva lo rende lungo, oppure dimostra meno di quello che dice il teorema.

::: definition def:cop-coordinate-proof (Dimostrazione con le coordinate)
Una **dimostrazione con le coordinate** di un teorema sceglie degli assi, assegna con le lettere le coordinate dei punti della figura e dimostra l'enunciato calcolando con le formule della @sec:cop-axes e della @sec:cop-lines.
:::

## Possiamo scegliere gli assi

Nella @def:cop-axes l'asse $x$, il punto $O$ e le corrispondenze sugli assi erano scelte libere. Quindi in una dimostrazione possiamo porre l'origine in un punto qualsiasi della figura e l'asse $x$ lungo una qualsiasi retta passante per quel punto. Possiamo anche scegliere, su ciascun asse, la parte di $O$ che ha i numeri positivi (@def:prf-axiom-ruler (c)). I teoremi di questo libro parlano di lunghezze, angoli, rette parallele e punti medi, e nessuno di questi dipende dagli assi. Gli assi sono uno strumento che appoggiamo sulla figura, come appoggiamo un righello lungo un segmento dove ci fa comodo.

Quattro regole aiutano:

1. Pon l'origine in un punto dove si incontrano molte condizioni, come un vertice o un punto medio, e poni un asse lungo una retta della figura.
2. Dai alle coordinate delle lettere, non come numeri. Una dimostrazione con i numeri dimostra il teorema per una sola figura.
3. Se la dimostrazione ha bisogno di punti medi, scrivi $2a$ al posto di $a$. I punti medi hanno allora coordinate senza frazioni.
4. Conta le lettere, come nella @pit:cop-special-position qui sotto.

## Parallelogrammi e punti medi

::: example ex:cop-parallelogram (Le diagonali di un parallelogramma)
Dimostriamo con le coordinate che le diagonali di un parallelogramma si dimezzano a vicenda, come nel @thm:pgm-properties. Sia $ABCD$ un parallelogramma. Poniamo $A$ nell'origine e l'asse $x$ lungo $AB$, con $B$ dalla parte positiva: $A = (0, 0)$ e $B = (a, 0)$ con $a > 0$ (@fig:cop-placing (a)). Sia $D = (b, c)$; allora $c \ne 0$, perché $D$ non sta sulla retta $AB$. Sia $C = (p, q)$.

Il lato $DC$ è parallelo ad $AB$, che è orizzontale, quindi $DC$ è orizzontale (@thm:cop-parallel), e $q = c$. Il lato $BC$ è parallelo ad $AD$. Se $b \ne 0$, la retta $AD$ ha coefficiente angolare $\frac{c}{b}$ e la retta $BC$ ha coefficiente angolare $\frac{c}{p - a}$, quindi $p - a = b$. Se $b = 0$, la retta $AD$ è verticale, quindi anche $BC$ è verticale, e $p = a = a + b$. In entrambi i casi
$$ C = (a + b,\ c) . $$
Per il @cor:cop-midpoint, il punto medio di $AC$ è $\left( \frac{a + b}{2}, \frac{c}{2} \right)$, e anche il punto medio di $BD$ è $\left( \frac{a + b}{2}, \frac{c}{2} \right)$. Quindi le diagonali si incontrano nel loro punto medio comune e si dimezzano a vicenda. La formula della distanza dà subito le altre proprietà: $AB = DC = a$ e $AD^2 = BC^2 = b^2 + c^2$.
:::

::: figure fig:cop-placing {fig=s16-cop-placing width=0.85}
(a) Un parallelogramma con il vertice $A$ nell'origine e il lato $AB$ sull'asse $x$. (b) Un triangolo con il vertice $B$ nell'origine e il lato $BC$ sull'asse $x$: le coordinate hanno il fattore 2, così i punti medi $M$ e $N$ non hanno frazioni.
:::

::: example ex:cop-midpoint-theorem (Il teorema della corda dei punti medi)
Siano $M$ e $N$ i punti medi dei lati $AB$ e $AC$ di un triangolo $ABC$. Dimostriamo di nuovo il @thm:pgm-midpoint: $MN \parallel BC$ e $MN = \frac12 BC$.

Poniamo $B$ nell'origine e l'asse $x$ lungo $BC$, con $B = (0, 0)$, $C = (2c, 0)$ e $A = (2a, 2b)$, dove $c > 0$ e $b \ne 0$ (@fig:cop-placing (b)). Allora
$$ M = (a, b) , \qquad N = (a + c,\ b) . $$
Entrambi i punti hanno ordinata $b$, quindi $MN$ è orizzontale come $BC$, e $MN \parallel BC$ perché $b \ne 0$. Per la @prop:cop-level-distance, $MN = (a + c) - a = c$, e $BC = 2c$.
:::

Confronta questa con la dimostrazione del Capitolo 5, che aveva bisogno di un secondo parallelogramma e di molta attenzione alle parti delle rette. Qui il lavoro è tutto nella @sec:cop-axes e nella @sec:cop-lines, e la dimostrazione stessa sta in poche righe.

::: pitfall pit:cop-special-position (Una scelta degli assi che perde dei casi)
Uno studente dimostra un teorema su tutti i triangoli con i vertici $A = (0, a)$, $B = (-b, 0)$ e $C = (b, 0)$. Il calcolo è breve e corretto. Ma in questo triangolo $AB = AC = \sqrt{a^2 + b^2}$, quindi è isoscele, e la dimostrazione copre solo i triangoli isosceli.

Contare le lettere fa scoprire l'errore. A meno della scelta degli assi, un triangolo è determinato da tre numeri, per esempio dai suoi tre lati (@thm:cgr-sss). Quindi la collocazione di un triangolo generico richiede tre lettere. La collocazione dell'@ex:cop-midpoint-theorem ne ha tre, $a$, $b$ e $c$, ma quella qui sopra ne ha solo due. In generale, $n$ punti hanno $2n$ coordinate, e la scelta degli assi può fissarne tre: due per l'origine e una per la direzione dell'asse $x$. Quindi una figura con $n$ punti liberi richiede $2n - 3$ lettere. Un parallelogramma è determinato da tre dei suoi vertici, quindi richiede $2 \cdot 3 - 3 = 3$ lettere, come nell'@ex:cop-parallelogram. Un quadrilatero ne richiede 5.
:::

## Il teorema di Varignon per ogni quadrilatero

Il lemma successivo dice quando quattro punti formano un parallelogramma. Guarda i passi da un punto al successivo, cioè le variazioni delle due coordinate.

::: lemma lem:cop-same-steps (Passi uguali danno un parallelogramma)
Siano $P$, $Q$, $R$, $S$ punti tali che $P$, $Q$, $R$ non sono allineati, e
$$ x_Q - x_P = x_R - x_S , \qquad y_Q - y_P = y_R - y_S . $$
Allora $PQRS$ è un parallelogramma, con $PQ = SR$.
:::

::: proof
Le equazioni danno $x_P + x_R = x_Q + x_S$ e $y_P + y_R = y_Q + y_S$. Per il @cor:cop-midpoint, i segmenti $PR$ e $QS$ hanno lo stesso punto medio $M$. Il punto $Q$ non sta sulla retta $PR$, quindi le due diagonali sono segmenti diversi, e si dimezzano a vicenda in $M$. Per il criterio (c) del @thm:pgm-tests, $PQRS$ è un parallelogramma. Per l'@eq:cop-distance, $PQ^2 = (x_Q - x_P)^2 + (y_Q - y_P)^2 = SR^2$.
:::

::: theorem thm:cop-varignon (Il teorema di Varignon con le coordinate)
Siano $A$, $B$, $C$, $D$ quattro punti, e siano $P$, $Q$, $R$, $S$ i punti medi di $AB$, $BC$, $CD$, $DA$. Se $P$, $Q$, $R$ non sono allineati, allora $PQRS$ è un parallelogramma. I suoi lati $PQ$ e $SR$ hanno la stesso coefficiente angolare di $AC$ oppure sono verticali come $AC$, e $PQ = SR = \frac12 AC$.
:::

::: proof
Per il @cor:cop-midpoint,
$$ x_Q - x_P = \frac{x_B + x_C}{2} - \frac{x_A + x_B}{2} = \frac{x_C - x_A}{2} , \qquad x_R - x_S = \frac{x_C + x_D}{2} - \frac{x_D + x_A}{2} = \frac{x_C - x_A}{2} , $$
e lo stesso vale per le coordinate $y$. Per il @lem:cop-same-steps, $PQRS$ è un parallelogramma. Il passo da $P$ a $Q$ è la metà del passo da $A$ a $C$, quindi le due rette hanno la stesso coefficiente angolare oppure sono entrambe verticali, e $PQ^2 = \frac14 AC^2$ per l'@eq:cop-distance.
:::

Il Capitolo 5 ha dimostrato il teorema di Varignon (@thm:pgm-varignon) per un quadrilatero convesso, e la dimostrazione faceva molta attenzione alle parti delle rette. La dimostrazione con le coordinate non ha bisogno di questa cura: vale anche per un quadrilatero concavo e per un quadrilatero intrecciato (@fig:cop-varignon). La condizione su $P$, $Q$, $R$ fallisce solo in un caso speciale, che l'@exr:cop-varignon-line individua. Questo è un punto di forza delle coordinate: un calcolo non dipende dall'ordine dei punti su una retta né dalle parti delle rette. La @sec:cop-compare mostra però che questo stesso fatto può nascondere dei casi.

::: figure fig:cop-varignon {fig=s16-cop-varignon width=0.8}
I punti medi $P$, $Q$, $R$, $S$ dei lati di (a) un quadrilatero concavo, con un angolo maggiore di $180^\circ$ in $C$, e (b) un quadrilatero intrecciato. In entrambi i casi $PQRS$ è un parallelogramma con lati paralleli alle diagonali tratteggiate $AC$ e $BD$.
:::

## La lunghezza di una mediana

::: theorem thm:cop-apollonius (Teorema di Apollonio)
Sia $D$ il punto medio del lato $BC$ di un triangolo $ABC$. Allora
$$ AB^2 + AC^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

::: proof
Poniamo $D$ nell'origine e l'asse $x$ lungo $BC$: $B = (-d, 0)$, $C = (d, 0)$ con $d > 0$, e $A = (p, q)$ con $q \ne 0$. Sono tre lettere, quante ne richiede un triangolo. Per l'@eq:cop-distance,
$$ AB^2 + AC^2 = (p + d)^2 + q^2 + (p - d)^2 + q^2 = 2(p^2 + q^2) + 2d^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

Con i lati $a = BC$, $b = CA$ e $c = AB$, il teorema dà la lunghezza della mediana: $BD = \frac{a}{2}$, quindi
$$ AD^2 = \frac{2b^2 + 2c^2 - a^2}{4} . $$ {#eq:cop-median}

::: example ex:cop-median (Una mediana dai lati)
Un triangolo ha i lati $AB = 5$, $AC = 7$ e $BC = 6$. Per l'@eq:cop-median, la mediana da $A$ ha $AD^2 = \frac{50 + 98 - 36}{4} = 28$, quindi $AD = 2\sqrt7 \approx 5.29$.
:::

## L'area dalle coordinate

Questa parte usa la formula $\frac12 \cdot \text{base} \cdot \text{altezza}$ per l'area di un triangolo, che il Capitolo 10 dimostra a partire dall'assioma dell'area.

::: proposition prop:cop-triangle-area (L'area di un triangolo dalle sue coordinate)
Siano $A = (x_A, y_A)$, $B = (x_B, y_B)$ e $C = (x_C, y_C)$ i vertici di un triangolo. Scrivi $p = x_B - x_A$, $q = y_B - y_A$, $u = x_C - x_A$ e $v = y_C - y_A$. Allora
$$ \operatorname{area}(ABC) = \tfrac12\,|pv - qu| . $$ {#eq:cop-triangle-area}
:::

::: proof
La retta $AB$ ha equazione $qx - py = q x_A - p y_A$. Il punto $A$ la soddisfa, e la soddisfa anche $B$, perché $q(x_A + p) - p(y_A + q) = q x_A - p y_A$. Per l'@exr:cop-distance-line (b), l'altezza da $C$ è
$$ h = \frac{|q x_C - p y_C - q x_A + p y_A|}{\sqrt{p^2 + q^2}} = \frac{|qu - pv|}{\sqrt{p^2 + q^2}} , $$
e la base è $AB = \sqrt{p^2 + q^2}$. Quindi l'area è $\frac12 \cdot AB \cdot h = \frac12 |pv - qu|$.
:::

Se sviluppiamo $pv - qu$, otteniamo
$$ (x_A y_B - x_B y_A) + (x_B y_C - x_C y_B) + (x_C y_A - x_A y_C) . $$
Lo stesso schema dà l'area di un poligono $P_1 P_2 \dots P_n$ i cui lati non si intersecano: è $\frac12$ del valore assoluto della somma dei numeri $x_i y_{i+1} - x_{i+1} y_i$, dove $P_{n+1}$ significa $P_1$. È la formula di Gauss dell'area, o «formula dei lacci». Non la dimostriamo qui per $n > 3$: l'@exr:cop-shoelace la verifica in un esempio del Capitolo 10.

::: check chk:cop-choosing
1. Quante lettere servono per collocare un rettangolo generico? E un quadrato?
2. Uno studente dimostra un fatto valido per tutti i parallelogrammi con $A = (0, 0)$, $B = (a, 0)$, $C = (a, c)$ e $D = (0, c)$. Che cosa ha dimostrato lo studente?
3. Un triangolo ha lati $AB = 4$, $AC = 6$ e $BC = 8$. Trova la lunghezza della mediana da $A$.
4. Trova l'area del triangolo con vertici $(1, 1)$, $(5, 2)$ e $(2, 4)$.
:::
