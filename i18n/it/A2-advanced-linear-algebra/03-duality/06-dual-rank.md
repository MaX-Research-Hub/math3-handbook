---
title: Rango senza coordinate
source: content/A2-advanced-linear-algebra/03-duality/06-dual-rank.md
source_hash: "eff90837"
translator: agent
reviewed_by: ""
---

A1 ha dimostrato che lo spazio delle righe e lo spazio delle colonne di una matrice hanno la stessa dimensione (@thm:row-rank-column-rank). La dimostrazione contava i pivot nella forma a scala ridotta. L'enunciato riguarda $A$ e $A^{\mathsf T}$, e il @thm:dual-map-matrix dice che $A^{\mathsf T}$ è la matrice dell'applicazione duale. Quindi il teorema dovrebbe essere un enunciato su $T$ e $T'$. Questa sezione lo dimostra in quella forma, senza riduzione per righe.

## Il rango dell'applicazione duale

::: theorem thm:dual-map-rank (Un'applicazione e la sua duale hanno lo stesso rango)
Siano $V$ e $W$ a dimensione finita e sia $T \colon V \to W$ lineare. Allora
$$ \operatorname{im} T' = (\ker T)^0 \qquad \text{e} \qquad \operatorname{rank} T' = \operatorname{rank} T . $$ {#eq:dual-rank}
:::

::: proof
Per la @prop:dual-map-kernel, $\ker T' = (\operatorname{im} T)^0$. Per il teorema del rango per $T'$ e per il @thm:dual-annihilator-dimension per $\operatorname{im} T$ dentro $W$,
$$ \operatorname{rank} T' = \dim W^{*} - \dim (\operatorname{im} T)^0 = \dim W - (\dim W - \operatorname{rank} T) = \operatorname{rank} T . $$
Per l'immagine: se $\psi$ sta in $W^{*}$ e $v$ sta in $\ker T$, allora $T'(\psi)(v) = \psi(Tv) = 0$. Quindi $\operatorname{im} T' \subseteq (\ker T)^0$. Per il teorema del rango per $T$ e per l'@eq:dual-annihilator-dimension, $\dim (\ker T)^0 = \dim V - \dim \ker T = \operatorname{rank} T$. Questo è uguale a $\operatorname{rank} T'$, quindi i due sottospazi sono uguali.
:::

::: lean thm:dual-map-rank
:::

Ora applichiamo questo a una matrice. Sia $A$ una matrice $m \times n$ su un campo $F$ e sia $T \colon F^n \to F^m$ definita da $Tx = Ax$. Il rango di $T$ è la dimensione dello spazio delle colonne di $A$. Per il @thm:dual-map-matrix, la matrice di $T'$ nelle basi canoniche duali è $A^{\mathsf T}$, quindi il rango di $T'$ è la dimensione dello spazio delle colonne di $A^{\mathsf T}$, che è lo spazio delle righe di $A$.

::: corollary cor:dual-row-rank (Il rango delle righe è uguale al rango delle colonne)
Per ogni matrice $A$ su un campo, lo spazio delle righe e lo spazio delle colonne hanno la stessa dimensione.
:::

::: lean cor:dual-row-rank
:::

La dimostrazione non usa nessuna forma a scala e nessun pivot. Usa il fatto che un sottospazio e il suo annullatore hanno dimensioni complementari, e che $T'$ annulla esattamente i funzionali che si annullano sull'immagine di $T$. Il resto è il teorema del rango.

## Le righe sono funzionali

L'@eq:dual-rank dice anche quali funzionali sono combinazioni delle righe. La riga $i$ di $A$ è il funzionale $x \mapsto (Ax)_i$, che è $T'(e_i^{*})$ per il funzionale coordinata $i$-esimo $e_i^{*}$ su $F^m$. Quindi lo spazio delle righe di $A$, letto come spazio di funzionali, è l'immagine di $T'$. Il teorema dice che è $(\ker A)^0$: un funzionale è una combinazione delle righe esattamente quando è nullo sullo spazio nullo.

::: example ex:dual-rank-example (Una matrice di rango 1)
Sia
$$ A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \end{pmatrix} . $$
Lo spazio nullo è il piano $x + 2y + z = 0$ in $\mathbb{R}^3$, di dimensione 2. Il suo annullatore ha dimensione $3 - 2 = 1$ ed è generato dal funzionale $x + 2y + z$. Le righe $(1, 2, 1)$ e $(2, 4, 2)$ generano la stessa retta. Entrambi i ranghi sono 1.
:::

In $\mathbb{R}^n$, A1 diceva nel Capitolo 10 che lo spazio delle righe e lo spazio nullo sono complementi ortogonali l'uno dell'altro. La versione presentata qui non richiede prodotto scalare, quindi vale su ogni campo. Su $\mathbb{F}_2$ il complemento ortogonale può intersecare lo spazio stesso, come nel @pit:dual-annihilator-not-complement, ma l'enunciato sull'annullatore resta valido.

::: remark rem:dual-rank-infinite (Dimensione infinita)
La @prop:dual-map-kernel vale in qualsiasi dimensione. Ammessa l'esistenza di basi, vale anche $\operatorname{im} T' = (\ker T)^0$: un funzionale nullo su $\ker T$ si fattorizza attraverso $V/\ker T \cong \operatorname{im} T$, e un funzionale sul sottospazio $\operatorname{im} T$ si estende a $W$ estendendo una base. Il rango, un cardinale, richiede più cautela, ma noi non lo usiamo.
:::

::: check chk:dual-rank
1. Una matrice $4 \times 6$ ha spazio nullo di dimensione 3. Qual è la dimensione del suo spazio delle righe, e dello spazio nullo di $A^{\mathsf T}$?
2. Il funzionale $x - y$ è una combinazione delle righe di $\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$? Usa lo spazio nullo per decidere.
3. Sia $T \colon V \to W$ suriettiva, con $V$ e $W$ a dimensione finita. Quanto vale $\ker T'$?
:::
