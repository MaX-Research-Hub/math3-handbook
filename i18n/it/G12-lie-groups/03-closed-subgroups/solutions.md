---
title: Risposte e soluzioni
source: content/G12-lie-groups/03-closed-subgroups/solutions.md
source_hash: "1c775054"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gsub-opening
1. Il punto $(t, 3t/5)$ appartiene a $\mathbb{Z}^2$ per la prima volta quando $t = 5$. Quindi la retta compie $5$ giri nella prima direzione e $3$ giri nella seconda.
2. $n = 12$, con altezza $-0.0294$.
3. Non è chiuso. La sua chiusura è la circonferenza di tutti i punti $(t, 0)$.
:::

::: answer chk:gsub-closed
1. Nell'ultimo passaggio. Gli elementi $\exp(m_kX_k)$ stanno in $H$, e il loro limite $\exp(tX)$ sta in $H$ perché $H$ è chiuso.
2. $\operatorname{Ad}(s)X = sXs^{-1} = X$ dice che $X$ commuta con $\operatorname{diag}(1, 1, 2)$. Quindi $X$ ha un blocco $2 \times 2$ e un blocco $1 \times 1$, e la dimensione è $5$.
3. Per l'@eq:gsub-slice si ha $H \cap W = \{e\}$, quindi per traslazione ogni punto di $H$ ha un intorno che non contiene altri punti di $H$. Per un insieme compatto $C$, l'insieme $C \cap H$ è compatto, poiché $H$ è chiuso. Ognuno dei suoi punti è aperto in esso, quindi è finito.
:::

::: answer chk:gsub-lie-subgroups
1. Per esempio $\{ (t, \sqrt 2 \, t) : |t| < 1/2 \}$. Contiene $(0, 0)$ e ogni intorno aperto di $T^2$ in $(0, 0)$ contiene punti di ritorno della retta con $|t| \ge 1$.
2. Sì. È numerabile, quindi come spazio discreto è una varietà di dimensione $0$ con base numerabile. L'inclusione è un'immersione e l'algebra di Lie è $0$.
3. $F(K)$ è un sottogruppo di Lie, e $K$ ha una base numerabile perché un numero finito di carte la ricopre. $F(K)$ è compatta, quindi è chiusa. Per la @prop:gsub-embedded-closed è immersa.
:::

::: answer chk:gsub-quotients
1. Un laterale è costituito da tutte le matrici con un dato determinante. La dimensione è $1$ e il gruppo è $\mathbb{R}^\times$, per il $\det$ e per la parte 2 del @cor:gsub-quotient-group.
2. $\mathfrak{h} = \mathfrak{g}$, quindi $G/H$ ha dimensione $0$. È un insieme discreto di punti.
3. L'omomorfismo $z \mapsto |z|$ da $\mathbb{C}^*$ su $\mathbb{R}_{>0}$.
:::

::: answer chk:gsub-orbits
1. Lo stabilizzatore di $e_1$ è formato dalle matrici con prima colonna $e_1$. La sua dimensione è $2$ e l'orbita $\mathbb{R}^2 \setminus \{0\}$ ha dimensione $4 - 2 = 2$. Lo stabilizzatore della retta è formato dalle matrici triangolari superiori. La sua dimensione è $3$ e l'orbita, la retta proiettiva, ha dimensione $1$.
2. È $O(n)$, con due componenti.
3. $16 - 4 - 1 - 1 = 10$.
:::

::: answer chk:gsub-bundles
1. La parte $\pi_1(SU(2)) \to \pi_1(SO(3)) \to \pi_0(H) \to \pi_0(SU(2))$ è $1 \to \pi_1(SO(3)) \to \{\pm I\} \to 1$. Quindi $\pi_1(SO(3))$ ha due elementi.
2. La parte $\pi_1(G/H) \to \pi_0(H) \to \pi_0(G)$ ha gruppi banali a tutte e due le estremità. Quindi $\pi_0(H)$ è banale.
3. L'applicazione $(m, h) \mapsto s(m)h$ è liscia. La sua inversa $g \mapsto \big( \pi(g), s(\pi(g))^{-1}g \big)$ è anch'essa liscia.
:::

::: answer chk:gsub-pi1
1. La sfera è $S^2$ e per il @lem:gsub-sphere-maps serve $m \ge 3$. Quindi $\pi_1(SO(2)) \to \pi_1(SO(3))$ è suriettiva ma non iniettiva.
2. $\mathbb{Z} \times \mathbb{Z}/2$, per la @prop:fgrp-product.
3. $V_2(\mathbb{C}^3) = SU(3)/SU(1) = SU(3)$.
:::

::: answer chk:gsub-polar
1. $A^*A = 4I$, quindi $P = 2I$ e $k = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. Nella forma $ke^X$ si ha $X = (\ln 2)I$.
2. Le condizioni sono la parte reale e la parte immaginaria di $\det A - 1$, e $\det A^* = \overline{\det A}$. Quindi il @thm:gsub-polar si applica con $K = SU(n)$, che è semplicemente connesso per il @thm:gsub-pi1-classical.
3. $K = U(1) \times U(1)$, le matrici unitarie diagonali. Quindi $\pi_1(U(1, 1)) \cong \mathbb{Z}^2$.
:::

::: answer chk:gsub-computing
1. $X_iv = e_i \times v$. Questi vettori generano il piano $v^\perp$, quindi la dimensione è $2$.
2. $(A^*)^{-1} = A$, quindi $X_1 = A$ e il programma si ferma dopo un passo.
3. $X_1 = \frac12(a + 1/a)I$, con errore $\frac12(a + 1/a) - 1 = (a - 1)^2/(2a)$. Qui $\tau = |a - 1|/(a + 1)$ e $2\tau^2/(1 - \tau^2) = 2(a - 1)^2/(4a)$, che è la stessa cosa.
:::

## Esercizi

::: solution exr:gsub-slopes
Il punto $(t, t/2)$ sta in $\mathbb{Z}^2$ esattamente quando $t$ è un multiplo di $2$. Quindi la retta di pendenza $1/2$ è una circonferenza di lunghezza $\sqrt{4 + 1} = \sqrt 5$, e è la propria chiusura. Il numero $\pi$ non è razionale, quindi le altezze $n\pi$ modulo $1$ sono tutte diverse. L'argomentazione dell'@ex:gsub-closures usava solo questo, quindi la chiusura della retta di pendenza $\pi$ è $T^2$.
:::

::: solution exr:gsub-stiefel-dimensions
$\dim O(4) - \dim O(2) = 6 - 1 = 5$ e $\dim U(3) - \dim U(1) = 9 - 1 = 8$. Contando: una matrice reale $4 \times 2$ ha $8$ elementi, e $A^{\mathsf{T}}A = I$ dà $3$ equazioni per la matrice simmetrica $A^{\mathsf{T}}A$. Una matrice complessa $3 \times 2$ ha $12$ elementi reali. La matrice hermitiana $A^*A$ dà $1 + 1 + 2 = 4$ equazioni reali.
:::

::: solution exr:gsub-su3-so3
$SO(3)$ è chiuso in $SU(3)$, quindi $SU(3)/SO(3)$ è una varietà di dimensione $8 - 3 = 5$. È l'immagine di uno spazio compatto, quindi è compatto. Lo spazio tangente è $\mathfrak{su}(3)/\mathfrak{so}(3)$. Una matrice $X = A + iB$ con $A, B$ reali appartiene a $\mathfrak{su}(3)$ esattamente quando $A$ è antisimmetrica e $B$ è simmetrica con traccia $0$. Quindi lo spazio tangente è isomorfo allo spazio delle matrici simmetriche reali $B$ con traccia $0$.
:::

::: solution exr:gsub-stabilizers-so3
Se $Ae_3 = e_3$, allora $A$ manda il piano $e_3^\perp$ in se stesso, e $A = \operatorname{diag}(B, 1)$ con $B \in SO(2)$. Il quoziente $SO(3)/SO(2)$ è l'orbita $S^2$. Se $A$ manda la retta in se stessa, allora $A = \operatorname{diag}(B, \varepsilon)$ con $\varepsilon = \pm 1$, $B \in O(2)$ e $\det B = \varepsilon$. Quindi lo stabilizzatore è isomorfo a $O(2)$. Il quoziente è l'insieme delle rette per l'origine, il piano proiettivo $\mathbb{R}P^2$.
:::

::: solution exr:gsub-hausdorff
Se $H$ è chiuso, usa il @thm:gsub-quotient. Se $G/H$ è uno spazio di Hausdorff, allora il suo punto $eH$ è un insieme chiuso. L'applicazione $\pi$ è continua, quindi $H = \pi^{-1}(eH)$ è chiuso.
:::

::: solution exr:gsub-connected-quotient
Supponi che $H$ e $G/H$ siano connessi. Nella successione $\pi_0(H) \to \pi_0(G) \to \pi_0(G/H)$ del @thm:gsub-exact-sequence il primo e l'ultimo insieme hanno un solo elemento. Quindi ogni elemento di $\pi_0(G)$ va al punto base e viene da $\pi_0(H)$. Quindi $\pi_0(G)$ ha un solo elemento. La inversa è falsa per $H$: $\mathbb{Z} \subset \mathbb{R}$ non è connesso. Per $G/H$ è vera, poiché $G/H$ è l'immagine continua di $G$.
:::

::: solution exr:gsub-complex-structures
Sia $J$ ortogonale con $J^2 = -I$. Allora $J^{\mathsf{T}} = J^{-1} = -J$. Quindi $u = Je_1$ è un vettore unitario con $u \cdot e_1 = 0$, un punto della sfera $S^2$ in $e_1^\perp = \mathbb{R}^3$. $J$ manda il piano $E$ generato da $e_1$ e $u$ in se stesso, e quindi $E^\perp$ in se stesso. Su $E^\perp$ è una rotazione di $90^\circ$ in una delle due direzioni. La base $e_1, u, w, Jw$ con $w \in E^\perp$ ha l'orientazione di $\mathbb{R}^4$ esattamente per una direzione. Quindi per ogni $u \in S^2$ esiste esattamente un $J$ con l'orientazione giusta.

Sia $\mathcal{J}$ l'insieme di queste matrici $J$. Il gruppo $SO(3)$ delle rotazioni di $\mathbb{R}^4$ che fissano $e_1$ agisce su $\mathcal{J}$ con $AJA^{-1}$, e l'applicazione $J \mapsto Je_1$ soddisfa $AJA^{-1}e_1 = A(Je_1)$. Poiché $SO(3)$ è transitiva su $S^2$ e l'applicazione è biiettiva, è transitiva su $\mathcal{J}$. Gli stabilizzatori di $J$ e di $Je_1$ sono uguali. Quindi per la @prop:gsub-orbit $\mathcal{J}$ è una sottovarietà regolare dello spazio delle matrici, come orbita compatta, e $\mathcal{J} \cong SO(3)/SO(2) \cong S^2$. Una riflessione di $\mathbb{R}^4$ trasforma $\mathcal{J}$ nell'insieme corrispondente all'altra orientazione. Lo spazio di tutte le matrici $J$ ortogonali è l'unione di due sfere disgiunte.
:::

::: solution exr:gsub-opq-compact
Il gruppo $K = O(p) \times O(q)$ delle matrici $\operatorname{diag}(B, C)$ è un sottogruppo compatto. Sia $L \supseteq K$ un sottogruppo compatto e $A \in L$. $R = \operatorname{diag}(-I_p, I_q) = -I_{p,q}$ sta in $K$. Da $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$ si ricava $A^{-1} = I_{p,q}A^{\mathsf{T}}I_{p,q}$. Quindi $B = RA^{-1}RA = A^{\mathsf{T}}A$ sta in $L$. È definita positiva. Se avesse un autovalore $\lambda \ne 1$, le potenze $B^m \in L$ con $m \in \mathbb{Z}$ sarebbero non limitate. Quindi $A^{\mathsf{T}}A = I$. Allora $A$ commuta con $I_{p,q}$, e $A \in K$ come nella dimostrazione del @cor:gsub-components.
:::

::: solution exr:gsub-gl-pi1
Per il @thm:gsub-polar, $GL(n, \mathbb{R}) \cong O(n) \times \mathfrak{p}$, dove $\mathfrak{p}$ è lo spazio delle matrici simmetriche. La componente dell'identità è $SO(n) \times \mathfrak{p}$. Per il @thm:gsub-pi1-classical il suo gruppo fondamentale è banale per $n = 1$, $\mathbb{Z}$ per $n = 2$ e $\mathbb{Z}/2$ per $n \ge 3$.
:::

::: solution exr:gsub-frames
$T^1S^2$ è la varietà di Stiefel $V_2(\mathbb{R}^3)$, l'insieme delle coppie $(p, v)$ di vettori ortonormali. Il gruppo $SO(3)$ agisce transitivamente. Se $A$ fissa $p$ e $v$, allora fissa $p \times v$, e $A = I$. Quindi $A \mapsto (Ae_1, Ae_2)$ è un diffeomorfismo $SO(3) \to T^1S^2$ per la @prop:gsub-orbit.

L'applicazione $(p, v) \mapsto p$ è $A \mapsto Ae_1$, un fibrato principale con gruppo $SO(2)$. Sia $s$ un inverso destro continuo. Allora $(p, h) \mapsto s(p)h$ è un omeomorfismo $S^2 \times SO(2) \to SO(3)$, con inverso $A \mapsto (Ae_1, s(Ae_1)^{-1}A)$. Ma $\pi_1(S^2 \times SO(2)) \cong \mathbb{Z}$ e $\pi_1(SO(3)) \cong \mathbb{Z}/2$, una contraddizione. Se un campo vettoriale continuo $X$ su $S^2$ non avesse zeri, allora $p \mapsto (p, X(p)/|X(p)|)$ sarebbe una tale applicazione. Quindi ogni campo vettoriale continuo su $S^2$ ha uno zero.
:::

::: solution exr:gsub-so12
Il gruppo conserva $c = x_0^2 - x_1^2 - x_2^2$. Per il @thm:gsub-polar è generato da $K = S(O(1) \times O(2))$ e dagli boost $e^X$. La matrice $D = \operatorname{diag}(-1, 1, -1)$ appartiene a $SO(1, 2)$. Le rotazioni di $(x_1, x_2)$ e i boost portano ogni punto in un punto con $x_2 = 0$ e poi lungo un'iperbole o un semidritto del piano di $x_0, x_1$. Troviamo così queste orbite:

| orbita | punto | stabilizzatore |
| --- | --- | --- |
| $\{0\}$ | $0$ | $SO(1, 2)$ |
| $c > 0$, tutte e due le falde | $(\sqrt c, 0, 0)$ | $SO(2)$ |
| $c = 0$, il cono privo di $0$ | $(1, 1, 0)$ | $\mathbb{R}$ |
| $c < 0$, una falda | $(0, 0, \sqrt{-c})$ | $SO(1, 1)$ |

La matrice $D$ scambia i due fogli e i due semi coni. Una matrice che fissa $(\sqrt c, 0, 0)$ manda il piano $x_0 = 0$ in se stessa, quindi è $\operatorname{diag}(1, B)$ con $B \in SO(2)$. Una matrice che fissa $(0, 0, \sqrt{-c})$ è $\operatorname{diag}(B, 1)$ con $B \in SO(1, 1)$. Sia $A$ una matrice che fissa $v = (1, 1, 0)$. Allora $A$ manda il piano $v^\perp$, generato da $v$ ed $e_2$, in se stesso, e $Ae_2 = \varepsilon e_2 + sv$ con $\varepsilon = \pm 1$. Sia $w = (1, -1, 0)$. I prodotti di $Aw$ con se stesso, con $v$ e con $Ae_2$ sono $0$, $2$ e $0$. Ponendo $Aw = \alpha v + \beta w + \gamma e_2$, il secondo dà $\beta = 1$, il terzo $\gamma = 2\varepsilon s$ e il primo $4\alpha = \gamma^2$. Quindi $\alpha = s^2$ e $\det A = \varepsilon$ dà $\varepsilon = 1$. Queste matrici formano un gruppo isomorfo a $\mathbb{R}$, parametrizzato da $s$.

La componente dell'identità non scambia i fogli. Le sue orbite sono $\{0\}$, i singoli fogli per $c > 0$, i due semi coni e gli iperboloidi con $c < 0$. Per questi ultimi lo stabilizzatore è la componente dell'identità di $SO(1, 1)$, che è isomorfa a $\mathbb{R}$. Gli altri stabilizzatori nella tabella appartengono alla componente dell'identità, tranne per $c = 0$ nel punto $0$.
:::

::: solution exr:gsub-sp-u
Sia $A \in Sp(2n, \mathbb{R}) \cap O(2n)$. Da $A^{\mathsf{T}}J_nA = J_n$ e $A^{\mathsf{T}} = A^{-1}$ si ricava $J_nA = AJ_n$. Scrivi un vettore di $\mathbb{R}^{2n}$ come $(x, y)$ e identificalo con $x + iy \in \mathbb{C}^n$. Allora $J_n(x, y) = (y, -x)$ è il prodotto per $-i$. Quindi le matrici ortogonali che commutano con $J_n$ sono le applicazioni lineari complesse che conservano $|x|^2 + |y|^2$, cioè $U(n)$. Viceversa, ognuna di queste applicazioni soddisfa $A^{\mathsf{T}}J_nA = J_n$. Il gruppo $Sp(2n, \mathbb{R})$ è definito da equazioni polinomiali e è stabile rispetto ad $A \mapsto A^{\mathsf{T}}$. Quindi per il @thm:gsub-polar $K = U(n)$ è un sottogruppo compatto massimale, e $Sp(2n, \mathbb{R}) \cong U(n) \times \mathfrak{p}$. Quindi è connesso con gruppo fondamentale $\pi_1(U(n)) \cong \mathbb{Z}$. Infine, $\dim \mathfrak{p} = n(2n + 1) - n^2 = n^2 + n$.
:::

::: solution exr:gsub-lagrangian
Su un sottospazio lagrangiano $L$ la forma $v^*w$ è reale. Quindi una base ortonormale dello spazio reale $L$ è una base ortonormale di $\mathbb{C}^n$ su $\mathbb{C}$, e esiste un $g \in U(n)$ tale che $L = g\mathbb{R}^n$. Viceversa ogni $g\mathbb{R}^n$ è lagrangiano. Quindi $U(n)$ agisce transitivamente. Una matrice unitaria che manda $\mathbb{R}^n$ in se stessa è reale, quindi lo stabilizzatore di $\mathbb{R}^n$ è $O(n)$, e $\Lambda(n) = U(n)/O(n)$.

$SU(n)$ è semplicemente connesso e $SO(n)$ è connesso. Per la successione esatta $\pi_1(SU(n)) \to \pi_1(SU(n)/SO(n)) \to \pi_0(SO(n))$, lo spazio $SU(n)/SO(n)$ è semplicemente connesso.

Per $h \in O(n)$ si ha $(\det h)^2 = 1$. Quindi $d(gO(n)) = (\det g)^2$ è un'applicazione liscia ben definita $d \colon \Lambda(n) \to U(1)$. Il cammino $\operatorname{diag}(e^{i\pi t}, 1, \dots, 1)$ con $0 \le t \le 1$ termina in $O(n)$. Definisce un laccio in $\Lambda(n)$ con $d = e^{2\pi it}$. Quindi $d_* \colon \pi_1(\Lambda(n)) \to \mathbb{Z}$ è suriettiva.

È iniettiva. Sia $\gamma$ un laccio nel punto base con $d_*[\gamma] = 0$ e sia $g$ un sollevamento di $\gamma$ in $U(n)$ con $g(0) = I$. Allora $(\det g(t))^2 = e^{i\varphi(t)}$ con una funzione continua $\varphi$ tale che $\varphi(0) = \varphi(1) = 0$. Poiché $\det g(0) = 1$, si ha $\det g(t) = e^{i\varphi(t)/2}$. Poni $g_s(t) = g(t)\operatorname{diag}(e^{-is\varphi(t)/2}, 1, \dots, 1)$. Le classi laterali di $g_s(t)$ formano un'omotopia di lacci da $\gamma$ al laccio di $g_1$, e $g_1(t) \in SU(n)$ con $g_1(1) = g(1) \in SO(n)$. Quindi $\gamma$ è omotopo all'immagine di un laccio di $SU(n)/SO(n)$, e questo laccio può essere contratto. Quindi $\pi_1(\Lambda(n)) \cong \mathbb{Z}$.
:::

::: solution exr:gsub-transitive-subgroup
$L$ è un sottogruppo chiuso, quindi è un gruppo di Lie, e agisce in modo liscio su $G/H$. Per ogni $g \in G$ esiste un $l \in L \cap gH$, e allora $l \cdot eH = gH$. Quindi l'azione è transitiva. Lo stabilizzatore di $eH$ in $L$ è $L \cap H$. Per la parte 3 della @prop:gsub-orbit, $L/(L \cap H) \to G/H$ è un diffeomorfismo. Questa dimostrazione non ha usato l'ipotesi che $G$ sia compatto.

Prendi le sfere dell'@eq:gsub-stiefel, con $H$ stabilizzatore di un versore $e$. Un sottogruppo $L$ incontra ogni classe laterale di $H$ esattamente quando è transitivo sulla sfera.

1. $G = SO(2n)$ e $L = SU(n)$ per $n \ge 2$: $S^{2n-1} = SO(2n)/SO(2n - 1) = SU(n)/SU(n - 1)$.
2. $G = SO(4n)$ e $L = Sp(n)$ per $n \ge 1$: $S^{4n-1} = SO(4n)/SO(4n - 1) = Sp(n)/Sp(n - 1)$.
3. $G = SU(2n)$ e $L = Sp(n)$ per $n \ge 2$: $S^{4n-1} = SU(2n)/SU(2n - 1) = Sp(n)/Sp(n - 1)$.
:::

::: solution exr:gsub-sphere-groups
1\. $SO(n)$ è transitiva su $S^{n-1}$ per $n \ge 2$, con stabilizzatore $SO(n - 1)$. $SO(1)$ è banale e $S^0$ ha due punti. $SU(n)$ è transitiva su $S^{2n-1}$ per $n \ge 2$, con stabilizzatore $SU(n - 1)$. $SU(1)$ è banale e $S^1$ non è un punto. $Sp(n)$ è transitiva su $S^{4n-1}$ per ogni $n \ge 1$, con stabilizzatore $Sp(n - 1)$. La dimostrazione che le azioni sono transitive si trova nella @sec:gsub-orbits: completa $v$ a una base ortonormale e cambia l'ultimo vettore se il determinante deve essere $1$.

2\. Sia $E$ lo spazio reale delle matrici $M = \begin{pmatrix} x & y \\ \bar y & -x \end{pmatrix}$ con $x \in \mathbb{R}$ e $y \in \mathbb{H}$, di dimensione $5$. Allora $M^2 = (x^2 + |y|^2)I$. Per un vettore unitario $v = (a, b) \in \mathbb{H}^2$ la matrice
$$ 2vv^* - I = \begin{pmatrix} |a|^2 - |b|^2 & 2a\bar b \\ 2b\bar a & |b|^2 - |a|^2 \end{pmatrix} $$
appartiene a $E$ con $x^2 + |y|^2 = (|a|^2 + |b|^2)^2 = 1$. Ogni vettore unitario $(x, y)$ di $E$ si ottiene così. Per $x \ne -1$ poni $a = \sqrt{(1 + x)/2}$ e $b = \bar y/(2a)$, e per $x = -1$ poni $a = 0$ e $b = 1$. Per $g \in Sp(2)$ si ha $g(2vv^* - I)g^* = 2(gv)(gv)^* - I$. Quindi $Sp(2)$ agisce sulla sfera unitaria $S^4$ di $E$, e transitivamente perché lo è sui vettori unitari $v$. Lo stabilizzatore di $2e_1e_1^* - I = \operatorname{diag}(1, -1)$ è formato dalle $g$ che commutano con questa matrice, le matrici diagonali. È $Sp(1) \times Sp(1)$, e $10 - 6 = 4$.

3\. $G/H \cong S^m$ per la @prop:gsub-orbit. Per $m \ge 3$ il gruppo $\pi_1(S^m)$ è banale e ogni applicazione $S^2 \to S^m$ è omotopica a un'applicazione costante (@lem:gsub-sphere-maps). Quindi il @thm:gsub-exact-sequence fornisce le successioni esatte
$$ 1 \to \pi_1(H) \to \pi_1(G) \to 1 , \qquad 1 \to \pi_0(H) \to \pi_0(G) = 1 . $$
Quindi $H$ è connesso con $\pi_1(H) \cong \pi_1(G)$. Sia $G = T^n = \mathbb{R}^n/\mathbb{Z}^n$. Sia $\mathfrak{h} \subseteq \mathbb{R}^n$ l'algebra di Lie di $H$. L'applicazione $\exp \colon \mathfrak{h} \to H$ è un omomorfismo e è suriettiva per il @thm:gexp-abelian. Quindi $H \cong \mathfrak{h}/\Lambda$ con $\Lambda = \mathfrak{h} \cap \mathbb{Z}^n$. Lo spazio $\mathfrak{h}$ è semplicemente connesso. Quindi la successione esatta di $\mathfrak{h} \to \mathfrak{h}/\Lambda$ dà $\Lambda \cong \pi_1(H) \cong \pi_1(T^n) \cong \mathbb{Z}^n$. Allora $\Lambda \subseteq \mathbb{Z}^n$ ha $n$ elementi che sono indipendenti su $\mathbb{Z}$. Sono anche indipendenti su $\mathbb{R}$, perché il loro determinante non è $0$. Quindi $\mathfrak{h} = \mathbb{R}^n$ e $H = G$, quindi $G/H$ è un punto e non $S^m$.
:::

::: solution exr:gsub-arcwise
Chiama $H-curva$ una curva $c$ come nell'esercizio, e sia $\mathfrak{h}$ l'insieme di tutti i $c'(0)$.

*$\mathfrak{h}$ è una sott'algebra.* Se $c, d$ sono curve in $H$, allora anche $c(t)d(t)$ lo è, con derivata $c'(0) + d'(0)$ in $0$. La curva $c(t)^{-1}$ dà $-c'(0)$. Per $\lambda > 0$ sia $\varphi \colon [0, 1] \to [0, 1]$ liscia con $\varphi(t) = \lambda t$ vicino a $0$. Allora $c(\varphi(t))$ dà $\lambda c'(0)$. Quindi $\mathfrak{h}$ è uno spazio vettoriale. Per $h \in H$ la curva $hd(t)h^{-1}$ dà $\operatorname{Ad}(h)\mathfrak{h} \subseteq \mathfrak{h}$. Quindi $\operatorname{Ad}(c(s))d'(0)$ è una curva in $\mathfrak{h}$. La sua derivata in $s = 0$ è $[c'(0), d'(0)]$ per il @thm:gliea-ad, quindi questa sta in $\mathfrak{h}$.

Per la @prop:lgp-subalgebra, che il Capitolo 4 dimostra completamente, esiste un sottogruppo di Lie connesso $H'$ di $G$ con algebra di Lie $\mathfrak{h}$. Mostriamo che $H = H'$.

*$H \subseteq H'$.* Sia $c$ una $H$-curva. Per $t < 1$ la curva $s \mapsto c(t)^{-1}c(t + s)$ ha valori in $H$ e parte da $e$. Dopo un cambio di parametro come sopra, è una $H$-curva. Quindi il vettore $X(t) = d(L_{c(t)^{-1}})c'(t)$ sta in $\mathfrak{h}$. Per $t = 1$ questo vale per continuità. Considera l'equazione $u'(t) = d(L_{u(t)})X(t)$ con $u(0) = e$ nel gruppo di Lie $H'$. Le sue soluzioni esistono per tempi che non dipendono dal punto iniziale, perché le traslazioni a sinistra portano soluzioni in soluzioni, e $[0, 1]$ è compatto. Quindi $u$ esiste su $[0, 1]$. In $G$ le curve $u$ e $c$ soddisfano la stessa equazione con la stessa condizione iniziale, quindi $c = u$ per la parte 3 del @lem:gexp-left-velocity. Quindi $c(1) \in H'$, e $c$ è liscia come curva in $H'$.

*$H' \subseteq H$.* Scegli le curve in $H$ $c_1, \dots, c_k$ tali che le $c_i'(0)$ formino una base di $\mathfrak{h}$. Per l'ultimo passo sono curve lisce in $H'$. Le estendiamo a curve lisce in $H'$ su un intervallo $(-\varepsilon, 1]$. L'applicazione $(t_1, \dots, t_k) \mapsto c_1(t_1) \cdots c_k(t_k)$ in $H'$ ha differenziale invertibile in $0$. Quindi in un intorno di $0$ è un diffeomorfismo su un insieme aperto di $H'$. L'immagine dei punti con tutte le $t_i > 0$ è un sottoinsieme aperto non vuoto di $H'$, e sta in $H$. Quindi $H$ è un sottogruppo di $H'$ con un punto interno. Per traslazione $H$ è aperto in $H'$. Poiché $H'$ è connesso, $H = H'$ per la @prop:gliea-components.

Se le curve sono solo continue, la dimostrazione è diversa. Le note la indicano.
:::

::: solution exr:gsub-cubic-orbits
L'algebra di Lie agisce con gli operatori $x_j\partial_i$ con $i \ne j$ e $x\partial_x - y\partial_y$, $y\partial_y - z\partial_z$, a meno del segno. La funzione `FormOrbitDimension` di `examples/G12/subgroups` costruisce queste otto matrici $10 \times 10$ e chiama `OrbitDimension`.

| forma | curva | dimensione |
| --- | --- | --- |
| $0$ | il piano intero | $0$ |
| $x^3$ | una retta triplice | $3$ |
| $x^2y$ | una retta doppia e una retta | $5$ |
| $x^3 + y^3$ | rette per un punto, due di loro complesse | $6$ |
| $xyz$ | un triangolo | $6$ |
| $x(x^2 + yz)$ | una conica e una retta secante | $7$ |
| $y(x^2 - yz)$ | una conica e una tangente | $7$ |
| $y^2z - x^3 - x^2z$ | una cubica con un punto doppio | $8$ |
| $y^2z - x^3$ | una cubica con una cuspide | $8$ |
| $x^3 + y^3 + z^3$ | una cubica liscia | $8$ |

La dimensione di un'orbita è al più $\dim SL(3, \mathbb{R}) = 8$. Quindi nessuna orbita è aperta nello spazio di dimensione $10$.
:::

::: solution exr:gsub-lean
Ogni punto $g$ esterno a $H$ ha l'intorno $\{ x : g^{-1}x \in H \}$. Se un $x$ di questo tipo appartenesse a $H$, allora $g = x(g^{-1}x)^{-1}$ appartrebbe a $H$.

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  rw [← isOpen_compl_iff, isOpen_iff_mem_nhds]
  intro g hg
  have h1 : (fun x => g⁻¹ * x) ⁻¹' (H : Set G) ∈ nhds g :=
    (h.preimage (by fun_prop)).mem_nhds (by simp [H.one_mem])
  filter_upwards [h1] with x hx hxH
  exact hg (by simpa using H.mul_mem hxH (H.inv_mem hx))
```
```
:::
