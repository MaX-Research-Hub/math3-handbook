---
title: Risposte e soluzioni
source: content/G12-lie-groups/01-lie-groups-and-algebras/solutions.md
source_hash: "628928c2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gliea-opening
1. $R_x(\pi)$ e $R_y(\pi)$ sono le matrici diagonali $(1, -1, -1)$ e $(-1, 1, -1)$. Commutano, e ognuna è l'inversa di se stessa. Quindi $P(\pi) = I$. La formula dà $4\arcsin 1 = 2\pi$, un giro completo, che è anch'esso $I$.
2. $\sin^2 30^\circ = \frac14$, e $4\arcsin\frac14 = 57.9^\circ$.
3. Serve $\sin^2\frac t2 \le \sin 0.25^\circ = 0.004363$, quindi $\sin\frac t2 \le 0.06606$ e $t \le 7.57^\circ$.
:::

::: answer chk:gliea-classical
1. $A^{\mathsf{T}}A = I$ dice che $\sum_k a_{kj}^2 = 1$, e i quadrati di numeri complessi possono annullarsi. Per esempio $\cosh^2 t + (-i\sinh t)^2 = 1$ per ogni $t$.
2. $X \in \mathbb{H}$ con $\bar X = -X$, quindi $X = xi + yj + zk$. Le matrici complesse di questi $X$ date dall'@eq:gliea-quaternionic sono quelle antihermitiane di traccia $0$, cioè $\mathfrak{su}(2)$.
3. $SU(2, 1)$ ha $m = 3$, quindi la dimensione è $8$. $Sp(4, \mathbb{R})$ ha $n = 2$, quindi la dimensione è $10$.
:::

::: answer chk:gliea-components
1. Due. Per la @prop:gliea-connected $SO(3)$ è connesso, e le matrici con determinante $-1$ formano la classe laterale $-SO(3)$. Solo $SO(3)$ contiene $I$, quindi è il sottogruppo.
2. $\mathbb{R}^\times$ non è connesso. Il sottogruppo aperto contiene la componente dell'identità, e qui coincide con essa.
3. Non ce ne sono. Un sottogruppo finito è discreto, quindi per la parte 3 della @prop:gliea-components è contenuto in $Z(G) = \{e\}$.
:::

::: answer chk:gliea-functor
1. Il nucleo è $2\pi\mathbb{Z}$, di dimensione $0$. Il rango è $1$, e $1 - 1 = 0$.
2. No. Per la parte 3 della @prop:gliea-constant-rank il suo differenziale sarebbe un'applicazione lineare iniettiva da uno spazio di dimensione $3$ a uno di dimensione $2$.
3. $\mathbb{R}^2$ e $\mathbb{R} \times U(1)$.
:::

::: answer chk:gliea-semidirect
1. $(b, R)^{-1} = (-R^{-1}b, R^{-1})$, poiché $(b, R)(-R^{-1}b, R^{-1}) = (b - b, I)$.
2. I prodotti coincidono esattamente se $\alpha_h(n') = n'$ per ogni $h$ e $n'$, quindi solo per l'azione banale.
3. $\delta(A)b' = Ab'$, quindi la parentesi è $(Ab' - A'b, \, AA' - A'A)$.
:::

::: answer chk:gliea-adjoint
1. Poni $a = e^{tx'}$ e sia $b$ tale che la sua derivata sia $y'$ in $t = 0$. La derivata di $(x, ay - bx)$ è $(0, x'y - y'x)$. Questo è $\operatorname{ad}(x', y')(x, y)$. Scambia i nomi dei due vettori.
2. $\operatorname{Ad}(\exp X)X = e^{\operatorname{ad}X}X = X + [X, X] + \cdots = X$. Inoltre $\exp X$ commuta con $\exp tX$.
3. $SU(2)$ è connesso, quindi il nucleo è il centro $\{I, -I\}$ (@ex:gliea-center-sun).
:::

::: answer chk:gliea-complex
1. No. È un sottospazio complesso, quindi $\mathfrak{g} \cap i\mathfrak{g} = \mathfrak{g} \ne 0$ e la somma non è diretta.
2. $i\mathbb{R}$. Ogni retta reale per $0$ in $\mathbb{C}$ è una forma reale, quindi ce ne sono infinite. Ognuna è un'algebra di Lie abeliana di dimensione $1$, quindi a meno di isomorfismo ce n'è una sola.
3. $\operatorname{Ad}(G)$ non è limitato. Per $H$ con diagonale $(1, -1)$ l'applicazione $\operatorname{Ad}(\exp tH)$ ha autovalore $e^{2t}$.
:::

::: answer chk:gliea-computing
1. La forma è $x_1x_1'$. $A$ la conserva esattamente quando la prima riga di $A$ è $(1, 0)$ oppure $(-1, 0)$. La seconda riga è libera con un ultimo elemento diverso da $0$. La dimensione è $2$.
2. $Sp(5)$ agisce su $\mathbb{R}^{20}$. Ci sono $400$ incognite e quattro forme danno $4 \cdot 400 = 1600$ equazioni.
3. No. Fai agire $\mathbb{R}$ su $\mathbb{R}^2$ con la matrice $A$ di diagonale $(1, \lambda)$, $0 < \lambda \le 1$. L'algebra $\mathbb{R}^2 \rtimes \mathbb{R}$ ha centro $0$ e segnatura $(1, 0)$, poiché $\kappa$ del generatore di $\mathbb{R}$ è $1 + \lambda^2$. Valori diversi di $\lambda$ danno algebre diverse per l'@exr:gliea-bianchi.
:::

## Esercizi

::: solution exr:gliea-dims
$\dim U(2) = 4$, $\dim SU(4) = 16 - 1 = 15$, $\dim Sp(3) = 3 \cdot 7 = 21$ e $\dim SO(7) = 7 \cdot 6/2 = 21$. I gruppi $Sp(3)$ e $SO(7)$ non sono isomorfi. $Sp(3)$ contiene $-I \ne I$, e $-I$ è nel suo centro. Un elemento $A$ del centro di $SO(7)$ commuta con le matrici diagonali in $SO(7)$ che hanno esattamente due elementi uguali a $-1$. Per $j \ne k$ il piano generato da $e_j$ ed $e_k$ è lo spazio dove una di queste matrici è $-1$, quindi $A$ lo conserva. Due piani di questo tipo si incontrano nella retta generata da $e_j$, quindi $A$ è diagonale. $A$ commuta con le rotazioni di un quarto di giro in questi piani, quindi $A = \pm I$, e $\det A = 1$ dà $A = I$. (Il Capitolo 10 mostra che anche le algebre di Lie sono diverse.)
:::

::: solution exr:gliea-plane-motions
Per la Sezione 1.5 ogni isometria è $x \mapsto Rx + b$ con $R \in O(2)$, quindi $E(2)$ è la varietà $\mathbb{R}^2 \times O(2)$. La circonferenza $SO(2)$ e la sua classe laterale $O(2) \setminus SO(2)$ sono connesse e aperte, quindi $E(2)$ ha due componenti: $\mathbb{R}^2 \times SO(2)$ e $\mathbb{R}^2 \times (O(2) \setminus SO(2))$. La prima è formata dalle traslazioni e dalle rotazioni attorno a tutti i punti. La seconda è formata dalle riflessioni e dalle glissosimmetrie, cioè dalle applicazioni che invertono l'orientamento.
:::

::: solution exr:gliea-affine
Sia $X = xv_1 + yv_2$. Per $k \ge 1$ la matrice $X^k$ ha prima riga $(x^k, x^{k-1}y)$ e seconda riga $0$. Quindi per $x \ne 0$
$$ \exp X = \Big( e^x, \, \frac{e^x - 1}{x} y \Big) , $$
e $\exp X = (1, y)$ per $x = 0$. Per l'@ex:gliea-ad-affine, $\operatorname{Ad}(a, b)$ ha matrice $\begin{pmatrix} 1 & 0 \\ -b & a \end{pmatrix}$ nella base $v_1, v_2$, e $\operatorname{ad} X$ ha matrice $D = \begin{pmatrix} 0 & 0 \\ -y & x \end{pmatrix}$. Qui $D^k$ ha seconda riga $(-x^{k-1}y, x^k)$. Per $x \ne 0$ la serie $e^D$ ha seconda riga $\big( -\frac{e^x - 1}{x}y, e^x \big)$, cioè $(-b, a)$. Per $x = 0$ è $(-y, 1)$, che è di nuovo $(-b, a)$.
:::

::: solution exr:gliea-centers
*$U(n)$.* Sia $A$ nel centro. $A$ commuta con $SU(n)$, quindi per $n \ge 2$ il ragionamento dell'@ex:gliea-center-sun dà $A = zI$, ora con $|z| = 1$ e nessuna altra condizione. Per $n = 1$ il gruppo è abeliano. Quindi $Z(U(n)) = \{ zI : |z| = 1 \}$, una circonferenza.

*$SO(4)$.* Il ragionamento per $SO(7)$ nell'@exr:gliea-dims funziona per ogni $n \ge 3$, perché i piani generati da $e_j, e_k$ e da $e_j, e_l$ con $l \ne k$ si incontrano nella retta generata da $e_j$. Quindi un elemento centrale $A$ è $I$ oppure $-I$. Per $n = 4$ tutti e due hanno determinante $1$. Il centro di $SO(4)$ è $\{I, -I\}$.
:::

::: solution exr:gliea-gl-components
1. Il polinomio $p(z) = \det(I + z(A - I))$ soddisfa $p(0) = 1$ e $p(1) = \det A \ne 0$. Non è il polinomio nullo, quindi ha un numero finito di zeri. Il piano $\mathbb{C}$ privato di un numero finito di punti è connesso per archi: tra gli infiniti archi di circonferenza da $0$ a $1$ solo un numero finito incontra uno zero. Lungo un cammino $z(t)$ da $0$ a $1$ che evita gli zeri, $I + z(t)(A - I)$ è un cammino in $GL(n, \mathbb{C})$ da $I$ ad $A$.
2. Sia $\det A = d > 0$ e sia $D_s$ la matrice diagonale $(s, 1, \dots, 1)$. Allora $D_{1/d}A \in SL(n, \mathbb{R})$. Questo gruppo è connesso per la @prop:gliea-connected. Quindi $A$ è unito a $D_d$ in $GL(n, \mathbb{R})$, e $D_d$ è unito a $I$ dalle $D_s$ con $s$ compreso tra $1$ e $d$. Le matrici con $\det A < 0$ formano la classe laterale $D_{-1} \cdot \{ \det > 0 \}$. Quindi i due insiemi sono connessi. Sono aperti, poiché il determinante è continuo, e sono disgiunti.
:::

::: solution exr:gliea-un-quotient
1. Gli scalari commutano con le matrici, quindi $F$ è un omomorfismo. Sia $B \in U(n)$ e scegli $z$ con $z^n = \det B$. Allora $|z| = 1$, $\det(z^{-1}B) = 1$ e $F(z^{-1}B, z) = B$. Il nucleo è $\{ (z^{-1}I, z) : z \in U(1), \, z^{-n} = 1 \}$. L'applicazione $(z^{-1}I, z) \mapsto z$ lo manda nelle radici $n$-esime dell'unità, un gruppo ciclico di ordine $n$.
2. Sia $D(w)$ la matrice diagonale $(w, 1, \dots, 1)$. L'applicazione $B \mapsto \big( B \, D(\det B)^{-1}, \det B \big)$ da $U(n)$ a $SU(n) \times U(1)$ è liscia, e $(A, w) \mapsto A \, D(w)$ è la sua inversa liscia. Non è un omomorfismo per $n \ge 2$.
3. Il centro di $SU(n) \times U(1)$ è $\{ (\zeta I, z) : \zeta^n = 1 \}$, unione di $n \ge 2$ circonferenze. Per l'@exr:gliea-centers il centro di $U(n)$ è una circonferenza. Un isomorfismo darebbe un omeomorfismo tra i centri.
:::

::: solution exr:gliea-o2-normal
Per $m \ge 3$ sia $N_m$ il gruppo delle rotazioni di multipli di $2\pi/m$. Per una riflessione $S$ e una rotazione $R$ si ha $SRS^{-1} = R^{-1}$. Quindi $N_m$ è normale in $O(2)$. È finito, quindi è discreto. Una rotazione nel centro soddisfa $R = R^{-1}$, quindi $R = \pm I$. Poiché $m \ge 3$, $N_m$ contiene altre rotazioni. Il gruppo $O(2)$ non è connesso, quindi la @prop:gliea-components non è contraddetta.
:::

::: solution exr:gliea-sp-intersection
Per la @prop:gliea-quaternionic, $A \in Sp(n)$ significa che la matrice complessa $B$ soddisfa $B^*B = I$ e $BJ = JB$. Per $v \in \mathbb{C}^{2n}$, l'@eq:gliea-j è $J(v) = -J_n\bar v$. Quindi $BJ = JB$ significa $BJ_n\bar v = J_n\bar B\bar v$ per ogni $v$, cioè $BJ_n = J_n\bar B$. Per $B$ unitaria si ha $\bar B = (B^{\mathsf{T}})^{-1}$. Quindi la condizione è $BJ_nB^{\mathsf{T}} = J_n$. Questo dice che $B^{\mathsf{T}} \in Sp(2n, \mathbb{C})$. Prendi l'inverso di tutti e due i membri e usa $J_n^{-1} = -J_n$: ottieni $(B^{\mathsf{T}})^{-1}J_nB^{-1} = J_n$, quindi $J_n = B^{\mathsf{T}}J_nB$. I passaggi si possono invertire. Quindi $Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$.
:::

::: solution exr:gliea-heisenberg
$(x, y, z)$ commuta con $(x', y', z')$ esattamente quando $xy' = x'y$. Questo vale per ogni $x', y'$ solo se $x = y = 0$. Quindi il centro è $\{ (0, 0, z) \}$.

L'inverso di $(x, y, z)$ è $(-x, -y, -z + xy)$. Allora $(x, y, z)(a, b, c)(x, y, z)^{-1}$ è
$$ (x + a, \, y + b, \, z + c + xb)(-x, -y, -z + xy) = (a, \, b, \, c + xb - ya) . $$
L'ultimo elemento è $z + c + xb - z + xy - (x + a)y$. La formula è lineare in $(a, b, c)$, quindi è anche $\operatorname{Ad}(x, y, z)(a, b, c)$ sull'algebra di Lie $\mathbb{R}^3$. È $(a, b, c)$ per tutti gli $a, b$ esattamente se $x = y = 0$, e questo è il centro. Per l'@eq:gliea-ad prendi una curva $g(t)$ con $g(0) = e$ e $g'(0) = (x, y, z)$. La derivata di $\operatorname{Ad}(g(t))(a, b, c)$ è $(0, 0, xb - ya)$. La parentesi con $[x, y] = z$ per i vettori di base dà lo stesso risultato.
:::

::: solution exr:gliea-ker-ad
$\mathfrak{g} = \mathfrak{so}(2)$ è una retta, generata dal quarto di giro $Q$. Una rotazione $R$ commuta con $Q$, quindi $\operatorname{Ad}(R) = 1$. Per una riflessione $S$, $SQS^{-1} = Q^{-1} = -Q$, quindi $\operatorname{Ad}(S) = -1$. Quindi $\ker \operatorname{Ad} = SO(2)$. Il centro non contiene riflessioni, poiché $SRS^{-1} = R^{-1} \ne R$ per una rotazione $R \ne \pm I$. Dalla stessa formula una rotazione centrale è $\pm I$, e queste commutano con tutte le matrici. Quindi il centro è $\{I, -I\}$.

Per $R \in SO(2)$, $C_R$ e l'identità hanno lo stesso differenziale in $e$. Coincidono solo sulla componente dell'identità. Il passo «poiché $G$ è connesso, sono uguali» non è valido.
:::

::: solution exr:gliea-dim-two
L'algebra abeliana $\mathbb{R}^2$ è quella di $\mathbb{R}^2$ e del toro $U(1) \times U(1)$. Uno è compatto e l'altro no. L'algebra con $[x, y] = y$ è quella del gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$, perché $[v_1, v_2] = v_2$. È connesso, come un semipiano.
:::

::: solution exr:gliea-aut-heisenberg
Sia $D$ un automorfismo. Il centro di $\mathfrak{n}_3$ è generato da $z$, quindi $Dz = \lambda z$ con $\lambda \ne 0$. Scrivi $Dx = ax + cy + ez$ e $Dy = bx + dy + fz$. Allora $[Dx, Dy] = (ad - bc)z$, e questo deve essere $D[x, y] = \lambda z$. Quindi $\lambda = ad - bc$. Le altre parentesi della base sono $0$ da tutte e due le parti. Gli automorfismi sono quindi le matrici
$$ \begin{pmatrix} a & b & 0 \\ c & d & 0 \\ e & f & ad - bc \end{pmatrix} , \qquad ad - bc \ne 0 . $$
Formano un gruppo, chiuso in $GL(3, \mathbb{R})$. Quindi è un gruppo di Lie di matrici. Come varietà è $GL(2, \mathbb{R}) \times \mathbb{R}^2$, di dimensione $4 + 2 = 6$. Per l'@exr:gliea-gl-components ha due componenti.
:::

::: solution exr:gliea-momentum
Sia $g = (c, \Lambda)$ con $c \in \mathbb{R}^{1,3}$ e $\Lambda \in O(1, 3)$, e sia $X$ nell'ideale $V = \mathbb{R}^{1,3}$ delle traslazioni. Per l'@eq:gliea-conjugation, il coniugio per $(0, \Lambda)$ manda la traslazione per $X$ in quella per $\Lambda X$. Il coniugio per $(c, I)$ non cambia le traslazioni. Quindi $\operatorname{Ad}(g)X = \Lambda X$ su $V$. Sia $p$ il vettore riga $(p_0, \dots, p_3)$ della restrizione di $\ell$ a $V$. Il vettore riga di $g \cdot \ell$ è $p' = p\Lambda^{-1}$.

Sia $S = I_{1,3}$. Il numero dell'esercizio è $pSp^{\mathsf{T}}$. Da $\Lambda^{\mathsf{T}}S\Lambda = S$ si ricava $\Lambda^{-1} = S\Lambda^{\mathsf{T}}S$, poiché $S^2 = I$. Quindi
$$ \Lambda^{-1}S(\Lambda^{-1})^{\mathsf{T}} = S\Lambda^{\mathsf{T}}S \cdot S \cdot S\Lambda S = S\Lambda^{\mathsf{T}}S\Lambda S = S \cdot S \cdot S = S . $$
Allora $p'S(p')^{\mathsf{T}} = pSp^{\mathsf{T}}$. In fisica questo numero è il quadrato della massa, in unità in cui la velocità della luce è $1$.
:::

::: solution exr:gliea-sl2-real-forms
La forma di Killing $\kappa$ di $\mathfrak{g}$ è la restrizione di $4\operatorname{tr}(XY)$ e è non degenere su $\mathfrak{g}$: una base di $\mathfrak{g}$ è una base complessa di $\mathfrak{sl}(2, \mathbb{C})$, dove la forma è non degenere.

*Caso 1: $\kappa(X, X) > 0$ per qualche $X \in \mathfrak{g}$.* Come matrice, $X$ ha gli autovalori $\mu, -\mu$ con $8\mu^2 = \kappa(X, X) > 0$. Quindi $\mu$ è reale e un fattore reale porta a $\mu = 1$. Chiama il risultato $H$. In una base di autovettori di $\mathbb{C}^2$ è diagonale, e lì $\operatorname{ad} H$ ha gli autovalori $2, 0, -2$ su $\mathfrak{sl}(2, \mathbb{C})$. La matrice di $\operatorname{ad} H$ su $\mathfrak{g}$ è reale con gli stessi autovalori. Quindi $\mathfrak{g}$ ha vettori $E, F \ne 0$ con $[H, E] = 2E$ e $[H, F] = -2F$. Per l'identità di Jacobi $[H, [E, F]] = 0$, quindi $[E, F] = cH$ con $c$ reale. In $\mathfrak{sl}(2, \mathbb{C})$ i vettori $E$ e $F$ sono multipli non nulli delle due matrici $E_{12}$ e $E_{21}$, quindi $c \ne 0$. Sostituisci $F$ con $F/c$. Allora $H, E, F$ hanno le parentesi di $\mathfrak{sl}(2, \mathbb{R})$.

*Caso 2: $\kappa(X, X) \le 0$ per ogni $X \in \mathfrak{g}$.* Una forma che è non degenere e mai positiva è definita negativa. Per l'@eq:kill-skew ogni $\operatorname{ad} X$ è antisimmetrica in una base ortonormale rispetto a $-\kappa$. Quindi $\operatorname{ad}$ è un omomorfismo da $\mathfrak{g}$ a $\mathfrak{so}(3)$. Il suo nucleo è il centro di $\mathfrak{g}$, che è $0$, perché un vettore centrale appartiene al nucleo di $\kappa$. Tutte e due le algebre hanno dimensione $3$. Quindi $\mathfrak{g} \cong \mathfrak{so}(3)$. L'algebra $\mathfrak{su}(2)$ rientra anch'essa nel caso 2, quindi $\mathfrak{su}(2) \cong \mathfrak{so}(3) \cong \mathfrak{g}$.
:::

::: solution exr:gliea-schur-commuting
*Forma triangolare.* Una famiglia di matrici complesse che commutano ha un autovettore comune. Se tutte sono multipli di $I$, ogni vettore lo è. Altrimenti qualche $S$ della famiglia ha un autospazio che non è tutto lo spazio. È invariante rispetto alle altre, poiché queste commutano con $S$, e si procede per induzione sulla dimensione. Applica questo al quoziente rispetto all'autovettore comune, e così via. Così una base rende tutte le matrici di $\mathcal{A}$ triangolari superiori.

*Il limite.* Seguiamo [@mirzakhani1998]. Dimostriamo per induzione su $n$ che uno spazio $\mathcal{A}$ di matrici triangolari superiori che commutano tra loro ha dimensione al più $\lfloor n^2/4 \rfloor + 1$. Per $n = 1$ il limite è $1$. Sia $n \ge 2$. Per $A \in \mathcal{A}$ sia $A'$ il blocco senza la prima riga e la prima colonna, e $A''$ il blocco senza l'ultima riga e l'ultima colonna. Per matrici triangolari, le applicazioni $A \mapsto A'$ e $A \mapsto A''$ rispettano i prodotti, quindi gli spazi $\mathcal{A}'$ e $\mathcal{A}''$ di tutti questi blocchi sono formati da matrici triangolari che commutano. Per induzione le loro dimensioni sono al più $k = \lfloor (n-1)^2/4 \rfloor + 1$.

Il nucleo $\mathcal{T}$ di $A \mapsto A'$ è formato dalle matrici di $\mathcal{A}$ con un'unica riga $t$ non nulla. Il nucleo $\mathcal{S}$ di $A \mapsto A''$ è formato dalle matrici con un'unica colonna $s$ non nulla. Per $T \in \mathcal{T}$ e $S \in \mathcal{S}$, la matrice $TS$ ha elemento $t \cdot s = \sum_i t_is_i$ in posizione $(1, n)$ e $0$ altrove. Inoltre $(ST)_{ij} = s_iT_{nj} = 0$, perché l'ultima riga di $T$ è nulla per $n \ge 2$. Poiché $TS = ST$, si ha $t \cdot s = 0$. Quindi le righe $t$ e le colonne $s$ formano sottospazi di $\mathbb{C}^n$ che si annullano a vicenda, e $\dim \mathcal{T} + \dim \mathcal{S} \le n$. Una delle due dimensioni è al più $\lfloor n/2 \rfloor$. Il teorema del rango per l'applicazione corrispondente dà
$$ \dim \mathcal{A} \le k + \lfloor n/2 \rfloor = \lfloor (n-1)^2/4 \rfloor + \lfloor n/2 \rfloor + 1 = \lfloor n^2/4 \rfloor + 1 . $$
Per l'ultimo passo: per $n = 2m$ ottieni $m(m - 1) + m = m^2$, e per $n = 2m + 1$ ottieni $m^2 + m$.

*Il limite è raggiunto.* Sia $p = \lfloor n/2 \rfloor$ e $q = n - p$. Prendi tutte le matrici $cI + N$, dove $N$ ha un blocco libero $p \times q$ nell'angolo in alto a destra e $0$ altrove. Il prodotto di due matrici $N$ di questo tipo è $0$. Quindi si tratta di un'algebra commutativa di dimensione $pq + 1 = \lfloor n^2/4 \rfloor + 1$.
:::

::: solution exr:gliea-bianchi
*$\dim \mathfrak{g}' = 0$.* $\mathfrak{g}$ è abeliana, quindi $\mathfrak{g} \cong \mathbb{R}^3$.

*$\dim \mathfrak{g}' = 1$.* Sia $\mathfrak{g}' = \mathbb{R}z$ e $[x, y] = \beta(x, y)z$ con una forma alternante $\beta \ne 0$ su $\mathfrak{g}$. Una forma alternante in dimensione 3 ha rango 2, quindi il suo radicale, il centro di $\mathfrak{g}$, è una retta. Se $z$ appartiene al centro, scegli $x, y$ con $\beta(x, y) = 1$. Allora $[x, y] = z$ e $\mathfrak{g} \cong \mathfrak{n}_3$. In caso contrario, qualche $x$ soddisfa $[x, z] = z$ dopo averlo moltiplicato per un numero adatto. Lo spazio generato da $x, z$ è l'algebra non abeliana di dimensione 2. Il centro $\mathbb{R}c$ non sta in questo spazio, poiché $\beta$ è non degenere su di esso. Quindi $\mathfrak{g}$ è il prodotto dell'algebra non abeliana e di $\mathbb{R}$.

*$\dim \mathfrak{g}' = 2$.* Intanto $\mathfrak{g}'$ è abeliana. Altrimenti ha una base $u, v$ con $[u, v] = v$. Ogni $\operatorname{ad} x$ si restringe a una derivazione di $\mathfrak{g}'$, e tutte le derivazioni di quest'algebra hanno valori in $\mathbb{R}v$ (@exr:lalg-der-two). Quindi $[x, u]$, $[x, v]$ e $[u, v]$ stanno in $\mathbb{R}v$ per un terzo vettore di base $x$, e $\mathfrak{g}'$ sarebbe una retta. Ora prendi $x \notin \mathfrak{g}'$. Allora $\mathfrak{g}' = [x, \mathfrak{g}']$, quindi $A = \operatorname{ad} x$ ristretta a $\mathfrak{g}' = \mathbb{R}^2$ è invertibile. L'algebra è $\mathbb{R}^2 \rtimes \mathbb{R}$ con $\delta(1) = A$. Viceversa ogni $A$ invertibile dà un'algebra di questo tipo. Un'altra base di $\mathfrak{g}'$ coniuga $A$. Un'altra scelta $x' = cx + w$ con $c \ne 0$, $w \in \mathfrak{g}'$ sostituisce $A$ con $cA$. Un isomorfismo conserva $\mathfrak{g}'$. Quindi le algebre di $A$ e $B$ sono isomorfe esattamente quando $B$ è coniugata a $cA$ per qualche $c \ne 0$. Per le matrici diagonali $(1, \lambda)$ con $0 < \lambda \le 1$ il rapporto tra gli autovalori mostra che tutte queste algebre sono diverse. Quindi ce ne sono infinite.

*$\dim \mathfrak{g}' = 3$.* Identifica $\mathfrak{g}$ con $\mathbb{R}^3$. Le parentesi dei vettori di base determinano un'applicazione lineare $L$ con $[x, y] = L(x \times y)$. $L$ è suriettiva, quindi è invertibile. Per $x \in \mathfrak{g}$ sia $\operatorname{tr} \operatorname{ad} x$ la traccia. È $0$ sulle parentesi, quindi è $0$ su $\mathfrak{g}' = \mathfrak{g}$. La traccia di $y \mapsto L(x \times y)$ è $\sum_i L^{\mathsf{T}}e_i \cdot (x \times e_i) = x \cdot \sum_i e_i \times L^{\mathsf{T}}e_i$. Questa è $0$ per ogni $x$ solo se $L$ è simmetrica. Quindi una base ruotata $e_1, e_2, e_3$ è formata da autovettori, e
$$ [e_1, e_2] = \lambda_3 e_3 , \quad [e_2, e_3] = \lambda_1 e_1 , \quad [e_3, e_1] = \lambda_2 e_2 , \qquad \lambda_1 \lambda_2 \lambda_3 \ne 0 . $$
Poni $f_i = c_ie_i$ con $c_1 = |\lambda_2\lambda_3|^{-1/2}$, e $c_2, c_3$ nello stesso modo. Allora $\lambda_i$ diventa $\lambda_i c_jc_k/c_i = \pm 1$ con il vecchio segno. L'applicazione $x \mapsto -x$ cambia tutti e tre i segni. Quindi possiamo prendere i segni $(+, +, +)$ oppure $(+, +, -)$ a meno di un ordine ciclico. Il primo è $\mathfrak{so}(3)$. Il secondo è $\mathfrak{sl}(2, \mathbb{R})$: lì $\kappa$ ha un valore positivo, per esempio $\kappa(e_1, e_1) = -2\lambda_2\lambda_3 = 2$. L'algebra $\mathfrak{sl}(2, \mathbb{R})$ ha $\mathfrak{g}' = \mathfrak{g}$ e non è $\mathfrak{so}(3)$, quindi deve essere il secondo caso.
:::

::: solution exr:gliea-cubic
La curva $e^{tX}$ sta nel gruppo esattamente quando $f(e^{tX}v)$ è costante in $t$ per ogni $v$. La sua derivata in $t$ è $df_w(Xw)$ in $w = e^{tX}v$. Quindi l'algebra di Lie è formata dagli $X$ tali che $df_v(Xv) = 0$ per ogni $v$. Il primo membro è una forma cubica in $v$ i cui dieci coefficienti sono lineari nelle nove componenti di $X$. Il programma le scrive, con una forma vista come applicazione dagli esponenti ai coefficienti:

```go file=examples/G12/liealgebra/groups.go region=cubic
func (f Cubic) Equations() Matrix {
    row := map[[3]int]int{}
    eqs := Matrix{}
    for e, coeff := range f {
        for i := 0; i < 3; i++ {
            if e[i] == 0 {
                continue
            }
            // the term d/dx_i of the monomial times X[i][j] x_j
            for j := 0; j < 3; j++ {
                m := e
                m[i]--
                m[j]++
                r, ok := row[m]
                if !ok {
                    r = len(eqs)
                    row[m] = r
                    eqs = append(eqs, New(1, 9)[0])
                }
                x := eqs[r][3*i+j]
                x.Add(x, big.NewRat(coeff*int64(e[i]), 1))
            }
        }
    }
    return eqs
}
```

Quindi `Algebra(3, f.Equations())` è una base dell'algebra di Lie.

Per $xyz$ la condizione è $yz(Xv)_1 + xz(Xv)_2 + xy(Xv)_3 = 0$. Il coefficiente di $y^2z$ è $X_{12}$ e allo stesso modo tutti gli elementi fuori diagonale sono $0$. Il coefficiente di $xyz$ è la traccia. Quindi la dimensione è $2$: le matrici diagonali con traccia $0$. Per $x^3 + y^3 + z^3$ la condizione è $\sum_{i,j} v_i^2X_{ij}v_j = 0$. Tutti i monomi $v_i^2v_j$ sono diversi, quindi $X = 0$. Il nucleo è $0$ esattamente quando qualche minore $9 \times 9$ del sistema lineare non è $0$. Questo vale per $x^3 + y^3 + z^3$, quindi vale fuori dagli zeri di un polinomio non identicamente nullo. Così la maggior parte delle forme cubiche in tre variabili ha un gruppo discreto. I test di `examples/G12/liealgebra` trovano $0$ anche per $100$ forme con coefficienti casuali da $-9$ a $9$. Per le forme quadratiche la dimensione è almeno $3$.
:::

::: solution exr:gliea-lean
Tutti e due i membri si sviluppano in due prodotti. I fattori $g^{-1}g$ al centro si cancellano.

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  simp only [Ring.lie_def, mul_sub, sub_mul, mul_assoc, Units.inv_mul_cancel_left]
```

Per i gruppi di matrici questo è l'enunciato che $\operatorname{Ad}(g)$ rispetta le parentesi.
:::
