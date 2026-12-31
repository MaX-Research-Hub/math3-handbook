---
title: Soluzioni
source: content/G7-algebraic-varieties/06-plane-curves/solutions.md
source_hash: "61475648"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pcrv-opening
1. La parte più bassa di $x^3 + y^3 - 3xy$ è $-3xy$. Per la seconda curva calcoliamo $(1 + x)^2 + (1 + y)^2 - 2 = 2x + 2y + x^2 + y^2$, quindi la parte più bassa è $2x + 2y$.
2. Si ottiene $ty = t^2x^2 + t^3x^3$, cioè $y = tx^2 + t^2x^3$. Per $t$ piccolo si vede la retta $y = 0$.
3. Su $\mathbb{C}$ si ha $x^2 + y^2 = (y - ix)(y + ix)$. Sono due rette che si incontrano nell'origine, e l'origine è il loro unico punto reale.
:::

::: answer chk:pcrv-curves
1. La forma è $x^2z(y - z)(y + z)$. La componente $x$ ha molteplicità $2$, mentre $z$, $y - z$ e $y + z$ hanno molteplicità $1$. In caratteristica $2$ la forma è $x^2z(y + z)^2$. Allora le componenti sono tre, e $x$ e $y + z$ hanno molteplicità $2$.
2. Per l'@eq:pcrv-dimension è $5 \cdot 8/2 = 20$.
3. Per $z = 0$ ottieni $x^3 + y^3 = 0$. Quindi i punti sono $[1 : -\varepsilon : 0]$ con $\varepsilon^3 = 1$, tre punti.
:::

::: answer chk:pcrv-multiplicity
1. La parte più bassa è $x^3 - xy^2 = x(x - y)(x + y)$. La molteplicità è $3$ e le rette tangenti sono $x = 0$, $y = x$ e $y = -x$. Sono distinte perché $\operatorname{char} k \ne 2$. Quindi l'origine è un punto triplo ordinario.
2. La parte più bassa di $L^3$ è il cubo dell'equazione di $L$. Quindi la molteplicità è $3$ e $L$ è l'unica retta tangente, con molteplicità $3$.
3. Poni $p = [0 : 0 : 1]$. Il polinomio $F(x, y, 1)$ non è $0$ e ha grado al più $d$, quindi la sua parte più bassa ha grado al più $d$. Vale $m_p(F) = d$ esattamente quando tutti i termini di $F(x, y, 1)$ hanno grado $d$. Questo significa che $F$ è una forma solo in $x$ e $y$, quindi è un prodotto di $d$ rette per $p$.
:::

::: answer chk:pcrv-order
1. La tangente è $y = 0$ e $x$ è un uniformizzante. Sulla parabola $y = x^2$, quindi $y$ ha ordine $2$. La funzione $y - x = x(x - 1)$ ha ordine $1$, e $y^3 - x^5 = x^5(x - 1)$ ha ordine $5$.
2. Sia $L$ la retta per i due punti tripli. Poiché $3 + 3 > 4$, $L$ è una componente per la terza parte della @prop:pcrv-lines.
3. Qui $f = y^2 - x^3$ appartiene a $\mathfrak{n}^2$, quindi la sua classe in $\mathfrak{n}/\mathfrak{n}^2$ è $0$. L'ideale massimale di $R/(f)$ ha ancora bisogno di due generatori, e $R/(f)$ non è regolare.
:::

::: answer chk:pcrv-double
1. Per $f = y^2 - x^2y - x^3$ lo zero di $f_y = 2y - x^2$ è $a = \frac{1}{2}x^2$ e $g = -x^3 - \frac{1}{4}x^4$ ha ordine $3$. Quindi il tipo è $A_2$. Per $f = y^2 - 2x^3y$ si ha $a = x^3$ e $g = -x^6$, quindi il tipo è $A_5$.
2. Nell'@eq:pcrv-normal l'unità $w$ sta davanti a $s^2y^2 - x^{n + 1}$. Senza un'unità nella definizione dovremmo anche cambiare $x$ con una radice di $w$ di ordine $n + 1$. Una radice così potrebbe non esistere se $\operatorname{char} k$ divide $n + 1$.
3. Punti formalmente equivalenti hanno lo stesso numero di rette tangenti. La curva $xy = 0$ ne ha due. In caratteristica $2$ la parte più bassa di $y^2 - x^2$ è $(y - x)^2$ e per $n \ge 2$ la parte più bassa di $y^2 - x^{n + 1}$ è $y^2$. Quindi queste curve ne hanno solo una. La dimostrazione del @lem:pcrv-square non funziona, perché la derivata di $f_y$ vale $2c = 0$ e il lemma di Hensel non si applica.
:::

::: answer chk:pcrv-hessian
1. Per $d = 2$ la matrice $H = H(F)$ è costante, e l'@eq:pcrv-euler-second dice che $\nabla F = a^{\mathsf{T}}H$ nel punto $[a]$. Se $\det H = 0$, esiste un $a \ne 0$ tale che $a^{\mathsf{T}}H = 0$. Allora $2F(a) = \nabla F \cdot a = 0$, e $[a]$ è un punto singolare. Quindi per una conica liscia $h_F$ è una costante diversa da $0$. Per il @thm:pcrv-hessian non ci sono flessi.
2. Per $F = yz^2 - x^3$ l'hessiana è $h_F = 24xz^2$. Sulla curva $x = 0$ dà $yz^2 = 0$, e $z = 0$ dà $x = 0$. Quindi $h_F = 0$ solo in $[0 : 0 : 1]$ e $[0 : 1 : 0]$. Nella parte $z = 1$ la curva è $y = x^3$, quindi $[0 : 0 : 1]$ è un punto liscio e un flesso. Nella parte $y = 1$ si ha $z^2 = x^3$, quindi $[0 : 1 : 0]$ è singolare. C'è un flesso e la curva non è liscia.
3. Un punto liscio di $F$ su $L$ ha per tangente $L$ per la @prop:pcrv-lines, quindi è un flesso e lì $h_F = 0$. Nei punti singolari di $F$ su $L$ anche l'hessiana è $0$. Quindi $h_F$ si annulla sulla retta $L$, e l'equazione di $L$ divide $h_F$.
:::

::: answer chk:pcrv-cubics
1. Serve $4 \cdot (-27) + 27b^2 \ne 0$, cioè $b \ne 2$ e $b \ne -2$.
2. Sì. Come nella dimostrazione del teorema, un punto singolare verrebbe da una radice multipla di $c(x) = x^3 + x^2 + 1$. Gli zeri di $c' = x(3x + 2)$ sono $0$ e $-\frac{2}{3}$, e $c(0) = 1$, $c(-\frac{2}{3}) = \frac{31}{27}$. Quindi non esiste una radice multipla e l'unico punto all'infinito è liscio.
3. Una cubica riducibile contiene una retta. Se contiene una retta multipla, allora il punto in cui l'altra retta la incontra è triplo, oppure la cubica è $L^3$. Quindi gli esempi non hanno componenti multiple. Sono le coniche lisce con una secante o con una tangente, e tre rette che non passano per uno stesso punto. Il primo ha due punti singolari e l'ultimo ne ha tre, quindi non si trasformano l'uno nell'altro.
:::

::: answer chk:pcrv-systems
1. Lo spazio $S_5$ ha dimensione $21$. Un punto triplo costa $6$ condizioni. Quindi $\dim W = 15$ e il sistema lineare ha dimensione $14$.
2. Sì. Ogni forma $sx^2 + ty^2$ è prodotto di due forme lineari in $x$ e $y$. Quindi ogni curva del fascio ha un punto doppio in $[0 : 0 : 1]$.
3. Qui $A = y^2$ e $B = -x^3$. Quindi $\varphi([s : t]) = [st^2 : t^3 : s^3]$. Come verifica, $t^6 \cdot s^3 = (st^2)^3$.
:::

## Esercizi

::: solution exr:pcrv-folium
Se $\operatorname{char} k \ne 3$, la parte più bassa è $-3xy$. L'origine è un punto doppio con le due rette tangenti $x = 0$ e $y = 0$, quindi è un nodo. In caratteristica $3$ l'equazione è $x^3 + y^3 = (x + y)^3 = 0$. Questa è una retta con molteplicità $3$. Quindi l'origine e tutti gli altri punti della retta sono punti tripli con l'unica retta tangente $x + y = 0$.
:::

::: solution exr:pcrv-singular-points
La forma è $F = y^2z - x^3 + x^2z$. Per $z = 0$ ottieni $x = 0$. In $[0 : 1 : 0]$ la derivata $\partial F/\partial z = y^2 + x^2$ vale $1$, quindi questo punto è liscio.

Ora sia $z = 1$. Le derivate rispetto a $x$, $y$ e $z$ sono $2x - 3x^2$, $2y$ e $y^2 + x^2$. Se $\operatorname{char} k \ne 2$, allora $y = 0$ e $y^2 + x^2 = 0$ dà $x = 0$. Se $\operatorname{char} k = 2$, allora $x^2 = 0$ e di nuovo $y = 0$. Quindi l'origine è l'unico punto singolare. La sua parte più bassa è $y^2 + x^2$. Per $\operatorname{char} k \ne 2$ questa è $(y - ix)(y + ix)$ con due rette tangenti. Per $\operatorname{char} k = 2$ è $(y + x)^2$ con una sola retta tangente.
:::

::: solution exr:pcrv-quartics
Per l'@eq:pcrv-dimension la dimensione è $4 \cdot 7/2 = 14$. Le quartiche che contengono $L$ sono i prodotti $LG$ con $G$ cubica. Lo spazio di queste forme è isomorfo a $S_3$, che ha dimensione $10$. Quindi il sistema lineare ha dimensione $9$.
:::

::: solution exr:pcrv-infinity
La forma è $y^2z^3 - x^5$. Per $z = 0$ ottieni $x = 0$, quindi $[0 : 1 : 0]$ è l'unico punto all'infinito. Nella parte $y = 1$ l'equazione è $z^3 - x^5 = 0$ con la parte più bassa $z^3$. Quindi il punto ha molteplicità $3$ e la sua unica retta tangente è la retta all'infinito $z = 0$, con molteplicità $3$.
:::

::: solution exr:pcrv-one-tangent
1. Scegli coordinate affini in cui $p$ è l'origine e $L$ è $y = 0$. Allora $f = cy^2 + (\text{termini di grado almeno } 3)$ con $c \ne 0$. Siano $a$ e $g$ come nel @lem:pcrv-square. Scrivi $f(x, y) = f(x, 0) + yb(x) + y^2(\cdots)$. Tutti i termini di $yb(x)$ hanno grado almeno $3$, quindi $b \in (x^2)$. Vale $f_y(x, 0) = b(x)$ e $f_y(x, y) = b(x) + y\,(2c + \cdots)$, quindi anche $a \in (x^2)$. Quindi
$$ g = f(x, a) = f(x, 0) + a\,b + a^2(\cdots) \in f(x, 0) + (x^4) . $$
Sia $g$ sia $f(x, 0)$ appartengono a $(x^3)$. Quindi $g$ ha ordine $3$ esattamente quando $f(x, 0)$ ha ordine $3$. La prima condizione significa tipo $A_2$ per la dimostrazione del @thm:pcrv-double-points: per $g = 0$ il punto non è una cuspide, mentre altrimenti il suo tipo è $A_n$ con $n + 1 = \operatorname{ord}(g)$. La seconda condizione è quella relativa a $F|_L$.
2. Prendi $F = y^2z(z - y) - x^4$. Come polinomio in $x$ sopra $k[y, z]$ è $-(x^4 - y^2z(z - y))$. L'elemento primo $z$ divide il termine costante ma $z^2$ non lo divide. Quindi $F$ è irriducibile per il criterio di Eisenstein. Nella parte $z = 1$ l'equazione è $y^2 - y^3 - x^4 = 0$. L'origine è un punto doppio con l'unica tangente $y = 0$, e $f(x, 0) = -x^4$ ha ordine $4$. Quindi non è una cuspide.
:::

::: solution exr:pcrv-product
1. Porta $p$ nell'origine di un pezzo affine. Siano $f = f_m + \cdots$ e $g = g_n + \cdots$ le loro equazioni con le parti di grado più basso. Allora $fg = f_mg_n + (\text{termini di grado maggiore di } m + n)$. Il prodotto $f_mg_n$ non è $0$, perché $k[x, y]$ è un dominio. Quindi $m_p(FG) = m + n$. I fattori lineari di $f_mg_n$ sono quelli di $f_m$ e quelli di $g_n$. Perciò le rette tangenti di $FG$ sono le rette tangenti di $F$ e di $G$, e le loro molteplicità si sommano.
2. Sia $F = GH$ con forme $G$ e $H$ di grado positivo. Queste sono due forme su $\mathbb{P}^2$, e $2 \le \dim \mathbb{P}^2$. Perciò hanno uno zero comune $p$ (@cor:vdim-many-equations). Allora $m_p(F) = m_p(G) + m_p(H) \ge 2$, e $F$ è singolare in $p$.
:::

::: solution exr:pcrv-invariant
Scrivi $f = f_m + f_{m + 1} + \cdots$ e $X = X_1 + X'$, $Y = Y_1 + Y'$ con $X', Y' \in M^2$, dove $M = (x, y)$. Per un monomio di grado $j$ si ha
$$ X^iY^{j - i} - X_1^iY_1^{j - i} \in M^{j + 1} , $$
poiché ogni termine dello sviluppo contiene $j$ fattori da $M$, e almeno uno di questi è $X'$ o $Y'$ in $M^2$. Quindi $f_j(X, Y)$ è $f_j(X_1, Y_1)$ a meno di un elemento di $M^{j + 1}$. Per $j > m$ tutto $f_j(X, Y)$ appartiene a $M^{m + 1}$. Mettendo insieme ottieni $f(X, Y) - f_m(X_1, Y_1) \in M^{m + 1}$.

La forma $f_m(X_1, Y_1)$ ha grado $m$ oppure è $0$. Viene da $f_m$ con una sostituzione lineare invertibile, perché $X_1$ e $Y_1$ sono linearmente indipendenti. La sostituzione inversa restituisce $f_m \ne 0$, quindi $f_m(X_1, Y_1) \ne 0$. Quindi questa è la parte più bassa di $f(X, Y)$, e l'ordine è $m$.
:::

::: solution exr:pcrv-hyperflex
La forma è $F = yz^3 - x^4$. Le derivate seconde diverse da $0$ sono $F_{xx} = -12x^2$, $F_{yz} = 3z^2$ e $F_{zz} = 6yz$. Quindi
$$ h_F = \det \begin{pmatrix} -12x^2 & 0 & 0 \\ 0 & 0 & 3z^2 \\ 0 & 3z^2 & 6yz \end{pmatrix} = 108\,x^2z^4 . $$
Per $z = 0$ l'unico punto di $F$ è $[0 : 1 : 0]$. Lì l'equazione è $z^3 = x^4$, quindi il punto è singolare. Per $z \ne 0$ la condizione è $x = 0$. Quindi l'origine è l'unico flesso. Lì $x$ è un uniformizzante. L'hessiana ha ordine $2$, e la retta tangente $y = 0$ ha ordine $4$, poiché $y = x^4$ sulla curva.
:::

::: solution exr:pcrv-node-parameter
Qui $F = z(y^2 - x^2) - x^3$, quindi $A = y^2 - x^2$ e $B = -x^3$ nell'@eq:pcrv-monoid. Questo dà
$$ \varphi([s : t]) = [\,s(t^2 - s^2) : t(t^2 - s^2) : s^3\,] . $$
Se $t = \pm s$, l'immagine è il nodo $[0 : 0 : 1]$, e nessun altro $[s : t]$ dà il nodo. Ora sia $[a : b : c]$ un altro punto della curva. Allora $(a, b) \ne (0, 0)$, e $b^2 = a^2$ darebbe $a^3 = 0$ e $a = b = 0$. Quindi $A(a, b) \ne 0$. Il punto sta sulla retta per il nodo nella direzione $(a, b)$, e questa retta contiene un solo punto della curva oltre al nodo. Quindi il punto è $\varphi([a : b])$, ed è raggiunto solo da $[a : b]$. Perciò $\varphi$ è suriettiva, e solo il nodo è raggiunto due volte.

L'applicazione e la sua inversa $[a : b : c] \mapsto [a : b]$ sono definite su $\mathbb{F}_q$. Quindi i punti su $\mathbb{F}_q$ diversi dal nodo corrispondono ai $q + 1$ punti di $\mathbb{P}^1(\mathbb{F}_q)$ diversi da $[1 : 1]$ e $[1 : -1]$. Con il nodo si ottengono $q - 1 + 1 = q$ punti.
:::

::: solution exr:pcrv-parabola
1. Sia $f = (y - x^2)^2 - x^m$ con $m = 5$ oppure $6$. Allora $f_y = 2(y - x^2)$, quindi $a = x^2$ e $g = -x^m$. Il tipo è $A_{m - 1}$, cioè $A_4$ e $A_5$.
2. Prendi $f = (y - x^2)^2 - xy^3$. Ha grado $4$ e la parte più bassa nell'origine è $y^2$. L'equazione $f_y = 2(y - x^2) - 3xy^2 = 0$ con $y = a \in (x)$ dà dapprima $a \in (x^2)$ e poi $a - x^2 = \frac{3}{2}xa^2 \in (x^5)$. Quindi
$$ g = (a - x^2)^2 - xa^3 = -x^7 + (\text{termini di grado almeno } 8) . $$
L'ordine è $7$ e il tipo è $A_6$. Nessun fattore ripetuto si annulla nell'origine, altrimenti $g$ sarebbe $0$.
:::

::: solution exr:pcrv-several
Procediamo per induzione su $r$. Per $r = 1$ l'enunciato è la seconda parte della @prop:pcrv-conditions. Sia $r \ge 2$ e sia $W' \subseteq S_d$ lo spazio delle condizioni in $p_2, \dots, p_r$. Per induzione la sua codimensione è $\sum_{i \ge 2} \frac{1}{2}m_i(m_i + 1)$. Mostriamo che $W$ ha codimensione $\frac{1}{2}m_1(m_1 + 1)$ in $W'$.

Scegli un pezzo affine con $p_1$ come origine e sia $M = (x, y) \subset k[x, y]$. Allora $W$ è il nucleo dell'applicazione lineare
$$ \rho : W' \to k[x, y]/M^{m_1} , \qquad F \mapsto F(x, y, 1) \bmod M^{m_1} . $$
Il codominio ha dimensione $\frac{1}{2}m_1(m_1 + 1)$. Quindi basta che $\rho$ sia suriettiva. Per $j \ge 2$ sia $L_j$ una retta per $p_j$ che non contiene $p_1$. Poni $G = \prod_{j \ge 2} L_j^{m_j}$, una forma di grado $s = m_2 + \cdots + m_r$ con $G(p_1) \ne 0$. Per ogni forma $H$ di grado $d - s$ il prodotto $GH$ appartiene a $W'$. Per ipotesi $d - s \ge m_1 - 1$. Quindi i polinomi $H(x, y, 1)$ sono tutti i polinomi di grado al più $d - s$ e danno tutte le classi modulo $M^{m_1}$. La classe di $G(x, y, 1)$ è un'unità in $k[x, y]/M^{m_1}$, perché il suo termine noto non è $0$. Quindi anche le classi dei prodotti $GH$ sono tutte le classi e $\rho$ è suriettiva.

Per il limite prendi due punti con $m_1 = m_2 = 2$. Il limite è $d \ge 3$, e per $d = 2$ la codimensione è $5$ e non $6$ per il @pit:pcrv-dependent.
:::

::: solution exr:pcrv-hesse
Sia $F = x^3 + y^3 + z^3 + 3\lambda xyz$. Poiché $3 \ne 0$, un punto è singolare esattamente quando
$$ x^2 = -\lambda yz , \qquad y^2 = -\lambda zx , \qquad z^2 = -\lambda xy . $$
Se una coordinata è $0$, diciamo $x = 0$, allora $y^2 = z^2 = 0$, che non è possibile. Quindi $xyz \ne 0$. Il prodotto delle tre equazioni è $(xyz)^2 = -\lambda^3(xyz)^2$, e quindi $\lambda^3 = -1$.

Viceversa, supponi $\lambda^3 = -1$. Allora $[1 : 1 : \lambda^2]$ è un punto singolare: $-\lambda \cdot \lambda^2 = 1$ e $\lambda^4 = -\lambda$. Questo dimostra l'enunciato.

Le curve del fascio sono le curve $F$ per ogni $\lambda \in k$ e la curva $xyz$, che ha tre punti singolari. Per $\lambda^3 = -1$ poni $z' = -\lambda z$. Allora $z'^3 = z^3$ e $F = x^3 + y^3 + z'^3 - 3xyz'$. Con una radice $\omega \neq 1$ di $\omega^3 = 1$ questa è
$$ (x + y + z')(x + \omega y + \omega^2z')(x + \omega^2y + \omega z') . $$
Quindi il fascio ha quattro curve singolari, e ognuna di queste è formata da tre rette che non passano per uno stesso punto. Per quest'ultima affermazione osserva che la matrice dei coefficienti dei tre fattori è una matrice di Vandermonde con determinante diverso da $0$.
:::

::: solution exr:pcrv-hermitian
Le prime derivate sono $(p + 1)x^p = x^p$, $y^p$ e $z^p$. Non hanno uno zero comune in $\mathbb{P}^2$, quindi $F$ è liscia. Le derivate di $x^p$, $y^p$, $z^p$ sono tutte uguali a $0$. Perciò $H(F) = 0$ e $h_F = 0$.

Sia $[a]$ un punto di $F$ e $[v]$ un altro punto della sua retta tangente. Così $\sum a_i^pv_i = 0$. Poiché $(a_i + tv_i)^p = a_i^p + t^pv_i^p$, si ottiene
$$ F(a + tv) = \sum_i (a_i^p + t^pv_i^p)(a_i + tv_i) = F(a) + t\sum_i a_i^pv_i + t^p\sum_i v_i^pa_i + t^{p + 1}F(v) . $$
I primi due termini sono $0$. Quindi la retta tangente ha ordine almeno $p \ge 3$ in $[a]$, oppure sta nella curva. Quindi $[a]$ è un flesso. La dimostrazione del @thm:pcrv-hessian non si applica qui, perché $d - 1 = p$ è $0$ in $k$. Per $p = 2$ un punto è un flesso solo se $\sum v_i^2a_i = 0$ oppure la retta sta nella curva.
:::

::: solution exr:pcrv-fourfold
Supponi che le origini su $f_\lambda$ e $f_\mu$ siano formalmente equivalenti, cioè $\varphi(f_\lambda) = uf_\mu$. Per la terza parte della @prop:pcrv-invariant, che vale anche per le serie formali di potenze, la parte più bassa del primo membro è $f_\lambda(X_1, Y_1)$ con forme lineari linearmente indipendenti $X_1, Y_1$. La parte più bassa del secondo membro è $u(0)f_\mu$. Quindi un'applicazione lineare invertibile trasforma le quattro rette $f_\mu = 0$ nelle quattro rette $f_\lambda = 0$.

Una retta per l'origine è un punto di $\mathbb{P}^1$. Con la coordinata $x/y$ le quattro rette di $f_\lambda$ sono $0, \infty, 1, \lambda$. Esiste quindi un cambio di coordinate $T$ di $\mathbb{P}^1$ che trasforma $\{0, \infty, 1, \mu\}$ in $\{0, \infty, 1, \lambda\}$. Ci sono $24$ ordini possibili per le immagini di $0, \infty, 1, \mu$. Le immagini di $0, \infty, 1$ determinano $T$ (@prop:pvar-frames), e allora $\mu$ è la controimmagine del quarto punto. Quindi ci sono al massimo $24$ valori di $\mu$. Poiché $k$ è infinito, ci sono infinite classi.

Per i punti tripli ordinari, le tre rette tangenti sono tre punti di $\mathbb{P}^1$. Per la @prop:pvar-frames tutte le terne di punti distinti sono equivalenti. Quindi la parte più bassa non dà nessun numero che le distingua.
:::

::: solution exr:pcrv-bitangents
Dimostriamo l'enunciato per $F = x^4 + y^4 + z^4$ completamente. Per tutte le quartiche lisce in caratteristica $0$ il numero $28$ è dovuto a Plücker [@plucker1839], e noi non lo dimostriamo qui.

Poiché $4 \ne 0$, $F$ è liscia. Una retta è data da $ux + vy + wz = 0$. Osserva anzitutto che $x^4 + ey^4$ con $e \ne 0$ non è il quadrato di una forma, perché ha quattro fattori lineari distinti.

*Rette con $uvw = 0$.* Per simmetria supponi $w = 0$. Se inoltre $u = 0$ oppure $v = 0$, la retta è $y = 0$ oppure $x = 0$, e $F$ si restringe a $x^4 + z^4$ oppure $y^4 + z^4$, che non è un quadrato. Altrimenti la retta è $y = ax$ con $a \ne 0$, e $F|_L = (1 + a^4)x^4 + z^4$. Questa è un quadrato esattamente quando $a^4 = -1$. Allora $F|_L = z^4$, quindi la retta ha contatto di ordine $4$ nell'unico punto con $z = 0$. Otteniamo $4$ rette e, insieme ai casi $u = 0$ e $v = 0$, in totale $12$ rette.

*Rette con $uvw \ne 0$.* La retta è $z = ax + by$ con $ab \ne 0$, e
$$ F|_L = (1 + a^4)x^4 + 4a^3b\,x^3y + 6a^2b^2\,x^2y^2 + 4ab^3\,xy^3 + (1 + b^4)y^4 . $$
Sia questa $(\alpha x^2 + \beta xy + \gamma y^2)^2$. Confrontando i coefficienti si ottiene
$$ \alpha^2 = 1 + a^4 , \quad \alpha\beta = 2a^3b , \quad \beta^2 + 2\alpha\gamma = 6a^2b^2 , \quad \beta\gamma = 2ab^3 , \quad \gamma^2 = 1 + b^4 . $$
Quindi $\alpha, \beta, \gamma$ non sono $0$, e $\alpha/\gamma = a^2/b^2$. Scrivi $\alpha = \delta a^2$ e $\gamma = \delta b^2$ con $\delta \ne 0$. Allora $\beta = 2ab/\delta$, e la terza equazione diventa $4/\delta^2 + 2\delta^2 = 6$, cioè
$$ (\delta^2 - 1)(\delta^2 - 2) = 0 . $$
Se $\delta^2 = 1$, allora $\alpha^2 = a^4$, in contraddizione con $\alpha^2 = 1 + a^4$. Quindi $\delta^2 = 2$, e $2a^4 = 1 + a^4$ dà $a^4 = 1$. Allo stesso modo $b^4 = 1$. Viceversa, per $a^4 = b^4 = 1$ e $\delta^2 = 2$ tutte e cinque le equazioni sono soddisfatte. Sono $16$ rette.

Per queste rette $\beta = 2ab/\delta = \delta ab$, e la forma quadratica è $\delta(a^2x^2 + abxy + b^2y^2)$. Il suo discriminante è $\delta^2(a^2b^2 - 4a^2b^2) = -6a^2b^2$. Non è $0$ poiché $\operatorname{char} k \ne 2, 3$. Quindi queste rette hanno due punti di contatto.

In tutto ci sono $12 + 16 = 28$ bitangenti, e $12$ di queste hanno un solo punto di contatto.
:::

::: solution exr:pcrv-harnack
La dimostrazione che segue è completa, tranne per i due fatti di topologia dell'esercizio. Il limite è dovuto a Harnack [@harnack1876].

*Passo 1: un limite per gli ordini.* Su $\mathbb{C}$ sia $F$ la curva liscia e $G$ una forma di grado $e$ che $F$ non divide. Per l'@exr:pcrv-product $F$ è irriducibile. Quindi $F$ e $G$ hanno solo un numero finito di punti comuni e dopo un cambio di coordinate nessuno di questi ha $z = 0$. Siano $f$ e $g$ le deomogeneizzazioni e $B = \mathbb{C}[x, y]/(f, g)$. Poni $S_n = 0$ per $n < 0$. Per $n \ge d + e$ il nucleo di
$$ S_{n - d} \oplus S_{n - e} \to S_n , \qquad (P, Q) \mapsto PF + QG $$
è formato dalle coppie $(RG, -RF)$ con $R \in S_{n - d - e}$, perché $F$ e $G$ non hanno fattori comuni. Quindi il suo conucleo ha dimensione $\dim S_n - \dim S_{n - d} - \dim S_{n - e} + \dim S_{n - d - e} = de$. I polinomi di grado al più $n$ sono le deomogeneizzazioni delle forme in $S_n$. Quindi la loro immagine in $B$ ha dimensione al più $de$. Questo vale per ogni $n$ sufficientemente grande, quindi $\dim B \le de$.

L'anello $B$ ha dimensione finita, quindi è il prodotto delle sue localizzazioni negli zeri comuni $p$. Per la @prop:pcrv-local-ring la localizzazione in $p$ è $\mathcal{O}_{C, p}/(g)$. Ha dimensione $\operatorname{ord}_p(G)$, poiché $\mathcal{O}_{C, p}$ è un anello di valutazione discreta con campo residuo $\mathbb{C}$. Quindi
$$ \sum_p \operatorname{ord}_p(G) = \dim B \le de . $$

*Passo 2: parità.* Sia $O$ una componente della curva reale. Diciamo che $O$ è un ovale se si solleva a una curva chiusa $\widetilde{O}$ su $S^2$. Sia $G$ una forma reale che $F$ non divide. Affermiamo che la somma di $\operatorname{ord}_p(G)$ sui punti $p \in O$ è pari se $O$ è un ovale.

Vicino a un punto $p \in O$ scegli una retta reale $\ell$ per $p$ che non sia la tangente. Per il teorema delle funzioni implicite la curva reale ha vicino a $p$ una parametrizzazione analitica reale $\gamma(t)$ in un pezzo affine, con $\gamma(0) = p$ e $\gamma'(0) \ne 0$. La parte lineare di $f$ in $p$ si annulla su $\gamma'(0)$, perché $f(\gamma(t)) = 0$. Quindi $\gamma'(0)$ è la direzione della retta tangente, e $\ell(\gamma(t))$ ha uno zero semplice in $t = 0$. La funzione $\ell$ è un uniformizzante, quindi $g = u\ell^r$ con $r = \operatorname{ord}_p(G)$ e $u(p) \ne 0$. Quindi $g(\gamma(t))$ ha uno zero di ordine esattamente $r$ in $t = 0$. Quindi $G$ cambia segno su $\widetilde{O}$ in $p$ se e solo se $r$ è dispari. Su una curva chiusa il numero di cambi di segno di una funzione continua con un numero finito di zeri è pari. Il sollevamento manda $\widetilde{O}$ su $O$ in modo biiettivo. Quindi il numero dei punti $p \in O$ di ordine dispari è pari, e l'affermazione è dimostrata.

*Passo 3: il limite.* Sia $c = \frac{1}{2}(d - 1)(d - 2)$ e supponi che ci siano almeno $c + 2$ componenti. Componenti diverse non si intersecano. Quindi per il secondo fatto al più una di queste non è un ovale. Scegli gli ovali $O_1, \dots, O_{c + 1}$ e un'altra componente $O'$. Scegli un punto su ogni $O_i$ e $d - 3$ punti su $O'$. Il numero di questi punti è
$$ c + 1 + d - 3 = \tfrac{1}{2}d(d - 1) - 1 = \dim S_{d - 2} - 1 . $$
Ogni punto reale dà una condizione lineare a coefficienti reali. Quindi esiste una forma reale $G \ne 0$ di grado $d - 2$ che si annulla in tutti questi punti. Poiché $d - 2 < d$, la forma $F$ non divide $G$. Su ogni ovale $O_i$ la somma degli ordini è pari e non è $0$, quindi è almeno $2$. Con i punti su $O'$ si ottiene
$$ \sum_p \operatorname{ord}_p(G) \ge 2(c + 1) + (d - 3) = d(d - 2) + 1 . $$
Questo contraddice il limite $de$ del passo 1 con $e = d - 2$. Quindi ci sono al più $c + 1$ componenti.
:::

::: solution exr:pcrv-compute
Un punto singolare di $y^2 = f(x)$ è un punto $(r, 0)$ con $r$ radice multipla di $f$, poiché $2 \neq 0$ in $\mathbb{F}_7$. Porta $r$ a $0$. Allora $a = 0$ e $g = -f$ nel @lem:pcrv-square. Quindi il tipo è $A_{m - 1}$, dove $m \ge 2$ è la molteplicità della radice. Il programma trova gli stessi tipi e il numero di coppie è questo.

| Tipo | $A_1$ | $A_2$ | $A_3$ | $A_4$ | $A_5$ |
| --- | --- | --- | --- | --- | --- |
| Numero di coppie | $14406$ | $2058$ | $294$ | $42$ | $7$ |

Per la formula scrivi $f = (x - r)^mh$ con un $h$ monico di grado $6 - m$ e $h(r) \ne 0$. Ci sono $7$ scelte per $r$. Per $m < 6$ i valori $h(r)$ dei $7^{6 - m}$ polinomi monici $h$ sono distribuiti uniformemente, perché il termine costante è libero. Quindi $6 \cdot 7^{5 - m}$ di questi hanno $h(r) \ne 0$. Questo dà $7 \cdot 6 \cdot 7^{5 - m} = 6 \cdot 7^{6 - m}$ coppie per il tipo $A_{m - 1}$. Per $m = 6$ si ha $h = 1$ e $7$ coppie.
:::

::: solution exr:pcrv-lean
Un polinomio monico di grado $2$ o $3$ su un dominio è irriducibile se e solo se non ha radici. Una radice $g \in k[x]$ soddisferebbe $g^2 = x^3$, e allora $2\deg g = 3$.

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  have hm : (X ^ 2 - C (X ^ 3) : k[X][X]).Monic :=
    monic_X_pow_sub_C _ two_ne_zero
  have hd : (X ^ 2 - C (X ^ 3) : k[X][X]).natDegree = 2 :=
    natDegree_X_pow_sub_C _
  rw [hm.irreducible_iff_roots_eq_zero_of_degree_le_three hd.ge (by omega)]
  refine Multiset.eq_zero_of_forall_notMem fun g hg => ?_
  have h : g ^ 2 = X ^ 3 := by
    simpa [IsRoot, sub_eq_zero] using isRoot_of_mem_roots hg
  have h2 := congrArg natDegree h
  rw [natDegree_pow, natDegree_X_pow] at h2
  omega
```
:::
