---
title: Il teorema di Tychonoff
source: content/G1-topology/09-tychonoff/index.md
source_hash: "86edd39a"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 hai visto che il prodotto di due spazi compatti è compatto, e quindi anche il prodotto di un numero finito di spazi compatti. Questo capitolo dimostra lo stesso risultato per ogni famiglia di spazi compatti, con un insieme di indici qualsiasi. Il prodotto $[0, 1]^J$ di copie dell'intervallo unitario, una per ogni elemento di un insieme $J$, è quindi compatto. La @fig:tych-opening mostra un aperto della base di questo cubo. Vincola un numero finito di coordinate e lascia libere tutte le altre.

::: figure fig:tych-opening {fig=g1-tych-opening width=0.9}
Un aperto della base di $[0, 1]^J$, con ogni coordinata disegnata come un intervallo verticale. L'insieme vincola le coordinate $j_1$, $j_2$ e $j_3$ agli intervalli colorati e lascia libere tutte le altre coordinate. Un punto del cubo è una funzione su $J$, disegnata come un cammino che passa per un valore su ogni intervallo; il cammino a tratto pieno appartiene all'insieme, quello tratteggiato no.
:::

La dimostrazione è breve con gli strumenti del Capitolo 8. Un ultrafiltro sul prodotto dà un ultrafiltro su ogni fattore, ognuno di questi converge, e i limiti formano un punto a cui converge l'ultrafiltro iniziale. L'assioma di scelta entra in gioco due volte, e Kelley ha dimostrato che nessuna dimostrazione può farne a meno: il teorema di Tychonoff implica l'assioma di scelta. Le ultime sezioni usano il teorema. Dimostrano che i cubi di Cantor $\{ 0, 1 \}^J$ sono compatti, e che un grafo ha una $k$-colorazione quando ce l'ha ogni sua parte finita. Poi costruiscono la compattificazione più grande di uno spazio completamente regolare.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare il teorema di Tychonoff e spiegare perché il lemma del tubo e la topologia box non lo dimostrano;
- dimostrarlo con gli ultrafiltri e indicare dove entra in gioco l'assioma di scelta;
- dimostrare il lemma della sottobase di Alexander e usarlo per dare una seconda dimostrazione;
- dimostrare il teorema di Kelley secondo cui il teorema di Tychonoff implica l'assioma di scelta;
- usare la compattezza dei prodotti per dimostrare il teorema di de Bruijn ed Erdős e il teorema di compattezza della logica;
- costruire la compattificazione di Stone-Čech di uno spazio completamente regolare e di $\mathbb{N}$.

## Prerequisiti

Da F3 ti servono l'assioma di scelta, il lemma di Zorn e il lemma sugli ultrafiltri (@def:cho-choice-function, @thm:cho-zorn, @thm:club-ultrafilter-exists). Da N3 ti servono l'insieme di Cantor e il cubo di Hilbert (@def:cpt-cantor-set, @prop:cpt-cantor-digits, @def:cpt-hilbert-cube). Dai Capitoli 3 e 5 ti servono la topologia prodotto, il lemma del tubo e la compattezza con gli insiemi chiusi (@def:spq-product, @def:spq-box, @thm:tcpt-tube, @thm:tcpt-finite-product, @thm:tcpt-fip, @thm:tcpt-homeomorphism). Dai Capitoli 7 e 8 ti servono l'immersione in un cubo e la compattezza con gli ultrafiltri (@thm:ury-cube-embedding, @prop:fil-image-ultrafilter, @thm:fil-compact-ultrafilters).
