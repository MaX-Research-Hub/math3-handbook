---
title: Chirurgia
source: content/G9-differential-topology/08-cobordism/03-cobd-surgery.md
source_hash: "81a7ac90"
translator: agent
reviewed_by: ""
---

Un cobordismo può essere complicato. Una funzione di Morse lo taglia in fette con un punto critico ognuna, e ciò che accade in un punto critico è una chirurgia (@def:hndl-surgery). Un tubo $S^{\lambda-1} \times D^{m-\lambda+1}$ scompare ed entra un tubo $D^\lambda \times S^{m-\lambda}$ con lo stesso bordo. La @fig:cobd-surgery mostra due casi in dimensione 2.

::: figure fig:cobd-surgery {fig=g9-cobd-surgery width=0.95}
Due chirurgie su superfici. (a) $\lambda = 1$: due dischi attorno ai punti $p$ e $q$ scompaiono ed entra un tubo $D^1 \times S^1$. (b) $\lambda = 2$: una striscia attorno alla circonferenza $C$ scompare ed entrano due dischi $D^2 \times S^0$. Ogni chirurgia annulla l'altra.
:::

Per una superficie ci sono quattro tipi di chirurgia. La tabella seguente mostra che cosa fa ognuno di essi.

| $\lambda$ | scompare | entra | effetto su una superficie |
| --- | --- | --- | --- |
| 0 | nulla | $D^0 \times S^2$ | una nuova sfera appare accanto alla superficie |
| 1 | $S^0 \times D^2$, due dischi | $D^1 \times S^1$, un tubo | due componenti si uniscono, oppure una riceve un manico |
| 2 | $S^1 \times D^1$, una striscia | $D^2 \times S^0$, due dischi | una componente si divide in due, oppure perde un manico |
| 3 | $S^2 \times D^0$, una sfera | nulla | una componente che è una sfera scompare |

La caratteristica di Eulero varia di $+2$, $-2$, $+2$ e $-2$. In generale, sia $M_\varphi$ ottenuto da una $m$-varietà chiusa $M$ con una chirurgia su una sfera di dimensione $\lambda - 1$. I due pezzi che scompaiono ed entrano sono incollati lungo lo stesso $S^{\lambda-1} \times S^{m-\lambda}$, e un disco ha $\chi = 1$. La caratteristica di Eulero di un'unione è $\chi(A) + \chi(B) - \chi(A \cap B)$, per la successione di Mayer e Vietoris (@thm:exc-mayer-vietoris). Quindi
$$ \chi(M_\varphi) - \chi(M) = \chi(S^{m-\lambda}) - \chi(S^{\lambda-1}) = (-1)^\lambda \bigl( 1 + (-1)^m \bigr) . $$ {#eq:cobd-surgery-euler}
Quindi una chirurgia varia $\chi$ di un numero pari. In dimensione dispari non lo varia.

## Ogni cobordismo è una catena di chirurgie

Sia $M$ orientata. La parte di $M$ esterna al tubo resta in $M_\varphi$. Chiamiamo la chirurgia *orientata* se $M_\varphi$ ha un'orientazione che coincide con quella di $M$ e la traccia è orientata con $\partial W = M_\varphi - M$. Per la parte 4 della @prop:hndl-trace questa non è una condizione per $\lambda \neq 1$. Per $\lambda = 1$ significa che $\varphi$ conserva l'orientazione su uno dei due dischi e la inverte sull'altro. Per $\lambda = 0$ la nuova sfera può avere tutte e due le orientazioni.

::: theorem thm:cobd-surgery (Il cobordismo è chirurgia) {lean="none: Mathlib has no Morse functions and no cobordism relation"}
Siano $M$ e $M'$ varietà chiuse della stessa dimensione.

1. Sono cobordanti esattamente quando $M'$ si ottiene da $M$ con un numero finito di chirurgie, a meno di diffeomorfismo.
2. Siano tutte e due orientate. Sono cobordanti in modo orientato esattamente quando $M'$ si ottiene da $M$ con un numero finito di chirurgie orientate, a meno di un diffeomorfismo che conserva l'orientazione.
:::

::: proof
La parte 1 è la parte 3 della @prop:hndl-trace. La dimostrazione lì prende una decomposizione in manici relativa a $M$ e legge ogni manico come una chirurgia sul bordo superiore. Seguiamo le orientazioni attraverso di essa.

*Dalle chirurgie a un cobordismo.* Ogni chirurgia orientata ha una traccia orientata da $M$ a $M_\varphi$, e un diffeomorfismo che conserva l'orientazione dà anch'esso un cobordismo. Incollali, come nel punto 1 del @thm:cobd-group.

*Da un cobordismo alle chirurgie.* Sia $W$ compatta e orientata con $\partial W = M' - M$. Per il @cor:hndl-existence esistono varietà $[0, 1] \times M \cong W_0 \subset W_1 \subset \dots \subset W_r \cong W$, dove $W_j$ si ottiene da $W_{j-1}$ con un manico sul bordo superiore $N_{j-1}$, e tutti i diffeomorfismi sono l'identità su $M = \{0\} \times M$. Dai a ogni $W_j$ l'orientazione di $W$, e a $N_j$ l'orientazione del bordo. Quindi $\partial W_j = N_j - M$. Vale $N_0 \cong M$ e $N_r \cong M'$ come varietà orientate. Sia $\varphi$ l'applicazione di attaccamento del manico $h$ da $W_{j-1}$ a $W_j$, di indice $\lambda$. Per la parte 1 della @prop:hndl-trace $N_j$ è $(N_{j-1})_\varphi$. Le orientazioni di $N_{j-1}$ e $N_j$ coincidono all'esterno del tubo, poiché tutte e due provengono da $W$ con il verso uscente per primo.

Per $\lambda = 1$ la parte 5 del @lem:hndl-side dice che $\varphi$ inverte l'orientazione di $S^0 \times D^m$ come parte di $\partial h$. Le orientazioni del bordo di $1 \times D^m$ e $-1 \times D^m$ sono opposte. Quindi $\varphi$ conserva l'orientazione di $D^m$ su un disco e la inverte sull'altro. Perciò ogni passo è una chirurgia orientata.
:::

Il caso $\lambda = 0$ è necessario: una sfera è cobordante a $\emptyset$, e non si può fare una chirurgia sulla varietà vuota in nessun altro modo. Se $M$ non è vuota e $W$ è connessa, la @prop:hndl-one-zero-handle trova una catena senza l'indice $0$. Se anche $M'$ non è vuota, non serve nemmeno l'indice $m + 1$.

::: example ex:cobd-rp2-surgery (Due modi di annullare una bottiglia di Klein)
La @fig:cobd-surgery (b) ha una versione su $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$. La superficie è una sfera con due nastri di Möbius, uniti da un collo.

*Taglia il collo.* Sia $C$ la circonferenza attorno al collo. La chirurgia su $C$ con la sua striscia dà $\mathbb{R}P^2 \sqcup \mathbb{R}P^2$. Questo è il bordo di $[0, 1] \times \mathbb{R}P^2$.

*Taglia lungo una circonferenza che passa per tutti e due i nastri di Möbius.* La bottiglia di Klein è il rettangolo $[0, 1]^2$ con $(x, 0) \sim (x, 1)$ e $(0, y) \sim (1, 1 - y)$. L'immagine $C'$ della retta $x = 1/2$ è una circonferenza con una striscia $(1/2 - \varepsilon, 1/2 + \varepsilon) \times S^1$ attorno ad essa. Se tagliamo la superficie lungo $C'$, otteniamo una corona circolare. Due dischi la chiudono in una sfera $S^2$, e $S^2$ è bordo di una palla.

Quindi una chirurgia e una palla mostrano di nuovo che $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$ è bordo. La 3-varietà del secondo modo è la bottiglia di Klein solida dell'@ex:cobd-klein.
:::

## Un rappresentante semplicemente connesso

Una chirurgia su una circonferenza riempie la circonferenza con un disco. Quindi le chirurgie possono rendere più piccolo il gruppo fondamentale. C'è spazio per questo dalla dimensione 4 in poi.

::: proposition prop:cobd-simply-connected (Uccidi il gruppo fondamentale) {lean="none: Mathlib has no surgery on manifolds"}
Sia $m \geq 4$. Ogni $m$-varietà chiusa orientata è cobordante in modo orientato a una [[simply-connected-space|semplicemente connessa]].
:::

::: proof
*Connessa.* Se $M = \emptyset$, prendi $S^m$. Se $M$ ha due o più componenti, una chirurgia orientata con $\lambda = 1$ su un punto in ognuna di due componenti le unisce. Dopo un numero finito di passi $M$ è connessa.

*Un numero finito di generatori.* Per il @thm:mrse-cw $M$ è omotopicamente equivalente a un complesso CW connesso finito. Il gruppo fondamentale del suo 1-scheletro è libero di rango finito, e si manda in modo suriettivo sul gruppo del complesso (@thm:svk-attach-cell, @prop:svk-higher-cells). Quindi esistono $g_1, \dots, g_r$ che generano $\pi_1(M)$.

*Una circonferenza incorporata.* Sia un laccio $\gamma \colon S^1 \to M$ che rappresenta $g_1$. Poiché $m \geq 3 = 2 \cdot 1 + 1$, il laccio è omotopo a un embedding $c \colon S^1 \to M$ con immagine $C$. Questa è la @prop:trnv-discs, la cui dimostrazione funziona per una circonferenza in dimensione $3$ o superiore, come dice il testo che la segue. L'omotopia può spostare il punto base. Quindi $c$ rappresenta un coniugato di $g_1$, dopo averlo unito al punto base con un cammino.

*Il suo fibrato normale è banale.* Prendi il pullback di $\nu_C$ su $[0, 1]$. Lì è banale, quindi deriva da $[0, 1] \times \mathbb{R}^{m-1}$ incollando gli estremi con una matrice $A \in \mathrm{GL}_{m-1}(\mathbb{R})$. Poiché $M$ e $S^1$ sono orientate, anche $\nu_C$ lo è, e $\det A > 0$. Le matrici a determinante positivo sono collegate con cammini. Un cammino da $A$ all'identità dà un riferimento di $\nu_C$. Quindi esiste un embedding $\varphi \colon S^1 \times D^{m-1} \to M$ con $\varphi(u, 0) = c(u)$, per il @thm:tubn-tubular.

*Effetto della chirurgia.* Sia $M_0 = M \setminus \varphi(S^1 \times \operatorname{int} D^{m-1})$. Allora
$$ M_\varphi = M_0 \cup (D^2 \times S^{m-2}) \quad \text{lungo }  T = S^1 \times S^{m-2} . $$
Il complementare $M \setminus C$ si può spingere in $M_0$ lungo i raggi del tubo. Poiché $C$ ha codimensione $m - 1 \geq 3$, per la @prop:trnv-complement $M_0$ è connesso e $\pi_1(M_0) \to \pi_1(M)$ è un isomorfismo.

Per $M_\varphi$ usiamo il teorema di van Kampen (@thm:svk-van-kampen), con i due pezzi ingranditi con collari aperti di $T$. Poiché $m - 2 \geq 2$, la sfera $S^{m-2}$ è semplicemente connessa. Quindi $D^2 \times S^{m-2}$ è semplicemente connessa, e $\pi_1(T) = \mathbb{Z}$ è generato da $t = [S^1 \times w]$. Perciò $\pi_1(M_\varphi)$ è il quoziente di $\pi_1(M_0)$ per il sottogruppo normale generato dall'immagine di $t$. In $\pi_1(M)$ questa immagine è un coniugato di $g_1$, perché $\varphi(S^1 \times w)$ è omotopo a $c$. Perciò $\pi_1(M_\varphi)$ è $\pi_1(M)$ modulo il sottogruppo normale di $g_1$. Le immagini di $g_2, \dots, g_r$ lo generano. La chirurgia ha $\lambda = 2$, quindi è orientata, e $M_\varphi$ è connessa. Dopo $r$ passi il gruppo è banale.
:::

Per $m = 4$ il primo caso è $M = S^1 \times S^3$ con la circonferenza $S^1 \times w$. Ciò che resta è $S^1 \times D^3$, e con $D^2 \times S^2$ dà il bordo di $D^2 \times D^3$. Quindi una chirurgia trasforma in $S^4$ la varietà $S^1 \times S^3$.

La dimostrazione usa $m \geq 4$ in due punti: la circonferenza deve avere codimensione almeno $3$, e $S^{m-2}$ deve essere semplicemente connessa. Per $m = 3$ il nuovo pezzo $D^2 \times S^1$ ha un gruppo fondamentale proprio, e una chirurgia può portare dentro tanto quanto ne porta via. Il passo successivo sarebbe uccidere l'omologia in dimensione 2 con chirurgie su sfere. In dimensione $2q$ un tentativo di questo tipo incontra un'ostruzione nella dimensione media. Per le $4k$-varietà una parte di essa è la segnatura della Sezione 8.6.

::: check chk:cobd-surgery
1. Una chirurgia con $\lambda = 1$ su due punti della stessa componente di una superficie orientata non è orientata. Quale superficie produce da $S^2$?
2. Quali chirurgie conducono da tre sfere $S^2$ all'insieme vuoto? Come appare il cobordismo?
3. Verifica l'@eq:cobd-surgery-euler per la chirurgia da $S^1 \times S^3$ a $S^4$.
:::
