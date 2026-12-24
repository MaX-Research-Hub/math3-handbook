---
title: Addizione e sottrazione di equazioni
source: content/S14-linear-functions/08-elimination-method/01-elm-adding.md
source_hash: "5f69c280"
translator: agent
reviewed_by: ""
---

Lan compra un quaderno e una penna per 10. Bao compra un quaderno e due penne per 13. Bao ha comprato una penna in più di Lan e ha pagato 3 in più. Quindi una penna costa 3 e un quaderno costa 7. In equazioni, $n + p = 10$ e $n + 2p = 13$. Abbiamo sottratto la prima equazione dalla seconda: $(n + 2p) - (n + p) = 13 - 10$, cioè $p = 3$. Questa sezione dimostra che questi passaggi sono sempre leciti.

## Una nuova equazione da due equazioni date

Se due equazioni sono vere, la somma dei loro membri di sinistra è uguale alla somma dei loro membri di destra. Lo stesso vale per una differenza, e per un'equazione più un multiplo dell'altra. Il teorema seguente dice di più: la nuova equazione può sostituire una delle vecchie, e le soluzioni non cambiano.

::: theorem thm:elm-add (Somma di un multiplo di un'equazione)
Siano $a$, $b$, $c$, $d$, $e$, $f$ e $k$ numeri. Il sistema
$$ax + by = c, \qquad dx + ey = f$$
ha le stesse soluzioni del sistema
$$ax + by = c, \qquad (d + ka)x + (e + kb)y = f + kc.$$
:::

::: proof
Sia $(x, y)$ una soluzione del primo sistema. Allora $ax + by = c$, quindi $k(ax + by) = kc$. Sommala a $dx + ey = f$: si ottiene $dx + ey + k(ax + by) = f + kc$. Sviluppa e raccogli: $(d + ka)x + (e + kb)y = f + kc$. Quindi $(x, y)$ è una soluzione del secondo sistema.

Viceversa, sia $(x, y)$ una soluzione del secondo sistema. Di nuovo, $k(ax + by) = kc$. Sottraila da $(d + ka)x + (e + kb)y = f + kc$: si ottiene $dx + ey = f$. Quindi $(x, y)$ è una soluzione del primo sistema.
:::

Per $k = 1$ sommiamo la prima equazione alla seconda. Per $k = -1$ la sottraiamo. La @fig:elm-family mostra il teorema con le rette dell'introduzione.

::: figure fig:elm-family {fig=s14-elm-family width=0.55}
Le rette $x + y = 10$ e $x - y = 4$ si incontrano in $(7, 3)$. La loro somma $2x = 14$ è la retta verticale $x = 7$, e la loro differenza $2y = 6$ è la retta orizzontale $y = 3$. Tutte e quattro le rette passano per $(7, 3)$.
:::

Ogni nuova equazione del teorema ha il punto d'incontro $(7, 3)$ come soluzione, quindi la sua retta passa per quel punto. Una buona scelta di $k$ rende 0 un coefficiente, e questa retta è facile da leggere.

## Il metodo

::: definition def:elm-method (Metodo di riduzione) {lean="none: the school name for solving a system by adding or subtracting multiples of its equations until one unknown is gone"}
Il **metodo di riduzione** risolve un sistema di due equazioni lineari in $x$ e $y$ in quattro passi.

1. Se necessario, moltiplica una o entrambe le equazioni per numeri diversi da 0, in modo che un'incognita abbia lo stesso coefficiente, o coefficienti opposti, nelle due equazioni.
2. Sottrai un'equazione dall'altra se i coefficienti sono uguali, oppure somma le equazioni se sono opposti. Quell'incognita viene eliminata e resta un'equazione con una sola incognita.
3. Risolvi l'equazione con una sola incognita.
4. Sostituisci la soluzione in una delle equazioni date, per trovare l'altra incognita.

Poi verifica la coppia in entrambe le equazioni date.
:::

«Eliminare» significa «togliere». Il Passo 1 non cambia le soluzioni, come nel Capitolo 6. Il Passo 2 non le cambia, per il @thm:elm-add.

::: example ex:elm-sum-diff (Somma)
Risolvi il sistema $x + y = 10$, $x - y = 4$.

Passo 1. I coefficienti di $y$ sono 1 e $-1$, che sono opposti.

Passo 2. Somma le equazioni: $2x = 14$.

Passo 3. Quindi $x = 7$.

Passo 4. Sostituisci $x = 7$ nella prima equazione: $7 + y = 10$, quindi $y = 3$.

Verifica: $7 + 3 = 10$ e $7 - 3 = 4$. La soluzione è $(7, 3)$.
:::

::: example ex:elm-subtract (Sottrazione)
Risolvi il sistema $3x + 2y = 16$, $x + 2y = 8$.

Passo 1. I coefficienti di $y$ sono entrambi 2.

Passo 2. Sottrai la seconda equazione dalla prima: $(3x + 2y) - (x + 2y) = 16 - 8$, quindi $2x = 8$.

Passo 3. Quindi $x = 4$.

Passo 4. Sostituisci $x = 4$ nella seconda equazione: $4 + 2y = 8$, quindi $y = 2$.

Verifica: $12 + 4 = 16$ e $4 + 4 = 8$. La soluzione è $(4, 2)$.
:::

::: example ex:elm-no-cancel (Un controesempio: nulla si elimina)
Bao somma le equazioni del sistema $x + y = 10$, $2x + y = 13$. Ottiene $3x + 2y = 23$. Questa equazione è vera per la soluzione, ma contiene ancora entrambe le incognite, quindi non aiuta. I coefficienti di $y$ sono uguali, quindi Bao deve sottrarre: $(2x + y) - (x + y) = 13 - 10$ dà $x = 3$, e poi $y = 7$.
:::

::: pitfall pit:elm-sign (Segni in una sottrazione)
Nel sistema $2x + 3y = 13$, $2x - y = 1$, Mai sottrae la seconda equazione dalla prima. Scrive $3y - y = 2y$, quindi $2y = 12$ e $y = 6$. Ma sta sottraendo $-y$, e $3y - (-y) = 4y$. Il risultato corretto è $4y = 12$, quindi $y = 3$ e $x = 2$. Metti l'equazione sottratta tra parentesi: $(2x + 3y) - (2x - y) = 13 - 1$. Poi sviluppa con attenzione.
:::

::: check chk:elm-adding
1. Risolvi il sistema $x + y = 9$, $x - y = 3$.
2. Risolvi il sistema $2x + y = 11$, $2x - 3y = -1$.
3. Risolvi il sistema $3x - 2y = 4$, $5x + 2y = 28$.
4. Devi sommare o sottrarre le equazioni di $x + 4y = 14$, $3x + 4y = 18$? Risolvi il sistema.
:::
