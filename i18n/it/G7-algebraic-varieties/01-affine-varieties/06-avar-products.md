---
title: Prodotti
source: content/G7-algebraic-varieties/01-affine-varieties/06-avar-products.md
source_hash: "931fae87"
translator: agent
reviewed_by: ""
---

Il piano è il prodotto di due rette. Per le varietà $X \subseteq \mathbb{A}^n$ e $Y \subseteq \mathbb{A}^m$ l'insieme delle coppie $X \times Y$ sta in $\mathbb{A}^{n + m}$, ed è di nuovo una varietà.

## Il prodotto e il suo anello

::: definition def:avar-product (Prodotto di varietà)
Siano $X \subseteq \mathbb{A}^n$ e $Y \subseteq \mathbb{A}^m$ varietà affini. Il **prodotto di varietà** $X \times Y$ è l'insieme dei punti $(p, q) \in \mathbb{A}^{n + m}$ con $p \in X$ e $q \in Y$, con la topologia di Zariski di $\mathbb{A}^{n + m}$.
:::

::: lean def:avar-product
:::

Siano $x_1, \dots, x_n$ le coordinate di $\mathbb{A}^n$ e $y_1, \dots, y_m$ quelle di $\mathbb{A}^m$. L'insieme $X \times Y$ è chiuso in $\mathbb{A}^{n + m}$: è l'insieme degli zeri dei polinomi di $I(X)$ nelle $x_i$ e dei polinomi di $I(Y)$ nelle $y_j$. Le proiezioni su $X$ e su $Y$ sono applicazioni polinomiali. Un'applicazione polinomiale da una varietà $Z$ a $X \times Y$ è la stessa cosa di una coppia di applicazioni polinomiali $Z \to X$ e $Z \to Y$, poiché le sue coordinate sono le coordinate delle due applicazioni.

Quali funzioni vivono su $X \times Y$? Da $f \in k[X]$ e $g \in k[Y]$ si ottiene la funzione $(p, q) \mapsto f(p)g(q)$. Le somme di queste funzioni danno tutte le funzioni polinomiali, poiché un monomio nelle $x_i$ e nelle $y_j$ è un monomio nelle $x_i$ moltiplicato per un monomio nelle $y_j$. Queste somme formano il prodotto tensoriale.

::: proposition prop:avar-product-ring (L'anello delle coordinate di un prodotto) {lean="none: Mathlib has no coordinate ring of a product of affine varieties as sets of points, so the isomorphism with the tensor product has no statement there"}
Siano $X$ e $Y$ varietà affini. Esiste un isomorfismo di $k$-algebre
$$ \tau : k[X] \otimes_k k[Y] \to k[X \times Y] , \qquad \tau(f \otimes g)(p, q) = f(p)\,g(q) . $$ {#eq:avar-product-ring}
:::

::: proof
Le due proiezioni danno omomorfismi $k[X] \to k[X \times Y]$ e $k[Y] \to k[X \times Y]$ di $k$-algebre. Per A6, @thm:tnsm-algebra, esiste un unico omomorfismo di $k$-algebre $\tau$ che manda $f \otimes g$ nel prodotto delle immagini di $f$ e $g$. È suriettivo, poiché $k[X \times Y]$ è generato dalle funzioni coordinate $x_i = \tau(x_i \otimes 1)$ e $y_j = \tau(1 \otimes y_j)$. Che $\tau$ sia iniettivo è l'@exr:avar-product-ring.
:::

Quindi $k[X] \otimes_k k[Y]$ è un anello di funzioni, e non ha elementi nilpotenti tranne $0$.

## Prodotti irriducibili

::: theorem thm:avar-product (Prodotti di varietà irriducibili) {lean="none: Mathlib has no irreducibility of a product of affine varieties in the Zariski topology of k^(n + m), which is not the product topology"}
Siano $X$ e $Y$ varietà affini irriducibili. Allora $X \times Y$ è irriducibile.
:::

::: proof
Il prodotto non è vuoto. Sia $X \times Y = Z_1 \cup Z_2$ con sottoinsiemi chiusi $Z_1$ e $Z_2$.

1. *Ogni copia di $X$ sta in uno dei due insiemi.* Sia $q \in Y$. L'applicazione $X \to X \times Y$, $p \mapsto (p, q)$, è polinomiale, quindi è continua. Perciò $X$ è l'unione degli insiemi chiusi $\{p : (p, q) \in Z_1\}$ e $\{p : (p, q) \in Z_2\}$. Poiché $X$ è irriducibile, uno di essi è $X$. Quindi $X \times \{q\} \subseteq Z_1$ oppure $X \times \{q\} \subseteq Z_2$.
2. *I punti $q$ di ciascun tipo formano un insieme chiuso.* Per $i = 1, 2$ sia $Y_i = \{ q \in Y : X \times \{q\} \subseteq Z_i \}$. Allora
$$ Y_i = \bigcap_{p \in X} \{ q \in Y : (p, q) \in Z_i \} . $$
Per $p$ fissato l'applicazione $Y \to X \times Y$, $q \mapsto (p, q)$, è continua. Quindi ogni insieme nell'intersezione è chiuso, e $Y_i$ è chiuso.
3. *Un tipo basta.* Per il passo 1, $Y = Y_1 \cup Y_2$. Poiché $Y$ è irriducibile, $Y = Y_i$ per un certo $i$. Allora $X \times Y \subseteq Z_i$.
:::

::: corollary cor:avar-tensor-domain (Prodotti tensoriali di domini) {lean="none: Mathlib does not have that the tensor product of two finitely generated domains over an algebraically closed field is a domain"}
Siano $A$ e $B$ $k$-algebre finitamente generate che sono domini, con $k$ algebricamente chiuso. Allora $A \otimes_k B$ è un dominio.
:::

::: proof
Come nella @sec:avar-maps, $A \cong k[X]$ e $B \cong k[Y]$ per varietà affini $X$ e $Y$, che sono irriducibili per il @thm:avar-dictionary. Per la @prop:avar-product-ring e il @thm:avar-product, $A \otimes_k B \cong k[X \times Y]$ è un dominio.
:::

Il corollario non vale su $\mathbb{R}$: l'anello $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ è isomorfo a $\mathbb{C} \times \mathbb{C}$ (A6, @prop:tnsm-cc), quindi ha divisori dello zero.

Se $X$ e $Y$ sono riducibili con componenti $X_i$ e $Y_j$, allora $X \times Y$ è l'unione degli insiemi chiusi $X_i \times Y_j$. Sono irriducibili per il teorema, e nessuno contiene un altro. Quindi sono le componenti di $X \times Y$.

## La topologia di un prodotto

Sul prodotto di due spazi topologici si dà la topologia prodotto, in cui gli insiemi $U \times W$ con $U$ e $W$ aperti formano una base (G1, @def:spq-product). La topologia di Zariski su $X \times Y$ contiene questi insiemi, poiché $U \times W$ è l'intersezione delle controimmagini di $U$ e $W$ con le proiezioni. È quindi più fine della topologia prodotto. Per $\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$ è strettamente più fine.

Un sottoinsieme aperto non vuoto di $\mathbb{A}^1$ è la retta privata di un numero finito di punti. Quindi un aperto di base $U \times W$ della topologia prodotto è il piano privato di un numero finito di rette verticali e orizzontali. La diagonale $\Delta = V(x - y) \subseteq \mathbb{A}^2$ è chiusa nella topologia di Zariski. Se fosse chiusa nella topologia prodotto, allora attorno a ogni punto esterno a $\Delta$ ci sarebbe un insieme $U \times W$ che non incontra $\Delta$. La @fig:avar-product mostra che cosa accade, e l'@exr:avar-diagonal determina tutti gli insiemi chiusi della topologia prodotto.

::: figure fig:avar-product {fig=g7-avar-product width=0.95}
A sinistra: la diagonale $x = y$ e un punto $p$ fuori di essa. A destra: un aperto di base della topologia prodotto che contiene $p$ è il piano privato delle rette tratteggiate. Manca solo un numero finito di punti della diagonale (punti aperti).
:::

La diagonale è utile per ogni varietà $X \subseteq \mathbb{A}^n$. L'insieme $\Delta_X = \{(p, p)\} \subseteq X \times X$ è chiuso, con le equazioni $x_i = y_i$. Uno spazio topologico è di Hausdorff esattamente quando la sua diagonale è chiusa nella topologia prodotto (G1, @exr:spq-hausdorff-product). Qui $X$ raramente è di Hausdorff, ma la sua diagonale è chiusa nella topologia più fine.

::: proposition prop:avar-agree (Applicazioni che coincidono su un insieme denso) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points with the Zariski topology, so the closed set where two maps agree has no statement there"}
Siano $\varphi, \psi : X \to Y$ applicazioni polinomiali. L'insieme dei punti $p \in X$ con $\varphi(p) = \psi(p)$ è chiuso in $X$. Quindi se $\varphi$ e $\psi$ coincidono su un sottoinsieme denso di $X$, allora $\varphi = \psi$.
:::

::: proof
L'applicazione $p \mapsto (\varphi(p), \psi(p))$ da $X$ a $Y \times Y$ è polinomiale, e l'insieme è la controimmagine dell'insieme chiuso $\Delta_Y$. Un sottoinsieme denso ha chiusura $X$.
:::

::: check chk:avar-products
1. Trova l'anello delle coordinate e le componenti di $V(xy) \times \mathbb{A}^1$.
2. Siano $Z \subseteq X$ e $W \subseteq Y$ sottoinsiemi chiusi. $Z \times W$ è chiuso nella topologia prodotto di $X \times Y$?
3. Il polinomio $x^2 - y^3$ è irriducibile in $k[x, y]$. Perché questo dimostra che $k[x, y]/(x^2 - y^3) \otimes_k k[z, w]/(z^2 - w^3)$ è un dominio?
:::
