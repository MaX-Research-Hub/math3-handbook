---
title: Componenti e centri
source: content/G12-lie-groups/01-lie-groups-and-algebras/03-gliea-components.md
source_hash: "bd4c7331"
translator: agent
reviewed_by: ""
---

L'algebra di Lie vede solo ciò che è vicino a $e$. G4 ha notato che $O(n)$ ha due parti e che un gruppo connesso è generato da ogni intorno di $e$ (@lem:lgp-generated). Qui sono nuovi la componente di $e$ come sottogruppo normale, le componenti dei gruppi classici e il motivo per cui i sottogruppi normali piccoli sono centrali. G4 scrive $G_e$ per la componente di $e$.

La circonferenza $U(1)$ è una curva. $O(2)$ è due curve: le rotazioni e le riflessioni $\begin{pmatrix} \cos\varphi & \sin\varphi \\ \sin\varphi & -\cos\varphi \end{pmatrix}$. La seconda curva è la prima moltiplicata per una riflessione fissata. La @fig:gliea-components mostra questo gruppo e $O(1, 1)$, che ha quattro parti.

::: figure fig:gliea-components {fig=g12-gliea-components width=1.0}
La prima colonna $(a, c)$ delle matrici di due gruppi. (a) $O(2)$: due circonferenze, disegnate con raggi diversi perché tutte e due hanno come prime colonne i punti della circonferenza unitaria. (b) $O(1, 1)$: $a^2 - c^2 = 1$ ha due rami. Ogni ramo porta due componenti, una con $\det = 1$ (tratto pieno) e una con $\det = -1$ (tratteggiata), disegnate leggermente separate. I punti contrassegnano un elemento in ogni componente.
:::

::: definition def:gliea-identity-component (Componente identità)
La **componente dell'identità** $G_0$ di un gruppo di Lie $G$ è la componente connessa di $G$ che contiene $e$.
:::

::: lean def:gliea-identity-component
:::

::: proposition prop:gliea-components (Componenti e sottogruppi normali)
Sia $G$ un gruppo di Lie.

1. $G_0$ è aperto e chiuso in $G$, ed è un sottogruppo normale. Le componenti di $G$ sono le classes laterali $gG_0$.
2. Ogni sottogruppo aperto di $G$ è chiuso e contiene $G_0$. Quindi un gruppo di Lie connesso non ha sottogruppi aperti tranne se stesso.
3. Sia $G$ connesso e sia $N$ un sottogruppo normale di $G$ che è discreto, cioè tale che ogni punto di $N$ ha un intorno senza altri punti di $N$. Allora $N$ sta nel [[center-of-group|centro]] $Z(G)$.
:::

::: proof
1. Ogni punto di una varietà ha un intorno connesso, quindi tutte le componenti sono aperte. $G_0$ è chiuso, perché il suo complementare è unione di componenti. L'immagine di $G_0 \times G_0$ con $(g, h) \mapsto gh^{-1}$ è connessa e contiene $e$, quindi sta in $G_0$. Quindi $G_0$ è un sottogruppo. Allo stesso modo $gG_0g^{-1} \subseteq G_0$ per ogni $g \in G$, quindi è normale. L'applicazione $L_g$ è un omeomorfismo di $G$. Quindi porta la componente di $e$ nella componente di $g$, che è $gG_0$.
2. Sia $U$ un sottogruppo aperto. Il complementare di $U$ è unione di classi laterali $gU$, che sono aperte. Quindi $U$ è chiuso. Allora $U \cap G_0$ è aperto e chiuso nello spazio connesso $G_0$ e contiene $e$. Quindi coincide con tutto $G_0$.
3. Sia $n \in N$. L'applicazione $G \to N$, $g \mapsto gng^{-1}$, è continua. La sua immagine è connessa e in un insieme discreto è un punto. Per $g = e$ questo punto è $n$. Quindi $gng^{-1} = n$ per ogni $g \in G$.
:::

::: lean prop:gliea-components
:::

La parte 2 ribadisce che un intorno $U$ di $e$ genera un gruppo connesso: il gruppo generato da $U$ è aperto. Nella @fig:gliea-coset vedi questo accadere sulla circonferenza, e vedi come si arresta davanti a un buco.

::: figure fig:gliea-coset {fig=g12-gliea-coset width=1.0}
I prodotti di $k$ elementi di un intorno $U$ di $e$. (a) Nel gruppo circonferenza $U$ è l'arco degli angoli da $-0.5$ a $0.5$ radiante, e $U^k$ è l'arco da $-0.5k$ a $0.5k$. Gli archi per $k = 1, \dots, 7$ sono disegnati come anelli dall'interno verso l'esterno. Il settimo copre la circonferenza, poiché $3.5 > \pi$. (b) In $O(2)$ gli stessi prodotti riempiono la circonferenza delle rotazioni e non raggiungono mai una riflessione.
:::

## Quali gruppi classici sono connessi

::: proposition prop:gliea-connected (Gruppi classici connessi) {lean="none: the proof needs the connectedness of matrix groups, which Mathlib does not have"}
Per $n \ge 1$ i gruppi $U(n)$, $SU(n)$, $SO(n)$, $Sp(n)$, $SL(n, \mathbb{R})$ e $SL(n, \mathbb{C})$ sono connessi.
:::

::: proof
Colleghiamo ogni elemento a $I$ con un cammino nel gruppo.

*$U(n)$ e $SU(n)$.* Per il @thm:spec-complex, $A = VDV^*$ con $V$ unitaria e $D$ diagonale con entrate $e^{i\theta_1}, \dots, e^{i\theta_n}$. Metti $s\theta_k$ al posto di $\theta_k$ e fai variare $s$ da $1$ a $0$. Se $\det A = 1$, la somma dei $\theta_k$ è un multiplo di $2\pi$. Modifichiamo $\theta_1$ di questo multiplo. Allora la somma è $0$ e l'intero cammino ha determinante $1$.

*$SO(n)$ e $Sp(n)$.* Usiamo induzione su $n$. $SO(1)$ è $\{1\}$ e $Sp(1)$ è la sfera $S^3$. Sia $n \ge 2$ e sia $u$ la prima colonna di $A$, un vettore unitario. Scrivi $u = e_1a + fb$ con un vettore unitario $f$ ortogonale a $e_1$ e un reale $b \ge 0$. Per $Sp(n)$ moltiplichiamo prima $A$ per la matrice diagonale $(h, 1, \dots, 1)$, dove $h$ percorre $S^3$ da $1$ a un punto con $ha = |a|$. Così possiamo supporre $a$ reale e $u = e_1\cos\varphi + f\sin\varphi$. Le rotazioni di angoli da $0$ a $-\varphi$ nel piano di $e_1$ e $f$, che fissano i vettori ortogonali a esso, ora mandano $u$ in $e_1$. Stanno nel gruppo. Quindi un cammino porta da $A$ a una matrice $A'$ con prima colonna $e_1$. $A'$ conserva lo spazio dei vettori ortogonali a $e_1$, quindi consta dell'entrata $1$ e di un blocco in $SO(n-1)$ o $Sp(n-1)$.

*$SL(n)$.* Sia $E_{ij}$ la matrice con elemento $1$ in posizione $(i, j)$ e $0$ dappertutto altrimenti. Mostriamo che $A$ è prodotto di matrici $I + tE_{ij}$ con $i \ne j$, per $n \ge 2$. Allora il cammino che porta ogni $t$ a $0$ collega $A$ a $I$. La moltiplicazione per $I + tE_{ij}$ aggiunge un multiplo di una riga, o di una colonna, a un'altra. La prima colonna di $A$ non è $0$. Quindi un passaggio di questo tipo rende $a_{21} \ne 0$, se è $0$. Il passaggio successivo aggiunge un multiplo della riga 2 alla riga 1 e rende $a_{11} = 1$. I passaggi successivi eliminano il resto della prima colonna e della prima riga. Si lascia un blocco di dimensione $n - 1$ con determinante $1$. Si continua finché il blocco ha dimensione 1.
:::

I gruppi $SO(p, q)$ con $pq > 0$ non sono connessi. Nessun elemento del gruppo manda un vettore con $v^*I_{p,q}v > 0$ in $\{0\} \times \mathbb{R}^q$, quindi il blocco delle prime $p$ righe e colonne ha un determinante che non è mai $0$. Questo determinante è $1$ in $I$ e $-1$ nella matrice diagonale con $-1$ nelle prime e ultime posizioni. In $SO(1, 1)$ il blocco è un'entrata $a$, e il suo segno separa due componenti. $GL(n, \mathbb{R})$ ha due componenti e $GL(n, \mathbb{C})$ è connesso (@exr:gliea-gl-components).

::: example ex:gliea-center-sun (Il centro di $SU(n)$)
Sia $n \ge 2$ e sia $A$ nel centro di $SU(n)$. Una qualche matrice diagonale $D \in SU(n)$ ha $n$ entrate diverse. Da $AD = DA$ segue che $A$ è diagonale. Per $j \ne k$ il gruppo contiene la matrice $B$ con $Be_j = e_k$, $Be_k = -e_j$ che fissa gli altri vettori della base. Da $AB = BA$ segue che le entrate $j$ e $k$ di $A$ sono uguali. Quindi $A = zI$ con $z^n = \det A = 1$. Il centro è il gruppo ciclico delle $n$ matrici $e^{2\pi i k/n} I$.

è discreto e normale, come nella parte 3 della @prop:gliea-components. Per $n = 2$ è $\{I, -I\}$, il nucleo di $SU(2) \to SO(3)$.
:::

::: pitfall pit:gliea-connected-hypothesis
La parte 3 richiede un gruppo connesso. Nel gruppo finito $S_3$, che è un gruppo di Lie di dimensione $0$, le rotazioni formano un sottogruppo normale che non è centrale. Lo stesso accade in $O(2)$ (@exr:gliea-o2-normal).
:::

::: check chk:gliea-components
1. Quante componenti ha $O(3)$, e quale è un sottogruppo?
2. Il gruppo $\mathbb{R}^\times$ ha il sottogruppo aperto $\mathbb{R}_{>0}$. Perché questo non contraddice la parte 2 della @prop:gliea-components?
3. Trova tutti i sottogruppi normali con due elementi di un gruppo di Lie connesso con centro $\{e\}$.
:::
