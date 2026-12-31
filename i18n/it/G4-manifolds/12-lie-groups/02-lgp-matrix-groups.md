---
title: Gruppi di matrici
source: content/G4-manifolds/12-lie-groups/02-lgp-matrix-groups.md
source_hash: "569b13cf"
translator: agent
reviewed_by: ""
---

Le rotazioni del piano sono le matrici $\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$, e il loro prodotto somma gli angoli, come per $e^{it} \in S^1$. Quindi $SO(2)$ e $S^1$ sono lo stesso gruppo di Lie in due forme, una dentro $\mathrm{GL}_2(\mathbb{R})$ e una dentro $\mathbb{C}$. Molti gruppi di Lie stanno dentro $\mathrm{GL}_n(\mathbb{R})$ come insiemi di livello, e il Capitolo 3 ne ha già trovati diversi.

## Sottogruppi che sono varietà

Sia $H$ un sottogruppo di un gruppo di Lie $G$ che è anche una sottovarietà regolare. Il prodotto $H \times H \to G$ è la restrizione di $m$, quindi è liscio, e i suoi valori appartengono a $H$. Per il @thm:sie-immersed-smooth risulta liscio come applicazione in $H$, e lo stesso vale per l'inversione. Quindi $H$ è un gruppo di Lie.

::: definition def:lgp-matrix-lie-group (Gruppo di Lie di matrici)
Un **gruppo di Lie di matrici** è un sottogruppo di $\mathrm{GL}_n(\mathbb{R})$ che è un insieme chiuso e una sottovarietà regolare di $\mathrm{GL}_n(\mathbb{R})$.
:::

::: lean def:lgp-matrix-lie-group
:::

Per la @sec:lgp-closed-subgroups la seconda condizione segue dalla prima: ogni sottogruppo chiuso di $\mathrm{GL}_n(\mathbb{R})$ è una sottovarietà. Una matrice complessa $A + iB$ agisce su $\mathbb{C}^n = \mathbb{R}^{2n}$ come la matrice reale $\begin{pmatrix} A & -B \\ B & A \end{pmatrix}$. Questo mette $\mathrm{GL}_n(\mathbb{C})$ dentro $\mathrm{GL}_{2n}(\mathbb{R})$ come sottogruppo chiuso, quindi i gruppi di matrici complesse si considerano gruppi di Lie di matrici.

Scrivi $A^* = \bar{A}^{\mathsf{T}}$ per la trasposta coniugata e $J = \operatorname{diag}(1, 1, -1)$. I gruppi della proposizione seguente sono il gruppo ortogonale $O(n)$, il gruppo ortogonale speciale $SO(n)$ e il gruppo lineare speciale $SL(n, \mathbb{R})$. Ci sono anche il gruppo unitario $U(n) = \{ A \in \mathrm{GL}_n(\mathbb{C}) : A^* A = I \}$, il gruppo unitario speciale $SU(n) = \{ A \in U(n) : \det A = 1 \}$ e il gruppo $O(2, 1)$ della @prop:sie-lorentz.

::: proposition prop:lgp-dimensions (I gruppi classici) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
Ogni gruppo nella tabella è un gruppo di Lie di matrici, con la dimensione e lo spazio tangente in $I$ indicati.

| gruppo | dimensione | spazio tangente in $I$ |
| --- | --- | --- |
| $O(n)$, $SO(n)$ | $n(n-1)/2$ | $B^{\mathsf{T}} = -B$ |
| $SL(n, \mathbb{R})$ | $n^2 - 1$ | $\operatorname{tr} B = 0$ |
| $U(n)$ | $n^2$ | $B^* = -B$ |
| $SU(n)$ | $n^2 - 1$ | $B^* = -B$ e $\operatorname{tr} B = 0$ |
| $O(2, 1)$ | $3$ | $B^{\mathsf{T}} J + J B = 0$ |

I gruppi $O(n)$, $SO(n)$, $U(n)$ e $SU(n)$ sono compatti, mentre $SL(n, \mathbb{R})$ per $n \ge 2$ e $O(2, 1)$ non lo sono.
:::

::: proof
Ogni gruppo è definito da equazioni polinomiali negli elementi, quindi è chiuso in $\mathrm{GL}_n$. I gruppi $O(n)$ e $SO(n)$ sono quelli della @prop:sie-orthogonal-group, $SL(n, \mathbb{R})$ è l'insieme di livello di $\det$ che viene subito dopo, e $O(2, 1)$ è quello della @prop:sie-lorentz. Le matrici $\operatorname{diag}(t, 1/t, 1, \dots, 1)$ mostrano che $SL(n, \mathbb{R})$ non è limitato.

Per $U(n)$, sia $F(A) = A^* A$, un'applicazione da $M(n, \mathbb{C}) = \mathbb{R}^{2n^2}$ allo spazio $\mathrm{Herm}(n)$ delle matrici con $C^* = C$, di dimensione reale $n^2$. Allora $dF_A(B) = B^* A + A^* B$. Per $A \in U(n)$ e $C \in \mathrm{Herm}(n)$, la matrice $B = AC/2$ dà $B^* A + A^* B = C$, proprio come per $O(n)$. Quindi $I$ è un valore regolare, $U(n)$ ha dimensione $2n^2 - n^2 = n^2$, e il suo spazio tangente in $I$ è $\ker dF_I = \{ B : B^* + B = 0 \}$. Le colonne di una matrice unitaria sono versori di $\mathbb{C}^n$, quindi $U(n)$ è limitato e compatto.

Per $SU(n)$, l'applicazione $\det \colon U(n) \to S^1$ ha valori in $S^1$, poiché $|\det A|^2 = \det(A^* A) = 1$. La curva $A \operatorname{diag}(e^{it}, 1, \dots, 1)$ sta in $U(n)$, e il suo determinante $e^{it} \det A$ percorre $S^1$ con velocità non nulla. Quindi $d\det_A$ è suriettiva su $T S^1$, e $SU(n) = \det^{-1}(1)$ è un insieme di livello regolare di dimensione $n^2 - 1$. Il suo spazio tangente è il nucleo di $d\det_I(B) = \operatorname{tr} B$ su $T_I U(n)$.
:::

La tabella dà $U(1) = S^1$ per $n = 1$ e $SO(2) = S^1$ per $n = 2$, di dimensione $1$. $SO(3)$ e $O(2, 1)$ hanno la stessa dimensione $3$, e la @sec:lgp-link-g2 li confronta.

## Il gruppo SU(2) è la sfera

Una matrice $A \in SU(2)$ ha come prima colonna un versore $(\alpha, \beta) \in \mathbb{C}^2$, e la sua seconda colonna è un versore ortogonale al primo. Questo versore è $\lambda(-\bar{\beta}, \bar{\alpha})$ con $|\lambda| = 1$, e allora $\det A = \lambda(|\alpha|^2 + |\beta|^2) = \lambda$. Quindi $\det A = 1$ impone
$$ A = \begin{pmatrix} \alpha & -\bar{\beta} \\ \beta & \bar{\alpha} \end{pmatrix} , \qquad |\alpha|^2 + |\beta|^2 = 1 . $$ {#eq:lgp-su2}
L'applicazione $A \mapsto (\alpha, \beta)$ è la restrizione di un'applicazione lineare, ed è un diffeomorfismo da $SU(2)$ su $S^3 \subset \mathbb{C}^2$. Rispetta la struttura di gruppo di $S^3$ trovata nella @sec:lgp-lie-groups. Manda il quaternione $q = a + bi + cj + dk$ in
$$ \varphi(q) = \begin{pmatrix} a + bi & -c - di \\ c - di & a - bi \end{pmatrix} . $$ {#eq:lgp-quaternion-matrix}
L'applicazione $\varphi$ è lineare, e $\varphi(i)^2 = \varphi(j)^2 = \varphi(k)^2 = -I$ e $\varphi(i)\varphi(j) = \varphi(k)$ per moltiplicazione diretta. Quindi $\varphi$ rispetta le regole dell'@eq:lgp-hamilton ed è moltiplicativa, con $\det \varphi(q) = |q|^2$. Ha la forma dell'@eq:lgp-su2 con $\alpha = a + bi$ e $\beta = c - di$. Quindi $\varphi$ è un isomorfismo di gruppi di Lie dai quaternioni unitari a $SU(2)$.

## Componenti

Il gruppo $O(2)$ è formato da due circonferenze, le rotazioni e le riflessioni (@fig:sie-orthogonal). Allo stesso modo $\det \colon O(n) \to \{ 1, -1 \}$ suddivide $O(n)$ nei due insiemi chiusi e aperti $SO(n)$ e $\det^{-1}(-1)$. Per $n = 3$ il primo è connesso: ogni rotazione è $R(\mathbf{n}, \theta)$ per un asse $\mathbf{n}$ (@lem:smf-axis), e $t \mapsto R(\mathbf{n}, t\theta)$ la collega a $I$. La moltiplicazione per $\operatorname{diag}(1, 1, -1)$ manda $SO(3)$ sull'altro insieme. Quindi $O(3)$ ha esattamente due componenti. La @fig:lgp-orthogonal le mostra con le immagini della terna standard: una rotazione lascia destrorsa la terna, e l'altra componente la rende sinistrorsa.

::: figure fig:lgp-orthogonal {fig=g4-lgp-orthogonal width=1.0}
Le due componenti dei gruppi ortogonali. (a) $O(2)$ che agisce sulla terna $\mathbf{e}_1, \mathbf{e}_2$: le immagini per quattro rotazioni conservano il verso di rotazione dal primo vettore al secondo, e le immagini per quattro riflessioni lo invertono. (b) $O(3)$ che agisce su $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$: una rotazione dà una terna destrorsa, e la rotazione seguita da $\operatorname{diag}(1, 1, -1)$ dà una terna sinistrorsa.
:::

La componente di un gruppo di Lie $G$ che contiene $e$ è la sua componente dell'identità $G_e$. Per $O(3)$ è $SO(3)$. Un ragionamento con i cammini mostra che $G_e$ è un sottogruppo, aperto in $G$. Il lemma seguente mostra come un piccolo pezzo di un gruppo connesso controlli l'intero gruppo.

::: lemma lem:lgp-generated (Un intorno genera)
Sia $G$ un gruppo di Lie connesso, e sia $U$ un insieme aperto che contiene $e$. Allora ogni elemento di $G$ è un prodotto $u_1 u_2 \cdots u_k$ di elementi di $U$ e dei loro inversi.
:::

::: proof
Sia $H$ l'insieme di questi prodotti, un sottogruppo di $G$. Per $h \in H$ l'insieme aperto $hU$ sta in $H$, quindi $H$ è aperto. Ogni classe laterale $gH$ è anch'essa aperta, come immagine di $H$ con il diffeomorfismo $L_g$. Il complementare di $H$ è unione di classi laterali, quindi è aperto, e $H$ è chiuso. Poiché $G$ è connesso e $H \ne \emptyset$, si ha $H = G$.
:::

::: lean lem:lgp-generated
:::

## Il gruppo di Lorentz e l'iperboloide

G2 ha costruito il piano iperbolico come la falda superiore $\mathbf{H}^2 = \{ x^2 + y^2 - z^2 = -1, z > 0 \}$ (@def:hyb-hyperboloid) e ne ha trovato i moti nel gruppo $O^+(2, 1)$ delle matrici di $O(2, 1)$ che conservano la falda superiore (@def:hyb-lorentz-group). Per il @lem:hyb-keep-sheet queste sono le matrici con $a_{33} > 0$, e per la @prop:sie-lorentz formano un sottogruppo aperto e chiuso di $O(2, 1)$. Quindi $O^+(2, 1)$ è un gruppo di Lie di matrici di dimensione $3$. Contiene le rotazioni $R_\theta$ attorno all'asse $z$ e i boost $B_t$ di G2, e la @sec:lgp-actions mostra che agisce su $\mathbf{H}^2$ come $SO(3)$ agisce su $S^2$.

::: check chk:lgp-matrix-groups
1. Trova le dimensioni di $SO(4)$, $SL(3, \mathbb{R})$ e $U(3)$.
2. Scrivi il quaternione $\frac{1}{2}(1 + i + j + k)$ come matrice di $SU(2)$ con l'@eq:lgp-quaternion-matrix, e verifica che il suo determinante sia $1$.
3. Dimostra che $\mathrm{GL}_n(\mathbb{R})$ ha due componenti, gli insiemi $\det > 0$ e $\det < 0$, sapendo che il primo è connesso. Qual è la componente dell'identità?
:::
