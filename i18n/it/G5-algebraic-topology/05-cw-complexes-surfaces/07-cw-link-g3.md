---
title: "Collegamento: genere e superfici differenziabili"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/07-cw-link-g3.md
source_hash: "a2d255c3"
translator: agent
reviewed_by: ""
---

G3 classifica le superfici compatte in $\mathbb{R}^3$ con il loro genere, con gli strumenti del calcolo differenziale. Questa sezione confronta quel teorema con il @thm:cw-classification. Il resto del volume non ne dipende.

## Genere, manici e parole {#sec:cw-link-genus link=G3}

Una superficie compatta e connessa $S$ in $\mathbb{R}^3$ nel senso di G3 è una superficie chiusa nel senso della @sec:cw-surfaces. È di Hausdorff e a base numerabile come sottospazio di $\mathbb{R}^3$, e le sue carte la rendono localmente euclidea. G3 la triangola con triangoli curvilinei lisci (@def:ggb-triangulation), e il @thm:ggb-triangulations-exist afferma che una tale triangolazione esiste. Questa è la forma differenziabile del @thm:cw-rado.

Una triangolazione nel senso di G3 è una famiglia di parole nel senso della @def:cw-polygon-word. Assegna a ogni lato una lettera e una direzione, e leggi i tre lati di ogni triangolo percorrendone il bordo. Ogni lato appartiene esattamente a due triangoli, quindi ogni lettera compare due volte. Sia $W$ la famiglia delle parole. I triangoli sono dischi chiusi con tre lati, e si incollano in una biiezione continua $X_W \to S$. Una biiezione continua da uno spazio compatto a uno spazio di Hausdorff è un omeomorfismo, quindi $X_W \cong S$. La condizione 2 della @def:ggb-triangulation rende la triangolazione rigida, come nel paragrafo prima della @fig:cw-triangulation.

G3 lavora su una superficie orientata, con l'applicazione di Gauss $\mathbf{N}$. Ogni triangolo ha il bordo orientato positivamente. G3 dimostra che due triangoli con un lato comune lo percorrono in direzioni opposte. Quindi ogni lettera di $W$ compare una volta con esponente $+1$ e una volta con $-1$, e $W$ è orientabile. Una superficie compatta in $\mathbb{R}^3$ è sempre orientabile [@samelson1969]. Per il @cor:cw-distinct-surfaces, $S$ è omeomorfa a $S^2$ o a qualche $M_g$. Le superfici $N_h$ non compaiono in $\mathbb{R}^3$. Il riquadro (e) della @fig:cw-surface-list mostra la bottiglia di Klein come un tubo che attraversa se stesso proprio per questo motivo.

I due volumi misurano la superficie con lo stesso numero. G3 definisce $\chi(S) = V - E + F$ per una triangolazione liscia (@def:ggb-euler-characteristic), e il @thm:ggb-chi-invariant dimostra che questo numero non dipende dalla triangolazione né dal diffeomorfismo. Poiché $X_W \cong S$, il numero di G3 è $\chi(W)$, che il @cor:cw-distinct-surfaces chiama $\chi(S)$. G3 osserva che $\chi(S)$ non cambia nemmeno con omeomorfismi solo continui e rimanda la dimostrazione a questo volume. Il @cor:cw-distinct-surfaces dà questa dimostrazione. L'omologia non serve: il rango dell'abelianizzazione di $\pi_1(S)$ è $2 - \chi(S)$ per una $S$ orientabile.

G3 definisce il genere con i manici (@def:ggb-genus). La superficie $S$ ha genere $g$ se contiene $g$ manici disgiunti e togliendoli resta la sfera con $2g$ buchi. La @prop:ggb-genus-chi dimostra che una tale $S$ ha $\chi(S) = 2 - 2g$. Quindi il genere di G3 è il genere $g$ di $M_g$ nella @sec:cw-classification, e una superficie di genere $g$ in $\mathbb{R}^3$ è omeomorfa a $M_g$. G3 calcola anche che un manico costa $2$ in $\chi$, con un tubo di sei triangoli. In termini di parole questo è la @prop:cw-sum-words: il blocco $c d c^{-1} d^{-1}$ aggiunge due lettere e nessuna classe di vertici, quindi $\chi$ cala di $2$.

Il @thm:ggb-classification dice più di quanto dimostra questo volume. Dà un diffeomorfismo, che è più forte di un omeomorfismo. Dal @cor:cw-distinct-surfaces, due superfici in $\mathbb{R}^3$ con lo stesso genere sono omeomorfe. Rendere l'omeomorfismo liscio richiede la teoria delle strutture differenziabili sulle superfici, che nessuno dei due volumi espone. Nell'altra direzione, il @thm:cw-classification copre tutte le superfici chiuse, anche quelle non differenziabili e quelle che non stanno in $\mathbb{R}^3$.

Il toro a sette vertici della @fig:ggb-seven-vertex è la triangolazione della @fig:cw-triangulation. Tutti e due usano i triangoli $\{ i, i + 1, i + 3 \}$ e $\{ i, i + 2, i + 3 \}$ modulo $7$. G3 li disegna su una striscia del reticolo triangolare, mentre la @fig:cw-triangulation li disegna sul quadrato $a b a^{-1} b^{-1}$. Il suo numero di vertici $7$ è il minimo per una triangolazione rigida del toro, per l'@exr:ggb-rado1925.
