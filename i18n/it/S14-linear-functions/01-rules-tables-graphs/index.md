---
title: "Che cos'è una funzione? Regole, tabelle e grafici"
source: content/S14-linear-functions/01-rules-tables-graphs/index.md
source_hash: "ca7dcfc6"
translator: agent
reviewed_by: ""
---

Un negozio vicino al parco noleggia biciclette. Il noleggio costa 6 all'inizio, per il casco e il lucchetto, poi 4 per ogni ora. Mai pedala per 7 ore. Quanto paga? Leo ha 30 da spendere. Per quante ore può pedalare? La @fig:fn-opening mostra la regola come due macchine in fila. Il numero di ore entra, la prima macchina lo moltiplica per 4 e la seconda macchina aggiunge 6.

::: figure fig:fn-opening {fig=s14-fn-opening width=0.8}
La regola del noleggio biciclette come due macchine. Le ore $h$ entrano e il costo $4h + 6$ esce. Sotto le frecce, in colore, il caso di 7 ore: $4 \times 7 = 28$ e $28 + 6 = 34$.
:::

Per Mai le macchine danno $4 \times 7 + 6 = 34$. Per Leo dobbiamo far funzionare le macchine al contrario: si toglie 6 da 30 e si divide per 4. Si ottengono 6 ore. In entrambe le domande il costo dipende dal tempo. Quando conosci le ore, conosci il costo.

Questo capitolo riguarda regole di questo tipo. Una regola prende un numero, il valore in ingresso, e restituisce un numero, il valore in uscita. Possiamo scrivere una regola a parole, come formula, come tabella o come grafico. Studiamo questi quattro punti di vista e passiamo da uno all'altro. La maggior parte delle regole in questo libro ha una proprietà speciale: passi uguali del valore in ingresso danno passi uguali del valore in uscita. Una regola così è una funzione lineare e il suo grafico è una fila di punti che sale o scende a un tasso costante. Il Capitolo 2 dimostra che questi punti stanno su una retta.

::: note {for=teachers}
Il capitolo costruisce l'idea di funzione come dipendenza di una quantità da un'altra, con numeri come valori in ingresso e in uscita. Non dà la definizione tramite insiemi, con un dominio e un codominio. Quella arriva in S17. Il criterio principale è che ogni valore in ingresso ha esattamente un valore in uscita, e il capitolo lo mostra con diagrammi a frecce. La funzione lineare $y = mx + b$ è definita qui, e la sua prima proprietà è dimostrata con l'algebra: un incremento di $h$ nel valore in ingresso cambia il valore in uscita di $m \times h$. Il capitolo mostra che i punti di una funzione lineare formano una scala con passi uguali, ma la dimostrazione che stanno su una retta arriva con i triangoli simili del Capitolo 2. Gli errori comuni sono pensare che due valori in ingresso non possano condividere un valore in uscita, e leggere i passi di una tabella quando i valori in ingresso non aumentano di 1. Gli studenti uniscono anche i punti di un grafico quando solo i numeri interi hanno senso, e leggono un grafico dall'asse sbagliato.
:::

## Obiettivi

Dopo questo capitolo saprai:

- dire quale quantità è il valore in ingresso e quale è il valore in uscita di una regola della vita quotidiana;
- passare dall'una all'altra delle quattro rappresentazioni di una regola: parole, formula, tabella e grafico;
- decidere da una tabella o da un diagramma a frecce se ogni valore in ingresso ha esattamente un valore in uscita;
- riconoscere una funzione lineare dalla sua formula o dai passi uguali della sua tabella, e trovare la formula dalla tabella;
- tracciare il grafico di una regola da una tabella e decidere se i punti vanno uniti;
- leggere il valore in uscita per un dato valore in ingresso da un grafico, e il valore in ingresso per un dato valore in uscita;
- dire dalla formula $y = mx + b$ se il grafico sale o scende da sinistra a destra.

## Prima di cominciare

Ti servono [[variable|lettere per i numeri]] e [[table-of-values|tabella dei valori]] da S11, Capitolo 1, e [[linear-expression|espressioni lineari]] come $3x + 1$ da S11, Capitolo 3. Devi saper risolvere equazioni di primo grado come in S11, Capitoli 6 e 7. Ti serve il [[coordinate-plane|piano cartesiano]] con i suoi quattro quadranti da S10, Capitolo 11. Da S9 ti servono [[rate|tassi]] e [[proportional-relationship|relazioni proporzionali]] $y = kx$, con i loro grafici per l'origine.
