---
title: Desargues e Pappo
source: content/G2-classical-geometry/08-projective-plane/05-rpp-desargues-pappus.md
source_hash: "5ff1c7de"
translator: agent
reviewed_by: ""
---

Due teoremi su punti e rette valgono in ogni piano $\mathbf{P}^2(F)$ ma non in ogni piano proiettivo. Dicono quali piani vengono da un campo.

Due triangoli $ABC$ e $A'B'C'$ sono in prospettiva da un punto $O$ quando le tre rette $AA'$, $BB'$, $CC'$ passano per $O$. Sono in prospettiva da una retta quando i tre punti
$$P = AB \cap A'B', \quad Q = AC \cap A'C', \quad R = BC \cap B'C'$$
stanno su una retta. Qui $AB \cap A'B'$ è il punto comune delle due rette. Un triangolo è formato da tre punti non allineati.

## Teorema di Desargues

::: theorem thm:rpp-desargues (Teorema di Desargues) {lean="none: the proof is long and is left to a later pass"}
Siano $ABC$ e $A'B'C'$ triangoli in $\mathbf{P}^2(F)$ in prospettiva da un punto $O$. Supponiamo che le rette $AA'$, $BB'$, $CC'$ siano distinte e che $O$ sia diverso dai sei vertici. Allora i triangoli sono in prospettiva da una retta.
:::

::: proof
Per prima cosa $AB \ne A'B'$, altrimenti $A$, $A'$, $B$, $B'$ starebbero su una retta e allora $AA' = BB'$. Quindi $P$ è ben definito, e lo sono anche $Q$ e $R$.

Sia $o$ un vettore per $O$, e $a$, $a'$ vettori per $A$, $A'$. Il punto $A'$ appartiene alla retta $OA$ ed è diverso da $O$ e da $A$, quindi $a' = \lambda a + \mu o$ con $\lambda, \mu \ne 0$. Sostituiamo $a$ con $(\lambda / \mu) a$ e $a'$ con $a' / \mu$. Questi vettori danno gli stessi punti, e ora $a' = a + o$. Allo stesso modo scegliamo $b$, $b'$, $c$, $c'$ con $b' = b + o$ e $c' = c + o$.

Allora $a - b = a' - b'$. Questo vettore sta nel sottospazio generato da $a$ e $b$, che è la retta $AB$, e in quello generato da $a'$ e $b'$, che è la retta $A'B'$. Non è $0$, poiché $A \ne B$. Quindi $P = [a - b]$, e allo stesso modo $Q = [a - c]$ e $R = [b - c]$. Ora
$$(a - c) - (a - b) = b - c,$$
quindi i tre vettori sono linearmente dipendenti, e $P$, $Q$, $R$ stanno su una retta per il @thm:rpp-collinear-det.
:::

La @fig:rpp-desargues mostra i dieci punti e le dieci rette della configurazione. Ognuno dei dieci punti appartiene a tre delle rette, e ogni retta contiene tre dei punti.

::: figure fig:rpp-desargues {fig=g2-rpp-desargues width=0.6}
Teorema di Desargues. I triangoli $ABC$ e $A'B'C'$ sono in prospettiva da $O$. Le coppie di lati corrispondenti si incontrano in $P$, $Q$ e $R$, e questi punti stanno su una retta, disegnata in colore.
:::

Il teorema ha una seconda dimostrazione che usa solo incidenza, con una dimensione in più. Lo spazio proiettivo $\mathbf{P}^3(F)$ ha come punti i sottospazi di dimensione $1$ di $F^4$, come rette quelli di dimensione $2$ e come piani quelli di dimensione $3$.

::: proposition prop:rpp-desargues-space (Desargues nello spazio) {lean="none: the proof is long and is left to a later pass"}
Siano $ABC$ e $A'B'C'$ triangoli in $\mathbf{P}^3(F)$ in prospettiva da un punto $O$, nelle condizioni del @thm:rpp-desargues. Se i piani $\pi$ di $ABC$ e $\pi'$ di $A'B'C'$ sono distinti, i triangoli sono in prospettiva da una retta, la retta $\pi \cap \pi'$.
:::

::: proof
Le rette $AA'$ e $BB'$ si incontrano in $O$, quindi generano un piano, che contiene $A$, $B$, $A'$, $B'$. Due rette distinte di un piano si incontrano, quindi $AB$ e $A'B'$ si incontrano in un punto $P$. Questo punto appartiene a $AB$, quindi a $\pi$, e a $A'B'$, quindi a $\pi'$. Allo stesso modo $Q$ e $R$ appartengono a $\pi \cap \pi'$. Due sottospazi distinti di dimensione $3$ di $F^4$ si intersecano in un sottospazio di dimensione $3 + 3 - 4 = 2$, che è una retta.
:::

Per dimostrare il teorema planare in questo modo, si solleva un triangolo fuori dal piano, si applica la proposizione e si proietta di nuovo. È l'@exr:rpp-desargues-lift. Il duale del teorema di Desargues è il suo inverso.

::: corollary cor:rpp-dual-desargues (Inverso del teorema di Desargues) {lean="none: the proof needs the theorem of Desargues, which this library has not stated yet"}
In $\mathbf{P}^2(F)$, se due triangoli sono in prospettiva da una retta, allora sono in prospettiva da un punto, nelle condizioni duali.
:::

::: proof
Un triangolo è formato da tre rette che non passano per uno stesso punto, insieme ai loro tre punti comuni. Quindi il duale di un triangolo è un triangolo. Il duale di «in prospettiva da un punto» è «in prospettiva da una retta», e viceversa. Quindi l'inverso è il duale del @thm:rpp-desargues. Il duale di $\mathbf{P}^2(F)$ è isomorfo a $\mathbf{P}^2(F)$, come mostra la @sec:rpp-duality, quindi il teorema duale vale in $\mathbf{P}^2(F)$.
:::

::: definition def:rpp-desarguesian (Piano desarguesiano)
Un piano proiettivo è un **piano desarguesiano** se l'enunciato del @thm:rpp-desargues vale in esso per ogni coppia di triangoli.
:::

::: lean def:rpp-desarguesian
:::

Chiamiamo l'enunciato del @thm:rpp-desargues **teorema di Desargues** anche quando ci chiediamo se vale in un altro piano. Il piano di Moulton dell'@ex:rpp-moulton-plane mostra che non segue dagli assiomi.

::: theorem thm:rpp-moulton (Il piano di Moulton non è desarguesiano) {lean="none: the statement uses the Moulton plane, which this library has not defined yet"}
Il piano di Moulton esteso è un piano proiettivo in cui il teorema di Desargues non vale. Quindi non è isomorfo a $\mathbf{P}^2(F)$ per nessun campo $F$.
:::

Non diamo la dimostrazione che il piano di Moulton è un piano affine [@moulton1902]. La @fig:rpp-moulton mostra una configurazione in cui non vale, e l'@exr:rpp-moulton-fails la verifica con numeri esatti. Al di sopra dell'asse $x$ le rette del piano di Moulton sono le rette ordinarie, quindi lì il teorema non può mancare. Perché manchi serve una coppia di lati con pendenza negativa che si incontrino sotto l'asse.

::: figure fig:rpp-moulton {fig=g2-rpp-moulton width=0.85}
Una configurazione di Desargues che non si chiude nel piano di Moulton. I triangoli sono in prospettiva da $O$. I lati con pendenza negativa si piegano sull'asse $x$. La retta di Moulton per $P$ e $Q$, tratteggiata, non passa per $R$.
:::

## Teorema di Pappo

Il secondo teorema ha due rette con tre punti ciascuna, e le unisce in modo incrociato, come nella @fig:rpp-pappus.

::: theorem thm:rpp-pappus (Teorema di Pappo) {lean="none: the proof is long and is left to a later pass"}
Siano $\ell \ne m$ rette di $\mathbf{P}^2(F)$ che si incontrano in $O$. Siano $A_1$, $A_2$, $A_3$ punti distinti di $\ell$, e $B_1$, $B_2$, $B_3$ punti distinti di $m$, tutti diversi da $O$. Per $i \ne j$ sia $C_{ij}$ il punto comune di $A_i B_j$ e $A_j B_i$. Allora $C_{12}$, $C_{13}$, $C_{23}$ stanno su una retta.
:::

::: proof
I vettori $a_1$, $b_1$, $o$ per $A_1$, $B_1$, $O$ sono linearmente indipendenti, poiché $B_1$ non appartiene alla retta $OA_1 = \ell$. Usiamo le coordinate rispetto a questa base. Allora $\ell$ è la retta $y = 0$ e $m$ è la retta $x = 0$. Ogni punto di $\ell$ diverso da $O$ è $A_i = [1 : 0 : s_i]$, e ogni punto di $m$ diverso da $O$ è $B_j = [0 : 1 : t_j]$. Gli $s_i$ sono distinti, e lo sono anche i $t_j$.

La retta $A_i B_j$ è $z = s_i x + t_j y$, poiché entrambi i punti soddisfano questa equazione. Per $i \ne j$ sia
$$c_{ij} = (t_i - t_j,\ s_i - s_j,\ s_i t_i - s_j t_j).$$
Non è $0$, poiché $s_i \ne s_j$. Appartiene ad $A_i B_j$, poiché
$$s_i (t_i - t_j) + t_j (s_i - s_j) = s_i t_i - s_j t_j,$$
e appartiene ad $A_j B_i$ con lo stesso calcolo con $i$ e $j$ scambiati. Le due rette sono distinte, quindi $C_{ij} = [c_{ij}]$. Ora $c_{23} = c_{13} - c_{12}$, quindi i tre vettori sono linearmente dipendenti e i punti stanno su una retta.
:::

::: figure fig:rpp-pappus {fig=g2-rpp-pappus width=0.8}
Teorema di Pappo. I punti $A_1$, $A_2$, $A_3$ stanno su una retta e $B_1$, $B_2$, $B_3$ su un'altra. I segmenti $A_i B_j$ e $A_j B_i$ si intersecano in tre punti, e questi stanno su una retta, disegnata in colore.
:::

Il calcolo ha usato $s_i t_j = t_j s_i$, nel mezzo dell'identità messa in evidenza. Chiamiamo l'enunciato del @thm:rpp-pappus **teorema di Pappo** anche in altri piani.

::: definition def:rpp-pappian (Piano pappiano)
Un piano proiettivo è pappiano se l'enunciato del @thm:rpp-pappus vale in esso per tutte le rette $\ell \ne m$ e per tutti i punti di quel tipo.
:::

::: lean def:rpp-pappian
:::

::: theorem thm:rpp-hessenberg (Teorema di Hessenberg) {lean="none: the proof is long and is left to a later pass"}
Ogni piano proiettivo pappiano è desarguesiano.
:::

Gerhard Hessenberg lo dimostrò nel 1905 usando solo l'incidenza [@hessenberg1905]. Non diamo la dimostrazione. L'inverso non vale, e il motivo sta nelle coordinate.

## Coordinate che non commutano

La costruzione di $\mathbf{P}^2(F)$ richiede meno di un campo. Un anello a divisione è un anello in cui $1 \ne 0$ e ogni elemento non nullo ha un inverso, mentre il prodotto non deve essere commutativo. I quaternioni sono le espressioni $a + bi + cj + dk$ con $a$, $b$, $c$, $d$ reali, moltiplicati secondo le regole
$$i^2 = j^2 = k^2 = -1, \quad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik.$$
Formano un anello a divisione in cui $ij \ne ji$.

Per un anello a divisione $D$, il piano $\mathbf{P}^2(D)$ ha come punti gli insiemi $\{ v\lambda : \lambda \in D \}$ per le colonne non nulle $v$ di $D^3$, con lo scalare a destra. Le sue rette sono gli insiemi di punti $[x : y : z]$ con $ax + by + cz = 0$, per una riga non nulla $(a, b, c)$, con i coefficienti a sinistra. L'algebra lineare funziona su $D$ come su un campo se gli scalari stanno sempre da una parte, e P1, P2 e P3 valgono. Lo diamo per buono. La dimostrazione del @thm:rpp-desargues non scambia mai due fattori, quindi $\mathbf{P}^2(D)$ è desarguesiano. Nella carta $z = 1$ le rette sono $x = k$ e $y = mx + k$, con $m$ a sinistra di $x$.

::: theorem thm:rpp-pappus-commutative (Pappo e commutatività) {lean="none: the proof is long and is left to a later pass"}
Sia $D$ un anello a divisione. Il teorema di Pappo vale in $\mathbf{P}^2(D)$ se e solo se $D$ è commutativo.
:::

::: proof
Se $D$ è commutativo, è un campo, e il @thm:rpp-pappus si applica. Ora siano $a, c \in D$ con $ac \ne ca$. Allora $a$ e $c$ non sono $0$ né $1$, e $a \ne c$. Nella carta $z = 1$ prendiamo la retta $\ell$ come asse $x$ e $m$ come asse $y$, con
$$A_1 = (1, 0),\ A_2 = (a, 0),\ A_3 = (c, 0), \qquad B_1 = (0, 1),\ B_2 = (0, a^{-1}),\ B_3 = (0, c^{-1}).$$
Per $p, q \ne 0$ la retta per $(p, 0)$ e $(0, q)$ è $y = -qp^{-1}x + q$. La sua pendenza è $-qp^{-1}$, e passa per il punto $[1 : -qp^{-1} : 0]$ della retta $z = 0$.

Le rette $A_1 B_2$ e $A_2 B_1$ hanno entrambe pendenza $-a^{-1}$, quindi $C_{12} = [1 : -a^{-1} : 0]$. Allo stesso modo $C_{13} = [1 : -c^{-1} : 0]$. Questi sono due punti distinti della retta $z = 0$, quindi la retta per essi è $z = 0$. Le rette $A_2 B_3$ e $A_3 B_2$ hanno pendenze $-c^{-1}a^{-1} = -(ac)^{-1}$ e $-a^{-1}c^{-1} = -(ca)^{-1}$. Sono diverse, quindi le due rette si incontrano nella carta, e $C_{23}$ non appartiene a $z = 0$. Il teorema di Pappo non vale.
:::

Sui quaternioni prendi $a = i$ e $c = j$. Quindi $\mathbf{P}^2$ dei quaternioni è un piano desarguesiano che non è pappiano.

::: remark rem:rpp-coordinatization (Piani da anelli a divisione)
È vero di più. Ogni piano desarguesiano è isomorfo a $\mathbf{P}^2(D)$ per un anello a divisione $D$ [@hilbert1902]. Quindi per il @thm:rpp-hessenberg e il @thm:rpp-pappus-commutative, i piani pappiani sono i piani $\mathbf{P}^2(F)$ su campi. Joseph Wedderburn dimostrò nel 1905 che ogni anello a divisione finito è commutativo [@wedderburn1905]. Quindi in un piano finito il teorema di Desargues implica il teorema di Pappo, e i piani desarguesiani finiti sono i piani $\mathbf{P}^2(\mathbb{F}_q)$.
:::

::: check chk:rpp-desargues-pappus
1. Quanti punti e quante rette ha la configurazione del teorema di Desargues, contando $O$ e la retta $PQR$?
2. Nella dimostrazione del @thm:rpp-desargues, sia $o = (0, 0, 1)$, $a = (1, 0, 1)$ e $b = (0, 1, 1)$. Trova il punto $P$.
3. In $\mathbf{P}^2$ dei quaternioni, trova le pendenze delle rette $A_2 B_3$ e $A_3 B_2$ della dimostrazione del @thm:rpp-pappus-commutative per $a = i$ e $c = j$.
:::
