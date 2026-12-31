---
title: L'enunciato
source: content/G9-differential-topology/09-h-cobordism-theorem/02-hcob-statement.md
source_hash: "04479804"
translator: agent
reviewed_by: ""
---

::: definition def:hcob-h-cobordism (L'h-cobordismo) {lean="none: Mathlib has no cobordism relation"}
Sia $W$ un [[cobordism|cobordismo]] da $V$ a $V'$: una varietà compatta con $\partial W = V \sqcup V'$. È un **h-cobordismo** se le inclusioni $V \to W$ e $V' \to W$ sono equivalenze omotopiche. Se esiste un h-cobordismo di questo tipo, allora $V$ e $V'$ sono *h-cobordanti*.
:::

La lettera h sta per omotopia. Come prima, $n$ è la dimensione di $W$, quindi $V$ e $V'$ hanno dimensione $n - 1$. Un cilindro è un h-cobordismo. Se $V = \emptyset$, allora un h-cobordismo $W$ è vuoto, e lo è anche $V'$. Escludiamo questo caso. Uno spazio *semplicemente connesso* non è vuoto ed è connesso per archi, per definizione.

Per un h-cobordismo si ha $H_*(W, V) = 0$ e $H_*(W, V') = 0$, per la successione esatta della coppia (@prop:exc-pair-sequence). Questa è la condizione che possiamo verificare. Con gruppi fondamentali banali essa è equivalente alla definizione.

::: proposition prop:hcob-homology-form (L'omologia basta) {lean="none: Mathlib has no relative homology of a pair of manifolds"}
Sia $W$ una varietà compatta con $\partial W = V \sqcup V'$, e siano $W$, $V$ e $V'$ semplicemente connesse. Allora le seguenti condizioni sono equivalenti.

1. $W$ è un h-cobordismo.
2. $H_*(W, V) = 0$.
3. $H_*(W, V') = 0$.
:::

Che 1 implichi 2 e 3 è stato detto sopra. Che 2 e 3 siano equivalenti è l'@exr:hcob-other-side. Il passo da 2 e 3 a 1 è un teorema di Whitehead che non dimostriamo. Un'applicazione tra spazi semplicemente connessi omotopicamente equivalenti a complessi CW è un'equivalenza omotopica se induce isomorfismi su tutti i gruppi di omologia [@hatcher2002, Sezione 4.2; @whitehead1949]. Noi la usiamo solo per la parola «h-cobordismo». Il teorema seguente ha un'ipotesi sull'omologia e la sua dimostrazione non richiede il teorema di Whitehead.

::: theorem thm:hcob-h-cobordism (Smale) {lean="none: Mathlib has no handle decompositions"}
Sia $W$ una varietà compatta di dimensione $n \geq 6$ con $\partial W = V \sqcup V'$. Siano $W$, $V$ e $V'$ semplicemente connesse, e sia $H_*(W, V; \mathbb{Z}) = 0$. Esiste un diffeomorfismo
$$ W \to V \times [0, 1] $$ {#eq:hcob-cylinder}
che manda ogni $x \in V$ in $(x, 0)$. In particolare $V'$ è diffeomorfa a $V$.
:::

Questo è il **teorema dell'h-cobordismo** di Smale [@smale1962]. La dimostrazione occupa le prossime quattro sezioni e termina nella @sec:hcob-matrix. La tabella seguente indica dove ogni ipotesi viene usata. Torna ad essa dopo aver letto la dimostrazione.

| Ipotesi | Dove viene usata | Che cosa dà |
| --- | --- | --- |
| $W$ è compatta | @cor:hndl-existence | un numero finito di manici |
| $W$, $V$ e $V'$ sono connesse | @prop:hndl-one-zero-handle | nessun manico di indice $0$ e $n$ |
| $\pi_1(W) = 1$ | @prop:hcob-index-0-1 | i manici di indice 1 vengono sostituiti con manici di indice 3 |
| $\pi_1(V) = 1$ | @lem:hcob-levels | il complementare di una sfera di cintura è semplicemente connesso, quindi esistono dischi di Whitney |
| $\pi_1(V') = 1$ | la stessa |  gli ultimi due indici |
| $H_*(W, V) = 0$ | @thm:hcob-basis | le matrici diventano matrici identità |
| $n \geq 6$ | @thm:hcob-second-cancellation | un livello di dimensione almeno $5$, e spazio per gli indici $2$ e $3$ |

Che succede se manca un'ipotesi? Se $H_*(W, V) \neq 0$ la conclusione è falsa, poiché un cilindro ha omologia relativa $0$. Per i gruppi fondamentali esistono controesempi nella @sec:hcob-spheres e nella @sec:hcob-limits. In dimensione $5$ il teorema è falso per le varietà lisce.

::: pitfall pit:hcob-only-ends (Estremi uguali non bastano)
Non basta che $V$ e $V'$ siano diffeomorfe. Prendi $S^5 \times [0, 1]$ e la somma connessa con $S^3 \times S^3$. È un cobordismo da $S^5$ a $S^5$, semplicemente connesso con estremi semplicemente connessi. Ma $H_3(W, V) = \mathbb{Z}^2$, e $W$ non è un cilindro.
:::

::: check chk:hcob-statement
1. Sia $V$ semplicemente connessa e $W = V \times [0, 1]$. Verifica ogni ipotesi del @thm:hcob-h-cobordism.
2. $D^n$ privato di una palla aperta nel suo interno è un h-cobordismo? Da che cosa a che cosa?
3. Quale riga della tabella ti servirebbe per un cobordismo i cui estremi $V$ e $V'$ hanno ognuno due componenti?
:::
