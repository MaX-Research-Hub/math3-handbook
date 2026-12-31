---
title: Orbite
source: content/G12-lie-groups/03-closed-subgroups/05-gsub-orbits.md
source_hash: "5f4b3203"
translator: agent
reviewed_by: ""
---

G4 abbozza una dimostrazione del fatto che una varietà con un'azione transitiva è un quoziente del gruppo (@thm:lgp-homogeneous). Con il @thm:gsub-quotient possiamo trattare ogni [[orbit|orbita]] di ogni azione liscia e completare quella dimostrazione.

::: proposition prop:gsub-orbit (Le orbite sono quozienti) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
Sia $G$ un gruppo di Lie che agisce in modo liscio su una varietà $M$. Sia $x \in M$ con orbita $Gx$ e stabilizzatore $G_x$, e sia
$$ j \colon G/G_x \to M , \qquad j(gG_x) = gx . $$ {#eq:gsub-orbit-map}

1. $j$ è un'immersione iniettiva con immagine $Gx$. Soddisfa $j(g \cdot p) = g \cdot j(p)$. La dimensione di $G/G_x$ è la dimensione dello spazio vettoriale $\{ V_X(x) : X \in \mathfrak{g} \}$.
2. Supponi che la topologia di $G$ abbia una base numerabile. Se $Gx$ è localmente chiusa, cioè se è un sottoinsieme chiuso di un qualche insieme aperto di $M$, allora $j$ è un embedding. Quindi $Gx$ è una sottovarietà regolare.
3. Supponi che la topologia di $G$ abbia una base numerabile. Se $G$ agisce in modo transitivo, allora $j$ è un diffeomorfismo $G/G_x \to M$.
:::

::: proof
1\. $G_x$ è chiuso, quindi $G/G_x$ è una varietà. L'applicazione $j$ è ben definita e iniettiva, e $j \circ \pi$ è l'applicazione liscia $\theta(g) = gx$. Quindi $j$ è liscia. Sia $dj_p(v) = 0$ nel punto $p = eG_x$, con $v = d\pi_e(X)$. Allora $0 = d\theta_e(X) = V_X(x)$, quindi $X$ sta nell'algebra di Lie di $G_x$ per il @cor:gsub-centralizer. Per il @thm:gsub-quotient, $v = 0$. Quindi $dj$ è iniettiva in $eG_x$, e la sua immagine è l'insieme di tutti i $V_X(x)$. L'equazione $j(g \cdot p) = g \cdot j(p)$ è chiara dalla definizione di $j$. Poiché $g$ agisce per diffeomorfismi su tutti e due i lati, $dj$ è iniettiva dappertutto.

2\. Mostriamo che $\theta \colon G \to Gx$ è un'applicazione aperta, rispetto alla topologia di sottospazio di $Gx$. Allora $j$ è aperta sulla sua immagine, quindi è un embedding. Un sottoinsieme localmente chiuso di una varietà è uno spazio di Baire localmente compatto di Hausdorff, quindi $Gx$ è uno [[baire-space|spazio di Baire]] (per il @thm:cplt-baire-lch). Sia $U$ un intorno di $e$. Scegli un intorno compatto $A$ di $e$ con $A^{-1}A \subseteq U$. Poiché $G$ ha una base numerabile, un numero numerabile di insiemi $g_iA$ ricopre $G$. Quindi $Gx$ è l'unione degli insiemi compatti $g_iAx$, che sono chiusi in $Gx$. Per la proprietà di Baire uno di essi ha un punto interno in $Gx$, e quindi anche $Ax$ ne ha uno, diciamo $ax$ con $a \in A$. Allora $x$ è un punto interno di $a^{-1}Ax \subseteq Ux$. Abbiamo mostrato che $Ux$ è un intorno di $x$ in $Gx$, per ogni $U$. Se $U' \subseteq G$ è aperto e $g \in U'$, allora $g^{-1}U'x$ è un intorno di $x$, quindi $U'x$ è un intorno di $gx$. Quindi $U'x$ è aperto in $Gx$.

3\. Ora $Gx = M$ è chiuso in $M$. Per la parte 2, $M$ è una sottovarietà regolare di $M$ della dimensione di $G/G_x$. In una carta a fette si vede che questa dimensione è $\dim M$. Quindi $j$ è un'immersione biiettiva tra varietà della stessa dimensione, e un diffeomorfismo.
:::

Un'orbita che non è localmente chiusa è comunque una sottovarietà immersa. Il gruppo $\mathbb{R}$ agisce su $T^2$ con $t \cdot (u, v) = (u + t, v + \sqrt 2 \, t)$, e tutte le sue orbite sono dense. Se $G$ è compatto, ogni orbita è compatta, quindi ogni orbita è una sottovarietà regolare. Se la topologia di $G$ non ha una base numerabile, la parte 3 può non valere. Il gruppo discreto $\mathbb{R}$ agisce in modo transitivo su $\mathbb{R}$ per traslazioni.

::: example ex:gsub-sl2-orbits (Le orbite aggiunte di $SL(2, \mathbb{R})$)
Scrivi un elemento di $\mathfrak{sl}(2, \mathbb{R})$ come $X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$. Allora $-\det X = x^2 + y^2 - z^2$, e $gXg^{-1}$ ha lo stesso determinante. Quindi ogni orbita sta in un insieme di livello $x^2 + y^2 - z^2 = c$. Per $X \ne 0$, le matrici di $\mathfrak{sl}(2, \mathbb{R})$ che commutano con $X$ sono i multipli di $X$, quindi ogni orbita tranne $\{0\}$ ha dimensione $3 - 1 = 2$. Un insieme di livello privo di $0$ è una superficie per il @thm:sie-regular-level-set. L'applicazione orbita di $X$ è un'immersione iniettiva di una varietà di dimensione $2$ in questa superficie, quindi l'orbita ne è un sottoinsieme aperto. Il gruppo è connesso, quindi ogni orbita è connessa. Orbite diverse sono disgiunte, quindi le orbite sono esattamente le componenti degli insiemi di livello privi di $0$, e $\{0\}$. Per $c > 0$ l'orbita è un iperboloide di una falda. Per $c < 0$ ognuna delle due falde è un'orbita. Per $c = 0$ il cono si spezza in $\{0\}$ e due semiconi (@fig:gsub-orbits). Un semicono è localmente chiuso ma non chiuso.
:::

::: figure fig:gsub-orbits {fig=g12-gsub-orbits width=1.0}
Le orbite aggiunte di $SL(2, \mathbb{R})$ nelle coordinate $(x, y, z)$ dell'@ex:gsub-sl2-orbits. (a) Il cono $c = 0$ è formato dal punto $0$ e da due semiconi. (b) Un iperboloide di una falda, con $c > 0$, è un'orbita. (c) Con $c < 0$ le due falde sono due orbite.
:::

## Riferimenti, sottospazi e bandiere

Sia $F$ uguale a $\mathbb{R}$ o $\mathbb{C}$, e sia $K(n)$ uguale a $O(n)$ o $U(n)$.

**Riferimenti.** La **varietà di Stiefel** $V_k(F^n)$ è l'insieme delle $k$-ple di vettori ortonormali in $F^n$, per $0 \le k \le n$. La vediamo come insieme delle matrici $A$ di tipo $n \times k$ con $A^*A = I$. Il gruppo $K(n)$ agisce su di essa con $gA$, in modo transitivo, perché possiamo completare una $k$-pla a una base ortonormale. Lo stabilizzatore di $(e_1, \dots, e_k)$ è formato dalle matrici $\operatorname{diag}(I, B)$ con $B \in K(n - k)$. Per la @prop:gsub-orbit la varietà di Stiefel è una sottovarietà regolare dello spazio delle matrici, e
$$ V_k(\mathbb{R}^n) \cong O(n)/O(n - k) , \qquad V_k(\mathbb{C}^n) \cong U(n)/U(n - k) . $$ {#eq:gsub-stiefel}
Le dimensioni sono $k(2n - k - 1)/2$ e $k(2n - k)$. Per $k = 1$ si ha una sfera. Per $k < n$ i gruppi $SO(n)$ e $SU(n)$ sono anch'essi transitivi, poiché possiamo cambiare il segno o la fase dell'ultimo vettore della base. Quindi $S^{n-1} \cong SO(n)/SO(n - 1)$ per $n \ge 2$ e $S^{2n-1} \cong SU(n)/SU(n - 1)$ per $n \ge 2$. Allo stesso modo $S^{4n-1} \cong Sp(n)/Sp(n - 1)$ per $n \ge 1$.

**Sottospazi.** La [[grassmannian|grassmanniana]] $\mathrm{Gr}(k, n)$ è l'insieme dei piani di dimensione $k$ in $F^n$. Lo stabilizzatore del piano generato da $e_1, \dots, e_k$ in $K(n)$ è $K(k) \times K(n - k)$. Su $\mathbb{R}$ la dimensione è $k(n - k)$, come mostra G4, mentre su $\mathbb{C}$ è $2k(n - k)$. Quindi il reale $\mathrm{Gr}(2, 4)$ ha dimensione $4$.

**Bandiere.** Una [[flag|bandiera completa]] in $F^n$ è una catena di sottospazi $E_1 \subset E_2 \subset \dots \subset E_{n-1}$ con $\dim E_i = i$. La **varietà di bandiere** è l'insieme di tutte le bandiere complete. Ogni bandiera possiede una base ortonormale $v_1, \dots, v_n$ con $E_i$ generato da $v_1, \dots, v_i$, e i $v_i$ sono unici a meno di un fattore di valore assoluto $1$. Quindi $K(n)$ agisce transitivamente e la varietà di bandiere ha la struttura liscia del quoziente di $K(n)$ per uno stabilizzatore. La grassmanniana complessa riceve la sua struttura nello stesso modo. In $U(n)$ lo stabilizzatore della bandiera standard è il gruppo $T^n$ delle matrici diagonali. In $O(n)$ è il gruppo finito $\{\pm 1\}^n$. Le dimensioni sono $n^2 - n = n(n - 1)$ e $n(n - 1)/2$.

::: example ex:gsub-flags (Dimensione 6, due volte)
Le bandiere in $\mathbb{C}^3$ formano una varietà di dimensione $9 - 3 = 6$. Le bandiere in $\mathbb{R}^4$ formano una varietà di dimensione $6 - 0 = 6$. In $\mathbb{R}^3$ la dimensione è $3$. Nel piano proiettivo una bandiera di questo tipo è un punto $p$ su una retta $\ell$ (@fig:gsub-flag). Due numeri fissano $p$, e un altro fissa la direzione di $\ell$.
:::

::: figure fig:gsub-flag {fig=g12-gsub-flag width=0.95}
Una bandiera completa in $\mathbb{R}^3$. (a) Una retta $E_1$ in un piano $E_2$. (b) La sezione con il piano $z = 1$ dà un punto $p$ su una retta $\ell$ del piano proiettivo.
:::

::: proposition prop:gsub-flag (Due gruppi, una varietà di bandiere) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
Sia $B$ il gruppo delle matrici triangolari superiori invertibili in $GL(n, \mathbb{C})$. L'applicazione $U(n)/T^n \to GL(n, \mathbb{C})/B$, $gT^n \mapsto gB$, è un diffeomorfismo.
:::

::: proof
Lo stabilizzatore in $GL(n, \mathbb{C})$ della bandiera standard è $B$. È chiuso, quindi $GL(n, \mathbb{C})/B$ è una varietà, e $U(n)$ agisce in modo liscio su di essa. Questa azione è transitiva, perché $U(n)$ è transitiva sulle bandiere. Lo stabilizzatore del punto $eB$ è $U(n) \cap B$. Una matrice unitaria triangolare superiore ha inversa triangolare superiore, che è la sua trasposta coniugata e quindi triangolare inferiore. Quindi è diagonale, e $U(n) \cap B = T^n$. La parte 3 della @prop:gsub-orbit dà l'enunciato.
:::

I Capitoli 9 e 11 tornano su questi due aspetti della varietà di bandiere. Per una catena di sottospazi di dimensioni $n_1$, $n_1 + n_2, \dots$ con $n_1 + \dots + n_r = n$, lo stesso ragionamento dà $U(n)/(U(n_1) \times \dots \times U(n_r))$. Questa è la grassmanniana per $r = 2$.

::: check chk:gsub-orbits
1. Trova gli stabilizzatori di $e_1$ e della retta $\mathbb{R}e_1$ in $GL(2, \mathbb{R})$, e le dimensioni delle due orbite.
2. Che cos'è $V_n(\mathbb{R}^n)$? Quante componenti ha?
3. Calcola la dimensione di $U(4)/(U(2) \times U(1) \times U(1))$.
:::
