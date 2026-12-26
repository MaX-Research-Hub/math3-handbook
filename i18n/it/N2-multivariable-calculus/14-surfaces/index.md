---
title: Superfici e integrali di superficie
source: content/N2-multivariable-calculus/14-surfaces/index.md
source_hash: "0005ca5f"
translator: agent
reviewed_by: ""
---

Una curva nello spazio è l'immagine di un intervallo tramite un'applicazione $\boldsymbol{\gamma}(t)$. Una superficie è l'immagine di una regione del piano tramite un'applicazione $\mathbf{r}(u, v)$ con due parametri. La sfera di raggio $a$ è l'immagine del rettangolo $[0, \pi] \times [0, 2\pi]$ tramite le coordinate sferiche, e un cilindro è l'immagine di un rettangolo tramite le coordinate cilindriche. Il grafico di una funzione $f(x, y)$ è l'immagine del suo dominio tramite $(x, y) \mapsto (x, y, f(x, y))$.

Nel Capitolo 3 abbiamo calcolato la lunghezza di una curva come $\int \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$: la velocità scalare dilata un piccolo pezzo $dt$ dell'intervallo in un pezzo di lunghezza $\lVert \boldsymbol{\gamma}' \rVert \, dt$ della curva. Per una superficie le due derivate parziali $\mathbf{r}_u$ e $\mathbf{r}_v$ svolgono il ruolo della velocità. Un piccolo rettangolo $du \, dv$ del dominio diventa un pezzo curvo della superficie che è vicino al parallelogramma su $\mathbf{r}_u \, du$ e $\mathbf{r}_v \, dv$, come mostra la @fig:surf-area-element. Per A1, l'area di quel parallelogramma è la lunghezza del prodotto vettoriale $\mathbf{r}_u \times \mathbf{r}_v$. Quindi l'area della superficie è
$$ \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv . $$

::: figure fig:surf-area-element {fig=n2-surface-area-element width=0.95}
L'elemento d'area. A sinistra, un piccolo rettangolo di lati $\Delta u$ e $\Delta v$ nel dominio dei parametri. A destra, la sua immagine sulla superficie, un pezzo curvo con il vertice $\mathbf{r}(u_0, v_0)$, e il parallelogramma su $\Delta u \, \mathbf{r}_u$ e $\Delta v \, \mathbf{r}_v$ nel piano tangente. L'area del parallelogramma è $\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, \Delta u \, \Delta v$.
:::

Il prodotto vettoriale $\mathbf{r}_u \times \mathbf{r}_v$ è anche ortogonale alla superficie, e la sua direzione dà alla superficie un lato. Con questo vettore definiamo il flusso di un campo vettoriale attraverso una superficie: la quantità di fluido che attraversa la superficie nell'unità di tempo. Il flusso richiede una scelta del lato, e vediamo che alcune superfici, come il nastro di Möbius, non permettono una scelta continua. Alla fine mostriamo che area e flusso non dipendono dalla parametrizzazione, ma solo dalla superficie e dal suo lato.

Questo capitolo prepara il Capitolo 15. Il teorema di Stokes trasforma il flusso di un rotore attraverso una superficie in un integrale di linea lungo il suo bordo. Il teorema di Gauss trasforma il flusso attraverso una superficie chiusa in un integrale triplo sul solido che la superficie racchiude.

## Obiettivi

Dopo questo capitolo sai:

- parametrizzare grafici, sfere, cilindri, coni, tori e superfici di rotazione, e stabilire se una parametrizzazione è regolare;
- calcolare il vettore normale $\mathbf{r}_u \times \mathbf{r}_v$ e il piano tangente di una superficie parametrizzata;
- calcolare l'area di una superficie, e spiegare perché i poliedri inscritti non la definiscono;
- calcolare integrali di superficie di funzioni, come la massa e il centro di massa di un guscio sottile;
- orientare una superficie, calcolare il flusso di un campo vettoriale attraverso di essa, e spiegare perché il nastro di Möbius non ha orientazione;
- dimostrare che area e flusso non dipendono dalla parametrizzazione.

## Prerequisiti

Da A1 servono il prodotto vettoriale, la sua lunghezza come area di un parallelogramma, e il prodotto misto (@def:cross-product, @prop:cross-rules, @prop:cross-orthogonal, @prop:triple-product). Dal Capitolo 3 servono le curve parametrizzate e la loro lunghezza (@def:parametrized-curve, @thm:arc-length-integral). Dai Capitoli 4 e 5 servono le derivate parziali, le funzioni di classe $C^1$, il piano tangente a un grafico, la regola della catena e le coordinate sferiche (@def:partial-derivative, @def:class-c1-rn, @def:tangent-plane, @thm:chain-rule-rn, @def:spherical-map).

Dal Capitolo 10 serve l'integrale su una regione (@def:integral-over-region, @thm:fubini-region). Dal Capitolo 11 servono il teorema di cambio di variabili e le coordinate polari (@def:diffeomorphism, @thm:change-of-variables, @thm:polar-integral). Dal Capitolo 12 servono i campi vettoriali (@def:vector-field).
