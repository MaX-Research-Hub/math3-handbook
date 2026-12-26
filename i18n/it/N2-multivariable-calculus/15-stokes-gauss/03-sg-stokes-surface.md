---
title: Superfici fatte di pezzi
source: content/N2-multivariable-calculus/15-stokes-gauss/03-sg-stokes-surface.md
source_hash: "5a2f755f"
translator: agent
reviewed_by: ""
---

Una sfera, un cilindro con il suo coperchio, o la superficie di una lattina, non possono essere date da un unico pezzo regolare. Tagliamo una superficie di questo tipo in pezzi, applichiamo il @thm:stokes-patch a ogni pezzo e sommiamo. I flussi si sommano dando il flusso attraverso la superficie intera. Gli integrali di linea si sommano dando l'integrale di linea lungo il bordo della superficie intera, perché ogni bordo interno è percorso due volte, una volta in ciascun verso, e i due contributi si annullano a vicenda. La @fig:sg-stokes-cancellation mostra questo per una superficie divisa in quattro pezzi.

::: figure fig:sg-stokes-cancellation {fig=n2-stokes-cancellation width=0.75}
Una superficie divisa in quattro pezzi, ciascuno con la sua curva di bordo, disegnata un po' all'interno del pezzo. Tutti e quattro i pezzi hanno la normale rivolta verso l'alto. Lungo ogni bordo interno le due curve vicine sono percorse in versi opposti, quindi i loro integrali di linea si annullano a vicenda. Ciò che resta è il bordo esterno della superficie, percorso in senso antiorario visto dall'alto.
:::

## L'orientazione del bordo

Perché i contributi si annullino, le orientazioni dei pezzi devono combaciare. Questo richiede una superficie orientabile e un verso sul suo bordo compatibile con l'orientazione.

::: definition def:sg-induced-orientation (Orientazione indotta del bordo) {lean="none: the definition uses a vector that points into a curved surface, which this library has not defined yet"}
Sia $S$ una superficie con orientazione $\mathbf{n}$, il cui bordo $\partial S$ è un'unione di un numero finito di curve chiuse di classe $C^1$ a tratti. Un verso su queste curve è l'**orientazione indotta** se, in ogni punto $\mathbf{p}$ di $\partial S$ in cui la curva ha una velocità $\mathbf{v} \ne \mathbf{0}$, il vettore $\mathbf{n}(\mathbf{p}) \times \mathbf{v}$ punta verso l'interno di $S$. Indichiamo con $\partial S$ il bordo con questo verso.
:::

Per il piano $xy$ con $\mathbf{n} = \mathbf{e}_3$, il vettore $\mathbf{e}_3 \times \mathbf{v} = (-v_2, v_1, 0)$ è $\mathbf{v}$ ruotato di un quarto di giro in senso antiorario, quindi la definizione è quella della @def:positively-oriented-boundary. Per un pezzo su un rettangolo con $\mathbf{n} = \mathbf{N}/\lVert \mathbf{N} \rVert$, l'orientazione indotta è il verso della curva di bordo della @sec:sg-stokes-patch. A parole: se cammini lungo $\partial S$ con la testa nella direzione di $\mathbf{n}$, la superficie è alla tua sinistra. Se cambiamo $\mathbf{n}$ in $-\mathbf{n}$, anche il verso di $\partial S$ cambia, ed entrambi i membri della formula di Stokes cambiano segno.

::: theorem thm:stokes-surface (Teorema di Stokes) {lean="none: the statement uses surfaces made of several patches and the induced orientation, which this library has not defined yet"}
Sia $S$ una superficie compatta orientabile, fatta di un numero finito di pezzi regolari di classe $C^2$ che si incontrano solo lungo i loro bordi, con orientazione $\mathbf{n}$. Sia il suo bordo $\partial S$ un'unione di un numero finito di curve chiuse di classe $C^1$ a tratti, con l'orientazione indotta. Sia $\mathbf{F}$ di classe $C^1$ su un aperto che contiene $S$. Allora
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$ {#eq:sg-stokes}
:::

Non dimostriamo questo teorema in tutta la sua generalità. Supponiamo che i pezzi siano applicazioni su rettangoli, come nel @thm:stokes-patch. Supponiamo inoltre che ogni bordo interno sia l'immagine di un lato di due rettangoli, percorso in versi opposti. Allora la dimostrazione è la somma dell'@eq:sg-stokes-patch sui vari pezzi. Gli integrali di flusso si sommano per la @def:flux-integral, e gli integrali di linea sui bordi interni si annullano a vicenda. Una dimostrazione completa deve mostrare che ogni superficie del teorema si può dividere in questo modo, e richiede una nozione precisa di superficie con bordo. Questi sono strumenti del volume G4, *Varietà*. Per ogni superficie in questo capitolo diamo la suddivisione a mano.

Il teorema richiede un'orientazione. Il nastro di Möbius della @prop:mobius-not-orientable non è orientabile, quindi il flusso di un rotore attraverso il nastro non ha senso, e il @thm:stokes-surface non dice nulla.

## Conseguenze

Due superfici $S_1$ e $S_2$ con lo stesso bordo e lo stesso verso indotto sul bordo soddisfano
$$ \iint_{S_1} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_{S_2} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-same-boundary}
poiché entrambi i membri sono uguali allo stesso integrale di linea. Possiamo quindi scegliere la superficie più semplice, come nella @fig:sg-same-boundary.

::: example ex:sg-hemisphere-disc (Un emisfero e un disco)
Sia $\mathbf{F} = (y z, \ x z + x, \ x y)$ e sia $S$ l'emisfero superiore della sfera unitaria con la normale esterna. Il campo $(yz, xz, xy)$ è il gradiente di $xyz$, quindi ha rotore $\mathbf{0}$ per il @chk:sg-curl-div, e $\operatorname{curl} \mathbf{F} = \operatorname{curl}(0, x, 0) = (0, 0, 1)$. Il bordo di $S$ è la circonferenza unitaria, percorsa in senso antiorario visto dall'alto. Il disco unitario $D$ nel piano $xy$ con normale $\mathbf{e}_3$ ha lo stesso bordo con lo stesso verso. Su $D$ l'integrando è $\operatorname{curl} \mathbf{F} \cdot \mathbf{e}_3 = 1$, quindi
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_D 1 \, dA = \pi . $$
Il calcolo diretto sull'emisfero richiede la normale dell'@eq:surf-sphere-normal e dà lo stesso risultato (@exr:sg-hemisphere).
:::

Una [superficie chiusa]{.idx}, come una sfera o un toro, non ha bordo. Allora il primo membro dell'@eq:sg-stokes è 0:
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0 \quad \text{per ogni superficie chiusa orientata } S . $$ {#eq:sg-closed-curl}
Per la sfera possiamo vederlo con due pezzi. L'emisfero superiore e quello inferiore con la normale esterna hanno lo stesso bordo, l'equatore, ma con versi opposti. Visto dall'alto, il bordo dell'emisfero superiore è percorso in senso antiorario, e quello dell'emisfero inferiore in senso orario. Così i due flussi si annullano a vicenda.

Il teorema di Stokes si usa anche in senso inverso. Trasforma un integrale di linea difficile in un flusso attraverso una superficie a nostra scelta.

::: example ex:sg-stokes-ellipse (Un integrale di linea tramite un flusso)
Sia $C$ la curva in cui il piano $z = y$ interseca il cilindro $x^2 + y^2 = 1$, percorsa in senso antiorario visto dall'alto, e sia $\mathbf{F} = (-y^3, \ x^3, \ -z^3)$. La curva è un'ellisse, e una parametrizzazione diretta porta a un integrale di $\sin^4$ e $\cos^4$. È meglio fare così: sia $S$ la parte del piano interna al cilindro, il grafico di $f(x, y) = y$ sopra il disco unitario, con la normale verso l'alto $(0, -1, 1)$. Il suo bordo con l'orientazione indotta è $C$. Qui $\operatorname{curl} \mathbf{F} = (0, 0, 3x^2 + 3y^2)$, e per l'@eq:surf-graph-flux
$$ \oint_C \mathbf{F} \cdot d\mathbf{r} = \iint_{x^2 + y^2 \le 1} 3(x^2 + y^2) \, dA = \int_0^{2\pi} \int_0^1 3 s^3 \, ds \, d\theta = \frac{3\pi}{2} . $$
:::

::: pitfall pit:sg-stokes-orientation (Far combaciare la normale e il bordo)
Il segno nel teorema di Stokes dipende dalla corrispondenza tra $\mathbf{n}$ e il verso di $\partial S$. Con la normale esterna sull'emisfero superiore, l'equatore deve essere percorso in senso antiorario visto dall'alto, non in senso orario. Prima di usare il teorema, verifica la regola della mano destra in un punto del bordo.
:::

::: check chk:sg-stokes-surface
1. Sia $S$ la lattina chiusa del @chk:surf-integral, con la normale esterna, e sia $\mathbf{F} = (x^2 z, \ e^y, \ \sin(xz))$. Spiega senza calcolare perché $\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0$.
2. Sia $S$ la superficie laterale del cilindro $x^2 + y^2 = 1$, $0 \le z \le 1$, con la normale esterna. Il suo bordo è formato da due circonferenze. Trova i loro versi indotti.
:::
