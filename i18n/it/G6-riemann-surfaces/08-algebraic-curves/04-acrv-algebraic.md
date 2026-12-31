---
title: L'immagine è algebrica
source: content/G6-riemann-surfaces/08-algebraic-curves/04-acrv-algebraic.md
source_hash: "36d14f96"
translator: agent
reviewed_by: ""
---

Un embedding dà un sottoinsieme compatto $\varphi_D(X)$ di $\mathbb{P}^n$. Mostriamo ora che è l'insieme degli zeri comuni di alcuni polinomi. Prima diciamo che cosa è una curva in $\mathbb{P}^n$.

## Curve proiettive lisce

Un polinomio omogeneo $G$ in $X_0, \dots, X_n$ ha un insieme degli zeri ben definito in $\mathbb{P}^n$. Il suo gradiente $\nabla G = (\partial G/\partial X_0, \dots, \partial G/\partial X_n)$ in un punto $q$ è determinato a meno di un fattore non nullo dalla scelta delle coordinate di $q$.

::: definition def:acrv-projective-curve (Curva algebrica proiettiva liscia)
Sia $n \geq 1$. Una **curva algebrica proiettiva liscia** in $\mathbb{P}^n$ è un sottoinsieme connesso $C \subseteq \mathbb{P}^n$ con più di un punto tale che

1. $C$ è l'insieme degli zeri comuni di un insieme di polinomi omogenei, che può essere vuoto;
2. per ogni $q \in C$ esistono $n - 1$ polinomi omogenei che si annullano su $C$ e hanno gradienti linearmente indipendenti in $q$.
:::

::: lean def:acrv-projective-curve
:::

Per $n = 1$ la seconda condizione è vera a vuoto, e $C = \mathbb{P}^1$ è l'unico caso. Una curva proiettiva piana liscia della @def:rsurf-projective-curve è un esempio con $n = 2$, poiché è connessa per la @prop:brc-plane-curve-genus.

::: lemma lem:acrv-curve-surface (Una curva liscia è una superficie) {lean="none: the proof needs charts on a smooth projective curve by the implicit function theorem, and Mathlib has no complex manifold structure on projective space"}
Una curva algebrica proiettiva liscia $C$ è una superficie di Riemann compatta, su cui vicino a ogni punto un certo quoziente $X_j/X_k$ delle coordinate è una carta. L'inclusione $C \to \mathbb{P}^n$ è un embedding.
:::

::: proof
Sia $q \in C$ e scegli $k$ con $X_k(q) \neq 0$. Usiamo le coordinate affini $x_j = X_j/X_k$, $j \neq k$. Siano $G_1, \dots, G_{n - 1}$ come nella condizione 2. Per la formula di Eulero @eq:rsurf-euler ogni $\nabla G_i(q)$ è ortogonale al vettore delle coordinate $(X_0(q), \dots, X_n(q))$, cioè $\sum_j X_j \, \partial G_i/\partial X_j = 0$ in $q$. Quindi le derivate rispetto a $X_k$ sono combinazioni delle altre, con gli stessi coefficienti per tutti gli $i$. Perciò la matrice jacobiana di $G_1, \dots, G_{n - 1}$ nelle $n$ coordinate affini ha rango $n - 1$ in $q$.

Per il @thm:implicit-function, usato come nella dimostrazione del @thm:rsurf-affine-curve, gli zeri comuni di $G_1, \dots, G_{n - 1}$ vicino a $q$ sono l'immagine $Z$ di un disco per un'applicazione olomorfa $\psi$. Una delle coordinate $x_j$ è il parametro del disco. Vicino a $q$ si ha $C \subseteq Z$, e $C$ è formato dai punti $\psi(t)$ dove le funzioni $H \circ \psi$ sono nulle, per i polinomi $H$ della condizione 1. Se una di queste funzioni olomorfe non è nulla vicino al parametro di $q$, allora $q$ è un punto isolato di $C$. Questo è impossibile, poiché $C$ è connessa e ha più di un punto. Quindi $C = Z$ vicino a $q$, e $x_j$ è una carta. I cambi di carta sono olomorfi, poiché su $Z$ ogni quoziente di coordinate è una funzione olomorfa del parametro. Come sottoinsieme chiuso di $\mathbb{P}^n$, $C$ è compatta, di Hausdorff e ha una base numerabile. Una delle coordinate è una carta, quindi l'inclusione è un'immersione.
:::

## Proiezione su una retta

Sia $\varphi \colon X \to \mathbb{P}^n$ olomorfa e non costante, sia $C = \varphi(X)$ e siano $L_0, L_1$ due forme lineari nelle $X_j$. Se $L_0$ non si annulla su tutta $C$, il quoziente $L_1/L_0$ dà una funzione meromorfa $f = (L_1/L_0) \circ \varphi$ su $X$. È la proiezione di $C$ su $\mathbb{P}^1$ dal sottospazio $L_0 = L_1 = 0$. Se $C$ non incontra questo sottospazio, la proiezione soddisfa un'equazione di grado minimo.

::: lemma lem:acrv-projection (L'equazione di una proiezione) {lean="none: the proof uses the degree of a holomorphic map and the symmetric functions of a fibre, which Mathlib does not have"}
Siano $\varphi$, $C$, $L_0$, $L_1$ come sopra, e supponi che $L_0$ non sia $0$ su tutta $C$ e che $L_0$ e $L_1$ non abbiano zeri comuni su $C$. Allora $f$ non è costante. Sia $d$ il suo grado. Per ogni forma lineare $M$ esiste un polinomio omogeneo
$$ G = M^d + c_1(L_0, L_1) \, M^{d - 1} + \dots + c_d(L_0, L_1) , $$ {#eq:acrv-projection}
con $c_j$ omogeneo di grado $j$ in due variabili, che si annulla su $C$. Se $L_0(q) \neq 0$ per un punto $q \in \mathbb{P}^n$, e $p_1, \dots, p_d$ sono i punti della fibra $f^{-1}(t)$ sopra $t = (L_1/L_0)(q)$, contati con la loro molteplicità, allora
$$ \frac{G}{L_0^d}(q) = \prod_{i = 1}^d \Big( \frac{M}{L_0}(q) - \frac{M}{L_0}(\varphi(p_i)) \Big) . $$ {#eq:acrv-projection-product}
:::

::: proof
Supponi che $f$ sia la costante $c$. Allora $L_1 = c L_0$ su $C$, quindi $L_0$ non ha zeri su $C$. Tutte le funzioni $(X_j/L_0) \circ \varphi$ sono allora olomorfe su $X$, quindi costanti, e $\varphi$ è costante. Questo è escluso.

Sia $h = (M/L_0) \circ \varphi$. Un polo $p$ di $h$ è uno zero di $L_0$ su $C$. Lì $L_1 \neq 0$, quindi $p$ è un polo di $f$, e $h/f = (M/L_1) \circ \varphi$ è limitata vicino a ogni polo di $f$. Per la parte 2 del @lem:acrv-symmetric le funzioni simmetriche dei valori di $h$ sulle fibre di $f$ sono polinomi in $t$ di grado al più $j$. Moltiplica il $j$-esimo per $(-1)^j$ e chiamalo $\tilde{c}_j(t)$. Allora $c_j(L_0, L_1) = L_0^j \, \tilde{c}_j(L_1/L_0)$ è un polinomio omogeneo di grado $j$. Per $t$ fuori da un insieme finito, @eq:acrv-projection-product è la definizione dei $\tilde{c}_j$. Quando $t$ tende a uno dei punti che restano $t_0 \in \mathbb{C}$, i punti della fibra sopra $t$ tendono a quelli sopra $t_0$ con le loro molteplicità, per il @thm:rsurf-local-normal-form. Tutti e due i membri sono continui, quindi l'@eq:acrv-projection-product vale per ogni $t \in \mathbb{C}$. Mostra che $G = 0$ nei punti $q \in C$ con $L_0(q) \neq 0$, poiché allora $q = \varphi(p_i)$ per qualche $i$. Gli altri punti di $C$ sono un numero finito di immagini di zeri di $L_0$, e $G$ si annulla lì per continuità.
:::

Il prodotto è $0$ quando qualche $\varphi(p_i)$ ha la stessa proiezione di $q$ e lo stesso valore di $M/L_0$. La dimostrazione seguente sceglie $M$ in modo che questo non succeda (@fig:acrv-projection).

::: figure fig:acrv-projection {fig=g6-acrv-projection width=0.95}
Una proiezione può creare punti singolari. (a) La cubica sghemba $(s, s^2, s^3)$ per $|s| \leq 1.35$, e la retta tratteggiata per i suoi due punti $s = \pm 1$. La curva grigia è la sua proiezione sul piano inferiore. (b) La proiezione lungo la direzione di questa retta. I due punti hanno la stessa immagine, e l'immagine $y^2 = x^3 + x^2$ con $x = s^2 - 1$, $y = s^3 - s$ ha lì due rami.
:::

## Il teorema

::: theorem thm:acrv-algebraic (Le superfici di Riemann compatte sono curve algebriche) {lean="none: the proof uses embeddings into projective space by very ample divisors, which rest on the Riemann-Roch theorem that Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta.

1. Per ogni applicazione olomorfa $\varphi \colon X \to \mathbb{P}^n$ non costante, $\varphi(X)$ è l'insieme degli zeri comuni dei polinomi omogenei che si annullano sull'immagine.
2. Se $\varphi$ è un embedding, allora $C = \varphi(X)$ è una curva algebrica proiettiva liscia, e $\varphi \colon X \to C$ è biolomorfa.
3. Se $X$ ha genere $g$, allora $X$ è biolomorfa a una curva algebrica proiettiva liscia in $\mathbb{P}^{g + 1}$.
:::

::: proof
*Parte 1.* Sia $C = \varphi(X)$ e $q \notin C$. Serve un polinomio omogeneo $G$ che si annulli su $C$ e non in $q$. Scegli tre forme lineari. Ognuna delle condizioni seguenti esclude, nello spazio delle forme lineari, gli zeri di un numero finito di forme lineari non nulle, quindi si può soddisfare.

- Scegli $L_0$ con $L_0(q) \neq 0$ e $L_0 \neq 0$ in un punto di $C$. Allora $L_0$ ha un numero finito di zeri su $C$.
- Scegli $L_1$ che non sia $0$ in nessuno di questi zeri. Questo dà $f$, $d$ e $t = (L_1/L_0)(q)$ come nel @lem:acrv-projection, e la fibra $p_1, \dots, p_d$ sopra $t$.
- I punti $\varphi(p_i)$ sono diversi da $q$. Scegli $M$ con $(M/L_0)(\varphi(p_i)) \neq (M/L_0)(q)$ per ogni $i$.

Per questa $M$ il secondo membro dell'@eq:acrv-projection-product non è $0$. Quindi $G(q) \neq 0$.

*Parte 2.* Come immagine di $X$, $C$ è connessa e ha più di un punto. La condizione 1 della @def:acrv-projective-curve è la parte 1. Sia $q = \varphi(p)$. Scegli $L_0$ con $L_0(q) \neq 0$. Poiché $\varphi$ è un'immersione, qualche funzione $(X_j/L_0) \circ \varphi$ ha derivata non nulla in $p$. Quindi possiamo scegliere $L_1$ senza zeri comuni con $L_0$ su $C$ e tale che $f$ abbia derivata non nulla in $p$. La fibra di $f$ sopra $f(p)$ è $p_1 = p$, con molteplicità $1$, e punti $p_2, \dots, p_d$ diversi da $p$. Poiché $\varphi$ è iniettiva, $\varphi(p_i) \neq q$ per $i \geq 2$. Sia $M$ una forma lineare con
$$ (M/L_0)(\varphi(p_i)) \neq (M/L_0)(q) , \qquad i = 2, \dots, d . $$ {#eq:acrv-good-form}
Nell'@eq:acrv-projection deriviamo $G$ come polinomio in $L_0, L_1, M$. In $q$ la derivata rispetto a $M$ è $L_0(q)^{d - 1}$ volte la derivata di $\prod_i (T - (M/L_0)(\varphi(p_i)))$ in $T = (M/L_0)(q)$, per l'@eq:acrv-projection-product. Questa è una radice semplice, quindi la derivata è un numero $e \neq 0$. Per la regola della catena $\nabla G(q)$ è $e \nabla M$ più una combinazione di $\nabla L_0$ e $\nabla L_1$.

Le forme $L_0, L_1$ sono indipendenti, poiché $f$ non è costante. Le forme $M$ con l'@eq:acrv-good-form sono quelle fuori da un numero finito di sottospazi propri. Quindi possiamo scegliere $M_1, \dots, M_{n - 1}$ una dopo l'altra, ognuna con l'@eq:acrv-good-form e fuori dallo spazio generato da $L_0, L_1$ e dalle forme precedenti. I gradienti in $q$ degli $n - 1$ polinomi che corrispondono sono indipendenti. Questa è la condizione 2.

Per il @lem:acrv-curve-surface, $C$ è una superficie di Riemann con quozienti di coordinate come carte, quindi $\varphi \colon X \to C$ è olomorfa. È biettiva, quindi è biolomorfa per il @thm:rsurf-local-normal-form.

*Parte 3.* Questa è la parte 2 per l'embedding in $\mathbb{P}^{g + 1}$ del @thm:acrv-very-ample.
:::

La dimostrazione non ha bisogno della chiusura di un insieme di zeri affine. Funziona anche quando $C$ sta in un iperpiano. Per $n = 1$ non c'è nulla da scegliere nella parte 2.

::: corollary cor:acrv-rational-functions (Funzioni sulla curva) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
Sia $C \subseteq \mathbb{P}^n$ l'immagine di $X$ per un embedding. Ogni funzione meromorfa su $C$ è la restrizione di un quoziente $R/S$ di due polinomi omogenei dello stesso grado, dove $S$ non è $0$ su tutta $C$.
:::

::: proof
Siano $L_0$, $L_1$, $f$ e $d$ come nella dimostrazione della parte 2 per un dato punto. Scegli una fibra di $f$ sopra un punto di $\mathbb{C}$ con $d$ punti distinti. Hanno immagini distinte in $\mathbb{P}^n$, quindi esiste una forma lineare $M$ per cui $w = (M/L_0) \circ \varphi$ assume $d$ valori distinti lì. Per il @thm:acrv-primitive ogni funzione meromorfa è un'espressione razionale in $L_1/L_0$ e $M/L_0$. Elimina i denominatori con una potenza di $L_0$.
:::

Per $n = 2$ l'equazione si può rendere esplicita.

::: lemma lem:acrv-plane-image (Embedding nel piano) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve and the equation of a projection, which Mathlib does not have"}
Sia $\varphi \colon X \to \mathbb{P}^2$ un embedding di una superficie di Riemann compatta, e siano $L_0, L_1$ e $d$ come nel @lem:acrv-projection. Allora $\varphi(X)$ è una curva proiettiva piana liscia di grado $d$.
:::

::: proof
Sia $M$ una forma lineare indipendente da $L_0, L_1$, e sia $G$ il polinomio @eq:acrv-projection di grado $d$.

*L'insieme degli zeri di $G$ è $C$.* Sia $G(q) = 0$. Se $L_0(q) \neq 0$, allora per l'@eq:acrv-projection-product qualche $\varphi(p_i)$ ha gli stessi valori di $L_1/L_0$ e $M/L_0$ di $q$, quindi $q = \varphi(p_i)$. Se $L_1(q) \neq 0$, scambia i ruoli di $L_0$ e $L_1$. Si ottiene la stessa $G$: tutti e due i polinomi divisi per $L_1^d$ sono il prodotto dei $(M/L_1)(q) - (M/L_1)(\varphi(p_i))$ sulla fibra, dove $L_0$ e $L_1$ sono tutti e due diversi da $0$. Se $L_0(q) = L_1(q) = 0$, allora $M(q) \neq 0$ e $G(q) = M(q)^d \neq 0$.

*Due scelte danno la stessa curva e lo stesso polinomio.* Sia $P(x, y)$ il polinomio $G$ con $L_0 = 1$, $L_1 = x$, $M = y$. Su una fibra di $f$ con $d$ punti distinti, la funzione $w = (M/L_0) \circ \varphi$ assume $d$ valori distinti, poiché $L_1/L_0$ e $M/L_0$ determinano un punto. Il polinomio del @thm:acrv-primitive per $f$ e $w$ ha grado $d$ in $y$ e divide $P$, e $P$ ha termine principale $y^d$. Quindi $P$ è questo polinomio a meno di una costante. Sia $G'$ relativo a un'altra scelta $L_0', L_1', M'$. Il grado di $G'$ è il numero degli zeri di $L_0'$ su $C$, con le molteplicità. Questo è il grado del divisore di $L_0'/L_0$ più quel numero per $L_0$, quindi è $d$. Il polinomio $G'$ si annulla su $C$, quindi con $L_0 = 1$ è un multiplo di $P$, di grado al più $d$. Quindi $G'$ è $G$ per una costante.

*Il gradiente.* Sia $q = \varphi(p)$. Come nella parte 2 del @thm:acrv-algebraic esiste una scelta $L_0', L_1'$ per cui $f'$ ha derivata non nulla in $p$. Ogni $M'$ indipendente da $L_0'$ e $L_1'$ soddisfa l'@eq:acrv-good-form, poiché gli altri punti della fibra hanno lo stesso valore di $L_1'/L_0'$ e sono diversi da $q$. Quindi $\nabla G'(q) \neq 0$, e $\nabla G(q) \neq 0$.
:::

## Due teoremi generali

Il @thm:acrv-algebraic è un caso di due teoremi sugli spazi complessi di dimensione qualsiasi. Li enunciamo senza dimostrazione, e nessuna dimostrazione in questo capitolo li usa. Il teorema di Chow dice che ogni sottoinsieme chiuso di $\mathbb{P}^n$ che è localmente l'insieme degli zeri di funzioni olomorfe è l'insieme degli zeri di polinomi omogenei [@chow1949]. Il teorema di Serre, chiamato GAGA dal titolo dell'articolo, confronta i fasci coerenti su una varietà proiettiva con i fasci analitici coerenti sulla stessa varietà. Le due teorie coincidono [@serre1956].

::: check chk:acrv-algebraic
1. Per $X = \mathbb{P}^1$ e $\varphi = (1 : z : z^2)$, prendi $L_0 = X_0$, $L_1 = X_2$ e $M = X_1$. Trova $d$ e il polinomio $G$.
2. Perché la scelta $L_0 = X_0$, $L_1 = X_1$ non si può usare in questo esempio?
3. Trova due polinomi omogenei che si annullano sulla cubica sghemba $(1 : z : z^2 : z^3)$ e hanno gradienti indipendenti in $(1 : 0 : 0 : 0)$.
:::
