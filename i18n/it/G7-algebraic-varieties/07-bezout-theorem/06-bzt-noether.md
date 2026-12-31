---
title: Il teorema di Noether
source: content/G7-algebraic-varieties/07-bezout-theorem/06-bzt-noether.md
source_hash: "8ec54cd0"
translator: agent
reviewed_by: ""
---

## Quando una curva appartiene all'ideale

Siano $F$ e $G$ due curve senza componente comune. Ogni forma $AF + BG$ si annulla nei loro punti comuni. Quali forme $H$ si possono scrivere in questo modo? Non basta che $H$ si annulli nei punti comuni: per $F = y$ e $G = x^2 - yz$ la forma $x$ lo fa, ma $x \notin (F, G)$. La condizione deve tenere conto delle molteplicità. Il risultato seguente è il **teorema fondamentale di Noether**.

::: theorem thm:bzt-noether (Max Noether) {lean="none: Mathlib has no local conditions of Max Noether with the local rings at the common points of two curves, so this theorem has no statement there"}
Siano $F, G \in k[x, y, z]$ forme di gradi $d, e \ge 1$ senza un fattore comune, e sia $H$ una forma non nulla di grado $h$. I fattori ripetuti sono ammessi e la caratteristica è arbitraria. Sono equivalenti:

1. $H = AF + BG$, dove ognuna tra $A$ e $B$ è $0$ oppure una forma di grado $h - d$ e $h - e$.
2. In ogni punto comune $p$ di $F$ e $G$ si ha $H/L^h \in (F, G)_p$ per una forma lineare $L$ con $L(p) \ne 0$.
:::

La condizione 2 significa: la deomogeneizzazione di $H$ in un pezzo affine che contiene $p$ appartiene all'ideale $(f, g)$ dell'anello locale $\mathcal{O}_p$. Se $h < d$, allora $A = 0$, e se $h < e$, allora $B = 0$.

::: proof
Se vale 1, dividi per $L^h$. Si ottiene 2.

Supponi che valga 2. Come nella dimostrazione del @thm:bzt-bezout scegli le coordinate in modo che nessun punto comune stia su $z = 0$. Allora vale l'@eq:bzt-product. Per 2 la classe di $H(x, y, 1)$ è $0$ in ogni fattore a destra. Quindi $H(x, y, 1) = af + bg$ con $a, b \in k[x, y]$, e moltiplicando per una potenza di $z$ ottieni $z^rH \in (F, G)$. Per la parte 2 del @lem:bzt-graded si ha $H \in (F, G)$, quindi $H = A'F + B'G$ con $A', B' \in S$. Siano $A$ e $B$ le parti di $A'$ e di $B'$ di grado $h - d$ e $h - e$. Allora $H = AF + BG$, perché $H$ è una forma di grado $h$.
:::

Se ogni punto comune è liscio su $F$, la condizione è una disuguaglianza tra numeri. La curva $G$ può essere singolare in quei punti.

::: corollary cor:bzt-noether-smooth (Teorema di Noether nei punti lisci) {lean="none: Mathlib has no Max Noether theorem and no local rings of plane curves at smooth points, so this corollary has no statement there"}
Siano $F, G$ forme di gradi $d, e \ge 1$ senza un fattore comune e supponi che ogni punto comune di $F$ e $G$ sia un punto liscio di $F$. Sia $H$ una forma non nulla di grado $h$ con
$$ i_p(F, H) \ge i_p(F, G) \quad \text{in ogni punto comune } p \text{ di } F \text{ e } G . $$
Allora $H = AF + BG$, dove ognuna tra $A$ e $B$ è $0$ oppure una forma, di grado $h - d$ e $h - e$.
:::

Qui è ammesso $i_p(F, H) = \infty$: succede quando la componente di $F$ per $p$ divide $H$.

::: proof
Sia $p$ un punto comune. Come nella dimostrazione della @prop:bzt-order l'anello $V = \mathcal{O}_p/(F)_p$ è un anello di valutazione discreta, dove $(F)_p$ è l'ideale generato da $F/L^d$. In $V$ l'ordine di $G/L^e$ è $i_p(F, G)$, e l'ordine di $H/L^h$ è $i_p(F, H)$ oppure infinito. Quindi in $V$ la classe di $H/L^h$ è un multiplo della classe di $G/L^e$. Quindi $H/L^h \in (F, G)_p$, e il @thm:bzt-noether si applica.
:::

Se $F$ è una curva liscia, la condizione sui punti comuni vale per ogni $G$.

## Il nono punto

Nell'@ex:pcrv-grid le cubiche per nove punti di una griglia formano un fascio, anche se ci aspetteremmo una sola cubica. L'enunciato seguente è il **teorema di Cayley-Bacharach per le cubiche**.

::: theorem thm:bzt-cayley-bacharach (Cayley e Bacharach) {lean="none: Mathlib has no Bezout's theorem and no Max Noether theorem, which the theorem of Cayley and Bacharach needs"}
Siano $F$ e $G$ due cubiche che si incontrano esattamente in nove punti distinti $p_1, \dots, p_9$. Allora ogni cubica $H$ per $p_1, \dots, p_8$ è della forma $H = aF + bG$ con $a, b \in k$. In particolare passa per $p_9$.
:::

Le cubiche possono essere singolari o riducibili, e la caratteristica è arbitraria. Due cubiche con una componente comune hanno infiniti punti comuni, quindi $F$ e $G$ non ne hanno alcuno.

::: proof
Per il @thm:bzt-bezout i nove numeri $i_{p_i}(F, G)$ sommano a $9$, quindi ognuno è $1$. Allora $\mathcal{O}_{p_i}/(F, G)_{p_i}$ ha dimensione $1$, e $(F, G)_{p_i}$ è l'ideale massimale di $\mathcal{O}_{p_i}$. Quindi una forma soddisfa la condizione 2 del @thm:bzt-noether appena si annulla in tutti e nove i punti.

Siano $\ell_1 = 0$ e $\ell_2 = 0$ due rette distinte per $p_9$. Le quartiche $\ell_1H$ e $\ell_2H$ si annullano in tutti e nove i punti. Per il @thm:bzt-noether
$$ \ell_1H = A_1F + B_1G , \qquad \ell_2H = A_2F + B_2G , $$
dove $A_1, A_2, B_1, B_2$ sono forme lineari oppure $0$. Moltiplica la prima equazione per $\ell_2$, la seconda per $\ell_1$, e sottrai:
$$ (\ell_2A_1 - \ell_1A_2)\,F = (\ell_1B_2 - \ell_2B_1)\,G . $$
La cubica $G$ non ha fattori comuni con $F$, quindi divide la prima parentesi. Questa parentesi ha grado $2$ oppure è $0$. Quindi è $0$, e anche la seconda parentesi è $0$. Quindi $\ell_1$ divide $\ell_2A_1$ e $\ell_2B_1$, e quindi divide $A_1$ e $B_1$. Ora semplifica $\ell_1$ nella prima equazione.
:::

La @fig:bzt-nine mostra tre cubiche di un fascio così.

::: figure fig:bzt-nine {fig=g7-bzt-nine width=0.66}
Tre cubiche di un fascio per otto punti. Il cerchietto vuoto è il nono punto comune, condiviso da tutte le cubiche del fascio. Qui tutti e nove i punti sono reali. Per altri fasci alcuni non lo sono, e un disegno ne mostra meno.
:::

I nove punti devono essere distinti. Altrimenti una cubica per tutti i punti comuni tranne uno potrebbe non passare per l'ultimo, e può non essere della forma $aF + bG$. Sia $\operatorname{char} k \ne 2$, $F = y(y^2 - z^2)$ e $G = x^2(x - z)$. Si incontrano nei sei punti $[a : b : 1]$ con $a \in \{0, 1\}$ e $b \in \{-1, 0, 1\}$, e i punti con $a = 0$ contano due volte. La cubica $y(y - z)(x - z)$ passa per tutti tranne che per $[0 : -1 : 1]$. Per rendere valido l'enunciato non basta chiedere il passaggio per i punti, come nel @cor:bzt-noether-smooth. Il caso di gradi superiori è l'@exr:bzt-cayley-bacharach.

## Un esagono in una conica

Un teorema che Pascal pubblicò nel 1640 è un caso particolare (@fig:bzt-pascal). Lì le due cubiche sono prodotti di rette.

::: corollary cor:bzt-pascal (Teorema di Pascal) {lean="none: Mathlib has no Cayley-Bacharach theorem for cubics, and the lines and points of P^2 in Pascal's configuration are not there either"}
Sia $Q$ una conica liscia e siano $q_1, \dots, q_6$ sei punti distinti di $Q$. Sia $L_i$ la retta per $q_i$ e $q_{i + 1}$, con $q_7 = q_1$. Allora i tre punti d'intersezione
$$ r_1 = L_1 \cap L_4 , \qquad r_2 = L_2 \cap L_5 , \qquad r_3 = L_3 \cap L_6 $$
sono distinti, non stanno su $Q$, e sono allineati.
:::

::: proof
Una retta incontra la conica in al più due punti, quindi $L_i$ incontra $Q$ esattamente in $q_i$ e $q_{i + 1}$. In particolare le sei rette sono distinte. I punti $r_i$ non stanno su $Q$, poiché per esempio $\{q_1, q_2\}$ e $\{q_4, q_5\}$ non hanno elementi comuni. Se $r_1 = r_2$, allora questo punto starebbe su $L_1$ e $L_2$, quindi sarebbe $q_2$, un punto di $Q$. Allo stesso modo $r_1 = r_3$ starebbe su $L_3$ e $L_4$, e $r_2 = r_3$ starebbe su $L_2$ e $L_3$.

Poni $F = L_1L_3L_5$ e $G = L_2L_4L_6$. Una retta di $F$ e una retta di $G$ si incontrano in un punto. Le nove coppie danno i punti $q_1, \dots, q_6$ e $r_1, r_2, r_3$, che sono nove punti distinti. Sia $M$ la retta per $r_1$ e $r_2$, e sia $H = QM$. Questa cubica passa per otto dei punti, tutti tranne forse $r_3$. Per il @thm:bzt-cayley-bacharach passa anche per $r_3$. Poiché $r_3$ non sta su $Q$, sta su $M$.
:::

::: figure fig:bzt-pascal {fig=g7-bzt-pascal width=0.7}
Un esagono inscritto in un'ellisse, con lati che si incrociano, e i tre punti d'incontro dei lati opposti. Per un esagono convesso questi punti stanno fuori dalla conica, e alcuni possono stare sulla retta all'infinito.
:::

::: check chk:bzt-noether
1. Due cubiche si incontrano in nove punti distinti, e tre di questi stanno su una retta $L$ che non è componente di nessuna delle due cubiche. Dimostra che gli altri sei stanno su una conica. (Suggerimento: scegli una cubica del fascio per un quarto punto di $L$.)
2. Nella dimostrazione del @cor:bzt-pascal, dove si usa che gli $r_i$ non stanno su $Q$?
:::
