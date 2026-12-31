---
title: Un gruppo che non è un gruppo di matrici
source: content/G12-lie-groups/04-lie-correspondence/07-lcor-not-matrix.md
source_hash: "16e5fe01"
translator: agent
reviewed_by: ""
---

Ogni algebra di Lie di dimensione finita è un'algèbra di matrici, per il teorema di Ado. Mostriamo ora che un gruppo di Lie connesso non deve essere un gruppo di matrici.

Per la decomposizione polare (@thm:gsub-polar) ogni $g \in SL(2, \mathbb{R})$ è della forma $R(\theta)e^X$ con una rotazione $R(\theta)$ e una matrice simmetrica $X$ di traccia $0$ univocamente determinate, e l'applicazione $(R(\theta), X) \mapsto R(\theta)e^X$ è un diffeomorfismo. Le matrici $X$ formano un piano, diffeomorfo a un disco aperto. Quindi $SL(2, \mathbb{R})$ è diffeomorfo a $S^1 \times \mathbb{R}^2$, un toro pieno aperto (@fig:lcor-sl2). Il suo rivestimento universale è diffeomorfo a $\mathbb{R} \times \mathbb{R}^2$ e il nucleo del rivestimento è $\mathbb{Z}$, generato dall'estremo del sollevamento di $\theta \mapsto R(\theta)$, $0 \le \theta \le 2\pi$.

::: figure fig:lcor-sl2 {fig=g12-lcor-sl2 width=1.0}
(a) $SL(2, \mathbb{R})$ come toro pieno aperto. La circonferenza mediana è il gruppo delle rotazioni. (b) Una parte del rivestimento universale, come cilindro pieno infinito. I punti segnati sull'asse stanno sopra $I$. Costituiscono il nucleo del rivestimento e un giro attorno al toro sale di un passo.
:::

::: theorem thm:lcor-not-matrix (Il rivestimento universale di $SL(2, \mathbb{R})$ non è un gruppo di matrici) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
Sia $p \colon \widetilde G \to SL(2, \mathbb{R})$ il rivestimento universale e sia $F \colon \widetilde G \to GL(n, \mathbb{C})$ un omomorfismo continuo, per ogni $n \ge 1$. Allora $F$ è banale su $\ker p \cong \mathbb{Z}$. Quindi $F$ non è iniettiva e $\widetilde G$ non è isomorfo, come gruppo di Lie, a un sottogruppo di Lie di $GL(n, \mathbb{C})$ per nessun $n$.
:::

L'idea è che $F$ ammette una seconda descrizione. Il suo differenziale si estende a $\mathfrak{sl}(2, \mathbb{C})$, e lì il gruppo è semplicemente connesso ed è un gruppo di matrici.

::: proof
Per il @thm:gexp-continuous-smooth l'omomorfismo $F$ è liscio. Identifica l'algebra di $\widetilde G$ con $\mathfrak{sl}(2, \mathbb{R})$ con $dp$ e poni $\varphi = dF \colon \mathfrak{sl}(2, \mathbb{R}) \to \mathfrak{gl}(n, \mathbb{C})$. poni
$$ \varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y) , \qquad X, Y \in \mathfrak{sl}(2, \mathbb{R}) . $$
Questa è un'applicazione lineare complessa su $\mathfrak{sl}(2, \mathbb{C})$. Conserva i commutatori, poiché tutti e due i membri di $\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$ sono bilineari complessi e coincidono per $Z$ e $Z'$ reali.

Il gruppo $SL(2, \mathbb{C})$ è semplicemente connesso (@ex:lcor-integrate). Per il @thm:lcor-integrate l'applicazione $\varphi_{\mathbb{C}}$ si integra in un omomorfismo $\Phi \colon SL(2, \mathbb{C}) \to GL(n, \mathbb{C})$ di gruppi di Lie reali. Sia $j \colon SL(2, \mathbb{R}) \to SL(2, \mathbb{C})$ l'inclusione. Gli omomorfismi $\Phi \circ j \circ p$ e $F$ del gruppo connesso $\widetilde G$ hanno lo stesso differenziale $\varphi$. Quindi $F = \Phi \circ j \circ p$ e $F$ è banale su $\ker p$. Poiché $\ker p$ non è banale, $F$ non è iniettiva.
:::

La dimostrazione mostra che ogni rappresentazione di dimensione finita di $\mathfrak{sl}(2, \mathbb{R})$ si integra a $SL(2, \mathbb{R})$, benché questo gruppo non sia semplicemente connesso. I lacci di $SL(2, \mathbb{R})$ si possono contrarre in $SL(2, \mathbb{C})$.

::: check chk:lcor-not-matrix
1. Quale proprietà di $SL(2, \mathbb{C})$ usa la dimostrazione che $SL(2, \mathbb{R})$ non possiede?
2. Il rivestimento universale di $U(n)$ è un gruppo di matrici?
3. L'algebra di $\widetilde G$ ammette una rappresentazione fedele?
:::
