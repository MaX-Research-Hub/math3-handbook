---
title: Sottoalgebre torali
source: content/A9-lie-algebras/06-root-space-decomposition/02-rtsp-toral.md
source_hash: "9f67a003"
translator: agent
reviewed_by: ""
---

Le matrici diagonali in $\mathfrak{sl}_3$ commutano e ciascuna di esse agisce su $\mathfrak{sl}_3$ come un operatore diagonalizzabile. In un'algebra $L$ qualsiasi non c'è una matrice da esaminare. Chiediamo solo la seconda proprietà, e la prima ne consegue.

## Sottoalgebre di elementi semisemplici

::: definition def:rtsp-toral (Sottoalgebra torale)
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$. Una **sottoalgebra torale** di $L$ è una sottoalgebra $T$ tale che ogni elemento di $T$ sia un [[semisimple-element-lie|elemento semisemplice]] di $L$. Una sottoalgebra torale massimale è una sottoalgebra torale che non è contenuta in alcuna sottoalgebra torale più grande.
:::

::: lean def:rtsp-toral
:::

Quindi $\operatorname{ad} x : L \to L$ è diagonalizzabile per ogni $x \in T$. Il nome deriva dai gruppi di matrici, in cui le matrici diagonali invertibili sono chiamate un toro.

::: proposition prop:rtsp-toral-abelian (Le sottoalgebre torali sono abeliane) {lean="none: Mathlib has no toral subalgebras; it works with Cartan subalgebras instead"}
Sia $T$ una sottoalgebra torale di un'algebra di Lie semisemplice $L$ su $\mathbb{C}$. Allora $[x, y] = 0$ per ogni $x, y \in T$.
:::

::: proof
Sia $x \in T$. L'operatore $\operatorname{ad} x$ è diagonalizzabile su $L$ e manda $T$ in $T$. Quindi la sua restrizione a $T$ è diagonalizzabile (@lem:inv-restriction-diagonalizable). Mostriamo che ogni autovalore di questa restrizione è $0$. Allora $\operatorname{ad} x$ è $0$ su $T$, e questo è l'enunciato.

Sia $y \in T$ non nullo con $[x, y] = ay$ per un certo $a \in \mathbb{C}$. Allora $(\operatorname{ad} y)(x) = -ay$ e $(\operatorname{ad} y)^2(x) = [y, -ay] = 0$. L'operatore $\operatorname{ad} y$ è anch'esso diagonalizzabile, poiché $y \in T$. Un operatore diagonalizzabile $S$ soddisfa $\ker S^2 = \ker S$. Quindi $(\operatorname{ad} y)(x) = 0$, cioè $ay = 0$. Poiché $y \neq 0$, si ha $a = 0$.
:::

::: example ex:rtsp-toral-sl2 (Rette in $\mathfrak{sl}_2$)
Per l'@ex:ssla-sl2-types, un elemento $x$ di $\mathfrak{sl}_2(\mathbb{C})$ è semisemplice quando $\det x \neq 0$, e anche quando $x = 0$. Quindi la retta $\mathbb{C}x$ è torale quando $\det x \neq 0$. Per esempio, $\mathbb{C}h$ e $\mathbb{C}(e + f)$ sono torali. La retta $\mathbb{C}e$ non lo è, poiché $\operatorname{ad} e$ è nilpotente e non $0$.

Nessuna sottoalgebra torale $T$ è più grande. Conterrebbe due elementi indipendenti $x$ e $y$, e questi commutano. Ma in $\mathfrak{sl}_2$ gli elementi che commutano con $x \neq 0$ sono i multipli di $x$. Per $x = ae + bh + cf$ con $a \neq 0$ e $y = pe + qh + rf$, l'equazione $[x, y] = 0$ dà $2(bp - aq) = 0$, $ar - cp = 0$ e $2(cq - br) = 0$. Quindi $q = bp/a$ e $r = cp/a$, cioè $y = (p/a)x$. I casi $b \neq 0$ e $c \neq 0$ sono analoghi.
:::

::: pitfall pit:rtsp-toral-span (Gli elementi semisemplici non formano un sottospazio)
Il sottospazio generato da elementi semisemplici può contenere elementi che non sono semisemplici. In $\mathfrak{sl}_2$ gli elementi $h$ e $h + 2e$ hanno determinante $-1$, quindi entrambi sono semisemplici. La loro differenza è $-2e$, che è ad-nilpotente. La condizione della @def:rtsp-toral riguarda ogni elemento di $T$, e una verifica su una base non è sufficiente. Lo è quando gli elementi della base commutano (@prop:rtsp-commuting-toral).
:::

Per la verifica sugli elementi che commutano ci serve una base comune di autovettori per più di due operatori. Il caso di due operatori è il @thm:inv-simultaneous-diagonal.

::: lemma lem:rtsp-common-basis (Molti operatori che commutano) {lean="none: simultaneous diagonalization of a family of commuting operators in the book form; Mathlib states it differently"}
Siano $S_1, \dots, S_r$ operatori diagonalizzabili su uno spazio a dimensione finita $V$ su $\mathbb{C}$, con $S_iS_j = S_jS_i$ per ogni $i, j$. Allora $V$ ammette una base i cui vettori sono autovettori di ogni $S_i$.
:::

::: proof
Usiamo l'induzione su $r$. Per $r = 1$ questa è la definizione di diagonalizzabile. Per $r > 1$ sia $V = E_1 \oplus \dots \oplus E_s$ la decomposizione negli autospazi di $S_r$. Ciascun $E_j$ è invariante rispetto a $S_1, \dots, S_{r-1}$ (@prop:inv-commuting-eigenspaces), e le loro restrizioni a $E_j$ sono diagonalizzabili (@lem:inv-restriction-diagonalizable). Per induzione, ogni $E_j$ ha una base di autovettori comuni di $S_1, \dots, S_{r-1}$. Questi sono anche autovettori di $S_r$, poiché appartengono a $E_j$. Le basi di $E_1, \dots, E_s$ formano complessivamente una base di $V$.
:::

::: proposition prop:rtsp-commuting-toral (Elementi semisemplici che commutano) {lean="none: needs toral subalgebras, which Mathlib does not have"}
Siano $x_1, \dots, x_r$ elementi semisemplici di $L$ che commutano tra loro. Allora il sottospazio generato da essi è una sottoalgebra torale. Se $T$ è una sottoalgebra torale e $x \in L$ è semisemplice con $[x, T] = 0$, allora $T + \mathbb{C}x$ è una sottoalgebra torale.
:::

::: proof
Il sottospazio generato è una sottoalgebra, poiché tutte le sue parentesi sono $0$. Gli operatori $\operatorname{ad} x_i$ sono diagonalizzabili e commutano, poiché $[\operatorname{ad} x_i, \operatorname{ad} x_j] = \operatorname{ad}[x_i, x_j] = 0$. In una base comune di autovettori (@lem:rtsp-common-basis) ogni $\operatorname{ad}(c_1x_1 + \dots + c_rx_r)$ è diagonale. Quindi ogni elemento del sottospazio generato è semisemplice. Per la seconda affermazione, prendiamo una base di $T$ insieme a $x$. Questi elementi commutano per la @prop:rtsp-toral-abelian e per l'ipotesi.
:::

## Esiste una sottoalgebra torale non nulla

La sottoalgebra $0$ è torale, quindi le sottoalgebre torali esistono. Ce ne serve una più grande.

::: lemma lem:rtsp-toral-exists (Esistenza) {lean="none: needs toral subalgebras and the abstract Jordan decomposition; Mathlib has neither"}
Ogni algebra di Lie semisemplice $L$ su $\mathbb{C}$ ha una sottoalgebra torale non nulla. Quindi le sue sottoalgebre torali massimali non sono $0$.
:::

::: proof
Supponiamo che qualche $x \in L$ abbia parte semisemplice $x_s \neq 0$. Allora $\mathbb{C}x_s$ è una sottoalgebra torale e non è $0$.

Supponiamo ora che $x_s = 0$ per ogni $x \in L$. Allora $x = x_n$, quindi $\operatorname{ad} x$ è nilpotente per ogni $x$. Per il @thm:nsol-engel, $L$ è un'algebra di Lie nilpotente. Quindi $L$ è risolubile (@prop:nsol-nilpotent-solvable) e $\operatorname{Rad} L = L \neq 0$. Ciò contraddice la semisemplicità di $L$.

Per l'ultima affermazione, sia $T \neq 0$ torale. Tra le sottoalgebre torali che contengono $T$, una di dimensione massima è massimale e non è $0$. Una sottoalgebra torale massimale uguale a $0$ sarebbe contenuta in $T$ e non sarebbe massimale.
:::

::: example ex:rtsp-toral-sl3 (Due sottoalgebre torali di $\mathfrak{sl}_3$)
La retta di $z = \operatorname{diag}(1, 1, -2)$ è torale. Non è massimale, poiché è contenuta nel piano $H$ di tutte le matrici diagonali di traccia $0$. Gli elementi di $\mathfrak{sl}_3$ che commutano con $z$ sono le matrici con un blocco $2 \times 2$ e un blocco $1 \times 1$. Formano uno spazio di dimensione $4$ che contiene $E_{12}$. Gli elementi che commutano con tutto $H$ sono quelli diagonali, per l'@eq:rtsp-diagonal. Quindi nulla fuori da $H$ commuta con $H$, e per la @prop:rtsp-toral-abelian $H$ è una sottoalgebra torale massimale.
:::

In entrambi gli esempi la sottoalgebra torale massimale contiene ogni elemento che commuta con essa. La Sezione 6.4 dimostra ciò per ogni $L$.

::: check chk:rtsp-toral
1. La retta di $E_{12} + E_{21}$ in $\mathfrak{sl}_3(\mathbb{C})$ è torale?
2. La retta di $E_{12} + E_{33} - E_{11}$ in $\mathfrak{sl}_3(\mathbb{C})$ è torale?
3. Sia $L = L_1 \oplus L_2$ una somma di due ideali semisemplici, con sottoalgebre torali $T_1 \subseteq L_1$ e $T_2 \subseteq L_2$. La somma $T_1 \oplus T_2$ è torale?
:::
