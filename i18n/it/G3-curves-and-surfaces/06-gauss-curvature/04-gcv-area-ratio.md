---
title: La definizione di Gauss
source: content/G3-curves-and-surfaces/06-gauss-curvature/04-gcv-area-ratio.md
source_hash: "12e36e32"
translator: agent
reviewed_by: ""
---

Gauss non partì dall'operatore di forma. Trasportò le normali di una regione $R$ di una superficie nel centro della sfera unitaria, in modo che le loro punte riempiano una regione $\mathbf{N}(R)$ della sfera. Chiamò la sua area la curvatura totale di $R$, e il rapporto tra le due aree in un punto la misura di curvatura. Questa sezione dimostra che la sua misura è $\lvert K \rvert$, e che il suo segno viene dall'orientazione.

## L'area dell'immagine di Gauss

::: lemma lem:gcv-normal-cross (Il prodotto vettoriale delle derivate normali)
In una carta con la normale della carta, $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$.
:::

::: proof
Sia $L$ un'applicazione lineare del piano $T_{\mathbf{p}}S$, con matrice $(l_{ij})$ in una base ortonormale $\mathbf{e}_1$, $\mathbf{e}_2$. Allora $L\mathbf{e}_1 \times L\mathbf{e}_2 = (l_{11}l_{22} - l_{21}l_{12})\,\mathbf{e}_1 \times \mathbf{e}_2 = \det L\;\mathbf{e}_1 \times \mathbf{e}_2$. Tutti e due i membri di $L\mathbf{a} \times L\mathbf{b} = \det L\;\mathbf{a} \times \mathbf{b}$ sono bilineari e alterni in $\mathbf{a}$, $\mathbf{b}$, quindi vale per tutti i $\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$. Usiamo questa uguaglianza con $L = -W$, $\mathbf{a} = \mathbf{x}_u$ e $\mathbf{b} = \mathbf{x}_v$. Allora $L\mathbf{x}_u = \mathbf{N}_u$, $L\mathbf{x}_v = \mathbf{N}_v$, e $\det(-W) = \det W = K$ per una matrice $2 \times 2$.
:::

::: lean lem:gcv-normal-cross
:::

La sfera unitaria $S^2$ ha la normale esterna $\mathbf{y}$ nel punto $\mathbf{y}$, quindi la sua normale in $\mathbf{N}(\mathbf{p})$ è $\mathbf{N}(\mathbf{p})$. Per il lemma, $\langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle = K\,\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$. Quindi dove $K > 0$ l'applicazione di Gauss conserva l'orientazione, e dove $K < 0$ lo inverte.

::: theorem thm:gcv-area-ratio (La curvatura gaussiana come rapporto tra aree)
Sia $\mathbf{x} \colon U \to S$ una carta, sia $\mathbf{p} = \mathbf{x}(u_0, v_0)$ con $K(\mathbf{p}) \ne 0$, e siano $Q_1, Q_2, \ldots$ regioni in $U$ che contengono $(u_0, v_0)$ e hanno diametri che tendono a $0$. Poni $R_n = \mathbf{x}(Q_n)$. Allora per $n$ abbastanza grande l'applicazione di Gauss è iniettiva su $R_n$, e
$$ \lim_{n \to \infty} \frac{A(\mathbf{N}(R_n))}{A(R_n)} = \lvert K(\mathbf{p}) \rvert . $$
:::

::: proof
Il differenziale $d\mathbf{N}_{\mathbf{p}} = -W_{\mathbf{p}}$ ha determinante $K(\mathbf{p}) \ne 0$, quindi è un isomorfismo. Per il @thm:rsf-inverse-function, $\mathbf{N}$ è un diffeomorfismo da un intorno $V$ di $\mathbf{p}$ su un insieme aperto di $S^2$. Scegliamo un disco aperto $D$ attorno a $(u_0, v_0)$ con $\mathbf{x}(D) \subseteq V$. Su $D$ l'applicazione $\mathbf{y} = \mathbf{N} \circ \mathbf{x}$ è iniettiva, e $\mathbf{y}_u \times \mathbf{y}_v = \mathbf{N}_u \times \mathbf{N}_v \ne \mathbf{0}$ per il lemma. Per la @prop:rsf-injective-regular è una carta di $S^2$.

Per $n$ abbastanza grande, $Q_n \subseteq D$. Per l'@eq:ffm-area applicata alla carta $\mathbf{y}$ e per il lemma,
$$ A(\mathbf{N}(R_n)) = \iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert \, du\,dv = \iint_{Q_n} \lvert K \rvert \, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
Siano $m_n$ e $M_n$ il valore minimo e il valore massimo di $\lvert K \circ \mathbf{x} \rvert$ su $Q_n$. Allora $m_n A(R_n) \le A(\mathbf{N}(R_n)) \le M_n A(R_n)$. La funzione $\lvert K \circ \mathbf{x} \rvert$ è continua e i diametri delle $Q_n$ tendono a $0$, quindi $m_n$ e $M_n$ tendono a $\lvert K(\mathbf{p}) \rvert$.
:::

Lo stesso calcolo mostra che su una regione dove $\mathbf{N}$ è iniettiva, la curvatura totale $\iint_R K\,dA$ è l'area di $\mathbf{N}(R)$ con un segno: più dove $K > 0$ e meno dove $K < 0$. Questa è la definizione di Gauss [@gauss1827, Articolo 6]. La @fig:gcv-area-ratio mostra due piccole regioni del toro e le loro immagini.

::: figure fig:gcv-area-ratio {fig=g3-gcv-area-ratio width=1.0}
A sinistra: due piccole regioni del toro con $A = 2$ e $R = 0.8$, una sulla metà esterna e una sulla metà interna. A destra: le loro immagini secondo l'applicazione di Gauss sulla sfera unitaria. Ogni rapporto tra aree si scosta meno del $3$ per cento da $\lvert K \rvert$ nel centro della regione. L'immagine della regione esterna conserva l'orientazione, mentre quella della regione interna lo inverte.
:::

## La curvatura totale come area

L'applicazione di Gauss della sfera di raggio $r$ con la normale esterna è $\mathbf{p} \mapsto \mathbf{p}/r$, un'applicazione iniettiva su $S^2$. Quindi la curvatura totale di ogni sfera è l'area di $S^2$, che è $4\pi$. Il risultato concorda con $K = 1/r^2$ moltiplicato per l'area $4\pi r^2$.

Sul toro, l'applicazione di Gauss $\mathbf{N}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$ manda la metà esterna in modo iniettivo su $S^2$ privata dei suoi due poli. L'immagine ha area $4\pi$, e l'orientazione è conservata. La metà interna va sullo stesso insieme, con l'orientazione invertita. Questo spiega la @prop:gcv-torus-total: il toro ricopre la sfera due volte, con segni opposti.

L'immagine di un cilindro o di un cono è una curva di $S^2$, che ha area $0$, e $K = 0$ in tutti i suoi punti. In generale, dove $K = 0$ il lemma dà $\mathbf{N}_u \times \mathbf{N}_v = \mathbf{0}$. Lì l'applicazione di Gauss non è un diffeomorfismo locale, e vicino a una circonferenza parabolica, come nella @fig:gmap-opening, ripiega la superficie su se stessa.

::: check chk:gcv-area-ratio
1. Una regione della sfera di raggio $2$ ha area $0.1$. Trova l'area della sua immagine di Gauss.
2. La metà esterna del toro contiene la regione $0 \le v \le \pi/2$. Trova la sua curvatura totale e descrivi la sua immagine di Gauss.
:::
