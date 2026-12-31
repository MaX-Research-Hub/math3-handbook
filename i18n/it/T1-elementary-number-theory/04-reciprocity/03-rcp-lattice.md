---
title: La dimostrazione con i punti a coordinate intere
source: content/T1-elementary-number-theory/04-reciprocity/03-rcp-lattice.md
source_hash: "e5d70233"
translator: agent
reviewed_by: ""
---

Il lemma di Eisenstein scrive sia $\left(\frac{q}{p}\right)$ sia $\left(\frac{p}{q}\right)$ come segni che dipendono da un conteggio di punti a coordinate intere. I due conteggi riempiono un rettangolo, e questo dimostra la legge.

::: proposition prop:rcp-lattice-count (Due conteggi riempiono un rettangolo)
Siano $p$ e $q$ primi dispari distinti, $h = (p - 1)/2$ e $k = (q - 1)/2$. Allora
$$
\sum_{x=1}^{h} \left\lfloor \frac{qx}{p} \right\rfloor + \sum_{y=1}^{k} \left\lfloor \frac{py}{q} \right\rfloor = hk.
$$
:::

::: proof
Conta gli $hk$ punti a coordinate intere $(x, y)$ del rettangolo $1 \leq x \leq h$, $1 \leq y \leq k$. Nessuno sta sulla diagonale $py = qx$, poiché $p \mid qx$ darebbe $p \mid x$, mentre $0 < x < p$. Un punto sta sotto la diagonale quando $y < qx/p$. Per un $x$ fissato, questi sono i valori $y$ con $1 \leq y \leq \lfloor qx/p \rfloor$, e tutti appartengono al rettangolo, poiché $qx/p < q/2$ dà $\lfloor qx/p \rfloor \leq k$. Quindi la prima somma conta i punti sotto la diagonale. Allo stesso modo, scambiando i ruoli di $x$ e $y$, la seconda somma conta i punti sopra di essa.
:::

La @fig:rcp-lattice-counts mostra il conteggio per $p = 5$ e $q = 7$: 3 punti sotto, 3 sopra, e in totale $2 \cdot 3 = 6$.

::: figure fig:rcp-lattice-counts {fig=t1-rcp-lattice-counts width=0.5}
Il rettangolo per $p = 5$ e $q = 7$. La diagonale $5y = 7x$ separa i punti $(1, 1)$, $(2, 1)$, $(2, 2)$ sotto di essa da $(1, 2)$, $(1, 3)$, $(2, 3)$ sopra di essa. Tutti e due i conteggi valgono 3, quindi $\left(\frac{7}{5}\right) = \left(\frac{5}{7}\right) = -1$.
:::

## La dimostrazione

Ora possiamo dimostrare il @thm:rcp-reciprocity.

::: proof (Dimostrazione della reciprocità quadratica)
Siano $p$ e $q$ primi dispari distinti. Per il lemma di Eisenstein, $\left(\frac{q}{p}\right) = (-1)^{T_1}$ e $\left(\frac{p}{q}\right) = (-1)^{T_2}$, dove $T_1$ e $T_2$ sono le due somme della @prop:rcp-lattice-count. Quindi
$$
\left(\frac{q}{p}\right) \left(\frac{p}{q}\right) = (-1)^{T_1 + T_2} = (-1)^{hk} = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
:::

Tutta la dimostrazione ha tre passaggi: il lemma di Gauss (@thm:qres-gauss-lemma), il lemma di Eisenstein (@thm:rcp-eisenstein) e il conteggio nel rettangolo. Ogni passaggio usa solo resti e parità. La dimostrazione spiega il segno: è la parità del numero di punti di un rettangolo. Il rettangolo ha un numero dispari di punti esattamente quando tutti e due i suoi lati $h$ e $k$ sono dispari.

La terza dimostrazione di Gauss del 1808 contava nello stesso modo, ma senza la figura. Eisenstein disegnò i punti a coordinate intere nel 1844 [@eisenstein1844], in una nota di tre pagine, mentre era studente a Berlino.

::: check chk:rcp-lattice
1. Per $p = 3$ e $q = 7$, disegna il rettangolo e conta i punti sotto e sopra la diagonale.
2. Verifica la @prop:rcp-lattice-count per $p = 11$ e $q = 13$, e deduci $\left(\frac{11}{13}\right) \left(\frac{13}{11}\right)$.
:::
