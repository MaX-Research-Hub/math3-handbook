---
title: Soluzioni
source: content/G7-algebraic-varieties/01-affine-varieties/solutions.md
source_hash: "189f17fc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:avar-opening
1. Per $(8, -24)$ il valore è $t = b/a = -3$, e infatti $t^2 - 1 = 8$ e $t^3 - t = -24$. Per $(-1, 0)$ è $t = 0$.
2. Per la parte 3 della @prop:avar-node-ring conta solo la parte dispari $t\,w(t^2)$. Per i quattro polinomi $w$ vale $z$, $z - 1$, $0$ e $z^2 - z$, con $w(1) = 1, 0, 0, 0$. Quindi $t^3 \notin R$, mentre gli altri tre appartengono a $R$.
3. La retta $y = tx$ incontra $C$ nell'origine e in $\varphi(t)$. Il punto $\varphi(t)$ coincide con l'origine esattamente per $t = \pm 1$. Quindi le rette $y = x$ e $y = -x$ incontrano $C$ solo nell'origine. Anche la retta verticale $x = 0$ lo fa, poiché lì $y^2 = 0$.
:::

::: answer chk:avar-topology
1. Un polinomio $f(x, y)$ che si annulla in tutti i punti $(0, 1/n)$ dà un $f(0, y)$ con infinite radici. Quindi $f(0, y) = 0$, e $f$ si annulla sulla retta $x = 0$. La chiusura è questa retta.
2. Sia $f \in k[x, y]$. Su $X$ assume i valori $f(a, a^2)$. Questo è un polinomio in $a$, quindi è $0$ oppure ha un numero finito di radici. Quindi gli insiemi chiusi sono $X$ e gli insiemi finiti. Ogni insieme finito è chiuso, poiché i punti sono chiusi.
3. È il complementare dell'insieme chiuso $V(xy)$, quindi è aperto. Non è vuoto, e $\mathbb{A}^2$ è irriducibile, quindi è denso per la @prop:avar-dense.
:::

::: answer chk:avar-dictionary
1. L'ideale $\mathfrak{m}_p$ è generato dalle classi di $x - 1$ e $y - 1$. In $k[X]$ si ha $y = x^2$, quindi $y - 1 = (x - 1)(x + 1)$. Quindi $\mathfrak{m}_p = (x - 1)$.
2. No. Si ha $x^2 + y^2 = (x + iy)(x - iy)$ e nessuno dei due fattori appartiene all'ideale, poiché il grado di un elemento non nullo dell'ideale è almeno $2$. La varietà è l'unione delle due rette $x = iy$ e $x = -iy$, quindi è riducibile.
3. Gli insiemi sono $\{0, 1\}$, la retta intera e l'insieme vuoto. L'ideale $(x^3 - x^2)$ non è radicale, poiché il suo radicale è $(x^2 - x)$. Gli ideali $(0)$ e $(1)$ sono radicali.
:::

::: answer chk:avar-components
1. Il polinomio è $x^2y^2(y - 1)$. Le componenti sono le rette $x = 0$, $y = 0$ e $y = 1$, e l'ideale è $(xy(y - 1))$.
2. Le equazioni sono $x(y - 1) = 0$ e $y(y - 1) = 0$. Per $y = 1$ tutte e due valgono. Per $y \neq 1$ esse danno $x = 0$ e $y = 0$. Quindi le componenti sono la retta $y = 1$ e il punto $(0, 0)$.
3. I polinomi $f$ e $g$ non hanno fattore comune a parte le costanti, quindi per la @prop:avar-plane-closed l'intersezione è finita. Può avere un numero finito qualsiasi di punti, per esempio con $f = y$ e $g = y - (x - a_1) \cdots (x - a_r)$ con gli $a_i$ distinti. Può anche essere vuota.
:::

::: answer chk:avar-maps
1. Le coordinate di $\varphi$ sono i pullback di $x$ e $y$, quindi $\varphi(t) = (t + 1, t^2)$. Ponendo $t = x - 1$ l'equazione è $y = (x - 1)^2$. Ogni punto con questa equazione appartiene all'immagine, prendendo $t = x - 1$.
2. L'applicazione inversa è $(x, y) \mapsto (x, y - x^2)$ e ha coordinate polinomiali.
3. Vale $\varphi^*(y - x^2) = (a + b)^2 - (a + b)^2 = 0$. Per $g \in k[x, y]$ dividi per $y - x^2$ ottenendo $g = h \cdot (y - x^2) + r(x)$. Allora $\varphi^*g = r(a + b)$, e questo è $0$ solo se $r = 0$. Quindi il nucleo è $(y - x^2)$ e la chiusura dell'immagine è la parabola $V(y - x^2)$. L'immagine è tutta la parabola, poiché $a + b$ assume tutti i valori.
:::

::: answer chk:avar-products
1. L'anello è $k[x, y, z]/(xy)$. Le componenti di $V(xy)$ sono i due assi, quindi le componenti del prodotto sono i piani $x = 0$ e $y = 0$ in $\mathbb{A}^3$.
2. Sì. Il complementare è l'unione di $(X \setminus Z) \times Y$ e $X \times (Y \setminus W)$, e tutti e due sono aperti nella topologia prodotto.
3. Gli ideali $(x^2 - y^3)$ e $(z^2 - w^3)$ sono primi, quindi i due anelli sono algebre finitamente generate su $k$ che sono domini. Per il @cor:avar-tensor-domain il loro prodotto tensoriale è un dominio.
:::

::: answer chk:avar-principal
1. $D(x)$ è l'insieme dei punti $(a, 0)$ con $a \neq 0$. La sua chiusura è la retta $y = 0$. In $k[X]_x$ la relazione $xy = 0$ dà $y = 0$, quindi $k[X]_x \cong k[x, x^{-1}]$.
2. Se $f$ è un'unità, allora $f(p)f^{-1}(p) = 1$, quindi $f(p) \neq 0$ per ogni $p$. Viceversa, sia $D(f) = X$. Allora $V(f) = \emptyset$, quindi $\operatorname{rad}((f)) = k[X]$ per il @thm:avar-dictionary. Quindi $1 \in (f)$ e $f$ è un'unità.
3. Se $ad - bc = 1$, l'inversa di $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ è $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$. Quindi l'applicazione è $(a, b, c, d) \mapsto (d, -b, -c, a)$.
:::

::: answer chk:avar-computing
1. Sia $s$ un elemento tale che $s^2 = x$. Le radici di $t^2 - x$ sono $s$ e $-s$. La formula del prodotto dà $(s^3 - y)(-s^3 - y) = y^2 - s^6 = y^2 - x^3$.
2. Un polinomio che si annulla in $0$, $1$ e $2$ è divisibile per $x(x - 1)(x - 2) = x^3 - x$. Quindi l'ideale è $(x^3 - x)$.
3. Su $\mathbb{R}$ l'insieme degli zeri è l'origine, che è irriducibile. Su $\mathbb{C}$ è l'unione delle rette $y = ix$ e $y = -ix$, e queste sono le componenti.
:::

## Esercizi

::: solution exr:avar-plane-line
Un punto $(a, b, c)$ appartiene all'insieme esattamente quando $a = 0$ oppure $b = c = 0$. Quindi l'insieme è l'unione del piano $V(x)$ e della retta $V(y, z)$. Tutti e due sono isomorfi a spazi affini, quindi sono irriducibili, e nessuno contiene l'altro. Queste sono le componenti. Gli ideali sono $(x)$ e $(y, z)$: tutti e due sono primi e per il Nullstellensatz sono gli ideali dei loro insiemi di zeri. L'unico punto comune è l'origine.

L'ideale $(xy, xz)$ è contenuto in tutti e due gli ideali. Sia $f \in (x) \cap (y, z)$ e scrivi $f = xg$. L'ideale $(y, z)$ è primo e non contiene $x$, quindi $g \in (y, z)$. Quindi $f \in x(y, z) = (xy, xz)$.
:::

::: solution exr:avar-two-points
Tutti e due i polinomi si annullano nei due punti. Viceversa, supponi $f(0, 0) = f(1, 1) = 0$. Modulo $x - y$ possiamo sostituire $y$ con $x$, quindi $f = (x - y)g + h(x)$ con $h(x) = f(x, x)$. Allora $h(0) = h(1) = 0$. Poiché $0 \neq 1$ in $k$, il polinomio $x(x - 1)$ divide $h$. Quindi $f \in (x - y, x^2 - x)$.

L'applicazione $k[X] \to k \times k$, $f \mapsto (f(0, 0), f(1, 1))$, è un omomorfismo iniettivo di $k$-algebre. È suriettiva, poiché $x \mapsto (0, 1)$ e $1 - x \mapsto (1, 0)$. Quindi $k[X] \cong k \times k$.
:::

::: solution exr:avar-integers-closure
L'insieme $\mathbb{Z}$ è infinito e gli insiemi chiusi di $\mathbb{A}^1$ sono gli insiemi finiti e la retta. Quindi la chiusura è $\mathbb{A}^1$.

Sia $f(n, n^2) = 0$ per ogni $n \in \mathbb{Z}$. Allora $f(t, t^2)$ è un polinomio in $t$ con infinite radici, quindi è identicamente nullo, e $f$ si annulla sulla parabola $V(y - x^2)$. La parabola è chiusa e contiene l'insieme. Quindi è la chiusura.

La chiusura del terzo insieme è il piano. Sia $f(n, 2^n) = 0$ per ogni $n \in \mathbb{N}$ e supponi che $f \neq 0$. Scrivi $f = \sum_{i=0}^{d} f_i(x)y^i$ con $f_d \neq 0$. Per $d = 0$ il polinomio $f_0$ avrebbe infinite radici, il che è falso. Per $d \geq 1$ dividi per $2^{dn}$:
$$ f_d(n) = -\sum_{i=0}^{d-1} f_i(n)\,2^{-(d - i)n} . $$
Il secondo membro tende a $0$ per $n \to \infty$, poiché $2^{-n}$ tende a $0$ più in fretta di quanto cresca ogni potenza di $n$. Il primo membro è un polinomio non nullo in $n$, quindi il suo valore assoluto è almeno una costante $c > 0$ per ogni $n$ sufficientemente grande. Questa è una contraddizione. Quindi solo $f = 0$ si annulla sull'insieme.
:::

::: solution exr:avar-pullback-sum
1. $\varphi^*(x + y) = t^2 + t^3$ e $\varphi^*(xy - x) = t^5 - t^2$.
2. I punti della cubica cuspidale sono i punti $\varphi(t)$. Un tale punto appartiene alla retta esattamente quando $t^2 + t^3 = t^2(1 + t) = 0$, quindi $t = 0$ oppure $t = -1$. I punti sono $(0, 0)$ e $(1, -1)$.
3. Prendi $g = x^2y$. Allora $\varphi^*g = t^4 \cdot t^3 = t^7$.
:::

::: solution exr:avar-square-irreducible
1. Se $g = h^2$, allora $y^2 - g = (y - h)(y + h)$ è riducibile. Viceversa, sia $y^2 - g = uv$ con polinomi $u, v$ non costanti. Consideriamoli come polinomi in $y$ a coefficienti in $K[x]$. Il prodotto dei loro coefficienti direttori è $1$, quindi sono costanti, e possiamo supporre che tutti e due siano $1$. La somma dei gradi in $y$ è $2$. Se uno di essi ha grado $0$, quel fattore è uguale al suo coefficiente direttore $1$, il che è escluso. Quindi $u = y + b$ e $v = y + d$ con $b, d \in K[x]$. Allora $b + d = 0$ e $bd = -g$, quindi $g = b^2$.
2. Qui $g$ è $x^3 + x^2$, $x^3$ e $x^3 - x^2$. Questi hanno grado $3$, mentre un quadrato ha grado pari. Quindi nessuno di essi è un quadrato.
3. Vale $y^2 - (x^2 - 1)^2 = (y - x^2 + 1)(y + x^2 - 1)$. Tutti e due i fattori hanno grado $1$ in $y$ con coefficiente direttore $1$, quindi sono irriducibili. Se la caratteristica non è $2$, i fattori non sono associati e le componenti sono le due parabole $y = x^2 - 1$ e $y = 1 - x^2$. In caratteristica $2$ i fattori coincidono e la varietà è l'unica parabola $y = x^2 + 1$, che è irriducibile.
:::

::: solution exr:avar-graph
1. Le applicazioni $(p, q) \mapsto \varphi(p)$ e $(p, q) \mapsto q$ da $X \times Y$ a $Y$ sono applicazioni polinomiali, e $\Gamma$ è l'insieme dove coincidono. Per la @prop:avar-agree è chiuso. L'applicazione $X \to \Gamma$, $p \mapsto (p, \varphi(p))$, è un'applicazione polinomiale. La sua inversa è la proiezione $(p, q) \mapsto p$, anch'essa un'applicazione polinomiale. Quindi $X \cong \Gamma$.
2. L'applicazione $h$ esiste ed è unica, poiché ogni $a \in k$ ha esattamente una radice $p$-esima in $k$ (@ex:avar-frobenius). Il grafico è l'insieme dei punti $(a, b)$ con $b^p = a$, quindi è l'insieme chiuso $V(y^p - x)$. Se $h$ fosse data da un polinomio $u \in k[x]$, allora $u(a)^p = a$ per ogni $a \in k$. Quindi $u^p = x$, poiché $k$ è infinito. Ma il grado di $u^p$ è un multiplo di $p$, mentre $1$ non lo è.
:::

::: solution exr:avar-pullback-onto
Sia $\varphi$ un isomorfismo da $X$ su una sottovarietà chiusa $Z$ di $Y$. Allora $\varphi^*$ è la restrizione $k[Y] \to k[Z]$ seguita dall'isomorfismo $k[Z] \to k[X]$. La restrizione è suriettiva per la parte 4 del @thm:avar-dictionary, quindi $\varphi^*$ è suriettiva.

Viceversa, supponi che $\varphi^*$ sia suriettivo. Poni $J = \ker\varphi^*$ e $Z = V(J) \subseteq Y$. Per la parte 1 della proposizione, $\varphi(X) \subseteq Z$, quindi $\varphi$ è un'applicazione polinomiale $\varphi_1 : X \to Z$. L'ideale $J$ è radicale, poiché $k[X]$ è ridotto. Quindi $I_Y(Z) = J$ e $k[Z] = k[Y]/J$ per il @thm:avar-dictionary. L'applicazione $\varphi_1^* : k[Y]/J \to k[X]$ è indotta da $\varphi^*$, quindi è iniettiva e suriettiva. Per il @thm:avar-pullback, $\varphi_1$ è un isomorfismo da $X$ su $Z$.

Per $t \mapsto (t^2, t^3, t^4)$ l'immagine del pullback è $k[t^2, t^3, t^4] = k[t^2, t^3]$. Non contiene $t$, quindi l'applicazione non è un isomorfismo su una sottovarietà chiusa. Per $t \mapsto (t^2, t^3, t^4 + t)$ il pullback manda $z - x^2$ in $t^4 + t - t^4 = t$. Quindi è suriettiva e l'applicazione è un isomorfismo su una sottovarietà chiusa.
:::

::: solution exr:avar-hyperbola-line
1. Vale $k[H] = k[x, x^{-1}]$. Gli elementi $cx^n$ con $c \in k$, $c \neq 0$ e $n \in \mathbb{Z}$ sono invertibili. Viceversa, sia $fg = 1$ in $k[x, x^{-1}]$. Scegli $i, j \geq 0$ tali che $F = x^if$ e $G = x^jg$ siano polinomi. Allora $FG = x^{i+j}$ e per la fattorizzazione unica in $k[x]$ ottieni $F = cx^m$. Quindi $f = cx^{m-i}$.
2. Sia $\varphi : \mathbb{A}^1 \to H$ un'applicazione polinomiale. Allora $\varphi^*x$ è un invertibile di $k[t]$ con inverso $\varphi^*y$, quindi tutti e due sono costanti. Quindi $\varphi$ è costante. Un isomorfismo è biiettivo, e $H$ ha più di un punto, quindi non esiste alcun isomorfismo.
3. Per il @thm:avar-pullback cerchiamo gli automorfismi $\alpha$ della $k$-algebra $k[x, x^{-1}]$. L'elemento $\alpha(x)$ è invertibile, quindi $\alpha(x) = cx^n$. L'immagine di $\alpha$ è $k[x^n, x^{-n}]$, che coincide con l'anello intero esattamente per $n = 1$ e $n = -1$. Tutti e due i casi danno automorfismi. Gli isomorfismi sono quindi le applicazioni $(a, a^{-1}) \mapsto (ca, c^{-1}a^{-1})$ e $(a, a^{-1}) \mapsto (ca^{-1}, c^{-1}a)$ con $c \neq 0$.
:::

::: solution exr:avar-sl2
1. Il polinomio $f = xw - (yz + 1)$ ha grado $1$ in $w$. In una fattorizzazione $f = uv$ un fattore, diciamo $u$, non contiene $w$. Allora $u$ divide tutti e due i coefficienti $x$ e $yz + 1$. Un divisore di $x$ è una costante oppure una costante per $x$, e $x$ non divide $yz + 1$. Quindi $u$ è costante e $f$ è irriducibile. Per la @prop:avar-hypersurface, $\mathrm{SL}_2(k) = V(f)$ è un'ipersuperficie irriducibile con ideale $(f)$.
2. Per $A \in \mathrm{GL}_n(k)$ sia $\varphi(A)$ la matrice $A$ con la prima riga divisa per $\det A$. Il suo determinante è $1$. Gli elementi di $\varphi(A)$ sono polinomi negli $x_{ij}$ e in $1/\det$, quindi $\varphi : \mathrm{GL}_n(k) \to \mathrm{SL}_n(k)$ è un'applicazione polinomiale tra varietà affini. È suriettiva, poiché $\varphi(A) = A$ per $A \in \mathrm{SL}_n(k)$. La varietà $\mathrm{GL}_n(k)$ è irriducibile. Per la @sec:avar-maps la chiusura dell'immagine, che è $\mathrm{SL}_n(k)$, è irriducibile.
:::

::: solution exr:avar-diagonal
1. Sia $p = (a, b)$ con $a \neq b$. Supponi che la diagonale sia chiusa. Allora esistono insiemi aperti $U$ e $W$ di $\mathbb{A}^1$ con $p \in U \times W$ e senza alcun punto della diagonale in $U \times W$. Quindi $U \cap W = \emptyset$. Ma $U$ e $W$ sono sottoinsiemi aperti non vuoti dello spazio irriducibile $\mathbb{A}^1$, quindi si incontrano per la @prop:avar-dense. Questa è una contraddizione.
2. Un insieme aperto non vuoto di $\mathbb{A}^1$ è il complementare di un insieme finito. Quindi il complementare di un insieme $U \times W$, cioè $((\mathbb{A}^1 \setminus U) \times \mathbb{A}^1) \cup (\mathbb{A}^1 \times (\mathbb{A}^1 \setminus W))$, è il piano o un'unione finita di rette verticali e orizzontali. Un insieme chiuso nella topologia prodotto è un'intersezione di insiemi di questo tipo. Sono chiusi nella topologia di Zariski, in cui ogni catena discendente di insiemi chiusi si arresta. Quindi un numero finito di essi ha la stessa intersezione. Due rette diverse di questi tipi si incontrano in un punto o non si incontrano affatto. Quindi un'intersezione finita di unioni finite di queste rette è un'unione finita di rette e punti. Viceversa, ogni retta verticale o orizzontale è chiusa nella topologia prodotto, e così ogni punto come intersezione di due di esse.
3. Se $f = 0$, allora $V(f)$ è il piano. Se $f$ è una costante non nulla, allora $V(f) = \emptyset$. Altrimenti le componenti di $V(f)$ sono gli insiemi $V(f_i)$ per i fattori irriducibili $f_i$ di $f$, e nessuno è un punto, poiché l'ideale $(x - a, y - b)$ di un punto non ha un generatore. Per la parte 2, $V(f)$ è chiuso esattamente quando ogni $V(f_i)$ è una retta verticale o orizzontale, quindi esattamente quando ogni $f_i$ è un multiplo costante di qualche $x - a$ o $y - b$. La risposta è $f = 0$ e i prodotti $f = c\prod_i(x - a_i)\prod_j(y - b_j)$ (con fattori ripetuti o assenti).
:::

::: solution exr:avar-product-ring
1. Sia $u \neq 0$ un elemento del nucleo e scrivi $u = \sum_{i=1}^r f_i \otimes g_i$ con $r$ il più piccolo possibile. Allora $g_1, \dots, g_r$ sono linearmente indipendenti su $k$: se uno di essi fosse una combinazione lineare degli altri, sostituendolo otterresti una somma più corta. Per ogni $p \in X$ la funzione
$$ q \mapsto \tau(u)(p, q) = \sum_{i=1}^r f_i(p)\,g_i(q) $$
su $Y$ è identicamente nulla. Quindi $\sum_i f_i(p)g_i = 0$ in $k[Y]$, e $f_i(p) = 0$ per ogni $i$. Poiché $p$ è arbitrario, tutte le $f_i$ sono nulle, quindi $u = 0$, una contraddizione.
2. Sia $J$ l'ideale di $k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$ generato da $I(X)$ e $I(Y)$. Allora $J \subseteq I(X \times Y)$. Le applicazioni $k[X] \to k[x, y]/J$ e $k[Y] \to k[x, y]/J$ definiscono un omomorfismo $\sigma : k[X] \otimes_k k[Y] \to k[x, y]/J$. È suriettivo, poiché la sua immagine contiene le classi di tutte le variabili. Sia $\rho : k[x, y]/J \to k[X \times Y]$ l'applicazione quoziente. Allora $\rho \circ \sigma = \tau$, poiché coincidono sulle funzioni coordinate. Sia $\rho(v) = 0$ e scrivi $v = \sigma(u)$. Allora $\tau(u) = 0$, quindi $u = 0$ e $v = 0$. Quindi $\rho$ è iniettiva, e questo significa $J = I(X \times Y)$.
3. Il polinomio $z^p - s$ è irriducibile su $\mathbb{F}_p(s)$ per il criterio di Eisenstein rispetto all'elemento primo $s$ di $\mathbb{F}_p[s]$ (A4, @exr:irrt-eisenstein-domain). Quindi $L$ è un campo, con base su $K$ data da $1, z, \dots, z^{p-1}$. Per A6, @thm:tnsm-free, gli elementi $z^i \otimes z^j$ con $0 \leq i, j < p$ formano una base di $L \otimes_K L$. Quindi $w = z \otimes 1 - 1 \otimes z$ non è nullo. Ma $w^p = z^p \otimes 1 - 1 \otimes z^p = s \otimes 1 - 1 \otimes s = 0$, poiché $s \in K$. Il campo $K$ non è algebricamente chiuso e $L$ non è un anello di funzioni su punti con valori in $K$: l'equazione $z^p = s$ non ha soluzione in $K$. Quindi la parte 1 non si applica.
:::

::: solution exr:avar-connected
1. Supponi che $X$ non sia connesso. Allora $X = Y \cup Z$ con $Y$ e $Z$ sottoinsiemi chiusi, non vuoti e disgiunti. L'ideale $I_X(Y) + I_X(Z)$ non ha zeri, quindi per il @thm:avar-dictionary contiene $1$. Scrivi $1 = a + b$ con $a \in I_X(Y)$ e $b \in I_X(Z)$. Il prodotto $ab$ si annulla su $Y$ e su $Z$, quindi $ab = 0$. Quindi $a = a(a + b) = a^2$. L'idempotente $a$ vale $0$ su $Y$ e $1$ su $Z$, quindi non è né $0$ né $1$. Viceversa, sia $e$ un idempotente diverso da $0$ e $1$. In ogni punto $e(p)^2 = e(p)$, quindi $e(p)$ vale $0$ o $1$. Allora $X$ è unione disgiunta degli insiemi chiusi $V(e)$ e $V(1 - e)$. Se uno di essi è vuoto, allora $e$ è la funzione costante $1$ o $0$, il che è escluso. Quindi $X$ non è connesso.
2. La restrizione dà un omomorfismo $k[X] \to k[Y] \times k[Z]$. È iniettivo, poiché una funzione che vale $0$ su $Y$ e su $Z$ è $0$. Siano $a$ e $b$ come nella parte 1, e sia $(g, h) \in k[Y] \times k[Z]$ la coppia delle restrizioni di $G, H \in k[X]$. Allora $bG + aH$ vale $G$ su $Y$ e $H$ su $Z$. Quindi l'applicazione è suriettiva. Se $Y$ o $Z$ è vuoto, il suo anello è $0$ e l'affermazione vale comunque.
3. La seconda equazione dà $x = 0$ oppure $x = 1$. Per $x = 0$ la prima equazione è verificata da ogni $y$, mentre per $x = 1$ dà $y = 0$. Quindi $X$ è l'unione della retta $x = 0$ e del punto $(1, 0)$. La funzione $x$ soddisfa $x^2 = x$ su $X$, e vale $0$ sulla retta e $1$ nel punto.
:::

::: solution exr:avar-real-one-equation
1. Per il teorema di base di Hilbert (@cor:noeth-polynomials) l'ideale generato da $S$ è generato da un numero finito di polinomi $f_1, \dots, f_r$ e ha gli stessi zeri di $S$. Poni $f = f_1^2 + \dots + f_r^2$. Una somma di quadrati di numeri reali è $0$ esattamente quando ognuno di essi è $0$.
2. Esiste un polinomio $g = \sum_{i=0}^{d} c_iu^i \in K[u]$ di grado $d \geq 1$ privo di radici in $K$. Poni $h(u, v) = \sum_{i=0}^{d} c_iu^iv^{d-i}$. Sia $h(a, b) = 0$ con $a, b \in K$. Se $b \neq 0$, allora $h(a, b) = b^dg(a/b) \neq 0$. Quindi $b = 0$, e $h(a, 0) = c_da^d = 0$ dà $a = 0$. Viceversa $h(0, 0) = 0$. Quindi $V_K(f_1, f_2) = V_K(h(f_1, f_2))$ per due polinomi $f_1, f_2$. Per induzione, $V_K(f_1, \dots, f_r)$ è l'insieme degli zeri di un singolo polinomio, e il teorema di base riduce ogni $S$ a questo caso.
3. Sia $K$ algebricamente chiuso, $n \geq 2$ e $S = \{x_1, \dots, x_n\}$, con insieme degli zeri $\{0\}$. Mostriamo che nessun polinomio $f$ ha $V(f) = \{0\}$. Per un $f$ costante è vuoto o è tutto $K^n$. Altrimenti qualche variabile, diciamo $x_n$, compare in $f$. Scrivi $f = \sum_{i=0}^{d} f_ix_n^i$ con $f_i \in K[x_1, \dots, x_{n-1}]$, $d \geq 1$ e $f_d \neq 0$. Esistono infiniti punti $a \in K^{n-1}$ con $f_d(a) \neq 0$, per la @prop:avar-dense e poiché $K^{n-1}$ è infinito. Per ognuno di essi $f(a, x_n)$ ha una radice. Quindi $V(f)$ è infinito.
:::

::: solution exr:avar-space-curve
1. Un punto $(a, b, c)$ appartiene all'immagine esattamente quando $b = a^2$ e $c = a^3$. Quindi $X = V(y - x^2, z - x^3)$ è chiuso. Sia $f \in I(X)$. Modulo $y - x^2$ e $z - x^3$ possiamo sostituire $y$ con $x^2$ e $z$ con $x^3$. Quindi $f$ è congruente a $h(x) = f(x, x^2, x^3)$. Poiché $f$ si annulla su $X$, si ha $h(t) = 0$ per ogni $t \in k$, quindi $h = 0$. Perciò $f \in (y - x^2, z - x^3)$.
2. I tre polinomi si annullano in $(t^3, t^4, t^5)$: gli esponenti sono $8$, $9$ e $10$ da tutte e due le parti. Viceversa, sia $(a, b, c)$ uno zero comune. Se $a = 0$, allora $b^2 = 0$ e $c^2 = 0$, e il punto è l'immagine di $t = 0$. Se $a \neq 0$, poni $t = b/a$. Dalla seconda equazione $bc = a^3$, e dalla prima $b^2 = ac$. Quindi $t^3 = b \cdot b^2/a^3 = abc/a^3 = a$. Allora $t^4 = ta = b$ e $t^5 = tb = b^2/a = c$.
3. Assegna al monomio $x^iy^jz^l$ il peso $3i + 4j + 5l$. L'applicazione $\alpha : k[x, y, z] \to k[t]$ con $x \mapsto t^3$, $y \mapsto t^4$, $z \mapsto t^5$ manda un monomio di peso $w$ in $t^w$. Il suo nucleo è $I(Y)$. Quindi un polinomio appartiene a $I(Y)$ esattamente quando, per ogni $w$, la somma dei coefficienti dei suoi monomi di peso $w$ è $0$. In particolare anche la sua parte di peso $w$ appartiene a $I(Y)$. Non esiste alcun monomio di peso $1$ o $2$, e ce n'è esattamente uno per ognuno dei pesi $0, 3, 4, 5, 6, 7$, cioè $1, x, y, z, x^2, xy$. Nei pesi $8, 9, 10$ ce n'è esattamente uno in più per ognuno, cioè $xz, y^2$, poi $x^3, yz$, poi $x^2y, z^2$. Quindi $I(Y)$ non contiene elementi non nulli di peso minore di $8$, e nei pesi $8, 9, 10$ i suoi elementi sono i multipli di $g_1 = xz - y^2$, $g_2 = x^3 - yz$ e $g_3 = z^2 - x^2y$.

Ogni elemento di $I(Y)$ è una somma di parti di peso almeno $8$ che appartengono a $I(Y)$, e ogni variabile ha peso almeno $3$. Quindi tutte le parti di un elemento di $\mathfrak{m}I(Y)$ hanno peso almeno $11$. Se $c_1g_1 + c_2g_2 + c_3g_3 \in \mathfrak{m}I(Y)$ con $c_i \in k$, allora $c_1 = c_2 = c_3 = 0$. Quindi lo spazio vettoriale $I(Y)/\mathfrak{m}I(Y)$ su $k$ ha dimensione almeno $3$. Se due elementi generassero $I(Y)$, le loro classi genererebbero questo spazio su $k[x, y, z]/\mathfrak{m} = k$, e la dimensione sarebbe al più $2$. Quindi due elementi non generano $I(Y)$.
:::

::: solution exr:avar-commuting
Gli elementi di $AB - BA$ sono polinomi, quindi $C_n$ è una varietà affine e contiene $(0, 0)$.

1. Sia $v$ un vettore per cui $v, Bv, \dots, B^{n-1}v$ è una base. Allora $Av = c_0v + c_1Bv + \dots + c_{n-1}B^{n-1}v$ con $c_i \in k$. Poni $q(B) = \sum_i c_iB^i$, così che $Av = q(B)v$. Sia $A$ sia $q(B)$ commutano con $B$, quindi $A(B^iv) = B^iAv = B^iq(B)v = q(B)(B^iv)$ per ogni $i$. Le matrici $A$ e $q(B)$ coincidono su una base, quindi $A = q(B)$.
2. Considera l'applicazione polinomiale
$$ \psi : \mathbb{A}^n \times \mathbb{A}^{n^2} \to C_n , \qquad (c_0, \dots, c_{n-1}, B) \mapsto \Bigl(\sum_i c_iB^i, \; B\Bigr) . $$
Il suo dominio è la varietà irriducibile $\mathbb{A}^{n + n^2}$. Quindi la chiusura $D$ della sua immagine è irriducibile (@sec:avar-maps). Sia $W$ l'insieme delle coppie $(A, B) \in C_n$ con $B$ ciclica. Per la parte 1, $W$ è contenuta nell'immagine di $\psi$, quindi $\overline{W} \subseteq D$. Per l'altra inclusione, sia $E \subseteq \mathbb{A}^{n + n^2}$ l'insieme delle $(c, B)$ con $B$ ciclica. È l'unione, su tutti i $v$, degli insiemi aperti in cui il determinante della matrice con colonne $v, Bv, \dots, B^{n-1}v$ non è $0$. Quindi $E$ è aperto. Non è vuoto, poiché la matrice che manda ogni vettore di base $e_i$ in $e_{i+1}$ e $e_n$ in $0$ è ciclica con $v = e_1$. Quindi $E$ è denso in $\mathbb{A}^{n + n^2}$. L'insieme chiuso $\psi^{-1}(\overline{W})$ contiene $E$, quindi è tutto l'insieme, e $D \subseteq \overline{W}$. Perciò $\overline{W} = D$ è irriducibile.
3. Per la forma normale di Jordan (A4, @thm:canf-jordan) esiste una matrice invertibile $P$ tale che $P^{-1}AP$ ha blocchi diagonali $\lambda_iI + N_i$, $i = 1, \dots, r$. Qui $N_i$ è il blocco di Jordan nilpotente di dimensione $n_i$. Poiché $k$ è infinito, possiamo scegliere $\mu_1, \dots, \mu_r \in k$ distinti. Sia $R'$ la matrice con blocchi diagonali $\mu_iI + N_i$. Commuta con $P^{-1}AP$, blocco per blocco. Quindi $R = PR'P^{-1}$ commuta con $A$. Resta da dimostrare che $R'$ è ciclica, poiché allora anche $R$ è ciclica, con $Pv$ al posto di $v$.

Come modulo su $k[z]$, dove $z$ agisce come $\mu_iI + N_i$, il blocco di dimensione $n_i$ è isomorfo a $k[z]/((z - \mu_i)^{n_i})$. I polinomi $(z - \mu_i)^{n_i}$ sono coprimi a due a due. Per il teorema cinese dei resti (A4, @thm:rcrt-crt) il modulo $k^n$ con $z$ che agisce come $R'$ è isomorfo a $k[z]/(\prod_i(z - \mu_i)^{n_i})$. Per il vettore $v$ che corrisponde alla classe di $1$, i vettori $v, R'v, \dots, R'^{n-1}v$ corrispondono alle classi di $1, z, \dots, z^{n-1}$, che formano una base.

4. Sia $(A, B) \in C_n$ e prendi $R$ dal passo 3, con $v, Rv, \dots, R^{n-1}v$ una base. Poni $B_s = (1 - s)B + sR$ per $s \in k$. Sia $B$ che $R$ commutano con $A$, quindi $AB_s = B_sA$, e $\ell(s) = (A, B_s)$ è un'applicazione polinomiale $\ell : \mathbb{A}^1 \to C_n$. Il determinante della matrice con colonne $v, B_sv, \dots, B_s^{n-1}v$ è un polinomio in $s$. Per $s = 1$ non è $0$. Quindi $B_s$ è ciclica per tutti gli $s$ tranne un insieme finito, e $\ell^{-1}(\overline{W})$ è un insieme infinito. È chiuso in $\mathbb{A}^1$, quindi è $\mathbb{A}^1$. Per $s = 0$ otteniamo $(A, B) \in \overline{W}$. Quindi $C_n = \overline{W}$, ed è irriducibile per il passo 2.
:::

::: solution exr:avar-ax
Sia $x = (x_1, \dots, x_n)$, sia $I(X) = (g_1, \dots, g_m)$ e sia $\varphi$ dato dai polinomi $f_1, \dots, f_n \in k[x]$. Supponi che $\varphi$ sia iniettiva e che $c = (c_1, \dots, c_n) \in X$ non appartenga all'immagine. Scriviamo quattro fatti come identità.

1. L'applicazione $\varphi$ manda $X$ in $X$, quindi $g_j(f_1, \dots, f_n)$ appartiene a $I(X)$ per ogni $j$. Esistono $a_{jl} \in k[x]$ tali che
$$ g_j(f_1(x), \dots, f_n(x)) = \sum_l a_{jl}(x)\,g_l(x) . $$
2. Il punto $c$ appartiene a $X$, quindi $g_j(c) = 0$ per ogni $j$.
3. Siano $y = (y_1, \dots, y_n)$ nuove variabili. Gli zeri comuni $(p, q)$ in $\mathbb{A}^{2n}$ di tutti i $g_l(x)$, $g_l(y)$ e $f_i(x) - f_i(y)$ sono le coppie di punti di $X$ con $\varphi(p) = \varphi(q)$. Poiché $\varphi$ è iniettiva, ogni $x_i - y_i$ si annulla in tutti questi punti. Per il Nullstellensatz forte esiste un $N \geq 1$ e polinomi $b_{il}, b'_{il}, d_{ij} \in k[x, y]$ tali che
$$ (x_i - y_i)^N = \sum_l b_{il}\,g_l(x) + \sum_l b'_{il}\,g_l(y) + \sum_j d_{ij}\,(f_j(x) - f_j(y)) \qquad (i = 1, \dots, n) . $$
4. I polinomi $g_l(x)$ e $f_j(x) - c_j$ non hanno uno zero comune, poiché $c$ non è nell'immagine. Per il Nullstellensatz esistono $u_l, w_j \in k[x]$ tali che
$$ 1 = \sum_l u_l(x)\,g_l(x) + \sum_j w_j(x)\,(f_j(x) - c_j) . $$

Sia $R \subseteq k$ il sottoanello generato dai $c_j$ e dai coefficienti di tutti i polinomi in queste identità, compresi quelli di $f_i$ e $g_l$. Sono finiti, quindi $R$ è finitamente generato come anello. Le quattro identità valgono negli anelli di polinomi su $R$. Sia $\mathfrak{m}$ un ideale massimale di $R$ (A4, @prop:rquo-maximal-exists). Il campo $F = R/\mathfrak{m}$ è finitamente generato come anello, quindi è finito (A7, @prop:nlst-z-residue).

Sostituisci ora ogni coefficiente con la sua classe in $F$. Le identità restano vere e indichiamo i nuovi polinomi con una barra. Poni
$$ X_F = \{ a \in F^n : \bar{g}_1(a) = \dots = \bar{g}_m(a) = 0 \} , $$
un insieme finito, e $\bar\varphi(a) = (\bar{f}_1(a), \dots, \bar{f}_n(a))$. Per l'identità 1, $\bar\varphi$ manda $X_F$ in $X_F$. Per l'identità 3, $\bar\varphi(a) = \bar\varphi(b)$ per $a, b \in X_F$ implica $(a_i - b_i)^N = 0$ per ogni $i$, quindi $a = b$. Quindi $\bar\varphi : X_F \to X_F$ è iniettiva. Per l'identità 2, la classe $\bar{c}$ di $c$ appartiene a $X_F$. Per l'identità 4, nessun $a \in X_F$ ha $\bar\varphi(a) = \bar{c}$, poiché il secondo membro sarebbe $0$ in $a$. Quindi $\bar\varphi$ è iniettiva ma non suriettiva. Questo è impossibile per un insieme finito. Quindi $\varphi$ è suriettiva.

Il viceversa non vale. L'applicazione $t \mapsto t^2 - t$ da $\mathbb{A}^1$ a $\mathbb{A}^1$ è suriettiva, poiché $k$ è algebricamente chiuso. Manda $0$ e $1$ in $0$.
:::

::: solution exr:avar-node-points
1. Il programma fornisce $2$ punti per $p = 2$ e $p - 1$ punti per $p = 3, 5, 7, 11, 13, 17, 19, 23, 29, 31$. Per la @prop:avar-node-points i punti su $\mathbb{F}_p$ sono le immagini dei valori $t \in \mathbb{F}_p$: per un punto con coordinate in $\mathbb{F}_p$ e $a \neq 0$ il valore $t = b/a$ appartiene a $\mathbb{F}_p$, e l'origine viene da $t = 1$. Solo l'origine viene da più di un valore di $t$, precisamente da $1$ e $-1$. Per $p$ dispari questi sono due valori distinti, quindi ci sono $p - 1$ punti. Per $p = 2$ coincidono e ci sono $2$ punti.
2. Per $p = 7$ ci sono $6$ punti per $c = 1, 2, 4$ e $8$ punti per $c = 3, 5, 6$. Per $p = 11$ ci sono $10$ punti per $c = 1, 3, 4, 5, 9$ e $12$ punti per $c = 2, 6, 7, 8, 10$. La regola per $p$ dispari è: $p - 1$ punti se $c$ è un quadrato in $\mathbb{F}_p$, e $p + 1$ punti se non lo è.

Per la dimostrazione sia $(a, b)$ un punto con $a \neq 0$ e $t = b/a$. Dividendo l'equazione per $a^2$ ottieni $t^2 = a + c$. Quindi $a = t^2 - c$ e $b = ta$. Viceversa, ogni $t \in \mathbb{F}_p$ con $t^2 \neq c$ determina un punto di questo tipo. L'unico punto con $a = 0$ è l'origine. Se $c$ è un quadrato non nullo, due valori di $t$ soddisfano $t^2 = c$ e ci sono $(p - 2) + 1 = p - 1$ punti. Se $c$ non è un quadrato, ci sono $p + 1$ punti.
:::

::: solution exr:avar-lean
```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  ext p
  simp [zeroLocus_span, mul_eq_zero]
```

Dopo `ext p` l'obiettivo è un enunciato su un singolo punto. Il lemma `zeroLocus_span` trasforma l'appartenenza nelle condizioni $p_0p_1 = 0$ e $p_0 = 0$ oppure $p_1 = 0$, e `mul_eq_zero` afferma che sono equivalenti. La dimostrazione funziona su ogni campo.
:::
