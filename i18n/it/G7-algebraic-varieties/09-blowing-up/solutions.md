---
title: Soluzioni
source: content/G7-algebraic-varieties/09-blowing-up/solutions.md
source_hash: "186d7a3d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:blw-opening
1. Si ottiene $x^2y_1^2 = x^3$, cioè $x^2(y_1^2 - x) = 0$. La nuova curva è la parabola $x = y_1^2$. Incontra la retta $x = 0$ solo nell'origine.
2. I punti $(0, y)$ con $y \ne 0$. Un punto con $x \ne 0$ è l'immagine di $(x, y/x)$, e l'origine è l'immagine di tutti i punti $(0, y_1)$.
3. L'equazione $xy_1 = cx$ dà $y_1 = c$ per $x \ne 0$. Quindi le rette per l'origine diventano le rette orizzontali $y_1 = c$. Sono parallele e incontrano la retta $x = 0$ in punti diversi.
:::

::: answer chk:blw-point
1. La prima carta è l'insieme $u \ne 0$, quindi il punto $[0 : 1]$ manca. Appartiene alla retta $x = 0$.
2. Fuori da $p$ l'applicazione è un isomorfismo. Sia $p$ l'origine di uno spazio affine e sia $t$ un uniformizzante di $X$ in $p$. Allora $x_i = ta_i$ con funzioni regolari $a_i$ vicino a $p$. Non tutti gli $a_i(p)$ sono nulli, perché gli $x_i$ generano l'ideale massimale. Quindi vicino a $p$ la proiezione $\pi_p = [a_1 : \dots : a_n]$ è un morfismo, anche in $p$. Il suo grafico è chiuso (@prop:mrat-graph) e contiene un punto sopra $p$. Questo grafico è $\widetilde{X}$ e $\sigma$ è un isomorfismo.
3. $X$ è l'unione del piano $x = 0$ e della retta $y = z = 0$. Il piano dà la retta $x = 0$ di $\mathbb{P}^2$ e la retta dà il punto $[1 : 0 : 0]$. Quindi $E$ è l'unione di una retta e di un punto fuori da questa retta.
:::

::: answer chk:blw-strict
1. Il punto di $E$ che manca nella prima carta è la direzione di $x = 0$. Per la @prop:blw-strict, usata nella seconda carta, la trasformata stretta contiene solo le direzioni delle rette tangenti a $f$.
2. In due punti, le direzioni di $x = 0$ e di $y = 0$. La retta tangente $y = 0$ ha molteplicità $1$, quindi il suo punto è liscio. La retta tangente $x = 0$ ha molteplicità $2$, quindi il suo punto ha molteplicità $1$ oppure $2$.
3. Il polinomio è irriducibile, perché $y$ non è un quadrato. Quindi ogni elemento di $I(X)$ è un suo multiplo, e la sua parte più bassa definisce il cono tangente. Nell'origine questo è $z^2$, e il cono è il piano $z = 0$. In $(0, 1, 0)$ poni $y = 1 + v$ e ottieni $z^2 - x^2 - x^2v$ con parte più bassa $z^2 - x^2$. Il cono è l'unione dei piani $z = x$ e $z = -x$. In caratteristica $2$ è il solo piano $z = x$.
:::

::: answer chk:blw-resolution
1. La molteplicità è $2$ e la trasformata stretta è liscia. Quindi $\delta = 1$. In $k[t^2, t^3]$ l'unico esponente mancante è $1$, che è di nuovo uno.
2. La trasformata stretta ha $m$ punti distinti sopra $p$, uno per ogni retta tangente. Ogni retta tangente ha molteplicità $1$, quindi questi punti sono lisci per la @prop:blw-strict. Quindi $\delta(p) = m(m - 1)/2$.
3. Per $f = x$ l'elemento $x$ è $0$ in $\mathcal{O} = R/(x)$, quindi $\mathcal{O}[1/x]$ è l'anello nullo e non contiene $\mathcal{O}$. La curva $x = 0$ è liscia, ma la sua trasformata stretta non ha nessun punto nella prima carta.
:::

::: answer chk:blw-noether
1. Nell'origine le molteplicità sono $2$ e $1$. Le trasformate strette sono $x = y_1^2$ e $y_1 = 0$. Si incontrano nell'origine della prima carta, tutte e due con molteplicità $1$, e lì hanno tangenti diverse. Quindi c'è un punto comune infinitamente vicino, e $i = 2 \cdot 1 + 1 \cdot 1 = 3$. Questo è l'ordine di $y = t^3$ sulla cuspide.
2. L'ideale $(y - x^2, x^5)$ dà $i = 5$. Tutte e due le curve sono lisce, quindi tutti i prodotti di molteplicità sono $1$, e ci sono cinque punti comuni: l'origine e quattro punti infinitamente vicini.
3. Su $E$ ci sono $m$ punti comuni, uno per ogni retta tangente, e lì le due curve hanno molteplicità $1$. Quindi la somma nell'@eq:blw-noether contiene $m \cdot m$ più $m$ termini, ognuno uguale a $1$.
:::

::: answer chk:blw-genus
1. Per la @prop:blw-double, $\delta = 2$. Quindi $g = 3 - 2 = 1$.
2. Prima di tutto il genere sarebbe al più $3 - 3 - 1 < 0$. Inoltre, sia $L$ la retta per i due punti. Incontra la quartica almeno $3 + 2 = 5$ volte, quindi è una componente per il teorema di Bézout.
3. Qui $d = 3$ e l'unico punto singolare $[0 : 0 : 1]$ ha molteplicità $2$ e poi $1$. Quindi $g = 1 - 1 = 0$.
:::

::: answer chk:blw-maps
1. $\sigma$ contrae $E_1, E_2, E_3$ e $\tau$ contrae $L_1, L_2, L_3$. Considera la trasformata stretta di una retta $y = cx$ con $c \ne 0$. L'applicazione $\sigma$ la manda su questa retta e $\tau$ la manda sulla retta $x' = cy'$.
2. Nel piano affine $z = 1$ il morfismo è la seconda proiezione $B \to \mathbb{P}^1$. La sua fibra sopra $[u : v]$ è la trasformata stretta della retta per $p_3$ con questa direzione. La trasformata stretta è isomorfa alla retta, quindi tutte le fibre sono isomorfe a $\mathbb{P}^1$. La curva $E$ le incontra ognuna in un punto.
:::

::: answer chk:blw-classes
1. La classe è $(3; 2)$, quindi il numero è $9 - 4 = 5$.
2. La classe di una retta così è $(1; 1)$. Il prodotto di due di queste classi è $1 - 1 = 0$, quindi due rette diverse danno curve disgiunte per il @thm:blw-classes.
3. Tutte e due le classi sono $(2; 1, 1, 1, 1)$ e il loro prodotto è $4 - 4 = 0$. Se le coniche non hanno una componente comune, le trasformate strette non hanno punti comuni.
:::

## Esercizi

::: solution exr:blw-two-charts
Nella prima carta $y = xy_1$ dà $x^2y_1 = x^3 + x^3y_1^3$. Dividi per $x^2$:
$$ y_1 = x(1 + y_1^3) . $$
Per $x = 0$ ottieni $y_1 = 0$. Quindi la carta mostra il ramo con la retta tangente $y = 0$.

Nella seconda carta $x = x_1y$ dà $x_1 = y(1 + x_1^3)$ nello stesso modo. Incontra $E$, che è $y = 0$, nel punto $x_1 = 0$, e mostra il ramo con la retta tangente $x = 0$. In questi due punti tutte e due le equazioni hanno una parte lineare, $y_1 - x$ e $x_1 - y$, quindi lì la trasformata stretta è liscia.
:::

::: solution exr:blw-cone-point
Sia $f = x^2 + y^2 - z^2 - z^3$. Come polinomio in $x$ è $x^2 - (z^3 + z^2 - y^2)$. La parentesi ha grado dispari $3$, quindi non è un quadrato in $k[y, z]$. Quindi $f$ è irriducibile e $I(X) = (f)$. La parte più bassa di $gf$ è $g_*f_*$. Quindi $C_0X$ è il cono $x^2 + y^2 = z^2$.

In caratteristica $2$ si ha $x^2 + y^2 - z^2 = (x + y + z)^2$. Il polinomio $f$ resta irriducibile e il cono tangente è il piano $x + y + z = 0$.
:::

::: solution exr:blw-seven
Con $y = xy_1$ l'equazione $y^2 = x^7$ diventa $y_1^2 = x^5$. I passi successivi danno $y_2^2 = x^3$ e $y_3^2 = x$. L'ultima curva è liscia. In ogni passo c'è un solo punto sopra l'origine. Quindi servono tre scoppiamenti, in punti di molteplicità $2$, e $\delta = 1 + 1 + 1 = 3$.

Con $x = t^2$ e $y = t^7$ l'anello della curva è $k[t^2, t^7]$ e la sua chiusura integrale è $k[t]$. Gli esponenti che non compaiono sono $1, 3, 5$. Sono tre.
:::

::: solution exr:blw-line-class
La retta $L$ ha grado $1$ e molteplicità $1$ in $p_1, p_2, p_3$. Quindi la sua trasformata stretta ha classe $(1; 1, 1, 1, 0)$ con numero di autointersezione $1 - 3 = -2$. La retta $M$ contiene $p_1$ e $p_4$, ma non $p_2$ e $p_3$, perché $L$ e $M$ hanno in comune solo $p_1$. Quindi la sua trasformata stretta ha classe $(1; 1, 0, 0, 1)$ con numero $1 - 2 = -1$. Il prodotto è $1 - 1 = 0$. Per il @thm:blw-classes le trasformate strette sono disgiunte, benché $L$ e $M$ si incontrino in $p_1$.
:::

::: solution exr:blw-ordinary
Sia $p$ l'origine di un piano affine e scegli le coordinate in modo che $x = 0$ non sia una retta tangente. Allora tutti i punti della trasformata stretta sopra $p$ stanno nella prima carta. Sono gli zeri di $f_m(1, y_1)$. Questo polinomio ha grado $m$, perché il coefficiente di $y^m$ in $f_m$ non è $0$. I suoi zeri $c$ corrispondono alle rette tangenti $y = cx$, con le stesse molteplicità. Quindi ci sono $m$ punti distinti sopra $p$ esattamente quando ci sono $m$ rette tangenti distinte.

In questo caso ogni retta tangente ha molteplicità $r = 1$. Per la parte 3 della @prop:blw-strict il suo punto $q$ è liscio su $f_1$, e $E$ non è tangente a $f_1$ in $q$. Quindi $\delta(q) = 0$ per tutti questi punti, e l'@eq:blw-delta dà $\delta(p) = m(m - 1)/2$.
:::

::: solution exr:blw-near-34
1. La parte più bassa di $f = y^3 - x^4$ è $y^3$. Quindi la molteplicità è $3$ e l'unica direzione è $y_1 = 0$. Si ottiene $f_1 = y_1^3 - x$. Questa curva è liscia, quindi tutte le molteplicità successive sono $1$ oppure $0$. Quindi $\delta = 3$. Con $x = t^3$ e $y = t^4$ si trova l'anello $k[t^3, t^4]$. Gli esponenti mancanti sono $1, 2, 5$, cioè tre.

2. *La retta $y = 0$.* Le molteplicità nell'origine sono $3$ e $1$. Le trasformate strette $y_1^3 = x$ e $y_1 = 0$ si incontrano nell'origine $q_1$ della prima carta, dove le loro rette tangenti $x = 0$ e $y_1 = 0$ sono diverse. Quindi il numero è $3 \cdot 1 + 1 \cdot 1 = 4$.

*La retta $x = 0$.* Questa retta non è tangente a $f$. Quindi nessun punto di $E$ appartiene a tutte e due le trasformate strette, e il numero è $3 \cdot 1 = 3$.

*La cuspide $y^2 = x^3$.* Le molteplicità nell'origine sono $3$ e $2$. Le trasformate strette sono $y_1^3 = x$ e $y_1^2 = x$. Tutte e due sono lisce in $q_1$ con la retta tangente $x = 0$. Poni $x = x_1y_1$ e ottieni $y_1^2 = x_1$ e $y_1 = x_1$. Queste curve sono lisce nell'origine $q_2$ di questa carta, con rette tangenti diverse. Quindi il numero è $3 \cdot 2 + 1 \cdot 1 + 1 \cdot 1 = 8$. Possiamo controllarlo sulla cuspide con $x = t^2$, $y = t^3$. Lì $f = t^9 - t^8$ ha ordine $8$.
:::

::: solution exr:blw-not-affine
Supponi che $B$ sia affine. L'insieme chiuso $E$ sarebbe allora affine. Ma $E$ è isomorfo a $\mathbb{P}^1$, quindi è proiettivo e infinito. Questo contraddice il @cor:mrat-affine-projective.

Ora sia $h$ una funzione regolare su $B$. Sulla prima carta è un polinomio in $x$ e $y_1 = y/x$, e sulla seconda un polinomio in $y$ e $x_1 = x/y$. Confrontiamo le due espressioni nel campo $k(x, y)$. La prima è una combinazione di monomi $x^{a - b}y^b$ con $a, b \ge 0$. Quindi in ogni monomio di $h$ l'esponente di $y$ è almeno $0$. La seconda è una combinazione di monomi $x^cy^{e - c}$ con $c, e \ge 0$. Quindi anche l'esponente di $x$ è almeno $0$. Monomi distinti $x^iy^j$ con $i, j \in \mathbb{Z}$ sono linearmente indipendenti, quindi le due combinazioni coincidono termine per termine. Quindi $h$ è un polinomio $f(x, y)$. Questa è un'equazione in $k(x, y) = k(B)$, e quindi $h = f \circ \sigma$ su $B$.
:::

::: solution exr:blw-a6
1. Per la @prop:blw-double un punto di tipo $A_6$ ha $\delta = 3$. Una quartica ha $(d - 1)(d - 2)/2 = 3$. Quindi il @thm:blw-genus dice che $g = 3 - 3 - s$, dove $s \ge 0$ è la somma dei $\delta$ sugli altri punti singolari. Poiché $g \ge 0$, si ha $s = 0$ e $g = 0$. Ogni punto singolare ha $\delta \ge 1$, quindi non ce ne sono altri. Per la @prop:cdiv-low-genus il modello liscio è isomorfo a $\mathbb{P}^1$. Il campo delle funzioni della quartica è allora $k(t)$, e la quartica è razionale.

2. Nel piano $z = 1$ l'equazione è $(y - x^2)^2 = xy^3$, con la retta tangente doppia $y = 0$. Ponendo $y = xy_1$ ottieni $(y_1 - x)^2 = x^2y_1^3$. Questa ha come unico punto $y_1 = 0$ sopra l'origine, con la parte più bassa $(y_1 - x)^2$. Ponendo $y_1 = x(1 + w)$ ottieni $w^2 = x^3(1 + w)^3$, che ha un punto doppio con la parte più bassa $w^2$. Ponendo $w = xw_1$ ottieni $w_1^2 = x(1 + xw_1)^3$, che è liscia nell'origine. Quindi le molteplicità sono $2, 2, 2$ e poi $1$, e $\delta = 3$.

Per la seconda affermazione poni $x = c^2$, $y = c^4$ e $z = 1 + c^3$. Allora
$$ yz - x^2 = c^4(1 + c^3) - c^4 = c^7 , \qquad (yz - x^2)^2 = c^{14} = c^2 \cdot c^{12} = xy^3 . $$
Per $c \ne 0$ dividiamo $c^7$ per $xy = c^6$ e troviamo
$$ c = \frac{yz - x^2}{xy} . $$
Per $c = 0$ il punto è $[0 : 0 : 1]$, il punto di tipo $A_6$.
:::

::: solution exr:blw-conics
Una conica contiene $p_1$ esattamente quando la sua equazione non ha termine $x^2$, e analogamente per $p_2$ e $p_3$. Usiamo il fatto che $\kappa$ è la propria inversa sull'insieme $xyz \ne 0$.

*Coniche per tutti e tre i punti.* L'equazione è $ayz + bxz + cxy = 0$. Con $[x' : y' : z'] = [yz : xz : xy]$ diventa $ax' + by' + cz' = 0$. La conica è irriducibile esattamente quando $abc \ne 0$. Infatti se $a = 0$, allora $x$ divide l'equazione, e analogamente per $b$ e per $c$. Viceversa, supponi che l'equazione sia prodotto di due forme lineari con coefficienti $l_i$ e $m_i$. Allora $l_im_i = 0$ per $i = 1, 2, 3$. Quindi una delle due forme ha due coefficienti nulli, ed è un multiplo di una coordinata. Allora uno tra $a, b, c$ è $0$. Una conica irriducibile non è una coordinata, quindi ha infiniti punti con $xyz \ne 0$. Le loro immagini stanno sulla retta $ax' + by' + cz' = 0$, e la chiusura di questo insieme è la retta. La retta contiene $p_1$ esattamente quando $a = 0$, e analogamente per gli altri casi. Otteniamo così le rette con $abc \ne 0$, che non contengono nessuno dei tre punti, e ognuna di queste si ottiene.

*Coniche per $p_1$ e $p_2$ soltanto.* L'equazione è
$$ \alpha z^2 + ayz + bxz + cxy = 0 , \qquad \alpha \ne 0 . $$
Poni $x = y'z'$, $y = x'z'$ e $z = x'y'$ e dividi per $x'y'$:
$$ \alpha x'y' + ax'z' + by'z' + cz'^2 = 0 . $$
Se $c = 0$, allora $z$ divide la prima equazione, quindi $c \ne 0$ per una conica irriducibile. Le due equazioni sono prodotti di forme lineari sotto la stessa condizione $\alpha c = ab$. Per la prima, i prodotti sono $(cx + az)(cy + bz)$, a meno di un fattore. Per la seconda sono $(\alpha x' + bz')(\alpha y' + az')$. Per vedere che non ce ne sono altre, osserva che i termini $x^2$ e $y^2$ non compaiono. Se un fattore non contenesse né $x$ né $y$, sarebbe un multiplo di $z$ e allora $c$ o $\alpha$ sarebbe $0$. Quindi un fattore contiene $x$ ma non $y$, e l'altro contiene $y$ ma non $x$. Quindi le immagini di queste coniche sono coniche irriducibili per $p_1$ e $p_2$ ma non per $p_3$. Poiché $\kappa \circ \kappa = \mathrm{id}$, l'applicazione $\kappa$ permuta questa famiglia.
:::

::: solution exr:blw-quadric
*La prima proiezione.* Usiamo i piani $X = 1$, $Y = 1$ e $Z = 1$ di $\mathbb{P}^2$. Su $Z = 1$ la prima equazione è $Xb = a$. Quindi $[a : b] = [X : 1]$ è determinato dal punto. La seconda equazione è $Xd = Yc$, e questa è l'@eq:blw-plane con $X, Y$ al posto di $x, y$ e $[c : d]$ al posto di $[u : v]$. Quindi su questo piano $B_2$ è lo scoppiamento del punto $X = Y = 0$, cioè $p_3$. Su $Y = 1$ otteniamo $[c : d] = [X : 1]$ e $Xb = Za$, lo scoppiamento di $p_2$. Su $X = 1$ otteniamo $[a : b] = [1 : Z]$ e $[c : d] = [1 : Y]$, quindi lì la proiezione è un isomorfismo. Questo dimostra la prima affermazione. In particolare $B_2$ è irriducibile.

*L'altra proiezione.* Chiamiamola $\rho$. Per $([a : b], [c : d]) \ne o$ il punto $[X : Y : Z] = [ac : ad : bc]$ soddisfa tutte e due le equazioni e le sue coordinate non sono tutte $0$: da $ac = ad = 0$ segue $a = 0$, e allora $bc = 0$ dà $c = 0$. Dimostriamo che è l'unico punto. Se $a = c = 1$, allora $Z = Xb$ e $Y = Xd$. Se $a = 1$ e $c = 0$, allora $d \ne 0$, e quindi $X = 0$ e $Z = 0$. Se $a = 0$ e $c = 1$, allora $X = 0$ e $Y = 0$. Quindi sul complementare di $o$ l'insieme $B_2$ è il grafico del morfismo $[ac : ad : bc]$. Nell'embedding di Segre con le coordinate $[ac : ad : bc : bd]$ il punto $o$ è $[0 : 0 : 0 : 1]$, e questo morfismo è la proiezione $\pi_o$. Poiché $B_2$ è chiuso e irriducibile, è la chiusura di questo grafico. Per la @def:blw-variety è lo scoppiamento della quadrica in $o$.

*Le curve.* Sopra $o$ abbiamo $a = c = 0$, e le equazioni danno $X = 0$. Quindi la curva eccezionale è $\{ X = 0 \} \times \{ o \}$. Sopra un punto della retta $X = 0$ con $Y \ne 0$ e $Z \ne 0$ le equazioni danno $a = 0$ e $c = 0$. Quindi la trasformata stretta di questa retta è contenuta nella curva eccezionale. Tutte e due sono curve irriducibili, e sono uguali.

Un punto della retta $a = 0$ della quadrica diverso da $o$ va in $[0 : 0 : bc] = p_3$. I punti di $B_2$ sopra $p_3$ soddisfano $Za = 0$, quindi $a = 0$, e $[c : d]$ è libero. Quindi la curva sopra $p_3$ è la trasformata stretta della retta $a = 0$. Allo stesso modo la curva sopra $p_2$ è la trasformata stretta della retta $c = 0$.
:::

::: solution exr:blw-cone-resolved
Sia $C = V(F) \subseteq \mathbb{P}^2$. Lavoriamo nella carta con coordinate $x, y_1, z_1$, dove $y = xy_1$ e $z = xz_1$. Le altre due carte sono simili. Abbiamo
$$ F(x, xy_1, xz_1) = x^dF(1, y_1, z_1) . $$
Sia $C_1 \subseteq \mathbb{A}^2$ la curva $F(1, y_1, z_1) = 0$, la parte $x \ne 0$ di $C$. Il grafico della proiezione dal punto $0$ consiste in questa carta nei punti di $\mathbb{A}^1 \times C_1$ con $x \ne 0$. La sua chiusura è $\mathbb{A}^1 \times C_1$, perché $\mathbb{A}^1 \setminus \{ 0 \}$ è denso in $\mathbb{A}^1$. La curva $C_1$ è liscia, quindi $\mathbb{A}^1 \times C_1$ è liscia: è data dal polinomio $F(1, y_1, z_1)$, le cui derivate non hanno zeri comuni sulla superficie. Quindi $\widetilde{X}$ è liscia di dimensione $2$.

L'insieme $E$ è dato da $x = 0$ in questa carta, quindi è $\{ 0 \} \times C_1$. Le tre carte insieme danno $E = \{ 0 \} \times C$.

Se $d = 1$, allora $X$ è un piano ed è liscia. Supponi $d \ge 2$. Una forma liscia non ha fattori ripetuti, quindi $F$ genera $I(X)$. Tutte le derivate di $F$ si annullano in $0$, quindi $T_0X$ ha dimensione $3$ e $X$ ha dimensione $2$. Quindi $X$ è liscia in $0$ solo per $d = 1$.
:::

::: solution exr:blw-hyperelliptic
Sia $f = \alpha\prod_i(x - a_i)$ con gli $a_i$ distinti. Il polinomio $y^2 - f(x)$ è irriducibile, perché $f$ non è un quadrato. Un punto singolare della curva affine soddisferebbe $2y = 0$ e $f'(x) = 0$, e $x$ sarebbe una radice multipla. Quindi la curva affine è liscia. Per $z = 0$ l'equazione della curva proiettiva dà $x = 0$, quindi l'unico altro punto è $[0 : 1 : 0]$. Lì usiamo le coordinate $x, z$ con $y = 1$.

*Grado $5$.* L'equazione è $z^3 = \alpha\prod(x - a_iz)$. La molteplicità è $3$ e l'unica retta tangente è $z = 0$. Ponendo $z = xz_1$ si ottiene
$$ z_1^3 = \alpha x^2\prod(1 - a_iz_1) . $$
L'unico punto sopra il primo è l'origine. Ha molteplicità $2$ con la retta tangente $x = 0$. Ponendo $x = x_1z_1$ ottieni $z_1 = \alpha x_1^2\prod(1 - a_iz_1)$, e questa è liscia nell'origine. Quindi
$$ g = 6 - 3 - 1 = 2 . $$

*Grado $6$.* Ora $z^4 = \alpha\prod(x - a_iz)$, con molteplicità $4$ e la retta tangente $z = 0$. Con $z = xz_1$ ottieni $z_1^4 = \alpha x^2\prod(1 - a_iz_1)$, un punto di molteplicità $2$ con la retta tangente $x = 0$. Con $x = x_1z_1$ ottieni $z_1^2 = \alpha x_1^2\prod(1 - a_iz_1)$. Questo è un nodo, e il successivo scoppiamento dà due punti lisci. Quindi
$$ g = 10 - 6 - 1 - 1 = 2 . $$

Nell'@ex:cdiv-double-covering abbiamo trovato il genere $m$ per i gradi $2m + 1$ e $2m + 2$, qui con $m = 2$. Anche i punti sopra l'infinito coincidono: un punto per il grado $5$, due punti per il grado $6$.
:::

::: solution exr:blw-dual-cubic
*L'applicazione è iniettiva.* Sia $\gamma : C \to C^*$ l'applicazione $p \mapsto T_pC$, con le coordinate $[F_x(p) : F_y(p) : F_z(p)]$. È un morfismo, poiché $C$ è liscia, e la sua immagine è chiusa. Quindi l'immagine è $C^*$. Se la retta $L$ è la tangente in $p$ e in $q \ne p$, allora $i_p(F, L) + i_q(F, L) \ge 4 > 3$, e $L$ è una componente di $C$. Ma $C$ è irriducibile. Quindi $\gamma$ è iniettiva e $C^*$ è una curva irriducibile.

*La risoluzione.* Sia $\nu : C' \to C^*$ la risoluzione del @thm:blw-resolution. Per la @prop:cdiv-extend l'applicazione razionale $\nu^{-1} \circ \gamma$ è un morfismo $\gamma' : C \to C'$, e $\nu \circ \gamma' = \gamma$. Quindi $\gamma'$ è iniettiva. Per il @thm:cdiv-hurwitz è ramificata solo in un numero finito di punti. Una fibra priva di questi punti è formata da $\deg \gamma'$ punti (@thm:cdiv-degree). Quindi $\deg \gamma' = 1$, e $\gamma'$ è un isomorfismo (@cor:cdiv-fields). Quindi $\gamma$ è una risoluzione di $C^*$.

*Numeri di intersezione.* Sia $M$ una retta del piano duale. È formata dalle rette per un punto $[a : b : c]$ di $\mathbb{P}^2$. La sua equazione, composta con $\gamma$, è la forma $G = aF_x + bF_y + cF_z$ di grado $2$. Non è $0$: altrimenti $F$ dipenderebbe solo da due variabili, in coordinate opportune, e $C$ avrebbe un punto singolare. Quindi $F$ non divide $G$, e $M$ non è una componente di $C^*$. Sia $P = \gamma(p)$. Usiamo la parte 4 del @lem:blw-ring per tutti gli scoppiamenti sopra $P$. Alla fine otteniamo l'anello dell'unico punto $p$ sopra $P$. Quindi $i_P(C^*, M)$ è l'ordine in $p$ dell'equazione di $M$, composta con $\gamma$.

*Il grado.* Per la @prop:bzt-order e il teorema di Bézout
$$ \deg C^* = \sum_P i_P(C^*, M) = \sum_{p \in C}i_p(F, G) = 3 \cdot 2 = 6 . $$

*I punti singolari.* Sia $p$ l'origine delle coordinate affini $u, v$, con la retta tangente $v = 0$. La funzione $u$ è un uniformizzante, e $v = au^2 + bu^3 + \cdots$ su $C$. La retta tangente nel punto $(u, v)$ è $V - v = v'(U - u)$ con derivata $v' = dv/du$. I suoi coefficienti sono $[-v' : 1 : uv' - v]$, con
$$ v' = 2au + 3bu^2 + \cdots , \qquad uv' - v = au^2 + 2bu^3 + \cdots . $$
Il punto $P$ è $[0 : 1 : 0]$. Quindi le rette $M$ per $P$ danno le funzioni $\lambda v' + \mu(uv' - v)$ con $(\lambda, \mu) \ne 0$. Per la @prop:bzt-multiplicities, $m_P(C^*)$ è il più piccolo ordine di queste funzioni.

Se $p$ non è un flesso, allora $a \ne 0$. L'ordine minimo è $1$ e $P$ è un punto liscio di $C^*$. Se $p$ è un flesso, allora $a = 0$ e $b \ne 0$, poiché $i_p(F, T_pC) \le 3$. Allora $v'$ ha ordine $2$ e $uv' - v$ ha ordine $3$. Quindi $P$ è un punto doppio. Per tutte le rette $M$ con $\lambda \ne 0$ il numero è $2$. Quindi queste rette non sono tangenti, e la retta con $\lambda = 0$ è l'unica retta tangente. Ha numero $3$ e per l'@exr:pcrv-one-tangent $P$ è una cuspide.

Per il @cor:bzt-flexes i numeri $i_p(F, T_pC) - 2$ hanno somma $9$. Ogni flesso dà $1$, quindi ci sono nove flessi. Poiché $\gamma$ è iniettiva, $C^*$ ha nove cuspidi. La formula del genere dà $5 \cdot 4/2 - 9 = 1$, e questo è il genere di $C$.
:::

::: solution exr:blw-total
Siano $s, t$ parametri locali in $p$. Generano $\mathfrak{m}_p$, quindi
$$ f = \sum_{i = 0}^m a_is^{m - i}t^i , \qquad a_i \in \mathcal{O}_{S, p} . $$
Non tutti gli $a_i$ stanno in $\mathfrak{m}_p$, perché $f \notin \mathfrak{m}_p^{m + 1}$. In un punto $q = (p, [1 : c])$ di $E$ usiamo la @prop:blw-local. Lì $e = s$ è un'equazione di $E$ e $b = t/s$ è una funzione regolare, una coordinata su $E$. Otteniamo
$$ f \circ \sigma = s^mf' , \qquad f' = \sum_{i = 0}^m (a_i \circ \sigma)\,b^i . $$
Su $E$ si ha $f' = \sum_i a_i(p)b^i$, un polinomio in $b$ diverso da $0$. Quindi $f'$ non si annulla su tutto $E$. Per $q = (p, [0 : 1])$ scambia $s$ e $t$. Così $E$ compare nella trasformata totale con molteplicità esattamente $m$.

Per una curva piana di grado $d$ la trasformata totale ha quindi classe $(d; 0, \dots, 0)$, per l'@eq:blw-total-class. Il prodotto con la classe $(0; 0, \dots, -1, \dots, 0)$ di $E_i$ è $d \cdot 0 - 0 \cdot (-1) = 0$.
:::

::: solution exr:blw-noether-ordinary
Sia $C = V(F)$ irriducibile di grado $d$. Sia $N(C)$ la somma di $\delta(p)$ sui punti multipli di $C$ che non sono ordinari. Supponi che $p$ sia un punto così, con $m = m_p(F) \ge 2$. Allora $d \ge 2$ e $C$ non contiene nessuna retta. Troviamo una trasformazione con $N(D) < N(C)$ per la nuova curva $D$. Allora l'enunciato segue per induzione.

*Rette generali.* Sia $q$ un punto di $\mathbb{P}^2$ con $\mu = m_q(F) \ge 0$. Diciamo che tutte le rette per $q$, tranne un numero finito, incontrano $C$ fuori da $q$ in $d - \mu$ punti distinti, ognuno con numero di intersezione $1$, e non sono tangenti a $C$ in $q$. Prendi $q$ come origine, $f = F(x, y, 1)$, e le rette $y = cx$. Per l'@eq:blw-strict, $f(x, cx) = x^\mu f_1(x, c)$. Il polinomio $f_1(x, y_1)$ è irriducibile: per $\mu \ge 1$ questo è la @prop:blw-strict, e la dimostrazione è la stessa per $\mu = 0$. Ha grado $d - \mu$ in $x$. Questo non è $0$, perché altrimenti $f$ è una forma e $C$ è formata da rette. In caratteristica $0$ il polinomio irriducibile $f_1$ è separabile su $k(y_1)$, quindi il suo discriminante è un polinomio non nullo in $y_1$. Per tutti i valori di $c$ esclusi gli zeri di questo discriminante, e fuori dagli zeri di $f_\mu(1, c)$ e del coefficiente direttore $f_d(1, c)$, il polinomio $f_1(x, c)$ ha $d - \mu$ radici distinte, nessuna delle quali è $0$.

*Le coordinate.* Prendi $p = [0 : 0 : 1]$ e scegli due rette generali in questo senso per $p$, cioè le rette $x = 0$ e $y = 0$. Scegli un punto $p_1$ su $y = 0$ che non appartenga a $C$. Ora prendi una retta per $p_1$ generale nello stesso senso, che incontri la retta $x = 0$ in un punto $p_2 \ne p$ fuori da $C$. Solo un numero finito di rette per $p_1$ è escluso. Questa sia la retta $z = 0$. Così $C$ contiene $p = p_3$ ma non $p_1$ e $p_2$. Ogni retta coordinata incontra $C$ fuori da $p$ in punti distinti con numero di intersezione $1$: le rette $x = 0$ e $y = 0$ in $d - m$ punti, la retta $z = 0$ in $d$ punti.

*La nuova curva.* Usiamo $\sigma$ e $\tau$ della @prop:blw-cremona. Sia $\widetilde{C} \subseteq G$ la trasformata stretta di $C$ con $\sigma$ e sia $D = \tau(\widetilde{C})$. Questa è l'immagine di $C$ con $\kappa$. La curva $\widetilde{C}$ è anche la trasformata stretta di $D$ con $\tau$. Non incontra $E_1$ e $E_2$. L'applicazione $\tau$ è un isomorfismo fuori dalle curve $L_1, L_2, L_3$ e le contrae in tre punti $p_1', p_2', p_3'$. Quindi $D$ ha tre tipi di punti.

Primo, i punti diversi da $p_1', p_2', p_3'$ che non provengono da $E_3$. Vicino a questi $\kappa$ induce un isomorfismo tra $C$ e $D$. Così i punti ordinari restano ordinari e $\delta$ non cambia.

Secondo, i punti di $\widetilde{C}$ su $E_3$. Questi punti sopra $p$ non stanno su $L_1$ né su $L_2$, perché $x = 0$ e $y = 0$ non sono tangenti a $C$ in $p$. Non stanno su $L_3$, perché $L_3$ ed $E_3$ sono disgiunti. Quindi $\tau$ è un isomorfismo vicino a questi punti. Per l'@eq:blw-delta la somma dei loro $\delta$ è $\delta(p) - m(m - 1)/2$.

Terzo, i punti $p_i'$. La trasformata stretta $\widetilde{C}$ di $D$ incontra la curva eccezionale $L_1$ sopra $p_1'$ nei $d - m$ punti che $C$ ha sulla retta $x = 0$ escluso $p$. In ognuno di questi il numero di intersezione è $1$. La molteplicità di $D$ in $p_1'$ è la somma di questi numeri (@thm:blw-classes), quindi è $d - m$. Questo coincide con il numero dei punti sopra $p_1'$. Quindi per l'@exr:blw-ordinary il punto $p_1'$ è un punto ordinario oppure un punto liscio di $D$. Lo stesso vale per $p_2'$ e per $p_3'$ con $d$ punti.

In tutto $N(D) \le N(C) - m(m - 1)/2 < N(C)$.
:::

::: solution exr:blw-double-points
Sia una superficie di equazione $h = 0$. In ogni carta di uno scoppiamento sostituiamo in $h$ e dividiamo per la più alta potenza della coordinata di $E$, come nell'@eq:blw-strict. Il risultato è l'equazione della trasformata stretta. Infatti ogni componente del suo insieme degli zeri ha dimensione $2$. Quindi una componente sopra il centro sarebbe tutto il piano dove la coordinata di $E$ vale $0$. Allora questa coordinata dividerebbe il risultato, ma abbiamo diviso per la sua più alta potenza.

1. Sia $X_n$ la superficie $xy = z^{n + 1}$ per $n \ge 0$. La superficie $X_0$ è isomorfa a un piano. Per $n \ge 1$ l'unico punto singolare è $0$, perché le derivate $y$ e $x$ si annullano solo per $x = y = 0$, e allora $z = 0$. Sia $A$ la retta $x = z = 0$ e $B$ la retta $y = z = 0$ su $X_n$. Dimostriamo due enunciati per induzione su $n \ge 1$. Le curve eccezionali formano una catena $C_1, \dots, C_n$ di curve isomorfe a $\mathbb{P}^1$, e le curve che si incontrano hanno un punto comune. Le trasformate strette di $A$ e $B$ sono disgiunte, quella di $A$ incontra solo $C_1$ e quella di $B$ incontra solo $C_n$.

*Uno scoppiamento.* Nella carta di $x$ ottieni $y_1 = x^{n - 1}z_1^{n + 1}$. Questa superficie è un grafico, quindi è liscia. La carta di $y$ è analoga. Nella carta di $z$ si ottiene
$$ x_1y_1 = z^{n - 1} . $$
Per il @thm:blw-tangent-cone, $E$ è per $n = 1$ la conica $xy = z^2$ in $\mathbb{P}^2$, e per $n \ge 2$ l'unione delle due rette $E' = \{ x = 0 \}$ e $E'' = \{ y = 0 \}$ di $\mathbb{P}^2$. Le trasformate strette di $A$ e $B$ incontrano $E$ nei punti $[0 : 1 : 0]$ e $[1 : 0 : 0]$ e sono disgiunte.

*Il caso $n = 1$.* La superficie nella carta di $z$ è $x_1y_1 = 1$, che è liscia. La conica $E$ è isomorfa a $\mathbb{P}^1$ e contiene tutti e due i punti. Questa è l'affermazione con un punto.

*Il caso $n \ge 2$.* La superficie nella carta di $z$ è $X_{n - 2}$. Lì $E'$ è la retta $x_1 = z = 0$ e $E''$ è la retta $y_1 = z = 0$. Queste sono le rette $A$ e $B$ di $X_{n - 2}$. Per $n = 2$ la nuova superficie è liscia e le due curve $E'$ e $E''$ si incontrano in un punto. Per $n \ge 3$ l'unico punto singolare è l'origine di questa carta. Per induzione la sua risoluzione dà una catena $C_1, \dots, C_{n - 2}$. La trasformata stretta di $E'$ incontra solo $C_1$, quella di $E''$ incontra solo $C_{n - 2}$, e le due sono disgiunte. Quindi $E', C_1, \dots, C_{n - 2}, E''$ è una catena di $n$ curve. Lo scoppiamento di una retta in un suo punto è isomorfo alla retta (@chk:blw-point), così $E'$ e $E''$ restano isomorfe a $\mathbb{P}^1$. I punti $[0 : 1 : 0] \in E'$ e $[1 : 0 : 0] \in E''$ non appartengono alla carta di $z$. Quindi la trasformata stretta di $A$ incontra solo $E'$ e quella di $B$ incontra solo $E''$.

2. Sia $h = x^2 + yz(y + z)$. In un punto singolare vale $2x = 0$, quindi $x = 0$ e $yz(y + z) = 0$. Questa è l'equazione di tre rette distinte nel piano $x = 0$, e tutte le derivate si annullano solo nel loro punto comune $0$. La parte più bassa di $h$ è $x^2$. Quindi $E$ è la retta $x = 0$ di $\mathbb{P}^2$, e la carta di $x$ non contiene nessun suo punto. Nella carta $x = yx_1$, $z = yz_1$ si ottiene
$$ x_1^2 + yz_1(1 + z_1) = 0 , $$
e $E$ è la retta $x_1 = y = 0$. Su $E$ le derivate rispetto a $x_1$ e rispetto a $z_1$ sono $0$, mentre la derivata rispetto a $y$ è $z_1(1 + z_1)$. Quindi i punti singolari sono $z_1 = 0$ e $z_1 = -1$. Per simmetria la carta di $z$ ha i punti singolari $y_1 = 0$ e $y_1 = -1$, e quest'ultimo corrisponde di nuovo a $z_1 = -1$. Quindi ci sono tre punti singolari su $E$, uno per ognuna delle rette $y = 0$, $z = 0$ e $y + z = 0$.

A $z_1 = 0$ la parte più bassa è $q = x_1^2 + yz_1$. A $z_1 = -1$ poni $z_1 = -1 + w$ e ottieni la parte più bassa $x_1^2 - yw$. Il terzo punto è come il primo. In ogni caso $q$ è una conica liscia. Facciamo lo scoppiamento di un punto così. In una carta la nuova equazione è $q(1, v, w) + x_1(\cdots) = 0$, oppure la stessa con un'altra coordinata al posto di $x_1$. Sulla curva eccezionale, la conica $q = 0$, una derivata di $q(1, v, w)$ non è $0$. Quindi lì la nuova superficie è liscia, e la nuova curva eccezionale è isomorfa a $\mathbb{P}^1$. La trasformata stretta della retta $E$ incontra la conica in un punto, la direzione di $E$. Le tre coniche stanno sopra punti diversi, quindi sono disgiunte. Il diagramma ha quattro punti, e il punto di $E$ è unito agli altri tre.
:::

::: solution exr:blw-compute
Il polinomio $x^b + 1$ ha $b$ radici semplici. Quindi $y^a - (x^b + 1)$ è irriducibile per il criterio di Eisenstein in $k[x][y]$ e la curva affine è liscia. Se $\lvert a - b \rvert \le 1$, la curva proiettiva è liscia anche all'infinito. Se $b \ge a + 2$, l'unico punto singolare è $[0 : 1 : 0]$ con equazione $z^{b - a} = x^b + z^b$. Se $a \ge b + 2$, è $[1 : 0 : 0]$ con equazione $y^a = z^{a - b} + z^a$. Il programma trova i seguenti numeri. Per $a = 1$ oppure $b = 1$ il genere è $0$.

| $a$ | $b = 2$ | $b = 3$ | $b = 4$ | $b = 5$ | $b = 6$ | $b = 7$ |
| --- | --- | --- | --- | --- | --- | --- |
| $2$ | $0$ | $1$ | $1$ | $2$ | $2$ | $3$ |
| $3$ | $1$ | $1$ | $3$ | $4$ | $4$ | $6$ |
| $4$ | $1$ | $3$ | $3$ | $6$ | $7$ | $9$ |
| $5$ | $2$ | $4$ | $6$ | $6$ | $10$ | $12$ |
| $6$ | $2$ | $4$ | $7$ | $10$ | $10$ | $15$ |
| $7$ | $3$ | $6$ | $9$ | $12$ | $15$ | $15$ |

*La formula.* Sia $C$ il modello liscio e sia $e = \gcd(a, b)$, $a = ea'$, $b = eb'$. La funzione $x : C \to \mathbb{P}^1$ ha grado $a$. Sopra una radice di $x^b + 1$ si ha $a \operatorname{ord}_P y = e_P$. Quindi c'è un solo punto, con indice di ramificazione $a$. Sugli altri punti di $k$ ci sono $a$ valori distinti di $y$ e l'indice è $1$. Sia $P$ un punto sopra $\infty$. Allora $a \operatorname{ord}_P y = -be_P$, quindi $a'$ divide $e_P$ e ci sono al più $e$ punti sopra $\infty$. La funzione $w = y^{a'}/x^{b'}$ soddisfa $w^e = 1 + x^{-b}$, quindi $w(P)$ è una radice $e$-esima dell'unità. Gli automorfismi $y \mapsto \varepsilon y$ con $\varepsilon^a = 1$ moltiplicano $w$ per $\varepsilon^{a'}$ e questi sono tutte le radici $e$-esime dell'unità. Quindi si hanno tutti gli $e$ valori. Perciò ci sono esattamente $e$ punti sopra $\infty$, ognuno con indice $a'$. La formula di Riemann e Hurwitz dà
$$ 2g - 2 = -2a + b(a - 1) + (a - e) , \qquad g = \frac{(a - 1)(b - 1) + 1 - \gcd(a, b)}{2} . $$
Questo è in accordo con la tabella.
:::

::: solution exr:blw-lean
Il primo enunciato è un'identità in un anello commutativo. Nel secondo, le due equazioni differiscono per il fattore $x^2$ dopo aver eliminato il denominatore.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

example {R : Type*} [CommRing R] (x s : R) :
    (x * s) ^ 2 - x ^ 3 - x ^ 2 = x ^ 2 * (s ^ 2 - x - 1) := by
  ring

example {k : Type*} [Field k] {x y : k} (hx : x ≠ 0) :
    y ^ 2 = x ^ 3 + x ^ 2 ↔ (y / x) ^ 2 = x + 1 := by
  rw [div_pow, div_eq_iff (pow_ne_zero 2 hx)]
  constructor <;> intro h <;> linear_combination h
```
:::
