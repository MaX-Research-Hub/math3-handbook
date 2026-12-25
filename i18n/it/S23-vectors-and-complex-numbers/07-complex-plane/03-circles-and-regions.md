---
title: Circonferenze e regioni
source: content/S23-vectors-and-complex-numbers/07-complex-plane/03-circles-and-regions.md
source_hash: "dea29719"
translator: agent
reviewed_by: ""
---

Un'equazione o una disequazione in $z$ descrive un insieme di punti del piano complesso. Poiché $|z - c|$ è la distanza da $z$ a $c$, molti di questi insiemi sono facili da rappresentare.

## Circonferenze

::: proposition prop:plane-circle (Circonferenza)
Sia $c = p + qi$ un numero complesso e $r > 0$ un numero reale. I punti $z$ tali che
$$ |z - c| = r $$ {#eq:plane-circle}
formano la circonferenza di centro $c$ e raggio $r$. Per $z = x + yi$ l'equazione è $(x - p)^2 + (y - q)^2 = r^2$.
:::

::: proof
Per l'@eq:plane-distance, $|z - c|$ è la distanza tra $z$ e $c$. Quindi l'@eq:plane-circle vale esattamente per i punti alla distanza $r$ da $c$, cioè i punti della circonferenza. Sia $|z - c|$ sia $r$ non sono negativi, quindi l'@eq:plane-circle vale esattamente quando $|z - c|^2 = r^2$, cioè $(x - p)^2 + (y - q)^2 = r^2$.
:::

::: lean prop:plane-circle
:::

Quindi l'equazione $|z - (2 + i)| = 2$ dà la circonferenza di centro $2 + i$ e raggio 2 (@fig:plane-circle (a)). In coordinate è $(x - 2)^2 + (y - 1)^2 = 4$. La forma complessa è più breve e mostra subito il centro e il raggio.

::: pitfall pit:plane-centre-sign (Il segno del centro)
La circonferenza $|z + 1 - 2i| = 1$ non ha centro $1 - 2i$. Scrivi prima l'equazione nella forma dell'@eq:plane-circle: $z + 1 - 2i = z - (-1 + 2i)$. Quindi il centro è $-1 + 2i$ (@fig:plane-circle (b)). Allo stesso modo, $|z + 3| = 2$ è la circonferenza di centro $-3$.
:::

::: figure fig:plane-circle {fig=s23-plane-circle width=0.8}
(a) La circonferenza $|z - (2 + i)| = 2$: ogni suo punto $z$ ha distanza 2 dal centro $2 + i$. (b) La circonferenza $|z + 1 - 2i| = 1$ ha centro $-1 + 2i$. Il punto $1 - 2i$ è l'opposto del centro: è una risposta sbagliata frequente.
:::

Alcune equazioni richiedono prima un passo. L'equazione $|2z - 6i| = 4$ diventa $2|z - 3i| = 4$ per la @prop:plane-modulus-rules (c), quindi è la circonferenza $|z - 3i| = 2$.

## Regioni

Se al posto del segno di uguale c'è una disuguaglianza, si ottiene una regione:

- $|z - c| < r$ è l'interno della circonferenza, un [disco]{.idx};
- $|z - c| \le r$ è il disco insieme alla sua circonferenza;
- $|z - c| > r$ è l'esterno della circonferenza.

Le condizioni sulle parti danno semipiani e fasce. Per esempio $\operatorname{Re} z > 1$ è il semipiano a destra della retta verticale $x = 1$, e $-1 \le \operatorname{Im} z \le 1$ è una fascia orizzontale. In una figura disegniamo il bordo come linea continua quando appartiene alla regione e come linea tratteggiata quando non le appartiene (@fig:plane-regions).

::: figure fig:plane-regions {fig=s23-plane-regions width=0.9}
Tre regioni. (a) Il disco $|z - 1 - i| \le 1$, con il suo bordo. (b) L'anello $1 \le |z| \le 2$ tra due circonferenze di centro 0. (c) Il semipiano $\operatorname{Re} z > 1$; il suo bordo è tratteggiato perché i punti con $\operatorname{Re} z = 1$ non ne fanno parte.
:::

## Distanze uguali

::: example ex:plane-bisector
Trova i punti $z$ tali che $|z - 2| = |z - 2i|$.

Questi sono i punti alla stessa distanza da $2$ e da $2i$. In geometria formano l'[asse del segmento]{.idx} da $2$ a $2i$. Verifichiamo in coordinate. Per $z = x + yi$, eleviamo al quadrato entrambi i membri:
$$ (x - 2)^2 + y^2 = x^2 + (y - 2)^2. $$
Sviluppiamo e cancelliamo $x^2$ e $y^2$: $-4x + 4 = -4y + 4$, quindi $y = x$. L'insieme è la retta $y = x$ (@fig:plane-loci (a)). Passa per il punto medio $1 + i$ del segmento ed è perpendicolare al segmento.
:::

Se le due distanze hanno un rapporto diverso da 1, l'insieme è una circonferenza.

::: example ex:plane-apollonius
Trova i punti $z$ tali che $|z - 3| = 2|z|$.

Per $z = x + yi$, eleviamo al quadrato entrambi i membri: $(x - 3)^2 + y^2 = 4(x^2 + y^2)$. Sviluppiamo: $x^2 - 6x + 9 + y^2 = 4x^2 + 4y^2$, quindi $3x^2 + 6x + 3y^2 = 9$ e $x^2 + 2x + y^2 = 3$. Completa il quadrato:
$$ (x + 1)^2 + y^2 = 4. $$
Quindi l'insieme è la circonferenza $|z + 1| = 2$, di centro $-1$ e raggio 2 (@fig:plane-loci (b)). Controlliamo due punti: per $z = 1$ si ottiene $|1 - 3| = 2 = 2|1|$, e per $z = -3$ si ottiene $|-6| = 6 = 2|-3|$.
:::

Una circonferenza di questo tipo è una [circonferenza di Apollonio]{.idx}. Per i punti 0 e 1, l'@exr:plane-apollonius-general mostra che ogni rapporto diverso da 1 dà una circonferenza.

::: figure fig:plane-loci {fig=s23-plane-loci width=0.9}
(a) I punti con $|z - 2| = |z - 2i|$ formano la retta $y = x$, l'asse del segmento da 2 a $2i$. (b) I punti con $|z - 3| = 2|z|$ formano la circonferenza di centro $-1$ e raggio 2. Per il punto indicato $z = -1 + 2i$ le distanze sono $\sqrt{20}$ e $\sqrt{5}$.
:::

::: check chk:plane-circles
1. Trova il centro e il raggio di $|z - 3 + i| = 4$ e di $|2z - 4| = 6$.
2. Il punto $1 + 2i$ è interno, esterno o appartiene alla circonferenza $|z - 4 - 6i| = 5$?
3. Quali punti $z$ soddisfano $|z + i| = |z - i|$?
:::
