---
title: Orientazione
source: content/G3-curves-and-surfaces/03-regular-surfaces/05-rsf-orientation.md
source_hash: "3dee7e30"
translator: agent
reviewed_by: ""
---

In ogni punto di una superficie regolare esistono due normali unitarie, date dall'@eq:rsf-unit-normal. Un'orientazione sceglie una delle due in ogni punto, in modo continuo. In N2 una [[surface-orientation|orientazione]] di una superficie era una normale unitaria continua nei suoi punti regolari (@def:orientation-surface). Qui la definiamo per una superficie regolare e la colleghiamo alle carte di un atlante.

## Campi di normali unitarie

::: definition def:rsf-unit-normal-field (Campo di normali unitarie)
Sia $S$ una superficie regolare e $A$ un insieme aperto di $S$. Un **campo di normali unitarie** su $A$ è un'applicazione continua $\mathbf{N} \colon A \to \mathbb{R}^3$ tale che $\mathbf{N}(\mathbf{p})$ è un versore ortogonale a $T_{\mathbf{p}}S$ per ogni $\mathbf{p} \in A$.
:::

::: lean def:rsf-unit-normal-field
:::

::: definition def:rsf-orientable (Superficie orientabile)
Una superficie regolare $S$ è **orientabile** quando esiste un campo di normali unitarie su tutto $S$. Una scelta di un campo di questo tipo è un'[orientazione]{.idx} di $S$, e una superficie con un'orientazione è una [superficie orientata]{.idx}.
:::

::: lean def:rsf-orientable
:::

Ogni carta $\mathbf{x} \colon U \to S$ determina un campo di normali unitarie su $\mathbf{x}(U)$,
$$ \mathbf{N}_{\mathbf{x}} = \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} \circ \mathbf{x}^{-1} , $$ {#eq:rsf-chart-normal}
che è liscio, poiché $\mathbf{x}^{-1}$ è la restrizione dell'applicazione liscia $\mathbf{G}$ del @lem:rsf-smooth-inverse. Quindi ogni superficie è orientabile in un intorno di ogni suo punto, e resta da capire se le normali locali si incollano bene. Se $\mathbf{N}$ è un campo di normali unitarie su $\mathbf{x}(U)$ e $U$ è [[path-connected|connesso per archi]], allora la funzione $\mathbf{N} \cdot \mathbf{N}_{\mathbf{x}}$ è continua e assume solo i valori $\pm 1$. Per la @prop:path-connected-ivt è costante, quindi $\mathbf{N} = \mathbf{N}_{\mathbf{x}}$ oppure $\mathbf{N} = -\mathbf{N}_{\mathbf{x}}$ su tutto $\mathbf{x}(U)$. In particolare, ogni campo di normali unitarie è liscio.

::: theorem thm:rsf-orientable-atlas (Orientazione e atlanti)
Una superficie regolare $S$ è orientabile se e solo se ha un atlante in cui ogni cambio di parametri tra due carte ha determinante jacobiano positivo dove è definito.
:::

::: proof
Supponiamo che l'atlante abbia questa proprietà. Su $\mathbf{x}(U)$ poniamo $\mathbf{N} = \mathbf{N}_{\mathbf{x}}$. Se $\mathbf{p}$ appartiene anche a $\mathbf{y}(V)$, allora l'@eq:rsf-change-normal dà $\mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v$ con $\det(D\mathbf{h}) > 0$, quindi $\mathbf{N}_{\mathbf{y}}(\mathbf{p}) = \mathbf{N}_{\mathbf{x}}(\mathbf{p})$. Quindi $\mathbf{N}$ è ben definito su $S$ ed è continuo, poiché vicino a ogni punto coincide con la normale di una carta.

Viceversa, sia $\mathbf{N}$ un campo di normali unitarie su $S$. Consideriamo tutte le carte $\mathbf{x} \colon U \to S$ il cui dominio $U$ è un disco aperto. Queste coprono $S$, poiché la restrizione di una carta a un disco piccolo è ancora una carta. Un disco è connesso per archi, quindi $\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$ su $\mathbf{x}(U)$. Se il segno è $-$, sostituiamo $\mathbf{x}(u, v)$ con $\mathbf{x}(v, u)$ sul disco riflesso. Questo cambia il segno di $\mathbf{x}_u \times \mathbf{x}_v$. Ora $\mathbf{N}_{\mathbf{x}} = \mathbf{N}$ per ogni carta dell'atlante, e l'@eq:rsf-change-normal mostra che $\det(D\mathbf{h}) > 0$ per ogni cambio di parametri.
:::

Una superficie con una sola carta è orientabile, per esempio un grafico. Lo è anche una superficie con due carte la cui parte comune è connessa per archi. Il determinante jacobiano del loro cambio di parametri è continuo e diverso da $0$, quindi ha un solo segno, e scambiando $u$ e $v$ in una carta lo si rende positivo. L'@ex:rsf-sphere-orientation mostra questo per la sfera. Anche ogni insieme di livello è orientabile.

::: proposition prop:rsf-level-orientable (Gli insiemi di livello sono orientabili)
Sia $S = F^{-1}(c)$ con $c$ valore regolare di una funzione liscia $F$ su un insieme aperto di $\mathbb{R}^3$. Allora $\mathbf{N} = \nabla F / \lVert \nabla F \rVert$ è un campo di normali unitarie su $S$, quindi $S$ è orientabile.
:::

::: proof
L'applicazione $\mathbf{N}$ è continua, poiché $\nabla F$ è continua e non si annulla su $S$. Per il @cor:rsf-level-tangent, $\mathbf{N}(\mathbf{p})$ è ortogonale a $T_{\mathbf{p}}S$.
:::

::: lean prop:rsf-level-orientable
:::

::: example ex:rsf-sphere-orientation (Le due orientazioni della sfera)
Per $F = x^2 + y^2 + z^2$ il campo della @prop:rsf-level-orientable è $\mathbf{N}(\mathbf{p}) = \mathbf{p}$, la [normale esterna]{.idx}. La carta stereografica dal polo nord, l'@eq:rsf-stereo-inverse, ha come normale $-\mathbf{p}$, e la carta dal polo sud ha $+\mathbf{p}$. L'atlante formato da queste due carte non ha la proprietà del @thm:rsf-orientable-atlas. Il suo cambio di parametri $\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$ è un'inversione rispetto alla circonferenza unitaria, e il suo determinante jacobiano è $-1/(\bar u^2 + \bar v^2)^2 < 0$. Se cambiamo $\bar v$ in $-\bar v$ nella seconda carta, il determinante diventa positivo.
:::

## La banda di Möbius

Sia $\mathbf{r}$ l'applicazione dell'@eq:surf-mobius, definita per ogni $u$ reale e per $|v| < \tfrac{1}{2}$, e sia $M$ la sua immagine, la [[mobius-band|banda di Möbius]] aperta senza bordo. La @fig:rsf-orientation la confronta con la sfera. L'applicazione soddisfa $\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$. Le sue restrizioni
$$ \mathbf{x} = \mathbf{r}\big|_{(0, 2\pi) \times (-\frac12, \frac12)} , \qquad \mathbf{y} = \mathbf{r}\big|_{(-\pi, \pi) \times (-\frac12, \frac12)} $$
sono iniettive e regolari, e sono carte di $M$. Insieme coprono $M$.

La parte comune $\mathbf{x}(U) \cap \mathbf{y}(V)$ è fatta di due pezzi. Nel pezzo dove $0 < u < \pi$ il cambio di parametri è l'identità, con determinante $+1$. Nel pezzo dove $\pi < u < 2\pi$ nella carta $\mathbf{x}$, un punto $\mathbf{r}(u, v)$ è $\mathbf{r}(u - 2\pi, -v)$ nella carta $\mathbf{y}$. Quindi il cambio è $(u, v) \mapsto (u - 2\pi, -v)$, con determinante $-1$. Se si cambia il segno di $v$ in una carta, i due determinanti si scambiano e il problema resta. È il segno dell'@eq:rsf-change-normal che la @prop:mobius-not-orientable ha trovato lungo la circonferenza centrale. La proposizione dimostra che $M$ non ha un campo di normali unitarie, quindi per il @thm:rsf-orientable-atlas nessun atlante di $M$ può evitarlo.

::: figure fig:rsf-orientation {fig=g3-rsf-orientation width=1.0}
A sinistra: il campo delle normali unitarie esterne sulla sfera. A destra: la banda di Möbius e la normale della carta lungo la sua circonferenza centrale. Dopo un giro la normale torna al punto di partenza con verso opposto.
:::

La banda di Möbius aperta non è un insieme chiuso di $\mathbb{R}^3$ e non è compatta. Non è un caso. Ogni superficie regolare compatta in $\mathbb{R}^3$ è orientabile [@samelson1969]. Quindi una superficie compatta senza orientazione, come il piano proiettivo o la bottiglia di Klein, non è una superficie regolare in $\mathbb{R}^3$. Si può immergere in $\mathbb{R}^3$, ma allora incontra se stessa.

::: check chk:rsf-orientation
1. Dai un campo di normali unitarie sul cilindro $x^2 + y^2 = 1$.
2. Dimostra che la carta $\mathbf{x}(u, v) = (u, v, f(u, v))$ dà la normale verso l'alto.
3. Perché la dimostrazione del @thm:rsf-orientable-atlas usa carte su dischi, e non su insiemi aperti qualsiasi?
:::
