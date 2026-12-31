---
title: Dualità di Poincaré
source: content/G5-algebraic-topology/11-poincare-duality/index.md
source_hash: "95bc6e75"
translator: agent
reviewed_by: ""
---

Taglia il toro in $14$ triangoli con $7$ vertici e $21$ lati. Metti un nuovo vertice in ogni triangolo, unisci i nuovi vertici di due triangoli con un lato in comune e guarda le facce del nuovo grafo. Intorno a ogni vecchio vertice c'è un esagono (@fig:pdual-opening). I numeri $7, 21, 14$ diventano $14, 21, 7$, e la dimensione $k$ diventa la dimensione $2 - k$. Poincaré vide in questo scambio il motivo per cui i numeri di Betti di una varietà chiusa orientabile si leggono allo stesso modo nei due versi.

::: figure fig:pdual-opening {fig=g5-pdual-opening width=0.8}
Il toro con $7$ vertici, disegnato nel piano. I punti con la stessa etichetta sono lo stesso punto del toro. Il grafo duale ha un vertice in ogni triangolo e un lato attraverso ogni lato. Taglia il toro in $7$ esagoni, uno intorno a ogni vecchio vertice. L'esagono tratteggiato è la cella duale del vertice $0$.
:::

Questo capitolo dimostra la dualità di Poincaré per tutte le varietà chiuse, con l'omologia singolare al posto delle celle duali. Un orientamento è una scelta coerente di generatori dei gruppi di omologia locale, e determina una classe fondamentale $[M] \in H_n(M)$. Il prodotto cap con $[M]$ manda $H^k(M)$ in $H_{n-k}(M)$, e il teorema principale afferma che questa applicazione è un isomorfismo.

La Sezione 11.1 calcola le celle duali di una superficie triangolata. La Sezione 11.2 definisce gli orientamenti, e la Sezione 11.3 costruisce la classe fondamentale. La Sezione 11.4 definisce il prodotto cap, e la Sezione 11.5 dimostra il teorema di dualità per induzione sugli insiemi aperti. La Sezione 11.6 trae le conseguenze: i numeri di Betti, la forma di intersezione, l'anello di $\mathbb{C}P^n$ e la caratteristica di Eulero in dimensioni dispari. La Sezione 11.7 collega la teoria agli orientamenti differenziabili e alla coomologia di de Rham di G4.

## Obiettivi

Dopo questo capitolo potrai:

- costruire le celle duali di una superficie triangolata e confrontare le sue matrici di bordo con quelle trasposte;
- definire orientamenti locali, orientamenti e il rivestimento doppio degli orientamenti, e stabilire quando una varietà è orientabile;
- costruire la classe fondamentale di una varietà chiusa e calcolarla per una superficie triangolata;
- calcolare prodotti cap e usare la loro formula di bordo, la loro naturalità e la loro relazione con i prodotti cup;
- enunciare e dimostrare la dualità di Poincaré per varietà orientabili, con i supporti compatti nel caso non compatto;
- usare la dualità per calcolare numeri di Betti, forme di intersezione, l'anello di $\mathbb{C}P^n$ e la caratteristica di Eulero di varietà di dimensione dispari.

## Prerequisiti

Ti servono le varietà topologiche e gli insiemi diretti da G1 (@def:ury-manifold e [[directed-set|insiemi diretti]]). Dal Capitolo 4 ti serve il numero di fogli di un rivestimento (@prop:covr-sheets). Dai Capitoli da 6 a 8 ti servono l'omologia simpliciale e singolare (@thm:shom-simplicial-singular), l'omologia relativa, l'escissione e la successione di Mayer-Vietoris (@def:exc-relative, @thm:exc-excision, @thm:exc-mayer-vietoris), l'omologia locale (@def:exc-local-homology, @prop:exc-manifold-local) e l'omologia cellulare (@thm:cell-cellular-singular). Dal Capitolo 9 ti servono la coomologia e il teorema dei coefficienti universali (@def:coh-cohomology, @thm:coh-uct), e dal Capitolo 10 il prodotto cup (@def:cup-cup, @thm:cup-properties). Da A2 ti servono le [[bilinear-form|forme bilineari]] e la loro segnatura (@def:form-bilinear, @def:form-signature).
