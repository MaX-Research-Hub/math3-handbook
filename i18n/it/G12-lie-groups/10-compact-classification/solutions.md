---
title: Soluzioni
source: content/G12-lie-groups/10-compact-classification/solutions.md
source_hash: "f85eeccd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ccls-opening
1. $SU(2) \times SO(3)$. Con lo scambio dei fattori è isomorfo a $SO(3) \times SU(2)$.
2. $(\tfrac{1}{2}, \tfrac{1}{2})$, oppure l'altro punto di $(\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2$.
3. È $(d(\pi), d(0)) = (-1, 1)$. Questo elemento diventa $e$ in $SO(3) \times SU(2)$.
:::

::: answer chk:ccls-structure
1. $A = \{I\}$, $\widetilde S = SU(2) \times SU(2)$ e $\Gamma = \{(1, 1), (-1, -1)\}$.
2. La compattezza dà un numero finito di intorni le cui immagini coprono $M$. Un esempio è la superficie $M = \mathbb{C} \setminus \mathbb{Z}$. Un laccio è limitato, quindi ha numero di avvolgimento $0$ attorno a tutti tranne che un numero finito di interi. I numeri di avvolgimento attorno agli interi definiscono un omomorfismo da $\pi_1(M)$ sulla somma di infinitamente molte copie di $\mathbb{Z}$, che non è finitamente generato.
3. È $p(\widetilde S) = SU(n)$, per il @thm:ccls-structure e l'@ex:ccls-unitary-structure.
:::

::: answer chk:ccls-pi1
1. Le radici sono $\pm1$ e coradici sono $\pm2$. Quindi $\mathbb{Z}\Phi^\vee = 2\mathbb{Z}$ e $\pi_1(SO(3)) \cong \mathbb{Z}/2$.
2. In $G$ il laccio è l'immagine con $\varphi_\alpha$ di un laccio in $SU(2)$, che è semplicemente connesso. In $T$ le classi di lacci corrispondono agli elementi di $X_*(T)$, e $\alpha^\vee \ne 0$.
3. Qui $\Phi = \varnothing$. Quindi $Z(G) \cong \operatorname{Hom}(X^*(T), U(1)) \cong T$, e $P^\vee = i\mathfrak{t}$ dà $Z(G) \cong i\mathfrak{t}/X_*(T) \cong T$. Tutti e due affermano che il gruppo è abeliano.
:::

::: answer chk:ccls-compact-form
1. Lo usiamo due volte. Un sistema di radici irriducibile ha esattamente una radice più alta, quindi $\theta' = \varphi(\theta)$. Inoltre per $L$ e $L'$ semplici gli unici ideali di $L \oplus L'$ sono $0$, $L$, $L'$ e $L \oplus L'$.
2. $ih$, $e - f$ e $i(e + f)$. Per esempio $\sigma(e - f) = -f + e$ e $\sigma(i(e + f)) = -i(-f - e) = i(e + f)$.
3. È $\dim_{\mathbb{C}}L = 2 + 12 = 14$.
:::

::: answer chk:ccls-root-datum
1. $SU(2)$ ha radici $\pm2$ e coradici $\pm1$. $SO(3)$ ha radici $\pm1$ e coradici $\pm2$. Quindi sono duali a vicenda.
2. $(\mathbb{Z}^r, \varnothing, \mathbb{Z}^r, \varnothing)$.
3. Condizione 3, perché $2$ è un multiplo razionale di $1$ e non è $\pm1$. Con i coradici $\pm2$ per $\pm1$ e $\pm1$ per $\pm2$ valgono le condizioni 1 e 2.
4. $SU(2) \times SU(2)$, per la parte 1 per ogni fattore.
:::

::: answer chk:ccls-theorem
1. No. Un toro è abeliano, quindi la sua unica automorfismo interno è l'identità. Non essendoci radici, $\operatorname{Aut}(R)$ è il gruppo $GL(2, \mathbb{Z})$ di tutti gli automorfismi di $X^\vee \cong \mathbb{Z}^2$.
2. Per la definizione di datum di radici $\Phi^\vee$ è un sottoinsieme del gruppo $X^\vee$.
3. $X = X^\vee = \mathbb{Z}^2$ con le radici $\pm\mathbf{e}_1, \pm\mathbf{e}_2$ e coradici $\pm2\mathbf{e}_1, \pm2\mathbf{e}_2$. Un automorfismo che lascia fissa la base $\{\mathbf{e}_1, \mathbf{e}_2\}$ è l'identità o lo scambio. Quindi $\operatorname{Aut}(G)/\operatorname{Inn}(G)$ ha ordine $2$.
4. Sì. $U(2)$ e $SO(3) \times U(1)$ sono un esempio, per il @pit:ccls-coroots-needed. Tutti i reticoli di medesimo rango sono isomorfi, quindi contano le posizioni delle radici e dei coradici.
:::

::: answer chk:ccls-table
1. Sei, uno per ogni divisore $1, 2, 3, 4, 6, 12$ di $12$.
2. $B_6$ e $C_6$, perché $6 \cdot 13 = 78$, ed $E_6$. Per $A_n$ e $D_n$ le dimensioni superano $78$: $63$ e $80$, oppure $66$ e $91$. Ognuno dei tre tipi ha due gruppi.
3. $SO(4)$ non è semplice, perché la sua algebra di Lie è $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$. $SO(3)$ è semplice, di tipo $A_1$.
4. $B_1$ è il tipo $A_1$. E $D_2$ ha le radici $\pm\mathbf{e}_1 \pm \mathbf{e}_2$, che si spezzano in due coppie ortogonali. Quindi è $A_1 \times A_1$ e non è irriducibile.
:::

::: answer chk:ccls-g2
1. $(e_2e_5)e_3 = e_7e_3 = e_4$, per le righe $(2, 5, 7)$ e $(3, 4, 7)$. Inoltre $e_2(e_5e_3) = e_2e_6 = -e_4$, per $(3, 6, 5)$ e $(2, 4, 6)$.
2. Un automorfismo di $\mathbb{H}$ è determinato dalle immagini $u, v$ di $i, j$, e $(u, v)$ può essere qualsiasi coppia di quaternioni immaginari ortonormali. La matrice con colonne $u, v, uv$ è una rotazione, e ogni rotazione si ottiene. Quindi il gruppo è $SO(3)$, che è connesso.
3. Fissa $e_1$, quindi è un sottogruppo di $SU(3)$ che agisce su $\mathbb{C}^3$. È il sottogruppo che fissa un versore, quindi è $SU(2)$.
4. Due. I vettori fissi di $T$ in $\mathbb{R}^7$ sono i multipli di $u$, quindi i punti fissi su $S^6$ sono $\pm u$.
:::

::: answer chk:ccls-computing
1. La matrice $(2\ 0)$ ha l'elemento diagonale $2$, quindi $\pi_1 \cong \mathbb{Z}/2 \times \mathbb{Z}$. La matrice $(1\ 1)$ ha l'elemento $1$, quindi $Z(G) \cong U(1)$. La radice non è $m$ volte un elemento del suo reticolo per nessun $m \ge 2$, e la coradice è due volte $(1, 0)$. Quindi questo è $SO(3) \times U(1)$.
2. Non ci sono righe. Quindi restituisce $\pi_1 \cong \mathbb{Z}^r$ e $Z(G) \cong U(1)^r$.
3. Il sottogruppo che fissa $e_1$ e $e_2$ è $SU(2)$, quindi la dimensione è $3$.
:::

## Esercizi

::: solution exr:ccls-su6
Il centro di $SU(6)$ è ciclico di ordine $6$. Esiste un sottogruppo $\Gamma_d$ per ogni divisore $d$ di $6$, e un automorfismo di $SU(6)$ lascia invariante ognuno di essi. Quindi ci sono quattro gruppi $SU(6)/\Gamma_d$. Per il @cor:ccls-semisimple tutti questi gruppi sono compatti.

| $d$ | Gruppo | $\pi_1$ | Centro |
| --- | --- | --- | --- |
| $1$ | $SU(6)$ | $0$ | $\mathbb{Z}/6$ |
| $2$ | $SU(6)/\{\pm I\}$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ |
| $3$ | $SU(6)/\Gamma_3$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ |
| $6$ | $PSU(6)$ | $\mathbb{Z}/6$ | $0$ |

I centri seguono da $|Z(G)| \cdot |\pi_1(G)| = 6$ nel @thm:ccls-center.
:::

::: solution exr:ccls-so3-u1
Con le coordinate dei due fattori $X_*(T) = \mathbb{Z}^2$. Le corooti sono $(\pm2, 0)$. Quindi la figura mostra tutti i punti di $\mathbb{Z}^2$, e due frecce dall'origine lungo il primo asse, ognuna lunga due passi. Per il @thm:ccls-fundamental-group $\pi_1 \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \times \mathbb{Z}$.
:::

::: solution exr:ccls-spin-centers
$\mathrm{Spin}(5)$ ha tipo $B_2$ e $\mathrm{Spin}(7)$ ha tipo $B_3$. Quindi tutti e due i centri hanno ordine $2$. $\mathrm{Spin}(6) \cong SU(4)$ ha tipo $A_3$ e il suo centro è ciclico di ordine $4$. I quozienti per i centri sono $SO(5)$, $SO(7)$ e $PSU(4)$. Il gruppo $SO(6)$ si trova tra $\mathrm{Spin}(6)$ e $PSU(4)$.
:::

::: solution exr:ccls-octonion-product
Vale $1 \cdot e_2 = e_2$, $1 \cdot e_4 = e_4$, $e_1e_2 = e_3$ e $e_1e_4 = e_5$. Quindi il prodotto è $e_2 + e_3 + e_4 + e_5$. Le norme sono $N(1 + e_1) = 2$ e $N(e_2 + e_4) = 2$, e la norma del prodotto è $4 = 2 \cdot 2$.
:::

::: solution exr:ccls-u3-dual
Il dato è $X = X^\vee = \mathbb{Z}^3$ con l'accoppiamento standard. Le radici sono i sei vettori $\mathbf{e}_j - \mathbf{e}_k$ con $j \ne k$, e ognuno è la propria coradice. Il dato duale ha gli stessi reticoli e gli stessi insiemi. Quindi l'identità di $\mathbb{Z}^3$ è un isomorfismo.

La @prop:ccls-dual-invariants afferma che $Z(U(3)) \cong \operatorname{Hom}(\pi_1(U(3)), U(1))$. Infatti $\pi_1(U(3)) \cong \mathbb{Z}$ e $\operatorname{Hom}(\mathbb{Z}, U(1)) \cong U(1)$, e il centro è formato dagli scalari.
:::

::: solution exr:ccls-psu3-dual
Sia $\Phi$ il sistema di radici $A_2$ in un piano $E$ con il prodotto scalare per cui $(\alpha, \alpha) = 2$ per tutte le radici. Identifichiamo $E$ con il suo duale con questo prodotto scalare. Allora $\alpha^\vee = 2\alpha/(\alpha, \alpha) = \alpha$. Quindi $\mathbb{Z}\Phi^\vee = \mathbb{Z}\Phi$ e $P^\vee = P$.

$SU(3)$ è semplicemente connesso. Quindi il suo dato è $(P, \Phi, \mathbb{Z}\Phi^\vee, \Phi^\vee) = (P, \Phi, \mathbb{Z}\Phi, \Phi)$. $PSU(3)$ ha centro banale, quindi il suo dato è $(\mathbb{Z}\Phi, \Phi, P^\vee, \Phi^\vee) = (\mathbb{Z}\Phi, \Phi, P, \Phi)$. Questi due sono duale l'uno dell'altro.
:::

::: solution exr:ccls-small
La dimensione $\ell + |\Phi|$ di un gruppo semisemplice è una somma di numeri della @prop:ccls-table. I più piccoli sono $3$ per $A_1$, $8$ per $A_2$ e $10$ per $B_2$. Quindi fino alla dimensione $6$ l'algebra $\mathfrak{s}$ è $0$, $\mathfrak{su}(2)$ oppure $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$. Per $\mathfrak{s} = \mathfrak{su}(2)$ si usa la @prop:ccls-one-root con $k = \dim G - 3$, e per il terzo caso la @prop:ccls-four-groups.

| $\dim G$ | Gruppi | Numero |
| --- | --- | --- |
| $0$ | $\{e\}$ | $1$ |
| $1$ | $U(1)$ | $1$ |
| $2$ | $U(1)^2$ | $1$ |
| $3$ | $U(1)^3$, $SU(2)$, $SO(3)$ | $3$ |
| $4$ | $U(1)^4$, $SU(2) \times U(1)$, $SO(3) \times U(1)$, $U(2)$ | $4$ |
| $5$ | $U(1)^5$, $SU(2) \times U(1)^2$, $SO(3) \times U(1)^2$, $U(2) \times U(1)$ | $4$ |
| $6$ | $U(1)^6$, tre gruppi con $\mathfrak{s} = \mathfrak{su}(2)$ e $k = 3$, e i quattro della @prop:ccls-four-groups | $8$ |

I gruppi semplici di dimensione al più $8$ hanno tipi $A_1$ e $A_2$. Sono $SU(2)$, $SO(3)$, $SU(3)$ e $PSU(3)$, perché $2$ e $3$ hanno ogni due divisori.
:::

::: solution exr:ccls-su2-cubed
Un elemento centrale è $z = (\pm1, \pm1, \pm1)$, e genera $\{e, z\}$. Un automorfismo di $SU(2)^3$ permuta i tre fattori, perché permuta i tre ideali semplici. Fissa l'elemento $-1$ di un fattore a meno di questa permutazione. Tutte le permutazioni avvengono. Quindi il quoziente dipende solo dal numero $m$ di segni $-1$ in $z$, e valori diversi di $m$ danno gruppi non isomorfi (@cor:lcor-equivalence).

- $m = 0$: $SU(2)^3$.
- $m = 1$: $SO(3) \times SU(2)^2$.
- $m = 2$: $SO(4) \times SU(2)$, perché $(SU(2) \times SU(2))/\{\pm(1, 1)\} \cong SO(4)$.
- $m = 3$: $SU(2)^3/\{\pm(1, 1, 1)\}$, che non è un prodotto di gruppi più piccoli. In un prodotto di due gruppi non banali e connessi con questa algebra, un fattore avrebbe l'algebra $\mathfrak{su}(2)$. Il nucleo sarebbe un prodotto di un sottogruppo del centro di questo fattore $SU(2)$ e un sottogruppo del centro degli altri due. Ma $\{e, (-1, -1, -1)\}$ non è un tale prodotto.
:::

::: solution exr:ccls-outer-sun
Per il @cor:ccls-automorphisms cerchiamo le $f \in \operatorname{Aut}(R)$ che fissano la base. Una tale $f$ induce una simmetria del diagramma di Dynkin $A_{n-1}$. Le radici semplici generano $X \otimes \mathbb{R}$, quindi la simmetria determina $f$. Viceversa, una simmetria induce un'applicazione lineare che permuta le radici e conserva gli interi $\beta(\alpha^\vee)$. Quindi conserva $P$, ed è $X^*(T) = P$ per $SU(n)$. Quindi il gruppo è il gruppo delle simmetrie del diagramma. Per $n \ge 3$ si tratta di una linea con $n - 1 \ge 2$ vertici, la cui unica simmetria a parte l'identità è la riflessione. Quindi l'ordine è $2$.

L'applicazione $x \mapsto \bar x$ manda l'elemento centrale $\zeta I$ con $\zeta = e^{2\pi i/n}$ in $\bar\zeta I$. Per $n \ge 3$ si ha $\bar\zeta \ne \zeta$. Un automorfismo interno fissa il centro, quindi la coniugazione complessa non è interna.

Per $n = 2$ il diagramma ha un solo vertice e tutti gli automorfismi sono interni. Qui $\bar x = JxJ^{-1}$ con la matrice $J$ dell'@eq:mtor-j.
:::

::: solution exr:ccls-not-a-group
Se $N(x) = N(y) = 1$, allora $N(xy) = 1$ per il @lem:ccls-octonion-rules. Se $N(x) = 1$ si ha $\bar xx = x\bar x = 1$, e $\bar x(xy) = y$, $(yx)\bar x = y$. Quindi $\bar x$ è un inverso sia a sinistra che a destra. Per il @pit:ccls-not-associative $(e_1e_2)e_4 = e_7$ mentre $e_1(e_2e_4) = -e_7$. Così la legge associativa non vale per gli ottonioni unitari, e questi non formano un gruppo.

Supponi che un gruppo di Lie $G$ sia omeomorfo a $S^7$. Allora è compatto, connesso e semplicemente connesso, e la sua dimensione è $7$. Quindi è semisemplice per il @cor:ccls-semisimple. La dimensione di un gruppo semisemplice è una somma di dimensioni della @prop:ccls-table. Queste sono $3$, $8$ e numeri da $10$ in poi. Nessuna loro somma dà $7$. Questa è e questa è e questa è una contraddizione.
:::

::: solution exr:ccls-spin7-s7
*Parte 1.* Siano $u, w \in S^6$ ortogonali. Per il @lem:ccls-octonion-rules $L_u$ è ortogonale, $L_u^2 = -1$ e $L_uL_w = -L_wL_u$. Quindi $L_uL_wL_u^{-1} = -L_w$ e $L_uL_uL_u^{-1} = L_u$. Poiché $r_uw = w$ e $r_uu = -u$, questa è la formula per questi due casi. Tutti e due i membri sono lineari in $w \in \mathbb{R}^7$, quindi la formula vale per ogni $w$.

Sia $h \in O(8)$ che commuta con tutti gli $L_w$, e sia $a = h(1)$. Allora $h(w) = hL_w1 = L_wh(1) = wa$ per ogni $w$ immaginario. Questo vale anche per $w = 1$, quindi $h(x) = xa$ per ogni $x$. Da $h(ww') = w\,h(w')$ ottieni $(ww')a = w(w'a)$ per ogni $w, w'$ immaginari. Scrivi $a = r + sb$ con $r, s$ reali e $b$ unità immaginaria. Se $s \ne 0$, allora $(ww')b = w(w'b)$ per ogni $w, w'$ immaginari. Per il @lem:ccls-basic-triples esiste un automorfismo che manda $b$ in $e_4$, quindi anche $(ww')e_4 = w(w'e_4)$ per ogni $w, w'$. Questo è falso per $w = e_1$ e $w' = e_2$. Quindi $s = 0$ e $h = r$, e $r = \pm1$ perché $h$ è ortogonale.

*Parte 2.* Sia $D = \{L_uL_v : u, v \in S^6\}$. È compatto e connesso, contiene $L_uL_{-u} = 1$ e $L_uL_u = -1$, e $D^{-1} = D$ e $-D = D$. Per la parte 1
$$ (L_uL_v)L_w(L_uL_v)^{-1} = L_{r_ur_vw} . $$
Quindi ogni $h \in H$ ha una rotazione $\rho(h) \in SO(7)$ tale che $hL_wh^{-1} = L_{\rho(h)w}$, e $\rho \colon H \to SO(7)$ è un omomorfismo. Ogni rotazione di $\mathbb{R}^7$ è prodotto di al più tre coppie di riflessioni. Quindi $\rho(D \cdot D \cdot D) = SO(7)$. Il nucleo di $\rho$ è $\{\pm1\}$ per la parte 1. Quindi $H = \pm D \cdot D \cdot D = D \cdot D \cdot D$, e $H$ è compatto e connesso. Per il @thm:gsub-closed-subgroup $H$ è un gruppo di Lie, e $\rho$ è un rivestimento a due fogli. Poiché $\pi_1(SO(7))$ ha ordine $2$, un rivestimento connesso a due fogli è quello universale. Quindi $H \cong \mathrm{Spin}(7)$.

Sia $h \in H$ con $h(1) = 1$. Allora $h(w) = hL_w1 = L_{\rho(h)w}h(1) = \rho(h)w$ per $w$ immaginario. Quindi $h(wx) = hL_wx = L_{\rho(h)w}h(x) = h(w)h(x)$ per ogni $x$, e $h$ è un automorfismo di $\mathbb{O}$. Ora sia $g \in \operatorname{Aut}(\mathbb{O})$. Il gruppo è connesso, quindi $g$ agisce su $\mathbb{R}^7$ con determinante $1$. Esiste un $h \in H$ tale che $\rho(h)w = g(w)$ per $w$ immaginario. Poiché $gL_wg^{-1} = L_{g(w)}$, l'applicazione $h^{-1}g$ commuta con tutti i $L_w$. Quindi $g = \pm h \in H$. Quindi il sottogruppo che fissa $1$ è $\operatorname{Aut}(\mathbb{O}) = G_2$.

L'orbita di $1$ è diffeomorfa a $H/G_2$ (@prop:gsub-orbit). La sua dimensione è $21 - 14 = 7$. Quindi è aperta in $S^7$ ed è compatta. Poiché $S^7$ è connessa, l'orbita è $S^7$.
:::

::: solution exr:ccls-trivial-center
Sia $Z(G) = \{e\}$. Allora $G$ è semisemplice per il @cor:ccls-semisimple, e $X^*(T) = \mathbb{Z}\Phi$ per il @thm:ccls-classification. Siano $\Phi_1, \dots, \Phi_m$ le parti irriducibili di $\Phi$. Sia $G_j = S_j/Z(S_j)$, dove $S_j$ è il gruppo semplicemente connesso di $\Phi_j$. Allora $G_j$ è un gruppo di Lie compatto semplice e il suo reticolo dei caratteri è $\mathbb{Z}\Phi_j$. Il prodotto $G_1 \times \dots \times G_m$ ha sistema di radici $\Phi$ e reticolo dei caratteri $\bigoplus_j\mathbb{Z}\Phi_j = \mathbb{Z}\Phi$. Le coradici sono determinate dalle radici, perché il gruppo è semisemplice. Quindi i dati radicali sono isomorfi, e $G \cong G_1 \times \dots \times G_m$ per il @cor:ccls-isomorphic.
:::

::: solution exr:ccls-weights
Sia $G$ semplicemente connesso e sia $\lambda \in P$ dominante. Esiste un modulo irriducibile di dimensione finita di $\mathfrak{g}_{\mathbb{C}}$ con peso massimo $\lambda$ (@cor:hwm-finite-classification). Per il @thm:lcor-integrate esso è la derivata di una rappresentazione di $G$. Questa è irriducibile, perché $G$ è connesso e quindi gli sottospazi invarianti coincidono.

Ora supponi che cada ogni peso dominante di $P$. Allora ogni peso fondamentale $\omega_i$ è un peso di una rappresentazione di $G$. Quindi $e^{\omega_i}$ è un omomorfismo $T \to U(1)$ e $\omega_i \in X^*(T)$. Gli $\omega_i$ costituiscono una base di $P$, quindi $P \subseteq X^*(T)$. Con il @lem:ccls-center-bound otteniamo $X^*(T) = P$. Poiché $G$ è semisemplice, è semplicemente connesso per il @cor:ccls-simply-connected.
:::

::: solution exr:ccls-aut-group
Un automorfismo $\phi$ del gruppo connesso $G$ è determinato dalla sua derivata. Quindi $\operatorname{Aut}(G)$ è un sottogruppo di $\operatorname{Aut}(\mathfrak{g})$.

*$\operatorname{Aut}(\mathfrak{g})$.* Questo è un sottogruppo chiuso di $GL(\mathfrak{g})$. Conserva la forma di Killing, che è definita negativa. Quindi è compatto. Il suo algebra di Lie è formato dalle derivazioni di $\mathfrak{g}$, e queste sono le applicazioni $\operatorname{ad}X$ (@thm:kill-derivations-inner). Quindi la sua componente dell'identità è il gruppo connesso con algebra di Lie $\operatorname{ad}\mathfrak{g}$. Questo è $\operatorname{Ad}(G) \cong G/Z(G)$. Poiché il gruppo è compatto, ha un numero finito di componenti.

*$\operatorname{Aut}(G)$.* Sia $q \colon \widetilde G \to G$ il rivestimento universale. Ogni $\psi \in \operatorname{Aut}(\mathfrak{g})$ è la derivata di un automorfismo $\Psi$ di $\widetilde G$, e $\psi$ sta in $\operatorname{Aut}(G)$ esattamente quando $\Psi(\ker q) = \ker q$. Il gruppo $\operatorname{Aut}(\mathfrak{g})$ permuta gli elementi del gruppo finito $Z(\widetilde G)$ in questo modo. Gli elementi di $\operatorname{Ad}(G)$ danno automorfismi interni, che fissano il centro. Quindi $\operatorname{Aut}(G)$ contiene la componente dell'identità $\operatorname{Ad}(G)$, ed è un'unione di un numero finito delle sue classi laterali. Quindi è chiuso, compatto, e ha come componente dell'identità $\operatorname{Ad}(G) \cong G/Z(G)$.

Per il toro $U(1)^r$ il gruppo è $GL(r, \mathbb{Z})$, che è discreto. Per $r \ge 2$ è infinito. Quindi ha infinite componenti e l'enunciato è falso. Per $r = 1$ il gruppo è $\{\pm1\}$ e l'enunciato è vero.
:::

::: solution exr:ccls-commuting
Il piano è questo. Scrivi $x = \exp(2\pi iH)$ e traduciamo gli elementi di $Z_G(x) \cap N(T)$ in applicazioni affini che fissano $H$. Mostriamo che questi applicazioni sono prodotti di riflessioni e che ogni riflessione viene dalla componente dell'identità di $Z_G(x)$. Se $G$ è banale, non c'è nulla da dimostrare.

*Il gruppo affine.* Sia $T$ un toro massimale che contiene $x$, sia $V = i\mathfrak{t}$ munito di un prodotto scalare invariante rispetto a $W$, e sia $x = \exp(2\pi iH)$ con $H \in V$. Per $\alpha \in \Phi$ e $k \in \mathbb{Z}$ sia $s_{\alpha,k}v = v - (\alpha(v) - k)\alpha^\vee$. Questa è la riflessione ortogonale nell'iperpiano $M_{\alpha,k} = \{v : \alpha(v) = k\}$, che chiamiamo una parete. Sia $\mathcal{A}$ il gruppo delle applicazioni $v \mapsto wv + c$ con $w \in W$ e $c \in \mathbb{Z}\Phi^\vee$. Poiché $s_{\alpha,k}s_{\alpha,0}$ è la traslazione di $k\alpha^\vee$, il gruppo $\mathcal{A}$ è generato dagli $s_{\alpha,k}$. Permuta le pareti, perché $\alpha(\beta^\vee) \in \mathbb{Z}$ per tutte le radici. Ogni insieme limitato incontra solo un numero finito di pareti. Le componenti connesse del complementare di tutte le pareti sono dette alcove. $\mathcal{A}$ le permuta.

*Un muro tra due punti.* Supponi che il segmento da $p$ a $q$ attraversi il muro di una riflessione $s$, e che nessuno dei due punti vi appartenga. Allora $|sq - p| < |q - p|$, perché $sq$ sta dallo stesso lato di $p$. Sia $C$ un'alcova e sia $\mathcal{A}'$ il gruppo generato dalle riflessioni nei muri di $C$. Sia $C'$ un'altra alcova, $p \in C$ e $q \in C'$. L'orbita $\mathcal{A}'q$ è discreta, quindi contiene un punto $aq$ alla distanza minima da $p$. Se $aq \notin C$, allora un muro di $C$ separa $p$ da $aq$, e la riflessione in quel muro dà una distanza minore. Quindi $aC' = C$, e $\mathcal{A}'$ è transitiva sulle alcove. Ogni muro è il muro di qualche alcova $aC$ con $a \in \mathcal{A}'$, quindi la sua riflessione è $as a^{-1}$ con una riflessione $s$ in un muro di $C$. Quindi $\mathcal{A}' = \mathcal{A}$.

*Un elemento di $\mathcal{A}$ che fissa un'alcova è $1$.* Sia $b \ne 1$ con $bC = C$. Scrivi $b = s_1 \cdots s_m$ con riflessioni $s_i$ su pareti $M_i$ di $C$ e con $m$ il più piccolo possibile. Nella elenco $C, s_1C, s_1s_2C, \dots, bC = C$ le alcove di numero $i$ e $i + 1$ sono separate da una parete, $s_1 \cdots s_{i-1}M_i$. La prima è $M_1$. Poiché l'elenco ritorna a $C$, essa attraversa di nuovo $M_1$. Quindi $s_1 \cdots s_{i-1}M_i = M_1$ per qualche $i \ge 2$. Per le riflessioni questo significa $(s_1 \cdots s_{i-1})s_i(s_1 \cdots s_{i-1})^{-1} = s_1$. Quindi $s_1 \cdots s_i = s_1(s_1 \cdots s_{i-1}) = s_2 \cdots s_{i-1}$, e $b$ è un prodotto di $m - 2$ riflessioni. Questa è e questa è e questa è una contraddizione.

*Le applicazioni che fissano $H$.* Suppose $a \in \mathcal{A}$ con $aH = H$. Affermazione: $a$ è un prodotto di riflessioni $s_{\alpha,k}$ con $\alpha(H) = k$. Sia $B$ una palla piccola intorno a $H$ che incontra solo pareti per $H$, e sia $C$ un alcove con $H$ nella sua chiusura. Allora $aC$ ha anch'esso $H$ nella sua chiusura. Take $p \in C \cap B$ e $q \in aC \cap B$. Il gruppo generato dalle riflessioni nelle pareti per $H$ lascia invariante $B$. Come sopra troviamo un elemento $a'$ di esso tale che nessuna parete per $H$ separi $p$ e $a'q$. Allora nessuna parete affatto li separa, quindi $a'aC = C$ e $a'a = 1$. Questo dimostra l'affermazione.

*$Z_G(x)$ è connesso.* Sia $K$ la sua componente dell'identità, e sia $g \in Z_G(x)$. I tori $T$ e $gTg^{-1}$ sono tori massimali di $K$, quindi $cgTg^{-1}c^{-1} = T$ per qualche $c \in K$. Possiamo quindi supporre che $g \in N(T)$. Sia $w \in W$ la classe di $g$. Da $gxg^{-1} = x$ si ricava $H - wH \in X_*(T)$, e $X_*(T) = \mathbb{Z}\Phi^\vee$ perché $G$ è semplicemente connesso. Quindi $v \mapsto wv + (H - wH)$ è un elemento di $\mathcal{A}$ che fissa $H$. Per l'affermazione, $w$ è un prodotto di riflessioni $s_\alpha$ con $\alpha(H) \in \mathbb{Z}$. Per tale $\alpha$ si ha $e^\alpha(x) = 1$, quindi $x$ commuta con $\mathfrak{g}_{\pm\alpha}$, e $\varphi_\alpha(SU(2)) \subseteq K$. Quindi $n_\alpha \in K$ rappresenta $s_\alpha$. Quindi $w$ ha un rappresentante in $K$, e $g \in KT = K$.

*Il toro.* $y$ sta nel gruppo compatto connesso $K = Z_G(x)$. Quindi $y$ sta in un toro massimale $S$ di $K$. L'elemento $x$ è nel centro di $K$, quindi $x \in S$ per il @cor:mtor-center. Inoltre $S$ è contenuto in un toro massimale di $G$.

*$SO(3)$.* L'enunciato lì è falso. Le matrici $\operatorname{diag}(1, -1, -1)$ e $\operatorname{diag}(-1, -1, 1)$ commutano. Un toro massimale è una circonferenza e ha un solo elemento di ordine $2$, quindi non può contenerle tutte e due.
:::

::: solution exr:ccls-triality
*Automorfismo.* Sia $G = \mathrm{Spin}(8)$ e $L = \mathfrak{g}_{\mathbb{C}}$, con la coniugazione $\sigma$. Scegli una base $\alpha_1, \alpha_2, \alpha_3, \alpha_4$, dove $\alpha_2$ è il centro del diagramma di Dynkin $D_4$. Come nella dimostrazione del @thm:ccls-uniqueness, scegli $e_i \in \mathfrak{g}_{\alpha_i}$ e $f_i = -\sigma e_i$ con $[e_i, f_i] = \alpha_i^\vee$. La permutazione $\pi$ con $1 \mapsto 3 \mapsto 4 \mapsto 1$ e $2 \mapsto 2$ è una simmetria del diagramma. Per il @thm:ccls-isomorphism esiste un automorfismo $\tau$ di $L$ tale che $\tau e_i = e_{\pi(i)}$ e $\tau f_i = f_{\pi(i)}$. Le applicazioni $\tau^3$ e $\sigma\tau\sigma^{-1}\tau^{-1}$ fissano tutti gli $e_i$ e $f_i$. Quindi $\tau^3 = 1$, e $\tau$ commuta con $\sigma$ e manda $\mathfrak{g}$ in sé. Poiché $G$ è semplicemente connesso, $\tau$ è la derivata di un automorfismo di $G$ di ordine $3$, che chiamiamo anch'esso $\tau$.

*L'algebra fissa.* Sia $\mathfrak{k} = \{X \in \mathfrak{g} : \tau X = X\}$. Le $12$ radici positive sono $\alpha_2$, le tre $\alpha_i$, le tre $\alpha_2 + \alpha_i$, le tre $\alpha_2 + \alpha_i + \alpha_j$, $\beta = \alpha_1 + \alpha_2 + \alpha_3 + \alpha_4$ e $\beta + \alpha_2$, con $i, j$ distinti in $\{1, 3, 4\}$. Quindi $\tau$ ha tre radici positive fisse e tre orbite di lunghezza $3$. Per un'orbita di lunghezza $3$, i vettori fissi nella somma dei tre spazi delle radici hanno dimensione $1$.

Per le radici fissate $\tau$ è l'identità sullo spazio delle radici. Per $\alpha_2$ questo vale perché $\tau e_2 = e_2$. Sia $y = [e_1, [e_3, [e_4, e_2]]]$. Non è $0$, perché $\alpha_2 + \alpha_4$, $\alpha_2 + \alpha_4 + \alpha_3$ e $\beta$ sono radici. Le applicazioni $\operatorname{ad}e_1$, $\operatorname{ad}e_3$ e $\operatorname{ad}e_4$ commutano tra loro, quindi $\tau y = y$. Inoltre anche $[e_2, y] \ne 0$ è fisso. Per le radici negative applichiamo $\sigma$.

Su $i\mathfrak{t}$ i vettori fissi sono le combinazioni di $\alpha_2^\vee$ e $\alpha_1^\vee + \alpha_3^\vee + \alpha_4^\vee$. Quindi $\dim\mathfrak{k} = 2 + 2 \cdot (3 + 3) = 14$.

*Il tipo.* Sia $K_0$ la componente dell'identità del gruppo degli elementi fissi $K$. La sua algebra di Lie è $\mathfrak{k}$. Sia $R \in i\mathfrak{t}$ l'elemento tale che $\alpha_i(R) = 1$ per ogni $i$. È fissato da $\tau$ e nessuna radice è $0$ in $R$. Quindi il centralizzatore di $R$ in $\mathfrak{g}$ è $\mathfrak{t}$, e in $\mathfrak{k}$ è lo spazio $\mathfrak{t}^\tau$ degli elementi fissi di $\mathfrak{t}$. Quindi $\mathfrak{t}^\tau$ è una sottoalgebra abeliana massimale di $\mathfrak{k}$, e $K_0$ ha rango $2$ e $14 - 2 = 12$ radici. Se le radici generassero solo una retta, ce ne sarebbero al più due. Quindi formano un sistema di radici di rango $2$ con $12$ radici, e il suo tipo è $G_2$ (@thm:rsys-rank-two). Un gruppo compatto connesso di questo tipo è unico, perché $\mathbb{Z}\Phi = P$. Quindi $K_0 \cong G_2$.

*$K$ è connesso.* Sia $S$ il toro massimale di $K_0$ con algebra di Lie $\mathfrak{t}^\tau$, e sia $g \in K$. Dopo una moltiplicazione per un elemento di $K_0$ si ha $gSg^{-1} = S$. Il coniugio per $g$ permuta le radici di $K_0$ ed è lineare. Lascia invariante il sistema di radici $G_2$, quindi conserva gli angoli, e permuta le sei radici corte, che formano un esagono regolare. Quindi è una delle al più $12$ simmetrie di questo esagono. Il gruppo di Weyl di $G_2$ ha ordine $12$, quindi le contiene tutte. Così dopo una seconda moltiplicazione per un elemento di $K_0$ l'elemento $g$ commuta con $S$. Poiché $R \in i\mathfrak{t}^\tau$, il centralizzatore $Z_G(S)$ ha algebra di Lie $\mathfrak{t}$. È connesso (@thm:mtor-centralizer), quindi è $T$, e $g$ è un elemento fissato di $T$.

Per il @lem:ccls-simply-connected-lattice le corooti $\alpha_1^\vee, \dots, \alpha_4^\vee$ formano una base di $X_*(T)$. Quindi $T \cong U(1)^4$ e $\tau$ permuta le coordinate secondo $\pi$. Gli elementi fissi sono della forma $(t_1, t_2, t_1, t_1)$. Costituiscono un gruppo connesso con algebra di Lie $\mathfrak{t}^\tau$, quindi è $S$. Quindi $g \in S \subseteq K_0$ e $K = K_0 \cong G_2$.
:::

::: solution exr:ccls-lattices
Il test `TestBetween` di `examples/G12/rootdata` lo fa con la funzione `Between`. Lavora nella base delle corooti semplici e trova tutti i reticoli compresi tra le righe della matrice di Cartan e $\mathbb{Z}^\ell$.

| Tipo | $\pi_1$ | Centro | Numero di reticoli |
| --- | --- | --- | --- |
| $A_5$ | $0$ | $\mathbb{Z}/6$ | $1$ |
| $A_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ | $1$ |
| $A_5$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ | $1$ |
| $A_5$ | $\mathbb{Z}/6$ | $0$ | $1$ |
| $D_4$ | $0$ | $(\mathbb{Z}/2)^2$ | $1$ |
| $D_4$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $3$ |
| $D_4$ | $(\mathbb{Z}/2)^2$ | $0$ | $1$ |
| $D_5$ | $0$ | $\mathbb{Z}/4$ | $1$ |
| $D_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $1$ |
| $D_5$ | $\mathbb{Z}/4$ | $0$ | $1$ |

Per $D_4$ i tre reticoli al centro appartengono tutti a $SO(8)$, per l'@ex:ccls-so8. In ogni riga $|\pi_1| \cdot |Z|$ è il determinante della matrice di Cartan, quindi $6$, $4$ e $4$.
:::

::: solution exr:ccls-lean
Per i quaternioni $a$ e $b$ si ha $\overline{ab} = \bar b\bar a$. Quindi $|ab|^2 = ab\,\bar b\bar a = a|b|^2\bar a = |a|^2|b|^2$, perché il numero reale $|b|^2$ commuta con $a$. Per $a = a_1 + a_2i + a_3j + a_4k$ con $a_n$ interi, il numero $|a|^2$ è $a_1^2 + a_2^2 + a_3^2 + a_4^2$. Se anche $b$ ha coordinate intere, lo ha anche $ab$. Quindi il prodotto delle due somme è la somma dei quadrati delle quattro coordinate di $ab$.

In Lean scriviamo la norma come somma di quattro quadrati e `ring` verifica l'identità tra i polinomi.

lean
```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  simp only [normSq_def', re_mul, imI_mul, imJ_mul, imK_mul]
  ring
```
```

Mathlib definisce `normSq` come un'applicazione moltiplicativa, quindi `map_mul normSq a b` è anch'essa una dimostrazione.
:::
