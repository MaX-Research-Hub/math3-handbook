---
title: Il reticolo dei sottogruppi
source: content/A3-groups/02-subgroups-cosets/07-cos-lattice.md
source_hash: "db5de8fa"
translator: agent
reviewed_by: ""
---

I sottogruppi di un gruppo sono ordinati per inclusione, e un diagramma di quest'ordine mostra subito gran parte della struttura del gruppo. La @fig:cos-opening disegna i sottogruppi di $D_4$ in questo modo, e la @fig:cos-lattice-z12 quelli di $\mathbb{Z}/12$. In questa sezione diamo un nome al diagramma, lo calcoliamo con un programma e contiamo gli elementi di un prodotto $HK$ di due sottogruppi.

## Diagrammi di Hasse dei sottogruppi

::: definition def:cos-subgroup-lattice (Reticolo dei sottogruppi)
Il **reticolo dei sottogruppi** di un gruppo $G$ è l'insieme di tutti i sottogruppi di $G$, parzialmente ordinato per inclusione. Il suo diagramma è il diagramma di Hasse di quest'ordine (@def:hasse-diagram): un nodo per ogni sottogruppo, e un segmento ascendente da $H$ a $K$ quando $H < K$ e nessun sottogruppo sta strettamente in mezzo.
:::

Due sottogruppi $H$ e $K$ hanno in quest'ordine un estremo inferiore, l'intersezione $H \cap K$ (@prop:cos-intersection), e un estremo superiore, il sottogruppo $\langle H \cup K \rangle$ generato da entrambi. Un ordine parziale in cui ogni coppia di elementi ha tali estremi si chiama reticolo, il che spiega il nome. Disegniamo i sottogruppi dello stesso ordine sullo stesso livello, così il diagramma mostra anche il teorema di Lagrange: ogni livello è un divisore di $|G|$.

::: example ex:cos-lattices (Quattro reticoli)
1. In $\mathbb{Z}/12$ il reticolo è il reticolo dei divisori di 12, per il @thm:cos-cyclic-subgroups (@fig:cos-lattice-z12). L'estremo inferiore di $\langle 4 \rangle$ e $\langle 6 \rangle$ è $\langle 0 \rangle$, e il loro estremo superiore è $\langle 2 \rangle$: l'estremo inferiore di due divisori è il loro MCD e l'estremo superiore è il loro MCM.
2. $S_3$ ha sei sottogruppi: $\{e\}$, i tre sottogruppi $\langle (1\ 2) \rangle$, $\langle (1\ 3) \rangle$, $\langle (2\ 3) \rangle$ di ordine 2, le rotazioni $\langle (1\ 2\ 3) \rangle$ di ordine 3, e $S_3$. Due sottogruppi distinti qualsiasi di ordine 2 generano $S_3$.
3. $D_4$ ha dieci sottogruppi, disegnati nella @fig:cos-opening: cinque di ordine 2, tre di ordine 4, il gruppo banale e $D_4$.
4. $Q_8$ ha sei sottogruppi (@fig:cos-q8-lattice). Il suo unico elemento di ordine 2 è $-1$, quindi $\{1, -1\}$ è il suo unico sottogruppo di ordine 2. Ciascuno tra $\langle i \rangle$, $\langle j \rangle$, $\langle k \rangle$ ha ordine 4 e contiene $-1$.
:::

::: figure fig:cos-q8-lattice {fig=a3-cos-q8-lattice width=0.6}
I sei sottogruppi del gruppo dei quaternioni $Q_8$. Ogni sottogruppo diverso da $\{1\}$ contiene $-1$.
:::

I reticoli di $D_4$ e $Q_8$ sono diversi, benché entrambi i gruppi abbiano ordine 8 e nessuno sia abeliano. Un isomorfismo manda sottogruppi in sottogruppi e conserva l'inclusione, quindi gruppi isomorfi hanno reticoli della stessa forma. Il reticolo è un invariante in più nel senso del Capitolo 1.

## Calcolo di tutti i sottogruppi

Per un gruppo piccolo un programma può elencare tutti i sottogruppi. Ogni sottogruppo $K$ è generato da un numero finito di elementi $g_1, \dots, g_m$, e lo si raggiunge lungo la catena
$$ \{e\} \le \langle g_1 \rangle \le \langle g_1, g_2 \rangle \le \dots \le \langle g_1, \dots, g_m \rangle = K , $$
in cui ogni passo aggiunge un elemento. Partiamo quindi da $\{e\}$, e da ogni sottogruppo $H$ già trovato formiamo $\langle H \cup \{g\} \rangle$ per ogni $g$ fuori da $H$, per l'@alg:cos-closure.

::: algorithm alg:cos-all-subgroups (Tutti i sottogruppi di un gruppo finito)
1. metti $\{e\}$ in un elenco $L$
2. per ogni sottogruppo $H$ di $L$, in ordine
3. | per ogni elemento $g$ di $G$ non in $H$
4. | | calcola $K = \langle H \cup \{g\} \rangle$ con l'@alg:cos-closure
5. | | se $K$ non è in $L$, aggiungilo in fondo a $L$
6. restituisci $L$
:::

```go file=examples/A3/subgroups/subgroups.go region=all
seen := map[string]bool{"0": true}
subs := [][]int{{0}}
for next := 0; next < len(subs); next++ {
    h := subs[next]
    for g := 0; g < n; g++ {
        if slices.Contains(h, g) {
            continue
        }
        k := Generated(t, append(slices.Clone(h), g))
        if !seen[Key(k)] {
            seen[Key(k)] = true
            subs = append(subs, k)
        }
    }
}
```

Il pacchetto identifica un sottogruppo con l'elenco ordinato dei suoi elementi, così due chiusure che danno lo stesso insieme vengono contate una volta. I suoi test verificano questi conti:

| Gruppo | Ordine | Sottogruppi | Ordini dei sottogruppi |
| --- | --- | --- | --- |
| $\mathbb{Z}/12$ | 12 | 6 | 1, 2, 3, 4, 6, 12 |
| $S_3$ | 6 | 6 | 1, 2, 2, 2, 3, 6 |
| $D_4$ | 8 | 10 | 1, cinque di ordine 2, tre di ordine 4, 8 |
| $Q_8$ | 8 | 6 | 1, 2, 4, 4, 4, 8 |
| $A_4$ | 12 | 10 | 1, tre di ordine 2, quattro di ordine 3, 4, 12 |

Il metodo è lento per gruppi grandi, poiché forma una chiusura per ogni coppia formata da un sottogruppo e un elemento. Per gruppi di ordine fino a poche centinaia è veloce. L'@exr:cos-subgroups-s4 lo esegue su $S_4$.

## Il prodotto di due sottogruppi

Per sottogruppi $H$ e $K$ di $G$, poniamo $HK = \{hk : h \in H, k \in K\}$.

::: proposition prop:cos-product-formula (La formula del prodotto)
Siano $H$ e $K$ sottogruppi finiti di un gruppo. Allora
$$ |HK| = \frac{|H| \, |K|}{|H \cap K|} . $$ {#eq:cos-product-formula}
:::

::: proof
L'insieme $HK$ è l'unione delle classi laterali sinistre $hK$ con $h$ in $H$. Ciascuna ha $|K|$ elementi, e due qualsiasi sono uguali o disgiunte. Per $h$, $h'$ in $H$ si ha $hK = h'K$ esattamente quando $h^{-1}h' \in K$, per la @prop:cos-cosets-partition. Poiché $h^{-1}h'$ sta sempre in $H$, questo accade esattamente quando $h^{-1}h' \in H \cap K$, cioè quando $h$ e $h'$ stanno nella stessa classe laterale sinistra di $H \cap K$ in $H$. Quindi il numero delle classi laterali distinte $hK$ è $[H : H \cap K] = |H|/|H \cap K|$, e $|HK| = |K| \cdot |H|/|H \cap K|$.
:::

L'insieme $HK$ può non essere un sottogruppo. In $S_3$ siano $H = \langle (1\ 2) \rangle$ e $K = \langle (1\ 3) \rangle$. Allora $H \cap K = \{e\}$, e la formula dà $|HK| = 2 \cdot 2/1 = 4$. Infatti $HK = \{e, (1\ 2), (1\ 3), (1\ 3\ 2)\}$. Poiché 4 non divide 6, $HK$ non è un sottogruppo. La formula dà anche una stima rapida: due sottogruppi di ordine 4 in un gruppo di ordine 8 hanno in comune almeno $4 \cdot 4/8 = 2$ elementi, come avviene per i tre sottogruppi di ordine 4 di $D_4$.

::: check chk:cos-lattice
1. Disegna il reticolo dei sottogruppi di $\mathbb{Z}/8$ e di $V_4$.
2. In $D_4$, qual è l'estremo superiore di $\langle s \rangle$ e $\langle r^2 s \rangle$? E di $\langle s \rangle$ e $\langle rs \rangle$?
3. In $\mathbb{Z}/12$, trova $|H + K|$ con $H = \langle 4 \rangle$ e $K = \langle 6 \rangle$ usando la formula del prodotto, ed elenca $H + K$.
:::
