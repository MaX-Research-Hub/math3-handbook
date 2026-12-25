---
title: La gerarchia delle geometrie del piano
source: content/G2-classical-geometry/12-erlangen/02-erl-hierarchy.md
source_hash: "a0ddb2f5"
translator: agent
reviewed_by: ""
---

I gruppi delle prime quattro righe della tabella della @sec:erl-program sono contenuti l'uno nell'altro. La seconda idea di Klein è che questo ordine di gruppi sia un ordine di geometrie, in cui i teoremi passano in una sola direzione.

::: theorem thm:erl-hierarchy (La catena dei gruppi) {lean="none: the proof is long and is left to a later pass"}
Identifichiamo $\mathbb{R}^2$ con la carta affine $z \ne 0$ di $\mathbb{RP}^2$ (@def:rpp-affine-chart), e una trasformazione affine $x \mapsto Mx + t$ con la classe della matrice a blocchi con righe $(M, t)$ e $(0, 1)$. Allora
$$\mathrm{E}(2) \subset \mathrm{Sim}(2) \subset \mathrm{AGL}_2(\mathbb{R}) \subset \mathrm{PGL}_3(\mathbb{R}),$$
ogni inclusione è propria, e $\mathrm{AGL}_2(\mathbb{R})$ è il sottogruppo delle trasformazioni proiettive che mandano la retta $z = 0$ in sé. Ogni invariante di un gruppo più grande, sulle figure della carta, è un invariante di ogni gruppo più piccolo.
:::

::: proof
Un'isometria è una similitudine con rapporto $1$. Per la @prop:ipl-similarity-form una similitudine ha la forma $x \mapsto kAx + b$ con $A$ ortogonale, quindi è affine con $M = kA$. Per la @prop:pmap-affine-maps le trasformazioni affini sono esattamente le trasformazioni proiettive che mandano $z = 0$ in sé, e queste agiscono sulla carta come $x \mapsto Mx + t$. L'applicazione $x \mapsto 2x$ è una similitudine e non un'isometria. Lo scorrimento $(x, y) \mapsto (x + y, y)$ è affine, ma manda i due versori $(1, 0)$ e $(0, 1)$ in vettori di lunghezze $1$ e $\sqrt{2}$, quindi non è una similitudine. L'applicazione proiettiva $[x : y : z] \mapsto [z : y : x]$ sposta la retta $z = 0$ nella retta $x = 0$, quindi non è affine. Infine, se $f(g \cdot F) = f(F)$ per ogni $g$ di un gruppo, allora vale per ogni $g$ di ciascun sottogruppo.
:::

La @fig:erl-hierarchy disegna la catena. Un teorema dimostrato con gli strumenti di un gruppo più grande è anche un teorema di ciascun gruppo più piccolo. Un teorema della geometria proiettiva, come il teorema di Pascal, vale nel piano affine e nel piano euclideo. Un teorema della geometria euclidea non è per forza un teorema della geometria affine: può parlare di una proprietà, come un angolo retto, che una trasformazione affine non conserva.

::: figure fig:erl-hierarchy {fig=g2-erl-hierarchy width=0.9}
La catena dei gruppi del piano nel @thm:erl-hierarchy, dal più piccolo in basso al più grande in alto, con gli invarianti che ogni gruppo aggiunge a quello che sta sopra. Ogni freccia è un'inclusione di gruppi.
:::

## Spostare una dimostrazione

La catena aiuta anche all'interno di una geometria. Per dimostrare una proprietà invariante, possiamo prima spostare la figura in una posizione in cui la dimostrazione è breve.

::: proposition prop:erl-transfer (Dimostrazione su una figura per ogni orbita)
Sia $G$ un gruppo che agisce su un insieme $\mathcal{F}$ di figure, e sia $P$ una proprietà invariante di queste figure. Se $P$ vale per una figura di ogni orbita, allora $P$ vale per tutte le figure di $\mathcal{F}$. In particolare, se $G$ agisce transitivamente su $\mathcal{F}$, basta dimostrare $P$ per una sola figura.
:::

::: proof
Sia $F$ un elemento di $\mathcal{F}$. La sua orbita contiene una figura $F_0$ per cui $P$ vale, quindi $F = g \cdot F_0$ per un qualche $g$. Poiché $P$ è invariante, $P(F) = P(g \cdot F_0) = P(F_0)$, che è vera.
:::

::: lean prop:erl-transfer
:::

Più grande è il gruppo, meno orbite ci sono, e meno casi speciali bisogna dimostrare. Quindi scegliamo il gruppo più grande che conserva la proprietà.

::: example ex:erl-medians (Le mediane si incontrano)
Sia $\mathcal{F}$ l'insieme dei triangoli del piano, e sia $P$ la proprietà che le tre mediane si incontrano in un punto e che questo punto divide ogni mediana nel rapporto $2 : 1$. Le trasformazioni affini conservano rette, punti medi e rapporti su una retta (@prop:afg-ratio-kept), quindi $P$ è una proprietà invariante della geometria affine. Per il @thm:afg-maps-basis il gruppo $\mathrm{AGL}_2(\mathbb{R})$ agisce transitivamente sui triangoli. Quindi basta dimostrare $P$ per il triangolo equilatero con vertici $A = (1, 0)$, $B = (-\tfrac12, \tfrac{\sqrt 3}{2})$ e $C = (-\tfrac12, -\tfrac{\sqrt 3}{2})$. Il punto medio di $BC$ è $(-\tfrac12, 0)$, quindi la mediana da $A$ è il segmento dell'asse $x$ da $(1, 0)$ a $(-\tfrac12, 0)$, e passa per $0$ con rapporto $1 : \tfrac12 = 2 : 1$. La rotazione di $2\pi/3$ attorno a $0$ permuta $A$, $B$ e $C$ e manda le mediane le une nelle altre, quindi tutte e tre passano per $0$ con lo stesso rapporto. La @fig:erl-transfer mostra il trasferimento.
:::

::: figure fig:erl-transfer {fig=g2-erl-transfer width=0.9}
A sinistra: il triangolo equilatero, le cui mediane si incontrano nel suo centro e sono i suoi assi di simmetria. A destra: la sua immagine mediante una trasformazione affine $f$. Le mediane vanno in mediane, poiché $f$ conserva i punti medi, quindi si incontrano ancora, in $f(0)$, nel rapporto $2 : 1$.
:::

Il Capitolo 5 ha dimostrato lo stesso risultato con le coordinate baricentriche (@prop:afg-centroid). Qui la dimostrazione non richiede nessun calcolo, solo la simmetria di un triangolo. Lo stesso metodo non funziona per le altezze, che pure si incontrano: una trasformazione affine non manda le altezze in altezze, quindi la proprietà non è affine, e non possiamo ridurla al triangolo equilatero.

::: example ex:erl-pascal-circle (Pascal da una circonferenza)
Il teorema di Pascal (@thm:pmap-pascal) parla di sei punti su una conica e delle rette per essi, quindi è una proprietà invariante della geometria proiettiva. Per il @thm:pmap-conic-normal-form ogni conica è l'immagine di ogni altra conica mediante una trasformazione proiettiva, che porta sei punti su una conica in sei punti sull'altra. Quindi basta dimostrare il teorema di Pascal per sei punti su una sola conica, per esempio la circonferenza unitaria. Sulla circonferenza possiamo usare gli strumenti della geometria euclidea, come gli angoli alla circonferenza, anche se il teorema non parla di angoli.
:::

::: check chk:erl-hierarchy
1. «Il punto $M$ è il punto medio di $AB$» è una proprietà invariante di $\mathrm{PGL}_3(\mathbb{R})$ sulle figure della carta?
2. Quale gruppo della catena è il più grande che conserva la proprietà «le rette $\ell$ e $m$ sono parallele»?
3. Perché non possiamo dimostrare che le bisettrici di un triangolo si incontrano spostando il triangolo in uno equilatero?
:::
