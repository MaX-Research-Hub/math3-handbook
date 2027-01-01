---
title: Metà dei pixel
source: content/C5-data-analysis/12-matrix-completion/01-mcp-opening.md
source_hash: "e288a355"
translator: agent
reviewed_by: ""
---

Le cifre formano la matrice $X \in \mathbb{R}^{1797 \times 64}$, una per riga un'immagine di 8 per 8 con livelli di grigio da 0 a 16. Ha 115008 elementi. Nascondiamo alcuni elementi secondo una regola fissa. Siano $u_1, u_2, \dots$ i numeri uniformi del generatore SplitMix64 con seme 12, il generatore dei capitoli precedenti. L'elemento $(i, j)$, numerato a partire da 0, è osservato quando $u_{64 i + j + 1} < f$, per una frazione $f$ scelta. Con $f = \frac12$ restano 57646 elementi, il 50.1 per cento. Le maschere sono annidate: un elemento osservato con $f = 0.3$ è osservato anche con $f = 0.5$.

La regola non guarda i valori, quindi i valori mancanti sono completamente casuali nel senso della @def:dmx-missing-mechanisms. Un primo tentativo riempie ogni elemento nascosto con la media degli elementi osservati della sua colonna, come nella @prop:dmx-mean-imputation. Misuriamo un tentativo $\hat X$ con l'errore relativo sugli elementi nascosti,
$$ \frac{\lVert P_{\Omega^\perp}(\hat X - X) \rVert_F}{\lVert P_{\Omega^\perp}(X) \rVert_F} , $$ {#eq:mcp-test-error}
dove $P_{\Omega^\perp}$ conserva gli elementi nascosti e pone a zero gli altri. Le medie di colonna danno 0.555 con $f = \frac12$. Ignorano gli altri pixel della stessa immagine, che dicono molto su quelli nascosti.

## Basso rango

Le immagini sono simili. Le componenti principali del Capitolo 3 hanno mostrato che poche direzioni contengono gran parte della loro varianza. Ci aspettiamo quindi che $X$ sia vicina a una matrice di basso rango. Una matrice di rango $r$ e dimensione $n \times p$ è $A B^{\mathsf T}$ con $A$ di dimensione $n \times r$ e $B$ di dimensione $p \times r$, e ha $r(n + p - r)$ numeri liberi (@exr:mcp-degrees). Per le cifre e $r = 20$ questo dà 36820, meno dei 57646 numeri che osserviamo. Il conteggio non dimostra che gli elementi nascosti sono determinati, ma rende ragionevole la speranza.

Il **completamento di matrici** è il problema di determinare gli elementi nascosti di una matrice a partire da quelli osservati, nell'ipotesi che la matrice abbia rango basso o sia vicina a una matrice di rango basso. La @fig:mcp-error confronta le medie di colonna con soft-impute della @sec:mcp-soft-impute, eseguito sulle colonne centrate. Per $f = 0.3, 0.5$ e $0.7$ soft-impute ha errori 0.458, 0.406 e 0.366, mentre le medie di colonna danno 0.559, 0.555 e 0.554.

::: figure fig:mcp-error {fig=c5-mcp-error width=0.8}
L'errore relativo dell'@eq:mcp-test-error sugli elementi nascosti delle cifre in funzione della frazione osservata, per le medie di colonna (linea tratteggiata) e per soft-impute all'ultima penalità del suo percorso.
:::

Le cifre non sono esattamente di basso rango. La matrice centrata ha rango 61, e i suoi valori singolari, dopo i primi, diminuiscono lentamente. Quindi il completamento aiuta, ma non riproduce i pixel nascosti. Nella @sec:mcp-soft-impute una matrice simulata di rango esatto 5 viene completata con un errore relativo inferiore a $10^{-4}$.

L'applicazione più nota non riguarda le immagini. Un servizio di film in rete ha una matrice con una riga per ogni utente e una colonna per ogni film. Un elemento è la valutazione che un utente ha dato a un film. Ogni utente valuta pochi film, quindi quasi tutti gli elementi mancano, e non mancano a caso. Il servizio raccomanda i film con gli elementi completati più alti. Il modello di rango basso dice che pochi gusti spiegano le valutazioni.

::: check chk:mcp-opening
1. Con $f = \frac12$, quanti elementi delle cifre sono nascosti? Tre pixel sono uguali a 0 in ogni immagine. Che cosa mette la media di colonna nei loro elementi nascosti?
2. Quanti numeri liberi ha una matrice $1797 \times 64$ di rango 5?
3. Perché le valutazioni di un servizio di film non sono completamente casuali?
:::
