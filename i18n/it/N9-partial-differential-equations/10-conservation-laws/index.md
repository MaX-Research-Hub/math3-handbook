---
title: Leggi di conservazione, urti e soluzioni entropiche
source: content/N9-partial-differential-equations/10-conservation-laws/index.md
source_hash: "96e2e9f2"
translator: agent
reviewed_by: ""
---

Le automobili si avvicinano a un semaforo su una strada a una sola corsia. Il semaforo diventa rosso. La prima automobile si ferma, la successiva si ferma dietro la prima, e la coda cresce. Nessuna automobile si muove mai all'indietro, ma la fine della coda sì: si muove verso le automobili che arrivano. Quando il semaforo diventa verde, un secondo segnale si propaga all'indietro attraverso la coda, e le automobili si mettono in moto una dopo l'altra. La @fig:pcs-opening mostra le traiettorie delle automobili.

::: figure fig:pcs-opening {fig=n9-pcs-opening width=0.85}
Traiettorie delle automobili nel modello della @sec:pcs-opening, con la posizione $x$ in orizzontale e il tempo $t$ in verticale. Il semaforo in $x = 0$ è rosso per $0 < t < 3$ (segmento spesso). Le automobili arrivano con densità $\frac14$ del valore massimo, e con velocità $\frac34$. La fine della coda si muove all'indietro con velocità $\frac14$ (linea spessa a sinistra), fino al punto $(-1, 4)$ dove l'ultima automobile della coda inizia a muoversi. Dopo questo punto la linea spessa è la curva $x = \frac12 (t - 3) - \frac32 \sqrt{t - 3}$.
:::

Alla fine della coda la densità delle automobili salta. L'equazione del traffico, $u_t + f(u)_x = 0$, contiene derivate, e in un salto le derivate non esistono. Quindi serve una nozione più ampia di soluzione, e questo capitolo trova quella giusta.

Il primo tentativo è provare l'equazione con funzioni test lisce. Dà la velocità di un salto, ma ammette troppe soluzioni per gli stessi dati iniziali. Una piccola viscosità, presente in ogni fluido reale, ne seleziona una. La scelta si può scrivere come una famiglia di disuguaglianze. Queste portano al teorema centrale del capitolo: due soluzioni non si allontanano mai in media. Per $f$ convessa la soluzione è data da una formula con un minimo, quella del Capitolo 9.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un bilancio su una retta come legge di conservazione;
- calcolare la velocità di un salto e verificare se una funzione con salti è una soluzione;
- decidere quali salti sono ammessi, per $f$ convessa, concava e generale;
- dimostrare che la soluzione è unica e dipende continuamente dai dati;
- risolvere il problema di Riemann e seguire gli urti che si incontrano tra loro o con un ventaglio;
- calcolare la soluzione per $f$ convessa da un minimo, e descriverla per tempi lunghi;
- spiegare con una formula esatta come una piccola viscosità porta a un urto;
- programmare uno schema che fa muovere gli urti con la velocità corretta.

## Prerequisiti

Dal Capitolo 2 ti servono il tempo di rottura (@thm:pfo-breaking) e lo schema upwind (@sec:pfo-upwind). Dal Capitolo 5 ti serve la soluzione del problema di Cauchy per l'equazione del calore (@thm:pht-cauchy), e dal Capitolo 9 la formula di Hopf-Lax (@thm:phj-hopf-lax) con la funzione $L$ (@prop:phj-duality) e il teorema di Rademacher (@prop:phj-rademacher).

Le dimostrazioni della @sec:pcs-contraction e della @sec:pcs-lax-oleinik usano l'integrale di Lebesgue di N6: il teorema di Fubini (@thm:fub-fubini), la convergenza dominata (@thm:mct-dominated), i punti di Lebesgue (@thm:ldiff-lebesgue-differentiation), la continuità delle traslazioni in $L^1$ (@prop:lsp-translation) e i [[mollifier|mollificatori]] (@prop:lsp-mollify).

Tutte le funzioni sono reali e c'è una sola variabile spaziale $x$. Una *funzione test* su un aperto $D$ del piano $(x, t)$ è una funzione di classe $C^1$ il cui supporto è compatto e contenuto in $D$. Scriviamo $\iint$ per l'integrale su tutti gli $x$ e su tutti i $t > 0$. Per una funzione limitata con $|u| \le B$ e un flusso $f \in C^1(\mathbb{R})$, il numero
$$ M = \max_{|w| \le B} |f'(w)| $$ {#eq:pcs-speed-bound}
è una costante di Lipschitz di $f$ su $[-B, B]$. Sarà la velocità massima.
