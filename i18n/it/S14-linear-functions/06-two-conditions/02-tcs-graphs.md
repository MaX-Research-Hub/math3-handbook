---
title: Risolvere con un grafico
source: content/S14-linear-functions/06-two-conditions/02-tcs-graphs.md
source_hash: "7a6e7639"
translator: agent
reviewed_by: ""
---

Due amici camminano l'uno verso l'altro su una strada retta. Ognuno ha una regola per la posizione a ogni minuto, e ogni regola ha una retta come grafico. Si incontrano nella posizione e al minuto che soddisfano entrambe le regole. Nella figura, questo è il punto dove le due rette si intersecano. In questa sezione dimostriamo che le soluzioni di un sistema sono i punti comuni dei due grafici, e risolviamo sistemi disegnando.

## Le soluzioni sono punti comuni

Il grafico di un'equazione in $x$ e $y$ è l'insieme dei punti $(x, y)$ le cui coordinate rendono vera l'equazione. Per il Capitolo 3, il grafico di un'equazione lineare in due variabili è una retta.

::: proposition prop:tcs-meet (Soluzioni e punti comuni)
Una coppia $(x, y)$ è una soluzione di un sistema di due equazioni in $x$ e $y$ esattamente quando il punto $(x, y)$ appartiene al grafico di ciascuna equazione. Per due equazioni lineari, le soluzioni del sistema sono i punti dove le due rette si intersecano.
:::

::: proof
La coppia $(x, y)$ è una soluzione del sistema esattamente quando rende vera la prima equazione e rende vera la seconda equazione. La prima condizione vale esattamente quando il punto $(x, y)$ appartiene al primo grafico, e la seconda vale esattamente quando il punto appartiene al secondo grafico. Quindi la coppia è una soluzione esattamente quando il punto appartiene a entrambi i grafici. Per equazioni lineari entrambi i grafici sono rette, per il Capitolo 3, e i punti appartenenti a entrambe le rette sono i punti in cui le due rette si intersecano.
:::

## Il metodo

Per risolvere un sistema con un grafico, segui quattro passaggi.

1. Scrivi ogni equazione nella forma $y = mx + b$, oppure $x = k$ per una retta verticale.
2. Disegna entrambe le rette su carta quadrettata, con due punti di ciascuna retta.
3. Leggi le coordinate del punto dove le rette si intersecano.
4. Verifica la coppia in entrambe le equazioni del sistema.

Il passaggio 4 fa parte del metodo, non è un'aggiunta. Un disegno non è mai esatto, quindi solo la verifica dimostra che il punto è una soluzione.

::: example ex:tcs-graph (Un sistema risolto con un grafico)
Risolvi il sistema $x + y = 6$, $x - y = 2$.

Passo 1. La prima equazione dà $y = -x + 6$, e la seconda dà $y = x - 2$.

Passo 2. La prima retta passa per $(0, 6)$ e $(6, 0)$. La seconda retta passa per $(0, -2)$ e $(2, 0)$. La @fig:tcs-graph mostra entrambe le rette.

Passo 3. Le rette si intersecano nel punto $(4, 2)$.

Passo 4. Verifica: $4 + 2 = 6$ e $4 - 2 = 2$. Entrambe sono vere, quindi $(4, 2)$ è una soluzione.

Le pendenze $-1$ e 1 sono diverse, quindi per il Capitolo 5 le rette non sono parallele e si incontrano in un solo punto. Perciò $(4, 2)$ è l'unica soluzione.
:::

::: figure fig:tcs-graph {fig=s14-tcs-graph width=0.55}
Le rette $y = -x + 6$ e $y = x - 2$ si intersecano in $(4, 2)$. La coppia $(4, 2)$ è la soluzione del sistema $x + y = 6$, $x - y = 2$.
:::

Una retta verticale funziona nello stesso modo. La retta $x = 3$ e la retta $y = 2x - 1$ si intersecano dove $x = 3$ e $y = 2 \times 3 - 1 = 5$. Quindi il sistema $x = 3$, $y = 2x - 1$ ha la soluzione $(3, 5)$.

## Quando il grafico dà solo una stima

Il grafico mostra bene il punto d'incontro quando le sue coordinate sono numeri interi. Quando sono frazioni, il punto cade tra le linee della griglia e possiamo solo stimarlo.

::: example ex:tcs-estimate (Un controesempio: leggere non è risolvere)
Risolvi il sistema $y = 2x - 1$, $y = -x + 3$. La @fig:tcs-estimate mostra le due rette. Sembrano intersecarsi vicino a $(1, 2)$. Ma verifica la coppia: $2 \times 1 - 1 = 1$, non 2. La seconda equazione è verificata, poiché $-1 + 3 = 2$, ma la prima non lo è. Quindi $(1, 2)$ non è una soluzione.

Il punto esatto si ottiene dalla dimostrazione del Capitolo 5. Su entrambe le rette $y$ è la stessa espressione, quindi $2x - 1 = -x + 3$. Allora $3x = 4$, e $x = \tfrac{4}{3}$. Sostituisci nella prima equazione: $y = \tfrac{8}{3} - 1 = \tfrac{5}{3}$. Verifica nella seconda: $-\tfrac{4}{3} + 3 = \tfrac{5}{3}$. La soluzione è $(\tfrac{4}{3}, \tfrac{5}{3})$, un punto tra le linee della griglia.
:::

::: figure fig:tcs-estimate {fig=s14-tcs-estimate width=0.55}
Le rette $y = 2x - 1$ e $y = -x + 3$ si intersecano in $(\tfrac{4}{3}, \tfrac{5}{3})$, tra le linee della griglia. Il punto più vicino della griglia, $(1, 2)$, non appartiene alla prima retta.
:::

Quindi un grafico mostra quante soluzioni ci sono e ne dà una buona stima. Per i valori esatti serve l'algebra dei Capitoli 7 e 8. Il grafico resta comunque una verifica utile: una risposta esatta lontana dal punto d'incontro nel disegno indica un errore.

::: pitfall pit:tcs-read-off (Un punto letto da un grafico)
Bao disegna $y = 3x - 5$ e $y = -x + 2$, e legge il punto d'incontro $(2, 1)$. Lo scrive come risposta senza verificare. La prima equazione è verificata, poiché $6 - 5 = 1$, ma la seconda dà $-2 + 2 = 0$, non 1. Il punto esatto è $(\tfrac{7}{4}, \tfrac{1}{4})$. Sostituisci ogni coppia letta da un grafico in entrambe le equazioni. Se una verifica non funziona, la coppia è solo una stima.
:::

::: check chk:tcs-graph
1. Risolvi il sistema $y = x + 1$, $y = -x + 5$ con un grafico, e verifica la risposta.
2. Risolvi il sistema $2x + y = 4$, $x - y = -1$ con un grafico, e verifica la risposta.
3. Lan legge il punto $(1, 3)$ dal suo grafico di $y = 4x - 1$ e $y = x + 2$. È una soluzione del sistema? Trova la soluzione esatta.
4. Dove si intersecano le rette $x = -2$ e $y = 3x + 4$?
:::
