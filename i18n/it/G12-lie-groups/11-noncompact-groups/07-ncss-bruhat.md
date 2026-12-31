---
title: Sottogruppi parabolici e decomposizione di Bruhat
source: content/G12-lie-groups/11-noncompact-groups/07-ncss-bruhat.md
source_hash: "6be94a64"
translator: agent
reviewed_by: ""
---

Semplifichiamo una matrice con operazioni che sommano una riga a una riga successiva e una colonna a una colonna successiva. Resta una permutazione. Questa sezione spiega che cosa significa.

Sia $M = Z_K(\mathfrak{a})$ e $B = MAN$. Per $SL(n, \mathbb{R})$ il gruppo $M$ è formato dalle matrici diagonali con elementi $\pm1$, e $B$ è il gruppo di tutte le matrici triangolari superiori di determinante $1$.

::: definition def:ncss-parabolic (Sottogruppi parabolici standard) {lean="none: the definition uses a base of the restricted root system, which this library has not defined yet"}
Sia $I$ un sottoinsieme della base $\{\alpha_1, \dots, \alpha_r\}$ e sia $\Phi_I$ l'insieme delle radici ristrette nello spazio generato da $I$. Sia
$$ \mathfrak{q}_I = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi^+ \cup \Phi_I} \mathfrak{g}_\alpha , \qquad P_I = \{ g \in G : \operatorname{Ad}(g)\mathfrak{q}_I = \mathfrak{q}_I \} . $$ {#eq:ncss-parabolic}
I gruppi $P_I$ sono i **sottogruppi parabolici reali standard** di $G$, o in breve i sottogruppi parabolici standard.
:::

::: proposition prop:ncss-parabolic (Il più piccolo e il più grande) {lean="none: the statement uses standard parabolic subgroups, which this library has not defined yet"}
$P_I$ è un sottogruppo chiuso con algebra di Lie $\mathfrak{q}_I$. Per l'insieme vuoto è $B = MAN$, e per la base intera è $G$.
:::

::: proof
L'algebra di Lie di $P_I$ è $\{X : [X, \mathfrak{q}_I] \subseteq \mathfrak{q}_I\}$. Contiene la sottoalgebra $\mathfrak{q}_I$. È invariante per $\operatorname{ad}\mathfrak{a}$, quindi se fosse più grande conterrebbe qualche $E \ne 0$ in uno spazio $\mathfrak{g}_\beta$ che non sta in $\mathfrak{q}_I$. Per $H \in \mathfrak{a}$ con $\beta(H) = 1$ ottieni $[E, H] = -E \notin \mathfrak{q}_I$, e questa è una contraddizione. Se $I$ è la base intera, allora $\mathfrak{q}_I = \mathfrak{g}$.

Sia $I$ vuoto. I gruppi $M$, $A$ e $N$ stanno in $P_I$, per il @lem:ncss-root-spaces. Sia $g = kan \in P_I$. Allora $k \in P_I$. Poiché $\operatorname{Ad}(k)$ commuta con $\theta$, lascia invarianti $\mathfrak{q}_I \cap \theta\mathfrak{q}_I = \mathfrak{g}_0$ e $\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$. Quindi $k \in N_K(\mathfrak{a})$ e permuta le radici in $\Phi^+$. Quindi lascia invariante la camera $\mathfrak{a}^+$. Per il @thm:ncss-restricted-system agisce su $\mathfrak{a}$ con un elemento di $W$, e l'unico elemento che lascia invariante $\mathfrak{a}^+$ è $1$. Quindi $k \in M$.
:::

Per $SL(n, \mathbb{R})$ l'insieme $I$ stabilisce quali tra i vicini $t_i, t_{i + 1}$ stanno nello stesso blocco. Allora $P_I$ è il gruppo delle matrici a blocchi triangolari superiori rispetto a questi blocchi. Ce ne sono $2^{n - 1}$.

## Classi laterali doppie {#sec:ncss-double-cosets}

Sia $\mathbb{F}$ uguale a $\mathbb{R}$ o $\mathbb{C}$, sia $G = SL(n, \mathbb{F})$ e sia $B$ il gruppo di tutte le matrici triangolari superiori in $G$. Per una permutazione $w$ di $1, \dots, n$ scegli una matrice $\dot w \in G$ con $\dot we_j = \pm e_{w(j)}$. L'insieme $BwB = B\dot wB$ non dipende dai segni. Un'*inversione* di $w$ è una coppia $i < j$ con $w(i) > w(j)$, e $\ell(w)$ è il numero delle inversioni. Per una matrice $g$ sia $r_{ij}(g)$ il rango dell'angolo in basso a *sinistra*, formato dalle righe $i, \dots, n$ e dalle colonne $1, \dots, j$. È $0$ per $i = n + 1$ e per $j = 0$.

::: theorem thm:ncss-bruhat (Decomposizione di Bruhat di $SL(n)$) {lean="none: the proof is long and is left to a later pass"}
1. $SL(n, \mathbb{F})$ è unione disgiunta degli insiemi $BwB$ sulle $n!$ permutazioni $w$.
2. Sia $g \in BwB$. Allora $w(j) = i$ esattamente quando
$$ r_{ij}(g) - r_{i + 1, j}(g) - r_{i, j - 1}(g) + r_{i + 1, j - 1}(g) = 1 . $$ {#eq:ncss-corners}
3. Ogni $g \in BwB$ è $u\dot wb$ per un unico $b \in B$ e per un unico $u$ nel gruppo $N_w$ delle matrici unipotenti triangolari superiori in cui l'elemento $u_{ik}$ con $i < k$ è $0$ a meno che $w^{-1}(i) > w^{-1}(k)$. Gli elementi che possono essere non nulli sono $\ell(w)$.
:::

Questa è la **decomposizione di Bruhat di un gruppo reale**, qui di $SL(n, \mathbb{F})$ come gruppo di Lie reale.

::: proof
*Esistenza.* Ottieni il prodotto $gb$ con $b \in B$ da $g$ moltiplicando le colonne per numeri e sommando multipli di una colonna a colonne successive. Sia $w(1)$ la riga dell'elemento non nullo più in basso della prima colonna. Riducilo all'elemento $\pm1$ di $\dot w$ e sottrai multipli della prima colonna dalle colonne successive finché il resto della riga $w(1)$ è $0$. Procedi con la seconda colonna. Il suo elemento non nullo più in basso sta in un'altra riga $w(2)$. La seconda colonna ha uno $0$ nella riga $w(1)$, quindi gli zeri lì restano. Dopo $n$ passi la riga $w(j)$ ha l'elemento di $\dot w$ nella colonna $j$ e zeri alla sua destra. Nella colonna $j$ tutti gli elementi sotto la riga $w(j)$ sono $0$. Quindi il risultato è $u\dot w$, dove $u$ ha tutti uno sulla diagonale. L'elemento $u_{ik}$ con $k = w(j)$ è, a meno del segno, l'elemento nella riga $i$ e nella colonna $j$. È $0$ a meno che $i \le k$ e $j \le w^{-1}(i)$. Quindi $u \in N_w$. Il prodotto dei fattori usati vale $1$, poiché $\det u\dot w = 1$. Quindi $g \in N_w\dot wB$.

*Gli insiemi sono disgiunti.* La moltiplicazione a sinistra per un elemento di $B$ aggiunge a una riga multipli di righe inferiori e la moltiplica per un numero. La moltiplicazione a destra fa lo stesso con le colonne e con le colonne precedenti. Quindi tutte e due lasciano invarianti i numeri $r_{ij}$. Per $\dot w$ il numero $r_{ij}$ conta i $l \le j$ con $w(l) \ge i$. Quindi il primo membro dell'@eq:ncss-corners vale $1$ se $w(j) = i$, e $0$ altrimenti. Quindi $g$ determina $w$.

*Unicità.* Si ha $\dot wE_{jl}\dot w^{-1} = \pm E_{w(j)w(l)}$. Quindi $N_w = N \cap \dot wN^-\dot w^{-1}$, dove $N^-$ è il gruppo delle matrici unipotenti triangolari inferiori. In particolare $N_w$ è un gruppo. Sia $u\dot wb = u'\dot wb'$. Allora $\dot w^{-1}(u'^{-1}u)\dot w = b'b^{-1}$ sta in $N^- \cap B = \{1\}$. Gli elementi $u_{ik}$ che possono essere non nulli corrispondono alle coppie $i < k$ con $w^{-1}(i) > w^{-1}(k)$, e sono tante quante le inversioni di $w$.
:::

L'insieme $G/B$ è la *varietà delle bandiere*. La classe laterale $gB$ corrisponde alla bandiera $V_1 \subset V_2 \subset \dots \subset \mathbb{F}^n$ in cui $V_j$ è lo spazio generato dalle prime $j$ colonne di $g$. Per le parti 1 e 3 è unione disgiunta di $n!$ *celle* $BwB/B$. La cella di $w$ è l'immagine di un'applicazione polinomiale iniettiva $\mathbb{F}^{\ell(w)} \to G/B$, quindi ha dimensione $\ell(w)$ su $\mathbb{F}$.

::: example ex:ncss-flags (Bandiere in $\mathbb{R}^3$)
Una bandiera è un punto $p$ del piano proiettivo con una retta $L$ passante per esso. Sia $(p_0, L_0)$ la bandiera di $e_1, e_2, e_3$. Le sei celle hanno dimensioni $0, 1, 1, 2, 2, 3$ (@fig:ncss-bruhat). Scrivi $w$ come $w(1)w(2)w(3)$.

| $w$ | dimensione | posizione della bandiera $(p, L)$ |
| --- | --- | --- |
| $123$ | $0$ | $p = p_0$ e $L = L_0$ |
| $213$ | $1$ | $p \ne p_0$ e $L = L_0$ |
| $132$ | $1$ | $p = p_0$ e $L \ne L_0$ |
| $231$ | $2$ | $p \in L_0$, $p \ne p_0$ e $L \ne L_0$ |
| $312$ | $2$ | $p \notin L_0$ e $p_0 \in L$ |
| $321$ | $3$ | $p \notin L_0$ e $p_0 \notin L$ |
:::

::: figure fig:ncss-bruhat {fig=g12-ncss-bruhat width=1.0}
Le sei celle delle bandiere in $\mathbb{R}^3$. Il punto e la retta neri sono $p_0$ e $L_0$. Il punto e la retta colorati sono una bandiera della cella.
:::

La cella più grande corrisponde alla $w$ che inverte l'ordine. È aperta e densa, ed è formata dalle $g$ i cui angoli in basso a sinistra hanno tutti il rango massimo (@exr:ncss-big-cell).

Per un $G$ generale vale lo stesso teorema con il gruppo di Weyl delle radici ristrette: $G$ è unione disgiunta degli insiemi $B\dot wB$ con $w \in W$, dove $\dot w \in N_K(\mathfrak{a})$ agisce come $w$. La cella di $w$ ha dimensione $\sum m_\alpha$ sugli $\alpha \in \Phi^+$ con $w^{-1}\alpha \notin \Phi^+$. Enunciamo il risultato senza dimostrazione [@bruhat1956; @knapp2023].

::: check chk:ncss-bruhat
1. Per $n = 2$ descrivi i due insiemi $BwB$ con un elemento della matrice.
2. Quale tra i $P_I$ di $SL(3, \mathbb{R})$ fissa il punto $p_0$, e quale fissa la retta $L_0$?
3. Calcola i ranghi degli angoli di $\begin{pmatrix} 1 & 2 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 1 \end{pmatrix}$ e la sua $w$.
:::
