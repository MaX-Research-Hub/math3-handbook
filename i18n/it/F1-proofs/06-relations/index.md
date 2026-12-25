---
title: Relazioni, equivalenza e ordine
source: content/F1-proofs/06-relations/index.md
source_hash: "12ddf9f2"
translator: agent
reviewed_by: ""
---

Alle 10 un'amica ti dice che ti chiamerà fra 4 ore. Sai che la chiamata arriverà alle 2, e non pensi «alle 14». Un orologio tratta 14 e 2 come la stessa ora, e anche 26 e $-10$. La @fig:clock-mod-12 avvolge gli interi lungo il quadrante di un orologio. Tutti i numeri che cadono sullo stesso segno formano una stessa «ora».

::: figure fig:clock-mod-12 {fig=f1-clock-mod-12 width=0.4}
Gli interi avvolti lungo un orologio con le ore da 0 a 11. I numeri 2, 14, 26 e $-10$ cadono sullo stesso segno, perché differiscono per multipli di 12.
:::

L'orologio confronta due interi e risponde sì o no: cadono sullo stesso segno? Un confronto del genere è una relazione. Le relazioni sono ovunque in matematica: «$a < b$», «$a$ divide $b$», «l'insieme $S$ è un sottoinsieme di $T$», «i due triangoli sono simili». In questo capitolo una relazione è un insieme di coppie, nello stesso modo in cui una funzione era un insieme di coppie nel Capitolo 5. Studiamo in dettaglio due tipi di relazione. Una relazione di equivalenza stabilisce quando due oggetti sono «uguali per il nostro scopo», come 14 e 2 sull'orologio. Suddivide un insieme in classi, e le classi diventano gli elementi di un nuovo insieme. Una relazione d'ordine stabilisce quando un oggetto viene «prima» di un altro, come $\leq$ per i numeri o $\subseteq$ per gli insiemi. Porta ai maggioranti e agli estremi superiori, che il volume sull'analisi usa per descrivere i numeri reali.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una relazione come insieme di coppie, come tabella di zeri e uni e come grafo orientato;
- stabilire se una relazione è riflessiva, simmetrica, antisimmetrica o transitiva, con una dimostrazione o un controesempio;
- dimostrare che una relazione è una relazione di equivalenza e trovare le sue classi di equivalenza;
- passare da relazioni di equivalenza a partizioni di un insieme e viceversa;
- verificare che una regola su un insieme quoziente sia ben definita, e costruire gli interi a partire da coppie di numeri naturali;
- disegnare il diagramma di Hasse di un ordine parziale finito;
- trovare i maggioranti, il estremo superiore, gli elementi massimali e l'elemento massimo di un insieme in un ordine parziale.

## Prerequisiti

Ti servono gli insiemi del Capitolo 4, in particolare i sottoinsiemi, l'insieme delle parti (@def:power-set) e il prodotto cartesiano (@def:cartesian-product). Dal Capitolo 5 ti servono le funzioni (@def:function), i loro grafici (@def:graph-of-function) e le funzioni iniettive, suriettive e biiettive. Dai Capitoli da 1 a 3 ti servono «per ogni», «esiste», le implicazioni e i principali tipi di dimostrazione. Usiamo la divisione tra interi con resto che conosci dalla scuola, e l'espressione «$a$ divide $b$», scritta $a \mid b$: esiste un intero $k$ tale che $b = ak$. Il Capitolo 8 dimostra le proprietà della divisione.
