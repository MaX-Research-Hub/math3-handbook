---
title: Quando due espressioni sono uguali?
source: content/S11-expressions-and-equations/04-same-expressions/index.md
source_hash: "350ef643"
translator: agent
reviewed_by: ""
---

Tre amici costruiscono ciascuno una macchina dei numeri. La macchina A di Ana aggiunge 3 e poi raddoppia. La macchina B di Ben raddoppia e poi aggiunge 6. La macchina C di Cleo raddoppia e poi aggiunge 3. Mettono il numero 5 in ogni macchina, come nella @fig:sam-opening. Le macchine A e B danno entrambe 16, e la macchina C dà 13. Ana dice: «La mia macchina e quella di Ben sono la stessa macchina». Ha ragione per ogni numero, o solo per 5?

::: figure fig:sam-opening {fig=s11-sam-opening width=0.7}
Tre macchine con ingresso 5. Le macchine A e B danno la stessa uscita, 16. La macchina C dà 13. A e B coincidono per ogni ingresso?
:::

Con le lettere, la macchina A calcola $2(x + 3)$, la macchina B calcola $2x + 6$ e la macchina C calcola $2x + 3$. Questo capitolo parla di una domanda: quando due espressioni danno lo stesso valore per ogni numero? Impari tre strumenti. Una tabella dei valori può mostrare che due espressioni sono diverse. Per le espressioni di primo grado basta il criterio dei due valori. Una catena di passi con le proprietà dei numeri dimostra che due espressioni sono uguali per ogni numero.

::: note {for=teachers}
Questo capitolo dà un significato alla parola «equivalenti»: due espressioni sono equivalenti quando hanno lo stesso valore per ogni numero. Lo studente vede che una sola colonna di una tabella con valori diversi risolve la questione, ma che nessuna tabella di valori uguali può dimostrare l'equivalenza. La dimostrazione nasce dalle proprietà delle operazioni, come una catena di espressioni uguali, e per le espressioni di primo grado dal criterio dei due valori. Fate attenzione a questi errori. Uno studente prende poche colonne uguali per una dimostrazione. Uno studente crede che $(a + b)^2$ sia $a^2 + b^2$. Uno studente scrive $-(n - 1)$ come $-n - 1$. Uno studente usa il criterio dei due valori per espressioni che non sono di primo grado. Wu [@wu2020] spiega perché le proprietà delle operazioni sono il motivo di ogni passo.
:::

## Obiettivi

Dopo questo capitolo saprai:

- decidere con una tabella dei valori se due espressioni possono essere equivalenti;
- smentire un'equivalenza con un controesempio, controllato con attenzione;
- stabilire con due valori se due espressioni di primo grado sono equivalenti, e spiegare perché il criterio funziona;
- dimostrare che due espressioni sono equivalenti con una catena di passi, ognuno giustificato da una proprietà;
- spiegare con un modello dell'area perché $(a + b)^2$ e $a^2 + b^2$ sono diversi.

## Prima di cominciare

Ti servono le [[expression|espressioni]], il [[value-of-expression|valore di un'espressione]] e le [[table-of-values|tabelle dei valori]] del Capitolo 1. Dal Capitolo 3 ti servono la [[distributive-law|proprietà distributiva]], i [[like-terms|termini simili]] e l'idea di un'[[linear-expression|espressione di primo grado]]: un'espressione che si può scrivere come $ax + b$.
