---
title: Soluzioni
source: content/G8-riemannian-geometry/11-symmetric-spaces/solutions.md
source_hash: "8c555341"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rsym-opening
1. $\langle s_p x, s_p y \rangle = 4\langle x, p \rangle \langle y, p \rangle - 2\langle x, p \rangle \langle p, y \rangle - 2\langle x, p \rangle \langle p, y \rangle + \langle x, y \rangle = \langle x, y \rangle$. Un punto fisso soddisfa $x = \langle x, p \rangle p$, quindi è $p$ oppure $-p$.
2. Sì: la rotazione di $180°$ attorno alla retta per il punto e perpendicolare all'asse.
3. $A \mapsto 16A^{-1}$. È $S$ dopo l'isometria $A \mapsto \frac{1}{4}A$ e prima di $A \mapsto 4A$.
:::

::: answer chk:rsym-definition
1. Alla fine: la nuova geodetica arriva a $2t_0$, e solo per $t_0 > \frac{b}{2}$ questo è successivo a $b$.
2. No. Non è completa, contro il @thm:rsym-homogeneous.
3. La rotazione di angolo $t$ attorno all'asse dell'equatore. È l'identità per $t \in 2\pi\mathbb{Z}$.
:::

::: answer chk:rsym-local
1. No. $R$ manda tre vettori in uno, quindi i quattro segni si cancellano e non c'è alcuna condizione.
2. $M$ non è semplicemente connessa, poiché $\pi_1(L(5, 1)) \cong \mathbb{Z}/5$. L'applicazione $L$ conserva la curvatura.
3. No. È localmente simmetrica, ma il suo gruppo fondamentale non è abeliano, contro l'@exr:rsym-abelian.
:::

::: answer chk:rsym-pairs
1. La seconda e la terza possono non valere. La prima vale per ogni sottogruppo.
2. $K$ è regolare, quindi $h_i \to e$ in $G$ implica $h_i \to e$ in $K$. È chiuso, quindi $G/K$ è uno spazio di Hausdorff. La compattezza serve solo per il prodotto scalare nel @thm:rsym-pair.
3. L'elemento $(a, a)$ agisce con $x \mapsto axa^{-1}$, quindi agisce su $T_1U$ con $\mathrm{Ad}(a)$. Per $\mathrm{SU}(2)$ queste sono le rotazioni di $\mathbb{R}^3$.
:::

::: answer chk:rsym-curvature
1. $R(X, Y)Z$ non cambia e $K$ viene diviso per $c$.
2. Solo se $[\mathfrak{p}, \mathfrak{p}] = 0$, poiché $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$ e $\mathfrak{k} \cap \mathfrak{p} = 0$. Allo stesso modo un sistema triplo di Lie è una sottoalgebra esattamente se è abeliano.
3. Per l'@eq:rcur-cpn si ha $R(u, v)v = u + 3\langle u, iv \rangle iv$ per $u, v$ ortonormali. Prendi $u = e_1$ e $v = \frac{1}{\sqrt{2}}(ie_1 + e_2)$. Allora $\langle u, iv \rangle \ne 0$ e $iv = \frac{1}{\sqrt{2}}(-e_1 + ie_2)$ non appartiene al piano di $u$ e $v$.
:::

::: answer chk:rsym-duality
1. Nessuno dei tre. I fattori sono $M_+ = S^2$ e $M_- = \mathbb{H}^2$, e $M_0$ è un punto.
2. È piatto, poiché $R^* = 0$ per la @prop:rsym-dual.
3. La matrice $i \cdot 1$ appartiene a $\mathfrak{k}$ e commuta con tutto $\mathfrak{p}$.
:::

::: answer chk:rsym-spd
1. $\sqrt{2}\log 4 \approx 1.961$ e $\sqrt{3}\log 4 \approx 2.401$.
2. Esattamente se $VW = WV$, per $V, W$ linearmente indipendenti, poiché $\operatorname{tr}([V, W]^2) = -|[V, W]|^2$.
3. In tutti e due i casi, sì. Le geodetiche sono $4^t \cdot 1$ e $\operatorname{diag}(1, 4^t)$, e percorrono i segmenti.
:::

::: answer chk:rsym-rank
1. Tutti e due hanno rango $2$. Una geodetica in ogni fattore dà un piatto di $S^2 \times \mathbb{H}^2$.
2. Quelle con due elementi uguali. Commutano con matrici non diagonali.
3. Il fattore $\mathbb{R}$. Aggiunge $1$ al rango $n - 1$.
:::

::: answer chk:rsym-uses
1. Sì. Sia $C \supseteq \mathrm{O}(n)$ compatto. Ha un punto fisso $P$ nella varietà di Hadamard $\mathcal{P}_n$. Come nel @cor:rsym-maximal-compact si ha $P = c \cdot 1$, quindi $gg^{\mathsf{T}} = 1$ per $g \in C$.
2. No. Con pesi uguali $f$ ha due punti minimi, i due punti nel mezzo tra loro.
3. Commutano, quindi è $\operatorname{diag}(\sqrt[3]{8}, \sqrt[3]{27}) = \operatorname{diag}(2, 3)$.
:::

## Esercizi

::: solution exr:rsym-cylinder
$s(e^{i\theta}, y) = (e^{i(2a - \theta)}, 2b - y)$ è un'isometria del prodotto che fissa il punto e ha derivata $-1$ in quel punto. Un punto fisso soddisfa $y = b$ e $e^{i\theta} = \pm e^{ia}$. Quindi ce ne sono due.
:::

::: solution exr:rsym-diagonal
$A^{-1}B = \operatorname{diag}(2, 1, \frac{1}{4})$. I logaritmi sono $\log 2$, $0$ e $-2\log 2$, quindi $d = \sqrt{5}\log 2 \approx 1.550$. Le matrici commutano, quindi il punto medio è $A^{1/2}B^{1/2} = \operatorname{diag}(\sqrt{2}, 2, 2)$.
:::

::: solution exr:rsym-rank-products
Per $S^2 \times S^2$ si ha $\mathfrak{p} = \mathfrak{p}_1 \oplus \mathfrak{p}_2$, e le parti commutano. Un sottospazio abeliano ha immagini abeliane in $\mathfrak{p}_1$ e $\mathfrak{p}_2$. Queste hanno dimensione al più $1$, poiché $S^2$ ha $K = 1$. Quindi il rango è $2$, e un prodotto di due circonferenze massime è un piatto massimale. Il toro è piatto, quindi il suo rango è $2$ e il piatto massimale è $T^2$.
:::

::: solution exr:rsym-h2-brackets
$[E_1, E_2] = 2U$, $[U, E_1] = -2E_2$ e $[U, E_2] = 2E_1$. Qui $\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$ e $\mathfrak{k} = \mathbb{R}U$. Quindi $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$, $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$ e $[\mathfrak{k}, \mathfrak{k}] = 0$.
:::

::: solution exr:rsym-product
Se $M$ e $N$ sono simmetriche, $(x, y) \mapsto (s_p(x), s_q(y))$ è la simmetria in $(p, q)$.

Viceversa sia $s$ la simmetria di $M \times N$ in $(p, q)$. Il prodotto è completo per il @thm:rsym-homogeneous, quindi $M$ è completa. Ogni $x \in M$ è $\exp_p v$ per qualche $v$. Per l'@eq:rsym-exp si ha $s(\exp_p v, q) = (\exp_p(-v), q)$. Quindi $s$ manda $M \times \{q\}$ in se stesso e, poiché $s \circ s = \mathrm{id}$, su se stesso. La restrizione è un'isometria di $M$ con punto fisso $p$ e derivata $-1$. Lo stesso vale per $N$.
:::

::: solution exr:rsym-transport
Sia $c$ formata da geodetiche da $p_{i-1}$ a $p_i$ per $i = 1, \dots, m$. Per la @prop:rsym-transvection il trasporto parallelo lungo la $i$-esima è la derivata in $p_{i-1}$ di una trasvezione $\varphi_i$ con $\varphi_i(p_{i-1}) = p_i$. Quindi il trasporto lungo $c$ è la derivata in $p$ di $\varphi_m \circ \dots \circ \varphi_1$. Se $q = p$, questa isometria fissa $p$.

Su $S^2$ sia il triangolo con vertici $e_1, e_2, e_3$. Le tre trasvezioni sono le rotazioni di $90°$ attorno a $e_3$, $e_1$ e $e_2$. La prima manda $e_2$ in $-e_1$, la seconda fissa $-e_1$, e la terza lo manda in $e_3$. Quindi il prodotto fissa $e_1$ e manda $e_2$ in $e_3$. È la rotazione di $90°$ attorno a $p = e_1$.
:::

::: solution exr:rsym-invariance
Le applicazioni $A \mapsto A^{-1}$ e $A \mapsto CAC^{\mathsf{T}}$ sono isometrie per il @thm:rsym-spd, quindi conservano $d$. Sia $P$ il punto medio della geodetica da $A$ a $B$. Per l'@eq:rsym-exp la sua simmetria $X \mapsto PX^{-1}P$ scambia $A$ e $B$.
:::

::: solution exr:rsym-closed-geodesics
Scrivi $M = G/K$ come nella @prop:rsym-converse. Il gruppo $G$ è compatto per la @prop:hori-isometry-compact. Sia $X \in \mathfrak{p}$ un versore e sia $T$ la chiusura di $\{\exp(tX)\}$ in $G$. È un gruppo abeliano compatto e connesso, e un gruppo di Lie per la dimostrazione del @thm:lgp-closed-subgroup. Poiché $\sigma(\exp tX) = \exp(-tX)$, vale $\sigma(a) = a^{-1}$ per ogni $a \in T$. Quindi l'algebra di Lie di $T$ è contenuta in $\mathfrak{p}$. È abeliana e contiene $X$, e il rango è $1$, quindi è $\mathbb{R}X$. Quindi $T$ è un gruppo compatto connesso di dimensione $1$, una circonferenza, e $\exp(tX) = e$ per qualche $t > 0$. Quindi $\exp(tX)o$ è una geodetica chiusa.

Sia $Y$ un altro versore in $\mathfrak{p}$. Le rette $\mathbb{R}X$ e $\mathbb{R}Y$ sono abeliane massimali. Per il @thm:rsym-maximal-flats esiste un $k \in K$ con $\mathrm{Ad}(k)X = \pm Y$. Quindi $k$ manda una geodetica nell'altra, forse con il verso opposto, e i periodi sono uguali. Per le geodetiche da altri punti usa che $G$ agisce in modo transitivo.
:::

::: solution exr:rsym-determinant
Sia $S = A^{-1/2}BA^{-1/2}$ con autovalori $\lambda_i > 0$. Allora $\det\gamma(t) = \det A \, (\det S)^t = \det A \, (\frac{\det B}{\det A})^t$. Questa è la formula.

Sul segmento $(1 - t)A + tB = A^{1/2}((1 - t) + tS)A^{1/2}$ il determinante è $\det A\prod_i(1 - t + t\lambda_i)$. Il logaritmo è concavo, quindi $\log(1 - t + t\lambda_i) \ge t\log\lambda_i$. Il prodotto su $i$ dà la tesi. Per $0 < t < 1$ il logaritmo dà uguaglianza solo se tutti $\lambda_i = 1$. Quindi i due sono uguali esattamente se $A = B$ oppure $t \in \{0, 1\}$.
:::

::: solution exr:rsym-abelian
*Ogni classe contiene un laccio geodetico.* Sia $\tilde{p}$ un punto sopra $p$ nel rivestimento universale, che è completo per il @cor:hori-covering-complete. Un laccio $c$ in $p$ si solleva a un cammino da $\tilde{p}$ a un qualche $\tilde{p}'$ sopra $p$. Una geodetica minima da $\tilde{p}$ a $\tilde{p}'$ ha gli stessi estremi, quindi la sua immagine è un laccio geodetico nella classe di $c$.

*La simmetria lo inverte.* Sia $\gamma \colon \mathbb{R} \to M$ una geodetica con $\gamma(0) = \gamma(1) = p$ non costante. Per le sue trasvezioni $\gamma(t + 1) = \tau_t\tau_1(p) = \tau_t(p) = \gamma(t)$. Quindi $s_p(\gamma(t)) = \gamma(-t) = \gamma(1 - t)$, il laccio percorso all'indietro.

Quindi l'omomorfismo $(s_p)_*$ di $\pi_1(M, p)$ è $\alpha \mapsto \alpha^{-1}$. Quindi $\beta^{-1}\alpha^{-1} = (\alpha\beta)^{-1} = \alpha^{-1}\beta^{-1}$ per tutti gli $\alpha, \beta$, e il gruppo è abeliano.
:::

::: solution exr:rsym-cpn-dual
*Parte 1.* Poiché $\operatorname{Re} v^*w = 0$, vale $v^*w = i\tau$ con $\tau \in \mathbb{R}$. Un prodotto di matrici dà
$$ [X_v, X_w] = \begin{pmatrix} -2i\tau & 0 \\ 0 & wv^* - vw^* \end{pmatrix} , \qquad [[X_v, X_w], X_w] = X_u \ \text{ con } \ u = (wv^* - vw^*)w + 2i\tau w = 3i\tau w - v . $$
Per l'@eq:rsym-curvature $K = \langle -u, v \rangle = 1 - 3\operatorname{Re}((i\tau w)^*v) = 1 + 3\tau^2$. Qui $\tau^2 = \langle iw, v \rangle^2$, quindi questa è l'@eq:rcur-cpn. Tutti i valori $\tau \in [-1, 1]$ si realizzano, e $1 \le K \le 4$.

*Parte 2.* Per la @prop:rsym-dual lo spazio duale ha curvature da $-4$ a $-1$. Per $\tau = \pm 1$ il piano è la retta complessa di $v$. Per $\tau = 0$ è un piano con $v^*w = 0$. In tutti e due i casi $u$ appartiene al piano, e anche la parentesi con $X_v$. Quindi questi piani sono sistemi tripli di Lie. Sono tangenti a superfici totalmente geodetiche con $K = -4$ e con $K = -1$ (@prop:rsym-triple).
:::

::: solution exr:rsym-conjugate
Per l'@eq:rsym-curvature $R(Y, X)X = -[[Y, X], X] = -(\operatorname{ad} X)^2 Y$. Il primo membro è simmetrico in $Y$ per le simmetrie di $R$. Scrivi un campo di Jacobi lungo $\gamma$ come $J(t) = d(\exp tX)j(t)$ con $j(t) \in \mathfrak{p}$. Le applicazioni $d(\exp tX)$ sono il trasporto parallelo e conservano $R$. Quindi $j'' = (\operatorname{ad} X)^2 j$.

In una base di autovettori $e_1, \dots, e_N$ di $\mathfrak{p}$ le soluzioni con $j(0) = 0$ sono somme di $\sin(\lambda t)e_j$ per l'autovalore $-\lambda^2$, di $te_j$ per $0$ e di $\sinh(\mu t)e_j$ per $\mu^2 > 0$. Solo il primo tipo ha zeri con $t > 0$, in $t = \frac{\pi m}{\lambda}$. La molteplicità di $\gamma(t)$ è il numero degli $e_j$ con autovalore $-\lambda^2 < 0$ e $\lambda t \in \pi\mathbb{Z}$.

Per $S^n$ l'autovalore $-1$ ha molteplicità $n - 1$, e i punti coniugati sono in $\pi m$. Per $\mathbb{C}P^n$ e $X = X_w$ l'ultima soluzione dà l'autovalore $-4$ su $iw$ e $-1$ sulle $2n - 2$ direzioni con $v^*w = 0$. Quindi la molteplicità è $1$ in $\frac{\pi}{2}, \frac{3\pi}{2}, \dots$ e $2n - 1$ in $\pi, 2\pi, \dots$. Per il tipo non compatto la curvatura è $\le 0$, quindi non ci sono autovalori negativi né punti coniugati.
:::

::: solution exr:rsym-polar
Sia $A = gg^{\mathsf{T}}$. La geodetica da $1$ ad $A$ è $A^t$. Sia $p = A^{1/2}$ il suo punto medio e $k = p^{-1}g$. Allora $kk^{\mathsf{T}} = p^{-1}Ap^{-1} = 1$, quindi $k \in \mathrm{O}(n)$ e $g = pk$. Se inoltre $g = p'k'$, allora $p'^2 = gg^{\mathsf{T}} = A$. Quindi $p'$ è il punto medio dell'unica geodetica da $1$ ad $A$, e $p' = p$, $k' = k$.

L'applicazione $(p, k) \mapsto pk$ è liscia ed è una biiezione. Per il @thm:rsym-spd $\exp_1$ è un diffeomorfismo, quindi $A^{1/2} = \exp_1(\frac{1}{2}\exp_1^{-1}(A))$ dipende in modo liscio da $A$. Quindi $p$ e $k = p^{-1}g$ dipendono in modo liscio da $g$.
:::

::: solution exr:rsym-sl3
Prendi una base ortonormale di autovettori di $V$ con autovalori $\mu_1, \mu_2, \mu_3$. Le voci di $[V, W]$ sono $(\mu_a - \mu_b)W_{ab}$. Quindi
$$ K(V, W) = -\tfrac{1}{4}|[V, W]|^2 = -\tfrac{1}{4}\sum_{a \ne b}(\mu_a - \mu_b)^2 W_{ab}^2 . $$
Qui $(\mu_a - \mu_b)^2 \le 2(\mu_a^2 + \mu_b^2) \le 2$ e $\sum W_{ab}^2 \le 1$, quindi $K \ge -\frac{1}{2}$. Il piano dell'@ex:rsym-spd2, inserito nelle prime due coordinate, ha $K = -\frac{1}{2}$.

$K = 0$ vale esattamente se $V$ e $W$ commutano, quindi se sono diagonali in una base ortonormale. Questi sono i piani tangenti dei piatti massimali per $1$.

Un piatto massimale che contiene $e^{tV}$ corrisponde a un sottospazio abeliano massimale con $V \in \mathfrak{a}$, quindi a tre rette ortogonali di autovettori di $V$. Se i $\mu_a$ sono distinti, ce n'è uno. Se due sono uguali, ogni coppia ortogonale di rette nel loro piano dà un piatto, e ce ne sono infiniti.
:::

::: solution exr:rsym-tori
La metrica definisce un prodotto scalare su $\mathfrak{u}$ che $\mathrm{Ad}(U)$ conserva. Quindi ogni $\operatorname{ad} A$ è antisimmetrica e $\langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$.

*Parte 1.* Le applicazioni $(\operatorname{ad} A)^2$ per $A \in \mathfrak{t}$ sono simmetriche e commutano. Quindi $\mathfrak{u}$ ha una base $e_j$ con $(\operatorname{ad} A)^2 e_j = q_j(A)e_j$, e $q_j(A)|e_j|^2 = -|[A, e_j]|^2$. Se $q_j = 0$, allora $e_j$ commuta con $\mathfrak{t}$, quindi $e_j \in \mathfrak{t}$ per massimalità. Gli zeri delle altre forme quadratiche $q_j$ non coprono $\mathfrak{t}$. Scegli $H$ fuori da questi zeri. Se $[H, X] = 0$ per $X = \sum x_j e_j$, allora $q_j(H)x_j = 0$ per ogni $j$. Quindi $X \in \mathfrak{t}$.

*Parte 2.* Sia $\varphi(u) = \langle \mathrm{Ad}(u)X, H \rangle$ e sia massimo sul gruppo compatto $U$ in $u$, con $Y = \mathrm{Ad}(u)X$. Per ogni $Z \in \mathfrak{u}$ la derivata di $\varphi(\exp(tZ)u)$ in $t = 0$ è $0 = \langle [Z, Y], H \rangle = \langle Z, [Y, H] \rangle$. Quindi $[Y, H] = 0$ e $Y \in \mathfrak{t}$.

*Parte 3.* Siano $T$ e $T'$ tori massimali con algebre di Lie $\mathfrak{t}$ e $\mathfrak{t}'$. Sono abeliani massimali: per un $\mathfrak{s} \supseteq \mathfrak{t}$ abeliano la chiusura di $\exp\mathfrak{s}$ è un toro che contiene $T$, come nella Sezione 11.8. Sia $H' \in \mathfrak{t}'$ come nella parte 1. Per la parte 2 esiste un $u$ con $\mathrm{Ad}(u)H' \in \mathfrak{t}$. Tutto $\mathfrak{t}$ commuta con $\mathrm{Ad}(u)H'$, quindi $\mathfrak{t} \subseteq \mathrm{Ad}(u)\mathfrak{t}'$. Tutti e due sono massimali, quindi sono uguali, e $T = uT'u^{-1}$.

Sia $g \in U$. Per il @cor:hori-group-exp $g = \exp X$ per qualche $X \in \mathfrak{u}$. Con $u$ della parte 2 si ha $ugu^{-1} = \exp(\mathrm{Ad}(u)X) \in T$. Quindi $g$ appartiene al toro massimale $u^{-1}Tu$.
:::

::: solution exr:rsym-negative
La varietà $M$ è completa, quindi $\tilde{M}$ è completa, semplicemente connessa e localmente simmetrica. Per il @thm:rsym-global è uno spazio simmetrico. Poiché $K < 0$ e $\dim \ge 2$, $\operatorname{Ric} < 0$. Quindi è di tipo non compatto. Se avesse un piatto di dimensione $2$, i piani tangenti del piatto avrebbero $K = 0$ per il @lem:rsym-flats e l'@eq:rsym-curvature. Quindi il rango è $1$.

Siano $X, Y$ versori in $\mathfrak{p}$. Le rette $\mathbb{R}X$ e $\mathbb{R}Y$ sono abeliane massimali, quindi per il @thm:rsym-maximal-flats qualche $k \in K$ ha $\mathrm{Ad}(k)X = \pm Y$. Se il segno è $-1$, componi $k$ con la simmetria $s_o$. Quindi le isometrie che fissano $o$ agiscono in modo transitivo sui versori in $o$. Lo spazio è omogeneo, quindi le isometrie agiscono in modo transitivo su tutti i versori tangenti.

Enunciamo l'elenco senza dimostrazione. A meno di scala $\tilde{M}$ è $\mathbb{H}^n$, oppure il duale dello spazio proiettivo complesso $\mathbb{C}P^n$ o di quello quaternionico per $n \ge 2$, oppure il duale del piano di Cayley, di dimensione $16$ [@helgason2001].
:::

::: solution exr:rsym-newton
In $X$ sia $L_i = \log(X^{-1/2}A_iX^{-1/2}) = U_i\operatorname{diag}(\mu)U_i^{\mathsf{T}}$. Il gradiente cambiato di segno è $S = \sum w_iL_i$. Lungo la geodetica verso $A_i$ la curvatura nella direzione della voce $(a, b)$, moltiplicata per il quadrato della lunghezza, è $-\kappa^2$, per l'@exr:rsym-sl3. Quindi i campi di Jacobi sono multipli di $\sinh$, e questo dà il fattore $\kappa\coth\kappa$. Un passo di Newton risolve le equazioni lineari $\sum w_iU_i(m_i \circ (U_i^{\mathsf{T}}DU_i))U_i^{\mathsf{T}} = S$ per una $D$ simmetrica. Qui $m_i$ è la matrice dei fattori e $\circ$ è il prodotto elemento per elemento. Poi sostituisce $X$ con $X^{1/2}e^DX^{1/2}$.

La funzione `Newton` in `examples/G8/symmetric` fa questo. Per dieci matrici casuali e il punto iniziale $A_1$ le lunghezze del gradiente sono le seguenti.

| Passo | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| Newton | $3.43$ | $0.399$ | $1.5 \cdot 10^{-3}$ | $2.8 \cdot 10^{-8}$ | $< 10^{-14}$ |
| @alg:rsym-mean | $3.43$ | $0.951$ | $0.549$ | $0.332$ | $0.210$ |

Quindi Newton richiede $4$ passi per l'errore $10^{-12}$, mentre l'@alg:rsym-mean ne richiede $68$. Le medie delle matrici $CA_iC^{\mathsf{T}}$ e $CXC^{\mathsf{T}}$ coincidono a $10^{-9}$, come afferma la parte 3 della @prop:rsym-mean.
:::

::: solution exr:rsym-lean
I due segni si cancellano, per `neg_lie` e `lie_neg`.

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  rw [LieHom.map_lie, hX, hY, neg_lie, lie_neg, neg_neg]
```
:::
