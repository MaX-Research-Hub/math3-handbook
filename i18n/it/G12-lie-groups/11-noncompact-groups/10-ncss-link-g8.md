---
title: Spazi simmetrici
source: content/G12-lie-groups/11-noncompact-groups/10-ncss-link-g8.md
source_hash: "f59daadb"
translator: agent
reviewed_by: ""
---

Questa sezione collega il capitolo agli spazi simmetrici di G8. Supponi che $\mathfrak{g}$ non abbia ideali semplici compatti. Il sottogruppo di un ideale compatto fissa ogni punto di $G/K$, quindi non perdiamo niente.

## Lo spazio $G/K$ {#sec:ncss-link-g8-space link=G8}

Per il @thm:ncss-cartan si ha $G/K = \operatorname{Ad}(G)/K_1$ con il gruppo compatto $K_1 = \operatorname{Ad}(K)$, anche se $K$ non è compatto. Quindi $(\operatorname{Ad}(G), K_1)$ è una coppia simmetrica (@def:rsym-pair). Gli elementi $U \in \mathfrak{k}$ con $[U, \mathfrak{p}] = 0$ formano un ideale di $\mathfrak{g}$ che sta in $\mathfrak{k}$. È un ideale compatto, quindi $U = 0$, e la coppia è efficace. Identifichiamo $\mathfrak{p}$ con lo spazio tangente in $o = eK$. La forma di Killing è un prodotto scalare su $\mathfrak{p}$ che $K$ lascia invariante, quindi induce una metrica su $G/K$ che $G$ lascia invariante, e $G/K$ è uno spazio simmetrico (@thm:rsym-pair).

Per $X, Y \in \mathfrak{p}$ ortonormali sia $\operatorname{sec}(X, Y)$ la curvatura sezionale del loro piano, che G8 indica con $K(X, Y)$. Per il @thm:rsym-curvature e l'invarianza di $\kappa$
$$ \operatorname{sec}(X, Y) = -\kappa([[X, Y], Y], X) = \kappa([X, Y], [X, Y]) \le 0 . $$ {#eq:ncss-curvature}
Il segno è corretto perché $[X, Y] \in \mathfrak{k}$, dove $\kappa$ è negativa. Per $SL(2, \mathbb{R})$ prendi $X = \operatorname{diag}(1, -1)/\sqrt8$ e $Y = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}/\sqrt8$. Allora $[X, Y] = \frac14\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, e l'@eq:ncss-kappa-sl2 dà la curvatura $-\frac12$. Quindi $G/K$ è il semipiano con un'altra scala: $\kappa$ è il doppio della metrica abituale.

Per l'@eq:rsym-ricci la curvatura di Ricci è $-\frac12\kappa$ su $\mathfrak{p}$, che è definita negativa. Quindi $G/K$ è di tipo non compatto (@def:rsym-types), e puoi applicare il @thm:rsym-types. Le geodetiche per $o$ sono $\exp(tX)o$ con $X \in \mathfrak{p}$. Quindi il diffeomorfismo $\mathfrak{p} \to G/K$ della decomposizione di Cartan è l'applicazione esponenziale della geometria riemanniana. Le curve $p_t$ nella dimostrazione del @thm:ncss-maximal-compact sono geodetiche.

## Piatti massimali e coordinate polari {#sec:ncss-link-g8-flats link=G8}

L'insieme $\exp(\mathfrak{a})o$ è un piatto massimale, una copia di uno spazio euclideo, e il rango reale è il rango dello spazio simmetrico (@lem:rsym-flats, @def:rsym-rank). Per il @cor:ncss-kak ogni punto è della forma $k\exp(H)o$ con un unico $H \in \overline{\mathfrak{a}^+}$. La sua distanza da $o$ è $\kappa(H, H)^{1/2}$. La densità $\prod\sinh(\alpha(H))^{m_\alpha}$ del @thm:ncss-haar è l'area dell'orbita di $K$ per questo punto, a meno di una costante.

## Ancora sottogruppi compatti {#sec:ncss-link-g8-compact link=G8}

Per una seconda dimostrazione del @thm:ncss-maximal-compact, fai agire un sottogruppo compatto $C$ sulla varietà di Hadamard $G/K$. Le sue orbite sono limitate. Per il @thm:chad-cartan-fixed-point esiste un punto fisso $go$, e $g^{-1}Cg \subseteq K$. G8 prende il centro della più piccola palla attorno a un'orbita. Cartan usò un altro centro [@bridson1999]: il punto $x$ per cui la media di $d(x, co)^2$ al variare di $c \in C$ è minima. La Sezione 11.3 ha la somma di esponenziali dell'@eq:ncss-convex al posto del quadrato della distanza. Tutte e tre le dimostrazioni usano una funzione convessa con un minimo.

I tre piani di curvatura costante sono i casi più semplici. La sfera $SU(2)/U(1)$ è duale di $\mathbb{H}^2 = SL(2, \mathbb{R})/SO(2)$: la sua algebra è $\mathfrak{k} \oplus i\mathfrak{p}$, e il segno della curvatura cambia (@prop:rsym-dual). Il piano euclideo è il quoziente del suo gruppo di movimenti per le rotazioni. Lì $[\mathfrak{p}, \mathfrak{p}] = 0$, quindi la curvatura è $0$, e il gruppo non è semisemplice.

::: check chk:ncss-link-g8
1. Per quali $X, Y \in \mathfrak{p}$ la curvatura dell'@eq:ncss-curvature è $0$?
2. Qual è la dimensione massima di un piatto massimale in $SL(n, \mathbb{R})/SO(n)$?
3. La curvatura di $SL(3, \mathbb{R})/SO(3)$ ha un limite superiore negativo?
:::
