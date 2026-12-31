---
title: Gruppi di Lie
source: content/G4-manifolds/12-lie-groups/01-lgp-lie-groups.md
source_hash: "e7e46638"
translator: agent
reviewed_by: ""
---

La circonferenza unitaria $S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$ è una varietà e un gruppo. Due punti si moltiplicano come numeri complessi, $(e^{is}, e^{it}) \mapsto e^{i(s + t)}$, e l'inverso di $z$ è $\bar{z}$. In coordinate reali $z = x + iy$, $w = u + iv$ il prodotto è $(xu - yv, xv + yu)$, un'applicazione polinomiale, e l'inverso è $(x, y) \mapsto (x, -y)$. Tutte e due sono lisce. La struttura di gruppo e la struttura liscia vanno d'accordo, e questa sezione trasforma quest'idea in una definizione.

::: definition def:lgp-lie-group (Gruppo di Lie)
Un **gruppo di Lie** è un gruppo $G$ con la struttura di varietà liscia tale che la moltiplicazione $m \colon G \times G \to G$, $m(g, h) = gh$, e l'inversione $i \colon G \to G$, $i(g) = g^{-1}$, sono applicazioni lisce.
:::

::: lean def:lgp-lie-group
:::

Un gruppo di Lie è un gruppo topologico nel senso della @def:spq-topological-group, poiché le applicazioni lisce sono continue. Scriviamo $e$ per l'elemento identità. Le due condizioni si possono verificare insieme. Se $(g, h) \mapsto gh^{-1}$ è liscia, allora $g \mapsto g^{-1}$ è liscia come restrizione a $\{ e \} \times G$, e $gh = g (h^{-1})^{-1}$ è una composizione di applicazioni lisce.

## Esempi

Gli esempi seguenti tornano in ogni sezione del capitolo.

1. Lo spazio $\mathbb{R}^n$ con l'addizione è un gruppo di Lie, poiché $(x, y) \mapsto x - y$ è lineare.
2. La circonferenza $S^1$ lo è per il calcolo qui sopra. Il prodotto di $S^1 \subset \mathbb{R}^2$ è la restrizione di un'applicazione polinomiale $\mathbb{R}^2 \times \mathbb{R}^2 \to \mathbb{R}^2$, e un'applicazione liscia in $\mathbb{R}^2$ a valori nella sottovarietà regolare $S^1$ è liscia in $S^1$ (@thm:sie-immersed-smooth).
3. Il prodotto di due gruppi di Lie è un gruppo di Lie, con la struttura prodotto della @prop:smf-product e il prodotto in ogni fattore. Quindi il toro $T^n = S^1 \times \dots \times S^1$ dell'@ex:smf-torus è un gruppo di Lie, abeliano come $S^1$.
4. Le matrici invertibili $\mathrm{GL}_n(\mathbb{R})$ formano un insieme aperto di $M(n, \mathbb{R}) = \mathbb{R}^{n^2}$ (@ex:smf-gl). Gli elementi di $AB$ sono polinomi negli elementi di $A$ e $B$. Per la regola di Cramer gli elementi di $A^{-1}$ sono polinomi divisi per $\det A$, che non si annulla su $\mathrm{GL}_n(\mathbb{R})$. Quindi $\mathrm{GL}_n(\mathbb{R})$ è un gruppo di Lie di dimensione $n^2$, e nello stesso modo $\mathrm{GL}_n(\mathbb{C})$ è un gruppo di Lie di dimensione $2n^2$.
5. Il gruppo affine $\mathrm{Aff}^+(\mathbb{R})$ della retta è formato dalle applicazioni $x \mapsto ax + b$ della retta con $a > 0$. Scrivi l'applicazione come la coppia $(a, b)$ nel semipiano aperto $a > 0$. La composizione dà
$$ (a, b)(c, d) = (ac, ad + b) , \qquad (a, b)^{-1} = (1/a, -b/a) , $$ {#eq:lgp-affine}
tutte e due lisce. L'identità è $(1, 0)$. Il gruppo non è abeliano: $(2, 0)(1, 1) = (2, 2)$, mentre $(1, 1)(2, 0) = (2, 1)$. Come gruppo di matrici è l'insieme delle matrici $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$ con $a > 0$, poiché questa matrice manda $(x, 1)$ in $(ax + b, 1)$.

L'ultimo esempio di questa lista richiede i quaternioni di Hamilton [@hamilton1844]. Un quaternione è un vettore $q = a + bi + cj + dk$ di $\mathbb{R}^4$, moltiplicato secondo le regole
$$ i^2 = j^2 = k^2 = ijk = -1 , $$ {#eq:lgp-hamilton}
che danno $ij = k = -ji$, $jk = i = -kj$ e $ki = j = -ik$. Il prodotto è bilineare e associativo ma non commutativo, e scriviamo $\mathbb{H}$ per $\mathbb{R}^4$ con questo prodotto. Il coniugato di $q$ è $\bar{q} = a - bi - cj - dk$, e $q \bar{q} = \bar{q} q = a^2 + b^2 + c^2 + d^2 = |q|^2$. Un calcolo diretto sugli elementi della base dà $\overline{pq} = \bar{q} \bar{p}$. Allora
$$ |pq|^2 = pq \, \overline{pq} = p q \bar{q} \bar{p} = |q|^2 p \bar{p} = |p|^2 |q|^2 , $$
quindi la lunghezza di un prodotto è il prodotto delle lunghezze.

6. I quaternioni di modulo $1$ formano la sfera $S^3 \subset \mathbb{R}^4$. Poiché $|pq| = |p||q|$, il prodotto di due di loro è ancora un quaternione di modulo $1$, e l'inverso di $q \in S^3$ è $\bar{q}$. Il prodotto è la restrizione di un'applicazione bilineare di $\mathbb{R}^4$, quindi $S^3$ è un gruppo di Lie di dimensione $3$, il **gruppo dei quaternioni unitari**. Non è abeliano, poiché $ij = -ji$.

Non ogni varietà è un gruppo di Lie. La @prop:lgp-orientable qui sotto mostra che il fibrato tangente di un gruppo di Lie è banale. Quindi $S^2$, che non ha campi vettoriali senza zeri (@prop:drc-hairy-ball), non ha una struttura di gruppo di Lie. Lo stesso vale per $\mathbb{R}P^2$, che non è orientabile. Tra le sfere, solo $S^0$, $S^1$ e $S^3$ sono gruppi di Lie, per un teorema che si spiega in G12.

La @fig:lgp-opening mostra tre gruppi di Lie del capitolo: la circonferenza, la sfera $S^3$ dei quaternioni di modulo $1$, e il gruppo delle rotazioni $SO(3)$ come la palla della @prop:smf-so3-ball.

## Traslazioni

In un gruppo di Lie, ogni elemento sposta l'intero gruppo per moltiplicazione.

::: definition def:lgp-left-translation (Traslazione a sinistra)
Per $g \in G$, la traslazione a sinistra con $g$ è l'applicazione $L_g \colon G \to G$, $L_g(h) = gh$, e la traslazione a destra è $R_g(h) = hg$.
:::

::: lean def:lgp-left-translation
:::

L'applicazione $L_g$ è liscia, come composizione di $h \mapsto (g, h)$ e $m$. Ha l'inversa liscia $L_{g^{-1}}$, quindi è un diffeomorfismo, e $L_g \circ L_h = L_{gh}$. Manda $e$ in $g$, quindi il suo differenziale $d(L_g)_e \colon T_eG \to T_gG$ è un isomorfismo lineare. Per via delle traslazioni un gruppo di Lie ha lo stesso aspetto vicino a ogni suo punto.

Su $S^1$, l'applicazione $L_{e^{is}}$ è la rotazione di angolo $s$. Su $\mathrm{GL}_n(\mathbb{R})$, l'applicazione $L_A(B) = AB$ è la restrizione di un'applicazione lineare di $M(n, \mathbb{R})$, quindi il suo differenziale è la stessa applicazione lineare: $d(L_A)_B(X) = AX$. Sul gruppo affine l'@eq:lgp-affine dà $L_{(c, d)}(a, b) = (ca, cb + d)$, con matrice jacobiana $c I$.

Le traslazioni danno un riferimento del fibrato tangente. Scegli una base $v_1, \dots, v_n$ di $T_eG$ e poni $E_k(g) = d(L_g)_e v_k$. Sul gruppo affine, con $v_1 = \partial/\partial a$ e $v_2 = \partial/\partial b$ in $(1, 0)$, questo dà $E_1 = a \, \partial/\partial a$ e $E_2 = a \, \partial/\partial b$.

::: proposition prop:lgp-orientable (I gruppi di Lie sono parallelizzabili) {lean="none: this library has not stated it yet"}
Sia $G$ un gruppo di Lie con una base $v_1, \dots, v_n$ di $T_eG$. I campi $E_k(g) = d(L_g)_e v_k$ sono lisci, e formano una base di $T_gG$ in ogni punto $g$. Quindi $G$ è parallelizzabile, e in particolare orientabile.
:::

::: proof
Fissa $v \in T_eG$. Allora, il differenziale di $m$ in $(g, e)$ nella direzione $(0, v)$ è $d(L_g)_e v$, poiché $m(g, \cdot) = L_g$. Quindi $E_k(g) = dm\big( (g, 0), (e, v_k) \big)$, dove $dm \colon TG \times TG \to TG$ è il differenziale globale di $m$ (@prop:tgt-global-differential). L'applicazione $g \mapsto \big( (g, 0), (e, v_k) \big)$ è liscia, quindi $E_k$ è liscio. In ogni $g$, i vettori $E_k(g)$ sono le immagini di una base con l'isomorfismo $d(L_g)_e$. Quindi $E_1, \dots, E_n$ è un riferimento globale, $TG$ è banale per il @thm:vbd-frame-trivial, e il riferimento duale $\theta^1, \dots, \theta^n$ di $E_1, \dots, E_n$ dà la forma di volume $\theta^1 \wedge \dots \wedge \theta^n$, quindi $G$ è orientabile per il @thm:stk-volume-form-orientable.
:::

Su $S^3$ con $v_1 = i$, $v_2 = j$, $v_3 = k$ il riferimento è $qi$, $qj$, $qk$. Il riferimento $iq$, $jq$, $kq$ della @prop:vbd-ts3-trivial viene allo stesso modo dalle traslazioni a destra. Su un gruppo commutativo come $T^n$ i due riferimenti coincidono.

::: check chk:lgp-lie-groups
1. Dimostra che il gruppo delle matrici $\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$, con $(x, y, z) \in \mathbb{R}^3$, è un gruppo di Lie, e trova il prodotto e l'inverso nelle coordinate $(x, y, z)$.
2. Calcola $(1 + i)(1 + j)$ e $(1 + j)(1 + i)$ in $\mathbb{H}$, e verifica che per questi prodotti $|pq| = |p||q|$.
3. Trova il riferimento $E_1$, $E_2$ della @prop:lgp-orientable sul gruppo moltiplicativo $\mathbb{R}_{>0} \times \mathbb{R}_{>0}$, con la base $\partial/\partial x$, $\partial/\partial y$ in $(1, 1)$.
:::
