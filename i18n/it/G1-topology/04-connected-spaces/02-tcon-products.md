---
title: Prodotti
source: content/G1-topology/04-connected-spaces/02-tcon-products.md
source_hash: "681cd948"
translator: agent
reviewed_by: ""
---

Il piano è connesso, e così anche ogni $\mathbb{R}^n$. Il motivo è una proprietà dei prodotti, che vale per qualsiasi famiglia di spazi connessi nella topologia prodotto della @def:spq-product.

::: theorem thm:tcon-products (Prodotti di spazi connessi)
Siano $(X_i)_{i \in I}$ spazi connessi. Allora $\prod_i X_i$ è connesso.
:::

::: proof
Se qualche $X_i$ è vuoto, il prodotto è vuoto e connesso. Altrimenti sia $X = \prod_i X_i$.

*Due fattori.* Fissa $b \in X_2$. Per $x \in X_1$, l'insieme $T_x = (X_1 \times \{ b \}) \cup (\{ x \} \times X_2)$ è l'unione di due insiemi connessi che si incontrano in $(x, b)$. Ognuno è una copia omeomorfa di un fattore, poiché l'applicazione $y \mapsto (x, y)$ è un'immersione. Quindi $T_x$ è connesso per il @thm:tcon-union. Tutti gli insiemi $T_x$ contengono la retta $X_1 \times \{ b \}$ e la loro unione è $X_1 \times X_2$. Quindi $X_1 \times X_2$ è connesso. Per induzione, ogni prodotto finito è connesso.

*Qualsiasi famiglia.* Fissa un punto $a \in X$. Per un insieme finito $F \subseteq I$, sia $X_F$ l'insieme dei punti $x \in X$ con $x_i = a_i$ per ogni $i \notin F$. Questa è una copia omeomorfa di $\prod_{i \in F} X_i$, quindi è connessa e contiene $a$. Per il @thm:tcon-union l'unione $D$ di tutti gli insiemi $X_F$ è connessa. Un aperto della base $\prod_i U_i$ vincola le coordinate in un insieme finito $F$ e incontra $X_F$, quindi incontra $D$. Quindi $D$ è denso in $X$, e $X = \overline{D}$ è connesso per il @thm:tcon-closure.
:::

::: lean thm:tcon-products
:::

L'ultimo passo usa la topologia prodotto: un aperto della base vincola solo un numero finito di coordinate. Nella topologia box della @def:spq-box questa proprietà non vale, e nemmeno il teorema.

::: proposition prop:tcon-box (La topologia box)
Lo spazio $\mathbb{R}^\omega$ con la topologia box non è connesso.
:::

::: proof
Sia $U$ l'insieme delle successioni limitate e $V$ l'insieme delle successioni non limitate. Sono disgiunti, non vuoti e ricoprono $\mathbb{R}^\omega$. Per $x \in \mathbb{R}^\omega$, l'insieme $B = \prod_n (x_n - 1, x_n + 1)$ è aperto. Ogni $y \in B$ soddisfa $\lvert y_n - x_n \rvert < 1$ per ogni $n$, quindi $y$ è limitata esattamente quando lo è $x$. Quindi $B \subseteq U$ quando $x \in U$, e $B \subseteq V$ quando $x \in V$, e $U$ e $V$ sono aperti.
:::

Nella topologia prodotto gli stessi insiemi non sono aperti: un aperto della base attorno a $0$ contiene anche successioni non limitate, poiché lascia libere tutte le coordinate tranne un numero finito.

::: check chk:tcon-products
1. Dimostra che il prodotto dello spazio di Sierpiński con $[0, 1]$ è connesso.
2. $X \times Y$ è connesso quando $X$ è connesso e $Y$ è uno spazio discreto con due punti?
3. Dimostra che l'insieme delle successioni che sono $0$ da un certo indice in poi è denso in $\mathbb{R}^\omega$ con la topologia prodotto, e che non lo è con la topologia box.
:::
