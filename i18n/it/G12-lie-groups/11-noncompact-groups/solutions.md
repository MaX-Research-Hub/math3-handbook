---
title: Risposte e soluzioni
source: content/G12-lie-groups/11-noncompact-groups/solutions.md
source_hash: "6b766cf0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ncss-opening
1. La prima colonna $(0, 1)$ ha lunghezza $1$. Quindi $k = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, $a = 1$ e $n = k^{-1}g = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
2. $g = \operatorname{diag}(2, \frac12)\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, quindi $k_1 = 1$, $D = \operatorname{diag}(2, \frac12)$ e $k_2$ è la rotazione di $90^\circ$.
3. Porta $i$ in $e^{2t}i$. La distanza è $\int dy/y = 2|t|$.
:::

::: answer chk:ncss-involuzione
1. Per il @lem:ncss-brackets $\theta$ vale $1$ su $\mathfrak{su}(2)$. Quindi $\mathfrak{k} = \mathfrak{su}(2) \oplus \mathfrak{so}(2)$ e $\mathfrak{p}$ è lo spazio delle matrici simmetriche di traccia $0$ nel secondo fattore.
2. Poiché $D^2 = 1$, è un automorfismo il cui quadrato è $1$. Vale $1$ sulle matrici $X = \operatorname{diag}(x, -x)$ e lì $-\kappa(X, X) = -8x^2 < 0$. Quindi $\kappa_\theta$ non è definita positiva.
:::

::: answer chk:ncss-cartan
1. $g^Tg = \operatorname{diag}(\frac14, 4)$. Quindi $\exp X = \operatorname{diag}(\frac12, 2)$, $X = \operatorname{diag}(-\log2, \log2)$ e $k = g\exp(-X) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.
2. $K = G$ significa $\mathfrak{p} = 0$, quindi $\theta = 1$. Sono i gruppi la cui algebra di Lie $\mathfrak{g}$ è compatta.
3. È compatto, quindi è coniugato a un sottogruppo finito di $SO(2)$ (per il @thm:ncss-maximal-compact). Un gruppo finito di rotazioni del piano è generato dalla sua rotazione positiva minima.
:::

::: answer chk:ncss-restricted
1. $SL(2, \mathbb{R})$: $\mathfrak{a} = \{\operatorname{diag}(t, -t)\}$, $W = \{\pm1\}$ e $\rho = t$, metà della radice $2t$. $SL(3, \mathbb{R})$: $\mathfrak{a}$ è lo spazio delle matrici diagonali di traccia $0$, $W$ è il gruppo delle permutazioni dei tre elementi e $\rho = \frac12((t_1 - t_2) + (t_2 - t_3) + (t_1 - t_3)) = t_1 - t_3$.
2. Sì: $\mathfrak{so}(1, 6)$ ha una sola radice positiva, con molteplicità $6 - 1 = 5$ (@ex:ncss-lorentz).
:::

::: answer chk:ncss-iwasawa
1. Per $SL(n, \mathbb{C})$: $K = SU(n)$, $A$ è formato dalle matrici diagonali positive di determinante $1$ e $N$ dalle matrici triangolari superiori complesse con tutti uno sulla diagonale. Per un gruppo compatto $K = G$, mentre $A$ e $N$ sono banali.
2. La prima colonna è $(1, 1)$. Quindi $k = \frac{1}{\sqrt2}\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$, $a = \operatorname{diag}(\sqrt2, \frac{1}{\sqrt2})$ e $n = \begin{pmatrix} 1 & \frac12 \\ 0 & 1 \end{pmatrix}$.
:::

::: answer chk:ncss-haar
1. La radice $2t$ ha molteplicità $2$, quindi $2\rho(H) = 4t$ per $H = \operatorname{diag}(t, -t)$. Le densità sono $e^{4t}$ e $\sinh^2(2t)$.
2. Allora $\mathfrak{a}^+ = \{0\}$ e il prodotto è vuoto. La formula dice che $\int_G f$ è una costante moltiplicata per $\int_K\int_K f(k_1k_2)\,dk_1\,dk_2$. Questo è vero perché l'integrale interno non dipende da $k_2$.
3. Se $Z(G)$ è infinito, allora $K$ non è compatto e ha misura infinita. L'applicazione $(k_1, H, k_2) \mapsto k_1\exp(H)k_2$ assume lo stesso valore lungo le orbite di $M \supseteq Z(G)$. Quindi il secondo membro conta ogni punto infinite volte, ed è $\infty$ per ogni $f \ge 0$ non nullo quasi dappertutto.
:::

::: answer chk:ncss-bruhat
1. Per $w = 1$ si ha $B$, le matrici con $g_{21} = 0$. L'altro insieme è formato dalle matrici con $g_{21} \ne 0$.
2. Il punto $p_0$ è la retta di $e_1$. Il suo stabilizzatore ha i blocchi $1, 2$, quindi $I = \{t_2 - t_3\}$. La retta $L_0$ è il piano di $e_1, e_2$. Il suo stabilizzatore ha i blocchi $2, 1$, quindi $I = \{t_1 - t_2\}$.
3. I ranghi $r_{ij}$ sono $1, 2, 3$ per $i = 1$, poi $1, 2, 2$ per $i = 2$, e $0, 1, 1$ per $i = 3$. Quindi $w(1) = 2$, $w(2) = 3$ e $w(3) = 1$.
:::

::: answer chk:ncss-real-forms
1. $K = Sp(1) \times Sp(1)$, il rango reale è $1$ e le radici sono $\pm2t_1$ con molteplicità $3$. Anche l'algebra $\mathfrak{so}(1, 4)$ ha una coppia di radici con molteplicità $3$, e $\dim\mathfrak{k} = 6$ in tutti e due i casi.
2. Sì. Con $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ottieni $J\operatorname{diag}(2, \frac12)J^{-1} = \operatorname{diag}(\frac12, 2)$.
3. L'algebra di Lie non è semplice. La proiezione su $SU(2)$ è una rappresentazione unitaria non banale.
:::

::: answer chk:ncss-computing
1. Gli autovalori positivi sono $1$ con molteplicità $4$ (da $t_1$ e $t_2 - t_1$), $2$ con molteplicità $3$ (da $t_2$ e $2t_1$), $3$ con molteplicità $2$ e $4$ con molteplicità $1$. Quelli negativi sono gli stessi, e $0$ ha molteplicità $4$. Radici diverse hanno lo stesso valore, quindi gli autospazi sono somme di spazi delle radici.
2. Per $\varepsilon \ne 0$ l'elemento $g_{21}$ non è $0$, quindi $w$ è lo scambio tra $1$ e $2$, mentre per $\varepsilon = 0$ è $1$. I fattori $k, a, n$ sono funzioni continue di $g$, quindi convergono a $1$.
:::

::: answer chk:ncss-link-g8
1. Esattamente se $[X, Y] = 0$, perché $\kappa$ è definita negativa su $\mathfrak{k}$.
2. È il rango reale $n - 1$.
3. No. Il rango reale è $2$, quindi esiste un piatto massimale di dimensione $2$ in cui la curvatura è $0$.
:::

## Esercizi

::: solution exr:ncss-shear
La prima colonna è $e_1$ e ha lunghezza $1$, quindi $k = a = 1$ e $n = g$.

Vale $g^Tg = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ con traccia $3$ e determinante $1$. La sua radice quadrata positiva è $p = \frac{1}{\sqrt5}(g^Tg + 1) = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}$, perché $(g^Tg)^2 = 3g^Tg - 1$ dà $(g^Tg + 1)^2 = 5g^Tg$. Allora
$$ k = gp^{-1} = \frac{1}{\sqrt5}\begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix} , $$
la rotazione di $-26.57^\circ$.

Gli autovalori di $g^Tg$ sono $\frac{3 \pm \sqrt5}{2}$, quindi $D = \operatorname{diag}(\varphi, 1/\varphi)$ con $\varphi = 1.6180$. Un autovettore unitario di $g^Tg$ relativo a $\varphi^2$ è $(1, \varphi)/\sqrt{1 + \varphi^2} = (0.5257, 0.8507)$. È la prima riga di $k_2$. Quindi
$$ k_2 = \begin{pmatrix} 0.5257 & 0.8507 \\ -0.8507 & 0.5257 \end{pmatrix} , \qquad k_1 = kk_2^{-1} = \begin{pmatrix} 0.8507 & -0.5257 \\ 0.5257 & 0.8507 \end{pmatrix} . $$
:::

::: solution exr:ncss-sopq
L'equazione $X^TS + SX = 0$ dà $X^T = -SXS$, quindi $\theta X = SXS = -X^T$. L'algebra è semisemplice con centro $0$ per $p + q \ge 3$, e contiene $X^T = -\theta X$ con $X$. Per la @prop:ncss-star $\theta$ è un'involuzione di Cartan.

Nei blocchi $X = \begin{pmatrix} A & C \\ C^T & D \end{pmatrix}$ con $A$ e $D$ antisimmetriche e una qualsiasi matrice $C$ di dimensione $p \times q$. L'applicazione $\theta$ cambia il segno di $C$. Quindi $\mathfrak{k} = \mathfrak{so}(p) \oplus \mathfrak{so}(q)$ ha dimensione $\frac{p(p - 1)}{2} + \frac{q(q - 1)}{2}$, e $\mathfrak{p}$ è lo spazio delle matrici con $A = D = 0$, di dimensione $pq$.
:::

::: solution exr:ncss-ranks
*$SL(n, \mathbb{C})$.* $\mathfrak{p}$ è lo spazio delle matrici hermitiane di traccia $0$. Matrici hermitiane che commutano ammettono una base ortonormale comune di autovettori. Quindi le matrici diagonali reali di traccia $0$ formano un sottospazio abeliano massimale, e il rango è $n - 1$.

*$SO(1, n)_0$.* $\mathfrak{p}$ è formato dalle matrici $X_v = \begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$, e il blocco in basso a destra di $[X_v, X_w]$ è $vw^T - wv^T$. Questo è $0$ solo per vettori paralleli. Quindi il rango è $1$.

*$SU(p, q)$ con $p \le q$.* $\mathfrak{p}$ è formato dalle matrici $X_C = \begin{pmatrix} 0 & C \\ C^* & 0 \end{pmatrix}$ con $C$ matrice complessa $p \times q$. Sia $\mathfrak{a}$ lo spazio di quelle con $C = (T, 0)$ e $T$ reale e diagonale. Queste matrici commutano. Supponi che $T$ abbia elementi positivi distinti $t_i$ e che $X_{C'}$ commuti con $X_C$. Allora $CC'^* = C'C^*$ e $C^*C' = C'^*C$. Scrivi $C' = (Y, Z)$. La seconda equazione dà $TZ = 0$ e $TY = Y^*T$, e la prima dà $TY^* = YT$. Quindi $T^2Y = TY^*T = YT^2$ e $Y$ è diagonale. Allora $TY = Y^*T$ mostra che $Y$ è reale. Quindi $\mathfrak{a}$ è massimale e il rango è $p = \min(p, q)$.
:::

::: solution exr:ncss-permutation
I ranghi sono $r_{11}, r_{12}, r_{13} = 1, 2, 3$. Per le ultime due righe sono $1, 1, 2$, perché le righe $(2, 2)$ e $(1, 1)$ sono parallele. Per l'ultima riga sono $1, 1, 1$. Nella prima colonna tutti e tre i ranghi sono $1$, quindi $w(1) = 3$. Per $j = 2$ i ranghi aumentano solo per $i = 1$, quindi $w(2) = 1$. Per il resto si ha $w(3) = 2$.

Con le operazioni sulle colonne: l'elemento non nullo più in basso della prima colonna sta nella riga $3$. Sottrai la prima colonna dalle altre. Ottieni $\begin{pmatrix} 1 & -1 & 0 \\ 2 & 0 & -1 \\ 1 & 0 & 0 \end{pmatrix}$. Gli elementi non nulli più in basso delle colonne ora stanno nelle righe $3, 1, 2$. Quindi $w = 312$. Ha le inversioni $(1, 2)$ e $(1, 3)$, e la cella ha dimensione $2$.
:::

::: solution exr:ncss-so12
*Parte 1.* Sia $X$ la matrice con $Xe_0 = e_2$, $Xe_1 = -e_2$ e $Xe_2 = v$. Sta in $\mathfrak{so}(1, 2)$: la sua prima riga e la sua prima colonna coincidono e il suo blocco nelle ultime due coordinate è antisimmetrico. Qui $X^2e_0 = v$, $X^2e_1 = -v$, $X^2e_2 = Xv = 0$, quindi $X^3 = 0$ e $e^{xX} = 1 + xX + \frac{x^2}{2}X^2 = n_x$. Quindi gli $n_x$ formano un sottogruppo di $G$ e $n_xv = v$.

Il boost $a_s$ conserva il piano di $e_0, e_1$, quindi $a_s(e_0 - e_1) = e^{-s}(e_0 - e_1)$. La matrice $a_sXa_s^{-1}$ manda $e_2$ in $e^sv$, $v$ in $0$ e $e_0 - e_1$ in $e^s \cdot 2e_2$. Quindi è $e^sX$, e $a_sn_xa_s^{-1} = n_{e^sx}$. Le derivate $H$ di $a_s$ e $X$ soddisfano $[H, X] = X$. Poiché il rango reale è $1$ e la molteplicità è $1$ (@ex:ncss-lorentz), $\mathbb{R}H$ è uno spazio $\mathfrak{a}$, e $\mathfrak{n} = \mathbb{R}X$ per la camera con $s > 0$. Quindi $G = KAN$ per il @thm:ncss-iwasawa.

*Parte 2.* Vale $gv = ka_sv = e^skv$. La rotazione $k$ lascia invariante la prima coordinata, ed è $1$ su $v$. Il boost manda $e_0$ in $\cosh u\,e_0 + \sinh u\,e_2$ e $e_2$ in $\sinh u\,e_0 + \cosh u\,e_2$, e fissa $e_1$. Quindi $gv = (\cosh u, 1, \sinh u)$. Quindi $e^s = \cosh u$, e $k$ trasforma $e_1$ in $(1, \sinh u)/\cosh u$. È la rotazione dell'angolo $\vartheta$ con $\cos\vartheta = 1/\cosh u$ e $\sin\vartheta = \tanh u$. L'ultima riga di $a_sn_x$ è $(x, -x, 1)$. L'ultima riga di $k^{-1}g$ è $-\sin\vartheta$ volte la seconda riga di $g$ più $\cos\vartheta$ volte la terza, cioè $(\tanh u, -\tanh u, 1)$. Quindi $x = \tanh u$.
:::

::: solution exr:ncss-half-plane
*Parte 1.* L'immagine di $\infty$ è $a/c$. È $\infty$ esattamente quando $c = 0$, cioè esattamente quando la matrice sta in $B$. La rotazione con prima colonna $(\cos\varphi, \sin\varphi)$ manda $\infty$ in $\cot\varphi$, che assume tutti i valori in $\mathbb{R} \cup \{\infty\}$. Quindi $G/B$ è l'immagine della circonferenza $K$, e $K \cap B = \{\pm1\}$. Quindi $G/B = K/\{\pm1\}$ è una circonferenza.

*Parte 2.* Un elemento di $AN = NA$ è $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}\operatorname{diag}(\alpha, 1/\alpha)$ con $\alpha > 0$, e porta $i$ in $x + \alpha^2i$. Quindi $x$ è la parte reale di $\tau$, e $\alpha$ è la radice quadrata della parte immaginaria. Per $\tau = 3 + 4i$ ottieni
$$ \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix} = \begin{pmatrix} 2 & \frac32 \\ 0 & \frac12 \end{pmatrix} . $$
:::

::: solution exr:ncss-roots-su21
L'algebra $\mathfrak{su}(2, 1)$ è formata dalle matrici $X = \begin{pmatrix} A & c \\ c^* & d \end{pmatrix}$ con un blocco $2 \times 2$ antihermitiano $A$, $c \in \mathbb{C}^2$ e $d = -\operatorname{tr} A$. Sia
$$ X_z = \begin{pmatrix} 0 & z & 0 \\ -\bar z & 0 & \bar z \\ 0 & z & 0 \end{pmatrix} , \qquad Y = i\begin{pmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ 1 & 0 & -1 \end{pmatrix} , \qquad U = i\operatorname{diag}(1, -2, 1) , $$
con $z \in \mathbb{C}$. Tutte stanno nell'algebra. Il prodotto $HX$ scambia la prima e la terza riga di $X$ e mette $0$ nella seconda, e $XH$ fa lo stesso con le colonne. Quindi
$$ HX_z = \begin{pmatrix} 0 & z & 0 \\ 0 & 0 & 0 \\ 0 & z & 0 \end{pmatrix} , \quad X_zH = \begin{pmatrix} 0 & 0 & 0 \\ \bar z & 0 & -\bar z \\ 0 & 0 & 0 \end{pmatrix} , \quad HY = Y , \quad YH = -Y . $$
Quindi $[H, X_z] = X_z$, $[H, Y] = 2Y$ e $[H, U] = 0$. L'applicazione $\theta X = -X^*$ dà $\theta X_z$ e $\theta Y$ con autovalori $-1$ e $-2$. Gli autospazi relativi a $1$, $2$, $-1$, $-2$ e $0$ hanno almeno le dimensioni $2$, $1$, $2$, $1$ e $2$ (da $H$ e $U$). La somma è $8 = \dim\mathfrak{su}(2, 1)$, quindi queste sono le dimensioni.

Il nucleo di $\operatorname{ad} H$ è generato da $H \in \mathfrak{p}$ e $U \in \mathfrak{k}$. Quindi $\mathfrak{a} = \mathbb{R}H$ è abeliano massimale in $\mathfrak{p}$, $\mathfrak{m} = \mathbb{R}U$ e $\Phi = \{\pm\lambda, \pm2\lambda\}$. Il gruppo di Weyl di un sistema su una retta è $\{1, -1\}$.
:::

::: solution exr:ncss-order-three
Vale $c^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$ e $c^3 = 1$. Quindi
$$ cc^T = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} , \quad c^2(c^2)^T = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \quad S = \frac13\begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix} . $$
In questo gruppo le matrici stesse possono prendere il posto di $\operatorname{Ad}(G)$. Il determinante di $S$ è $\frac43$. Per un $p$ positivo con $\det p = 1$ la matrice $p^{-1/2}Sp^{-1/2}$ ha determinante $\frac43$ e la sua traccia è $f(p)$. La traccia di una matrice $2 \times 2$ positiva è almeno $2$ volte la radice quadrata del determinante, con uguaglianza solo per un multiplo di $1$. Quindi il minimo è $2\sqrt{4/3} = 4/\sqrt3 = 2.3094$ e lo ottieni solo in $p_0 = S/\sqrt{4/3} = \frac{1}{\sqrt3}\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.

Sia $A = p_0^{1/2}$. Da $cp_0c^T = p_0$ vedi che $A^{-1}cA$ è ortogonale e il suo determinante è $1$. Quindi $A^{-1}CA \subseteq SO(2)$. La traccia di $c$ è $-1$, quindi $A^{-1}cA$ è una rotazione di $120^\circ$ o $-120^\circ$.
:::

::: solution exr:ncss-finite-field
La dimostrazione del @thm:ncss-bruhat usa solo operazioni sulle colonne e ranghi, quindi il teorema vale per $SL(n, \mathbb{F})$ su ogni campo $\mathbb{F}$. Per la parte 3 l'applicazione $N_w \times B \to BwB$, $(u, b) \mapsto u\dot wb$, è biiettiva, e $|N_w| = q^{\ell(w)}$. Quindi $|BwB| = q^{\ell(w)}|B|$.

Il gruppo $SL(n, \mathbb{F})$ agisce in modo transitivo sulle bandiere: una base di $\mathbb{F}^n$ adattata a una bandiera diventa l'insieme delle colonne di una matrice di determinante $1$ se moltiplichi un vettore per un numero. Lo stabilizzatore della bandiera standard è $B$. Quindi il numero di bandiere è $|G|/|B| = \sum_w q^{\ell(w)}$.

D'altra parte scegli $V_1$, una retta in $\mathbb{F}^n$, in $\frac{q^n - 1}{q - 1}$ modi. Il resto della bandiera è una bandiera in $\mathbb{F}^n/V_1 \cong \mathbb{F}^{n - 1}$. Per induzione il numero di bandiere è il prodotto dell'@eq:ncss-flag-count.
:::

::: solution exr:ncss-ball-growth
Dall'@eq:ncss-ball $\mu_G(B_r) = \pi(e^r - e^{-r})^2 = \pi e^{2r}(1 - e^{-2r})^2$. Il rapporto è $(1 - e^{-2r})^2 \to 1$.

Per $g = k_1\operatorname{diag}(e^t, e^{-t})k_2$ si ha $|g|^2 = e^{2t} + e^{-2t} = 2\cosh 2t$, perché le rotazioni conservano la somma dei quadrati. Quindi $\log|g| \le r$ significa $\cosh 2t \le \frac12e^{2r}$. Se $2r < \log 2$, l'insieme è vuoto. Per $2r \ge \log 2$ è l'insieme dei $g$ che spostano $i$ di al più $d$ con $\cosh d = \frac12e^{2r}$, e il suo volume è $2\pi(\cosh d - 1) = \pi e^{2r} - 2\pi$. La crescita è la stessa.
:::

::: solution exr:ncss-big-cell
Il numero $r_{ij}(\dot w_0)$ conta i valori $l \le j$ tali che $n + 1 - l \ge i$. Quindi è $\min(j, n + 1 - i)$, il rango massimo che un angolo di questa dimensione può avere. Per la dimostrazione del @thm:ncss-bruhat si ha $g \in Bw_0B$ esattamente quando tutti i valori $r_{ij}(g)$ sono quelli indicati.

Se lo sono, prendi $i = n + 1 - j$: l'angolo $j \times j$ ha rango $j$ e il suo determinante non è $0$. Viceversa, supponi che questi determinanti siano non nulli per ogni $j < n$. Per $j = n$ l'angolo è $g$, con determinante $1$. Considera l'angolo con le righe $i, \dots, n$ e $j$ colonne, e poni $m = \min(j, n + 1 - i)$. Contiene l'angolo in basso a sinistra $m \times m$, che ha rango $m$. Quindi $r_{ij}(g) = m$.
:::

::: solution exr:ncss-p-generates
Sia $\mathfrak{h} = \mathfrak{p} + [\mathfrak{p}, \mathfrak{p}]$. Per l'identità di Jacobi $[\mathfrak{k}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{p}]$, e $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$. Inoltre $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{h}$ e $[\mathfrak{p}, [\mathfrak{p}, \mathfrak{p}]] \subseteq [\mathfrak{p}, \mathfrak{k}] \subseteq \mathfrak{p}$. Quindi $\mathfrak{h}$ è un ideale. Non è $0$, perché $\mathfrak{g}$ non è compatta. Quindi $\mathfrak{h} = \mathfrak{g}$, e la parte di $\mathfrak{h}$ in $\mathfrak{k}$ è $[\mathfrak{p}, \mathfrak{p}]$.

Per $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ lo spazio $\mathfrak{p}$ sta nel secondo fattore e genera solo questo fattore.
:::

::: solution exr:ncss-overgroups
Poiché $BQB = Q$, il gruppo $Q$ è unione di insiemi $BwB$. Sia $V$ l'insieme di questi $w$. Se $w, w' \in V$, allora $\dot w\dot w'$ e $\dot w^{-1}$ stanno in $Q$, quindi $V$ è un sottogruppo del gruppo $S_3$ delle permutazioni.

Sia $w \in V$ e $i < j$ con $w(i) > w(j)$. Allora $\dot w(1 + xE_{ij})\dot w^{-1} = 1 \pm xE_{w(i)w(j)}$ sta in $Q$ per ogni $x$. Questa è una matrice triangolare inferiore.

Se $V$ contiene $w = 321$, ottieni gli elementi $(3, 2)$, $(3, 1)$ e $(2, 1)$. Se $V$ contiene un 3-ciclo, contiene $231$ e $312$. Il primo dà $(2, 1)$ e $(3, 1)$, e il secondo dà $(3, 1)$ e $(3, 2)$. In tutti e due i casi $Q$ contiene tutte le matrici $1 + xE_{ij}$ con $i \ne j$. Generano $SL(3, \mathbb{R})$, quindi $Q = G$.

Gli altri sottogruppi di $S_3$ sono $\{1\}$, $\{1, 213\}$ e $\{1, 132\}$. Per il primo $Q = B$. Per il secondo $Q = B \cup B\dot wB$ con $w = 213$. Il gruppo delle matrici a blocchi triangolari superiori con i blocchi $2, 1$ contiene $B$, e le sue uniche matrici di permutazione sono, a meno di segni, quelle di $1$ e $213$. Quindi è anche $B \cup B\dot wB$, e $Q = P_I$ con $I = \{t_1 - t_2\}$. Allo stesso modo il terzo sottogruppo dà i blocchi $1, 2$. Quindi non abbiamo avuto bisogno che $Q$ fosse chiuso.
:::

::: solution exr:ncss-normalizer
Supponi che $g = k\exp X$ normalizzi $K$, con $X \in \mathfrak{p}$. Allora $\exp X$ normalizza $K$. Sia $l \in K$. L'elemento $\exp(X)l\exp(-X)$ sta in $K$, quindi $\Theta$ del @thm:ncss-cartan lo fissa, e
$$ \exp(X)\,l\exp(-X) = \exp(-X)\,l\exp(X) . $$
Quindi $l$ commuta con $\exp(2X)$. Questo significa $\exp(2\operatorname{Ad}(l)X) = \exp(2X)$. L'applicazione $\exp$ è iniettiva su $\mathfrak{p}$, quindi $\operatorname{Ad}(l)X = X$ per ogni $l \in K$. Quindi $[U, X] = 0$ per $U \in \mathfrak{k}$.

Sia $Y \in \mathfrak{p}$. Allora $[X, Y] \in \mathfrak{k}$, e $\kappa([X, Y], U) = \kappa(Y, [U, X]) = 0$ per ogni $U \in \mathfrak{k}$. Poiché $\kappa$ è definita negativa su $\mathfrak{k}$, si ha $[X, Y] = 0$. Quindi $X$ sta nel centro di $\mathfrak{g}$, che è $0$, e $g = k$.
:::

::: solution exr:ncss-kostant
*Parte 1.* Sia $t = t_1 = -t_2$. Sia la prima colonna di $k$ uguale a $(\cos\varphi, \sin\varphi)$. Il primo elemento della parte $A$ di $ak$ è la lunghezza della prima colonna, quindi $y(k) = \operatorname{diag}(s, -s)$ con
$$ e^{2s} = e^{2t}\cos^2\varphi + e^{-2t}\sin^2\varphi . $$
Questa è una funzione continua di $\varphi$ con minimo $e^{-2t}$ e massimo $e^{2t}$. Quindi $s$ assume esattamente i valori in $[-t, t]$.

*Parte 2.* Sia $ak = k'a'n'$ e siano $a'_1, \dots, a'_n$ gli elementi di $a'$. Per un insieme $J = \{j_1 < \dots < j_m\}$ sia $e_J = e_{j_1} \wedge \dots \wedge e_{j_m}$ in $\bigwedge^m\mathbb{R}^n$. Poiché $a'n'$ è triangolare superiore, il coefficiente di $e_J$ in $\bigwedge^m(a'n')e_J$ è il prodotto degli $a'_j$ con $j \in J$. Le applicazioni $\bigwedge^m k$ e $\bigwedge^m k'$ sono ortogonali. Quindi il prodotto è al più la norma di $\bigwedge^m(ak) = \bigwedge^m(k'a'n')$, che è la norma di $\bigwedge^m a$, cioè $e^{t_1 + \dots + t_m}$. Quindi per $y = y(k)$
$$ \sum_{j \in J} y_j \le t_1 + \dots + t_m \quad \text{per } |J| = m , \qquad \sum_{j = 1}^n y_j = 0 = \sum_{j = 1}^n t_j . $$

Supponi che $y$ non stia nell'inviluppo convesso $C$ dei $wH$. Allora esiste un vettore $c$ tale che $\sum c_jy_j > \sum c_jz_j$ per ogni $z \in C$. Sia $\pi$ una permutazione con $c_{\pi(1)} \ge \dots \ge c_{\pi(n)}$. Per una somma per parti e le disuguaglianze sopra
$$ \sum_j c_{\pi(j)}y_{\pi(j)} = \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} y_{\pi(j)} \le \sum_{m < n} (c_{\pi(m)} - c_{\pi(m + 1)})\sum_{j \le m} t_j = \sum_j c_{\pi(j)}t_j . $$
Il secondo membro è $\sum c_jz_j$ per il punto $z = wH$ con $z_{\pi(j)} = t_j$. Questa è una contraddizione.
:::

::: solution exr:ncss-self-adjoint
*Un gruppo compatto.* Sia $\theta$ un'involuzione di Cartan di $\mathfrak{g} \subseteq \mathfrak{gl}(n, \mathbb{R})$, con $\mathfrak{k}$ e $\mathfrak{p}$. In $\mathfrak{gl}(n, \mathbb{C})$ sia $\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$. Questa è un'algebra di Lie reale. Se $X + iY = 0$ con matrici reali $X$ e $Y$, allora $X = Y = 0$. Quindi $\mathfrak{g} \oplus i\mathfrak{g}$ è la complessificazione di $\mathfrak{g}$ e $\mathfrak{u}$ ne è una forma reale. La sua forma di Killing è definita negativa, perché $\kappa(iX, iX) = -\kappa(X, X)$. Sia $U$ il sottogruppo di Lie connesso di $GL(n, \mathbb{C})$ con algebra di Lie $\mathfrak{u}$. L'algebra $\mathfrak{u}$ è compatta con centro $0$, quindi è l'algebra di un gruppo di Lie compatto (@thm:lhaa-compact-algebra). Per il @thm:ccls-weyl-finite il gruppo di rivestimento universale della componente dell'identità è compatto. $U$ è un quoziente di questo gruppo semplicemente connesso, quindi $U$ è compatto.

*Un prodotto scalare.* Con la media su $U$ ottieni un prodotto scalare hermitiano $\langle v, w \rangle$ su $\mathbb{C}^n$ che $U$ lascia invariante. Gli elementi di $\mathfrak{u}$ sono antihermitiani rispetto a questo prodotto. Quindi $X \in \mathfrak{k}$ è antihermitiano e $X \in \mathfrak{p}$ è hermitiano, poiché $iX$ è antihermitiano. Sia $b(v, w) = \operatorname{Re}\langle v, w \rangle$ per $v, w \in \mathbb{R}^n$. Questo è un prodotto scalare su $\mathbb{R}^n$. Le matrici in $\mathfrak{g}$ sono reali, quindi quelle in $\mathfrak{k}$ sono antisimmetriche e quelle in $\mathfrak{p}$ sono simmetriche rispetto a $b$.

*Il coniugio.* Scegli $h \in GL(n, \mathbb{R})$ con $b(v, w) = (hv)^Thw$. La trasposta di $X$ rispetto a $b$ è $h^{-1}(hXh^{-1})^Th$. Quindi $(hXh^{-1})^T = \mp hXh^{-1}$ per $X \in \mathfrak{k}$ e per $X \in \mathfrak{p}$. Quindi $h\mathfrak{g}h^{-1}$ contiene la trasposta di ogni suo elemento. Il gruppo $hGh^{-1}$ è generato dalle matrici $e^{X}$ con $X \in h\mathfrak{g}h^{-1}$, e $(e^X)^T = e^{X^T}$. Quindi contiene $g^T$ per ogni $g$.
:::

::: solution exr:ncss-hexagon
Una rotazione casuale è il fattore $k$ di una matrice con elementi normali indipendenti, perché la legge di una matrice di questo tipo non cambia rispetto alle rotazioni a sinistra. Se il suo determinante è negativo, scambia prima due righe. Poi applica il passo 1 dell'@alg:ncss-factor a $ak$ e prendi i logaritmi degli elementi diagonali.

Tutti i $2000$ punti stanno nell'esagono i cui vertici sono le sei permutazioni di $(1, \frac14, -\frac54)$. Nella nostra prova la prima coordinata varia da $-1.2013$ a $0.9996$, quindi i punti si avvicinano agli estremi $-\frac54$ e $1$. Il test `TestConvexity` del pacchetto verifica le disuguaglianze nella soluzione dell'@exr:ncss-kostant per ogni punto.
:::

::: solution exr:ncss-lean
Se $c = g_{21} \ne 0$, possiamo prendere $b = \begin{pmatrix} 1 & g_{11}/c \\ 0 & 1 \end{pmatrix}$ e $b' = \begin{pmatrix} c & g_{22} \\ 0 & 1/c \end{pmatrix}$. Il prodotto $bwb'$ è $g$ perché $g_{11}g_{22} - 1 = g_{12}c$.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.LinearCombination

open Matrix

example {F : Type*} [Field F] (g : Matrix (Fin 2) (Fin 2) F) (hg : g.det = 1) :
    g 1 0 = 0 ∨ ∃ b b' : Matrix (Fin 2) (Fin 2) F, b.det = 1 ∧ b'.det = 1 ∧
      b 1 0 = 0 ∧ b' 1 0 = 0 ∧ g = b * !![0, -1; 1, 0] * b' := by
  by_cases hc : g 1 0 = 0
  · exact Or.inl hc
  · right
    have h : g 0 0 * g 1 1 - g 0 1 * g 1 0 = 1 := by rw [← det_fin_two, hg]
    refine ⟨!![1, g 0 0 / g 1 0; 0, 1], !![g 1 0, g 1 1; 0, 1 / g 1 0], ?_, ?_, rfl, rfl, ?_⟩
    · simp [det_fin_two]
    · simp [det_fin_two, hc]
    · ext i j
      fin_cases i <;> fin_cases j
      · simp [Matrix.mul_apply, Fin.sum_univ_two, hc]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
        field_simp
        linear_combination -h
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
      · simp [Matrix.mul_apply, Fin.sum_univ_two]
```
```
:::
