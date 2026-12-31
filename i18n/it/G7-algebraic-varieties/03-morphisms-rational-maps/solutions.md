---
title: Soluzioni
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/solutions.md
source_hash: "37593c96"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mrat-opening
1. Il punto è $(\tfrac{7}{25}, \tfrac{24}{25})$ e la terna è $(7, 24, 25)$.
2. $\varphi(1, 0) = [2 : 0] = [1 : 0]$ con la prima espressione, mentre la seconda dà $[0 : 0]$. $\varphi(0, 1) = [1 : 1]$ con tutte e due.
3. Per $t = \pm i$. Allora $1 + t^2 = 0$ e il secondo fattore è la costante $-(1 - t^2) = -2$.
:::

::: answer chk:mrat-regular
1. Per l'@eq:mrat-two-formulas, $f = y/(x + 1)$ dove tutte e due sono definite. Il denominatore è $2 \ne 0$ in $(1, 0)$ e $f(1, 0) = 0$.
2. L'insieme è $D(t(t - 1))$. Per il @thm:mrat-affine-regular le funzioni sono $g(t)/(t(t - 1))^m$ con $g \in k[t]$ e $m \ge 0$.
3. L'insieme $D(x)$ è un intorno aperto di $p$ in $X$. Su di esso $xy = 0$ dà $y = 0$.
:::

::: answer chk:mrat-morphisms
1. No, tutte e due le forme sono $0$ in $[0 : 1]$. Per $x \ne 0$ l'applicazione è $[x^2 : xy] = [x : y]$, la restrizione dell'identità di $\mathbb{P}^1$.
2. Le forme $y$ e $x$ hanno lo stesso grado e il loro unico zero comune è $[0 : 0 : 1]$. Usa la parte 1 della @prop:mrat-forms.
3. L'applicazione $t \mapsto (t, 1/t)$. La sua inversa è la proiezione $(x, y) \mapsto x$, un morfismo.
:::

::: answer chk:mrat-products
1. In $\mathbb{P}^5$. La matrice $3 \times 2$ ha tre minori $2 \times 2$, quindi ci sono tre equazioni.
2. Il punto è $\sigma([1 : 1], [1 : 1])$. Le rette sono $z = x$, $w = y$ e $y = x$, $w = z$.
3. Sì, poiché il polinomio $x_0y_0^2 - x_1y_1^2$ è biomogeneo di grado $(1, 2)$. Per $y_1 = 0$ ottieni $y_0 \ne 0$ e $x_0 = 0$, quindi l'unico punto è $([0 : 1], [1 : 0])$.
:::

::: answer chk:mrat-complete
1. Tutto $\mathbb{A}^1$, poiché $([y : 1], y)$ appartiene all'insieme per ogni $y$.
2. Per $ae - bc = 0$. La matrice $A_1$ ha righe $(a, b)$ e $(c, e)$, e il suo determinante è $ae - bc$. Il grado $d = 1$ è sufficiente qui.
3. La funzione che vale $0$ in $[1 : 0]$ e $1$ in $[0 : 1]$. Ognuno dei due punti è aperto nell'insieme, e la funzione è costante in un intorno di ogni punto. La varietà non è connessa.
:::

::: answer chk:mrat-veronese
1. $N = \binom{5}{2} - 1 = 9$, e le curve di grado $3$ diventano sezioni iperpiane.
2. L'iperpiano dove la coordinata di $x^2$ è $0$, perché $x^2 = 0$ e $x = 0$ hanno gli stessi punti.
3. Tre, poiché $s^3 = t^3$ ha tre soluzioni $[s : t]$.
:::

::: answer chk:mrat-rational
1. Il dominio di $x/y$ è $D(y)$. In $(a, 0)$ con $a \ne 0$ la funzione $y/x$ è regolare con valore $0$, quindi $x/y$ non è regolare. L'origine appartiene alla chiusura di questi punti. Il dominio di $[x : y]$ è $\mathbb{A}^2 \setminus \{ (0, 0) \}$. Su ogni retta per l'origine l'applicazione è costante, e rette diverse danno valori diversi, quindi nessun valore nell'origine è possibile.
2. L'applicazione $t \mapsto t + 1/t$.
3. L'immagine è la retta $y = 0$, che sta fuori dal dominio $D(y)$ di $x/y$. L'applicazione non è dominante.
:::

::: answer chk:mrat-rational-varieties
1. $[x : y : z : w] \mapsto [y : z : w]$ con l'inversa $[u : v : w] \mapsto [u^2 : uv : v^2 : vw]$. Sono inverse l'una dell'altra dove $z \ne 0$ e $v \ne 0$.
2. $\kappa([1 : 2 : 3]) = [6 : 3 : 2]$ e $\kappa([0 : 1 : 1]) = [1 : 0 : 0]$.
3. L'equazione @eq:mrat-descent diventa $r^2q^3 = s^2p^2(p + q)$. Da questo segue che $q$ e $p + q$ sono quadrati, ma niente su $p$ e $p - q$. Il lemma richiede quattro quadrati.
:::

## Esercizi

::: solution exr:mrat-conic
Le tre forme $s^2, st, t^2$ non hanno uno zero comune, quindi l'applicazione $\psi$ è un morfismo, e $s^2 \cdot t^2 = (st)^2$. L'inversa è
$$ \varphi([x : y : z]) = [x : y] = [y : z] . $$
Sulla conica si ha $xz = y^2$, quindi le due espressioni coincidono dove tutte e due hanno senso. Se fosse $x = y = 0$ e $y = z = 0$, non resterebbe nessun punto. Quindi $\varphi$ è un morfismo. Vale $\varphi(\psi([s : t])) = [s^2 : st] = [st : t^2] = [s : t]$. Se $x \ne 0$, allora $\psi([x : y]) = [x^2 : xy : y^2] = [x^2 : xy : xz] = [x : y : z]$, e in modo analogo per $z \ne 0$. Se $x = z = 0$, allora $y = 0$, quindi questi sono tutti i casi.

La prima espressione non è definita in $[0 : 0 : 1]$ e la seconda in $[1 : 0 : 0]$. Quindi nessuna delle due definisce l'inversa su tutta la conica.
:::

::: solution exr:mrat-cusp-domain
Per $x \ne 0$ la funzione è regolare. L'unico altro punto di $Y$ è $(0, 0)$. Per l'@ex:avar-cusp l'anello $k[Y]$ è l'anello $k[t^2, t^3]$ dei polinomi in $t$ privi di un termine di grado $1$, con $x = t^2$, $y = t^3$ e $y/x = t$. Supponi che $y/x$ sia regolare in $(0, 0)$. Allora $t = g/h$ con $g, h \in k[t^2, t^3]$ e $h(0) \ne 0$ (@prop:mrat-local-ring). In $g = th$ il coefficiente di $t$ è $h(0) \ne 0$, una contraddizione. Quindi il dominio è $Y \setminus \{ (0, 0) \}$.

La funzione $(y/x)^2 = x^3/x^2 = x$ è definita su tutto $Y$.
:::

::: solution exr:mrat-segre-image
Con $a = [a_0 : a_1]$ e $b = [b_0 : b_1]$ le coordinate sono $x = a_0b_0$, $y = a_0b_1$, $z = a_1b_0$ e $w = a_1b_1$. Per $a = [1 : 2]$ ottieni $z = 2x$ e $w = 2y$, una retta. Per $b = [1 : 2]$ ottieni $y = 2x$ e $w = 2z$, una retta. Per $a = b$ ottieni $y = z$, e i punti $[a_0^2 : a_0a_1 : a_0a_1 : a_1^2]$. Questa è la conica $xw = y^2$ nel piano $y = z$, per l'@exr:mrat-conic. Non è una retta, poiché contiene $[1 : 0 : 0 : 0]$, $[0 : 0 : 0 : 1]$ e $[1 : 1 : 1 : 1]$.
:::

::: solution exr:mrat-node-inverse
L'inversa è la funzione razionale $f = y/x$. Per $t \ne \pm 1$ si ha $f(\varphi(t)) = (t^3 - t)/(t^2 - 1) = t$. Per un punto di $C$ con $x \ne 0$ e $t = y/x$ l'equazione dà $t^2 = x + 1$. Quindi $\varphi(t) = (x, tx) = (x, y)$.

Supponi che $f$ sia regolare in un intorno $U$ di $(0, 0)$. Allora $f \circ \varphi$ è regolare sull'insieme aperto $\varphi^{-1}(U)$, che contiene $1$ e $-1$. È uguale a $t$ tranne forse in $\pm 1$, quindi è uguale a $t$ ovunque (@lem:mrat-continuous). Quindi $f(0, 0) = f(\varphi(1)) = 1$ e $f(0, 0) = f(\varphi(-1)) = -1$. Questo è impossibile, perché $1 \ne -1$ in $k$.
:::

::: solution exr:mrat-line-minus-point
L'insieme è $D(t)$, quindi è affine per la @prop:mrat-affine-basis, con anello $k[t, t^{-1}]$. L'unità $t$ di questo anello non è costante. Le unità di $k[t]$ sono le costanti non nulle. Quindi gli anelli non sono isomorfi come $k$-algebre e le varietà non sono isomorfe.

Gli isomorfismi corrispondono agli automorfismi $\alpha$ della $k$-algebra $k[t, t^{-1}]$. Un $\alpha$ così manda $t$ in un elemento invertibile. Sia $fg = 1$ e scrivi $f = t^if_0$ e $g = t^jg_0$ con polinomi $f_0, g_0$ non nulli in $0$. Allora $f_0g_0 = t^{-i - j}$. Il primo membro è un polinomio non nullo in $0$, quindi è $1$ e $f_0$ è costante. Quindi $\alpha(t) = ct^i$ con $c \ne 0$. L'immagine di $\alpha$ è $k[t^i, t^{-i}]$. Contiene $t$ solo per $i = \pm 1$. Perciò gli isomorfismi sono $t \mapsto ct$ e $t \mapsto c/t$ con $c \ne 0$.
:::

::: solution exr:mrat-line-to-affine
1. Sia $f$ regolare su $\mathbb{P}^1$ e sia $t = x_1/x_0$. Dove $x_0 \ne 0$ è un polinomio $g(t)$, e dove $x_1 \ne 0$ un polinomio $h(1/t)$, per il @thm:mrat-affine-regular. Per ogni $t \ne 0$ si ha $g(t) = h(1/t)$. Moltiplica per $t^m$ con $m = \deg h$. Allora $t^mg(t) = t^mh(1/t)$, dove il secondo membro è un polinomio di grado al più $m$. Quindi $\deg g = 0$ oppure $g = 0$, e $f$ è costante su un insieme denso e quindi su $\mathbb{P}^1$.
2. Possiamo supporre che il codominio sia un sottoinsieme chiuso di $\mathbb{A}^m$. Le coordinate del morfismo sono funzioni regolari su $\mathbb{P}^1$ per la @prop:mrat-to-affine, quindi sono costanti.
3. Siano $p \ne q$ punti di $\mathbb{P}^n$. La retta per essi è l'immagine di un morfismo $\mathbb{P}^1 \to \mathbb{P}^n$, $[s : t] \mapsto [sa + tb]$ con $p = [a]$ e $q = [b]$. Per la parte 2 il morfismo dato è costante su questa retta, quindi assume lo stesso valore in $p$ e $q$.
:::

::: solution exr:mrat-graph
1. Sia $Y \subseteq \mathbb{P}^m$. I punti $([a], [b])$ di $\mathbb{P}^m \times \mathbb{P}^m$ con $a_ib_j = a_jb_i$ per ogni $i, j$ sono i punti per cui $a$ e $b$ sono linearmente dipendenti, cioè $[a] = [b]$. Queste equazioni sono biomogenee. Quindi la diagonale di $\mathbb{P}^m$ è chiusa, e $\Delta_Y$ è la sua intersezione con $Y \times Y$.
2. L'applicazione $X \times Y \to Y \times Y$, $(p, q) \mapsto (\varphi(p), q)$, è un morfismo per la parte 3 della @prop:mrat-product, poiché le sue componenti sono morfismi. Quindi è continua, e $\Gamma_\varphi$ è la controimmagine di $\Delta_Y$. L'applicazione $X \to \Gamma_\varphi$, $p \mapsto (p, \varphi(p))$, è un morfismo per la stessa proposizione, e la proiezione su $X$ è la sua inversa.
3. L'applicazione $X \to Y \times Y$, $p \mapsto (\varphi(p), \psi(p))$, è un morfismo, e la controimmagine di $\Delta_Y$ è l'insieme dove $\varphi = \psi$. Quindi questo insieme è chiuso. Se contiene un insieme denso, è $X$.
:::

::: solution exr:mrat-cremona-line
*Tutti e tre $a, b, c$ sono non nulli.* Allora $L$ non contiene alcun vertice e sta nel dominio. Per $xyz \ne 0$ il punto $\kappa([x : y : z]) = [u : v : w]$ soddisfa $x : y : z = vw : uw : uv$. Quindi $\kappa$ induce una biiezione tra i punti di $L$ con $xyz \ne 0$ e i punti con $uvw \ne 0$ della conica $\Gamma$ di equazione $avw + buw + cuv = 0$. Gli altri punti di $L$ sono $[0 : c : -b]$, $[c : 0 : -a]$ e $[b : -a : 0]$. Vanno ai tre vertici. La conica $\Gamma$ incontra i lati del triangolo solo nei vertici: per $u = 0$ ottieni $vw = 0$. Quindi $\kappa(L) = \Gamma$, che è chiuso. Non è una retta, perché i tre vertici non sono allineati.

*Uno di essi è zero*, diciamo $a = 0$. Allora $L$ passa per il vertice $[1 : 0 : 0]$ e i suoi punti sono $[u : cr : -br]$. Per $r \ne 0$ l'immagine è $[-bcr^2 : -bur : cur] = [-bcr : -bu : cu]$. Questi sono i punti della retta $cy + bz = 0$ esclusi $[0 : -b : c]$. La chiusura è questa retta, che passa per lo stesso vertice.

*Due di essi sono nulli*, diciamo $b = c = 0$. Allora $L$ è il lato $x = 0$ e i suoi punti nel dominio hanno $yz \ne 0$. Vanno tutti in $[1 : 0 : 0]$. L'immagine è un singolo punto, ed è chiuso.

Quindi la chiusura dell'immagine è una retta esattamente per le rette che passano per esattamente un vertice.
:::

::: solution exr:mrat-complement
1. Indica le coordinate di $\mathbb{P}^5$ con i rispettivi monomi. L'iperpiano $H_F$ è $z_{xy} - z_{zz} = 0$. Al di fuori di esso dividiamo per $z_{xy} - z_{zz}$ e prendiamo le coordinate $a, b, c, u, v$ di $\mathbb{A}^5$ che sono su $X$ le funzioni
$$ a = \frac{x^2}{F} , \quad b = \frac{y^2}{F} , \quad c = \frac{z^2}{F} , \quad u = \frac{xz}{F} , \quad v = \frac{yz}{F} . $$
Il sesto quoziente è $xy/F = c + 1$, poiché $xy = F + z^2$. Le equazioni @eq:mrat-veronese-equations dicono che la matrice simmetrica con righe $(a, c + 1, u)$, $(c + 1, b, v)$ e $(u, v, c)$ ha tutti i minori $2 \times 2$ uguali a $0$:
$$ ab = (c + 1)^2 , \quad ac = u^2 , \quad bc = v^2 , \quad av = (c + 1)u , \quad bu = (c + 1)v , \quad uv = c(c + 1) . $$
Queste sei equazioni definiscono il sottoinsieme chiuso di $\mathbb{A}^5$ e, per la @prop:mrat-veronese, è isomorfo a $X$. Per esempio $[1 : 1 : 0]$ va in $(1, 1, 0, 0, 0)$.
2. Un quoziente $G/F^m$ di questa forma è regolare su $X$, poiché $F$ non vi si annulla. Viceversa, sia $\ell = \sum c_\alpha z_\alpha$ la forma lineare di $H_F$. Le funzioni coordinate di $\mathbb{P}^N \setminus H_F \cong \mathbb{A}^N$ sono combinazioni lineari delle funzioni $z_\alpha/\ell$. Per il @thm:mrat-affine-regular ogni funzione regolare su $\nu_d(X)$ è un polinomio in queste funzioni. Il pullback di $z_\alpha/\ell$ è $x^\alpha/F$. Quindi ogni funzione regolare su $X$ è un polinomio nelle funzioni $x^\alpha/F$ con $|\alpha| = d$. Con un denominatore comune $F^m$ è $G/F^m$, dove $G$ è una forma di grado $md$.
3. La funzione $x_0/x_1 = x_0^2/F$ è regolare su $X$, così come la sua inversa $x_1/x_0 = x_1^2/F$. Non è costante, poiché assume il valore $1/\lambda$ in $[1 : \lambda : 0 : \dots : 0]$ per $\lambda \ne 0$. Quindi $\mathcal{O}_X(X)$ ha un'unità non costante. Tutte le unità di $k[x_1, \dots, x_n]$ sono costanti. Quindi gli anelli delle funzioni regolari non sono isomorfi come $k$-algebre, e $X$ non è isomorfo a $\mathbb{A}^n$.
:::

::: solution exr:mrat-quadric-plane
1. Supponi che $V(F, G) = \emptyset$. Per il @thm:pvar-nullstellensatz l'ideale $(F, G)$ contiene $S_d$ per ogni $d$ sufficientemente grande, dove $S = k[x, y, z]$. Sia $D(e) = \dim S_e = \binom{e + 2}{2}$ per $e \ge 0$, e prendi $d \ge m + n$. La parte di grado $d$ dell'ideale è l'immagine di
$$ S_{d - m} \times S_{d - n} \to S_d , \qquad (A, B) \mapsto AF + BG . $$
Il nucleo contiene le coppie $(GC, -FC)$ con $C \in S_{d - m - n}$. Formano uno spazio di dimensione $D(d - m - n)$, poiché $S$ è un dominio. Quindi la dimensione dell'immagine è al più
$$ D(d - m) + D(d - n) - D(d - m - n) = D(d) - mn . $$
Per vedere l'ultima uguaglianza, sostituisci $D(e) = \tfrac12(e + 1)(e + 2)$. In $D(d) - D(d - m) - D(d - n) + D(d - m - n)$ i termini costante e lineare si cancellano, e resta $\tfrac12\bigl( d^2 - (d - m)^2 - (d - n)^2 + (d - m - n)^2 \bigr) = mn$. Poiché $mn > 0$, l'immagine non è $S_d$, una contraddizione.
2. L'insieme aperto $U_0 \times U_0$ di $\mathbb{P}^1 \times \mathbb{P}^1$ è isomorfo a $\mathbb{A}^2$, per la @prop:mrat-product, e quindi è un insieme aperto di $\mathbb{P}^2$. Inoltre $\mathbb{P}^1 \times \mathbb{P}^1$ è irriducibile: i quattro insiemi $U_i \times U_j$ sono irriducibili, e ognuno di essi incontra $U_0 \times U_0$. Quindi $U_0 \times U_0$ è denso, ed è irriducibile. Ora usa il @cor:mrat-birational.
3. Sia $\varphi : \mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^2$ un isomorfismo. Gli insiemi $A = \{ [1 : 0] \} \times \mathbb{P}^1$ e $B = \{ [0 : 1] \} \times \mathbb{P}^1$ sono chiusi, infiniti e disgiunti. Quindi $\varphi(A)$ e $\varphi(B)$ sono chiusi, infiniti e disgiunti, e nessuno di essi è $\mathbb{P}^2$. Affermiamo che un insieme chiuso infinito $Z \ne \mathbb{P}^2$ contiene una curva $V(F)$ con una forma $F$ di grado positivo. Uno dei pezzi, diciamo $U_0 \cong \mathbb{A}^2$, contiene infiniti punti di $Z$. Non è contenuto in $Z$, perché è denso. Per la @prop:avar-plane-closed un sottoinsieme chiuso proprio di $\mathbb{A}^2$ è l'unione di un insieme finito e di un insieme $V(f)$, e qui $f$ non è costante. Quindi $Z$ contiene la chiusura di $V(f)$ in $\mathbb{P}^2$. Per il @cor:pvar-hypersurface-closure questa è $V(F)$, dove $F$ è l'omogeneizzazione di $f$. Perciò $\varphi(A)$ e $\varphi(B)$ contengono le curve $V(F)$ e $V(G)$. Per la parte 1 queste hanno un punto in comune, una contraddizione.
:::

::: solution exr:mrat-to-affine
Siano $y_1, \dots, y_m$ le funzioni coordinate su $Y$, in modo che $\varphi_i = y_i \circ \varphi$.

1. Le $y_i$ sono regolari su $Y$. Quindi se $\varphi$ è un morfismo, allora le $\varphi_i$ sono regolari. Viceversa supponi che tutte le $\varphi_i$ siano regolari. Per un polinomio $g$ in $m$ variabili la funzione $g \circ \varphi = g(\varphi_1, \dots, \varphi_m)$ è una somma di prodotti di funzioni regolari, quindi è regolare. La controimmagine di $V(g) \cap Y$ è il suo insieme degli zeri, che è chiuso per il @lem:mrat-continuous. Ogni sottoinsieme chiuso di $Y$ è un'intersezione di insiemi di questo tipo, quindi $\varphi$ è continua. Ora sia $V \subseteq Y$ aperto, $f \in \mathcal{O}_Y(V)$ e $p \in \varphi^{-1}(V)$. In un intorno $V'$ di $\varphi(p)$ si ha $f = g/h$ con polinomi $g, h$, e $h$ non ha zeri in $V'$. Nell'insieme aperto $\varphi^{-1}(V')$ allora $f \circ \varphi = (g \circ \varphi)/(h \circ \varphi)$ è un quoziente di funzioni regolari, e il denominatore non ha zeri. Quindi $f \circ \varphi$ è regolare vicino a $p$.
2. Il pullback $\varphi^* : k[Y] \to \mathcal{O}_X(X)$ determina le coordinate $\varphi_i = \varphi^*y_i$, quindi determina $\varphi$. Sia $\alpha : k[Y] \to \mathcal{O}_X(X)$ un omomorfismo di $k$-algebre. Poni $\varphi_i = \alpha(y_i)$ e sia $\varphi : X \to \mathbb{A}^m$ l'applicazione con queste coordinate. Per $G \in I(Y)$ si ha $G(\varphi_1, \dots, \varphi_m) = \alpha(G(y_1, \dots, y_m)) = 0$. Quindi $\varphi(X) \subseteq V(I(Y)) = Y$. Per la parte 1, $\varphi$ è un morfismo verso $Y$. Gli omomorfismi $\varphi^*$ e $\alpha$ coincidono sui generatori $y_i$ di $k[Y]$, quindi sono uguali.
:::

::: solution exr:mrat-curve-extend
1. Per la @prop:mrat-forms l'applicazione $\varphi$ è data su un insieme aperto non vuoto $U \subseteq \mathbb{P}^1$ mediante forme binarie $F_0, \dots, F_m$ dello stesso grado. Non sono tutte nulle. Dividile per il loro massimo comune divisore. L'applicazione su $U$, o su un insieme aperto non vuoto più piccolo, non cambia. Uno zero comune $[a : b]$ delle nuove forme darebbe il fattore comune $bs - at$. Quindi non hanno uno zero comune e definiscono un morfismo $\psi : \mathbb{P}^1 \to \mathbb{P}^m$. La controimmagine $\psi^{-1}(X)$ è chiusa e contiene un insieme aperto non vuoto, quindi è $\mathbb{P}^1$. Così $\psi$ è un morfismo in $X$ che rappresenta $\varphi$.
2. La trasformazione di Cremona quadratica $\mathbb{P}^2 \dashrightarrow \mathbb{P}^2$ non è definita in tre punti (@prop:mrat-cremona). La funzione razionale $x_1/x_0 : \mathbb{P}^1 \dashrightarrow \mathbb{A}^1$ non è costante. Per il @cor:mrat-constant non è regolare su $\mathbb{P}^1$.
:::

::: solution exr:mrat-pgl2
Sia $\varphi$ un isomorfismo di $\mathbb{P}^1$ e sia $\infty = [1 : 0]$. Per la @prop:pvar-frames esiste un'applicazione proiettiva $\alpha$ tale che $\alpha(\varphi(\infty)) = \infty$. Allora $\alpha \circ \varphi$ è un isomorfismo che manda $\infty$ in $\infty$. Quindi si restringe a un isomorfismo di $\mathbb{P}^1 \setminus \{ \infty \} = \mathbb{A}^1$ con coordinata $s/t$. La restrizione è un polinomio $g$, e la sua inversa è un polinomio $h$, con $h(g(x)) = x$. Quindi $\deg g \cdot \deg h = 1$ e $g(x) = \lambda x + \mu$ con $\lambda \ne 0$. Perciò $\alpha \circ \varphi$ coincide con l'applicazione proiettiva $\beta : [s : t] \mapsto [\lambda s + \mu t : t]$ su $\mathbb{A}^1$, e coincide anche in $\infty$. Così $\varphi = \alpha^{-1} \circ \beta$ è un'applicazione proiettiva, data da una matrice invertibile.
:::

::: solution exr:mrat-resultant
1. L'insieme $Z = \{ (p, F, G) : F(p) = G(p) = 0 \}$ in $\mathbb{P}^1 \times \mathbb{A}^{m + n + 2}$ è chiuso per la parte 4 della @prop:mrat-product: le sue due equazioni sono omogenee in $s, t$, con coefficienti che sono polinomi nelle coordinate $a_i, b_j$. L'insieme $R$ è l'immagine di $Z$ in $\mathbb{A}^{m + n + 2}$. È chiuso per il @thm:mrat-complete.
2. Lo spazio di partenza ha dimensione $n + m$, e così anche $S_{m + n - 1}$. Sia $(F, G) \in R$ con uno zero comune $p$. Allora tutti gli $AF + BG$ si annullano in $p$. Un monomio di grado $m + n - 1$ non è nullo in $p$. Quindi l'applicazione non è suriettiva e il suo determinante è $0$. Ora sia $(F, G) \notin R$. Allora $F \ne 0$ e $G \ne 0$, poiché ogni forma binaria di grado positivo ha uno zero. Supponi che $AF + BG = 0$. La forma $F$ è un prodotto di forme lineari, e nessuna di esse divide $G$, perché non esiste uno zero comune. Quindi $F$ divide $B$. Poiché $\deg B = m - 1 < m$, ottieni $B = 0$, e allora $A = 0$. L'applicazione è iniettiva e il suo determinante non è $0$.
3. Poni $f(x) = F(x, 1) = a_0x^m + \dots + a_m$ e $g(x) = G(x, 1) = b_0x^n + \dots + b_n$. Le righe della matrice di Sylvester sono i coefficienti dei prodotti $x^if$ per $i < n$ e $x^jg$ per $j < m$. Quindi se $a_0b_0 \ne 0$, allora $\operatorname{Res}(F, G)$ è il determinante di Sylvester e per A5 è il risultante di $f$ e $g$. I segni dipendono dall'ordine delle basi. In questo caso $[1 : 0]$ non è uno zero di $F$. Se solo uno tra $a_0, b_0$ è $0$, allora $[1 : 0]$ non è uno zero comune. Per $f$ e $g$ non nulli, $\operatorname{Res}(F, G)$ è a meno di segno il risultante di $f$ e $g$ moltiplicato per una potenza dell'altro tra $a_0, b_0$. Quindi non si perde nulla. Se $a_0 = b_0 = 0$, allora $[1 : 0]$ è uno zero comune di $F$ e $G$, ma $f$ e $g$ hanno gradi minori di $m$ e $n$ e potrebbero non avere uno zero comune. Per esempio $F = st$ e $G = (s + t)t$ hanno lo zero comune $[1 : 0]$, mentre $f = x$ e $g = x + 1$ hanno risultante $1$. Il risultante di $f$ e $g$ non vede il punto all'infinito.
:::

::: solution exr:mrat-pgln
1. *Esistenza.* Per la @prop:mrat-forms, $\varphi$ è data da forme di uno stesso grado su un insieme aperto non vuoto. Dividile per il loro massimo comune divisore, una forma. Questo non cambia niente dove il divisore non è $0$.

*Una divisione.* Siano $F_0, \dots, F_m$ queste forme senza un fattore comune, e siano $G_0, \dots, G_m$ delle forme qualsiasi dello stesso grado che danno $\varphi$ su un insieme aperto non vuoto. Mostriamo che esiste una forma $H$ tale che $G_i = HF_i$ per ogni $i$. Su un insieme aperto non vuoto i vettori $F(p)$ e $G(p)$ sono proporzionali, quindi $F_iG_j = F_jG_i$ lì, e poi come forme. Supponi $F_j \ne 0$, e sia $\pi$ un fattore primo di $F_j$ di molteplicità $e$. Esiste un $i$ tale che $\pi$ non divide $F_i$. Da $F_iG_j = F_jG_i$ vediamo che $\pi^e$ divide $G_j$. Quindi $F_j$ divide $G_j$, e $G_j = H_jF_j$. Se $F_j = 0$, allora $F_iG_j = 0$ per ogni $i$, quindi $G_j = 0$. Se $F_i$ e $F_j$ sono tutti e due non nulli, allora $F_iH_jF_j = F_jH_iF_i$, quindi $H_i = H_j$. Questa è $H$.

*Unicità.* Se nemmeno i $G_i$ hanno un fattore comune, allora $H$ è una costante.

*Dominio.* Dove i $F_i$ non sono tutti nulli, definiscono $\varphi$. Viceversa sia $p \in \operatorname{dom} \varphi$. Per la @prop:mrat-forms, $\varphi$ è dato in un intorno di $p$ da forme $G_i$ non tutte nulle in $p$. Poiché $G_i = HF_i$, i $F_i$ non sono tutti nulli in $p$.

2. Per $n = 0$ non c'è nulla da dimostrare. Sia $n \ge 1$. Sia $\varphi$ un isomorfismo di $\mathbb{P}^n$ e siano $F = (F_0, \dots, F_n)$ e $G = (G_0, \dots, G_n)$ le forme della parte 1 per $\varphi$ e $\varphi^{-1}$, di gradi $d$ ed $e$. Tutte e due le applicazioni sono definite ovunque, quindi per la parte 1 le $F_i$ non hanno uno zero comune, e nemmeno le $G_i$. Le forme $G_i(F_0, \dots, F_n)$ di grado $de$ danno l'identità, che è data anche da $x_0, \dots, x_n$. Per la divisione della parte 1
$$ G_i(F_0, \dots, F_n) = H\,x_i , \qquad i = 0, \dots, n , $$
con una forma $H$ di grado $de - 1$. Se $H$ non è costante, ha uno zero $p$ in $\mathbb{P}^n$. Allora $F(p)$ è un vettore non nullo e uno zero comune di tutte le $G_i$, ed è impossibile. Quindi $H$ è una costante, $de = 1$ e $d = 1$. Le $F_i$ sono forme lineari. Non hanno uno zero comune, quindi la loro matrice è invertibile. Per l'unicità della parte 1, due matrici danno la stessa applicazione esattamente quando una è un multiplo dell'altra. Questo è il gruppo $\mathrm{PGL}_{n + 1}(k)$.
:::

::: solution exr:mrat-cubic-threefold
Usiamo due fatti. Per l'@exr:mrat-quadric-plane, due forme di grado positivo su un piano hanno uno zero comune. Questo vale anche se una di esse, o tutte e due, è la forma nulla. Inoltre, se una forma è una somma $G_1H_1 + G_2H_2$, essa e tutte le sue derivate parziali si annullano in ogni zero comune di $G_1, H_1, G_2, H_2$, per la regola del prodotto.

*Passo 1.* Supponi $F = GH$ con $\deg G, \deg H > 0$. Le restrizioni di $G$ e $H$ a un piano in $\mathbb{P}^4$ hanno uno zero comune. Per il secondo fatto con $G_2 = H_2 = 0$, è uno zero comune di $F$ e delle sue derivate. Questo contraddice la liscezza. Quindi $F$ è irriducibile e $X$ è irriducibile. Supponi che $X$ contenga un piano, dato da due forme lineari $\ell = m = 0$. Allora $F = \ell A + mB$ con forme $A, B$ di grado $2$. Hanno uno zero comune sul piano, e lì $\ell = m = A = B = 0$. Anche questo è una contraddizione.

*Passo 2.* Poiché $F$ si annulla su $L$, ogni suo monomio contiene qualche $y_j$. Ordinando per potenze di $s$ e $t$ ottieni @eq:mrat-threefold. In $p = [s : t : 0]$ la forma $F$ e le derivate rispetto a $s$ e $t$ valgono $0$. La derivata rispetto a $y_j$ è il coefficiente di $y_j$ in $\ell_p$, perché tutti gli altri termini contengono due fattori $y_i$. Poiché $X$ è liscia, uno di questi coefficienti non è $0$.

*Passo 3.* Scrivi $p = (s, t, 0)$ e $q = (u, v, y)$ come vettori. In $F(\lambda p + \mu q)$ ordina per potenze di $\lambda$ e $\mu$:
$$ F(\lambda p + \mu q) = \lambda^2\mu\,\ell_p(y) + \lambda\mu^2 D + \mu^3 F(q) , $$
$$ D = 2su\,a(y) + (sv + tu)\,b(y) + 2tv\,c(y) + s\,d(y) + t\,e(y) . $$
Se $\ell_p(y) = 0$, questa è $\mu^2(\lambda D + \mu F(q))$. Quindi $p$, dove $\mu = 0$, conta due volte, e il terzo punto è $Dq - F(q)p$. È definito se $D$ e $F(q)$ non sono tutti e due $0$, cioè se la retta non sta in $X$.

Per $p = [1 : t]$ scrivi $\ell_p(y) = \alpha_1(t)y_1 + \alpha_2(t)y_2 + \alpha_3(t)y_3$ con polinomi $\alpha_j \in k[t]$. Non sono tutti nulli e possiamo supporre $\alpha_3 \ne 0$. Per $(t, v, \eta_1, \eta_2) \in \mathbb{A}^4$ poni
$$ p = (1, t, 0) , \qquad q = (0, v, y) , \qquad y = (\alpha_3(t)\eta_1, \ \alpha_3(t)\eta_2, \ -\alpha_1(t)\eta_1 - \alpha_2(t)\eta_2) . $$
Allora $\ell_p(y) = 0$ e l'applicazione $(t, v, \eta_1, \eta_2) \mapsto [Dq - F(q)p]$ è data da polinomi. È un'applicazione razionale $\Phi : \mathbb{A}^4 \dashrightarrow X$, purché i polinomi non siano tutti nulli. Il Passo 5 mostra che non lo sono.

*Passo 4.* Per $y \in k^3 \setminus \{ 0 \}$ sia $P_y$ il piano dei punti $[s : t : \mu y]$, con coordinate $s, t, \mu$. Su di esso $F = \mu Q_y$ con
$$ Q_y = a(y)s^2 + b(y)st + c(y)t^2 + \mu\bigl( d(y)s + e(y)t \bigr) + \mu^2f(y) . $$
Qui $\mu = 0$ è $L$, e $Q_y \ne 0$ per il passo 1. Supponi che $Q_y$ sia prodotto di due forme lineari per ogni $y$. Arriviamo a una contraddizione.

*Molte rette per ogni punto di $L$.* Sia $p \in L$. L'equazione $\ell_p(y) = 0$ definisce un sottospazio $K \subseteq k^3$ di dimensione $2$. Per $y \in K \setminus \{ 0 \}$ si ha $Q_y(p) = \ell_p(y) = 0$. Quindi uno dei due fattori lineari di $Q_y$ si annulla in $p$. Definisce una retta $M_y \subseteq X \cap P_y$ per $p$. Se $M_y = L$, allora $\mu$ divide $Q_y$ e $a(y) = b(y) = c(y) = 0$. Questo può accadere solo per un numero finito di $[y] \in \mathbb{P}(K)$. Altrimenti le forme lineari $a, b, c$ sarebbero nulle su $K$, quindi sarebbero multipli $a_0\ell_p$, $b_0\ell_p$, $c_0\ell_p$. La forma binaria $a_0s^2 + b_0st + c_0t^2$ ha uno zero $p'$, e allora $\ell_{p'} = 0$ in contraddizione con il passo 2. Due piani $P_y$ per $[y]$ diversi si incontrano solo in $L$. Quindi infinite rette di $X$ passano per $p$.

*L'equazione in $p$.* Scegli coordinate $x_0, \dots, x_4$ di $\mathbb{P}^4$ con $p = [1 : 0 : \dots : 0]$, e scrivi
$$ F = x_0^2\,\ell + x_0\,q + g $$
con forme $\ell, q, g$ di gradi $1, 2, 3$ in $x_1, \dots, x_4$. Allora $\ell \ne 0$, come nel passo 2. La retta per $p$ e $[0 : x_1 : \dots : x_4]$ sta in $X$ esattamente quando $\ell = q = g = 0$ in questo punto. Quindi sul piano $\ell = 0$ nel $\mathbb{P}^3$ con le coordinate $x_1, \dots, x_4$, le restrizioni $\bar q$ e $\bar g$ hanno infiniti zeri comuni. Due polinomi in due variabili privi di un fattore comune hanno solo un numero finito di zeri comuni (@prop:avar-plane-closed). Applica questo fatto ai tre pezzi affini del piano. Ne segue che $\bar q = 0$, oppure $\bar q \ne 0$ e $\bar g$ hanno un fattore comune.

- Supponi che abbiano un fattore lineare comune $\bar m$, dove $m$ è una forma lineare in $x_1, \dots, x_4$. Allora $\ell$, $q$ e $g$ si annullano dove $\ell = m = 0$, e allo stesso modo $F$. Quindi $X$ contiene un piano, contro il passo 1.
- Supponi che $\bar q$ sia irriducibile e divida $\bar g$. Allora $g = \ell r + qm$ con forme $r$ di grado $2$ e $m$ di grado $1$, e
$$ F = \ell\,(x_0^2 + r) + q\,(x_0 + m) . $$
Le forme lineari $\ell$ e $x_0 + m$ sono indipendenti, quindi definiscono un piano in $\mathbb{P}^4$. Su di esso le forme $x_0^2 + r$ e $q$ hanno uno zero comune. Per il secondo fatto ciò contraddice la liscezza.
- Quindi $\bar q = 0$, cioè $\ell$ divide $q$. Questo vale per ogni punto $p$ di $L$.

*Tre punti di $L$.* Calcoliamo $\ell$ e $q$ dall'@eq:mrat-threefold. Per $p = [1 : 0]$ prendi $x_0 = s$. Allora $\ell = a$ e $q = bt + d$. Quindi $a$ divide $b$. Allo stesso modo il punto $[0 : 1]$ mostra che $c$ divide $b$. Per il punto $[1 : 1]$ sostituisci $t + s$ a $t$. Allora $\ell = a + b + c$, e i termini di $q$ con $t$ sono $(b + 2c)t$. Quindi $a + b + c$ divide $b + 2c$. Se $a$ e $c$ sono proporzionali, allora $a, b, c$ sono multipli di un'unica forma lineare, e abbiamo visto sopra che questo è impossibile. Quindi $a$ e $c$ sono indipendenti, e tutti e due dividono la forma lineare $b$. Perciò $b = 0$, e $a + c$ divide $2c$. Poiché $\operatorname{char} k \ne 2$, ciò contraddice l'indipendenza.

*Passo 5.* *Un punto che non appartiene a nessuna retta di $X$ che incontra $L$.* Prendi $y$ dal passo 4 tale che $Q_y$ sia irriducibile. Il suo insieme degli zeri in $P_y$ è infinito, non contiene rette e incontra $L$ in al più due punti. Quindi ha un punto $x \notin L$. Supponi che una retta $M \subseteq X$ passi per $x$ e intersechi $L$. Allora $M \subseteq P_y$ e $M \ne L$, quindi $\mu Q_y = 0$ su $M$ implica $Q_y = 0$ su $M$, una contraddizione.

*Un insieme aperto di questi punti.* Considera i punti $(p, x) \in L \times X$ con $x = [q]$ e $q = (u, v, y)$, tali che $\ell_p(y) = 0$ e $D = 0$. Queste equazioni sono biomogenee in $p$ e $q$, quindi definiscono un insieme chiuso $T$. Per la formula del passo 3, per $x \notin L$ la coppia appartiene a $T$ esattamente quando la retta per $p$ e $x$ è contenuta in $X$. Per il @thm:mrat-complete l'immagine di $T$ in $X$ è chiusa e, per la prima parte di questo passo, non è $X$. Quindi il complementare $X_1$ dell'immagine è aperto e non vuoto. Per $x \in L$ si ha $y = 0$, quindi $(p, x) \in T$. Perciò $X_1$ non contiene alcun punto di $L$.

*Fine.* Sia $p_1, \dots, p_r$ il punto $[0 : 1]$ e i punti $[1 : t]$ di $L$ con $\alpha_3(t) = 0$. Sia $X_2$ l'insieme dei $x \in X_1$ con $\ell_{p_i}(y) \ne 0$ per ogni $i$. La cubica irriducibile $X$ non è contenuta in un iperpiano, quindi $X_2$ è aperto e non vuoto. Sia $x = [u : v : y] \in X_2$. La forma binaria $a(y)s^2 + b(y)st + c(y)t^2$ ha uno zero $p$. Allora $\ell_p(y) = 0$, e $p$ non è nessuno dei $p_i$. Quindi $p = [1 : t]$ con $\alpha_3(t) \ne 0$. La retta per $p$ e $x$ non sta in $X$, e contiene il punto $[0 : v - ut : y]$. Poiché $\ell_p(y) = 0$ e $\alpha_3(t) \ne 0$, il vettore $y$ ha la forma del passo 3 con $\eta_j = y_j/\alpha_3(t)$ per $j = 1, 2$. Quindi $\Phi(t, v - ut, \eta_1, \eta_2)$ è definito, ed è il terzo punto di questa retta, cioè $x$.

L'immagine di $\Phi$ contiene quindi l'insieme aperto non vuoto $X_2$ della varietà irriducibile $X$. Quindi $\Phi$ è dominante. Poiché $\mathbb{A}^4$ è aperto in $\mathbb{P}^4$, la varietà $X$ è unirazionale.
:::

::: solution exr:mrat-quadric-f7
Il programma calcola tutti e due gli elenchi. La funzione `normal` scala un punto su $\mathbb{F}_7$ in modo che la sua prima coordinata non nulla sia $1$, e `Second` è l'@alg:mrat-param.

```go file=examples/G7/maps/maps.go region=census
q := X(0).Mul(X(3)).Sub(X(1).Mul(X(2)))
p := []int{1, 0, 0, 0}
for _, a := range points(3, m) {
    if q.At(a)%m == 0 {
        if u := normal(a[1:], m); u != nil {
            over[[3]int(u)] = append(over[[3]int(u)], a)
        }
    }
}
for _, u := range points(2, m) {
    back[[3]int(u)] = Second(q, p, append([]int{0}, u...), m)
}
```

Per $m = 7$ ottiene questi numeri.

| punti $[y : z : w]$ del piano | numero | punti della quadrica sopra ognuno | immagine con $\rho$ |
|---|---|---|---|
| $w \ne 0$ | $49$ | $1$ | l'unico punto della quadrica sopra di lui |
| $[1 : 0 : 0]$ e $[0 : 1 : 0]$ | $2$ | $7$ | non definita |
| gli altri con $w = 0$ | $6$ | $0$ | $p$ |

A mano: per $w \ne 0$ l'equazione ha l'unica soluzione $x = yz/w$. Per $w = 0$ si ha $yz = 0$ con $x$ libero. Quindi sopra $[1 : 0 : 0]$ e sopra $[0 : 1 : 0]$ ci sono i $7$ punti $[x : 1 : 0 : 0]$ e $[x : 0 : 1 : 0]$, e non ce ne sono sopra gli altri $6$ punti della retta $w = 0$. Il punto $p$ non ha immagine. La quadrica ha $49 + 2 \cdot 7 + 1 = 64 = 8^2$ punti, come nell'@ex:mrat-quadric, e il piano ne ha $49 + 2 + 6 = 57$. La biiezione non vale sulle due rette della quadrica per $p$ e sulla retta $w = 0$ del piano.
:::

::: solution exr:mrat-segre-lean
Poiché $b' \ne 0$, esiste un indice $j$ tale che $b'_j \ne 0$. Poni $r = c\,b_j/b'_j$. Allora $a'_i = c\,a_ib_j/b'_j = r\,a_i$ per ogni $i$. Se $r$ fosse $0$, allora $a'$ sarebbe $0$. Quindi $r \ne 0$. Per simmetria $b'$ è un multiplo non nullo di $b$, e le due coppie danno gli stessi punti. La dimostrazione in Lean segue questo ragionamento. L'ipotesi $c \ne 0$ non è necessaria, poiché segue da $a' \ne 0$ e $b' \ne 0$.

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  obtain ⟨j, hj⟩ := Function.ne_iff.mp hb'
  have hj' : b' j ≠ 0 := by simpa using hj
  have key : ∀ i, a' i = c * b j / b' j * a i := fun i => by
    field_simp
    linear_combination h i j
  refine ⟨c * b j / b' j, fun hr => ha' ?_, key⟩
  funext i
  simp [key i, hr]
```
:::
