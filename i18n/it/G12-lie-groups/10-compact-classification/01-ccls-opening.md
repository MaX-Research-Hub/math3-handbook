---
title: Quattro gruppi con una sola algebra di Lie
source: content/G12-lie-groups/10-compact-classification/01-ccls-opening.md
source_hash: "8d45435e"
translator: agent
reviewed_by: ""
---

Sia $G_0 = SU(2) \times SU(2)$ con il toro massimale $T_0$ delle coppie $(d(s), d(t))$, dove $d(t) = \operatorname{diag}(e^{it}, e^{-it})$. Il centro è $\{(\pm1, \pm1)\}$, isomorfo a $\mathbb{Z}/2 \times \mathbb{Z}/2$. I suoi sottogruppi sono quello banale, tre di ordine $2$ e tutto il centro. Un gruppo connesso con algebra di Lie $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ è $G_0/\Gamma$ con un sottogruppo centrale discreto $\Gamma$, perché $G_0$ è semplicemente connesso (per il @thm:lcor-universal-cover-group). Quindi $\Gamma$ è uno dei cinque.

::: proposition prop:ccls-four-groups (I gruppi con algebra $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
Ogni gruppo di Lie connesso con algebra di Lie isomorfa a $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ è isomorfo esattamente a uno tra
$$ SU(2) \times SU(2) , \quad SO(3) \times SU(2) , \quad SO(4) , \quad SO(3) \times SO(3) . $$
:::

::: proof
Per il @cor:lcor-equivalence i gruppi $G_0/\Gamma$ e $G_0/\Gamma'$ sono isomorfi esattamente quando un automorfismo di $G_0$ manda $\Gamma$ in $\Gamma'$. I due fattori $\mathfrak{su}(2)$ sono gli unici ideali semplici dell'algebra di Lie (@thm:kill-simple-ideals). Quindi un automorfismo di $G_0$ conserva i due fattori $SU(2)$ oppure li scambia. Nel primo caso fissa ogni elemento del centro, perché ogni fattore ha un solo elemento $-1$ di ordine $2$. Nel secondo caso scambia $(-1, 1)$ con $(1, -1)$ e fissa $(-1, -1)$. Lo scambio $(a, b) \mapsto (b, a)$ è del secondo tipo. Quindi gli unici due dei cinque sottogruppi che un automorfismo scambia sono quelli con generatori $(-1, 1)$ e $(1, -1)$.

I quozienti per questi due sono $SO(3) \times SU(2)$ e $SU(2) \times SO(3)$. Il quoziente per tutto il centro è $SO(3) \times SO(3)$. E il quoziente per $(-1, -1)$ è $SO(4)$ per il @thm:lcor-low-rank.
:::

## Gli stessi gruppi come reticoli

Scriviamo un punto di $i\mathfrak{t}$ come $(x, y)$, per la coppia di matrici $\operatorname{diag}(x, -x)$ e $\operatorname{diag}(y, -y)$. Per un quoziente $G = G_0/\Gamma$ l'algebra di Lie e lo spazio $i\mathfrak{t}$ restano gli stessi. Ma il [[cocharacter-lattice|reticolo dei cocaratteri]] $X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \}$ della @def:wint-cocharacter-lattice cambia, perché più elementi $\exp(2\pi iH)$ diventano $e$ in $G$. In $G_0$ si ha $\exp(2\pi iH) = (d(2\pi x), d(2\pi y))$. Questo è $(\pm1, \pm1)$ esattamente quando $x, y \in \tfrac{1}{2}\mathbb{Z}$. Così ottieni la @fig:ccls-lattices e questa tabella.

| Gruppo | $X_*(T)$ | $\pi_1(G)$ | Ordine di $Z(G)$ |
|---|---|---|---|
| $SU(2) \times SU(2)$ | $\mathbb{Z}^2$ | $0$ | $4$ |
| $SO(3) \times SU(2)$ | $\tfrac{1}{2}\mathbb{Z} \times \mathbb{Z}$ | $\mathbb{Z}/2$ | $2$ |
| $SO(4)$ | $\mathbb{Z}^2 \cup \big((\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2\big)$ | $\mathbb{Z}/2$ | $2$ |
| $SO(3) \times SO(3)$ | $\tfrac{1}{2}\mathbb{Z} \times \tfrac{1}{2}\mathbb{Z}$ | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $1$ |

::: figure fig:ccls-lattices {fig=g12-ccls-lattices width=1.0}
I reticoli dei cocaratteri di tre gruppi con algebra $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$. Le frecce sono le coradici $(\pm1, 0)$ e $(0, \pm1)$, che sono le stesse in tutti e tre i casi. I punti pieni sono le somme di coradici. I punti vuoti sono gli altri punti del reticolo.
:::

Le coradici di $G_0$ sono $(\pm1, 0)$ e $(0, \pm1)$, e anche queste non cambiano: il @thm:mtor-su2-root le determina dall'algebra di Lie. Generano il reticolo $\mathbb{Z}^2$. Quindi in ogni riga della tabella
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee , $$ {#eq:ccls-first-pi1}
dove $\mathbb{Z}\Phi^\vee$ è il reticolo generato dalle coradici. Nella Sezione 10.3 questo diventa un teorema per tutti i gruppi compatti connessi.

La tabella mostra anche come distinguere $SO(4)$ da $SO(3) \times SU(2)$. In tutti e due i casi $X_*(T)$ è formato da $\mathbb{Z}\Phi^\vee$ e da un'altra classe modulo $\mathbb{Z}\Phi^\vee$. Per $SO(3) \times SU(2)$ la nuova classe contiene la metà di una coradice. Per $SO(4)$ no. Quindi serve il reticolo insieme alla posizione delle coradici al suo interno.

::: pitfall pit:ccls-same-invariants (Gruppi con gli stessi invarianti)
Due gruppi compatti connessi possono avere algebre di Lie isomorfe, centri isomorfi e gruppi fondamentali isomorfi, e tuttavia essere diversi. Un esempio è la coppia $SO(4)$ e $SO(3) \times SU(2)$.
:::

::: check chk:ccls-opening
1. Quale dei quattro gruppi è il quoziente di $SU(2) \times SU(2)$ per il sottogruppo generato da $(1, -1)$?
2. Trova un elemento di $X_*(T)$ per $SO(4)$ che non sia una somma di coradici.
3. Il punto $(\tfrac{1}{2}, 0)$ sta nel reticolo di $SO(3) \times SU(2)$. Quale elemento di $SU(2) \times SU(2)$ è $\exp(2\pi iH)$ per questo $H$?
:::
