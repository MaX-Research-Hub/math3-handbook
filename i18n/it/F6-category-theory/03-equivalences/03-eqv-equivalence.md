---
title: Equivalenze
source: content/F6-category-theory/03-equivalences/03-eqv-equivalence.md
source_hash: "deaba361"
translator: agent
reviewed_by: ""
---

Un isomorfismo di categorie richiede $G \circ F = 1$ e $F \circ G = 1$. Un'equivalenza richiede queste equazioni solo a meno di isomorfismo naturale.

## La definizione

::: definition def:eqv-equivalence (Equivalenza di categorie)
Un'**equivalenza di categorie** da $\mathcal{C}$ a $\mathcal{D}$ è un funtore $F \colon \mathcal{C} \to \mathcal{D}$ insieme a un funtore $G \colon \mathcal{D} \to \mathcal{C}$ e isomorfismi naturali
$$ \eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F , \qquad \varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}} . $$
Allora $G$ è un'equivalenza inversa di $F$. Quando questi dati esistono, $\mathcal{C}$ e $\mathcal{D}$ sono **categorie equivalenti**, e scriviamo $\mathcal{C} \simeq \mathcal{D}$.
:::

::: lean def:eqv-equivalence
:::

Quindi per ogni oggetto $X$ di $\mathcal{C}$ esiste un isomorfismo $\eta_X \colon X \to G(F(X))$, e per ogni morfismo $f \colon X \to X'$ il quadrato $G(F(f)) \circ \eta_X = \eta_{X'} \circ f$ commuta. Allo stesso modo $\varepsilon_Y \colon F(G(Y)) \to Y$ è un isomorfismo per ogni $Y$ di $\mathcal{D}$, naturale in $Y$. Un isomorfismo di categorie è un'equivalenza con $\eta$ e $\varepsilon$ identità.

I gruppoidi forniscono il primo esempio. Per $n \ge 0$, sia $\mathcal{B}_n$ la categoria i cui oggetti sono gli insiemi con $n$ elementi e i cui morfismi sono le biiezioni. È un gruppoide (@ex:cat-groupoids). Sia $[n] = \{1, \dots, n\}$ e sia $\mathsf{B}S_n$ la categoria con un solo oggetto $\ast$ del gruppo simmetrico. La @fig:eqv-equivalence mostra il caso $n = 2$.

::: example ex:eqv-bijections (Insiemi con n elementi e il gruppo simmetrico)
Le categorie $\mathcal{B}_n$ e $\mathsf{B}S_n$ sono equivalenti. Sia $F \colon \mathsf{B}S_n \to \mathcal{B}_n$ che manda $\ast$ in $[n]$ e una permutazione $\sigma$ in sé stessa. Per l'altro verso, scegli per ogni insieme $X$ con $n$ elementi una biiezione $\varphi_X \colon X \to [n]$, una numerazione di $X$, con $\varphi_{[n]} = 1_{[n]}$. Sia $G(X) = \ast$ e $G(f) = \varphi_Y \circ f \circ \varphi_X^{-1}$ per $f \colon X \to Y$. Allora $G$ conserva identità e composti, poiché i fattori $\varphi_Y^{-1} \circ \varphi_Y$ al centro si semplificano.

Qui $G \circ F = 1$, poiché $\varphi_{[n]}$ è l'identità, quindi $\eta$ è l'identità. Inoltre $F(G(X)) = [n]$. Sia $\varepsilon_X = \varphi_X^{-1} \colon [n] \to X$. Per $f \colon X \to Y$,
$$ \varepsilon_Y \circ F(G(f)) = \varphi_Y^{-1} \circ \varphi_Y \circ f \circ \varphi_X^{-1} = f \circ \varepsilon_X , $$
quindi $\varepsilon$ è naturale, e ogni componente è una biiezione.
:::

::: figure fig:eqv-equivalence {fig=f6-eqv-equivalence width=0.85}
L'equivalenza tra $\mathsf{B}S_2$ e gli insiemi con due elementi, sui tre insiemi $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$. A sinistra: l'unico oggetto $\ast$ con lo scambio $s$. A destra: i tre insiemi e alcune biiezioni tra loro. La freccia tratteggiata è $F$, che manda $s$ nello scambio $F(s)$ di $\{1, 2\}$. Le frecce grigie sono le componenti $\varepsilon_X$. Il programma costruisce tutte le $18$ biiezioni tra i tre insiemi e verifica che $G$ è un funtore e che ogni quadrato di naturalità di $\varepsilon$ commuta.
:::

Il funtore $F$ non è un isomorfismo di categorie quando $n \ge 1$, poiché $\mathcal{B}_n$ ha molti oggetti. La stessa dimostrazione mostra che un gruppoide non vuoto in cui tutti gli oggetti sono isomorfi è determinato a meno di equivalenza dal gruppo degli automorfismi di uno dei suoi oggetti (@exr:eqv-groupoid-connected).

## Matrici e spazi

::: theorem thm:eqv-mat-vect (Matrici e spazi sono equivalenti)
Il funtore $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$ che manda $n$ in $K^n$ e $A$ in $x \mapsto Ax$ è un'equivalenza di categorie. Quindi $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$.
:::

::: proof
Scegliamo una base ordinata $b^V = (b_1, \dots, b_n)$ di ogni spazio $V$ di dimensione finita, con la base standard per ogni $K^n$. Sia $G(V) = \dim V$. Per un'applicazione lineare $T \colon V \to W$, sia $G(T)$ la matrice di $T$ nelle basi scelte: la sua colonna $j$ contiene le coordinate di $T(b^V_j)$ nella base $b^W$. La matrice di un composto è il prodotto delle matrici, e la matrice di $1_V$ è la matrice identità (@thm:composition-matrix, la cui dimostrazione vale per basi qualsiasi su un campo qualsiasi). Quindi $G$ è un funtore.

Le basi degli spazi $K^n$ sono quelle standard, quindi $G(M(A)) = A$ e $G \circ M = 1$. Inoltre $M(G(V)) = K^n$ con $n = \dim V$. Sia $\varepsilon_V \colon K^n \to V$ l'applicazione $x \mapsto x_1 b^V_1 + \dots + x_n b^V_n$, un isomorfismo. Per $T \colon V \to W$ con matrice $A = G(T)$, entrambe le applicazioni $\varepsilon_W \circ M(A)$ e $T \circ \varepsilon_V$ mandano il vettore standard $e_j$ in $T(b^V_j) = \sum_i A_{ij} b^W_i$. Quindi sono uguali, $\varepsilon$ è naturale, ed è un isomorfismo naturale $M \circ G \Rightarrow 1$.
:::

::: lean thm:eqv-mat-vect
:::

La dimostrazione sceglie una base di ogni spazio di dimensione finita in una volta sola. Questi spazi formano una classe propria, quindi si tratta di una scelta su una classe, che ZFC non fornisce. Come la maggior parte dei libri sulle categorie, anche questo libro la ammette. Un modo è l'assioma di scelta globale. Un altro è lavorare in un universo $U$ (@sec:cat-size), dove la classe diventa un insieme e vale l'ordinario assioma della scelta. In pratica la scelta è quella consueta: per calcolare con un'applicazione lineare, si scelgono basi e si lavora con la matrice.

## Preordini e insiemi parzialmente ordinati

Un preordine $P$ è una categoria con al massimo un morfismo da $x$ a $y$ (@ex:cat-preorder-category). Due elementi sono isomorfi quando $x \le y$ e $y \le x$ (@prop:cat-poset-iso). Scrivi $x \sim y$ per questo. È una relazione di equivalenza, e l'ordine passa al quoziente $P/{\sim}$: poni $[x] \le [y]$ quando $x \le y$. Questo è ben definito, poiché $x' \le x \le y \le y'$ per $x' \sim x$ e $y \sim y'$. È un ordine parziale, poiché $[x] \le [y] \le [x]$ dà $x \sim y$. La @fig:eqv-preorder mostra un esempio.

::: example ex:eqv-preorder (Un preordine è equivalente a un insieme parzialmente ordinato)
Sia $F \colon P \to P/{\sim}$ l'applicazione quoziente $x \mapsto [x]$. È monotona, quindi è un funtore. Scegli un rappresentante $r(c)$ in ogni classe $c$, e sia $G \colon P/{\sim} \to P$ dato da $c \mapsto r(c)$. È monotono, poiché $[x] \le [y]$ dà $r[x] \sim x \le y \sim r[y]$. Allora $F \circ G$ è l'identità di $P/{\sim}$. Inoltre $G(F(x)) = r[x] \sim x$, quindi esiste un isomorfismo $\eta_x \colon x \to r[x]$. Tutti i quadrati commutano in un preordine, poiché ogni insieme Hom ha al massimo un elemento. Quindi $\eta$ è naturale, e $P \simeq P/{\sim}$.
:::

::: figure fig:eqv-preorder {fig=f6-eqv-preorder width=0.8}
Il preordine su $\{-2, -1, 0, 1, 2\}$ con $x \le y$ quando $|x| \le |y|$. A sinistra: le sue classi di elementi isomorfi, $\{0\}$, $\{-1, 1\}$ e $\{-2, 2\}$, con frecce in entrambe le direzioni all'interno di una classe. A destra: l'ordine parziale delle classi, la catena $0 < 1 < 2$. Il programma verifica che la relazione è un preordine, calcola le classi e verifica che l'ordine delle classi è ben definito ed è una catena.
:::

## L'equivalenza è una relazione di equivalenza

::: proposition prop:eqv-inverse (Equivalenze inverse)
Se $(F, G, \eta, \varepsilon)$ è un'equivalenza da $\mathcal{C}$ a $\mathcal{D}$, allora $(G, F, \varepsilon^{-1}, \eta^{-1})$ è un'equivalenza da $\mathcal{D}$ a $\mathcal{C}$. Ogni funtore identità è un'equivalenza.
:::

::: proof
L'inverso di un isomorfismo naturale è naturale (@thm:fnt-componentwise-iso). Quindi $\varepsilon^{-1} \colon 1_{\mathcal{D}} \Rightarrow F \circ G$ e $\eta^{-1} \colon G \circ F \Rightarrow 1_{\mathcal{C}}$ sono isomorfismi naturali, come richiede la definizione con i ruoli di $F$ e $G$ scambiati. Per il funtore identità prendi $G = 1$ e le identità per $\eta$ e $\varepsilon$.
:::

::: lean prop:eqv-inverse
:::

::: proposition prop:eqv-compose (Composti di equivalenze)
Sia $(F, G, \eta, \varepsilon)$ un'equivalenza da $\mathcal{C}$ a $\mathcal{D}$ e $(F', G', \eta', \varepsilon')$ un'equivalenza da $\mathcal{D}$ a $\mathcal{E}$. Allora $F' \circ F$ è un'equivalenza da $\mathcal{C}$ a $\mathcal{E}$, con equivalenza inversa $G \circ G'$.
:::

::: proof
Per $X$ in $\mathcal{C}$, sia $\theta_X = G(\eta'_{F(X)}) \circ \eta_X \colon X \to G G' F' F (X)$. È un composto di isomorfismi, poiché $G$ conserva gli isomorfismi (@prop:fnt-preserves-iso). Per $f \colon X \to Y$, la naturalità di $\eta'$ in $F(f)$ e di $\eta$ in $f$ danno
$$ G G' F' F(f) \circ G(\eta'_{F(X)}) \circ \eta_X = G(\eta'_{F(Y)}) \circ G F(f) \circ \eta_X = G(\eta'_{F(Y)}) \circ \eta_Y \circ f . $$
Quindi $\theta$ è un isomorfismo naturale $1_{\mathcal{C}} \Rightarrow (G \circ G') \circ (F' \circ F)$. Allo stesso modo $\varepsilon'_Z \circ F'(\varepsilon_{G'(Z)})$ è un isomorfismo naturale $(F' \circ F) \circ (G \circ G') \Rightarrow 1_{\mathcal{E}}$.
:::

::: lean prop:eqv-compose
:::

Quindi $\simeq$ è riflessiva, simmetrica e transitiva. La proposizione dice inoltre che l'equivalenza $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$ e l'equivalenza di un preordine con il suo insieme parzialmente ordinato di classi possono essere combinate con qualsiasi altra equivalenza.

::: check chk:eqv-equivalence
1. Nell'@ex:eqv-preorder, sia $P$ l'insieme dei numeri interi con $x \le y$ quando $|x| \le |y|$. Che cos'è $P/{\sim}$? Quali sono le due possibili scelte di $G$ sulla classe di $5$?
2. Nella dimostrazione del @thm:eqv-mat-vect, sia $V$ lo spazio dei polinomi di grado minore di $2$ su $\mathbb{R}$ con la base $(1, t)$, e $T$ la derivata $V \to V$. Quanto vale $G(T)$?
3. Dimostra che una categoria equivalente a un gruppoide è un gruppoide.
:::
