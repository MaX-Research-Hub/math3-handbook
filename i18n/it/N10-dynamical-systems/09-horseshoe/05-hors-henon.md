---
title: L'applicazione di Hénon
source: content/N10-dynamical-systems/09-horseshoe/05-hors-henon.md
source_hash: "ccade7d3"
translator: agent
reviewed_by: ""
---

Il ferro di cavallo della Sezione 9.1 è stato costruito a mano. Questa sezione ne trova uno in un'applicazione data da una sola formula quadratica, l'applicazione di Hénon dell'@ex:hgr-henon, e dimostra che sopravvive a piccole variazioni dell'applicazione. La dimostrazione è una contrazione su successioni e dà un algoritmo per ogni punto periodico.

## L'applicazione

::: definition def:hors-henon-map (L'applicazione di Hénon)
Per $a$ reale e $b \ne 0$, l'**applicazione di Hénon** è
$$ H(x, y) = (1 - a x^2 + y, \ b x) , \qquad H^{-1}(x, y) = \Big( \frac{y}{b}, \ x - 1 + \frac{a y^2}{b^2} \Big) . $$ {#eq:hors-henon}
:::

La formula per $H^{-1}$ si verifica con la composizione (@exr:hors-henon-inverse), quindi $H$ è un diffeomorfismo del piano. La sua derivata ha determinante $-b$ in ogni punto, quindi $H$ moltiplica le aree per $\lvert b \rvert$ e inverte l'orientamento quando $b > 0$.

Per $a > 0$ il cambio di variabili $L(x, y) = (ax, ay/b)$ dà $L \circ H = F \circ L$, con
$$ F(u, w) = (a - u^2 + b w, \ u) , \qquad F^{-1}(u, w) = \Big( w, \ \frac{u - a + w^2}{b} \Big) . $$ {#eq:hors-henon-f}
Infatti i due membri mandano $(x, y)$ in $(a - a^2 x^2 + ay, \ ax)$. Quindi $H$ e $F$ sono coniugate e lavoriamo con $F$. Un'orbita $F^k(z) = (u_k, u_{k-1})$ è la stessa cosa di una successione a due lati con
$$ u_{k+1} = a - u_k^2 + b u_{k-1} \qquad (k \in \mathbb{Z}) . $$ {#eq:hors-henon-recurrence}

## Il ferro di cavallo

Sia $\beta = 1 + \lvert b \rvert$, sia $R > 0$ soluzione di $R^2 = a + \beta R$, quindi $R = (\beta + \sqrt{\beta^2 + 4a})/2$, e sia $Q = [-R, R]^2$. Se un'intera orbita sta in $Q$, allora per l'@eq:hors-henon-recurrence
$$ u_k^2 = a - u_{k+1} + b u_{k-1} \ge a - \beta R = m^2 , \qquad m = \sqrt{a - \beta R} , $$ {#eq:hors-floor}
purché $a > \beta R$. Quindi nessuna orbita in $Q$ si avvicina alla retta $u = 0$, e il segno di $u_k$ è un codice. La @fig:hors-henon-square mostra la situazione per $a = 5$ e $b = 0.3$, dove $R = 2.97863$ e $m = 1.06197$. Lì $F(Q)$ è una striscia piegata che incontra $Q$ in due strisce orizzontali, e $F^{-1}(Q)$ incontra $Q$ in due strisce verticali, come nella @fig:hors-opening.

::: figure fig:hors-henon-square {fig=n10-hors-henon-square panels=2 width=1.0}
L'applicazione $F$ dell'@eq:hors-henon-f per $a = 5$ e $b = 0.3$, sul quadrato $Q = [-R, R]^2$ con $R = 2.97863$. (a) $Q$, tratteggiato, e la sua immagine $F(Q)$, una striscia piegata come una parabola. (b) Le strisce orizzontali $F(Q) \cap Q$ e le strisce verticali $F^{-1}(Q) \cap Q$, e i $256$ punti $z$ con $F^8(z) = z$, che stanno nei quattro incroci.
:::

::: theorem thm:hors-henon (Un ferro di cavallo nell'applicazione di Hénon)
Siano $b \ne 0$ e
$$ a > \tfrac14 (5 + 2\sqrt5)\, \beta^2 . $$ {#eq:hors-threshold}
Sia $\Lambda_F$ l'insieme dei punti $z$ con $F^k(z) \in Q$ per ogni $k \in \mathbb{Z}$. Per $z \in \Lambda_F$ sia $h(z)_k = 0$ se la prima coordinata $u_k$ di $F^k(z)$ è negativa e $h(z)_k = 1$ se è positiva. Allora $h$ è un omeomorfismo da $\Lambda_F$ su $\Sigma_2^{\mathbb{Z}}$ con $h \circ F = \sigma \circ h$, e $\Lambda_F$ è un insieme iperbolico di $F$.
:::

::: proof
Prima di tutto, l'@eq:hors-threshold è la condizione $m > \beta/2$. Il numero $a - \beta R$ cresce con $a$, poiché $dR/da = 1/(2R - \beta)$ e $R > \beta$. Per $a = \frac14 (5 + 2\sqrt5) \beta^2$ vale $\beta^2 + 4a = (1 + \sqrt5)^2 \beta^2$, quindi $R = \frac12 (2 + \sqrt5) \beta$ e $a - \beta R = \frac14 \beta^2$. Quindi $m^2 > \frac14 \beta^2$ se e solo se vale l'@eq:hors-threshold. Sia $\theta = \beta / (2m) < 1$.

Fissa $s \in \Sigma_2^{\mathbb{Z}}$, sia $\epsilon_k = -1$ se $s_k = 0$ e $\epsilon_k = 1$ se $s_k = 1$, e sia $X_s$ l'insieme delle successioni reali $u$ con $\epsilon_k u_k \in [m, R]$ per ogni $k$, con la distanza $\lVert u - u' \rVert = \sup_k \lvert u_k - u'_k \rvert$. È completo. Definisci
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1}} . $$ {#eq:hors-contraction}
Per $u \in X_s$ il numero sotto la radice sta tra $a - \beta R = m^2$ e $a + \beta R = R^2$, quindi $T_s$ manda $X_s$ in se stesso. Da $\lvert \sqrt{A} - \sqrt{B} \rvert = \lvert A - B \rvert / (\sqrt{A} + \sqrt{B}) \le \lvert A - B \rvert / (2m)$ segue $\lVert T_s(u) - T_s(u') \rVert \le \theta \lVert u - u' \rVert$. Per il @thm:cmap-banach, $T_s$ ha uno e un solo punto fisso in $X_s$.

Un punto fisso di $T_s$ in $X_s$ soddisfa l'@eq:hors-henon-recurrence, quindi è un'orbita in $Q$ con i segni $s$. Viceversa, un'orbita in $Q$ con i segni $s$ sta in $X_s$ per l'@eq:hors-floor, ed è un punto fisso di $T_s$. Quindi $h$ è una biiezione. Il codice di $F(z)$ è il codice di $z$ traslato, quindi $h \circ F = \sigma \circ h$. Ogni $u_k$ è una funzione continua di $z$ che non si annulla su $\Lambda_F$, quindi ogni $h(z)_k$ è localmente costante, e $h$ è continua. L'insieme $\Lambda_F = \bigcap_k F^{-k}(Q)$ è chiuso e limitato, quindi compatto, e $h$ è un omeomorfismo.

Per l'iperbolicità usa la @prop:hors-cones. Le derivate sono
$$ DF(u, w) = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix} , \qquad DF^{-1}(u, w) = \begin{pmatrix} 0 & 1 \\ 1/b & 2w/b \end{pmatrix} . $$
In un punto di $\Lambda_F$ i numeri $\lvert u \rvert$ e $\lvert w \rvert$ sono almeno $m$. Se $\lvert v_2 \rvert \le \lvert v_1 \rvert$, allora $DF\,v$ ha la prima coordinata di modulo almeno $(2m - \lvert b \rvert) \lvert v_1 \rvert$ e la seconda coordinata $v_1$. Se $\lvert v_1 \rvert \le \lvert v_2 \rvert$, allora $DF^{-1} v$ ha la prima coordinata $v_2$ e la seconda di modulo almeno $(2m - 1) \lvert v_2 \rvert / \lvert b \rvert$. I due fattori superano $1$ perché $2m > \beta$. Quindi (U) e (S) valgono con $\mu = \min(2m - \lvert b \rvert, (2m - 1)/\lvert b \rvert) > 1$.
:::

Il teorema e la sua soglia sono dovuti a Devaney e Nitecki [@devaney1979]. Per $a = 5$ e $b = 0.3$ la soglia dell'@eq:hors-threshold è $4.00198$, e $\theta = 0.61207$, $2m - \lvert b \rvert = 1.82395$ e $(2m - 1)/\lvert b \rvert = 3.74648$. La @fig:hors-cones mostra il cono $C^u$ e la sua immagine nel punto fisso $p_1 = (1.91329, 1.91329)$.

::: figure fig:hors-cones {fig=n10-hors-cones panels=2 width=1.0}
La verifica con i coni per $F$ con $a = 5$, $b = 0.3$. (a) Il quadrato $Q$, le strisce $m \le \lvert u \rvert \le R$ che contengono $\Lambda_F$, i $256$ punti con $F^8(z) = z$, e i punti fissi $p_0$ e $p_1$. (b) Il cono $C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$ e la sua immagine secondo $DF(p_1)$, un cono sottile attorno alla retta instabile $E^u$.
:::

## Calcolare il ferro di cavallo

La dimostrazione è un algoritmo. Un codice periodico dà una successione periodica, e $T_s$ agisce sugli $n$ numeri $u_0, \ldots, u_{n-1}$ con gli indici letti modulo $n$. La contrazione converge con tasso $\theta$, e pochi passi del metodo di Newton portano poi alla precisione completa.

::: algorithm alg:hors-periodic (Il punto periodico con un dato codice)
1. Verifica l'@eq:hors-threshold, e poni $u_k = \epsilon_k R$ per $k = 0, \ldots, n - 1$.
2. Sostituisci $u$ con $T_s(u)$ dell'@eq:hors-contraction, con indici modulo $n$, sessanta volte.
3. Fai tre passi del metodo di Newton su $G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}$, la cui matrice jacobiana ha $2 u_k$ sulla diagonale, $1$ nella posizione $(k, k + 1)$ e $-b$ in $(k, k - 1)$.
4. In uscita: l'orbita, i cui punti sono $(u_k, u_{k-1})$, e il massimo $\lvert G(u)_k \rvert$.

```go file=examples/N10/horseshoe/horseshoe.go region=periodic
u := make([]float64, n)
sign := func(k int) float64 {
    if w[k] == 0 {
        return -1
    }
    return 1
}
for k := range u {
    u[k] = sign(k) * Radius(a, b)
}
// the contraction T(u)_k = s_k sqrt(a - u_{k+1} + b u_{k-1})
for it := 0; it < 60; it++ {
    v := make([]float64, n)
    for k := range v {
        v[k] = sign(k) * math.Sqrt(a-u[(k+1)%n]+b*u[(k+n-1)%n])
    }
    u = v
}
// Newton's method on G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}
for it := 0; it < 3; it++ {
    du := newton(a, b, u)
    for k := range u {
        u[k] -= du[k]
    }
}
```
:::

Per $a = 5$ e $b = 0.3$, i codici $0$ e $1$ danno i punti fissi con $u = -2.61329$ e $u = 1.91329$, le radici di $u^2 + (1 - b) u - a = 0$. Il codice $01$ dà l'orbita di periodo $2$ con $u_0 = -1.80232$ e $u_1 = 2.50232$, e $001$ dà $(-2.65265, -1.22687, 2.69900)$. Tutti i residui sono minori di $10^{-15}$. Il programma prova tutti i $2^n$ codici e trova $2^n$ punti distinti con $F^n(z) = z$ per ogni $n \le 12$, come prevede la @prop:symb-two-sided.

Il secondo algoritmo trova lo stesso $\Lambda_F$, a meno di una tolleranza: divide $Q$ in rettangoli e segue ogni rettangolo in avanti e all'indietro.

::: algorithm alg:hors-henon (I rettangoli che sopravvivono)
1. Parti dal rettangolo $Q$.
2. Calcola le immagini di un rettangolo, $n$ volte in avanti e $n$ all'indietro, con l'aritmetica degli intervalli: usa l'@eq:hors-henon-f con ogni operazione sostituita da quella sugli intervalli. Se qualche immagine non incontra $Q$, scarta il rettangolo.
3. Registra i segni delle prime coordinate delle immagini come codice $s_{-n} \ldots s_{n-1}$, con il simbolo «?» dove un intervallo contiene $0$.
4. Se il rettangolo è più grande della tolleranza, dividilo a metà lungo il lato più lungo e torna al passo 2 per ogni metà. Fai lo stesso se il suo codice contiene un «?» e il rettangolo è più grande di un sessantaquattresimo della tolleranza. Altrimenti, in uscita: il rettangolo con il suo codice.

```go file=examples/N10/horseshoe/horseshoe.go region=boxes
var visit func(B Box)
visit = func(B Box) {
    c := make([]int, 2*n)
    for _, back := range []bool{false, true} {
        C := B
        for k := 0; k <= n; k++ {
            if k > 0 {
                C = image(a, b, C, back)
            }
            if !meets(C, r) {
                return
            }
            i := n + k
            if back {
                i = n - k
            }
            if i >= 0 && i < 2*n {
                c[i] = signOf(C.U)
            }
        }
    }
    side := math.Max(B.U.Hi-B.U.Lo, B.W.Hi-B.W.Lo)
    if side <= tol && (decided(c) || side <= tol/64) {
        out, codes = append(out, B), append(codes, c)
        return
    }
    if B.U.Hi-B.U.Lo >= B.W.Hi-B.W.Lo {
        mid := (B.U.Lo + B.U.Hi) / 2
        visit(Box{Interval{B.U.Lo, mid}, B.W})
        visit(Box{Interval{mid, B.U.Hi}, B.W})
    } else {
        mid := (B.W.Lo + B.W.Hi) / 2
        visit(Box{B.U, Interval{B.W.Lo, mid}})
        visit(Box{B.U, Interval{mid, B.W.Hi}})
    }
}
visit(Box{Interval{-r, r}, Interval{-r, r}})
```
:::

Per $a = 5$, $b = 0.3$ e la tolleranza $0.01$, il programma conserva $74847$ rettangoli per $n = 1$, con i $4$ codici di lunghezza $2$. Ne conserva $6433$ per $n = 2$ con tutti i $16$ codici, e $1755$ per $n = 3$ con tutti i $64$ codici. Nessun rettangolo resta indeciso. Il programma arrotonda al più vicino, quindi questo è un controllo numerico, non una dimostrazione; con l'arrotondamento verso l'esterno diventerebbe una dimostrazione.

## Persistenza

::: theorem thm:hors-persistence (Il ferro di cavallo persiste)
Supponi che $a$ soddisfi l'@eq:hors-threshold e sia $\varphi \colon \mathbb{R}^2 \to \mathbb{R}$ di classe $C^1$ con $\lvert \varphi \rvert \le \varepsilon$ e $\lvert \partial_u \varphi \rvert + \lvert \partial_w \varphi \rvert \le \varepsilon$ ovunque. Sia $G(u, w) = (a - u^2 + b w + \varphi(u, w), \ u)$. Se $\varepsilon$ è abbastanza piccolo, esiste un insieme compatto $\Lambda_G$ su cui $G$ è coniugata allo shift a due lati, con i segni delle prime coordinate. Quindi $G$ su $\Lambda_G$ è coniugata a $F$ su $\Lambda_F$.
:::

::: proof
Sia $R'^2 = a + \beta R' + \varepsilon$ e $m'^2 = a - \beta R' - \varepsilon$. Per $\varepsilon$ piccolo vale ancora $\varepsilon < \lvert b \rvert$ e $\theta' = (\beta + \varepsilon)/(2m') < 1$, poiché tutte e due valgono per $\varepsilon = 0$. L'applicazione $G$ è iniettiva: $G(u, w)$ dà $u$, e poi $b w + \varphi(u, w)$, che è strettamente monotona in $w$ perché $\lvert \partial_w \varphi \rvert < \lvert b \rvert$. Sia $Q' = [-R', R']^2$ e $\Lambda_G$ l'insieme dei punti le cui orbite restano in $Q'$. Ripeti la dimostrazione del @thm:hors-henon con
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1} + \varphi(u_k, u_{k-1})} . $$
Il numero sotto la radice sta in $[m'^2, R'^2]$, e la stima sulle derivate di $\varphi$ aggiunge al più $\varepsilon \lVert u - u' \rVert$ alla sua variazione, quindi $T_s$ è una contrazione con costante $\theta'$.
:::

La dimostrazione dice anche dove sono i nuovi punti. Se $u$ e $u'$ sono i punti fissi delle due applicazioni $T_s$, allora $\lVert u - u' \rVert \le \lVert T'_s(u) - T_s(u) \rVert / (1 - \theta')$, che è piccolo se lo è $\varepsilon$, quindi la coniugazione sposta ogni punto di una quantità piccola.

## L'attrattore per $a = 1.4$

Hénon scelse $a = 1.4$ e $b = 0.3$, ben sotto la soglia dell'@eq:hors-threshold, che è $4.0020$ per $b = 0.3$ [@henon1976]. Voleva un modello semplice dell'applicazione di Poincaré del sistema di Lorenz (@eq:dep-lorenz). La @fig:hors-henon-attractor mostra che cosa trovò. Diede un quadrilatero $Q$ che $H$ manda in se stesso, quindi $H^n(Q)$ è una successione di insiemi compatti annidati. Poiché $H$ moltiplica le aree per $0.3$, l'insieme $A = \bigcap_n H^n(Q)$ ha area $0$, e ogni orbita che parte da $Q$ si avvicina ad $A$. Ingrandito, $A$ sembra un insieme di Cantor di curve, il segno della piega già visto nel ferro di cavallo.

::: figure fig:hors-henon-attractor {fig=n10-hors-henon-attractor panels=2 width=1.0}
L'applicazione di Hénon per $a = 1.4$ e $b = 0.3$. (a) Il quadrilatero $Q$ di Hénon, tratteggiato, la sua immagine $H(Q)$, in ombra, e l'attrattore, disegnato con $300000$ punti di un'orbita, più scuro dove l'orbita passa più spesso. (b) Il rettangolo $[0.60, 0.66] \times [0.17, 0.195]$ ingrandita, con quattro milioni di punti: le curve sono a gruppi di una, due e tre, e il punto fisso di sella $p = (0.6314, 0.1894)$ dell'@ex:hgr-henon sta su una di queste.
:::

Le figure non dimostrano che $A$ sia caotico. Per questi valori nessuno ha dimostrato che le orbite non si assestino su un'orbita periodica di periodo così lungo che un calcolatore non lo vede. Il Capitolo 10 torna a questo attrattore con gli esponenti di Ljapunov.

::: check chk:hors-henon
1. Verifica $L \circ H = F \circ L$ nel punto $(x, y) = (1, 1)$ per $a = 2$ e $b = \frac12$.
2. Per $b = 0.3$, calcola $\beta$, la soglia dell'@eq:hors-threshold, e $R$ e $m$ per $a = 6$.
3. Perché la dimostrazione del @thm:hors-henon non vale per $a = 4$ e $b = 0.3$?
:::
