---
title: "Collegamento: lo spazio étalé"
source: content/G6-riemann-surfaces/02-branched-coverings/08-brc-link-f6.md
source_hash: "d522659a"
translator: agent
reviewed_by: ""
---

F6 costruisce da ogni fascio uno spazio sulla base, il suo spazio étalé. Questa sezione mostra che le superfici di prolungamento analitico sono pezzi di uno spazio di questo tipo. I capitoli successivi non ne dipendono.

## Lo spazio étalé dei germi olomorfi {#sec:brc-link-etale link=F6}

Le funzioni olomorfe sugli insiemi aperti di $\mathbb{C}$ formano un fascio $\mathcal{O}$. Un germe in $z_0$ è una serie di potenze in $z - z_0$ con raggio di convergenza positivo. Il suo spazio étalé $\operatorname{Et}(\mathcal{O})$ è l'insieme di tutti i germi, con l'applicazione $\pi$ verso $\mathbb{C}$ e la topologia della @def:shv-etale. Un aperto della base è l'insieme dei germi di una funzione $f$ su un disco $U$, e $\pi$ lo manda omeomorficamente su $U$.

Questo spazio è di Hausdorff. Due germi sopra punti diversi sono separati da $\pi$. Sia $[f]_{z_0} \ne [g]_{z_0}$, con $f$ e $g$ olomorfe su un disco $U$ attorno a $z_0$. Se gli insiemi della base di $f$ e $g$ sopra $U$ si intersecassero, allora $f$ e $g$ coinciderebbero in un intorno di qualche punto di $U$. Per il teorema d'identità (@thm:cif-identity) coinciderebbero su $U$, e i due germi sarebbero uguali. Poiché $\pi$ è un omeomorfismo locale, le carte $\pi$ sugli insiemi della base rendono ogni componente di $\operatorname{Et}(\mathcal{O})$ una superficie di Riemann. Che una componente abbia una base numerabile è il teorema di Poincaré-Volterra, che usiamo senza dimostrazione. Su di essa l'applicazione di valutazione $[f]_z \mapsto f(z)$ è olomorfa, poiché su un insieme della base è $f \circ \pi$.

Un cammino in $\operatorname{Et}(\mathcal{O})$ sta sopra un cammino in $\mathbb{C}$, e i germi lungo esso formano un prolungamento analitico lungo quel cammino (@def:gz-continuation-path). Viceversa ogni prolungamento lungo un cammino è un cammino di germi. Quindi la componente di un germe è l'insieme di tutti i suoi prolungamenti, la superficie di Riemann del germe nel senso di Weierstrass, con $\pi$ e l'applicazione di valutazione come le due funzioni $x$ e $y$.

Per un germe di logaritmo in $1$, i prolungamenti sono i germi dei rami di $\log$ su dischi in $\mathbb{C} \setminus \{ 0 \}$. L'applicazione di valutazione manda la componente biiettivamente su $\mathbb{C}$, e $\pi$ è allora $\exp$. Quindi la componente è il piano, che sta sopra $\mathbb{C} \setminus \{ 0 \}$ con l'applicazione di rivestimento $\exp$, come dice F6, Sezione 12.7.

Per un polinomio $F(x, y)$ irriducibile come nell'@eq:brc-algebraic, prendi il germe di una radice $y_j(x)$ in un punto $x_0 \notin S$. Sopra $\mathbb{C} \setminus S$, l'applicazione $[y_j]_x \mapsto (x, y_j(x))$ identifica i suoi prolungamenti con la curva $X_0$ della Sezione 2.5. Per la connessione nel @thm:brc-algebraic-function, tutte le $n$ radici stanno in una sola componente (@fig:brc-etale). Quella componente può contenere germi sopra alcuni punti di $S$, dove una radice è olomorfa, ma omette i punti dove $y$ ha un polo o un punto di diramazione. Lì $y$ non è funzione olomorfa di $x$, quindi nessun germe di $\mathcal{O}$ sta lì. Lo spazio étalé dà $X$ meno un numero finito di punti, e le carte $t$ della Sezione 2.5 li completano.

Per il @thm:shv-etale-equivalence, ogni omeomorfismo locale è lo spazio étalé del suo fascio di sezioni. Quindi il rivestimento $X \setminus f^{-1}(B) \to Y \setminus B$ della @prop:brc-covering-off-branch è lo spazio étalé del fascio delle sue sezioni locali, che sono le inverse locali di $f$.

::: figure fig:brc-etale {fig=g6-brc-etale width=0.8}
Germi di $\sqrt{z}$ sopra la circonferenza $|z| = 1$. Sopra ogni punto, due punti rappresentano i due germi; gli archi uniscono i germi che si prolungano l'uno nell'altro lungo la circonferenza. Un giro attorno a $0$ trasporta ogni germe nell'altro, quindi i due fogli formano una sola componente sopra il piano privato di un punto.
:::
