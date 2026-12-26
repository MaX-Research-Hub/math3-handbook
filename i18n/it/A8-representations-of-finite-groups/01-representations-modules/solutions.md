---
title: Soluzioni
source: content/A8-representations-of-finite-groups/01-representations-modules/solutions.md
source_hash: "abc46a56"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rgal-opening
1. $s_1 r = \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}$. Manda il vertice $2$ in $(-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$ in sé stesso: $r$ porta $2$ in $3$, e $s_1$ riporta $3$ in $2$. Questo è $s_2$.
2. Le tracce sono $3, 0, 0, 1, 1, 1$ rispettivamente in $1, r, r^2, s_1, s_2, s_3$. La traccia conta i vertici fissati da $g$.
3. Sì, poiché $\det$ è moltiplicativa. Vale $1$ sulle rotazioni e $-1$ sulle riflessioni, quindi è il segno della permutazione dei vertici.
:::

::: answer chk:rgal-examples
1. È $0$, poiché $gx = x$ implica $g = 1$.
2. $r^2 = -I$, quindi $r^2 s = \operatorname{diag}(-1, 1)$, la riflessione rispetto all'asse verticale. Fissa punto per punto la retta verticale e manda la retta orizzontale in sé stessa.
3. Il grado è $4$. Una base è $e_1 - e_2$, $e_2 - e_3$, $e_3 - e_4$, $e_4 - e_5$.
:::

::: answer chk:rgal-intertwiners
1. $f$ è lineare, e $f(\rho(\sigma)x) = f(x)$ poiché una permutazione conserva la somma, che è l'azione banale sul codominio. Il nucleo è $V_0$.
2. $\zeta^{2j} = 1$ quando $6 \mid 2j$, cioè $j \in \{0, 3\}$. Il nucleo è $\{1, g^3\}$.
3. Sì. Una retta invariante sarebbe un autospazio di $s = \operatorname{diag}(1, -1)$, quindi la retta di $e_1$ o quella di $e_2$. Ma $r$ scambia queste due rette.
:::

::: answer chk:rgal-modules
1. L'elemento $c = \sum_g g$ soddisfa $hc = \sum_g hg = c = ch$ per ogni $h$. Quindi l'applicazione $v \mapsto cv$ commuta con ogni $\rho(h)$, ed è lineare.
2. $Z(S_3) = \{1\}$, poiché nessun elemento diverso da $1$ commuta con tutti gli elementi $r$, $s_1$, $s_2$, $s_3$. Quindi esso agisce come moltiplicazione per lo scalare $1$.
3. La base $(1, -i)$, $(1, i)$ della @sec:rgal-intertwiners. La rotazione diventa $\operatorname{diag}(i, -i)$.
:::

::: answer chk:rgal-constructions
1. La trasposta inversa di $\operatorname{diag}(i, -i)$ è $\operatorname{diag}(-i, i)$.
2. Il grado è $2^3 = 8$, e la traccia in $r$ è $(-1)^3 = -1$.
3. $g \cdot \operatorname{id} = \rho(g)\operatorname{id}\rho(g)^{-1} = \operatorname{id}$.
:::

::: answer chk:rgal-invariants
1. $S_3$ agisce sulle $6$ coppie ordinate con un'unica orbita, poiché ogni coppia può essere portata in un'altra e lo stabilizzatore è banale. Quindi la dimensione è $1$.
2. $V^G = 0$, poiché $r$ non ha autovalore $1$ sul piano.
3. Quattro, tramite $a \mapsto \pm 1$ e $b \mapsto \pm 1$.
:::

::: answer chk:rgal-small
1. $g \mapsto 1, i, -1, -i$. Quelle fedeli sono $g \mapsto i$ e $g \mapsto -i$.
2. $sr = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \operatorname{diag}(\omega, \omega^2) = \begin{pmatrix} 0 & \omega^2 \\ \omega & 0 \end{pmatrix}$.
3. $0$, la retta di $e_1$, e $\mathbb{F}_2^2$.
:::

## Esercizi

::: solution exr:rgal-cyclic-shift
1. $g$ è la matrice di permutazione con $1$ nelle posizioni $(1, 0), (2, 1), (3, 2), (0, 3)$; $g^2$ scambia $e_0, e_2$ e $e_1, e_3$; $g^3$ è la trasposta di $g$. Le tracce di $1, g, g^2, g^3$ sono $4, 0, 0, 0$.
2. $gu_\lambda = \sum_i \lambda^{-i}e_{i+1} = \sum_j \lambda^{-(j-1)}e_j = \lambda u_\lambda$, dove lo spostamento dell'indice è lecito poiché $\lambda^{-4} = 1$.
3. I quattro vettori $u_1, u_i, u_{-1}, u_{-i}$ sono autovettori di $g$ con autovalori distinti, quindi formano una base. Ognuno genera una retta conservata da $g$, e quindi da tutto $C_4$.
:::

::: solution exr:rgal-determinant
$\det\rho(gh) = \det(\rho(g)\rho(h)) = \det\rho(g)\det\rho(h)$, e $\det\rho(g) \ne 0$, quindi $g \mapsto \det\rho(g)$ è un omomorfismo $G \to k^{\times}$. Per il triangolo, le rotazioni hanno determinante $1$ e le riflessioni $-1$, quindi è il segno. Per le matrici di permutazione di $S_n$, una trasposizione ha determinante $-1$, poiché scambia due colonne di $I$. Le trasposizioni generano $S_n$, quindi $\det P(\sigma) = \operatorname{sgn}(\sigma)$.
:::

::: solution exr:rgal-regular-c3
Nella base $1, g, g^2$, l'elemento $g$ manda $1 \mapsto g \mapsto g^2 \mapsto 1$, quindi $\rho_{\mathrm{reg}}(g) = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$, $\rho_{\mathrm{reg}}(g^2)$ è il suo quadrato, e $\rho_{\mathrm{reg}}(1) = I$. La permutazione $(1\ 2\ 3)$ manda $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$, il che dà le stesse matrici. Quindi l'applicazione lineare data da $g^{j} \mapsto e_{j+1}$ è un'applicazione equivariante biiettiva.
:::

::: solution exr:rgal-q8-check
1. $I_i^2 = \operatorname{diag}(-1, -1)$, $J^2 = -I$ e $K^2 = \operatorname{diag}(i^2, i^2) = -I$. I prodotti sono $I_iJ = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = K$ e $JI_i = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix} = -K$.
2. Le matrici $\pm I$ e $\pm I_i$ sono diagonali e distinte, e $\pm J$ e $\pm K$ hanno diagonale nulla ed elementi distinti. Dal punto 1, $JK = I_i$, $KJ = -I_i$, $KI_i = J$ e $I_iK = -J$. Queste regole, insieme ai quadrati, danno ogni prodotto in $Q_8$, e le matrici seguono le stesse regole, quindi l'applicazione è un omomorfismo. È iniettiva poiché le otto matrici sono distinte.
3. Una retta invariante è un autospazio di $I_i = \operatorname{diag}(i, -i)$, quindi è la retta di $e_1$ o quella di $e_2$. Ma $J$ scambia queste due rette.
:::

::: solution exr:rgal-kernel-image
1. Se $v - v' \in U$, allora $\rho(g)v - \rho(g)v' \in U$, quindi la classe $\rho(g)v + U$ non dipende dalla scelta di $v$. L'applicazione è lineare, e le regole $\rho(gh) = \rho(g)\rho(h)$ e $\rho(1) = I$ passano alle classi.
2. L'applicazione $\bar f(v + \ker f) = f(v)$ è una biiezione lineare $V/\ker f \to \operatorname{im} f$ per il primo teorema di isomorfismo dell'algebra lineare. È un'applicazione equivariante, poiché $\bar f(g(v + \ker f)) = f(\rho(g)v) = \sigma(g)f(v)$.
3. Per la @prop:rgal-kernel-image, $\ker f$ è $0$ o $V$, e $\operatorname{im} f$ è $0$ o $W$. Se $f \ne 0$, allora $\ker f \ne V$, quindi $\ker f = 0$, e $\operatorname{im} f \ne 0$, quindi $\operatorname{im} f = W$. Allora $f$ è biiettiva, e la sua inversa è un'applicazione equivariante per la @prop:rgal-kernel-image.
:::

::: solution exr:rgal-dual-tensor-hom
1. In basi, $g$ manda la matrice $F$, di tipo $m \times n$, in $\sigma(g)F\rho(g^{-1})$. Il coefficiente di $E_{ij}$ in $\sigma(g)E_{ij}\rho(g^{-1})$ è $\sigma(g)_{ii}\rho(g^{-1})_{jj}$. Sommando su $i$ e $j$ si ottiene $\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$.
2. Sia $e_1, \dots, e_n$ una base con base duale $e_i^{*}$, e $t = \sum_i e_i^{*} \otimes e_i$. Allora $\Phi(t)(v) = \sum_i e_i^{*}(v)e_i = v$, quindi $\Phi(t) = \operatorname{id}$. Poiché $g\operatorname{id} = \rho(g)\rho(g)^{-1} = \operatorname{id}$ e $\Phi$ è un'applicazione equivariante biiettiva, $gt = t$.
:::

::: solution exr:rgal-linear-d4-q8
Per $D_4$, $srs^{-1}r^{-1} = r^{-2} = r^2$, quindi $r^2 \in D_4'$. Il sottogruppo $N = \{1, r^2\}$ è centrale, quindi è normale. In $D_4/N$ le immagini $\bar r$ e $\bar s$ commutano, poiché il loro commutatore è $\bar r^2 = 1$, e le generano. Quindi $D_4/N$ è abeliano, $D_4' \subseteq N$ per la @prop:hom-abelianization, e $D_4' = N$. Il quoziente ha ordine $4$, e i suoi elementi $\bar r, \bar s, \bar r\bar s$ hanno quadrato $1$, quindi è $C_2 \times C_2$. I suoi caratteri lineari sono le quattro applicazioni $\bar r \mapsto \pm 1$, $\bar s \mapsto \pm 1$, e per la @prop:rgal-linear-abelianization queste danno i quattro caratteri lineari di $D_4$.

Per $Q_8$, $iji^{-1}j^{-1} = ij(-i)(-j) = (ij)^2 = k^2 = -1$, quindi $-1 \in Q_8'$. Il sottogruppo $\{\pm 1\}$ è centrale, e nel quoziente $\bar i\bar j = \bar k = \bar j\bar i$ poiché $ji = -k$. Quindi il quoziente è abeliano, $Q_8' = \{\pm 1\}$, e $Q_8/Q_8'$ ha ordine $4$ con $\bar i^2 = \bar j^2 = 1$. È $C_2 \times C_2$, e $Q_8$ ha quattro caratteri lineari, con $i \mapsto \pm 1$ e $j \mapsto \pm 1$.
:::

::: solution exr:rgal-standard-s4
Sia $U \ne 0$ una sottorappresentazione di $V_0$ e $w \in U$ con $w \ne 0$. Le coordinate di $w$ sommano a $0$ e non sono tutte $0$, quindi non sono tutte uguali: $w_i \ne w_j$ per certi $i, j$. La trasposizione $(i\ j)$ scambia le coordinate $i$ e $j$, quindi $w - (i\ j)w = (w_i - w_j)(e_i - e_j)$. Questo appartiene a $U$, quindi $e_i - e_j \in U$. Una permutazione $\pi$ manda $e_i - e_j$ in $e_{\pi(i)} - e_{\pi(j)}$, quindi ogni $e_a - e_b$ appartiene a $U$. Queste generano $V_0$, quindi $U = V_0$. Il ragionamento funziona per ogni $n \ge 2$ su ogni campo la cui caratteristica non divide $n$. Questa condizione è necessaria per il passo «non tutte uguali»: se la caratteristica divide $n$, allora $(1, \dots, 1) \in V_0$.
:::

::: solution exr:rgal-tensor-square
1. Lo scambio $\tau$ commuta con $g$, quindi $\mathrm{Sym}$ e $\mathrm{Alt}$ sono sottorappresentazioni per la @prop:rgal-kernel-image. Per la @prop:wedge-tensor-square, $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ come spazi vettoriali, quindi anche come rappresentazioni.
2. Sia $A = \rho(g)$ e sia $T = A \otimes A$. La traccia di $T$ su $V \otimes V$ è $(\operatorname{tr}A)^2$. La traccia di $\tau T$ è $\sum_{i, j} (\tau T)_{(i,j),(i,j)} = \sum_{i,j} a_{ji}a_{ij} = \operatorname{tr}(A^2)$. Su $\mathrm{Sym}$, $\tau T = T$, e su $\mathrm{Alt}$, $\tau T = -T$. Quindi $\operatorname{tr}T|_{\mathrm{Sym}} + \operatorname{tr}T|_{\mathrm{Alt}} = (\operatorname{tr}A)^2$ e $\operatorname{tr}T|_{\mathrm{Sym}} - \operatorname{tr}T|_{\mathrm{Alt}} = \operatorname{tr}(A^2)$. Dunque la traccia su $\mathrm{Sym}$ è $\tfrac{1}{2}((\operatorname{tr}A)^2 + \operatorname{tr}A^2)$ e su $\mathrm{Alt}$ è $\tfrac{1}{2}((\operatorname{tr}A)^2 - \operatorname{tr}A^2)$.
3. Per il triangolo, $(\operatorname{tr}, \operatorname{tr}(g^2))$ è $(2, 2)$ in $1$, $(-1, -1)$ in $r$ e $(0, 2)$ in $s_1$. Le tracce su $\mathrm{Sym}$ sono $3, 0, 1$ e su $\mathrm{Alt}$ sono $1, 1, -1$, come nella @sec:rgal-constructions.
:::

::: solution exr:rgal-lift-s4
1. Una rappresentazione $\rho$ con $N \subseteq \ker\rho$ è costante sulle classi laterali di $N$, quindi $\bar\rho(gN) = \rho(g)$ è ben definita, ed è un omomorfismo poiché $\rho$ lo è. Questo inverte il sollevamento. Le due rappresentazioni hanno lo stesso spazio e lo stesso insieme di applicazioni $\rho(g)$, quindi hanno le stesse sottorappresentazioni, e una è irriducibile esattamente quando lo è l'altra.
2. L'applicazione $S_4 \to S_3$ manda $(1\ 2)$ in una trasposizione, $(1\ 2\ 3)$ in un $3$-ciclo, $(1\ 2)(3\ 4)$ in $1$, e $(1\ 2\ 3\ 4)$ in una trasposizione, poiché scambia $\{12|34\}$ e $\{14|23\}$ e fissa $\{13|24\}$. Le tracce sono $0$, $-1$, $2$ e $0$. $V$ non è fedele, poiché il suo nucleo è $V_4$. Per il punto 1 e la @prop:rgal-s3-irreducible essa è irriducibile.
:::

::: solution exr:rgal-cube-diagonals
Il test `TestCubeDiagonals` in `examples/A8/fingroup/fingroup_test.go` fa questo. Elenca gli $8$ vertici di $[-1, 1]^3$ e scrive le due rotazioni come permutazioni dei vertici. Quindi `Closure` trova $24$ rotazioni. Ogni diagonale prende il nome dal suo vertice con prima coordinata $1$. Una rotazione manda la diagonale di $v$ nella diagonale della sua immagine. `CheckRep` con le due matrici $4 \times 4$ dei generatori restituisce tutte le $24$ matrici e conferma una rappresentazione. Le $24$ matrici sono distinte, come dimostrato nella @sec:rgal-examples. Le tracce sono i numeri delle diagonali fisse. La traccia è $4$ una volta, nell'identità, e $2$ sei volte, nelle rotazioni di $180°$ attorno agli assi per i punti medi di spigoli opposti. È $1$ otto volte, nelle rotazioni di $120°$, e $0$ nove volte, nelle sei rotazioni di $90°$ e nelle tre rotazioni di $180°$ attorno agli assi delle facce.
:::

::: solution exr:rgal-lean-inverse
```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  rw [← map_mul, inv_mul_cancel, map_one]
```
La prima riscrittura trasforma $\rho(g^{-1})\rho(g)$ in $\rho(g^{-1}g)$, la seconda trasforma $g^{-1}g$ in $1$, e la terza usa $\rho(1) = 1$.
:::

::: solution exr:rgal-abelian-closed
1. Se $\dim V = 1$, ogni vettore non nullo funziona. Altrimenti, se ogni applicazione dell'insieme è uno scalare, ogni $v \ne 0$ funziona. Se non è così, sia $T$ un'applicazione dell'insieme che non è uno scalare. Ha un autovalore $\lambda$, poiché $k$ è algebricamente chiuso, e $E = \ker(T - \lambda I)$ soddisfa $0 \ne E \ne V$. Per $S$ nell'insieme e $v \in E$, $TSv = STv = \lambda Sv$, quindi $SE \subseteq E$. Per induzione le applicazioni ristrette a $E$ hanno un autovettore comune, ed esso è un autovettore comune in $V$.
2. Sia $V$ irriducibile. Le applicazioni $\rho(g)$ commutano, quindi hanno un autovettore comune $v$, e la retta di $v$ è una sottorappresentazione. Quindi $V$ è quella retta.
3. $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ ha $A^2 = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ e $A^3 = I$ su $\mathbb{F}_2$, quindi $g \mapsto A$ è una rappresentazione. Il suo polinomio caratteristico è $x^2 + x + 1$, che non ha radici in $\mathbb{F}_2$, quindi $A$ non ha autovettori e nessuna retta invariante. Quindi la rappresentazione è irriducibile di grado $2$, e il punto 2 non vale sul campo $\mathbb{F}_2$, che non è algebricamente chiuso.
:::

::: solution exr:rgal-p-group
1. Poiché $k$ ha caratteristica $p$, $k$ contiene $\mathbb{F}_p$. Il sottospazio $W$ generato dai vettori $gv$, che sono in numero finito, ha dimensione $d \ge 1$ su $\mathbb{F}_p$, quindi $|W| = p^d$. Ogni $\rho(h)$ è $\mathbb{F}_p$-lineare e permuta i vettori $gv$, quindi manda $W$ in sé stesso, e $G$ agisce sull'insieme $W$.
2. Per la @prop:act-fixed-points-mod-p, $|W^G| \equiv |W| = p^d \equiv 0 \pmod p$. Il vettore $0$ è fissato, quindi $|W^G| \ge 1$ e allora $|W^G| \ge p \ge 2$. Quindi esiste un vettore fissato $w \ne 0$, e $w \in V^G$.
3. Se $V$ è irriducibile, $V^G$ è una sottorappresentazione non nulla, quindi $V = V^G$, e ogni $g$ agisce su $V$ come identità. Allora ogni retta è una sottorappresentazione, quindi $\dim V = 1$ e $V$ è la rappresentazione banale.
:::

::: solution exr:rgal-faithful-cyclic
Sia $\rho$ fedele e irriducibile. Per il @thm:rgal-abelian-degree-one essa ha grado $1$, quindi $\rho$ è un omomorfismo iniettivo $G \to \mathbb{C}^{\times}$, e $H = \rho(G)$ ha $m = |G|$ elementi. Per Lagrange, ogni $z \in H$ soddisfa $z^m = 1$. Il polinomio $z^m - 1$ ha esattamente le $m$ radici $e^{2\pi i j/m}$. Quindi $H$ è l'insieme di queste radici, che è il gruppo ciclico generato da $e^{2\pi i/m}$, e $G \cong H$ è ciclico. Viceversa, $C_n$ ha la rappresentazione fedele $g \mapsto \zeta$, quindi ogni gruppo ciclico ne ha una.
:::

::: solution exr:rgal-klein-f2
1. $\mathrm{GL}_2(\mathbb{F}_2)$ ha $6$ elementi: $I$, le tre matrici date, e $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$. Le ultime due hanno ordine $3$, come nell'@exr:rgal-abelian-closed. Le tre matrici date hanno quadrato $I$. Il prodotto di due di esse è uno degli elementi di ordine $3$, e il prodotto nell'altro ordine è la sua inversa, che è l'altro elemento di ordine $3$. Quindi nessuna due di esse commuta.
2. Un omomorfismo manda $a$ e $b$ in matrici che commutano con quadrato $I$. Per il punto 1 la coppia $(\rho(a), \rho(b))$ è $(I, I)$, oppure $(t, I)$, $(I, t)$ o $(t, t)$ per una delle tre matrici $t$. Ognuna di queste coppie dà un omomorfismo, poiché $C_2 \times C_2$ richiede solo $a^2 = b^2 = 1$ e $ab = ba$. Questo dà $1 + 3 \cdot 3 = 10$.
3. Sia $t \ne I$ con $t^2 = I$. Su $\mathbb{F}_2$, $(t - I)^2 = t^2 - I = 0$, quindi $t - I$ ha rango $1$, e il suo nucleo è una retta $L_t$, che è l'unico autospazio di $t$. Quindi un omomorfismo non banale conserva $L_t$ e nessun'altra retta, e $L_t$ non ha un complemento invariante. Rappresentazioni equivalenti hanno lo stesso nucleo, che è uno dei tre sottogruppi di ordine $2$, $\langle b \rangle$, $\langle a \rangle$ o $\langle ab \rangle$. Due rappresentazioni con lo stesso nucleo differiscono nella scelta di $t$, e le tre matrici $t$ sono coniugate in $\mathrm{GL}_2(\mathbb{F}_2)$, poiché questo gruppo agisce sui tre vettori non nulli come $S_3$. Quindi esistono esattamente $3$ classi.
:::

::: solution exr:rgal-schur1905
1. Il nucleo di $P$ è un sottospazio di $\mathbb{C}^m$ conservato da ogni $\rho(g)$, poiché $P\rho(g)v = \sigma(g)Pv$. Analogamente l'immagine di $P$ è conservata da ogni $\sigma(g)$. Per l'irriducibilità, $\ker P$ è $0$ o $\mathbb{C}^m$, e $\operatorname{im}P$ è $0$ o $\mathbb{C}^n$. Se $P \ne 0$, allora $P$ è iniettiva e suriettiva, quindi $m = n$ e $P$ è invertibile. Se $\sigma = \rho$, sia $c$ un autovalore di $P$. Allora $P - cI$ soddisfa la stessa condizione e non è invertibile, quindi $P - cI = 0$.
2. Per $h \in G$, $\sigma(h)P = \sum_g \sigma(hg)X\rho(g^{-1})$. Poniamo $g' = hg$, in modo che $g^{-1} = g'^{-1}h$. Allora $\sigma(h)P = \sum_{g'} \sigma(g')X\rho(g'^{-1})\rho(h) = P\rho(h)$.
3. Prendiamo $X = E_{jk}$. L'elemento $(i, l)$ di $P = \sum_g \sigma(g)E_{jk}\rho(g^{-1})$ è $\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl}$. Se $\rho$ e $\sigma$ non sono equivalenti, allora $P$ non può essere invertibile, quindi $P = 0$. Se $\sigma = \rho$, allora $P = cI$, e $mc = \operatorname{tr}P = \sum_g \operatorname{tr}(E_{jk}) = |G|\delta_{jk}$. Quindi l'elemento $(i, l)$ è $c\delta_{il} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$. Queste sono le relazioni di ortogonalità per gli elementi, l'inizio del Capitolo 3.
:::

::: solution exr:rgal-q8-real
1. Sia $U \ne 0$ una sottorappresentazione e $u \in U$ con $u \ne 0$. Allora $u, iu, ju, ku \in U$. La moltiplicazione a destra per $u$ è un'applicazione $\mathbb{R}$-lineare invertibile di $\mathbb{H}$, poiché $u$ ha l'inverso $\bar u/|u|^2$, ed essa manda la base $1, i, j, k$ in $u, iu, ju, ku$. Quindi questi quattro generano $\mathbb{H}$, e $U = \mathbb{H}$.
2. Una moltiplicazione a destra $x \mapsto xq$ commuta con le moltiplicazioni a sinistra, poiché il prodotto è associativo, quindi è un'applicazione equivariante. Viceversa, sia $f$ un'applicazione equivariante e $q = f(1)$. Allora $f(i) = f(i \cdot 1) = iq$, $f(j) = jq$ e $f(k) = kq$, quindi $f(x) = xq$ per linearità. Le moltiplicazioni a destra formano un anello isomorfo a $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$ (tramite $x \mapsto \bar x$), un anello a divisione non commutativo. Il lemma di Schur su $\mathbb{R}$ dà un anello a divisione, non necessariamente $\mathbb{R}$.
3. Per la @prop:artw-rq8, $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$, che ha cinque moduli semplici: quattro di dimensione $1$ e $\mathbb{H}$. Per il @thm:rgal-modules, $Q_8$ ha cinque rappresentazioni irriducibili su $\mathbb{R}$: i quattro caratteri lineari con $i, j \mapsto \pm 1$, e la rappresentazione $\mathbb{H}$ di grado $4$ del punto 1.
:::
