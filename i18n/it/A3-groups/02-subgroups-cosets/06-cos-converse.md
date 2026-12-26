---
title: Il viceversa non vale
source: content/A3-groups/02-subgroups-cosets/06-cos-converse.md
source_hash: "5e190242"
translator: agent
reviewed_by: ""
---

Il teorema di Lagrange afferma che l'ordine di un sottogruppo divide l'ordine del gruppo. Ogni divisore di $|G|$ si realizza come ordine di un sottogruppo? Per i gruppi ciclici sì, per il @thm:cos-cyclic-subgroups. In questa sezione troviamo un gruppo di ordine 12 che non ha alcun sottogruppo di ordine 6. Il gruppo è l'insieme delle rotazioni di un tetraedro regolare.

## Le rotazioni di un tetraedro

Numeriamo i vertici di un tetraedro regolare 1, 2, 3, 4. Una rotazione che manda il tetraedro su sé stesso permuta i vertici. La permutazione determina la rotazione, poiché un'applicazione dello spazio che conserva le distanze è determinata dalle immagini di quattro punti non complanari, come mostra il @lem:grp-three-points per tre punti nel piano. Esistono tre tipi di tali rotazioni.

1. L'identità $e$.
2. Le rotazioni di $120$ e $240$ gradi attorno all'asse per un vertice e il centro della faccia opposta. Ciascuna fissa quel vertice e permuta in un ciclo gli altri tre. Ci sono quattro assi e due rotazioni per ciascun asse, quindi otto rotazioni, gli otto cicli di lunghezza 3 in $S_4$, come $(1\ 2\ 3)$ e $(1\ 3\ 2)$.
3. Le rotazioni di 180 gradi attorno all'asse per i punti medi di due spigoli opposti. La rotazione di 180 gradi attorno alla retta per i punti medi degli spigoli $12$ e $34$ scambia $1$ con $2$ e $3$ con $4$. Ci sono tre coppie di spigoli opposti, quindi tre rotazioni di 180 gradi: $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$ e $(1\ 4)(2\ 3)$.

Queste danno 12 rotazioni, e non ce ne sono altre. Una rotazione $\rho$ del tetraedro manda il vertice $1$ in qualche vertice $v$. Una rotazione $\sigma$ dell'elenco manda $v$ di nuovo in $1$. Allora $\sigma\rho$ fissa il vertice $1$ e il centro, quindi è una rotazione attorno all'asse che passa per questi due punti, che permuta gli altri tre vertici tra loro di $0$, $120$ o $240$ gradi. Quindi $\sigma\rho$ è nell'elenco, e così anche $\rho = \sigma^{-1}(\sigma\rho)$, poiché i prodotti e gli inversi delle rotazioni del tetraedro sono ancora sue rotazioni.

Indichiamo con $A_4$ questo gruppo di 12 permutazioni. Il Capitolo 6 lo incontra di nuovo come gruppo alternato, il gruppo delle permutazioni pari di quattro punti. Il pacchetto `subgroups` lo costruisce come $\langle (1\ 2\ 3), (1\ 2)(3\ 4) \rangle$ e trova gli stessi 12 elementi.

## Nessun sottogruppo di ordine 6

Gli ordini degli elementi di $A_4$ sono 1, 3 (otto elementi) e 2 (tre elementi). Un sottogruppo di ordine 6 avrebbe indice 2. I sottogruppi di indice 2 hanno una proprietà speciale.

::: lemma lem:cos-index-two-squares (I quadrati stanno in un sottogruppo di indice 2)
Se $[G : H] = 2$, allora $g^2 \in H$ per ogni $g$ in $G$.
:::

::: proof
Se $g \in H$, allora $g^2 \in H$. Sia $g \notin H$. Le due classi laterali sinistre sono $H$ e $gH$, e $gH$ è l'insieme degli elementi fuori da $H$. Supponiamo che $g^2 \notin H$. Allora $g^2 \in gH$, quindi $g^2 = gh$ per un qualche $h$ in $H$, e cancellando $g$ si ottiene $g = h \in H$, una contraddizione. Quindi $g^2 \in H$.
:::

::: proposition prop:cos-a4-no-six ($A_4$ non ha un sottogruppo di ordine 6)
Il gruppo $A_4$ di ordine 12 non ha alcun sottogruppo di ordine 6.
:::

::: proof
Sia $H$ un sottogruppo di ordine 6. Per il @thm:cos-lagrange il suo indice è $12/6 = 2$. Sia $c$ uno degli otto cicli di lunghezza 3. Poiché $c^3 = e$, si ha $c = c^4 = (c^2)^2$, un quadrato, quindi $c \in H$ per il @lem:cos-index-two-squares. Allora $H$ contiene tutti gli otto cicli di lunghezza 3, che sono più dei suoi 6 elementi. Quindi un tale $H$ non esiste.
:::

L'@exr:cos-a4-second-proof dà una seconda dimostrazione, tramite gli ordini degli elementi. L'@alg:cos-all-subgroups elenca i sottogruppi di $A_4$. Esiste un sottogruppo di ordine 1, tre di ordine 2, quattro di ordine 3, uno di ordine 4 e $A_4$ stesso, ma nessuno di ordine 6. Tra i divisori di 12 che si realizzano come ordini di sottogruppi ci sono tutte le potenze di primi 2, 4 e 3 che dividono 12. Il Capitolo 5 dimostra che ciò accade sempre: un gruppo il cui ordine è divisibile per $p^k$, con $p$ primo, ha un sottogruppo di ordine $p^k$.

## La legge della torre

Gli indici si moltiplicano lungo una catena di sottogruppi.

::: proposition prop:cos-index-tower (La legge della torre)
Siano $K \le H \le G$, con $[G : H]$ e $[H : K]$ finiti. Allora $[G : K] = [G : H] \cdot [H : K]$.
:::

::: proof
Siano $g_1, \dots, g_m$ un sistema di rappresentanti delle classi laterali sinistre di $H$ in $G$, e $h_1, \dots, h_n$ un sistema di rappresentanti delle classi laterali sinistre di $K$ in $H$. Dimostriamo che i $mn$ elementi $g_i h_j$ rappresentano le classi laterali sinistre di $K$ in $G$, ciascuna esattamente una volta.

Ogni classe laterale è raggiunta. Sia $x \in G$. Allora $x \in g_i H$ per un certo $i$, quindi $x = g_i h$ con $h \in H$. A sua volta $h \in h_j K$ per un certo $j$, quindi $x \in g_i h_j K$.

Nessuna classe laterale è raggiunta due volte. Sia $g_i h_j K = g_{i'} h_{j'} K$. Allora $g_i h_j = g_{i'} h_{j'} k$ per un qualche $k$ in $K$. Il membro di destra sta in $g_{i'} H$ e quello di sinistra in $g_i H$, poiché $h_j$ e $h_{j'} k$ stanno in $H$. Quindi $g_i H = g_{i'} H$ e $i = i'$. Cancellando $g_i$ si ottiene $h_j = h_{j'} k$, quindi $h_j K = h_{j'} K$ e $j = j'$.
:::

Per $G$ finito la legge segue anche dal teorema di Lagrange: $|G|/|K| = (|G|/|H|)(|H|/|K|)$. La dimostrazione qui sopra non richiede che $G$ sia finito. Per esempio $[\mathbb{Z} : 12\mathbb{Z}] = [\mathbb{Z} : 4\mathbb{Z}] \cdot [4\mathbb{Z} : 12\mathbb{Z}] = 4 \cdot 3$.

::: check chk:cos-converse
1. Quali delle 12 rotazioni del tetraedro fissano il vertice 4? Quali permutazioni di $\{1, 2, 3\}$ corrispondono?
2. $D_4$ possiede un sottogruppo di ogni ordine che divide 8?
3. Trova $[\mathbb{Z} : 6\mathbb{Z}]$, $[6\mathbb{Z} : 30\mathbb{Z}]$ e $[\mathbb{Z} : 30\mathbb{Z}]$.
:::
