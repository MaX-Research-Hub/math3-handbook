---
title: Funzioni
source: content/F1-proofs/05-functions/index.md
source_hash: "18bc0a70"
translator: agent
reviewed_by: ""
---

Prendi i numeri $-2$, $-1$, $0$, $1$ e $2$, ed eleva ciascuno al quadrato. Ottieni $4$, $1$, $0$, $1$ e $4$. Questa regola associa a ogni numero della prima lista esattamente un numero. Due numeri possono andare nello stesso posto, poiché $(-2)^2 = 2^2$, e alcuni numeri d'arrivo, come 2 e 3, non ricevono nulla. La @fig:arrow-diagram rappresenta la regola come un insieme di frecce, una freccia in uscita da ciascun numero a sinistra.

::: figure fig:arrow-diagram {fig=f1-arrow-diagram width=0.5}
La regola di elevamento al quadrato da $A = \{-2, -1, 0, 1, 2\}$ a $B = \{0, 1, 2, 3, 4\}$. Esattamente una freccia esce da ogni elemento di $A$. Gli elementi in colore di $B$, cioè 0, 1 e 4, sono i valori che la regola assume.
:::

Una regola di questo tipo è una funzione. Hai incontrato le funzioni a scuola come formule, ad esempio $f(x) = 2x + 1$, e come grafici nel piano. In questo capitolo una funzione è qualsiasi regola che assegna un'uscita a ogni ingresso, e gli ingressi e le uscite possono essere numeri, punti, insiemi, parole o altri oggetti. Definiamo le funzioni con gli insiemi del Capitolo 4, così che ogni enunciato su una funzione diventa un enunciato sugli insiemi che puoi dimostrare. Poi poniamo tre domande su una funzione. Ingressi diversi danno sempre uscite diverse? Si ottiene ogni uscita possibile? Possiamo percorrere la regola all'indietro? Le risposte conducono alle funzioni iniettive, suriettive e biiettive e alle funzioni inverse. Queste idee tornano in ogni capitolo successivo: il Capitolo 10 usa le biiezioni per contare insiemi infiniti, e l'algebra lineare studia funzioni che rispettano l'addizione. L'ultima sezione mostra come Lean scrive funzioni e verifica una dimostrazione su di esse.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se una regola con un dato dominio e codominio è una funzione, e rappresentarla con un diagramma di frecce o un grafico;
- calcolare l'immagine di un insieme e l'controimmagine di un insieme rispetto a una funzione;
- comporre due funzioni, e spiegare perché in generale $g \circ f$ e $f \circ g$ sono diversi;
- dimostrare che una funzione è iniettiva, suriettiva o biiettiva, oppure confutarlo con un controesempio;
- dimostrare che una funzione ha un'inversa esattamente quando è biiettiva, e trovare l'inversa;
- distinguere le inverse sinistre dalle inverse destre e collegarle alle funzioni iniettive e suriettive;
- leggere una successione e una famiglia indicizzata come funzione, e contare le funzioni tra due insiemi finiti;
- leggere una breve dimostrazione in Lean su funzioni.

## Prerequisiti

Ti servono gli insiemi del Capitolo 4: elementi e sottoinsiemi (@def:subset), la dimostrazione che due insiemi sono uguali tramite due inclusioni (@prop:extensionality), unioni, intersezioni e complementari, famiglie indicizzate (@def:indexed-union) e prodotti cartesiani (@def:cartesian-product). Dai Capitoli da 1 a 3 ti servono la logica di «per ogni» e «esiste», le dimostrazioni dirette, le dimostrazioni per assurdo e i controesempi. Da scuola ti servono le formule delle funzioni come $2x + 1$, $x^2$ e $\sqrt{x}$, e i loro grafici.
