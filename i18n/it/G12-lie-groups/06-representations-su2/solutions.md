---
title: Soluzioni
source: content/G12-lie-groups/06-representations-su2/solutions.md
source_hash: "7cf51e76"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sutw-opening
1. La traccia è $3$, quindi la forma è $(x^2 + y^2 + z^2) + (2x^2 - y^2 - z^2 + 2xy)$.
2. La matrice è $\operatorname{diag}(1, 1, -2)$. Una rotazione mantiene la forma esattamente se lascia invariante l'auto-spazio di $-2$, cioè l'asse $z$. Si tratta delle rotazioni attorno all'asse $z$ e delle rotazioni di $180^\circ$ attorno agli assi del piano $z = 0$.
3. Sì. La retta $x^2 + y^2 - 2z^2$, lo spazio generato da $xz$ e $yz$, e lo spazio generato da $x^2 - y^2$ e $xy$ sono invarianti rispetto alle rotazioni attorno all'asse $z$.
:::

::: answer chk:sutw-representations
1. La rotazione ha autovalori $1$, $e^{i\theta}$ e $e^{-i\theta}$. Quindi $\chi_V = 1 + 2\cos\theta$ e $\chi_{V \otimes V} = (1 + 2\cos\theta)^2$.
2. A $\varphi \otimes w$ corrisponde l'applicazione lineare $A(v) = \varphi(v)w$. Questa dà un isomorfismo di $V^* \otimes W$ con lo spazio delle applicazioni lineari, perché $V$ ha dimensione finita. Il tensore $g\varphi \otimes gw$ va in $v \mapsto \varphi(g^{-1}v)gw = (gAg^{-1})(v)$.
3. Una $G$-applicazione è una matrice $2 \times 2$ di $G$-applicazioni $V \to V$. Per la @prop:sutw-schur ognuna è un numero. Quindi la dimensione è $4$.
:::

::: answer chk:sutw-irreducible
1. I $V_m$ con $m = 2l$ pari. Le dimensioni sono $2l + 1 = 1, 3, 5, \dots$
2. I pesi sono $3, 1, -1, -3$. Per l'@eq:sutw-ladder si ha $Fp_0 = \sqrt3\,p_1$ ed $Ep_1 = \sqrt3\,p_0$, quindi $EFp_0 = 3p_0$.
3. Per $m = 0$ sì. Per $m \ge 1$ no: $d(t)$ manda $z_2^m$ in $e^{imt}z_2^m$, e questo non è un polinomio reale per $t > 0$ piccolo.
:::

::: answer chk:sutw-characters
1. Per l'@eq:sutw-character-so3 si ha $\chi_4 = 1 + 2\cos\theta + 2\cos 2\theta$. I valori sono $1 + 0 - 2 = -1$, $1 - 1 - 1 = -1$ e $1 - 2 + 2 = 1$.
2. $4\cos^2 t = e^{2it} + 2 + e^{-2it}$, quindi $n_2 = 1$ e $n_0 = 2$. Per l'@eq:sutw-count ottieni $V_2 \oplus V_0$, che è anche $V_1 \otimes V_1$.
3. No. $F(d(t)) = e^{3it} + e^{-3it}$. Questa è $\chi_3 - \chi_1$ e i $\chi_m$ sono linearmente indipendenti. Un carattere non ha moltiplicità negativa.
:::

::: answer chk:sutw-clebsch-gordan
1. $V_6 \oplus V_4 \oplus V_2$ con le dimensioni $7 + 5 + 3 = 15 = 5 \cdot 3$.
2. $\Omega P = 2z_1 \cdot 2w_2 = 4z_1w_2$, quindi $T_1P = 4z_1z_2$. Ancora $\Omega(4z_1w_2) = 4$, quindi $T_2P = 4$.
3. L'ultima parte è $V_{|m-n|}$, quindi esattamente per $m = n$.
:::

::: answer chk:sutw-harmonics
1. $\frac12 \cdot 5 \cdot 6 = 15 = 9 + 5 + 1$, per $\mathcal{H}_4$, $|v|^2\mathcal{H}_2$ e $|v|^4\mathcal{H}_0$.
2. $L(x^2) = 2$ e $L|v|^2 = 6$. Quindi $x^2 = \big( x^2 - \frac13|v|^2 \big) + \frac13|v|^2$.
3. Sì, una a meno di un fattore, perché il peso $0$ compare una volta in $V_8$. È $35z^4 - 30z^2|v|^2 + 3|v|^4$. Sulla sfera questa è la funzione $f_4$ dell'@ex:sutw-sum a meno di un fattore.
:::

::: answer chk:sutw-wigner
1. Per $m = 2$ e $j = k = 1$ la radice è $1$. I termini sono $s = 0$ con $\cos^2\frac\beta2$ e $s = 1$ con $-\sin^2\frac\beta2$. La somma è $\cos\beta = P_1(\cos\beta)$.
2. Per $\beta = 0$ la matrice è la matrice unità. Per $\beta = \pi$ si ha $\cos\frac\beta2 = 0$, quindi resta solo un termine con $m - k + j = 2s$. Poiché $s \le j$ e $s \le m - k$, ciò richiede $s = j = m - k$. Quindi le voci con $j + k = m$ non sono $0$, e valgono $(-1)^k$.
3. È la traccia $\sum_j D^m_{jj}(g)$. Per $m = 4$ la traccia della matrice nell'@eq:sutw-ninety è $\frac14 - \frac12 - \frac12 - \frac12 + \frac14 = -1$, e $1 + 2\cos 90^\circ + 2\cos 180^\circ = -1$.
:::

::: answer chk:sutw-types
1. La dimensione $4$ è $V_3$, di tipo quaternionico. La dimensione $5$ è $V_4$, di tipo reale.
2. Sì. Sia $K(v, w) = (-Jw, Jv)$ su $V \oplus V$. Allora $K$ è antilineare e commuta con $G$, e $K^2(v, w) = (-J^2v, -J^2w) = (v, w)$. Come nella dimostrazione della @prop:sutw-structure, i vettori tali che $K(v, w) = (v, w)$ formano uno spazio reale invariante da $G$, e una sua base è una base di $V \oplus V$.
3. Una forma bilineare su $\mathbb{C}$ è $b(v, w) = cvw$, e $g$ la moltiplica per $e^{2ikt}$. Quindi il tipo è reale per $k = 0$ e complesso per $k \ne 0$.
:::

::: answer chk:sutw-computing
1. Per $n = 1$ si ha $x = D_{00} = 1$ e tutte e quattro le radici sono $1$. Quindi $D^1(g) = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} = g$.
2. Per l'@eq:sutw-highest si ha $\sqrt{1 \cdot 2}\,c_1 = -\sqrt{2 \cdot 1}\,c_0$ e $\sqrt{2 \cdot 1}\,c_2 = -\sqrt{1 \cdot 2}\,c_1$. Quindi $q_0 = \frac{1}{\sqrt3}(p_0 \otimes p_2 - p_1 \otimes p_1 + p_2 \otimes p_0)$.
3. Scrivi tutti i coefficienti per tutti gli $r$ in una matrice quadrata con $(a + 1)(b + 1)$ righe. Verifica che le sue righe siano ortonormali. Il numero di righe è la dimensione, quindi i vettori formano una base.
:::

::: answer chk:sutw-link-a8
1. I pesi di $V_4$ danno i fattori $e^{ik\theta}$ con $k = 2, 1, 0, -1, -2$. Ai multipli di $90^\circ$ i caratteri per $k = 2$ e $k = -2$ sono uguali. Quindi ci sono cinque parti di dimensione $1$: quella banale, quelle con $k = 1$ e $k = -1$, e quella con $k = 2$ due volte.
2. La riga è $11, 1, -1, -1$, e la media di $\chi^2$ è $\frac{1}{24}(121 + 6 + 8 + 9) = 6$. Come somma di quadrati $6$ è $4 + 1 + 1$ oppure sei volte $1$. Il gruppo ha solo $5$ classi, quindi ha $5$ rappresentazioni irriducibili. Quindi $V_{10}$ ha $2 + 1 + 1 = 4$ parti, e due di esse sono isomorfe.
3. I valori sono $13$ a $0^\circ$, $1 + 2\cos 72^\circ$ a $72^\circ$, $1 + 2\cos 144^\circ$ a $144^\circ$, e $1$ a $120^\circ$ e $180^\circ$. Poiché $\cos 72^\circ + \cos 144^\circ = -\frac12$, la media è $\frac{1}{60}(13 + 12 \cdot 1 + 20 + 15) = 1$.
:::

## Esercizi

::: solution exr:sutw-small-products
$V_2 \otimes V_2 = V_4 \oplus V_2 \oplus V_0$, e $9 = 5 + 3 + 1$. Per il secondo prodotto $V_1 \otimes V_1 = V_2 \oplus V_0$, e
$$ (V_2 \oplus V_0) \otimes V_1 = V_3 \oplus V_1 \oplus V_1 , \qquad 8 = 4 + 2 + 2 . $$
:::

::: solution exr:sutw-character-value
$\chi_3 = \sin\pi/\sin\frac\pi4 = 0$. Dai pesi $3, 1, -1, -3$ ottieni $2\cos\frac{3\pi}4 + 2\cos\frac\pi4 = -\sqrt2 + \sqrt2 = 0$. L'elemento $d(\pi/4)$ va nella rotazione di $90^\circ$.
:::

::: solution exr:sutw-descend
Esattamente i $V_m$ con $m$ pari (@thm:sutw-irreducible): l'elemento $-1$ deve agire come $1$, e agisce su $V_m$ con $(-1)^m$. Su $V_m \otimes V_n$ agisce con $(-1)^{m+n}$. Quindi $V_1 \otimes V_1 = V_2 \oplus V_0$ è una rappresentazione di $SO(3)$, mentre $V_1 \otimes V_2 = V_3 \oplus V_1$ non lo è.
:::

::: solution exr:sutw-trace
La traccia è $6$, quindi la matrice è $2I + \begin{pmatrix} 0 & 1 & 0 \\ 1 & -2 & 3 \\ 0 & 3 & 2 \end{pmatrix}$. La forma della seconda parte è $-2y^2 + 2z^2 + 2xy + 6yz$. Il suo laplaciano è $-4 + 4 = 0$, quindi appartiene a $\mathcal{H}_2$. La forma della prima parte è $2|v|^2$, che appartiene a $|v|^2\mathcal{H}_0$. Non è armonica, ma sulla sfera è la costante $2 \in \mathcal{H}_0$.
:::

::: solution exr:sutw-squares
Sia $(sP)(z, w) = P(w, z)$. Lo scambio tra $z$ e $w$ cambia il segno di $\Omega$, quindi $\Omega^r(sP) = (-1)^rs(\Omega^rP)$. Per $w = z$ ottieni $T_r(sP) = (-1)^rT_rP$. Quindi per $P$ alternante e $r$ pari, e per $P$ simmetrica e $r$ dispari, si ha $T_rP = 0$.

Quindi l'isomorfismo del @thm:sutw-clebsch-gordan manda $\operatorname{Sym}^2 V_m$ nella somma dei $V_{2m-2r}$ con $r$ pari, e $\Lambda^2 V_m$ nella somma di quelli con $r$ dispari. È surgettivo, quindi tutte e due le restrizioni sono surgettive.
:::

::: solution exr:sutw-cubic
Come nell'@ex:sutw-cubic la parte in $|v|^2\mathcal{H}_1$ è $\frac{1}{10}|v|^2Lp$. Per $p = x^2y$ si ha $Lp = 2y$, quindi $x^2y = \big( x^2y - \frac15y|v|^2 \big) + \frac15y|v|^2$. Il polinomio $xyz$ è armonico.

Una base di $\mathcal{H}_3$ è
$$ xyz , \quad x(y^2 - z^2) , \; y(z^2 - x^2) , \; z(x^2 - y^2) , \quad x^3 - \tfrac35x|v|^2 , \; y^3 - \tfrac35y|v|^2 , \; z^3 - \tfrac35z|v|^2 . $$
Tutti e sette sono armonici. I monomi di $x(y^2 - z^2)$ e $x^3 - \frac35x|v|^2$ sono $x^3$, $xy^2$ e $xz^2$, e nessun altro polinomio della elenco li contiene. Questi due sono indipendenti, e lo stesso vale per $y$ e $z$. Quindi i sette sono indipendenti e $\dim\mathcal{H}_3 = 7$. Una rotazione di $90^\circ$ attorno a un asse porta $x, y, z$ a una permutazione di $\pm x, \pm y, \pm z$. Quindi permuta l'elenco a meno di segni.
:::

::: solution exr:sutw-elastic-law
Lo spazio delle matrici simmetriche è $V_4 \oplus V_0$ (con coefficienti complessi) ed è auto-duale. I coefficienti formano
$$ \operatorname{Sym}^2(V_4 \oplus V_0) = \operatorname{Sym}^2 V_4 \oplus (V_4 \otimes V_0) \oplus \operatorname{Sym}^2 V_0 = (V_8 \oplus V_4 \oplus V_0) \oplus V_4 \oplus V_0 $$
per l'@exr:sutw-squares. Le dimensioni sono $9 + 5 + 1 + 5 + 1 = 21$. Ci sono due copie di $V_0$, quindi le forme quadratiche invarianti hanno dimensione $2$. Le forme $(\operatorname{tr} S)^2$ e $\operatorname{tr}(S^2)$ sono invarianti e sono indipendenti: solo la prima è $0$ su tutte le matriche di traccia $0$.
:::

::: solution exr:sutw-y-turn
Sia $g = r(\beta)$, $c = \cos\beta$ e $s = \sin\beta$. Allora $g$ manda $\mathbf{e}_1$ in $(c, 0, -s)$, fissa $\mathbf{e}_2$ e manda $\mathbf{e}_3$ in $(s, 0, c)$. La funzione $gz$ in $v$ vale $\langle \mathbf{e}_3, g^{-1}v \rangle = \langle g\mathbf{e}_3, v \rangle = sx + cz$. Allo stesso modo $gx = cx - sz$ e $gy = y$. Con $x = \frac{1}{\sqrt2}(p_2 - p_0)$ la colonna $k = 1$ è
$$ gp_1 = -\tfrac{s}{\sqrt2}\,p_0 + c\,p_1 + \tfrac{s}{\sqrt2}\,p_2 . $$
Da $gp_0 = -\frac{1}{\sqrt2}(cx - sz - iy)$ e $iy = \frac{1}{\sqrt2}(p_0 + p_2)$ ottieni $gp_0 = \frac{1+c}2p_0 + \frac{s}{\sqrt2}p_1 + \frac{1-c}2p_2$. La colonna $k = 2$ segue nello stesso modo da $p_2 = \frac{1}{\sqrt2}(x + iy)$. Quindi
$$ D^2(r(\beta)) = \begin{pmatrix} \frac{1+c}2 & -\frac{s}{\sqrt2} & \frac{1-c}2 \\ \frac{s}{\sqrt2} & c & -\frac{s}{\sqrt2} \\ \frac{1-c}2 & \frac{s}{\sqrt2} & \frac{1+c}2 \end{pmatrix} . $$
:::

::: solution exr:sutw-casimir-polynomials
Scrivi $x_1, x_2, x_3$ per le coordinate e $\partial_i$ per le derivate. I campi $\pm Y_k$ sono $x_i\partial_j - x_j\partial_i$ con $i < j$. La regola del prodotto dà
$$ (x_i\partial_j - x_j\partial_i)^2 = x_i^2\partial_j^2 + x_j^2\partial_i^2 - 2x_ix_j\partial_i\partial_j - x_i\partial_i - x_j\partial_j . $$
Somma i tre quadrati. I primi due termini danno $|v|^2L - \sum_i x_i^2\partial_i^2$, e gli ultimi due danno $-2\mathcal{E}$. Quindi la somma è $|v|^2L - \sum_{i,j} x_ix_j\partial_i\partial_j - 2\mathcal{E}$. Poiché $\mathcal{E}^2 = \sum_{i,j} x_ix_j\partial_i\partial_j + \mathcal{E}$, otteniamo
$$ C = \sum_k Y_k^2 = |v|^2L - \mathcal{E}^2 - \mathcal{E} . $$
Per $p \in \mathcal{H}_l$ si ha $Lp = 0$ e $\mathcal{E}p = lp$. Quindi $Cp = -(l^2 + l)p$.
:::

::: solution exr:sutw-u2
Sia $V$ irriducibile rispetto a $U(2)$. Le matrici scalari $\lambda \in U(1)$ commutano con $U(2)$, quindi agiscono come numeri (@prop:sutw-schur), e per l'@ex:sutw-circle il numero è $\lambda^n$ con $n \in \mathbb{Z}$. Ciascun $g \in U(2)$ è della forma $\lambda h$ con $\lambda^2 = \det g$ e $h \in SU(2)$. Quindi $SU(2)$ ha gli stessi sottospazi invarianti di $U(2)$, e $V \cong V_m$ come rappresentazione di $SU(2)$. L'elemento $-1$ appartiene a tutti e due i gruppi, quindi $(-1)^n = (-1)^m$.

Viceversa, per $m \ge 0$ e $k \in \mathbb{Z}$ sia $U(2)$ ad agire sui polinomi di grado $m$ con $(gp)(z) = (\det g)^k\,p(g^{-1}z)$. Questa è $V_m$ su $SU(2)$, e $\lambda$ agisce con $\lambda^{2k-m}$. Ciascun $n$ con $n \equiv m \pmod 2$ compare per un unico $k$. La coppia $(m, n)$ determina $V$, perché $g = \lambda h$. Quindi l'elenco è completo, e coppie diverse $(m, k)$ danno rappresentazioni non isomorfe.
:::

::: solution exr:sutw-catalan
L'integrale è la molteplicità di $V_0$ in $V_1^{\otimes 2n}$, quindi è la dimensione dello spazio dei vettori inarianti. Per il @thm:sutw-integration si ha
$$ \frac2\pi\int_0^\pi (2\cos t)^{2n}\sin^2 t \, dt = \frac1\pi\int_0^\pi \big( e^{it} + e^{-it} \big)^{2n}(1 - \cos 2t) \, dt . $$
In $(e^{it} + e^{-it})^{2n}$ il termine costante è $\binom{2n}n$, mentre $e^{2it}$ e $e^{-2it}$ hanno coefficiente $\binom{2n}{n-1}$. Quindi l'integrale vale $\binom{2n}n - \binom{2n}{n-1} = \binom{2n}n\big( 1 - \frac{n}{n+1} \big) = \frac{1}{n+1}\binom{2n}n$. I primi valori sono $1, 2, 5, 14, 42$ per $n = 1, \dots, 5$.

Per $t$ uniforme la media è $\binom{2n}n$. Questo è un numero diverso: è la dimensione dello spazio di peso $0$.
:::

::: solution exr:sutw-so4
*Parte 1.* Il vettore $p_i \otimes p_j$ è un autovettore di $(d(t), d(t'))$ con autovalore $e^{i(m-2i)t + i(n-2j)t'}$, dove la prima $i$ in ogni termine dell'esponente è l'unità immaginaria. Coppie diverse di indici danno funzioni diverse. Quindi uno spazio invariante $U \ne 0$ contiene qualche $p_i \otimes p_j$ e, per mezzo delle applicazioni a scala di tutti e due i fattori, contiene tutti.

Let $V$ sia irriducibile di dimensione finita. Il primo fattore $SU(2) \times 1$ ha un sottospazio irriducibile in $V$, diciamo $V_m$. Sia $W$ lo spazio delle applicazioni $A \colon V_m \to V$ che commutano con il primo fattore. Il secondo fattore agisce su $W$ con $A \mapsto hA$, poiché commuta con il primo. $W \ne 0$ contiene qualche $V_n$ irriducibile. Allora $v \otimes A \mapsto Av$ è un'applicazione $V_m \otimes V_n \to V$ che commuta con tutti e due i fattori. Non è $0$, quindi è biiettiva (@prop:sutw-schur). La coppia $(m, n)$ è unica, perché il primo fattore agisce su $V_m \otimes V_n$ come $n + 1$ copie di $V_m$, e il secondo come $m + 1$ copie di $V_n$.

*Parte 2.* Il nucleo dell'applicazione su $SO(4)$ è $\{\pm(1, 1)\}$ e $(-1, -1)$ agisce su $V_m \otimes V_n$ come $(-1)^{m+n}$. Quindi la condizione è che $m + n$ sia pari. Su $\mathbb{R}^4$, lo spazio degli quaternioni, $(p, q)$ agisce con $x \mapsto px\bar q$. Qui $(-1, 1)$ e $(1, -1)$ agiscono come $-1$. Quindi in ogni parte irriducibile di $\mathbb{C}^4$ sia $m$ sia $n$ sono dispari e la sua dimensione è almeno $4$. Quindi $\mathbb{C}^4 \cong V_1 \otimes V_1$.

*Parte 3.* Lo scambio dei due fattori di $(V_1 \otimes V_1) \otimes (V_1 \otimes V_1)$ è il prodotto $ss'$. Qui $s$ scambia i due spazi $V_1$ del primo gruppo e $s'$ quelli del secondo. Il prodotto è $-1$ esattamente quando uno tra $s$ e $s'$ vale $1$ e l'altro vale $-1$. Quindi
$$ \Lambda^2(V_1 \otimes V_1) = (\operatorname{Sym}^2 V_1 \otimes \Lambda^2 V_1) \oplus (\Lambda^2 V_1 \otimes \operatorname{Sym}^2 V_1) = (V_2 \otimes V_0) \oplus (V_0 \otimes V_2) . $$
Tutte e due le parti hanno dimensione $3$ e non sono isomorfe.
:::

::: solution exr:sutw-curvature
Le prime due regole dicono che $R$ è una forma bilineare simmetrica su $\Lambda^2\mathbb{R}^3$, che ha dimensione $3$. Queste forme hanno dimensione $6$.

La terza regola segue dalle prime due. Sia $B(x, y, z, w)$ il suo primo membro. Non cambia se si permutano ciclicamente $x, y, z$. Per $y = x$ si ha $0 + R(x, z, x, w) + R(z, x, x, w) = 0$. Quindi $B$ è alternante in $x, y, z$, ed è sufficiente prendere $x, y, z = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ e $w$ uno di essi. Per la simmetria ciclica si può porre $w = \mathbf{e}_1$. Con $R_{ijkl} = R(\mathbf{e}_i, \mathbf{e}_j, \mathbf{e}_k, \mathbf{e}_l)$ la somma è
$$ R_{1231} + R_{2311} + R_{3121} = R_{1231} + 0 + R_{2131} = 0 , $$
dove $R_{3121} = R_{2131}$ è lo scambio delle coppie, e $R_{2131} = -R_{1231}$.

Il prodotto vettoriale fornisce un isomorfismo $\Lambda^2\mathbb{R}^3 \to \mathbb{R}^3$ che commute con $SO(3)$. Quindi $R$ corrisponde a una forma quadratica su $\mathbb{R}^3$, e queste si decompongono come $1 + 5$ (@prop:sutw-five).
:::

::: solution exr:sutw-triple
La dimensione dello spazio dei vettori invarianti è la molteplicità di $V_0$. Per il @thm:sutw-clebsch-gordan $V_a \otimes V_b$ è la somma degli $V_n$ con $n = a + b, a + b - 2, \dots, |a - b|$, e $V_n \otimes V_c$ contiene $V_0$ esattamente se $n = c$, e in tal caso una sola volta. Quindi esiste un vettore invariante $v \ne 0$ esattamente se $a + b + c$ è pari e $|a - b| \le c \le a + b$, ed è unico a meno di un fattore.

Sia $[z, w] = z_1w_2 - z_2w_1$. Non cambia sotto una sostituzione comune con determinante $1$. Nel caso precedente gli esponenti in
$$ [z, w]^{(a+b-c)/2} \, [w, u]^{(b+c-a)/2} \, [u, z]^{(c+a-b)/2} $$
sono interi $\ge 0$. Il polinomio ha grado $a$ in $z$, $b$ in $w$ e $c$ in $u$. È invariante e non è $0$ come prodotto di polinomi non nulli.
:::

::: solution exr:sutw-hermite
Per il @cor:sutw-multiplicity basta confrontare i caratteri su $d(t)$, quindi contiamo i pesi. $\operatorname{Sym}^n V_m$ ha come base i prodotti $p_{i_1}p_{i_2}\cdots p_{i_n}$ con $m \ge i_1 \ge \dots \ge i_n \ge 0$. Il peso di questo prodotto è $\sum_k (m - 2i_k) = mn - 2(i_1 + \dots + i_n)$. I numeri $i_1 \ge \dots \ge i_n$ formano una partizione della loro somma $s$ con al più $n$ parti, ognuna al più $m$. Quindi il peso $mn - 2s$ compare tante volte quante sono queste partizioni.

Per $\operatorname{Sym}^m V_n$ contiamo le partizioni di $s$ con al più $m$ parti, ognuna al più $n$. Disegna una partizione come riga di celle e scambia righe e colonne. Questa è una biiezione tra i due insiemi, e $s$ resta invariante. Quindi ogni peso compare con la stessa frequenza. (Le stesse partizioni compaiono nell'@exr:sltw-partitions-in-a-box.)
:::

::: solution exr:sutw-coefficients
*L'applicazione.* Per $p \in V_M$ sia
$$ \Phi(p) = (z_1w_2 - z_2w_1)^r \, \frac{(a-r)!}{M!}\Big( w_1\frac{\partial}{\partial z_1} + w_2\frac{\partial}{\partial z_2} \Big)^{b-r}p . $$
Ha grado $a$ in $z$ e $b$ in $w$, perché $M - (b - r) + r = a$. Come nella dimostrazione della @prop:sutw-recursion è un'applicazione $G$-equivariante, e il primo fattore è invariante. La derivata nella direzione $w$ di $\ell(z)^n$ è $n\,\ell(w)\ell(z)^{n-1}$. Quindi $\Phi(\ell^M) = (z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$.

*I coefficienti.* Prendi $\ell(z) = \sigma z_2 - \tau z_1$ con parametri $\sigma, \tau$. Per l'@eq:sutw-basis
$$ \ell^M = \sum_j \binom Mj \sigma^{M-j}\tau^jz_2^{M-j}(-z_1)^j = \sum_j \sigma^{M-j}\tau^j \, \frac{M!}{\sqrt{(M-j)!\,j!}} \, p_j . $$
Espandiamo anche $\Phi(\ell^M)$. Prendi $\tau$ da $x$ fattori di $\ell(z)^{a-r}$ e da $j - x$ fattori di $\ell(w)^{b-r}$, e scriviamo
$$ (z_1w_2 - z_2w_1)^r = \sum_s \binom rs (-1)^s(-z_1)^sw_2^s \, z_2^{r-s}(-w_1)^{r-s} . $$
La potenza di $-z_1$ è $i = x + s$, e la potenza di $-w_1$ è $j - x + r - s = j + r - i = k$. Il monomio $z_2^{a-i}(-z_1)^i$ è $\sqrt{(a-i)!\,i!}\,p_i$, e lo stesso vale per $w$. Confrontiamo i coefficienti di $\sigma^{M-j}\tau^j$. Il coefficiente di $p_i \otimes p_k$ in $\Phi(p_j)$ è
$$ \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} . $$

*La norma.* $\Phi^*\Phi$ è una $G$-applicazione di $V_M$, quindi è un numero $\nu^2$, e $|\Phi(p_j)| = \nu$ per ogni $j$. Per $j = 0$ solo $s = i$ e $k = r - i$ danno un termine. Quindi
$$ \nu^2 = \frac{1}{M!}\sum_{i=0}^r \binom ri^2 (a-i)!\,i!\,(b-r+i)!\,(r-i)! = \frac{(r!)^2(a-r)!\,(b-r)!}{M!} \sum_{i=0}^r \binom{a-i}{r-i}\binom{b-r+i}{i} . $$
L'ultima somma è il coefficiente di $x^r$ in $(1 - x)^{-(a-r+1)}(1 - x)^{-(b-r+1)} = (1 - x)^{-(M+2)}$. Questo è $\binom{M+1+r}{r} = \binom{a+b-r+1}{r}$.

*La stessa base.* I vettori $\Phi(p_j)/\nu$ sono ortonormali e $F$ li trasforma come nell'@eq:sutw-ladder. Il coefficiente di $p_0 \otimes p_r$ in $\Phi(p_0)$ ha termine solo per $s = 0$, quindi è positivo. Per l'unicità di $q_0$, sono i vettori $q_j$ dell'@alg:sutw-cg-coefficient.
:::

::: solution exr:sutw-forms-table
Le forme lineari hanno pesi $2, 0, -2$. Un monomio con $i$ fattori di peso $2$ e $j$ fattori di peso $-2$ ha peso $2(i - j)$. La funzione `FormParts` del pacchetto `examples/G12/su2` le conta per $i + j \le d$ e prende le differenze dell'@eq:sutw-count. Il risultato è

| $d$ | parti $V_m$, per $m$ |
| --- | --- |
| $1$ | $2$ |
| $2$ | $0, 4$ |
| $3$ | $2, 6$ |
| $4$ | $0, 4, 8$ |
| $5$ | $2, 6, 10$ |
| $6$ | $0, 4, 8, 12$ |
| $7$ | $2, 6, 10, 14$ |
| $8$ | $0, 4, 8, 12, 16$ |
| $9$ | $2, 6, 10, 14, 18$ |
| $10$ | $0, 4, 8, 12, 16, 20$ |

Queste sono le parti $\mathcal{H}_d, |v|^2\mathcal{H}_{d-2}, \dots$ con $\mathcal{H}_l \cong V_{2l}$, ognuna una volta sola.
:::

::: solution exr:sutw-lean
Scrivi $(m + 2)t = (m + 1)t + t$ e $mt = (m + 1)t - t$. Le due formule di addizione danno la somma $2\sin((m + 1)t)\cos t$, e $\sin 2t = 2\sin t\cos t$.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  have h1 : sin ((m + 2) * t) = sin ((m + 1) * t) * cos t + cos ((m + 1) * t) * sin t := by
    rw [← sin_add]
    ring_nf
  have h2 : sin (m * t) = sin ((m + 1) * t) * cos t - cos ((m + 1) * t) * sin t := by
    rw [← sin_sub]
    ring_nf
  rw [h1, h2, sin_two_mul]
  field_simp
  ring
```
```
:::
