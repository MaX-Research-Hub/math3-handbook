---
title: Proj e morfismi proiettivi
source: content/G13-schemes/07-proj/index.md
source_hash: "2a109878"
translator: agent
reviewed_by: ""
---

La coppia $(2/3, 5/7)$ è un punto del piano affine su $\mathbb{Q}$. Non è un punto su $\mathbb{Z}$, e nessun denominatore comune aiuta, perché un multiplo della coppia è un altro punto. Sulla retta proiettiva la coppia $(2/3 : 5/7)$ è solo un rapporto. Possiamo moltiplicare per $21$, e il punto è $(14 : 15)$, con coordinate intere. Lo stesso vale per ogni punto razionale di $\mathbb{P}^n$ (@fig:prj-opening) e per ogni soluzione di equazioni omogenee.

::: figure fig:prj-opening {fig=g13-prj-opening width=0.95}
I $24$ punti di $\mathbb{P}^1(\mathbb{Q})$ con vettori interi primitivi le cui componenti hanno valore assoluto al più $4$. Ogni punto è una retta per l'origine, e segnaliamo uno dei suoi due vettori primitivi. I puntini piccoli sono vettori interi non segnalati. Sono $0$ e multipli di quelli segnalati.
:::

Quindi le equazioni omogenee su un anello definiscono schemi che non perdono punti in nessun primo. Questo capitolo li costruisce. L'input è un anello graduato $S_\bullet$, per esempio $\mathbb{Z}[x, y, z]/(x^2 + y^2 - z^2)$. L'output è uno schema $\operatorname{Proj} S_\bullet$. I suoi punti sono ideali primi omogenei, e le sue funzioni sono localmente frazioni con un numeratore e un denominatore dello stesso grado. Un anello graduato dice tutto questo in una volta, e non incolliamo $n + 1$ pezzi a mano ogni volta.

Il risultato principale è che i sottoschemi chiusi di $\mathbb{P}^n_S$ sono propri su $S$. Lo dimostriamo due volte. La prima dimostrazione è quella nota dal Capitolo 6: sposta un punto e prende il suo limite. La seconda elimina le coordinate e fornisce anche le equazioni dell'immagine di un chiuso. Poi usiamo un anello graduato di un altro tipo, la somma delle potenze di un ideale. Il suo Proj è uno scoppiamento, ora di un sottoschema chiuso e non solo di un punto. Alla fine del capitolo una trezza mostra che uno schema proprio può non essere proiettivo.

## Obiettivi

Dopo questo capitolo potrai:

- trovare i pezzi di $\operatorname{Proj} S_\bullet$ e i loro anelli, anche per coordinate con pesi;
- decidere se due ideali omogenei definiscono lo stesso sottoschema chiuso;
- prendere fibre e cambi di base di uno schema dato da equazioni omogenee;
- dimostrare in due modi che lo spazio proiettivo è proprio, e trovare le equazioni dell'immagine di un chiuso;
- incorporare prodotti di schemi proiettivi in uno spazio proiettivo;
- calcolare i pezzi di uno scoppiamento, il suo divisore eccezionale e una trasformata stretta;
- enunciare il lemma di Chow, e dire perché la trezza di Hironaka è propria e non proiettiva;
- calcolare una saturazione con basi di Gröbner.

## Prerequisiti

Ti servono i Capitoli 3–6 di questo libro. I risultati più usati sono i pezzi dello spazio proiettivo (@def:schm-projective-space), i sottoschemi chiusi e il cambio di base (Capitolo 4), i morfismi finiti (Capitolo 5) e il criterio valutativo (@thm:vlc-proper). Da A7 ti servono [[graded-ring|anelli graduati]] e [[homogeneous-ideal|ideali omogenei]] (@sec:hsam-graded), le algebre di Rees (@def:acmp-rees-algebra) e l'eliminazione (@thm:grob-elimination). I Capitoli 3 e 9 di G7 trattano varietà complete e scoppiamento in punti. Non usiamo fasci di moduli né fibrati in rette. Arrivano nei Capitoli 8 e 9.
