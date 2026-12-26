---
title: Esercizi
source: content/A3-groups/11-free-groups/exercises.md
source_hash: "ed117d79"
translator: agent
reviewed_by: ""
---

::: exercise exr:pres-reduce-words {level=1}
Trova la forma ridotta di ogni parola in $F_2$ e indica quali di esse sono uguali a $1$.

1. $a b b^{-1} a^{-1} b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1}$.
4. $(a b)^3 (b^{-1} a^{-1})^3$.
:::

::: exercise exr:pres-small-orders {level=1}
Trova l'ordine di ciascun gruppo e identifica il gruppo.

1. $\langle a \mid a^6 \rangle$.
2. $\langle a, b \mid a^2, b^2, a b a^{-1} b^{-1} \rangle$.
3. $\langle a, b \mid a, b^3 \rangle$.
4. $\langle a, b \mid a^2, b, (ab)^2 \rangle$.
:::

::: exercise exr:pres-dihedral-check {level=1}
In $D_5$, sia $r$ la rotazione di $2\pi/5$ e $s$ una riflessione. Verifica che $r^5 = e$, $s^2 = e$ e $(sr)^2 = e$, e scrivi l'elemento $r s r^2 s r$ nella forma $r^m s^n$ con $0 \leq m < 5$ e $0 \leq n < 2$.
:::

::: exercise exr:pres-rank-count {level=1}
Usa l'@eq:pres-schreier-rank. Qual è il rango di un sottogruppo di indice 4 in $F_2$ e di indice 2 in $F_5$? Dimostra che $F_3$ non ha alcun sottogruppo di indice finito che sia libero di rango 4.
:::

::: exercise exr:pres-torsion-free {level=2}
Dimostra che ogni elemento $w \neq 1$ di un gruppo libero $F(S)$ ha ordine infinito. Scrivi la parola ridotta $w$ come $u v u^{-1}$, con $u$ la più lunga possibile, e mostra che $v^m$ è ridotta per ogni $m \geq 1$.
:::

::: exercise exr:pres-two-reflections {level=2}
Sia $n \geq 2$. Dimostra che $\langle a, b \mid a^2, b^2, (ab)^n \rangle \cong D_n$, dove $D_2$ è il gruppo di ordine 4 dell'@exr:pres-small-orders. Usa le riflessioni $s$ e $s r$ di $D_n$ per la limitazione inferiore, e l'elemento $ab$ per la limitazione superiore.
:::

::: exercise exr:pres-quaternion {level=2}
Dimostra che $Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle$. Usa le relazioni per scrivere ogni elemento nella forma $i^m j^n$ con $0 \leq m < 4$ e $0 \leq n < 2$, e usa il teorema di von Dyck per la limitazione inferiore.
:::

::: exercise exr:pres-abelianize-free {level=2}
Dimostra che l'abelianizzazione $F_n / F_n'$ di $F_n$ è isomorfa a $\mathbb{Z}^n$. Usa la proprietà universale per un omomorfismo $F_n \to \mathbb{Z}^n$, e la proprietà universale del quoziente per un omomorfismo inverso.
:::

::: exercise exr:pres-tc-small {level=2}
Sia $G = \langle a, b \mid a^3, b^2, abab \rangle$. Esegui a mano il metodo di Todd-Coxeter rispetto a $H = \langle a \rangle$. Trova $[G : H]$ e $|G|$, e identifica $G$.
:::

::: exercise exr:pres-braid-center {level=2}
In $B_3$, poni $\Delta = \sigma_1 \sigma_2 \sigma_1$. Dimostra che $\Delta \sigma_1 = \sigma_2 \Delta$ e $\Delta \sigma_2 = \sigma_1 \Delta$. Deduci che $\Delta^2 = (\sigma_1 \sigma_2)^3$ commuta con ogni elemento di $B_3$, e che $\Delta^2 \neq e$.
:::

::: exercise exr:pres-compute {level=2 compute=true}
Usa le funzioni `Order` ed `Enumerate` del pacchetto `toddcoxeter`.

1. Trova l'ordine di $\langle a, b \mid a^n, b^2, (ab)^2 \rangle$ per $n = 2, \dots, 8$, e confronta con l'@exr:pres-two-reflections.
2. Trova l'ordine di $\langle a, b \mid a^2, b^3, (ab)^7, (a b a^{-1} b^{-1})^4 \rangle$, e l'indice del sottogruppo $\langle b \rangle$ al suo interno.
3. Esegui `Order` su $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$. Che cosa succede?
:::

::: exercise exr:pres-universal-unique {level=3}
Sia $S$ un insieme, $G$ un gruppo e $\iota : S \to G$ un'applicazione con la proprietà del @thm:pres-universal: per ogni gruppo $K$ e ogni applicazione $f : S \to K$ esiste esattamente un omomorfismo $\varphi : G \to K$ tale che $\varphi \circ \iota = f$. Dimostra che esiste un isomorfismo $F(S) \to G$ che manda ogni $x \in S$ in $\iota(x)$.
:::

::: exercise exr:pres-rank-abelianize {level=3}
Scrivi per intero la seconda dimostrazione della @prop:pres-rank: se $F(S) \cong F(T)$ con $S$ e $T$ finiti, allora $|S| = |T|$. Usa l'@exr:pres-abelianize-free e il @thm:fab-rank-invariant.
:::

::: exercise exr:pres-index-two {level=3}
Dimostra che $F_2$ ha esattamente tre sottogruppi di indice 2. Per ciascuno, disegna il grafo di Schreier, scegli un albero ricoprente e trova una base. Verifica che ciascuno ha rango 3.
:::

::: exercise exr:pres-commutator-infinite {level=3}
Sia $N = F_2'$ il sottogruppo dei commutatori di $F_2$.

1. Dimostra che $N$ è il nucleo dell'omomorfismo $F_2 \to \mathbb{Z}^2$ con $a \mapsto (1, 0)$ e $b \mapsto (0, 1)$.
2. Dimostra che il grafo di Schreier di $N$ è la griglia quadrata della @fig:pres-z2-cells: i suoi vertici sono i punti di $\mathbb{Z}^2$.
3. Usa la dimostrazione della @prop:pres-schreier-index per mostrare che $N$ è libero con una base infinita, e deduci che $N$ non è finitamente generato.
:::

::: exercise exr:pres-von-dyck {level=4 source=dyck1882}
Sia $G_n = \langle a, b \mid a^2, b^3, (ab)^n \rangle$.

1. Dimostra che $G_2 \cong S_3$, $G_3 \cong A_4$, $G_4 \cong S_4$ e $G_5 \cong A_5$, con ordini rispettivamente 6, 12, 24 e 60. Usa il metodo di Todd-Coxeter rispetto a $\langle b \rangle$ per le limitazioni superiori.
2. Nel piano complesso, poni $\omega = e^{2\pi i/3}$, $\alpha(z) = 1 - z$ e $\beta(z) = \omega z$. Dimostra che $a \mapsto \alpha$, $b \mapsto \beta$ definisce un omomorfismo da $G_6$ al gruppo delle biiezioni di $\mathbb{C}$, e che $G_6$ è infinito.
:::

::: exercise exr:pres-schreier-transversal {level=4 source=schreier1927}
Sia $H$ un sottogruppo di indice finito in $F_k$. Un trasversale di Schreier è un insieme $T$ di parole ridotte, una per ogni classe laterale destra di $H$, tale che ogni parte iniziale di una parola in $T$ appartiene anch'essa a $T$.

1. Dimostra che le parole $t_v$ di un albero ricoprente, come nella @prop:pres-schreier-index, formano un trasversale di Schreier.
2. Dimostra che ogni trasversale di Schreier viene da un albero ricoprente in questo modo.
3. Per $t \in T$ e $x \in S$, sia $\overline{tx}$ l'elemento di $T$ nella classe laterale $H t x$. Dimostra che gli elementi non banali $t x (\overline{tx})^{-1}$ formano una base di $H$.
:::

::: exercise exr:pres-tc-octahedral {level=4 source=toddcoxeter1936}
Sia $G = \langle a, b \mid a^2, b^3, (ab)^4 \rangle$. Esegui il metodo di Todd-Coxeter rispetto a $H = \langle b \rangle$ e mostra che $[G : H] = 8$. Deduci che $|G| = 24$. Dimostra che $G$ è isomorfo al gruppo delle rotazioni del cubo, e che le 8 classi laterali di $H$ corrispondono agli 8 vertici del cubo.
:::
