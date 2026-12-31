---
title: Vettori aleatori e funzioni di ripartizione congiunte
source: content/P1-probability/07-joint-distributions/01-jd-random-vectors.md
source_hash: "35e8dcc3"
translator: agent
reviewed_by: ""
---

Un dardo colpisce un bersaglio. Sia $X$ la sua coordinata orizzontale e $Y$ quella verticale, tutte e due misurate dal centro. La domanda «il dardo colpisce il cerchio centrale di raggio $r$?» è l'evento $\{X^2 + Y^2 \le r^2\}$. Per rispondere non bastano la legge di $X$ e la legge di $Y$. Bisogna sapere quanto è probabile ogni regione del piano per la coppia $(X, Y)$.

## Vettori aleatori

::: definition def:random-vector (Vettore aleatorio)
Siano $X_1, \ldots, X_n$ variabili aleatorie su uno stesso spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$. L'applicazione
$$ \omega \mapsto \big(X_1(\omega), \ldots, X_n(\omega)\big) $$
da $\Omega$ a $\mathbb{R}^n$ è un **vettore aleatorio**. Lo scriviamo $(X_1, \ldots, X_n)$ e per $n = 2$ scriviamo $(X, Y)$ e parliamo di coppia aleatoria.
:::

::: lean def:random-vector
:::

Gli eventi relativi a una variabile aleatoria sono gli insiemi $\{X \in B\}$ per $B$ boreliano della retta. Per una coppia servono i boreliani del piano. I rettangoli $(a, b] \times (c, d]$ svolgono il ruolo degli intervalli: la σ-algebra $\mathcal{B}(\mathbb{R}^2)$ dei boreliani del piano è la più piccola σ-algebra di parti di $\mathbb{R}^2$ che contiene tutti i rettangoli. Ogni aperto del piano è un'unione numerabile di rettangoli a vertici razionali, quindi gli aperti, i chiusi, i dischi, i triangoli e i semipiani sono boreliani. Con la stessa costruzione con i parallelepipedi ottieni $\mathcal{B}(\mathbb{R}^n)$.

::: proposition prop:jd-vector-events (Eventi di un vettore aleatorio)
Sia $(X, Y)$ un vettore aleatorio e $B \subseteq \mathbb{R}^2$ un boreliano. Allora $\{(X, Y) \in B\}$ è un evento. La funzione
$$ \mu_{X,Y}(B) = \mathbb{P}\big((X, Y) \in B\big) , \qquad B \in \mathcal{B}(\mathbb{R}^2) , $$
è una misura di probabilità su $(\mathbb{R}^2, \mathcal{B}(\mathbb{R}^2))$, la distribuzione congiunta di $X$ e $Y$.
:::

::: proof
Sia $\mathcal{G}$ la famiglia degli insiemi $B \subseteq \mathbb{R}^2$ per cui $\{(X, Y) \in B\}$ è un evento. La [[preimage|controimmagine]] di un complementare è il complementare della controimmagine, e la controimmagine di un'unione numerabile è l'unione delle controimmagini. Quindi $\mathcal{G}$ è una σ-algebra. Per un rettangolo,
$$ \{(X, Y) \in (a, b] \times (c, d]\} = \{a < X \le b\} \cap \{c < Y \le d\} , $$
un'intersezione di due eventi, quindi $\mathcal{G}$ contiene tutti i rettangoli. Poiché $\mathcal{B}(\mathbb{R}^2)$ è la più piccola σ-algebra con questa proprietà, $\mathcal{B}(\mathbb{R}^2) \subseteq \mathcal{G}$. La funzione $\mu_{X,Y}$ è una probabilità: $\mu_{X,Y}(\mathbb{R}^2) = \mathbb{P}(\Omega) = 1$, e le controimmagini di insiemi disgiunti sono disgiunti, quindi l'additività numerabile passa da $\mathbb{P}$ a $\mu_{X,Y}$.
:::

::: lean prop:jd-vector-events
:::

Una conseguenza: se $g : \mathbb{R}^2 \to \mathbb{R}$ è continua, allora $g(X, Y)$ è una variabile aleatoria. Infatti $\{g(X, Y) \le t\} = \{(X, Y) \in g^{-1}((-\infty, t])\}$ e $g^{-1}((-\infty, t])$ è un chiuso del piano. Quindi $X + Y$, $XY$, $X^2 + Y^2$ e $\max(X, Y)$ sono variabili aleatorie, e la domanda sul dardo ha una risposta: $\mathbb{P}(X^2 + Y^2 \le r^2) = \mu_{X,Y}(\text{disco di raggio } r)$.

## La funzione di ripartizione congiunta

Per una variabile, le probabilità delle semirette $(-\infty, x]$ fissano tutta la distribuzione. Per una coppia, i quadranti $(-\infty, x] \times (-\infty, y]$ svolgono lo stesso ruolo.

::: definition def:joint-cdf (Funzione di ripartizione congiunta)
La **funzione di ripartizione congiunta** di un vettore aleatorio $(X, Y)$ è la funzione $F_{X,Y} : \mathbb{R}^2 \to [0, 1]$,
$$ F_{X,Y}(x, y) = \mathbb{P}(X \le x, \ Y \le y) . $$
Per un vettore aleatorio $(X_1, \ldots, X_n)$ è $F(x_1, \ldots, x_n) = \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n)$.
:::

::: lean def:joint-cdf
:::

::: example ex:jd-two-dice-cdf (Due dadi)
Si lanciano un dado rosso e un dado blu; siano $X$ e $Y$ i numeri usciti. I 36 esiti sono equiprobabili. Per numeri interi $1 \le i, j \le 6$, l'evento $\{X \le i, Y \le j\}$ ha $ij$ esiti, quindi $F_{X,Y}(i, j) = ij / 36$. Tra due interi la funzione è costante: $F_{X,Y}(2.5, 4) = F_{X,Y}(2, 4) = \frac{8}{36}$. Sotto 1 in una delle due coordinate la funzione vale 0, e $F_{X,Y}(x, 7) = F_{X,Y}(x, 6)$ è la funzione di ripartizione di $X$.
:::

::: theorem thm:jd-joint-cdf-properties (Proprietà di una funzione di ripartizione congiunta)
Sia $F = F_{X,Y}$. Allora:

1. per $a < b$ e $c < d$, $\mathbb{P}(a < X \le b, \ c < Y \le d) = F(b, d) - F(a, d) - F(b, c) + F(a, c)$, e questo numero è almeno 0;
2. $F$ è non decrescente in ogni variabile;
3. $F(x, y) \to 0$ per $x \to -\infty$ (con $y$ fisso), e anche per $y \to -\infty$ (con $x$ fisso);
4. $F(x, y) \to F_X(x)$ per $y \to \infty$, e $F(x, y) \to F_Y(y)$ per $x \to \infty$;
5. $F(x + h, y + k) \to F(x, y)$ per $h, k \to 0$ con $h, k \ge 0$.
:::

::: proof
1. L'evento $\{X \le b, Y \le d\}$ è unione disgiunta di tre eventi: $\{a < X \le b, c < Y \le d\}$, $\{X \le a, Y \le d\}$ e $\{a < X \le b, Y \le c\}$. Allo stesso modo $\{X \le b, Y \le c\}$ è unione disgiunta di $\{X \le a, Y \le c\}$ e $\{a < X \le b, Y \le c\}$, quindi l'ultimo evento ha probabilità $F(b, c) - F(a, c)$. Per l'additività si ha
$$ F(b, d) = \mathbb{P}(a < X \le b, c < Y \le d) + F(a, d) + F(b, c) - F(a, c) . $$
Questa è la formula, e una probabilità è almeno 0.

2. Se $x \le x'$, allora $\{X \le x, Y \le y\} \subseteq \{X \le x', Y \le y\}$, quindi $F(x, y) \le F(x', y)$. Lo stesso vale in $y$.

3. 5. Per monotonia basta prendere $x = -n$, $y = n$ oppure $h = k = 1/n$. Gli eventi $\{X \le -n, Y \le y\}$ decrescono all'insieme vuoto, gli eventi $\{X \le x, Y \le n\}$ crescono a $\{X \le x\}$ e gli eventi $\{X \le x + 1/n, Y \le y + 1/n\}$ decrescono a $\{X \le x, Y \le y\}$. La continuità della probabilità (@thm:continuity-of-probability) dà i limiti.
:::

::: lean thm:jd-joint-cdf-properties
:::

La parte 1 è nuova rispetto al caso di una variabile: la monotonia in ogni variabile non basta. Prendi $F(x, y) = 1$ quando $x + y \ge 0$ e $F(x, y) = 0$ altrimenti. Questa $F$ è non decrescente in ogni variabile e ha i limiti 0 e 1. Ma per il quadrato $(-1, 1] \times (-1, 1]$ la parte 1 darebbe $F(1, 1) - F(-1, 1) - F(1, -1) + F(-1, -1) = 1 - 1 - 1 + 0 = -1$. Quindi questa $F$ non è la funzione di ripartizione congiunta di nessun vettore aleatorio.

Come nel caso di una variabile, la funzione di ripartizione congiunta determina la distribuzione congiunta. I rettangoli sono chiusi per intersezione e generano $\mathcal{B}(\mathbb{R}^2)$, quindi si applica il principio di univocità delle misure usato per il @thm:rv-uniqueness.

::: theorem thm:jd-joint-cdf-determines (Una funzione di ripartizione congiunta determina la distribuzione congiunta)
Se due vettori aleatori $(X, Y)$ e $(X', Y')$ hanno la stessa funzione di ripartizione congiunta, allora $\mathbb{P}((X, Y) \in B) = \mathbb{P}((X', Y') \in B)$ per ogni boreliano $B \subseteq \mathbb{R}^2$. (Dimostrazione in N6.)
:::

::: lean thm:jd-joint-cdf-determines
:::

## Un esempio svolto

::: example ex:jd-min-max-cdf (Esempio svolto: il minore e il maggiore di due punti)
Scegli un punto $(U, V)$ uniformemente nel quadrato unitario $[0, 1]^2$: ogni rettangolo nel quadrato ha come probabilità la sua area. Un punto così esiste per il teorema di N6 su cui si basa il @thm:uniform-interval-exists. Quindi $F_{U,V}(s, t) = st$ per $s, t \in [0, 1]$. Sia $X = \min(U, V)$ e $Y = \max(U, V)$. Troviamo $F_{X,Y}$.

Sia $0 \le x \le y \le 1$. Il valore maggiore è al più $y$ esattamente quando tutti e due i valori sono al più $y$, quindi $\mathbb{P}(Y \le y) = y^2$. L'evento $\{X \le x, Y \le y\}$ è $\{Y \le y\}$ privato dell'evento $\{X > x, Y \le y\} = \{x < U \le y, x < V \le y\}$, un quadrato di lato $y - x$. Quindi
$$ F_{X,Y}(x, y) = y^2 - (y - x)^2 = 2xy - x^2 , \qquad 0 \le x \le y \le 1 . $$
Se $x > y$, allora $X \le Y \le y < x$, quindi $F_{X,Y}(x, y) = \mathbb{P}(Y \le y) = y^2$. La parte 4 del @thm:jd-joint-cdf-properties dà le due leggi: $F_X(x) = F_{X,Y}(x, 1) = 2x - x^2$ e $F_Y(y) = F_{X,Y}(1, y) = y^2$.
:::

::: pitfall pit:jd-marginals-not-enough (Le leggi di X e Y non fissano la legge della coppia)
Sia $X$ uguale a 0 o 1 con probabilità $\frac12$ ognuna. Tre coppie: $Y = X$; $Y = 1 - X$; e $Y$ una moneta equilibrata indipendente. In tutte e tre, $X$ e $Y$ hanno la stessa legge. Ma $\mathbb{P}(X \le 0, Y \le 0)$ vale nell'ordine $\frac12$, $0$ e $\frac14$. Quindi la legge congiunta contiene più informazione delle due leggi delle coordinate.
:::

::: check chk:jd-random-vectors
1. Per i due dadi dell'@ex:jd-two-dice-cdf, trova $F_{X,Y}(3.5, 2)$ e $\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3)$ usando la parte 1 del @thm:jd-joint-cdf-properties.
2. Sia $Y = X$ per un dado equilibrato $X$. Esprimi $F_{X,Y}(x, y)$ con $F_X$.
3. Un vettore aleatorio ha $F(x, y) = (1 - e^{-x})(1 - e^{-2y})$ per $x, y \ge 0$, e 0 altrimenti. Trova $F_X$, $F_Y$ e $\mathbb{P}(X \le 1, Y > 1)$.
:::
