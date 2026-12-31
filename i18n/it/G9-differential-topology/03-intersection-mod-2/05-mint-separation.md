---
title: Dentro e fuori
source: content/G9-differential-topology/03-intersection-mod-2/05-mint-separation.md
source_hash: "dc25c252"
translator: agent
reviewed_by: ""
---

Un punto è dentro una curva chiusa? Nel piano si percorre un raggio fino all'infinito e si contano le intersezioni. Lo stesso conteggio funziona per un'ipersuperficie in $\mathbb{R}^{n+1}$. In una varietà generale non esiste un infinito a cui arrivare, ma un laccio che attraversa l'ipersuperficie una volta decide la questione.

## Il numero di avvolgimento modulo 2

::: definition def:mint-winding-number (Numero di avvolgimento modulo 2) {lean="none: Mathlib has no degree of a smooth map"}
Sia $X$ una varietà compatta di dimensione $n \geq 1$ senza bordo, sia $f \colon X \to \mathbb{R}^{n+1}$ continua e sia $\mathbf{y} \notin f(X)$. Il **numero di avvolgimento modulo 2** di $f$ attorno a $\mathbf{y}$ è
$$ W_2(f, \mathbf{y}) = \deg_2 u , \qquad u \colon X \to S^n , \quad u(x) = \frac{f(x) - \mathbf{y}}{|f(x) - \mathbf{y}|} . $$ {#eq:mint-winding}
:::

Per un'ipersuperficie compatta incorporata questo è il numero di G4, @eq:stk-winding.

::: proposition prop:mint-winding (Tre modi di contare) {lean="none: Mathlib has no degree of a smooth map"}
Siano $f$ e $\mathbf{y}$ come nella @def:mint-winding-number.

1. Il numero $W_2(f, \mathbf{y})$ è costante per $\mathbf{y}$ in una componente di $\mathbb{R}^{n+1} \setminus f(X)$. È $0$ nella componente non limitata.
2. Sia $f$ liscia. Per quasi ogni $\mathbf{v} \in S^n$ il raggio $R = \{\mathbf{y} + s\mathbf{v} : s > 0\}$ è trasversale a $f$, e $W_2(f, \mathbf{y}) \equiv \# f^{-1}(R)$.
3. Sia $X = \partial W$ con $W$ compatta, sia $F \colon W \to \mathbb{R}^{n+1}$ liscia con $F|_X = f$, e sia $\mathbf{y}$ un valore regolare di $F$. Allora $W_2(f, \mathbf{y}) \equiv \# F^{-1}(\mathbf{y})$.
:::

::: proof
1. Un cammino di punti $\mathbf{y}$ nel complementario dà un'omotopia di $u$. Se $|\mathbf{y}| > \max |f|$, allora $f(x) - \mathbf{y}$ ha prodotto negativo con $\mathbf{y}$. Quindi $u$ non è suriettiva e ha grado $0$.

2. Per il teorema di Sard quasi ogni $\mathbf{v}$ è un valore regolare di $u$. Si ha $u(x) = \mathbf{v}$ esattamente quando $f(x) \in R$. La derivata di $\mathbf{z} \mapsto (\mathbf{z} - \mathbf{y})/|\mathbf{z} - \mathbf{y}|$ ha nucleo $\mathbb{R}\mathbf{v}$ su $R$. Quindi $u$ è regolare in $x$ esattamente quando l'immagine di $df_x$ e $\mathbb{R}\mathbf{v}$ generano $\mathbb{R}^{n+1}$.

3. L'insieme $F^{-1}(\mathbf{y})$ è finito e non incontra $X$. Per una piccola palla chiusa $D$ attorno a $\mathbf{y}$, la sua controimmagine è fatta di insiemi disgiunti $D_1, \dots, D_k$ nell'interno di $W$, uno per ogni punto, e $F$ manda ogni $D_j$ in modo diffeomorfo su $D$. Sia $W'$ l'insieme $W$ privato degli interni delle $D_j$. Su $W'$ la direzione $(F - \mathbf{y})/|F - \mathbf{y}|$ è definita, quindi la sua restrizione a $\partial W'$ ha grado $0$ per il @thm:mint-boundary. Il bordo è fatto di $X$, con grado $W_2(f, \mathbf{y})$, e delle $k$ sfere $\partial D_j$. Su ogni sfera la direzione è un diffeomorfismo su $S^n$ e ha grado $1$. Quindi $W_2(f, \mathbf{y}) + k$ è pari.
:::

Il numero cambia di $1$ se il punto attraversa un foglio liscio di $f(X)$ in un punto dove $f$ è iniettiva, poiché un raggio lungo la strada perde un'intersezione. Nella @fig:mint-winding questo dà una colorazione delle regioni con due colori, tale che regioni con un lato in comune hanno colori diversi.

::: figure fig:mint-winding {fig=g9-mint-winding width=0.7}
Una curva chiusa con autointersezioni. Il numero $W_2$ è $1$ nelle regioni ombreggiate e $0$ nelle altre. Il raggio da $\mathbf{y}$ attraversa la curva tre volte, e $\mathbf{y}$ sta in una regione ombreggiata. Il raggio da $\mathbf{z}$ la attraversa due volte.
:::

## Ipersuperfici in varietà semplicemente connesse

::: theorem thm:mint-separation (Teorema di separazione per le ipersuperfici) {lean="none: Mathlib has no separation theorem for hypersurfaces"}
Sia $N$ una varietà semplicemente connessa senza bordo. Sia $S \subset N$ una sottovarietà non vuota, connessa, di codimensione $1$, senza bordo e sottoinsieme chiuso di $N$. Allora:

1. $N \setminus S$ ha esattamente due componenti, e $S$ è il bordo di ognuna di esse;
2. il fibrato normale $\nu_S$ è banale, e $S$ è orientabile.
:::

Questo è il **teorema di separazione per le ipersuperfici**. L'insieme $S$ non deve essere compatto. Il piano è questo: le carte di $S$ mostrano che ci sono al massimo due componenti. Con una sola componente, un laccio potrebbe attraversare $S$ una volta, in contraddizione con il @lem:mint-constant.

::: proof
*Al massimo due.* Per il @thm:sie-slice-chart ogni punto $p \in S$ ha un intorno $U$ in $N$ tale che $U \setminus S$ è fatto di due metà connesse. Ogni punto di $U \cap S$ sta nella chiusura di tutte e due. Sia $C$ una componente di $N \setminus S$ e sia $\overline{C}$ la sua chiusura in $N$. Se $\overline{C} \cap S$ fosse vuoto, $C$ sarebbe aperto e chiuso in $N$ connesso, in contraddizione con $S \neq \emptyset$. L'insieme $\overline{C} \cap S$ è chiuso in $S$. È anche aperto in $S$: vicino a un punto $p$ di esso, $C$ contiene una metà di $U$, quindi $U \cap S \subset \overline{C}$. Poiché $S$ è connessa, $S \subset \overline{C}$, e quindi $\overline{C} \setminus C = S$. Ora fissa un $p \in S$. Ogni componente contiene una delle due metà del suo $U$, quindi ce ne sono al massimo due.

*Almeno due.* Supponi che $N \setminus S$ sia connesso. Prendi un arco breve attraverso $p$ che è trasversale a $S$ e incontra $S$ solo in $p$. Unisci i suoi estremi con un cammino in $N \setminus S$. Si ottiene un laccio $f \colon S^1 \to N$ con un punto su $S$. Vicino a questo punto $f$ è liscia e trasversale a $S$. Quindi $I_2(f, S) = 1$. Ma $N$ è semplicemente connessa, quindi $f$ è omotopa a un'applicazione costante, e $I_2(f, S) = 0$ per il @lem:mint-constant. Questa è una contraddizione.

*Parte 2.* Sia $N_+$ una delle componenti. Per la parte 1 una metà di ogni $U$ sta in $N_+$ e l'altra no. Scegli una metrica su $N$ e sia $\mathbf{n}(p)$ il versore normale a $S$ in $p$ che punta verso $N_+$. In una carta a fette dipende in modo liscio da $p$, quindi è una sezione del fibrato in linea $\nu_S$ senza zeri. La varietà $N$ è orientabile, poiché è semplicemente connessa (@prop:pdual-orientation-cover). Con un'orientazione di $N$, chiama positiva una base di $T_pS$ se $\mathbf{n}(p)$ e questa base formano una base positiva di $T_pN$. Questo orienta $S$.
:::

Ogni condizione è necessaria. Un meridiano non separa il toro. Il segmento aperto $(0, 1) \times \{0\}$ non è chiuso nel piano, e il suo complementare è connesso. Due rette parallele non sono connesse e lasciano tre parti.

Il @thm:stk-jordan-brouwer è il caso di una $S$ compatta in $\mathbb{R}^n$. Il teorema vale anche per curve chiuse semplici continue nel piano, come affermò Jordan [@jordan1887], ma allora la trasversalità non aiuta. Per la parte 2, una superficie compatta connessa non orientabile non è una sottovarietà di $\mathbb{R}^3$ o $S^3$. In particolare questo vale per $\mathbb{R}P^2$ e per la bottiglia di Klein.

::: check chk:mint-separation
1. Una curva chiusa nel piano si avvolge due volte attorno a $\mathbf{0}$, per esempio $z \mapsto z^2$ su $S^1$. Quanto vale $W_2$ in $\mathbf{0}$? $\mathbf{0}$ sta nella componente non limitata del complementario?
2. Esiste un laccio in $S^3$ che attraversa un toro $T \subset S^3$ esattamente una volta, e in modo trasversale?
3. Quale passo della dimostrazione non funziona per una retta $L$ in $\mathbb{R}P^2$?
:::
