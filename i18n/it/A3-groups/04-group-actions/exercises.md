---
title: Esercizi
source: content/A3-groups/04-group-actions/exercises.md
source_hash: "efb631d4"
translator: agent
reviewed_by: ""
---

::: exercise exr:act-orbits-examples {level=1}
Trova le orbite di ciascuna azione e lo stabilizzatore del punto dato. Verifica il teorema orbita-stabilizzatore quando il gruppo è finito.

1. Il gruppo ciclico generato da $g = (1\ 2\ 3)(4\ 5)$ in $S_6$, che agisce su $\{1, \dots, 6\}$; il punto 1.
2. Il gruppo delle rotazioni del piano attorno all'origine, che agisce su $\mathbb{R}^2$; il punto $(1, 0)$.
3. $\mathrm{GL}_2(\mathbb{R})$ che agisce su $\mathbb{R}^2$ tramite $A \cdot v = Av$; il punto $(1, 0)$.
4. $D_4$ che agisce sui quattro lati del quadrato; il lato superiore.
:::

::: exercise exr:act-classes-d4 {level=1}
In $D_4$, trova i centralizzatori $C_{D_4}(r)$, $C_{D_4}(r^2)$ e $C_{D_4}(s)$. Verifica che l'indice di ciascuno sia la dimensione della classe nell'@ex:act-classes.
:::

::: exercise exr:act-tetrahedron {level=1}
Trova l'ordine del gruppo delle rotazioni di un tetraedro regolare in tre modi: dall'azione sui 4 vertici, sulle 4 facce e sui 6 spigoli. Descrivi lo stabilizzatore in ogni caso.
:::

::: exercise exr:act-check-action {level=1}
Decidi quali regole definiscono un'azione del gruppo sull'insieme.

1. $G$ sull'insieme dei suoi sottoinsiemi, $g \cdot A = gA = \{ga : a \in A\}$.
2. $G$ su sé stesso, $g \cdot x = x g^{-1}$.
3. $(\mathbb{R}, +)$ su $\mathbb{R}^2$, $t \cdot (x, y) = (x + t, y)$.
4. $(\mathbb{R}, +)$ su $\mathbb{R}^2$, $t \cdot (x, y) = (x + ty, y)$.
5. $\mathbb{R}^{\times}$ su $\mathbb{R}$, $a \cdot x = a^2 x$. Questa azione è fedele?
:::

::: exercise exr:act-necklaces-count {level=2}
Usa l'@eq:act-necklaces per contare le collane di 5 grani in 3 colori e di 6 grani in 3 colori. Per la prima, verifica la risposta con l'argomento per i numeri primi dopo l'@ex:act-necklaces.
:::

::: exercise exr:act-cube-faces {level=2}
Usa il lemma di Burnside e le classi dell'@ex:act-cube-colourings.

1. In quanti modi si possono dipingere le facce di un cubo con sei colori diversi, un colore su ogni faccia, a meno di rotazioni?
2. In quanti modi si possono dipingere tre facce di rosso e tre di blu, a meno di rotazioni? Descrivi i motivi.
:::

::: exercise exr:act-normalizers-s4 {level=2}
In $S_4$, trova i normalizzatori di $\langle (1\ 2\ 3) \rangle$ e $\langle (1\ 2\ 3\ 4) \rangle$, e il centralizzatore di $(1\ 2)$. Usa la @prop:act-class-size per contare i coniugati di ciascuno dei tre sottogruppi $\langle (1\ 2\ 3) \rangle$, $\langle (1\ 2\ 3\ 4) \rangle$ e $\langle (1\ 2) \rangle$, e verifica i conti rispetto alla @fig:act-classes-s4.
:::

::: exercise exr:act-order-p-cubed {level=2}
Sia $G$ un gruppo di ordine $p^3$, con $p$ primo, non abeliano.

1. Dimostra che $|Z(G)| = p$.
2. Dimostra che $G/Z(G)$ è abeliano e non ciclico. Concludi che $G/Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$.
3. Verifica entrambe le affermazioni per $D_4$ e $Q_8$.
:::

::: exercise exr:act-heisenberg {level=2}
Sia $p$ un primo e sia $H$ il gruppo delle matrici
$$ \begin{pmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{pmatrix} , \qquad a, b, c \in \mathbb{Z}/p , $$
con la moltiplicazione.

1. Dimostra che $|H| = p^3$ e che $H$ non è abeliano.
2. Dimostra che il centro è formato dalle matrici con $a = b = 0$.
3. Dimostra che ogni classe fuori dal centro ha $p$ elementi, e scrivi l'equazione delle classi.
4. Per $p = 2$, confronta con l'equazione delle classi di $D_4$.
:::

::: exercise exr:act-cube-axes-s3 {level=2}
Le rotazioni di un cubo permutano i suoi tre assi delle facce, le rette per i centri di facce opposte. Ciò definisce un omomorfismo dal gruppo delle rotazioni a $S_3$.

1. Dimostra che l'omomorfismo è suriettivo.
2. Dimostra che il suo nucleo ha quattro elementi, ed elencali.
3. Leggi il risultato in $S_4$, con l'@ex:act-cube-s4: quale sottogruppo normale di $S_4$ è il nucleo, e quale quoziente è $S_3$?
:::

::: exercise exr:act-necklaces-compute {level=2 compute=true}
Usa il pacchetto dell'@alg:act-burnside.

1. Conta le collane di $n$ grani in 2 colori per $n \leq 12$ con `CountOrbits` e `Induced`, e confronta con l'@eq:act-necklaces.
2. Un braccialetto è una collana che si può anche girare, quindi il gruppo è $D_n$. Conta i braccialetti di 6 grani in 2 colori. Quali due collane della @fig:act-necklaces diventano un unico braccialetto?
:::

::: exercise exr:act-smallest-prime-proof {level=3}
Dimostra il @cor:act-smallest-prime-index. Sia $H$ di indice $p$, e sia $K$ il nucleo dell'azione di $G$ sulle $p$ classi laterali di $H$, come nella @prop:act-coset-action.

1. Dimostra che $[G : K] = p \, [H : K]$ e che $[G : K]$ divide $p!$.
2. Dimostra che $[H : K]$ divide $(p - 1)!$, e che ogni fattore primo di $[H : K]$ divide $|G|$.
3. Concludi che $[H : K] = 1$, quindi $H = K$ è normale.
:::

::: exercise exr:act-index-two-odd {level=3}
Sia $|G| = 2m$ con $m$ dispari.

1. Per il teorema di Cauchy $G$ ha un elemento $t$ di ordine 2. Dimostra che nell'azione di $G$ su sé stesso per moltiplicazione a sinistra, $t$ agisce come prodotto di $m$ trasposizioni disgiunte.
2. Usa il segno (@def:permutation-sign) per dimostrare che $G$ ha un sottogruppo normale di indice 2.
3. Concludi che nessun gruppo di ordine $2m$, con $m > 1$ dispari, è semplice, e verifica l'affermazione per $D_5$.
:::

::: exercise exr:act-cauchy-count {level=3}
Sia $p$ un primo che divide $|G|$. Usa la dimostrazione del @thm:act-cauchy per mostrare che il numero di elementi di ordine $p$ in $G$ è congruo a $-1$ modulo $p$. Poi mostra che il numero di sottogruppi di ordine $p$ è congruo a $1$ modulo $p$. Verifica entrambi i conti per $S_4$ e $p = 2, 3$.
:::

::: exercise exr:act-union-conjugates {level=3}
Sia $H$ un sottogruppo di un gruppo finito $G$ con $H \neq G$. Dimostra che l'unione dei coniugati $gHg^{-1}$ non è tutto $G$. Conta gli elementi dell'unione con la @prop:act-class-size.
:::

::: exercise exr:act-stabilizer-conjugate {level=3}
Sia $G$ un gruppo che agisce su $X$, sia $x \in X$ e $g \in G$.

1. Dimostra che $G_{g \cdot x} = g G_x g^{-1}$. Questa è il punto 2 della @prop:act-stabilizer-subgroup.
2. Dimostra che $X^{hgh^{-1}} = h \cdot X^g$, così che elementi coniugati hanno lo stesso numero di punti fissi.
3. Supponiamo che l'azione sia transitiva e sia $N$ il nucleo. Dimostra che $N$ è l'intersezione dei coniugati di $G_x$.
:::

::: exercise exr:act-polya {level=4 source=polya1937}
Sia $G$ un gruppo che agisce su un insieme finito $C$ di $n$ caselle. Per $g \in G$, sia $c_i(g)$ il numero di cicli di lunghezza $i$ di $g$ su $C$. L'indice ciclico di $G$ è il polinomio
$$ Z_G(x_1, \dots, x_n) = \frac{1}{|G|} \sum_{g \in G} x_1^{c_1(g)} x_2^{c_2(g)} \cdots x_n^{c_n(g)} . $$

1. Dimostra che il numero di colorazioni di $C$ in $k$ colori, a meno di $G$, è $Z_G(k, k, \dots, k)$.
2. Trova l'indice ciclico delle rotazioni di un cubo che agiscono sulle sue facce.
3. Sostituisci $x_i = r^i + b^i$ e trova il coefficiente di $r^3 b^3$. Confronta con l'@exr:act-cube-faces.
4. Dimostra che la sostituzione nel punto 3 conta le colorazioni con un dato numero di facce rosse, a meno di rotazioni. Applica il lemma di Burnside all'insieme delle colorazioni con esattamente $j$ facce rosse.
:::

::: exercise exr:act-commuting-probability {level=4 source=gustafson1973}
Scegli a caso, in modo indipendente e uniforme, due elementi $x$ e $y$ di un gruppo finito $G$. Sia $k$ il numero di classi di coniugio di $G$.

1. Dimostra che il numero di coppie con $xy = yx$ è $\sum_x |C_G(x)| = k \, |G|$. Usa il lemma di Burnside per l'azione di $G$ su sé stesso per coniugio.
2. Supponiamo che $G$ non sia abeliano. Dimostra che $|Z(G)| \leq |G|/4$, usando l'@exr:hom-center-cyclic-quotient.
3. Dimostra che $k \leq |Z(G)| + (|G| - |Z(G)|)/2$, e concludi che la probabilità che $x$ e $y$ commutino è al più $5/8$.
4. Dimostra che $D_4$ e $Q_8$ raggiungono il limite $5/8$, e trova la probabilità per $S_3$ e $S_4$.
:::
