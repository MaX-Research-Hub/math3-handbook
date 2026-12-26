---
title: Soluzioni
source: content/A8-representations-of-finite-groups/11-modular-representations/solutions.md
source_hash: "6923fce1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:modr-opening
1. Sì. Su $\mathbb{F}_5$ la somma $3$ di $u$ non è $0$, quindi $u \notin V_0$, e $k^3 = L \oplus V_0$ come per $p = 2$. Questo segue anche dal @thm:msk-maschke, poiché $5 \nmid 6$.
2. Per il punto 3 della @prop:modr-cyclic-p, un vettore genera $J_3$ esattamente quando non appartiene a $\ker N^2$. Quindi $3^3 - 3^2 = 18$ vettori generano $J_3$.
3. Per la dimostrazione del punto 3 della @prop:modr-cyclic-p, un sottomodulo di dimensione $1$ è $\ker N$, la retta generata da $x - 1$. Su $\mathbb{F}_2$ gli altri due vettori non nulli, $1$ e $x$, vengono spostati da $g$.
:::

::: answer chk:modr-indecomposable
1. Per il punto 2 della @prop:modr-p-group, $J = I$ ha dimensione $4 - 1 = 3$. Una base è $a - 1$, $b - 1$ e $ab - 1$, gli elementi $g - 1$ per $g \ne 1$.
2. L'ideale $P_1 = k[G]e$ ha base $e, se$, quindi ha dimensione $2$. L'ideale $k[G](1 - e) \cong M_2(\mathbb{F}_2)$ ha dimensione $4$ ed è la somma di due copie del piano $V_0$. Quindi $6 = 2 + 2 \cdot 2$.
3. Il sottogruppo $P = \langle g^2 \rangle$ ha ordine $3$ ed è normale. Quindi agisce come identità su ogni modulo semplice, e i moduli semplici sono quelli di $G/P \cong C_2$. Poiché $2$ è invertibile in $\mathbb{F}_3$, $k[C_2] = k\frac{1 + h}{2} \times k\frac{1 - h}{2}$ per il generatore $h$ di $C_2$. Quindi ci sono due moduli semplici, entrambi di dimensione $1$: su uno $g$ agisce come $1$, sull'altro come $-1$.
:::

::: answer chk:modr-count
1. Le classi di $A_4$ sono quelle di $1$, $(1\,2)(3\,4)$, $(1\,2\,3)$ e $(1\,3\,2)$, di ordini $1, 2, 3, 3$. Le classi $3$-regolari sono quelle di $1$ e $(1\,2)(3\,4)$.
2. L'elemento $g$ ha ordine $6$, e $g^2 = (1\,3\,2)$, $g^3 = (4\,5)$, $g^4 = (1\,2\,3)$. Per $p = 2$, $g_p = (4\,5)$ e $g_{p'} = (1\,2\,3)$. Per $p = 3$, $g_p = (1\,2\,3)$ e $g_{p'} = (4\,5)$. In entrambi i casi i due fattori sono potenze di $g$, quindi commutano.
3. Le classi di $S_5$ hanno tipi di ciclo $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ e $5$, di ordini $1, 2, 3, 2, 4, 6, 5$. Tutte tranne i $5$-cicli sono $5$-regolari. Quindi ci sono $6$ moduli semplici per il @thm:modr-number-simples.
:::

::: answer chk:modr-brauer
1. Qui $\varphi_V(1) = \dim V = 2$, e ogni $g$ ha l'autovalore $1$ due volte, quindi $\varphi_V(g) = 2$. La traccia di $1$ è $1 + 1 = 0$ in $\mathbb{F}_2$, quindi la traccia non vede la dimensione.
2. Qui $a = 0$, $m = 8$ e $P = \Phi_8 = x^4 + 1$. Modulo $3$, $x^4 + 1 = (x^2 + x + 2)(x^2 + 2x + 2)$, poiché il prodotto è $x^4 + 3x^3 + 6x^2 + 6x + 4$. Entrambi i fattori sono irriducibili, poiché non hanno radici in $\mathbb{F}_3$. Quindi $F = \mathbb{F}_9$.
3. Allora ogni elemento è $p$-regolare, quindi un carattere di Brauer è definito su tutto $G$. Per la @prop:modr-reduction-character, $\varphi_{\bar\rho} = \chi_\rho$ su tutto $G$: il carattere di Brauer di una riduzione è il carattere ordinario.
:::

::: answer chk:modr-decomposition
1. I gradi sono $1, 1, 2, 3, 3$. La riga di $1$ è $(1, 0)$, quindi $\dim S_1 = 1$. La riga di $\chi_2$ è $(0, 1)$, quindi $\dim V_0 = 2$. Le righe di $\chi_3$ e $\chi_3'$ confermano: $3 = 1 + 2$.
2. Valuta $\chi(g) = \sum_j d_{\chi j}\varphi_j(g)$ in $g = 1$ e usa $\varphi_j(1) = \dim S_j$.
3. Il gruppo $C_3$ ha un solo modulo semplice in caratteristica $3$, quello banale, per la @prop:modr-p-group. Ciascuno dei tre caratteri ha grado $1$ e si riduce a quello. Quindi $D$ è una colonna di tre elementi uguali a $1$.
:::

::: answer chk:modr-cartan
1. C'è un solo modulo semplice, quello banale, e $P_1 = k[G]$ ha $4$ fattori di composizione banali. Quindi $C = (4)$. Inoltre $D$ è una colonna di quattro elementi $1$, e $D^{\mathsf T}D = (4)$.
2. Con $C = \operatorname{diag}(2, 1)$, $\dim P_1 = 2 \cdot 1 = 2$ e $\dim P_{V_0} = 1 \cdot 2 = 2$. Allora $n_1\dim P_1 + n_{V_0}\dim P_{V_0} = 1 \cdot 2 + 2 \cdot 2 = 6 = |S_3|$.
3. Le colonne di $D_{S_4, 3}$ sono $(1, 0, 1, 0, 0)$, $(0, 1, 1, 0, 0)$, $(0, 0, 0, 1, 0)$ e $(0, 0, 0, 0, 1)$. I loro prodotti scalari danno
$$ C_{S_4, 3} = \begin{pmatrix} 2 & 1 & 0 & 0 \\ 1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, $$
con $\det C = 3$. Le dimensioni dei $P_j$ sono $3, 3, 3, 3$, e $1 \cdot 3 + 1 \cdot 3 + 3 \cdot 3 + 3 \cdot 3 = 24$.
:::

::: answer chk:modr-blocks
1. Uno. Per il punto 1 della @prop:modr-cyclic-p, $k[C_p] \cong k[x]/((x - 1)^p)$. Un idempotente $f$ di questo anello è della forma $f(1) + (x - 1)q$, con $f(1)$ uguale a $0$ o $1$. Allora $f$ oppure $1 - f$ è nilpotente e idempotente, quindi è $0$. Dunque $1$ è l'unico idempotente centrale primitivo.
2. Qui $|A_4| = 4 \cdot 3$ e i gradi sono $1, 1, 1, 3$. Solo il carattere di grado $3$ soddisfa $3 \mid \chi(1)$, quindi è l'unico di difetto zero.
3. Il suo grado è $1$ e $p^a \ge p$ non divide $1$. Dunque la condizione del @thm:modr-defect-zero per lui non è soddisfatta.
:::

## Esercizi

::: solution exr:modr-s3-simples
Per la @sec:modr-indecomposable, $J = kN$, quindi $B = k[G]/J$ è semisemplice di dimensione $5$. Ogni modulo semplice $S$ fornisce un fattore $M_n(E)$ di $B$, dove $E = \operatorname{End}_{k[G]}(S)^{\mathrm{op}}$ e $n = \dim_E S$, per il @thm:artw-artin-wedderburn. Questo fattore ha dimensione $n^2\dim_k E \ge 1$. Il modulo banale fornisce un fattore di dimensione $1$. Le matrici di $S_3$ su $V_0$ generano $M_2(\mathbb{F}_2)$, quindi ogni endomorfismo di $V_0$ commuta con tutte le matrici di $M_2(\mathbb{F}_2)$ ed è uno scalare. Dunque $V_0$ fornisce il fattore $M_2(\mathbb{F}_2)$, di dimensione $4$. Poiché $1 + 4 = 5$, non c'è spazio per un terzo fattore, quindi non esiste un terzo modulo semplice.
:::

::: solution exr:modr-a4-regular
Le classi di $A_4$ sono quelle di $1$, $(1\,2)(3\,4)$, $(1\,2\,3)$ e $(1\,3\,2)$, di dimensioni $1, 3, 4, 4$ e ordini $1, 2, 3, 3$. Le classi $2$-regolari sono quelle di ordini $1, 3, 3$, tre classi. Le classi $3$-regolari sono quelle di ordini $1, 2$, due classi. Quindi gli $\overline{\mathbb{F}}_3[A_4]$-moduli semplici sono $2$ per il @thm:modr-number-simples. Sono il modulo banale e la riduzione del carattere di grado $3$, che è semplice per il @thm:modr-defect-zero, poiché $3 \mid 3$.
:::

::: solution exr:modr-c3-radical
Per il punto 2 della @prop:modr-p-group, $J = I$ ha base $g - 1$, $g^2 - 1$. Poiché $3 = 0$ in $\mathbb{F}_3$,
$$ (g - 1)^2 = g^2 - 2g + 1 = g^2 + g + 1 = (g^2 - 1) + (g - 1) . $$
Quindi $g - 1$ e $(g - 1)^2$ appartengono a $J$, e sono le immagini della base $g - 1$, $g^2 - 1$ tramite la matrice $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, che è invertibile. Dunque formano una base di $J$.
:::

::: solution exr:modr-c7
Modulo $2$, $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$, prodotto di fattori irriducibili distinti. Quindi per il teorema cinese dei resti $\mathbb{F}_2[C_7] \cong \mathbb{F}_2[x]/(x^7 - 1)$ è il prodotto dei tre campi $\mathbb{F}_2$, $\mathbb{F}_2[x]/(x^3 + x + 1)$ e $\mathbb{F}_2[x]/(x^3 + x^2 + 1)$. Questi campi, con $g$ che agisce come $x$, sono i tre moduli semplici.

Sul modulo banale, $\varphi(g) = 1$. Sul secondo modulo, esteso a $F = \mathbb{F}_2[x]/(x^3 + x + 1)$, gli autovalori di $g$ sono le radici $\bar x, \bar x^2, \bar x^4$ di $x^3 + x + 1$. Quindi $\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$. Il terzo polinomio è il reciproco del secondo, quindi le sue radici sono gli inversi $\bar x^6, \bar x^5, \bar x^3$. Quindi $\varphi(g) = \zeta^3 + \zeta^5 + \zeta^6 = (-1 - i\sqrt 7)/2$.

Per verificare i valori, sia $\eta = \zeta + \zeta^2 + \zeta^4$ e $\eta' = \zeta^3 + \zeta^5 + \zeta^6$. Allora $\eta + \eta' = -1$ e $\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$. Quindi $\eta$ e $\eta'$ sono le radici di $x^2 + x + 2$, e $\operatorname{Im}\eta = \sin\frac{2\pi}{7} + \sin\frac{4\pi}{7} - \sin\frac{6\pi}{7} > 0$.
:::

::: solution exr:modr-cyclic-snf
Sia $V$ un $k[G]$-modulo di dimensione finita. Supponiamo che $x$ agisca su $V$ come $g$. Questo rende $V$ un $k[x]$-modulo finitamente generato, e i suoi $k[x]$-sottomoduli sono i suoi $k[G]$-sottomoduli. Per il @thm:snf-elementary, $V \cong \bigoplus_i k[x]/(q_i^{e_i})$ con $q_i$ irriducibili monici, e l'elenco dei $q_i^{e_i}$ è unico a meno dell'ordine. Per il punto 1 della @prop:modr-cyclic-p, $(x - 1)^p$ annulla $V$, quindi annulla ogni addendo, e $q_i^{e_i}$ divide $(x - 1)^p$. Dunque $q_i = x - 1$ e $e_i \le p$, e l'addendo è $J_{e_i}$. Due $k[G]$-moduli sono isomorfi esattamente quando lo sono come $k[x]$-moduli. Quindi il numero degli addendi $J_j$ è unico.
:::

::: solution exr:modr-p-group-count
Le orbite di $G$ su $V$ hanno cardinalità che dividono $|G|$, quindi ogni cardinalità è $1$ o un multiplo di $p$. I vettori fissi sono le orbite di cardinalità $1$. Dunque il numero di vettori fissi è $|V| = p^d$ modulo $p$, cioè $0$ poiché $d \ge 1$. Essendo $0$ fisso, esistono almeno $p - 1 \ge 1$ vettori fissi non nulli.

Ora supponiamo che $k$ abbia caratteristica $p$ e sia $S$ un $k[G]$-modulo semplice. Prendiamo $s \ne 0$ in $S$ e sia $V$ lo $\mathbb{F}_p$-sottospazio generato dall'insieme finito $Gs$. È uno spazio finito su $\mathbb{F}_p$, diverso da $0$, e $G$ lo manda in sé stesso. Quindi ha un vettore fisso $v \ne 0$. Lo spazio $S^G$ dei vettori fissi di $S$ è un sottomodulo, e $v \in S^G$. Dunque $S^G = S$ e $G$ agisce su $S$ come identità. Allora ogni retta di $S$ è un sottomodulo, quindi $\dim S = 1$ e $S$ è il modulo banale.
:::

::: solution exr:modr-s3-reduction
Ogni $v \in \mathbb{Z}^3$ è $(v - (\sum_i v_i)e_3) + (\sum_i v_i)e_3$, quindi $\mathbb{Z}^3 = L \oplus \mathbb{Z}e_3$. Dunque $L/pL$ si immerge in $\mathbb{F}_p^3$, con immagine il piano $V_0$ dei vettori con somma $0$. Il suo carattere è $\chi_2$.

Per $p = 3$, $u = (1, 1, 1)$ appartiene a $V_0$, e $0 \subset ku \subset V_0$ è una serie di composizione, poiché entrambi i fattori hanno dimensione $1$. Il gruppo agisce su $ku$ come identità. Su $V_0/ku$, il vettore $(1, -1, 0)$ è una base. La trasposizione $(1\,2)$ lo manda nel suo opposto. Il $3$-ciclo lo manda in $(0, 1, -1)$ oppure $(-1, 0, 1)$, che differiscono da esso di $-u$ oppure $u$, poiché $3 = 0$. Quindi $V_0/ku$ è il modulo segno. I fattori $1$ e $\operatorname{sgn}$ danno la riga $(1, 1)$ di $\chi_2$ in $D_{S_3, 3}$.

Per $p = 2$, $L/2L \cong V_0$ è semplice per la @sec:modr-opening. Questo dà la riga $(0, 1)$ di $\chi_2$ in $D_{S_3, 2}$.
:::

::: solution exr:modr-coprime-brauer
Poiché $p \nmid |G|$, ogni elemento è $p$-regolare. Per il @cor:modr-coprime, ogni modulo semplice $S_j$ è $\bar\chi$ per esattamente un $\chi \in \operatorname{Irr}(G)$. Per la @prop:modr-reduction-character, $\varphi_j = \chi$ su tutto $G$. Quindi $\varphi_j$ è un carattere irriducibile, e $\varphi_1, \dots, \varphi_l$ sono caratteri irriducibili distinti.

Sia $V$ un $k[G]$-modulo. Per il @thm:msk-maschke, $V \cong S_1^{m_1} \oplus \dots \oplus S_l^{m_l}$, quindi $\varphi_V = \sum_j m_j\varphi_j$. Per le relazioni di ortogonalità del Capitolo 3, $m_j = \langle \varphi_V, \varphi_j \rangle$. Dunque $\varphi_V$ determina i numeri $m_j$, e quindi $V$ a meno di isomorfismo.
:::

::: solution exr:modr-cyclic-cartan
Scriviamo $G = P \times H$ con $P \cong C_p$ e $H \cong C_m$. Per il punto 3 della @prop:modr-p-group, $P$ agisce come identità su ogni modulo semplice, quindi i moduli semplici sono quelli di $H$. Poiché $p \nmid m$, il polinomio $x^m - 1$ ha $m$ radici distinte in $k$, e $k[H] \cong k[x]/(x^m - 1) \cong k^m$. Dunque ci sono $l = m$ moduli semplici $S_\lambda$, tutti di dimensione $1$, con $P$ che agisce come $1$ e un generatore $h$ di $H$ che agisce come una radice $m$-esima dell'unità $\lambda$. Questo è coerente con il @thm:modr-number-simples: gli elementi $p$-regolari sono quelli di $H$.

I caratteri irriducibili sono i $pm$ prodotti $\alpha \times \psi$ con $\alpha \in \operatorname{Irr}(P)$ e $\psi \in \operatorname{Irr}(H)$, tutti di grado $1$. La riduzione di $\alpha \times \psi$ è $S_\lambda$ con $\lambda = \theta(\psi(h))$, poiché $\theta(\alpha(a))$ è una radice $p$-esima dell'unità in caratteristica $p$, quindi vale $1$. Dunque $D$ ha $pm$ righe con un solo elemento uguale a $1$ ciascuna, e la colonna di ogni $S_\lambda$ ha $p$ elementi uguali a $1$. Allora $C = D^{\mathsf T}D = pI_m$.

Direttamente, sia $e_\lambda \in k[H]$ l'idempotente che agisce come $1$ su $S_\lambda$ e come $0$ sugli altri. Allora $P_\lambda = k[G]e_\lambda \cong k[P] \otimes S_\lambda$ ha dimensione $p$, e tutti i suoi $p$ fattori di composizione sono $S_\lambda$, come prevede il @thm:modr-cdc.
:::

::: solution exr:modr-klein
Poniamo $X = a - 1$ e $Y = b - 1$. Allora $X(u, w) = (0, u)$ e $Y(u, w) = (0, Nu)$. Quindi $X^2 = Y^2 = XY = YX = 0$. In caratteristica $2$ ciò dà $a^2 = 1 + 2X + X^2 = 1$, $b^2 = 1$ e $ab = 1 + X + Y = ba$. Quindi $V$ è un $k[G]$-modulo.

Sia $\phi(u, w) = (Au + Bw, S u + Tw)$ un'applicazione lineare. Commuta con $a$ e $b$ esattamente quando commuta con $X$ e $Y$. Ora $X\phi(u, w) = (0, Au + Bw)$ e $\phi X(u, w) = (Bu, Tu)$. Queste coincidono per ogni $u, w$ esattamente quando $B = 0$ e $A = T$. Allora $Y\phi(u, w) = (0, NTu)$ e $\phi Y(u, w) = (0, TNu)$, quindi $TN = NT$.

Sia $v = e_n$, così che $v, Nv, \dots, N^{n-1}v$ sia una base. Scriviamo $Tv = q(N)v$ per un polinomio $q$. Allora $TN^iv = N^iTv = q(N)N^iv$ per ogni $i$, quindi $T = q(N)$. Così ogni endomorfismo ha la forma $(u, w) \mapsto (Tu, Tw + Su)$ con $T$ un polinomio in $N$, e ogni $S$ compare.

Sia $E$ un endomorfismo con $E^2 = E$. Allora $E^2(u, w) = (T^2u, T^2w + (ST + TS)u)$, quindi $T^2 = T$. Scriviamo $T = c_0 + c_1N + \dots$ con $c_i \in k$. Allora $c_0^2 = c_0$. Se $c_0 = 0$, allora $T$ è nilpotente e $T = T^{2^r} = 0$ per $r$ sufficientemente grande. Se $c_0 = 1$, allora $T$ è invertibile e $T^2 = T$ dà $T = 1$. Se $T = 0$, allora $E^2 = 0$, quindi $E = 0$. Se $T = 1$, allora $E^2(u, w) = (u, w + 2Su) = (u, w)$, quindi $E = 1$. Una scomposizione $V = V_1 \oplus V_2$ con $V_1, V_2 \ne 0$ darebbe una proiezione $E \ne 0, 1$. Quindi $V$ è indecomponibile, di dimensione $2n$.
:::

::: solution exr:modr-abelian-count
Sia $P$ l'insieme degli elementi di ordine una potenza di $p$ e $H$ l'insieme degli elementi $p$-regolari. Poiché $G$ è abeliano, entrambi sono sottogruppi, e $g \mapsto (g_p, g_{p'})$ dà $G = P \times H$, con $p \nmid |H|$.

Per il punto 3 della @prop:modr-p-group, $P$ agisce come identità su ogni $k[G]$-modulo semplice. Quindi i $k[G]$-moduli semplici sono i $k[H]$-moduli semplici, visti come $k[G]$-moduli tramite $G \to G/P \cong H$. Per il @thm:msk-maschke, $k[H]$ è semisemplice. È commutativo e $k$ è algebricamente chiuso, quindi per il @cor:artw-closed è un prodotto di copie di $k$, una per ogni modulo semplice. Dunque ci sono $\dim k[H] = |H|$ moduli semplici.

In un gruppo abeliano ogni classe contiene un solo elemento. Quindi il numero di classi $p$-regolari è $|H|$, e i due numeri coincidono.
:::

::: solution exr:modr-defect-column
Sia $\psi \in \operatorname{Irr}(G)$ con $\psi \ne \chi$. Per il @thm:modr-defect-zero, $\psi$ non appartiene al blocco di $\chi$. I fattori di $\bar\psi$ appartengono al blocco di $\psi$, e $S$ appartiene al blocco di $\chi$. Quindi $d_{\psi S} = 0$. Poiché $\bar\chi = S$, si ha $d_{\chi S} = 1$. Quindi la colonna di $S$ è $1$ nella riga di $\chi$ e $0$ altrove.

Nella dimostrazione del @thm:modr-defect-zero, $k[G]\bar e \cong M_n(k)$. Come modulo sinistro questo è $S^n$, e $S \cong k[G]\varepsilon$ per l'idempotente $\varepsilon$ che corrisponde a $E_{11}$. Quindi $S$ è un modulo indecomponibile principale con la cima $S$, e $P_S = S$ per l'unicità nella @prop:jrad-pim-simple. Allora $c_{SS} = 1$ e $c_{TS} = 0$ per $T \ne S$. La colonna di $S$ in $D$ ha prodotto scalare $1$ con sé stessa e $0$ con ogni altra colonna, così $D^{\mathsf T}D$ dà gli stessi elementi.

Per $S_3$ con $p = 2$, $|G|_2 = 2$ divide $\chi_2(1) = 2$. Gli elementi di ordine pari sono le trasposizioni, e $\chi_2((1\,2)) = 0$.
:::

::: solution exr:modr-a4-cartan
Qui $n = 12$, $\zeta = e^{2\pi i/12}$ e $P = \Phi_{12} = x^4 - x^2 + 1 \equiv (x^2 + x + 1)^2$ modulo $2$. Quindi $F = \mathbb{F}_4$. Sia $r = (1\,2\,3)$. Per la @sec:modr-count, i moduli semplici sono $S_0, S_1, S_2$, di dimensione $1$, con $V_4$ che agisce come $1$ e $r$ come $\omega^j$ su $S_j$. Scegliamo $\omega$ in modo che $\iota(\omega) = \varepsilon = e^{2\pi i/3}$. Sulle classi $2$-regolari di $1$, $r$ e $r^2$, i caratteri di Brauer sono $\varphi_j = (1, \varepsilon^j, \varepsilon^{2j})$.

I caratteri irriducibili sono $\lambda_0, \lambda_1, \lambda_2$ di grado $1$, attraverso $A_4/V_4 \cong C_3$, e $\psi$ di grado $3$. Su queste classi, $\lambda_j = \varphi_j$, e $\psi = (3, 0, 0) = \varphi_0 + \varphi_1 + \varphi_2$, poiché $1 + \varepsilon + \varepsilon^2 = 0$. Quindi
$$ D = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \qquad C = D^{\mathsf T}D = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}, $$
con $\det C = 4$. Ciascun $P_j$ ha dimensione $2 + 1 + 1 = 4$, e $3 \cdot 4 = 12$.

Per trovare i $P_j$, poniamo $e_j = 1 + \omega^{-j}r + \omega^{-2j}r^2$. Poiché $3 = 1$ in $k$, si ha $e_j^2 = 3e_j = e_j$, $e_0 + e_1 + e_2 = 1$ ed $e_je_{j'} = 0$ per $j \ne j'$. Quindi $k[G] = k[G]e_0 \oplus k[G]e_1 \oplus k[G]e_2$. Poiché $re_j = \omega^je_j$, l'ideale $k[G]e_j$ ha come base i vettori $ve_j$ con $v \in V_4$, quindi ha dimensione $4$. Un'applicazione $\phi: k[G]e_j \to S_i$ è determinata da $\phi(e_j) = e_j\phi(e_j)$, che appartiene a $e_jS_i$. L'elemento $e_j$ agisce su $S_i$ come $1 + \omega^{i-j} + \omega^{2(i-j)}$, che vale $1$ per $i = j$ e $0$ altrimenti. Quindi $S_j$ è l'unico quoziente semplice di $k[G]e_j$. Per il @thm:flen-krull-schmidt, $k[G]e_j$ è somma di alcuni dei $P_i$, e quindi è una somma di copie di $P_j$. Confrontando le dimensioni, $k[G]e_j \cong P_j$. I suoi fattori sono $S_j$ due volte e gli altri due una volta.
:::

::: solution exr:modr-cauchy-binet
Sia $D$ una matrice $r \times l$ con $r \ge l$. La formula di Cauchy-Binet dà $\det D^{\mathsf T}D = \sum_K (\det D_K)^2$, con la somma sugli insiemi $K$ di $l$ righe, dove $D_K$ è la matrice quadrata formata da quelle righe.

Per $S_4$ con $p = 2$, le righe sono $r_1 = r_2 = (1, 0)$, $r_3 = (0, 1)$ e $r_4 = r_5 = (1, 1)$. I minori delle coppie $\{1, 2\}$ e $\{4, 5\}$ sono $0$. Le coppie $\{i, 3\}$ e $\{i, j\}$ con $i \in \{1, 2\}$ e $j \in \{4, 5\}$ danno $1$, sei coppie in tutto. Le coppie $\{3, 4\}$ e $\{3, 5\}$ danno $-1$. Quindi $\det C = 6 + 2 = 8$.

Per $S_3$ con $p = 3$, le righe sono $(1, 0)$, $(0, 1)$, $(1, 1)$. I tre minori sono $1$, $1$ e $-1$, quindi $\det C = 3$.
:::

::: solution exr:modr-reciprocity
1. Il modulo $P_j$ è un addendo diretto di $k[G]$, e $\operatorname{Hom}_{k[G]}(k[G], M) \cong M$ è esatto in $M$. Quindi $M \mapsto \operatorname{Hom}_{k[G]}(P_j, M)$ è esatto, e la sua dimensione si somma lungo una serie di composizione di $M$. Un'applicazione $P_j \to S_i$ annulla $JP_j$, poiché $J$ agisce come $0$ su $S_i$. Quindi $\operatorname{Hom}(P_j, S_i) \cong \operatorname{Hom}(S_j, S_i)$, che ha dimensione $1$ per $i = j$ e $0$ altrimenti, per il lemma di Schur sul campo algebricamente chiuso $k$. Sommando si ottiene l'enunciato.
2. Sia $\bar\chi$ una riduzione di $\chi$. Per il punto 1, $\dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi) = d_{\chi j}$. Quindi $\langle \Phi_j, \chi \rangle = d_{\chi j}$. I caratteri irriducibili formano una base ortonormale delle funzioni di classe (per il @thm:chor-basis), quindi $\Phi_j = \sum_\chi \langle \Phi_j, \chi \rangle\chi = \sum_\chi d_{\chi j}\chi$.
3. Il sollevamento di $P_j$ è una rappresentazione su $R$ la cui riduzione è $P_j$. Per la @prop:modr-reduction-character, $\varphi_{P_j} = \Phi_j$ sugli elementi $p$-regolari. I fattori di $P_j$ danno $\varphi_{P_j} = \sum_i c_{ij}\varphi_i$. Per il punto 2 e la definizione di $D$, sugli elementi $p$-regolari
$$ \Phi_j = \sum_\chi d_{\chi j}\chi = \sum_\chi d_{\chi j}\sum_i d_{\chi i}\varphi_i = \sum_i (D^{\mathsf T}D)_{ij}\varphi_i . $$
I $\varphi_i$ sono linearmente indipendenti per il @thm:modr-brauer-basis, quindi $c_{ij} = (D^{\mathsf T}D)_{ij}$.
:::

::: solution exr:modr-brauer-nesbitt
1. Supponiamo che $g$ agisca su $S$ tramite $\rho(g)$. Poiché $g_{p'}$ è $p$-regolare, $\rho(g_{p'})$ è diagonalizzabile, come nella @sec:modr-brauer. Poiché $g_p$ commuta con $g_{p'}$, $\rho(g_p)$ manda ogni autospazio $S_\lambda$ di $\rho(g_{p'})$ in sé stesso. Se $g_p$ ha ordine $p^b$, allora $(\rho(g_p) - 1)^{p^b} = \rho(g_p)^{p^b} - 1 = 0$. Quindi tutti gli autovalori di $\rho(g_p)$ su $S_\lambda$ sono $1$, e lì la sua traccia è $\dim S_\lambda$. Su $S_\lambda$, $\rho(g) = \lambda\rho(g_p)$, quindi $\operatorname{tr}_S(g) = \sum_\lambda \lambda\dim S_\lambda = \operatorname{tr}_S(g_{p'})$.
2. Per $g$ $p$-regolare, $\varphi_j(g) = \sum_i \iota(\lambda_i)$, quindi $\theta(\varphi_j(g)) = \sum_i \lambda_i = \operatorname{tr}_{S_j}(g)$. Applichiamo $\theta$ a $\sum_j c_j\varphi_j(g) = 0$. Questo dà $\sum_j \theta(c_j)\operatorname{tr}_{S_j}(g) = 0$ per ogni $g$ $p$-regolare, e quindi per ogni $g$ per il punto 1. Per linearità, $\sum_j \theta(c_j)\operatorname{tr}_{S_j}(a) = 0$ per ogni $a \in k[G]$. Per il @cor:artw-closed, $k[G]/J \cong \prod_i \operatorname{End}_k(S_i)$. Quindi un certo $a$ agisce su $S_j$ come una matrice di rango $1$ e traccia $1$, e come $0$ sugli altri $S_i$. Questo dà $\theta(c_j) = 0$.
3. I valori dei $\varphi_j$ stanno in $\mathbb{Z}[\zeta]$. Supponiamo che siano linearmente dipendenti su $\mathbb{C}$. Il rango della matrice dei loro valori è lo stesso su $\mathbb{Q}(\zeta)$ e su $\mathbb{C}$, poiché l'eliminazione di Gauss resta in $\mathbb{Q}(\zeta)$. Quindi esiste una relazione con coefficienti in $\mathbb{Q}(\zeta)$, non tutti nulli. Eliminando i denominatori si ottiene una relazione con $c_j \in \mathbb{Z}[\zeta] \subseteq R$. Scriviamo ogni $c_j$ non nullo come $u_j\pi^{e_j}$, sia $e$ il minimo tra gli $e_j$ e dividiamo la relazione per $\pi^e$. I nuovi coefficienti stanno in $R$, e uno di essi è un elemento invertibile $u_j$, con $\theta(u_j) \ne 0$. Questo contraddice il punto 2. Quindi i $\varphi_j$ sono linearmente indipendenti. Se $V$ ha $S_j$ come fattore $m_j$ volte, allora $\varphi_V = \sum_j m_j\varphi_j$, e l'indipendenza permette di recuperare gli $m_j$ da $\varphi_V$.
:::

::: solution exr:modr-specht
I test `TestS4` e `TestS5` in `examples/A8/modular/modular_test.go` fanno questi calcoli con `Specht` e `Decompose`. Per $S_4$ forniscono le matrici della @prop:modr-small e della @sec:modr-cartan, con $\det C = 8$ per $p = 2$ e $3$ per $p = 3$.

Per $S_5$, prendiamo i moduli di Specht delle partizioni $5$, $1^5$, $4\,1$, $2\,1^3$, $3\,2$, $2^2\,1$ e $3\,1^2$, di gradi $1, 1, 4, 4, 5, 5, 6$. Per $p = 2$ ci sono $3$ moduli semplici, di dimensioni $1, 4, 4$, e
$$ D_{S_5, 2} = \begin{pmatrix} 1 & 1 & 0 & 0 & 1 & 1 & 2 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 1 \end{pmatrix}^{\mathsf T}, \qquad C = \begin{pmatrix} 8 & 0 & 4 \\ 0 & 2 & 0 \\ 4 & 0 & 3 \end{pmatrix}, $$
con $\det C = 2(24 - 16) = 16$. I due moduli di grado $5$ hanno come fattori $1$ e il secondo modulo di dimensione $4$, e il modulo di grado $6$ ha come fattori $1, 1$ e quel modulo.

Per $p = 3$ ci sono $5$ moduli semplici, di dimensioni $1, 1, 4, 4, 6$. I moduli di Specht di grado $1$, $4$ e $6$ restano semplici. Il modulo di $3\,2$ ha come fattori $\operatorname{sgn}$ e la riduzione di $4\,1$, e il modulo di $2^2\,1$ ha come fattori $1$ e la riduzione di $2\,1^3$. Quindi
$$ C_{S_5, 3} = \begin{pmatrix} 2 & 0 & 0 & 1 & 0 \\ 0 & 2 & 1 & 0 & 0 \\ 0 & 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{pmatrix}, \qquad \det C = 3 \cdot 3 \cdot 1 = 9 . $$
Il carattere di grado $6$ ha difetto zero, come prevede il @thm:modr-defect-zero, poiché $3 \mid 6$.
:::

::: solution exr:modr-frobenius-lean
```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) : (p : ZMod p) = 0 :=
  ZMod.natCast_self p
```
Le prime due dimostrazioni usano `add_pow_char`, che richiede `CharP R p` e un primo $p$. Per `ZMod p`, Lean trova da solo `CharP (ZMod p) p`. La terza è `ZMod.natCast_self`, che vale per ogni $p$, primo oppure no.
:::
