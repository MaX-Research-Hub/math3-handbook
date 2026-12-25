---
title: Filtri, ultrafiltri, club e lemma di Fodor
source: content/F3-set-theory/09-filters-clubs/index.md
source_hash: "da05dc90"
translator: agent
reviewed_by: ""
---

Sia $f$ una funzione che manda ogni ordinale limite numerabile non nullo $\alpha$ in un ordinale $f(\alpha) < \alpha$. Ogni valore è minore del proprio argomento, quindi $f$ preme verso il basso gli ordinali limite. Il lemma di Fodor dice che $f$ non può sparpagliarli: c'è un singolo valore $\gamma$ assunto su un insieme che è grande in un senso preciso, come mostra la @fig:club-opening. Questo capitolo rende precise le parole «insieme grande» e dimostra il lemma di Fodor.

::: figure fig:club-opening {fig=f3-club-opening width=0.9}
Una funzione regressiva sugli ordinali limite. Sopra ogni ordinale limite $\alpha$, una freccia scende dalla diagonale all'altezza $f(\alpha) < \alpha$. Il lemma di Fodor dice che c'è un valore $\gamma$, qui in colore, assunto su un insieme stazionario.
:::

Una famiglia di insiemi grandi è un filtro. Le prime tre sezioni studiano i filtri su un insieme arbitrario: i filtri principali, gli insiemi cofiniti e gli ultrafiltri, che decidono per ogni insieme se è grande. Gli ultrafiltri esistono per il lemma di Zorn. Danno i limiti di successioni limitate e una dimostrazione breve del teorema di Ramsey per le coppie. Le ultime sezioni lavorano su un cardinale regolare più che numerabile $\kappa$, come $\omega_1$. Lì gli insiemi chiusi e non limitati, o club, generano un filtro. Gli insiemi che intersecano ogni club sono gli insiemi stazionari, e il lemma di Fodor è un teorema su di essi. Il teorema di Ulam chiude il capitolo: nessun ultrafiltro su $\omega_1$ è allo stesso tempo non principale e chiuso per intersezioni numerabili.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se una famiglia di insiemi è un filtro, un ideale o un ultrafiltro, ed elencare i filtri su un insieme finito con l'@alg:club-filters e l'@alg:club-ultrafilters;
- dimostrare che ogni ultrafiltro su un insieme finito è principale e che ogni filtro si estende a un ultrafiltro;
- prendere il limite di una successione limitata lungo un ultrafiltro e dimostrare il teorema di Ramsey per le coppie con un ultrafiltro non principale;
- dimostrare che meno di $\kappa$ club in un $\kappa$ regolare più che numerabile hanno per intersezione un club e che l'intersezione diagonale di $\kappa$ club è un club;
- distinguere gli insiemi stazionari dai club e dimostrare il lemma di Fodor;
- dimostrare il teorema di Ulam con la matrice di Ulam;
- leggere i nomi in Mathlib `Filter`, `Ultrafilter`, `IsClub`, `IsStationary` ed `exists_isStationary_preimage_singleton`.

## Prerequisiti

Ti servono gli insiemi finiti e numerabili del Capitolo 10 di F1 (@def:finite-set, @def:countable). Ti servono gli ordinali, gli ordinali limite e gli estremi superiori del Capitolo 3 (@def:wo-ordinal, @def:wo-limit, @prop:wo-sup), le funzioni normali del Capitolo 4 (@def:tfr-normal, @thm:tfr-fixed-point) e gli aleph del Capitolo 6 (@def:crd-aleph). Ti servono il lemma di Zorn e le unioni numerabili del Capitolo 7 (@thm:cho-zorn, @prop:cho-countable-union), la cofinalità e i cardinali regolari del Capitolo 8 (@def:cof-cofinality, @def:cof-regular, @thm:cof-successor-regular).
