---
title: Gruppi finiti di isometrie
source: content/G2-classical-geometry/03-space-isometries/06-isp-finite-o3.md
source_hash: "606a4435"
translator: agent
reviewed_by: ""
---

Il gruppo completo di simmetrie di un cubo ha $48$ elementi, il doppio delle $24$ rotazioni, e contiene riflessioni e la simmetria centrale $-I$. In questa sezione determiniamo tutti i sottogruppi finiti di $O(3)$. Ciascuno è costruito da uno o due dei gruppi di rotazioni del @thm:isp-finite-so3.

Un gruppo finito $G$ di isometrie dello spazio fissa un punto. Il baricentro di un'orbita $\{g(x) : g \in G\}$ è fisso, poiché ogni $g$ permuta l'orbita e un'isometria è affine. Portiamo questo punto in $0$. Allora $G$ è un sottogruppo di $O(3)$.

::: lemma lem:isp-index-two (La parte diretta)
Sia $G$ un sottogruppo di $O(3)$ e sia $H = G \cap SO(3)$. Allora $H = G$, oppure $H$ ha indice $2$ in $G$.
:::

::: proof
Il determinante è un omomorfismo $G \to \{1, -1\}$ con nucleo $H$. La sua immagine ha uno o due elementi, quindi $[G : H]$ vale $1$ oppure $2$.
:::

::: lean lem:isp-index-two
:::

La simmetria centrale $-I$ commuta con ogni matrice e ha determinante $-1$. Determina la struttura di $G$.

::: theorem thm:isp-finite-o3 (Sottogruppi finiti di O(3)) {lean="none: the proof is long and is left to a later pass"}
Sia $G$ un sottogruppo finito di $O(3)$ e sia $H = G \cap SO(3)$. Allora vale esattamente una di queste condizioni.

1. $G = H$, un sottogruppo finito di $SO(3)$.
2. $-I$ appartiene a $G$, e $G = H \cup (-H)$, che è isomorfo a $H \times \{\pm 1\}$.
3. $-I$ non appartiene a $G$ e $G \ne H$. Allora $K = H \cup (-(G \setminus H))$ è un sottogruppo finito di $SO(3)$ in cui $H$ ha indice $2$, e $G = H \cup (-(K \setminus H))$.

Viceversa, per ogni $H$ finito in $SO(3)$, e per ogni $K$ finito in $SO(3)$ con un sottogruppo $H$ di indice $2$, gli insiemi nei punti 2 e 3 sono gruppi.
:::

::: proof
Sia $G \ne H$. Se $-I$ appartiene a $G$, gli elementi opposti di $G$ sono $-h$ con $h$ in $H$, poiché $-g$ è diretto per $g$ opposto. Quindi $G = H \cup (-H)$. L'applicazione $(h, \varepsilon) \mapsto \varepsilon h$ da $H \times \{\pm 1\}$ è un omomorfismo, poiché $-I$ commuta con ogni matrice, ed è una biiezione.

Se $-I$ non appartiene a $G$, poniamo $\pi(g) = (\det g)\, g$. Questa applicazione è un omomorfismo $G \to SO(3)$, poiché $\det(gh) = \det g \det h$ e gli scalari commutano con le matrici. Il suo nucleo è formato dai $g$ tali che $(\det g) g = I$, cioè $g = I$, oppure $g = -I$, che non appartiene a $G$. Quindi $\pi$ è iniettiva e la sua immagine è $K$. Allora $K \cong G$, e $H = \pi(H)$ ha indice $2$ in $K$. Un elemento opposto $g$ in $G$ è $-\pi(g)$ con $\pi(g)$ in $K \setminus H$.

Per il viceversa, $H \cup (-H)$ è chiuso rispetto ai prodotti, poiché $-I$ commuta con ogni matrice. Nel caso 3, l'applicazione $k \mapsto k$ su $H$ e $k \mapsto -k$ su $K \setminus H$ è l'omomorfismo $k \mapsto \chi(k)\, k$, dove $\chi$ è l'omomorfismo $K \to K/H \cong \{\pm 1\}$. La sua immagine è $H \cup (-(K \setminus H))$, che è quindi un gruppo.
:::

Indichiamo con $M(K, H)$ il gruppo del caso 3, il **gruppo misto** di $H$ in $K$. Le coppie $(K, H)$ con $H$ di indice $2$ vengono dal @thm:isp-finite-so3. I gruppi $C_{2n}$, $D_n$ e $D_{2n}$ hanno rispettivamente i sottogruppi $C_n$, $C_n$ e $D_n$ di indice $2$. Il gruppo ottaedrico $\mathcal{O} \cong S_4$ ha $\mathcal{T} \cong A_4$. I gruppi $\mathcal{T}$ e $\mathcal{I}$ non hanno sottogruppi di indice $2$. Un sottogruppo di indice $2$ in $A_4$ avrebbe ordine $6$, e $A_4$ non ne ha nessuno. Il gruppo $A_5$ è semplice. Quindi i sottogruppi finiti di $O(3)$ rientrano in questi tipi, a meno di coniugio.

| Tipo | Tipi |
|---|---|
| rotazioni | $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$, $\mathcal{I}$ |
| con $-I$ | $C_n \times \{\pm I\}$, $D_n \times \{\pm I\}$, $\mathcal{T} \times \{\pm I\}$, $\mathcal{O} \times \{\pm I\}$, $\mathcal{I} \times \{\pm I\}$ |
| misti | $M(C_{2n}, C_n)$, $M(D_n, C_n)$, $M(D_{2n}, D_n)$, $M(\mathcal{O}, \mathcal{T})$ |

Sono $7$ famiglie con un parametro $n$ e altri $7$ gruppi, e per $n$ piccolo alcuni tipi coincidono. I chimici e i cristallografi li chiamano gruppi puntuali. In un cristallo possono comparire solo $n = 1, 2, 3, 4, 6$, come mostra il Capitolo 4 per il piano, e Hermann Weyl spiega come questi gruppi compaiono nei cristalli [@weyl1952].

::: example ex:isp-full-tetrahedral
Sia $\mathcal{T}_d$ il gruppo completo di simmetrie del tetraedro con vertici $v_1, \ldots, v_4$ del @thm:isp-tetrahedral. Il tetraedro non è mandato in sé da $-I$, poiché $-v_1 = (-1, -1, -1)$ non è un vertice. La riflessione $\sigma$ nel piano $x = y$ fissa $v_1$ e $v_4$ e scambia $v_2$ e $v_3$, quindi $\mathcal{T}_d \ne \mathcal{T}$ e $\mathcal{T}_d$ è di tipo misto. In coordinate $\sigma(x, y, z) = (y, x, z)$, quindi $-\sigma(x, y, z) = (-y, -x, -z)$. Questa è la rotazione di $180°$ attorno alla retta per $(1, -1, 0)$, un elemento di $\mathcal{O} \setminus \mathcal{T}$. Perciò $K = \mathcal{O}$, e $\mathcal{T}_d = M(\mathcal{O}, \mathcal{T})$, con $24$ elementi.

Il gruppo $\mathcal{T}_d$ agisce sui quattro vertici, fedelmente come prima. Le riflessioni rispetto ai sei piani per uno spigolo e il punto medio dello spigolo opposto danno le sei trasposizioni, e queste generano $S_4$. Quindi $\mathcal{T}_d \cong S_4$. Il gruppo astratto $S_4$ compare due volte tra i gruppi puntuali, come $\mathcal{O}$ e come $\mathcal{T}_d$, e i due agiscono sullo spazio in modi diversi. In $\mathcal{O}$ nessun elemento di ordine $2$ fissa un piano, mentre in $\mathcal{T}_d$ sei lo fissano.
:::

::: check chk:isp-finite-o3
1. Di che tipo è il gruppo $\{I, -I\}$?
2. Il gruppo di una scatola con tre spigoli diversi contiene $-I$. Di che tipo è, e qual è il suo ordine?
3. Perché $\mathcal{I} \times \{\pm I\}$ non è isomorfo a $S_5$? (Suggerimento: trova il suo centro.)
:::
