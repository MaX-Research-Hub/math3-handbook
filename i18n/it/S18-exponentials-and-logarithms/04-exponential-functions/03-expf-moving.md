---
title: "Spostare il grafico"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/03-expf-moving.md
source_hash: "8198b0b3"
translator: agent
reviewed_by: ""
---

In S17 abbiamo spostato grafici: in alto e in basso, a sinistra e a destra, dilatati e ribaltati. In questa sezione spostiamo il grafico di $y = b^x$. Una sorpresa arriva subito: per una funzione esponenziale, uno spostamento a sinistra equivale a una dilatazione verso l'alto.

## Una traslazione è una dilatazione

::: proposition prop:expf-shift-stretch (Una traslazione è una dilatazione)
Sia $b > 0$ con $b \ne 1$ e sia $h$ un numero reale. Allora
$$ b^{x + h} = b^h \cdot b^x \qquad \text{per ogni numero reale } x. $$
Quindi il grafico di $y = b^x$ traslato di $h$ unità a sinistra è il grafico di $y = b^x$ dilatato in verticale del fattore $b^h$.
:::

::: proof
L'equazione è la proprietà del prodotto per esponenti reali, @thm:rexp-laws. Per S17, il grafico di $y = f(x + h)$ è il grafico di $y = f(x)$ spostato di $h$ unità a sinistra (@thm:tr-horizontal). Il grafico di $y = k \cdot f(x)$ è il grafico di $y = f(x)$ con la [[vertical-stretch|dilatazione verticale]] del fattore $k$ (@thm:tr-vertical-stretch). Qui entrambi danno la stessa funzione.
:::

::: example ex:expf-shift
Il grafico di $y = 2^{x + 1}$ è il grafico di $y = 2^x$ traslato di 1 verso sinistra. È anche il grafico di $y = 2 \cdot 2^x$: ogni altezza raddoppiata. Allo stesso modo $y = 3 \cdot 2^x$ è una traslazione di $y = 2^x$ verso sinistra, di un numero $h$ tale che $2^h = 3$. Quel numero sta tra 1 e 2, poiché $2 < 3 < 4$, e nel Capitolo 7 lo chiamiamo $\log_2 3 \approx 1.585$. La @fig:expf-same-curve mostra entrambe le traslazioni.
:::

::: figure fig:expf-same-curve {fig=s18-expf-same-curve width=0.9}
(a) Spostare di un'unità a sinistra il grafico di $y = 2^x$ dà la stessa curva che si ottiene raddoppiando ogni altezza: la curva $y = 2^{x + 1} = 2 \cdot 2^x$. (b) La curva $y = 3 \cdot 2^x$ è il grafico di $y = 2^x$ spostato a sinistra di circa 1.585.
:::

Quindi tutte le curve $y = a \cdot b^x$ con $a > 0$ e una stessa base $b$ hanno la stessa forma: ciascuna è uno spostamento orizzontale di $y = b^x$. Questo non vale per le parabole: $y = 2x^2$ è più stretta di $y = x^2$, e nessuno spostamento trasforma una nell'altra.

## Simmetrie

::: proposition prop:expf-mirrors (Le due simmetrie)
Sia $b > 0$ con $b \ne 1$.

1. Il grafico di $y = b^{-x}$ è l'immagine simmetrica del grafico di $y = b^x$ rispetto all'asse $y$, e $b^{-x} = \left(\frac{1}{b}\right)^x$.
2. Il grafico di $y = -b^x$ è l'immagine simmetrica del grafico di $y = b^x$ rispetto all'asse $x$. La sua immagine è l'insieme di tutti i numeri negativi.
:::

::: proof
Per il punto 1, la [[reflection-y-axis|simmetria rispetto all'asse y]] trasforma il grafico di $f$ nel grafico di $y = f(-x)$ (@thm:tr-mirror-y). Per la proprietà della potenza di potenza, $b^{-x} = \left(b^{-1}\right)^x = \left(\frac{1}{b}\right)^x$. Per il punto 2, la [[reflection-x-axis|simmetria rispetto all'asse x]] trasforma il grafico di $f$ nel grafico di $y = -f(x)$ (@thm:tr-mirror-x). I valori $-b^x$ sono gli opposti dei numeri positivi, quindi riempiono i numeri negativi.
:::

Quindi le funzioni con base compresa tra 0 e 1 non sono una famiglia nuova: $0.5^x$ è $2^x$ vista allo specchio. Una funzione come $y = -2^x$ non è una funzione esponenziale secondo la nostra definizione, ma una sua trasformata.

## In alto e in basso: un nuovo asintoto

Il grafico di $y = b^x + k$ è il grafico di $y = b^x$ spostato di $k$ unità in alto. Ogni punto si sposta, e l'asintoto si sposta con loro: diventa la retta $y = k$. L'immagine diventa l'insieme di tutti i $y > k$.

::: example ex:expf-sketch
Disegna il grafico di $y = 3 - 2^{x - 1}$ e trova il suo asintoto, il suo immagine e le sue intercette.

Costruiscilo con tre trasformazioni a partire da $y = 2^x$. Spostalo di 1 a destra per ottenere $y = 2^{x - 1}$. Ribaltalo rispetto all'asse $x$ per ottenere $y = -2^{x - 1}$. Spostalo di 3 in alto per ottenere $y = 3 - 2^{x - 1}$.

Le prime due trasformazioni lasciano l'asintoto $y = 0$, perché uno spostamento orizzontale e una simmetria rispetto all'asse $x$ mandano questa retta in sé. L'ultima trasformazione la porta a $y = 3$, all'estremità sinistra. L'immagine è formata da tutti gli $y < 3$. Per $x = 0$ si ottiene $y = 3 - \frac{1}{2} = \frac{5}{2}$. Il grafico incontra l'asse $x$ dove $2^{x - 1} = 3$; per il @thm:expf-range esiste esattamente un tale $x$. Poiché $2^1 = 2 < 3 < 4 = 2^2$, si ha $1 < x - 1 < 2$, quindi $2 < x < 3$. Una calcolatrice dà $x \approx 2.585$. La @fig:expf-sketch mostra le tre trasformazioni.
:::

::: figure fig:expf-sketch {fig=s18-expf-sketch width=0.92}
I tre passi dell'@ex:expf-sketch. (a) $y = 2^x$ e $y = 2^{x - 1}$, spostato di un'unità a destra. (b) L'immagine simmetrica $y = -2^{x - 1}$. (c) Il grafico finale $y = 3 - 2^{x - 1}$, con il suo asintoto $y = 3$, l'intercetta $\left(0, \frac{5}{2}\right)$ e lo zero vicino a $2.585$.
:::

::: pitfall pit:expf-asymptote (L'asintoto resta a 0)
Lan disegna $y = 2^x - 4$ e lascia che la curva si avvicini all'asse $x$ a sinistra, come per $2^x$. Ma ogni punto si è spostato di 4 unità in basso, e così anche l'asintoto: è la retta $y = -4$. La curva incontra l'asse $x$ in $x = 2$, dove $2^x = 4$. Sposta sempre l'asintoto insieme al grafico.
:::

## Le dilatazioni orizzontali cambiano la base

Una [[horizontal-stretch|dilatazione orizzontale]] non aggiunge nulla di nuovo. Per la proprietà della potenza di potenza, $b^{cx} = \left(b^c\right)^x$. Quindi il grafico di $y = 2^{x/2}$ è il grafico di $y = 2^x$ dilatato orizzontalmente del fattore 2, ed è anche la funzione esponenziale con base $2^{1/2} = \sqrt{2}$. Nella @fig:expf-family, la curva con base 5 non è una forma nuova: è la curva con base 2 compressa orizzontalmente.

::: proposition prop:expf-all-bases (Una sola forma per tutte le basi)
Sia $b > 1$. Esiste esattamente un numero $c > 0$ con $2^c = b$, e allora $b^x = 2^{cx}$ per ogni $x$. Quindi il grafico di $y = b^x$ è il grafico di $y = 2^x$ con una dilatazione orizzontale del fattore $\frac{1}{c}$.
:::

::: proof
Per il @thm:expf-range esiste esattamente un reale $c$ con $2^c = b$. Poiché $b > 1 = 2^0$ e $2^x$ è crescente, $c > 0$. Per la proprietà della potenza di potenza, $b^x = \left(2^c\right)^x = 2^{cx}$. Per S17, $y = f(cx)$ è il grafico di $y = f(x)$ dilatato orizzontalmente del fattore $\frac{1}{c}$ (@thm:tr-horizontal-stretch).
:::

::: check chk:expf-moving
1. Scrivi $y = 5 \cdot 3^x$ sotto la forma $y = 3^{x + h}$. Tra quali due numeri interi si trova $h$?
2. Trova l'asintoto, l'immagine e l'intercetta verticale di $y = 2^{x + 3} - 1$.
3. Quale trasformazione porta il grafico di $y = 4^x$ nel grafico di $y = \left(\frac{1}{4}\right)^x$? E nel grafico di $y = 2^x$?
4. Descrivi il grafico di $y = 1 - \left(\frac{1}{2}\right)^x$: il suo asintoto, il suo immagine e il punto in cui incontra l'asse $x$.
:::
