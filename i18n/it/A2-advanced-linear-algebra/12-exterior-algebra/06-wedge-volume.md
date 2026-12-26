---
title: Volume e stella di Hodge
source: content/A2-advanced-linear-algebra/12-exterior-algebra/06-wedge-volume.md
source_hash: "dc8249b8"
translator: agent
reviewed_by: ""
---

In questa sezione $V$ è uno spazio reale con prodotto scalare di dimensione finita $n$, come in A1. Il prodotto scalare dei vettori induce un prodotto scalare sui $k$-vettori, e allora la lunghezza di $v_1 \wedge \dots \wedge v_k$ è il volume $k$-dimensionale del parallelepipedo sui $v_i$.

::: proposition prop:wedge-inner (Il prodotto scalare dei $k$-vettori) {lean="none: Mathlib has the bilinear form on exterior powers from a bilinear form, but not the orthonormal basis e_S for an inner product"}
Esiste un unico prodotto scalare su $\Lambda^k V$ tale che
$$ \langle u_1 \wedge \dots \wedge u_k , \, v_1 \wedge \dots \wedge v_k \rangle = \det \big[ \langle u_i, v_j \rangle \big]_{i, j = 1}^{k} $$ {#eq:wedge-inner}
per ogni $u_1, \dots, u_k, v_1, \dots, v_k \in V$. Se $e_1, \dots, e_n$ è una base ortonormale di $V$, allora gli $e_S$ formano una base ortonormale di $\Lambda^k V$.
:::

::: proof
Il membro di destra dell'@eq:wedge-inner è multilineare e alternante negli $u_i$, che riempiono le righe, e nei $v_j$, che riempiono le colonne. La proprietà universale, usata due volte come nella @prop:wedge-product-exists, dà esattamente una forma bilineare $B$ con questi valori. Per insiemi $S \ne T$, la matrice $[\langle e_{s_i}, e_{t_j} \rangle]$ ha una riga nulla, e per $S = T$ è l'identità. Quindi gli $e_S$ sono ortonormali rispetto a $B$, e $B$ è un prodotto scalare. L'@exr:wedge-inner-proof chiede i dettagli.
:::

Quindi la norma $|\alpha|$ di un $k$-vettore è la lunghezza della lista dei suoi coefficienti in una base ortonormale $e_S$.

::: theorem thm:wedge-gram-volume (Volume da un prodotto esterno) {lean="none: the proof needs the inner product of k-vectors and the Cauchy-Binet formula, which Mathlib does not have"}
Siano $v_1, \dots, v_k \in V$, sia $G = [\langle v_i, v_j \rangle]$ la loro matrice di Gram e sia $A$ la matrice $n \times k$ delle loro coordinate in una base ortonormale. Allora
$$ |v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_{S} \det(A_S)^2 , $$ {#eq:wedge-gram-volume}
dove $S$ varia tra i sottoinsiemi di $k$ elementi di $\{1, \dots, n\}$. Se i $v_i$ sono indipendenti, $|v_1 \wedge \dots \wedge v_k|$ è il volume $k$-dimensionale del parallelepipedo con spigoli $v_1, \dots, v_k$. Se sono dipendenti, tutti e tre i membri sono 0.
:::

::: proof
La prima uguaglianza è l'@eq:wedge-inner con $u_i = v_i$. Per la seconda, l'@eq:wedge-coords dà i coefficienti $\det(A_S)$ del prodotto esterno nella base ortonormale $e_S$ della @prop:wedge-inner, e la norma al quadrato è la somma dei loro quadrati. In coordinate $G = A^{\mathsf T} A$, quindi per $v_i$ indipendenti l'enunciato sul volume è la @prop:lsq-gram-determinant. Per $v_i$ dipendenti il prodotto esterno è 0 per il @thm:wedge-independence.
:::

La seconda uguaglianza è anche la formula di Cauchy-Binet @eq:wedge-cauchy-binet per $A^{\mathsf T} A$. A parole: il quadrato di un volume $k$-dimensionale è la somma dei quadrati dei volumi delle sue ombre sui piani coordinati $k$-dimensionali. Per $k = 1$ questo è il teorema di Pitagora, $|v|^2 = \sum_i v_i^2$, e per $k = 2$ è l'identità di Lagrange
$$ |u|^2 |v|^2 - \langle u, v \rangle^2 = \sum_{i < j} (u_i v_j - u_j v_i)^2 . $$ {#eq:wedge-lagrange}
Il membro di sinistra è $|u|^2 |v|^2 (1 - \cos^2 \theta) = (|u|\, |v| \sin \theta)^2$, dove $\theta$ è l'angolo tra $u$ e $v$, e questo è il quadrato della base per l'altezza, come nella @fig:wedge-gram.

::: figure fig:wedge-gram {fig=a2-wedge-gram width=0.55}
Il parallelogramma su $u = (2.2, 0)$ e $v = (0.9, 1.3)$, disegnato nel piano dei due vettori. La sua altezza rispetto a $u$ è $h = |v| \sin \theta = 1.3$, e la sua area è $|u|\, h = 2.86$. Il determinante di Gram è $|u|^2 |v|^2 - \langle u, v \rangle^2 = 4.84 \cdot 2.5 - 1.98^2 = 8.1796 = 2.86^2$.
:::

## Orientazione ed elemento di volume

La retta $\Lambda^n V$ privata dello 0 si divide in due semirette, e un'orientazione di $V$ è la scelta di una delle due. Una base ordinata è positiva se il suo prodotto esterno appartiene alla semiretta scelta. Per $\mathbb{R}^n$ scegliamo la semiretta della base canonica. Per la @prop:wedge-subspace un'altra base è positiva se e solo se il cambio di base ha determinante positivo.

Due basi ortonormali positive differiscono per una matrice ortogonale di determinante 1, quindi per la parte 1 della @prop:wedge-subspace hanno lo stesso prodotto esterno. Quindi uno spazio con prodotto scalare orientato ha un elemento
$$ \mathrm{vol} = e_1 \wedge \dots \wedge e_n , \quad e_1, \dots, e_n \text{ qualsiasi base ortonormale positiva} , $$
l'elemento di volume. Ha norma 1, e $v_1 \wedge \dots \wedge v_n$ è il volume con segno del parallelepipedo moltiplicato per $\mathrm{vol}$.

## La stella di Hodge

Per il @thm:wedge-basis, $\Lambda^k V$ e $\Lambda^{n - k} V$ hanno la stessa dimensione. Un prodotto scalare e un'orientazione danno un isomorfismo tra i due. Per un insieme $S \subseteq \{1, \dots, n\}$ con $k$ elementi, scriviamo $S'$ per il suo complementare, e $\varepsilon(S) = \pm 1$ per il segno tale che
$$ e_S \wedge e_{S'} = \varepsilon(S) \, \mathrm{vol} . $$
Per la parte 4 della @prop:wedge-product-rules, $\varepsilon(S) = (-1)^m$ dove $m$ è il numero di coppie $s \in S$, $t \in S'$ con $s > t$.

::: proposition prop:wedge-hodge-exists (Esistenza della stella di Hodge) {lean="none: Mathlib has a Hodge star on exterior powers, but not the identity alpha wedge star beta equals the inner product of alpha and beta times vol"}
Sia $V$ uno spazio reale con prodotto scalare orientato di dimensione $n$ e $0 \le k \le n$. Esiste esattamente un'applicazione lineare $\star : \Lambda^k V \to \Lambda^{n - k} V$ tale che
$$ \alpha \wedge \star \beta = \langle \alpha, \beta \rangle \, \mathrm{vol} \quad \text{per ogni } \alpha, \beta \in \Lambda^k V . $$ {#eq:wedge-hodge}
In una base ortonormale positiva si ha $\star e_S = \varepsilon(S)\, e_{S'}$.
:::

::: proof
Definiamo $\star$ sulla base ponendo $\star e_T = \varepsilon(T)\, e_{T'}$. Entrambi i membri dell'@eq:wedge-hodge sono bilineari, quindi basta prendere $\alpha = e_S$ e $\beta = e_T$. Se $S \ne T$, allora $S$ interseca $T'$, quindi $e_S \wedge e_{T'} = 0 = \langle e_S, e_T \rangle$. Se $S = T$, entrambi i membri sono $\mathrm{vol}$. Per l'unicità, la differenza $\gamma$ di due valori soddisfa $e_S \wedge \gamma = 0$ per ogni $S$, e questo forza ogni coefficiente di $\gamma$ a essere 0 (@exr:wedge-hodge-unique).
:::

::: definition def:wedge-hodge-star (Stella di Hodge) {lean="none: the definition is the map of the statement on the existence of the Hodge star, which needs an identity that Mathlib does not have"}
L'applicazione $\star$ della @prop:wedge-hodge-exists è la **stella di Hodge** di $V$.
:::

La formula in una base mostra che $\star$ manda la base ortonormale $e_S$ nella base ortonormale $e_{S'}$, a meno di segni, quindi $\star$ preserva il prodotto scalare. Per gli estremi, $\star 1 = \mathrm{vol}$ e $\star \mathrm{vol} = 1$. Applicata due volte, $\star \star e_S = \varepsilon(S)\, \varepsilon(S')\, e_S$, e $e_{S'} \wedge e_S = (-1)^{k(n - k)} e_S \wedge e_{S'}$ per la parte 2 della @prop:wedge-product-rules, quindi
$$ \star \star \alpha = (-1)^{k (n - k)} \alpha \quad \text{per } \alpha \in \Lambda^k V . $$

::: example ex:wedge-cross (Il prodotto vettoriale)
Sia $V = \mathbb{R}^3$. Allora $\star e_1 = e_2 \wedge e_3$, $\star e_2 = -e_1 \wedge e_3$, $\star e_3 = e_1 \wedge e_2$, e su $\Lambda^2 \mathbb{R}^3$
$$ \star (e_1 \wedge e_2) = e_3 , \qquad \star (e_1 \wedge e_3) = -e_2 , \qquad \star (e_2 \wedge e_3) = e_1 . $$
Per $u \wedge v = p_{12}\, e_1 \wedge e_2 + p_{13}\, e_1 \wedge e_3 + p_{23}\, e_2 \wedge e_3$ con $p_{ij} = u_i v_j - u_j v_i$, questo dà
$$ \star (u \wedge v) = (p_{23}, -p_{13}, p_{12}) = (u_2 v_3 - u_3 v_2, \; u_3 v_1 - u_1 v_3, \; u_1 v_2 - u_2 v_1) = u \times v , $$
il prodotto vettoriale della @def:cross-product. La sua lunghezza è $|u \wedge v|$, l'area del parallelogramma, perché $\star$ preserva la norma. Poiché qui $\star \star = 1$, l'@eq:wedge-hodge dà $w \wedge u \wedge v = \langle w, u \times v \rangle \, \mathrm{vol}$. Il membro di sinistra è 0 per $w = u$ e $w = v$, quindi $u \times v$ è ortogonale a $u$ e $v$.
:::

La @fig:wedge-hodge mostra la stella di Hodge di un parallelogramma nello spazio.

::: figure fig:wedge-hodge {fig=a2-wedge-hodge width=0.55}
La stella di Hodge in $\mathbb{R}^3$. Il parallelogramma su $u = (1.2, 0.2, 0)$ e $v = (0.3, 1, 0.4)$ ha $u \wedge v = 1.14\, e_1 \wedge e_2 + 0.48\, e_1 \wedge e_3 + 0.08\, e_2 \wedge e_3$, e $\star (u \wedge v) = (0.08, -0.48, 1.14) = u \times v$. Questo vettore è ortogonale al parallelogramma, e la sua lunghezza è l'area.
:::

::: pitfall pit:wedge-cross-only-3 (Il prodotto vettoriale vive in dimensione 3)
In $\mathbb{R}^n$ la stella di $u \wedge v$ appartiene a $\Lambda^{n - 2} \mathbb{R}^n$, che è uno spazio di vettori solo per $n = 3$. In $\mathbb{R}^4$, $\star (e_1 \wedge e_2) = e_3 \wedge e_4$ è un piano, non un vettore. Ciò che si generalizza a ogni $n$ è il prodotto esterno $u \wedge v$ stesso, con la sua lunghezza e il suo piano.
:::

In `examples/A2/exterior`, la funzione `Hodge` applica $\star e_S = \varepsilon(S)\, e_{S'}$ termine per termine, con il segno dalla funzione `merge` della @sec:wedge-algebra.

::: check chk:wedge-volume
1. Trova l'area del parallelogramma su $(1, 1, 1)$ e $(1, 0, -1)$ in due modi: con il determinante di Gram e con i coefficienti del prodotto esterno.
2. In $\mathbb{R}^4$, trova $\star e_1$ e $\star (e_1 \wedge e_3)$.
3. Quanto vale $\star \star$ su $\Lambda^1 \mathbb{R}^4$, e su $\Lambda^2 \mathbb{R}^4$?
:::
