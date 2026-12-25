---
title: Nullcline e regioni
source: content/N4-ordinary-differential-equations/11-phase-plane/02-phpl-nullclines.md
source_hash: "a4cda439"
translator: agent
reviewed_by: ""
---

Gli equilibri e il loro tipo descrivono il ritratto vicino ad alcuni punti. Le nullcline lo descrivono ovunque in modo grossolano: dividono il piano in regioni e in ogni regione il campo punta in un quadrante fisso. Spesso questo basta per decidere dove va ogni orbita.

::: definition def:phpl-nullcline (Nullclina)
La **nullclina** di $x'$ per il sistema @eq:phpl-system è l'insieme $\{ f = 0 \}$, e la nullclina di $y'$ è l'insieme $\{ g = 0 \}$.
:::

::: lean def:phpl-nullcline
:::

Gli equilibri sono i punti dove le due nullcline si incontrano. Sulla nullclina di $x'$ il campo $(0, g)$ è verticale, e sulla nullclina di $y'$ è orizzontale.

Sia $U$ l'insieme dei punti di $W$ che non appartengono a nessuna nullclina. È aperto e su ogni componente connessa $R$ di $U$ le funzioni $f$ e $g$ non hanno zeri. Per il teorema dei valori intermedi lungo i cammini in $R$, ciascuna di esse mantiene un segno su $R$. Quindi in $R$ il campo punta in un quadrante aperto: in alto a destra dove $f > 0$ e $g > 0$, in alto a sinistra dove $f < 0$ e $g > 0$, e così via. Lungo ogni orbita in $R$ entrambe le coordinate sono monotone.

::: proposition prop:phpl-monotone (Le orbite limitate in una regione convergono)
Sia $R$ una componente connessa di $U$ e sia $\mathbf{x}$ una soluzione dell'@eq:phpl-system con $\mathbf{x}(t) \in R$ per ogni $t \ge t_0$ la cui orbita è limitata. Allora $\mathbf{x}(t)$ converge a un punto $\mathbf{p}$ della chiusura di $R$ per $t \to \infty$. Se $\mathbf{p} \in W$, allora $\mathbf{p}$ è un equilibrio.
:::

::: proof
Entrambe le coordinate di $\mathbf{x}(t)$ sono monotone per $t \ge t_0$ e limitate, quindi convergono, e $\mathbf{x}(t) \to \mathbf{p}$ nella chiusura di $R$. Sia $\mathbf{p} \in W$ e supponiamo che $f(\mathbf{p}) = c \ne 0$. Per continuità $|f(\mathbf{x}(t)) - c| < |c|/2$ per ogni $t$ abbastanza grande, e allora
$$ \big| x(t + 1) - x(t) \big| = \Big| \int_t^{t + 1} f(\mathbf{x}(s)) \, ds \Big| \ge \frac{|c|}{2} , $$
il che contraddice la convergenza di $x(t)$. Quindi $f(\mathbf{p}) = 0$ e nello stesso modo $g(\mathbf{p}) = 0$.
:::

Lo stesso ragionamento dimostra un fatto generale, che usiamo spesso: se una soluzione converge a un punto di $W$ per $t \to \infty$, quel punto è un equilibrio.

## Specie in competizione

Il Capitolo 9 studia due specie che competono per lo stesso cibo,
$$ x' = x (3 - x - 2y) , \qquad y' = y (2 - x - y) , $$ {#eq:phpl-competition}
nel quadrante chiuso $x, y \ge 0$. Gli assi sono invarianti: se $x = 0$ in un istante, allora $x = 0$ per tutti gli istanti, per unicità. Quindi anche il quadrante aperto è invariante. Gli equilibri sono $(0, 0)$, $(3, 0)$, $(0, 2)$ e $(1, 1)$. Le matrici jacobiane danno un nodo instabile in $(0, 0)$, nodi stabili in $(3, 0)$ e $(0, 2)$, e un punto di sella in $(1, 1)$ con autovalori $-1 \pm \sqrt{2}$.

::: example ex:phpl-competition (Le nullcline decidono il vincitore)
Nel quadrante aperto la nullclina di $x'$ è la retta $x + 2y = 3$ e quella di $y'$ è la retta $x + y = 2$. Si incontrano in $(1, 1)$ e dividono il quadrante in quattro regioni, come nella @fig:phpl-nullclines. Sotto entrambe le rette il campo punta in alto a destra, e sopra entrambe in basso a sinistra.

Consideriamo la regione $L$ tra le rette a sinistra di $(1, 1)$, dove $x + 2y > 3$ e $x + y < 2$. In $L$ abbiamo $x' < 0$ e $y' > 0$. Sul bordo $x + 2y = 3$ con $0 < x < 1$ il campo è verticale con $y' > 0$. Se ci si sposta verso l'alto $x + 2y$ aumenta, quindi il campo punta in $L$. Sul bordo $x + y = 2$ con $0 < x < 1$ il campo è orizzontale con $x' = x(x - 1) < 0$. Se ci si sposta a sinistra $x + y$ diminuisce, quindi il campo punta di nuovo in $L$. Un'orbita in $L$ quindi non lascia mai $L$: in un primo istante di uscita si troverebbe su un bordo con il campo che punta verso l'interno, e immediatamente prima di quell'istante si troverebbe fuori da $L$. L'orbita è limitata, quindi per la @prop:phpl-monotone converge a un equilibrio nella chiusura di $L$. Questi sono $(1, 1)$ e $(0, 2)$. Poiché $x(t)$ decresce strettamente da un valore inferiore a $1$, il limite è $(0, 2)$. Nello stesso modo ogni orbita nella regione a destra di $(1, 1)$ tende a $(3, 0)$.

Un'orbita nella regione inferiore si muove in alto a destra. Entra in $L$ o nella regione destra, oppure resta nella regione inferiore per ogni $t \ge 0$. In quest'ultimo caso converge a un equilibrio per la @prop:phpl-monotone, e poiché entrambe le coordinate crescono, il limite è $(1, 1)$. Un'orbita nella regione superiore si muove in basso a sinistra e termina negli stessi tre modi, oppure tende a un nodo dall'interno della regione superiore. Quindi ogni orbita nel quadrante aperto tende a $(3, 0)$, a $(0, 2)$ o alla sella $(1, 1)$. Le orbite che tendono a $(1, 1)$ sono le due separatrici della sella. Insieme formano una curva che divide il quadrante aperto: sopra vince la specie $y$ e $x$ scompare, sotto vince la specie $x$.
:::

::: figure fig:phpl-nullclines {fig=n4-phpl-nullclines width=1.0}
Le nullcline $x + 2y = 3$ di $x'$ (tratteggiata) e $x + y = 2$ di $y'$ (punteggiata) per le specie in competizione @eq:phpl-competition, con frecce per la direzione del campo in ciascuna delle quattro regioni. Le orbite grigie conducono ai nodi $(3, 0)$ e $(0, 2)$. Le separatrici della sella $(1, 1)$ (in evidenza) dividono il quadrante tra i due nodi.
:::

I segni non dicono con quanta velocità si muovono le orbite né dove si trova esattamente la separatrice. Un programma trova la separatrice, come nel @pit:phpl-grid-misses.

::: check chk:phpl-nullclines
1. Trova le nullcline di $x' = y - x^2$, $y' = x - 2$ e il loro punto di intersezione.
2. Nell'@ex:phpl-competition, in quale direzione punta il campo nella regione sopra entrambe le rette?
3. Una soluzione converge a $(2, 5)$ per $t \to \infty$. Quanto vale $\mathbf{f}(2, 5)$?
:::
