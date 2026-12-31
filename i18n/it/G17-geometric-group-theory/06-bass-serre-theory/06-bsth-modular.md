---
title: "Il gruppo SL(2, Z)"
source: content/G17-geometric-group-theory/06-bass-serre-theory/06-bsth-modular.md
source_hash: "c7180e1b"
translator: agent
reviewed_by: ""
---

Le matrici in $SL(2, \mathbb{Z})$ mandano basi di $\mathbb{Z}^2$ in basi. Con le basi costruiamo un albero, che mostra che il gruppo è un amalgama di due gruppi finiti.

## L'albero delle basi

Prendiamo i vettori di $\mathbb{Z}^2$ a meno di segno e scriviamo $\pm v$. Una *coppia di basi* è un insieme $\{ \pm v, \pm w \}$ tale che $v, w$ sia una base di $\mathbb{Z}^2$. Una *terna di basi* è un insieme $\{ \pm u, \pm v, \pm w \}$ in cui ogni coppia di vettori forma una base. Sia $T$ il grafo i cui vertici sono le coppie e le terne di basi. Un lato va da ogni coppia a ogni terna che la contiene.

Siano $v, w$ una base. Un vettore $xv + yw$ forma una base con $v$ esattamente quando $y = \pm 1$, e con $w$ esattamente quando $x = \pm 1$. Quindi la coppia $\{ \pm v, \pm w \}$ appartiene a esattamente due terne, e il terzo vettore è $\pm(v + w)$ oppure $\pm(v - w)$. Una terna contiene tre coppie. Quindi $T$ ha le valenze $2$ e $3$ (@fig:bsth-modular).

::: figure fig:bsth-modular {fig=g17-bsth-modular width=0.95}
L'albero delle basi di $\mathbb{Z}^2$. Un punto è una terna di basi e un quadratino su un lato è una coppia di basi. Ogni regione appartiene a un vettore, e $p, q$ sta per $\pm(p, q)$. Le tre regioni attorno a un punto sono la terna, e le due regioni accanto a un quadratino sono la coppia.
:::

::: theorem thm:bsth-sl2 (SL(2, Z) come amalgama) {lean="none: Mathlib has the generators S and T and no amalgam; the statement is new"}
$T$ è un albero. Il gruppo $SL(2, \mathbb{Z})$ vi agisce senza inversioni e il grafo quoziente è un solo lato. Con
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} , $$
di ordini $4$ e $6$ e con $S^2 = U^3 = -I$, si ha $SL(2, \mathbb{Z}) = \langle S \rangle *_{\langle -I \rangle} \langle U \rangle \cong \mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$.
:::

::: proof
*Connesso.* Dimostriamo che ogni coppia $\{ \pm v, \pm w \}$ è collegata alla coppia dei versori $e_1, e_2$. Usiamo l'induzione su $|v|^2 + |w|^2$. Sia $|v| \geq |w|$ e scegli i segni in modo che $k = v \cdot w \geq 0$. Poiché $v, w$ è una base, $|v|^2|w|^2 = \det(v, w)^2 + (v \cdot w)^2 = 1 + k^2$. Se $k = 0$, tutti e due i vettori hanno lunghezza $1$ e la coppia è $\{ \pm e_1, \pm e_2 \}$. Se $k \geq 1$, allora $|w|^4 \leq 1 + k^2 < (k + 1)^2$, quindi $|w|^2 \leq k$. Quindi $|v - w|^2 = |v|^2 - 2k + |w|^2 < |v|^2$. Le coppie $\{ \pm v, \pm w \}$ e $\{ \pm(v - w), \pm w \}$ appartengono a una stessa terna, e la seconda coppia ha somma minore.

*Nessun ciclo.* Supponi che un cammino chiuso di lunghezza positiva abbia lati distinti. Passa per una coppia e possiamo farlo partire da lì. Sia $\{ \pm v, \pm w \}$ questa coppia e scegli i segni in modo che la prima terna contenga $v + w$. Ecco l'affermazione: tutte le coppie successive hanno la forma $\{ \pm x, \pm y \}$, dove $x$ e $y$ sono combinazioni di $v$ e $w$ con coefficienti $\geq 0$, e che la somma dei coefficienti cresce. Se il cammino lascia la coppia $\{ \pm x, \pm y \}$ verso la terna con $x + y$, allora la coppia successiva è $\{ \pm x, \pm(x + y) \}$ oppure $\{ \pm y, \pm(x + y) \}$, e la somma è cresciuta. L'altra terna della coppia $\{ \pm x, \pm(x + y) \}$ contiene $2x + y$, la somma dei due vettori. Quindi la situazione si ripete. Il cammino non torna mai alla prima coppia.

*L'azione.* Una matrice manda coppie in coppie e terne in terne, quindi non ci sono inversioni. Siano $v, w$ una base. Dopo un cambio di segno di $w$, la matrice con colonne $v, w$ ha determinante $1$, e manda la coppia di $e_1, e_2$ nella coppia di $v, w$. Lo stabilizzatore di questa prima coppia è formato da $\pm I$ e $\pm S$, le potenze di $S$. Poiché $Se_1 = e_2$ e $Se_2 = -e_1$, la matrice $S$ scambia le due terne di questa coppia. Quindi c'è una sola orbita di lati e il grafo quoziente è un lato.

*La terna.* Sia $\Delta = \{ \pm e_1, \pm e_2, \pm(e_1 - e_2) \}$. Si ha $Ue_1 = e_2$, $Ue_2 = e_2 - e_1$ e $U(e_2 - e_1) = -e_1$. Quindi $U$ permuta ciclicamente i tre elementi di $\Delta$, e $U^3 = -I$. Supponi che una matrice dello stabilizzatore di $\Delta$ fissi $\pm(e_1 - e_2)$ e scambi $\pm e_1$ e $\pm e_2$. Manda $e_1$ in $\varepsilon e_2$ e $e_2$ in $\delta e_1$, e il determinante $-\varepsilon\delta = 1$ dà $\delta = -\varepsilon$. Quindi $e_1 - e_2$ va in $\varepsilon(e_1 + e_2)$, una contraddizione. La moltiplicazione per potenze di $U$ esclude tutti gli scambi di due elementi. Una matrice che fissa ogni elemento è $\pm I$. Quindi lo stabilizzatore ha ordine $6$ ed è $\langle U \rangle$. Il lato tra la coppia e $\Delta$ ha stabilizzatore $\langle S \rangle \cap \langle U \rangle = \{ \pm I \}$. Ora applica il @thm:bsth-structure.
:::

Se dividi per $\pm I$, ottieni $PSL(2, \mathbb{Z}) \cong \mathbb{Z}/2 * \mathbb{Z}/3$. Questo dimostra l'enunciato dell'@ex:svk-modular.

::: example ex:bsth-matrix (Una matrice come parola)
Sia $R = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $L = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$. Allora $R = S^{-1}U = -SU$ e $L = SU^{-1} = -SU^2$. L'algoritmo di Euclide scrive una matrice con elementi $\geq 0$ come prodotto di $R$ e $L$: sottrai la riga più piccola dalla più grande. Per esempio,
$$ \begin{pmatrix} 7 & 5 \\ 4 & 3 \end{pmatrix} = RLR^2L = - \, SU \cdot SU^2 \cdot SU \cdot SU \cdot SU^2 . $$
Questa è la forma normale del @thm:bsth-amalgam-normal, con $C = \{ \pm I \}$ e i rappresentanti $1, S$ e $1, U, U^2$.
:::

## Sottogruppi liberi di indice finito

::: definition def:bsth-virtually-free (Gruppo virtualmente libero)
Un **gruppo virtualmente libero** è un gruppo che ha un sottogruppo libero di indice finito.
:::

::: corollary cor:bsth-sl2-free (Sottogruppi senza torsione) {lean="none: no Mathlib theorem on these subgroups"}
Ogni sottogruppo $H$ di $SL(2, \mathbb{Z})$ privo di torsione è libero. Se il suo indice $n$ è finito, allora $n$ è divisibile per $12$ e il rango di $H$ è $1 + \frac{n}{12}$. Il sottogruppo dei commutatori ha indice $12$. È libero con base
$$ [S, U] = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad [S, U^2] = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} . $$
:::

::: proof
Gli stabilizzatori in $T$ sono finiti, quindi $H$ agisce liberamente, e si applica il @thm:bsth-free. Sia $n$ finito. I gruppi $\langle S \rangle$, $\langle U \rangle$ e $\langle -I \rangle$ agiscono a destra sulle $n$ classi laterali $Hg$. Agiscono liberamente, poiché $H$ è privo di torsione. Quindi il grafo quoziente $H \backslash T$ ha $\frac{n}{4}$ coppie, $\frac{n}{6}$ terne e $\frac{n}{2}$ lati. Quindi $12$ divide $n$, e per l'@eq:bsth-rank il rango è $\frac{n}{2} - \frac{n}{4} - \frac{n}{6} + 1$.

Per il @thm:bsth-sl2 esiste un omomorfismo in $\mathbb{Z}/12$ con $S \mapsto 3$ e $U \mapsto 2$, poiché $4 \cdot 3 = 6 \cdot 2 = 0$ e $2 \cdot 3 = 3 \cdot 2$. È suriettivo, ed è iniettivo su $\langle S \rangle$ e su $\langle U \rangle$. Quindi il suo nucleo $K$ non ha in comune con i coniugati di questi gruppi nessun elemento $\neq 1$. Per la @prop:bsth-finite, $K$ è privo di torsione. Ha indice $12$, quindi il suo rango è $2$.

Siano $x = [S, U]$ e $y = [S, U^2]$. Poiché $S^2$ e $U^3$ sono centrali, si calcola $SxS^{-1} = x^{-1}$, $SyS^{-1} = y^{-1}$, $UxU^{-1} = x^{-1}y$ e $UyU^{-1} = x^{-1}$. Quindi $\langle x, y \rangle$ è normale. Nel quoziente $S$ e $U$ commutano e $S^2 = U^3$, quindi il suo ordine è al più $12$. Poiché $\langle x, y \rangle \leq K$, tutti e due i gruppi sono uguali al sottogruppo dei commutatori. Due elementi che generano $F_2$ formano una base (@thm:wmet-malcev).
:::

Quindi $SL(2, \mathbb{Z})$ è virtualmente libero, ed è quasi-isometrico a $F_2$.

::: check chk:bsth-modular
1. Quali due terne contengono la coppia $\{ \pm(1, 0), \pm(2, 1) \}$?
2. Perché $SL(2, \mathbb{Z})$ non ha nessun sottogruppo libero di indice $6$?
3. Scrivi $\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ come parola in $S$ e $U$.
:::
