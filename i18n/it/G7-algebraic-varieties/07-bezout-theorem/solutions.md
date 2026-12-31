---
title: Soluzioni
source: content/G7-algebraic-varieties/07-bezout-theorem/solutions.md
source_hash: "7fcf7c41"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bzt-opening
1. La differenza delle equazioni è $2x - 1 = 0$. Quindi $x = \frac{1}{2}$ e $y = \pm\frac{1}{2}\sqrt{3}$. Gli altri due punti sono $[1 : i : 0]$ e $[1 : -i : 0]$.
2. Si ottiene $t^4 - s^4 = 0$, con quattro zeri distinti $[s : t]$: $t = s$, $t = -s$, $t = is$ e $t = -is$. I punti sono $[1 : 1 : 1]$, $[-1 : 1 : 1]$, $[i : -1 : 1]$ e $[-i : -1 : 1]$. Gli ultimi due non sono reali.
3. Sulla retta $y = 0$ l'equazione diventa $x^2(x - 1) = 0$, con lo zero $x = 0$ di ordine $2$. Quindi la retta incontra la curva due volte nell'origine e una volta in $(1, 0)$.
:::

::: answer chk:bzt-number
1. Su $y = x^2$ la seconda equazione diventa $x^2 - x^3 = x^2(1 - x)$. Il primo quoziente è $k[x]_{(x)}/(x^2)$, con il numero $2$. In $x = 1$ lo zero ha ordine $1$, quindi il numero è $1$.
2. Il fattore comune è $x$. Per la @prop:bzt-finite il numero è infinito esattamente nei punti $[0 : b : c]$. L'altro punto comune $[1 : 0 : 0]$ ha numero $1$.
:::

::: answer chk:bzt-rules
1. Vale $y^2 - x^3 - (y + x)(y - x) = x^2 - x^3$. Quindi il numero è $i_0(x^2(1 - x), y - x) = 2\,i_0(x, y - x) = 2\,i_0(x, y) = 2$. Le molteplicità sono $2$ e $1$, e $y = x$ non è una tangente della cuspide. Quindi il limite inferiore $2$ è raggiunto.
2. Il polinomio $x + y^2$ divide $x^3 + y^6$. Quindi per la regola 7 possiamo sostituire $g$ con $y + x^3 - (x^3 + y^6) = y(1 - y^5)$. Allora $i_0(f, g) = i_0(f, y) + i_0(f, 1 - y^5) = i_0(x, y) + 0 = 1$.
3. Esattamente quando $F$ e $G$ hanno la stessa retta tangente in $p$. Questo è il caso $m_p(F) = m_p(G) = 1$ della @prop:bzt-multiplicities.
4. Se $(f, g)\mathcal{O}$ fosse questo ideale, allora $i_0(f, g) = 3$. Ma la @prop:bzt-multiplicities dà $i_0(f, g) \ge 2 \cdot 2 = 4$.
:::

::: answer chk:bzt-theorem
1. Il numero nel nodo è $2 \cdot 2 = 4$, perché non esiste una tangente comune. Gli altri numeri sommano a $16 - 4 = 12$, quindi ci sono al più altri $12$ punti.
2. Viene usato tre volte. L'insieme dei punti comuni è finito. Nell'@eq:bzt-koszul l'equazione $PF + QG = 0$ implica che $G$ divide $P$. La parte 2 del @lem:bzt-graded richiede una retta che non passi per i punti comuni.
3. Con $y = x^2$ ottieni $R = x^4 - x^3$, di grado $4$. Il punto $[0 : 1 : 0]$ appartiene a $yz = x^2$ e a $y^2z = x^3$, quindi la @prop:bzt-resultant non si applica. Nella parte $y = 1$ le curve sono $z = x^2$ e $z = x^3$, e lì hanno numero $2$. Infatti $4 + 2 = 6$.
:::

::: answer chk:bzt-consequences
1. Il limite è $\frac{1}{2} \cdot 4 \cdot 3 = 6$. Il punto triplo vale $3$, quindi ci sono al massimo $3$ punti doppi.
2. La dimostrazione richiede $d - 1 \ne 0$ in $k$, e che l'ordine di $\varphi''$ sia $n - 2$. Questo è vero se $n(n - 1) \ne 0$ in $k$. Per $yz^3 = x^2z^2 + x^4$ in caratteristica $3$ si ha $d - 1 = 0$, e il determinante nella dimostrazione ha una colonna nulla. Quindi $h_F = 0$. Ma l'origine non è un flesso, poiché lì la tangente $y = 0$ ha numero $2$.
3. $3 \cdot 5 \cdot 3 = 45$.
:::

::: answer chk:bzt-noether
1. Sia $q \in L$ diverso dai tre punti. Una cubica $H = aF + bG$ con $(a, b) \ne (0, 0)$ si annulla in $q$ e $H \ne 0$. La retta $L$ incontra $H$ in quattro punti, quindi $H = LC$ con una conica $C$. Poiché $L$ non è una componente di $F$, contiene al più tre dei nove punti. Quindi gli altri sei non stanno su $L$ e appartengono a $C$.
2. Serve due volte. I nove punti sono distinti e alla fine $r_3 \in V(QM)$ deve implicare che $r_3$ sta su $M$.
:::

::: answer chk:bzt-degree
1. La dimensione è $1$ e il grado è $4$. Per la @prop:bzt-linear-section un piano generale incontra $X$ in $4$ punti.
2. Le rette hanno grado $1$, e la somma deve essere $1 \cdot 2$. Quindi ogni retta ha molteplicità $1$.
3. I punti appartengono agli zeri di $s^3 - t^3$. Se $\operatorname{char} k \ne 3$, ce ne sono tre. In caratteristica $3$ si ha $s^3 - t^3 = (s - t)^3$ e l'unico punto è $[1 : 1 : 1 : 1]$. Questo piano non è generale: le cubiche binarie con tre zeri distinti formano un insieme aperto non vuoto anche in caratteristica $3$.
:::

::: answer chk:bzt-computing
1. Qui $r = 2$ e $s = 3$. Il passo 6 dà $g - xf = y^2(1 - x)$, poiché i termini $x^3$ si cancellano. Ora $y$ divide due volte un polinomio, e l'altro è $-x^2$ su $y = 0$. Quindi si esegue due volte il passo 5 e $n = 4$. Resta $1 - x$, e l'output è $4$.
2. Il passo 6 sostituisce $g$ con $g - xf = x - x^2y$, e poi con $g - f = -xy(1 + x)$. Il passo 5 dà $n = 1$, e la coppia è $-(x + x^2)$, $x + xy$. Questa è di nuovo la prima coppia, a meno dell'ordine e di un segno. Quindi senza il passo 7 il programma non si fermerebbe mai. Le curve hanno la componente comune $x = 0$, ma nessun polinomio divide l'altro. Con il passo 7 restituisce $\infty$ appena $n = 5 > 2 \cdot 2$.
3. Il fattore $q$ ha tre zeri distinti in un campo con $101^3$ elementi. Quindi $R$ ha quattro zeri di ordine $1$. Sopra ognuno di questi c'è un punto comune, e le coniche hanno quattro punti comuni. Il punto sopra $x = 3$ è l'unico sulla sua retta, quindi l'applicazione di Frobenius lo fissa, e appartiene a $\mathbb{P}^2(\mathbb{F}_{101})$. Gli altri tre punti no.
:::

## Esercizi

::: solution exr:bzt-parabola-circle
Per $z = 0$ la prima equazione dà $x = 0$, e $[0 : 1 : 0]$ non appartiene alla seconda conica. Quindi tutti i punti comuni sono punti $(t, t^2)$ del piano affine. La prima conica è liscia, e $x - t_0$ è un uniformizzante in $(t_0, t_0^2)$. Quindi per la @prop:bzt-order il numero lì è l'ordine dello zero $t_0$ di $q(t) = t^4 + t^2 - 1$.

Con $u = t^2$ si ha $u^2 + u - 1$, con discriminante $5$ e termine noto $-1$. Se $\operatorname{char} k \ne 2, 5$, ci sono due valori $u \neq 0$, ognuno con due radici $t$. Quindi ci sono quattro punti con il numero $1$. In caratteristica $5$ si ha $q = (t^2 - 2)^2$, e i due punti $(t, 2)$ con $t^2 = 2$ hanno il numero $2$. In caratteristica $2$ si ha $q = (t^2 + t + 1)^2$, e di nuovo ci sono due punti con il numero $2$. La somma è $4$ in tutti i casi.
:::

::: solution exr:bzt-contact
Per l'@eq:bzt-line il primo numero è l'ordine di $-x^n$ in $0$, cioè $n$. Per il secondo, la regola 7 trasforma $y - x^n$ in $x^m - x^n = x^m(1 - x^{n - m})$. Quindi il numero è $m\,i_0(y - x^m, x) + 0 = m\,i_0(y, x) = m$.
:::

::: solution exr:bzt-quartics
Per il @thm:bzt-bezout i numeri sommano a $16$. Quindi ci sono almeno $1$ e al massimo $16$ punti comuni. Un solo punto comune c'è nel @pit:bzt-points. Sedici punti si ottengono con le quattro rette $x = a_iz$ e le quattro rette $y = a_iz$ con $a_1, \dots, a_4 \in k$ distinti. Le curve $y^4 = 0$ e $\prod_i(x - a_iz) = 0$ hanno esattamente i quattro punti comuni $[a_i : 0 : 1]$, ognuno con numero $4$.
:::

::: solution exr:bzt-veronese
Siano $z_0, \dots, z_5$ le coordinate di $\mathbb{P}^5$. Sostituisci i sei monomi di grado $2$ nelle forme di grado $m$ nei $z_i$. Il risultato è una forma di grado $2m$ in $x_0, x_1, x_2$, e ogni monomio di grado $2m$ è un prodotto di $m$ monomi di grado $2$. Quindi l'applicazione verso le forme di grado $2m$ è suriettiva. Il suo nucleo è $I(V)_m$, perché una forma si annulla su $V$ esattamente quando diventa $0$. Quindi
$$ \dim S(V)_m = \binom{2m + 2}{2} = (2m + 1)(m + 1) = 2m^2 + 3m + 1 . $$
La dimensione è $2$ e $\deg V = 2! \cdot 2 = 4$. Questo è coerente con l'@ex:mrat-veronese-degree.
:::

::: solution exr:bzt-two-cusps
Le parti di grado più basso sono $y^2$ e $-x^2$. Tutte e due le molteplicità sono $2$, e le tangenti $y = 0$ e $x = 0$ sono diverse. Quindi $i_0 = 4$ per la @prop:bzt-multiplicities.

Le forme sono $y^2z - x^3$ e $y^3 - x^2z$. Per $z = 0$ otteniamo $x = 0$ e $y = 0$, quindi nessun punto comune è all'infinito. I punti della prima curva sono $(t^2, t^3)$. Nella seconda equazione danno $t^9 - t^4 = t^4(t^5 - 1)$. Per $t \neq 0$ il punto è liscio sulla prima curva, e $t = y/x$ è una coordinata lì intorno. Quindi il numero è l'ordine dello zero di $t^5 - 1$. Se $\operatorname{char} k \ne 5$, ci sono cinque punti con numero $1$. In caratteristica $5$ si ha $t^5 - 1 = (t - 1)^5$, e l'unico altro punto è $(1, 1)$ con numero $5$. In tutti e due i casi $4 + 5 = 9$.
:::

::: solution exr:bzt-one-double-point
1. Supponi che $F = GH$ con forme di gradi $a, b \ge 1$ e $a + b = d$. In ogni punto comune di $G$ e $H$ la molteplicità di $F$ è almeno $2$. Quindi $p$ è l'unico punto comune, non ci sono fattori comuni, e $m_p(G) = m_p(H) = 1$. Per il @thm:bzt-bezout si ha $i_p(G, H) = ab \ge d - 1 \ge 2$. Quindi $G$ e $H$ hanno la stessa retta tangente $L$ in $p$ (@prop:bzt-multiplicities). Le tangenti di $F$ in $p$ sono quelle di $G$ e di $H$ (@exr:pcrv-product). Perciò $L$ è l'unica tangente di $F$ e $p$ non è un nodo. Se $p$ fosse una cuspide, allora $F|_L$ sarebbe non nulla con uno zero di ordine esattamente $3$ in $p$ (@exr:pcrv-one-tangent). Ma $F|_L = G|_L \cdot H|_L$, e ogni fattore è $0$ oppure ha uno zero di ordine almeno $2$. Quindi $p$ non è una cuspide.
2. Per $d = 2$ prendi $xy$, con un nodo in $[0 : 0 : 1]$. Per $d = 3$ prendi la conica $yz = x^2$ e la sua tangente $y = 0$. Si incontrano solo nell'origine della parte $z = 1$. Lì $y(y - x^2) = (y - \frac{1}{2}x^2)^2 - \frac{1}{4}x^4$, che è un tacnodo.
:::

::: solution exr:bzt-quartic-three
1. Supponi che la quartica irriducibile $F$ abbia quattro punti singolari. Scegli un quinto punto $q$ su $F$. Le coniche formano uno spazio proiettivo di dimensione $5$, e ogni punto è una condizione lineare. Quindi esiste una conica $Q$ per i cinque punti. Poiché $F$ è irriducibile di grado $4$, non ha fattori comuni con $Q$. Ma allora la somma dei gradi è almeno $4 \cdot 2 + 1 = 9 > 8$, in contraddizione con il @thm:bzt-bezout.
2. Sia $F = x^2y^2 + y^2z^2 + z^2x^2$. Come polinomio in $x$ è $(y^2 + z^2)x^2 + y^2z^2$. I due coefficienti non hanno fattori comuni. Quindi se $F$ fosse riducibile, avrebbe due fattori di grado $1$ in $x$. Allora $-(y^2 + z^2)y^2z^2$ sarebbe un quadrato in $k(y, z)$, e quindi anche $-(y^2 + z^2) = -(y + iz)(y - iz)$ con $i^2 = -1$. I due fattori lineari non sono proporzionali perché $\operatorname{char} k \ne 2$. Quindi non può essere un quadrato, e $F$ è irriducibile.

Le derivate sono $2x(y^2 + z^2)$, $2y(x^2 + z^2)$ e $2z(x^2 + y^2)$. Se $xyz \ne 0$, allora tutte e tre le somme sono $0$, quindi $y^2 = -z^2 = x^2$ e $x^2 + y^2 = 2x^2 \ne 0$, ed è impossibile. Se $x = 0$, allora $yz^2 = 0$ e $zy^2 = 0$, quindi $y = 0$ oppure $z = 0$. Per simmetria i punti singolari sono $[1 : 0 : 0]$, $[0 : 1 : 0]$ e $[0 : 0 : 1]$. Quindi il limite $3$ è raggiunto.
:::

::: solution exr:bzt-tangent-conic
1. Il punto $[0 : 1 : 0]$ non appartiene alla cubica. Nel punto $(t, t^2)$ della conica la cubica dà $t^6 + 1 - 2t^3 = (t^3 - 1)^2$. Esistono tre radici cubiche di $1$ e ognuna è uno zero di ordine $2$.
2. La cubica $F$ è irriducibile (@cor:bzt-smooth-irreducible). Sia $T_i$ la tangente in $p_i$ e $H = T_1T_2T_3$. Le curve $F$ e $Q$ non hanno fattori comuni e i loro unici punti comuni sono gli $p_i$, poiché $2 + 2 + 2 = 6$. Vale $i_{p_i}(F, H) \ge i_{p_i}(F, T_i) \ge 2 = i_{p_i}(F, Q)$. Quindi il @cor:bzt-noether-smooth dà $H = AF + BQ$ con $A \in k$ e $B$ una forma lineare oppure $0$. Se $B = 0$, allora $F$ dividerebbe un prodotto di tre rette. Quindi $B$ è una retta. Per le regole 7 e 6, per ogni punto $q$ si ha
$$ i_q(F, B) + i_q(F, Q) = i_q(F, BQ) = i_q(F, H) = \sum_{i = 1}^{3} i_q(F, T_i) . $$
   La somma a destra conta $2p_1 + 2p_2 + 2p_3 + r_1 + r_2 + r_3$, mentre $Q$ conta $2p_1 + 2p_2 + 2p_3$. Quindi $B$ incontra $F$ esattamente in $r_1, r_2, r_3$, con la loro molteplicità.

Per la cubica della parte 1 la retta è $x = 0$. La tangente in $(1, 1)$ è $y + z = 2x$ e incontra di nuovo la cubica in $[0 : 1 : -1]$.
:::

::: solution exr:bzt-reducible-bound
Sia $F = F_1 \cdots F_c$ con $F_i$ irriducibili di grado $d_i$, e poni $m_{p, i} = m_p(F_i)$. Allora $m_p = \sum_i m_{p, i}$, quindi
$$ \tfrac{1}{2}m_p(m_p - 1) = \sum_i \tfrac{1}{2}m_{p, i}(m_{p, i} - 1) + \sum_{i < j} m_{p, i}m_{p, j} . $$
Somma su tutti i $p$. Per la @prop:bzt-singular-bound, la @prop:bzt-multiplicities e il @thm:bzt-bezout il risultato è al più
$$ \sum_i \tfrac{1}{2}(d_i - 1)(d_i - 2) + \sum_{i < j} d_id_j . $$
Ora $\frac{1}{2}(d_i - 1)(d_i - 2) = \frac{1}{2}d_i^2 - \frac{3}{2}d_i + 1$. Con $\sum d_i = d$ il limite diventa $\frac{1}{2}d^2 - \frac{3}{2}d + c = \frac{1}{2}(d - 1)(d - 2) + c - 1$.

Poiché $c \le d$, il primo membro è al più $\frac{1}{2}(d - 1)(d - 2) + d - 1 = \frac{1}{2}d(d - 1)$. Se vale l'uguaglianza, allora $c = d$ e $F$ è un prodotto di $d$ rette distinte. Viceversa, per $d$ rette distinte $\frac{1}{2}m_p(m_p - 1)$ è il numero di coppie di rette che si incontrano in $p$. Ogni coppia si incontra in un punto, quindi la somma è $\frac{1}{2}d(d - 1)$.
:::

::: solution exr:bzt-multiplicities
1. L'applicazione è ben definita, perché $M^nf \subseteq M^{m + n}$ e $M^mg \subseteq M^{m + n}$. La sua immagine è $(I + M^{m + n})/M^{m + n}$, che è il nucleo della seconda applicazione. La seconda applicazione è suriettiva. Poiché $\dim P/M^j = \frac{1}{2}j(j + 1)$, l'ultimo spazio ha dimensione almeno
$$ \tfrac{1}{2}\bigl((m + n)(m + n + 1) - n(n + 1) - m(m + 1)\bigr) = mn , $$
   con uguaglianza esattamente quando la prima applicazione è iniettiva.
2. Sia $c$ un fattore comune di $f_m$ e $g_n$ di grado almeno $1$. Poni $a = g_n/c$ e $b = -f_m/c$. Allora $a \notin M^n$. In $af + bg$ la parte $af_m + bg_n$ è $0$, e tutti gli altri termini hanno grado almeno $m + n - \deg c + 1$. Per $\deg c = 1$ questo è $m + n$, e possiamo scegliere $c$ lineare, poiché $k$ è algebricamente chiuso. Quindi l'applicazione non è iniettiva.

Ora supponi che $f_m$ e $g_n$ non abbiano fattori comuni, e sia $af + bg \in M^{m + n}$. Supponi che $a \notin M^n$. Sia $a_i$ la parte più bassa di $a$, con $i < n$. Il termine $a_if_m \ne 0$ ha grado $i + m < m + n$. Quindi deve annullarsi: $b$ ha una parte più bassa $b_j$ con $j + n = i + m$ e $a_if_m + b_jg_n = 0$. (Se $b$ avesse termini di grado minore, allora $b_jg_n$ sarebbe l'unico termine del suo grado, che è minore di $m + n$.) Quindi $g_n$ divide $a_if_m$, e quindi $a_i$. Ma $i < n$, una contraddizione. Quindi $a \in M^n$, e nello stesso modo $b \in M^m$.

Supponi che esista una tangente comune. I polinomi con termine noto non nullo sono invertibili in $P/M^{m + n}$. Quindi $P/(I + M^{m + n})$ è un quoziente di $\mathcal{O}/I\mathcal{O}$, e $i_0(f, g) \ge \dim P/(I + M^{m + n}) > mn$. Senza tangente comune lo stesso ragionamento dà $i_0(f, g) \ge mn$.
3. Sia $P_t$ lo spazio delle forme di grado $t$, di dimensione $t + 1$ per $t \ge -1$. Per $t \ge m + n - 1$ considera l'applicazione $P_{t - m} \times P_{t - n} \to P_t$, $(a, b) \mapsto af_m + bg_n$. Il suo nucleo è formato dalle coppie $(cg_n, -cf_m)$ con $c \in P_{t - m - n}$. Quindi l'immagine ha dimensione $(t - m + 1) + (t - n + 1) - (t - m - n + 1) = t + 1$, e l'applicazione è suriettiva.

Sia $h = af_m + bg_n$ una forma di grado $t \ge m + n - 1$. Allora $h - (af + bg)$ ha solo termini di grado almeno $t + 1$. Quindi $M^t \subseteq I + M^{t + 1}$. Sia $N = (M^t\mathcal{O} + I\mathcal{O})/I\mathcal{O}$. Questo è un modulo finitamente generato con $N = MN$, quindi $N = 0$ per il lemma di Nakayama (@thm:jrad-nakayama). Con $t = m + n - 1$ ottieni $M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$. Quindi $\mathcal{O}/I\mathcal{O} = \mathcal{O}/(I + M^{m + n})\mathcal{O} = P/(I + M^{m + n})$ e per le parti 1 e 2 la sua dimensione è $mn$.

Se $p$ non appartiene a tutte e due le curve, tutti e due i membri della disuguaglianza sono $0$ e non esiste una retta tangente comune in $p$.
:::

::: solution exr:bzt-residual
Poiché $F$ e $G$ hanno solo un numero finito di punti comuni, non hanno una componente comune. Scegli un punto $q$ su $E$ che non sia uno dei $n^2$ punti. La condizione $aF(q) + bG(q) = 0$ è un'equazione lineare per $(a, b)$. Esiste quindi una forma $H = aF + bG$ con $H(q) = 0$ e $(a, b) \ne (0, 0)$. Non è identicamente nulla, perché $F$ e $G$ non sono proporzionali. Si annulla in tutti i $n^2$ punti. Quindi $E$ e $H$ hanno almeno $mn + 1$ punti comuni. Per il @thm:bzt-bezout hanno un fattore comune. Poiché $E$ è irriducibile, $H = EC$ con una forma $C \neq 0$ di grado $n - m$. Negli altri $n(n - m)$ punti $H$ è nulla mentre $E$ non lo è. Quindi $C$ è nulla in quei punti.

Per $n = 3$ e $m = 2$ questo è di nuovo il teorema di Pascal.
:::

::: solution exr:bzt-segre
Siano $z_{ij}$ le coordinate, con $z_{ij} = x_iy_j$ su $\Sigma_{a, b}$. La sostituzione manda le forme di grado $m$ negli $z_{ij}$ nei polinomi che hanno grado $m$ negli $x_i$ e grado $m$ negli $y_j$. È suriettiva: un monomio $x_{i_1} \cdots x_{i_m}y_{j_1} \cdots y_{j_m}$ è l'immagine di $z_{i_1j_1} \cdots z_{i_mj_m}$. Una forma negli $z_{ij}$ si annulla su $\Sigma_{a, b}$ esattamente quando la sua immagine è $0$, poiché $k$ è infinito. Quindi
$$ P(m) = \binom{m + a}{a}\binom{m + b}{b} , $$
con termine principale $m^{a + b}/(a!\,b!)$. Quindi la dimensione è $a + b$, e
$$ \deg \Sigma_{a, b} = \frac{(a + b)!}{a!\,b!} = \binom{a + b}{a} . $$
Per $a = 1$ e $b = n$ ottieni $n + 1$. Per $a = b = 1$ si ottiene il grado $2$ della quadrica.
:::

::: solution exr:bzt-flex-line
La cubica $F$ è irriducibile (@cor:bzt-smooth-irreducible). Sia $L$ la retta per $p$ e $q$, e sia $T_x$ la retta tangente in $x \in V(F)$. Vale $i_p(F, T_p) = 3$, quindi $T_p$ incontra $F$ solo in $p$. Lo stesso vale per $q$. Quindi $L$ non è né $T_p$ né $T_q$, e $i_p(F, L) = i_q(F, L) = 1$. Poiché la somma è $3$, esiste un terzo punto $s$ con $i_s(F, L) = 1$, diverso da $p$ e $q$.

Sia $G = L^2$ e $H = T_pT_qT_s$. I punti comuni di $F$ e $G$ sono $p$, $q$, $s$, ognuno con numero $2$. In questi punti $i(F, H) \ge 2$. Quindi per il @cor:bzt-noether-smooth $H = AF + BL^2$ con $A \in k$ e $B$ una forma lineare oppure $0$. Qui $B \ne 0$, perché $F$ non divide un prodotto di tre rette. Per le regole 6 e 7
$$ i_x(F, B) + 2\,i_x(F, L) = i_x(F, H) $$
per ogni punto $x$. In $x = p$ questo dà $i_p(F, B) \ge 3 - 2 = 1$, e nello stesso modo $i_q(F, B) \ge 1$. Quindi $B$ è la retta $L$ a meno di un fattore. In $x = s$ otteniamo $i_s(F, H) = 3$. Le rette $T_p$ e $T_q$ non passano per $s$. Quindi $i_s(F, T_s) = 3$ e $s$ è un flesso.
:::

::: solution exr:bzt-dual-degree
Per il @cor:bzt-smooth-irreducible $F$ è irriducibile. Sia $C = V(F)$ e sia $T_p$ la retta tangente in $p$. L'applicazione $\gamma : C \to \check{\mathbb{P}}^2$, $p \mapsto T_p = [F_x(p) : F_y(p) : F_z(p)]$ è un morfismo. La sua immagine è chiusa (@thm:mrat-complete), quindi è $C^*$.

*Rette con due punti di contatto.* Usiamo l'@exr:tspc-biduality. Per ogni $p \in C$ fuori da un insieme finito $E$, il punto $T_p$ è liscio su $C^*$, e lo spazio tangente di $C^*$ in quel punto è contenuto nella retta $p^\vee$ di tutte le rette per $p$. La curva $C^*$ non è un punto: altrimenti tutti i $T_p$ sarebbero un'unica retta $T$, e $C \subseteq T$. Quindi $\dim C^* = 1$, e la retta tangente a $C^*$ in $T_p$ è $p^\vee$ per $p \notin E$. Se $T_p = T_q$ con $p, q \notin E$, allora $p^\vee = q^\vee$, e $p = q$.

*Un punto generale.* La curva ha un numero finito di flessi (@cor:bzt-flexes). Sia $a \in \mathbb{P}^2$ un punto che non appartiene né a $C$ né alle tangenti nei flessi e nei punti di $E$. Questi punti $a$ formano un insieme aperto non vuoto. La forma $F_a$ è la derivata di $F$ nella direzione $a$. Non è $0$: altrimenti scegli coordinate con $a = [1 : 0 : 0]$ e $F$ dipende solo da $y$ e $z$. Allora è un prodotto di $d \ge 2$ forme lineari, ma è irriducibile. Il grado di $F_a$ è $d - 1$, quindi $F$ non la divide. Per il @thm:bzt-bezout $\sum_p i_p(F, F_a) = d(d - 1)$.

Un punto $p \in C$ è uno zero di $F_a$ esattamente quando $a \in T_p$. In tal caso scegli coordinate con $p = [0 : 0 : 1]$, $a = [1 : 0 : 0]$ e $T_p : y = 0$. Allora $F_a = F_x$. Come nella dimostrazione del @cor:bzt-flexes sia $y = \varphi(x)$ la serie di potenze di $C$ in $p$. Il suo ordine è $2$, perché $p$ non è un flesso. Su $C$ si ha $f_x = -f_y\varphi'$ con $f_y(p) \ne 0$. Quindi $i_p(F, F_a) = 1$.

*Il conteggio.* Quindi esistono esattamente $d(d - 1)$ punti $p \in C$ con $a \in T_p$. Le loro tangenti sono diverse: se $T_p = T_q$ con $p \ne q$, allora $p \in E$ oppure $q \in E$, e $a$ non sta su questa retta. Perciò la retta $a^\vee$ in $\check{\mathbb{P}}^2$ incontra $C^*$ in esattamente $d(d - 1)$ punti. Questo vale per ogni $a$ in un insieme aperto non vuoto, e per la @prop:bzt-linear-section $\deg C^*$ è il numero relativo a una retta generale. Due sottoinsiemi aperti non vuoti di $\mathbb{P}^2$ hanno un punto in comune, quindi $\deg C^* = d(d - 1)$.
:::

::: solution exr:bzt-plucker
Teniamo la notazione dell'ultima soluzione, e sia $C_0$ l'insieme dei punti lisci di $C$. Sia $\Omega = k[[x, y]]$. Se $i_p(f, g)$ è finito, allora è uguale anche a $\dim_k \Omega/(f, g)$, perché $\mathfrak{m}^N \subseteq (f, g)$ per un opportuno $N$, e $\mathcal{O}/\mathfrak{m}^N = \Omega/(x, y)^N$.

*Parte 1.* La varietà $C_X$ dell'@exr:tspc-biduality è qui una curva irriducibile e contiene l'insieme delle coppie $(p, T_p)$ con $p \in C_0$ come sottoinsieme aperto. Quindi $C^*$ è formato dalle rette $T_p$ con $p \in C_0$ e da un numero finito di altre rette. I flessi sono in numero finito: in un punto liscio la dimostrazione del @cor:bzt-flexes dà $h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$, e questo non è $0$. Altrimenti $\varphi$ sarebbe lineare e, poiché $\varphi$ ha ordine almeno $2$, sarebbe $0$. Allora la tangente sarebbe una componente.

Scegli $a$ fuori da $C$, fuori dalle rette tangenti nei flessi, dai punti di $E$ e dai punti singolari, e fuori dalle altre rette di $C^*$, che sono in numero finito. Come prima $\sum_p i_p(F, F_a) = d(d - 1)$. Un punto $p \in C_0$ compare esattamente quando $a \in T_p$, e allora il numero è $1$. Anche ogni punto singolare compare, perché lì tutte le derivate sono $0$. Calcoliamo il suo numero.

Sia $p$ l'origine e $a = [1 : 0 : 0]$, così che $F_a = F_x$ e la retta $y = 0$ per $p$ e $a$ non è una tangente in $p$. Sia $q$ la parte più bassa di $f$, di grado $2$. Contiene $x^2$ con un coefficiente diverso da $0$. Quindi $q_x$ è la parte più bassa di $f_x$, di grado $1$.

- Sia $p$ un nodo. Se $q_x$ dividesse $q$, allora da $2q = xq_x + yq_y$ seguirebbe che divide anche $yq_y$. Non essendo proporzionale a $y$, $q_y$ sarebbe un multiplo di $q_x$ e $q$ sarebbe un quadrato. Questo è falso. Quindi non esiste una tangente comune, e $i_p(F, F_a) = 2 \cdot 1 = 2$.
- Sia $p$ una cuspide. Possiamo sostituire $x$ con $x + cy$, e questo lascia invariati $a$ e la retta $y = 0$. Quindi supponi che la tangente sia $x = 0$ e che $q = x^2$. Il coefficiente $c_3$ di $y^3$ in $f$ non è $0$, perché la tangente ha uno zero di ordine esattamente $3$ (@exr:pcrv-one-tangent). La curva $f_x = 2x + \cdots$ è liscia in $p$ con tangente $x = 0$. Su questa curva $x = \psi(y)$ con una serie di potenze di ordine almeno $2$. In $f(\psi(y), y)$ il termine $c_3y^3$ ha ordine $3$, mentre tutti gli altri hanno ordine almeno $4$. Quindi $i_p(F, F_a) = 3$.

Perciò esattamente $d(d - 1) - 2\delta - 3\kappa$ punti $p \in C_0$ hanno $a \in T_p$. Le loro rette tangenti sono diverse come prima, e $a^\vee$ non contiene nessuno degli altri punti, in numero finito, di $C^*$. Per la @prop:bzt-linear-section questo numero è $\deg C^*$.

*Parte 2.* Una conica irriducibile è liscia e tutti e due i membri sono $0$. Sia $d \ge 3$. Per la parte 1 $F$ non divide $h_F$, quindi $\sum_p i_p(F, h_F) = 3d(d - 2)$. Un punto liscio ha numero $i_p(F, T_p) - 2$, per la dimostrazione del @cor:bzt-flexes. Mostriamo che un nodo ha numero $6$ e una cuspide ha numero $8$. Poni
$$ B = f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2 . $$
Per l'@eq:bzt-hessian-affine, che vale modulo $f$, si ha $i_p(F, h_F) = \dim \Omega/(f, B)$.

*Un nodo.* Siano le tangenti $y = 0$ e $x = 0$. Un nodo è formalmente equivalente a $y^2 = x^2$. Quindi $f = gh$ in $\Omega$, dove $g$ e $h$ hanno ordine $1$ e le parti più basse $y$ e $cx$ con $c \neq 0$. Per il lemma di Hensel $g$ è un'unità per $y - \varphi(x)$, e spostiamo l'unità in $h$. Poni quindi $g = y - \varphi(x)$, con $\varphi$ di ordine almeno $2$. L'ordine di $f(x, 0) = -\varphi(x)h(x, 0)$ è $3$ per ipotesi, e $h(x, 0)$ ha ordine $1$. Quindi $\varphi$ ha ordine esattamente $2$. Su $y = \varphi(x)$ si ha $f = 0$. Due derivate danno $B = -f_y^3\varphi''$, come nella dimostrazione del @cor:bzt-flexes. Qui $f_y = h$ su questo ramo, di ordine $1$, e $\varphi''$ ha ordine $0$. Quindi $\Omega/(g, B) = k[[x]]/(x^3)$ ha dimensione $3$. Poiché $B$ è simmetrica in $x$ e $y$, anche $\dim \Omega/(h, B) = 3$. La successione
$$ 0 \longrightarrow \Omega/(h, B) \xrightarrow{\ g\ } \Omega/(gh, B) \longrightarrow \Omega/(g, B) \longrightarrow 0 $$
è esatta. Infatti se $gu = \alpha gh + \beta B$, allora $\beta B = 0$ nel dominio $\Omega/(g) = k[[x]]$, dove $B \ne 0$. Quindi $\beta = g\beta'$ e $u = \alpha h + \beta'B$. Quindi il numero è $3 + 3 = 6$.

*Una cuspide.* Sia $y = 0$ la tangente. L'anello $R = \Omega/(f)$ è isomorfo a $k[[t^2, t^3]] \subset k[[t]]$, perché una cuspide è formalmente equivalente a $y^2 = x^3$. Per $b \ne 0$ in $R$ si ha $\dim R/bR = \operatorname{ord}_t(b)$. Infatti $\dim k[[t]]/bk[[t]] = \operatorname{ord}_t(b)$ e $\dim k[[t]]/R = 1 = \dim bk[[t]]/bR$. Siano $x(t)$ e $y(t)$ le immagini di $x$ e $y$. La retta $y = 0$ ha numero $3$ rispetto a $f$, e $x = 0$ ha numero $2$. Quindi $\operatorname{ord}_t y(t) = 3$ e $\operatorname{ord}_t x(t) = 2$.

Scrivi $f = cy^2 + \cdots$ con $c \ne 0$ e termini di grado almeno $3$. Quindi $f_y = 2cy + \cdots$, dove gli altri termini hanno grado almeno $2$ in $x$ e $y$, e quindi ordine almeno $4$ in $t$. Quindi $f_y$ ha ordine $3$. Poni $\sigma = y'(t)/x'(t)$, di ordine $2 - 1 = 1$. Da $f(x(t), y(t)) = 0$ ricaviamo $f_x + \sigma f_y = 0$. Deriviamo questa relazione e dividiamo per $x'$:
$$ f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy} + f_y\,\frac{\sigma'}{x'} = 0 . $$
Con $f_x = -\sigma f_y$ abbiamo $B = f_y^2(f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy}) = -f_y^3\sigma'/x'$. Il suo ordine è $9 + 0 - 1 = 8$. Quindi $i_p(F, h_F) = 8$.

*Parte 3.* Dalla parte 1 la duale $C^*$ ha grado $12$. Per il @cor:bzt-flexes la $C$ ha $24$ flessi con molteplicità, e ognuno conta una volta, perché nessuna retta ha un contatto di ordine $4$. Una tangente in un flesso ha un solo contatto, poiché $3 + 2 > 4$. Quindi le $24$ tangenti sono distinte, e $C^*$ ha $24$ cuspidi. Sia $\delta$ il numero dei suoi nodi. La curva $C^*$ è irriducibile, e la sua duale è $C$ (@exr:tspc-biduality), di grado $4$. Dalla parte 1 per $C^*$
$$ 4 = 12 \cdot 11 - 2\delta - 3 \cdot 24 . $$
Quindi $\delta = 28$. La soluzione non dimostra l'enunciato sui punti singolari di $C^*$ che la parte 3 ci permette di usare. Per le formule di Plücker vedi il Capitolo 9 del libro di Brieskorn e Knörrer [@brieskornknorrer1986].
:::

::: solution exr:bzt-cayley-bacharach
Poiché $\Gamma$ è finita, $F$ e $G$ non hanno fattori comuni. Per il @thm:bzt-bezout tutti i $de$ numeri sono uguali a $1$. Quindi $(F, G)_p$ è l'ideale massimale di $\mathcal{O}_p$ per $p \in \Gamma$, e per il @thm:bzt-noether una forma appartiene a $(F, G)$ esattamente quando si annulla su $\Gamma$.

*Parte 1.* Supponi che $H$ abbia grado $s$, si annulli su $\Gamma \setminus \{ p \}$ e che $H(p) \ne 0$. Siano $\ell_1, \ell_2$ forme lineari indipendenti che si annullano in $p$. Allora $\ell_iH$ si annulla su $\Gamma$, quindi $\ell_iH = A_iF + B_iG$ con $\deg A_i = s + 1 - d = e - 2$ oppure $A_i = 0$. Da
$$ (\ell_2A_1 - \ell_1A_2)F = (\ell_1B_2 - \ell_2B_1)G $$
si vede che $G$ divide la prima parentesi. Questa parentesi è $0$ oppure ha grado $e - 1 < e$. Quindi è $0$, e lo è anche la seconda. Perciò $\ell_1$ divide $A_1$ e $B_1$, e $H \in (F, G)$ si annulla in $p$. Questa è una contraddizione.

*Parte 2.* Sia $L$ una forma lineare senza zeri su $\Gamma$. Sia $B_m \subseteq k^\Gamma$ lo spazio delle funzioni $H/L^m$ su $\Gamma$ con $H \in S_m$. Il nucleo di $S_m \to B_m$ è $(F, G)_m$, la parte di grado $m$ dell'ideale. Quindi $\dim B_m = \dim A_m$ con $A = S/(F, G)$. Poni $D(j) = \frac{1}{2}(j + 1)(j + 2)$ e $D^+(j) = \dim S_j$, che vale $D(j)$ per $j \ge 0$ e $0$ per $j < 0$. Per l'@eq:bzt-koszul
$$ \dim B_m = D^+(m) - D^+(m - d) - D^+(m - e) + D^+(m - d - e) . $$
Per ogni intero $j$ si ha $D(-3 - j) = D(j)$ e $D(-1) = D(-2) = 0$. Quindi $D^+(j) + D^+(-3 - j) = D(j)$. I quattro argomenti per $m = s - h$ sono, nell'ordine inverso, $-3 - h$, $-3 - (h - d)$, $-3 - (h - e)$ e $-3 - (h - d - e)$. Quindi
$$ \dim B_h + \dim B_{s - h} = D(h) - D(h - d) - D(h - e) + D(h - d - e) = de , $$
per il calcolo nella dimostrazione del @lem:bzt-graded, che vale per tutti gli interi $h$.

Per $h = 0$ questo dà $\dim B_s = de - 1$. Quindi $B_s$ è il nucleo di una forma lineare $v \mapsto \sum_p \lambda_pv_p$ su $k^\Gamma$. Tutti i $\lambda_p$ sono diversi da $0$. Infatti se $\lambda_p = 0$, la funzione che vale $1$ in $p$ e $0$ negli altri punti appartiene a $B_s$, contro la parte 1. Quindi
$$ \langle u, v \rangle = \sum_{p \in \Gamma} \lambda_pu_pv_p $$
è una forma bilineare simmetrica non degenere su $k^\Gamma$. Se $u \in B_h$ e $v \in B_{s - h}$, allora $uv \in B_s$, quindi $\langle u, v \rangle = 0$. Per le dimensioni $B_{s - h}$ è tutto lo spazio ortogonale di $B_h$, e viceversa.

Il primo numero dell'esercizio è $\dim(B_h \cap k^{\Gamma''})$, dove $k^{\Gamma''}$ è lo spazio delle funzioni nulle su $\Gamma'$. Sia $W$ l'immagine di $B_{s - h}$ mediante la restrizione delle funzioni a $\Gamma''$. La sua dimensione è il numero di condizioni indipendenti che $\Gamma''$ impone alle forme di grado $s - h$. Una funzione $u \in k^{\Gamma''}$ è ortogonale a $W$ esattamente quando lo è a $B_{s - h}$, cioè quando $u \in B_h$. La forma è non degenere anche su $k^{\Gamma''}$. Quindi $\dim(B_h \cap k^{\Gamma''}) = |\Gamma''| - \dim W$.

*Parte 3.* Per $d = e = 3$ abbiamo $s = 3$. Per la parte 1 una cubica $H$ per otto punti di $\Gamma$ si annulla su $\Gamma$. Quindi $H \in (F, G)$ e $H = aF + bG$ con $a, b \in k$.

La soluzione copre solo coppie di curve con $de$ punti comuni distinti. Per i punti con molteplicità bisogna sostituire i sottoinsiemi con gli ideali, e questo si trova nell'articolo di Eisenbud, Green e Harris [@eisenbudgreenharris1996].
:::

::: solution exr:bzt-compute
In un'esecuzione con $20000$ coppie la prova del programma ha trovato questi numeri.

| Numero | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- |
| Coppie | $19789$ | $209$ | $2$ | $0$ |

*Dimostrazione.* Siano $f = y^2 + c_1$ e $g = y^2 + c_2$ le equazioni con $z = 1$, e sia $c = c_1 - c_2$. Se $c = 0$, le curve coincidono e il numero è $\infty$. Altrimenti $i_0(f, g) = i_0(f, c)$. Su un campo algebricamente chiuso $c$ è un prodotto di tre forme lineari in $x$ e $y$. Per la retta $y = 0$ il numero è l'ordine $3$ di $f(x, 0)$. Ogni altra retta per l'origine non è tangente alla cuspide, quindi il suo numero è $2$. Quindi
$$ i_0(f, g) = 6 + \mu , $$
dove $\mu$ è l'esponente della più alta potenza di $y$ che divide $c$. Se i coefficienti di $x^3$ in $c_1$ e $c_2$ sono diversi, allora $\mu = 0$. Questo è il caso per $99$ coppie su $100$, in media. Il valore $7$ richiede un'equazione tra i coefficienti, $8$ ne richiede due e $9$ ne richiede tre. Le proporzioni attese sono circa $1/100$, $1/10^4$ e $1/10^6$. Quindi $9$ è possibile, ma il programma lo troverà raramente.
:::

::: solution exr:bzt-lean
Mathlib sa che il risultante è $0$ esattamente quando un polinomio non è $0$ e i due non sono primi tra loro. Dobbiamo quindi collegare questo a un fattore comune. Se $f$ e $g$ non sono primi tra loro, il loro massimo comune divisore non è un elemento invertibile, e non è $0$ perché $f \ne 0$. Ha quindi grado positivo. Viceversa, un divisore comune di due polinomi primi tra loro è un elemento invertibile, e un elemento invertibile ha grado $0$.

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  classical
  rw [resultant_eq_zero_iff]
  constructor
  · rintro ⟨-, hn⟩
    have hu : ¬IsUnit (EuclideanDomain.gcd f g) := fun h =>
      hn (EuclideanDomain.gcd_isUnit_iff.mp h)
    have h0 : EuclideanDomain.gcd f g ≠ 0 := fun h =>
      hf (EuclideanDomain.gcd_eq_zero_iff.mp h).1
    exact ⟨_, degree_pos_of_ne_zero_of_nonunit h0 hu,
      EuclideanDomain.gcd_dvd_left f g, EuclideanDomain.gcd_dvd_right f g⟩
  · rintro ⟨h, hd, h1, h2⟩
    refine ⟨Or.inl hf, fun hc => ?_⟩
    have := degree_eq_zero_of_isUnit (hc.isUnit_of_dvd' h1 h2)
    exact hd.ne' this
```
:::
