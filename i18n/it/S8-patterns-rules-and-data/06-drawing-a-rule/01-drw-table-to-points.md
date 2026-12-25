---
title: Da una tabella ai punti
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/01-drw-table-to-points.md
source_hash: "2ceb55f6"
translator: agent
reviewed_by: ""
---

Ogni colonna di una tabella delle entrate e delle uscite ha due numeri: un'entrata e la sua uscita. Prendi l'entrata come prima coordinata e l'uscita come seconda. Quindi ogni colonna è un punto. La @fig:drw-plot mostra la tabella degli stecchini, $3n + 1$, e i suoi punti.

::: figure fig:drw-plot {fig=s8-drw-plot width=1}
La tabella di $3n + 1$ e i suoi punti. La colonna con entrata 3 e uscita 10 diventa il punto $(3, 10)$: 3 in orizzontale e 10 in verticale. La linea verticale ha un passo di 2.
:::

Le uscite della tabella arrivano fino a 16. Con un quadretto per ogni unità la griglia non starebbe nella pagina. Così Kim usa una scala con passo 2 sulla linea verticale: ogni quadretto verso l'alto vale 2 stecchini. Il punto $(3, 10)$ si trova allora 5 quadretti più in alto. La scala orizzontale ha invece un passo di 1.

::: example ex:drw-plot-cards (Disegnare una tabella)
Un negozio vende cartoline a 2 l'una. La tabella ha le entrate 1, 2, 3, 4 e le uscite 2, 4, 6, 8. I punti sono $(1, 2)$, $(2, 4)$, $(3, 6)$ e $(4, 8)$. Con 0 cartoline paghi 0, quindi anche l'origine $(0, 0)$ appartiene alla regola.
:::

::: example ex:drw-names (Nomi sulle linee)
Scrivi il nome dell'entrata sotto la linea orizzontale, per esempio «numero di quadrati». Scrivi il nome dell'uscita accanto alla linea verticale, per esempio «numero di stecchini». Così chi legge sa che cosa significa ogni punto.
:::

::: pitfall pit:drw-swap (L'entrata va in orizzontale)
Ben segna la colonna «3 quadrati, 10 stecchini» come $(10, 3)$. L'entrata è la prima coordinata, quindi va in orizzontale. L'uscita va in verticale. Il punto è $(3, 10)$.
:::

::: pitfall pit:drw-uneven (Spazi che non valgono lo stesso)
Lan scrive 0, 2, 4, 10, 16 sulla linea verticale, con spazi uguali. Quindi un quadretto vale 2 stecchini in un punto e 6 in un altro, e il disegno è sbagliato. Tutti gli spazi di una scala devono valere lo stesso numero.
:::

::: check chk:drw-table-to-points
1. Scrivi i punti della tabella di «$\times 2$, poi $+ 1$» per le entrate da 1 a 4.
2. Su una griglia la cui linea verticale ha un passo di 5, a quanti quadretti di altezza si trova il punto $(2, 15)$?
3. Disegna su carta quadrettata i punti della tabella delle cartoline dell'@ex:drw-plot-cards.
:::
