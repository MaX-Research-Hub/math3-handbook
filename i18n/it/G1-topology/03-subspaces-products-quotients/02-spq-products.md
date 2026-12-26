---
title: Prodotti
source: content/G1-topology/03-subspaces-products-quotients/02-spq-products.md
source_hash: "4f409d68"
translator: agent
reviewed_by: ""
---

Il piano è il prodotto $\mathbb{R} \times \mathbb{R}$ e i suoi insiemi aperti sono unioni di rettangoli aperti. In generale, per spazi $X$ e $Y$ gli insiemi $U \times V$ con $U$ aperto in $X$ e $V$ aperto in $Y$ formano una base su $X \times Y$ per il @thm:tsp-basis-criterion, poiché ricoprono $X \times Y$ e
$$ (U \times V) \cap (U' \times V') = (U \cap U') \times (V \cap V') . $$
La topologia che generano è la topologia prodotto di $X \times Y$. Per una famiglia di fattori la definiamo tramite le proiezioni.

::: definition def:spq-product (Topologia prodotto)
Sia $(X_i)_{i \in I}$ una famiglia di spazi topologici, sia $\prod_{i \in I} X_i$ l'insieme delle famiglie $x = (x_i)_{i \in I}$ con $x_i \in X_i$ e siano $p_j(x) = x_j$ le proiezioni. La **topologia prodotto** è la topologia iniziale delle proiezioni $p_j$. La sua sottobase è la famiglia degli insiemi $p_j^{-1}(U_j)$ con $U_j$ aperto in $X_j$.
:::

::: lean def:spq-product
:::

Un'intersezione finita di insiemi della sottobase è un insieme $\prod_i U_i$ in cui ogni $U_i$ è aperto e $U_i = X_i$ per tutti gli $i$ tranne un numero finito. Questi insiemi formano una base. Quindi un aperto della base vincola un numero finito di coordinate e lascia libere le altre, come nella @fig:spq-product-basis (b). Per due fattori la base è la famiglia degli insiemi $U \times V$, quindi la definizione coincide con quella data sopra.

::: figure fig:spq-product-basis {fig=g1-spq-product-basis width=0.95}
(a) Nel piano un rettangolo aperto $U \times V$ che contiene $p$ è contenuto in un disco attorno a $p$ e contiene un disco più piccolo, quindi rettangoli e dischi danno gli stessi aperti. (b) Un punto $x$ di $\mathbb{R}^\omega$, disegnato con un punto su ogni copia di $\mathbb{R}$. Un aperto della base attorno a $x$ vincola le coordinate $1$, $2$ e $4$ a intervalli e lascia libere le altre.
:::

Per spazi metrici la topologia prodotto è la topologia della metrica prodotto. La palla di $d_\infty$ in $X \times Y$ (@def:ms-product-metric) è il prodotto di due palle, $B(x, r) \times B(y, r)$. Quindi ogni aperto di $d_\infty$ è un'unione di insiemi della base $U \times V$. Viceversa, ogni $U \times V$ è aperto per $d_\infty$. Quindi $\mathbb{R}^n$ con la sua topologia usuale è il prodotto di $n$ copie di $\mathbb{R}$.

Le proiezioni sono continue per definizione e la topologia iniziale ha la proprietà universale del @thm:tmap-initial-universal.

::: theorem thm:spq-product-universal (Applicazioni in un prodotto)
Un'applicazione $f \colon Z \to \prod_i X_i$ è continua esattamente quando ogni coordinata $f_i = p_i \circ f$ è continua.
:::

::: lean thm:spq-product-universal
:::

Quindi un'applicazione in $\mathbb{R}^n$ è continua quando lo sono le sue $n$ coordinate. Se $f \colon Z \to X$ e $g \colon Z \to Y$ sono continue, anche lo è $z \mapsto (f(z), g(z))$. Se $f \colon X \to X'$ e $g \colon Y \to Y'$ sono continue, anche lo è $f \times g \colon (x, y) \mapsto (f(x), g(y))$, le cui coordinate sono $f \circ p_1$ e $g \circ p_2$. L'applicazione diagonale $X \to X \times X$, $x \mapsto (x, x)$, è un'immersione: la sua inversa sull'immagine è la restrizione di $p_1$.

Anche le chiusure e le proiezioni si comportano bene.

::: proposition prop:spq-product-closure (Chiusure in un prodotto)
Per sottoinsiemi $A_i \subseteq X_i$, la chiusura di $\prod_i A_i$ nel prodotto è $\prod_i \overline{A_i}$. In particolare un prodotto di insiemi chiusi è chiuso.
:::

::: lean prop:spq-product-closure
:::

La dimostrazione è l'@exr:spq-product-closure. Le proiezioni mandano aperti in aperti.

::: proposition prop:spq-projection-open (Le proiezioni sono aperte)
Ogni proiezione $p_j \colon \prod_i X_i \to X_j$ è un'applicazione aperta.
:::

::: proof
Le immagini commutano con le unioni, quindi basta considerare un aperto della base $W = \prod_i U_i$. Se qualche $U_i$ è vuoto allora $W$ è vuoto. Altrimenti $p_j(W) = U_j$, che è aperto.
:::

::: lean prop:spq-projection-open
:::

Le proiezioni possono non essere chiuse: la proiezione dell'insieme chiuso $\{ xy = 1 \}$ del piano è $\mathbb{R} \setminus \{ 0 \}$ (@ex:tmap-projection). Anche un'altra topologia su un prodotto è naturale.

::: definition def:spq-box (Topologia box)
La **topologia box** su $\prod_i X_i$ è la topologia con base data da tutti gli insiemi $\prod_i U_i$ con ogni $U_i$ aperto in $X_i$.
:::

::: lean def:spq-box
:::

La topologia box è più fine della topologia prodotto e le due coincidono quando $I$ è finito. Per prodotti infiniti la topologia box ha troppi aperti e la proprietà universale non vale. Sia $\mathbb{R}^\omega$ il prodotto di un'infinità numerabile di copie di $\mathbb{R}$, l'insieme delle successioni reali.

::: proposition prop:spq-box-fails (L'applicazione diagonale e la topologia box)
L'applicazione $d \colon \mathbb{R} \to \mathbb{R}^\omega$, $d(t) = (t, t, t, \dots)$, è continua per la topologia prodotto e non per la topologia box.
:::

::: proof
Ogni coordinata di $d$ è l'identità, quindi $d$ è continua per la topologia prodotto per il @thm:spq-product-universal. L'insieme $B = \prod_{n \ge 1} (-1/n, 1/n)$ è aperta nella topologia box e contiene $d(0)$. Per $t \ne 0$, prendi $n > 1/|t|$; allora $t \notin (-1/n, 1/n)$, quindi $d(t) \notin B$, come nella @fig:spq-box. Quindi $d^{-1}(B) = \{ 0 \}$, che non è aperto in $\mathbb{R}$.
:::

::: figure fig:spq-box {fig=g1-spq-box width=0.95}
L'aperto $\prod_n (-1/n, 1/n)$ di $\mathbb{R}^\omega$ nella topologia box, un intervallo per ogni coordinata $n$. Il punto $d(0.3) = (0.3, 0.3, \dots)$ appartiene ai primi tre intervalli ed è fuori dal quarto. Ogni $d(t)$ con $t \ne 0$ ne esce per qualche $n$.
:::

Le coordinate di $d$ sono continue, quindi la topologia box non ha la proprietà universale. Ecco perché la topologia prodotto è quella giusta, anche se la topologia box sembra più semplice. Il Capitolo 9 aggiunge una seconda ragione: i prodotti di spazi compatti sono compatti nella topologia prodotto.

::: check chk:spq-products
1. Descrivi gli aperti della base del prodotto $S \times S$, dove $S$ è lo spazio di Sierpiński con gli insiemi aperti $\varnothing$, $\{ 1 \}$ e $\{ 0, 1 \}$.
2. Dimostra che l'addizione $\mathbb{R} \times \mathbb{R} \to \mathbb{R}$ è continua rispetto alla topologia prodotto.
3. L'insieme $\{ (x_n) \in \mathbb{R}^\omega : |x_n| < 1 \text{ per ogni } n \}$ è aperto nella topologia prodotto? Nella topologia box?
:::
