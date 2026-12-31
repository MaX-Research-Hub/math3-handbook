---
title: "Curve nello spazio: torsione e teorema fondamentale"
source: content/G3-curves-and-surfaces/01-space-curves/index.md
source_hash: "4bc91631"
translator: agent
reviewed_by: ""
---

La curva della @fig:scv-opening sta su una sfera di raggio 2 e incontra se stessa una volta, nel punto $(2, 0, 0)$. In quattro punti è disegnato il triedro di Frenet: la tangente $\mathbf{T}$, la normale principale $\mathbf{N}$ e la binormale $\mathbf{B}$. Il grafico accanto mostra due funzioni del parametro. Sono la curvatura $\kappa$, che dice quanto rapidamente la curva si piega, e la torsione $\tau$, che dice quanto rapidamente esce dal piano in cui si piega. In questo capitolo dimostriamo che queste due funzioni dicono tutto della curva. Una curva con $\kappa > 0$ è determinata da $\kappa$ e $\tau$, a meno di una rotazione e di una traslazione, e ogni coppia di funzioni con $\kappa > 0$ viene da una curva.

::: figure fig:scv-opening {fig=g3-scv-opening width=1.0}
La curva di Viviani $(1 + \cos t, \sin t, 2\sin(t/2))$ sulla sfera di raggio 2, con il triedro di Frenet in quattro punti, e la sua curvatura $\kappa$ (linea continua) e la torsione $\tau$ (linea tratteggiata) come funzioni di $t$. Le linee punteggiate indicano i parametri dei quattro triedri.
:::

In N2 abbiamo incontrato la curvatura e la torsione di una curva parametrizzata per lunghezza d'arco, e le equazioni di Frenet che le legano. Qui le calcoliamo per un parametro qualsiasi, esaminiamo la forma di una curva vicino a un punto e poi dimostriamo il teorema fondamentale delle curve. La dimostrazione richiede un teorema sulle equazioni differenziali lineari, che dimostriamo anche lui. Le ultime sezioni usano il teorema: per le curve su una sfera, per le eliche, per le coppie di curve con le normali in comune, e in un programma che ricostruisce una curva a partire dalla sua curvatura e torsione.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$, $\kappa$ e $\tau$ di una curva regolare con un parametro qualsiasi;
- scrivere lo sviluppo di Taylor di una curva nel suo triedro di Frenet e dedurre le forme delle sue tre proiezioni;
- dimostrare che $\kappa$ è invariante per moti rigidi e che $\tau$ cambia segno per una riflessione;
- dimostrare esistenza e unicità per un sistema lineare di equazioni differenziali per iterazione di Picard;
- dimostrare il teorema fondamentale delle curve e riconoscere un'elica da $\kappa$ e $\tau$ costanti;
- stabilire se una curva sta su una sfera o è un'elica generalizzata, e calcolare evolventi ed evolute;
- ricostruire una curva da $\kappa$ e $\tau$ con il metodo di Runge-Kutta e mantenere il triedro ortonormale.

## Che cosa ti serve

Da N2 servono [[regular-curve|curve regolari]], [[arc-length|lunghezza d'arco]] e [[reparametrization|riparametrizzazione]] per lunghezza d'arco (@thm:arc-length-parametrization), e la [[curvature|curvatura]], il [[frenet-frame|triedro di Frenet]] e la [[torsion|torsione]] di una curva dello spazio con le equazioni di Frenet (@thm:frenet-equations), tutte cose del Capitolo 3. Da A1 servono il [[cross-product|prodotto vettoriale]] (@prop:cross-rules e @prop:cross-orthogonal), il [[determinant|determinante]] e le [[orthogonal-matrix|matrici ortogonali]] (@prop:orth-matrix-group). Da N1 serve la [[uniform-convergence|convergenza uniforme]], il criterio di Weierstrass (@thm:weierstrass-m-test) e l'[[picard-iteration|iterazione di Picard]] per un'equazione (@thm:picard-lindelof).
