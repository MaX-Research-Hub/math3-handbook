---
title: Il metodo di sostituzione
source: content/S14-linear-functions/07-substitution-method/01-sub-method.md
source_hash: "8e88f0c9"
translator: agent
reviewed_by: ""
---

Nel problema del nastro, un'equazione ci diceva quanto vale $y$: $y = 2x + 1$. Quindi abbiamo potuto eliminare $y$ dall'altra equazione. Molti sistemi hanno un'equazione di questo tipo, oppure possiamo ricavarla. In questa sezione enunciamo il metodo e dimostriamo che trova tutte le soluzioni, e solo le soluzioni.

## Il metodo

::: definition def:sub-method (Metodo di sostituzione) {lean="none: the school name for solving a system by solving one equation for one unknown and putting the result into the other equation"}
Il **metodo di sostituzione** risolve un sistema di due equazioni in $x$ e $y$ in quattro passi.

1. Risolvi un'equazione rispetto a un'incognita, per esempio $y = mx + b$.
2. Sostituisci questa espressione nell'altra equazione al posto di quell'incognita. Si ottiene un'equazione con una sola incognita.
3. Risolvi l'equazione con una sola incognita.
4. Sostituisci la soluzione trovata nell'espressione del Passo 1, per determinare l'altra incognita.

Poi verifica la coppia in entrambe le equazioni del sistema.
:::

La parola «sostituire» significa «mettere al posto di». In S11 abbiamo sostituito numeri a lettere. Qui sostituiamo un'espressione a una lettera, per questo la scriviamo tra parentesi.

## Perché il metodo è corretto

La sostituzione modifica il sistema. Il teorema che segue dice che il nuovo sistema ha esattamente le stesse soluzioni del vecchio. Quindi il metodo non perde soluzioni e non ne aggiunge.

::: theorem thm:sub-works (La sostituzione conserva le soluzioni)
Siano $m$, $b$, $p$, $q$ e $r$ numeri. Il sistema
$$y = mx + b, \qquad px + qy = r$$
ha le stesse soluzioni del sistema
$$y = mx + b, \qquad px + q(mx + b) = r.$$
Le sue soluzioni sono quindi le coppie $(x, mx + b)$ al variare dei numeri $x$ che risolvono $px + q(mx + b) = r$.
:::

::: proof
Sia $(x, y)$ una soluzione del primo sistema. Allora $y = mx + b$, quindi $y$ e $mx + b$ sono lo stesso numero. Metti questo numero al posto di $y$ in $px + qy = r$: si ottiene $px + q(mx + b) = r$. Quindi $(x, y)$ è una soluzione del secondo sistema.

Viceversa, sia $(x, y)$ una soluzione del secondo sistema. Di nuovo $y = mx + b$, quindi $px + qy = px + q(mx + b) = r$. Quindi $(x, y)$ è una soluzione del primo sistema.

I due sistemi hanno le stesse soluzioni. Nel secondo sistema l'equazione $px + q(mx + b) = r$ contiene solo $x$. Una coppia è soluzione esattamente quando $x$ risolve questa equazione e $y = mx + b$.
:::

::: example ex:sub-ribbon (Il nastro)
Risolvi il sistema $y = 2x + 1$, $x + y = 7$.

Passo 1. La prima equazione dà già $y$: $y = 2x + 1$.

Passo 2. Sostituisci $2x + 1$ al posto di $y$ nella seconda equazione: $x + (2x + 1) = 7$.

Passo 3. Risolvi: $3x + 1 = 7$, quindi $3x = 6$ e $x = 2$.

Passo 4. Sostituisci $x = 2$ nel Passo 1: $y = 2 \times 2 + 1 = 5$.

Verifica: $5 = 2 \times 2 + 1$ e $2 + 5 = 7$. La soluzione è $(2, 5)$, il punto d'incontro della @fig:sub-opening.
:::

La risposta è una coppia. Il Passo 3 dà solo $x$, e il Passo 4 serve per $y$. Una risposta con una sola incognita non è completa.

::: example ex:sub-x-first (Risolvere rispetto a x)
Risolvi il sistema $x = 3y - 2$, $2x + y = 10$.

Passo 1. La prima equazione dà $x$.

Passo 2. Sostituisci $3y - 2$ al posto di $x$: $2(3y - 2) + y = 10$.

Passo 3. Sviluppa: $6y - 4 + y = 10$, quindi $7y = 14$ e $y = 2$.

Passo 4. Allora $x = 3 \times 2 - 2 = 4$.

Verifica: $4 = 6 - 2$ e $8 + 2 = 10$. La soluzione è $(4, 2)$.
:::

::: example ex:sub-same-equation (Un controesempio: tornare alla stessa equazione)
Bao risolve il sistema $x + y = 7$, $2x - y = 2$. Dalla prima equazione scrive $y = 7 - x$ e la sostituisce di nuovo nella prima equazione: $x + (7 - x) = 7$, cioè $7 = 7$. Questo è vero, ma non dice nulla su $x$. Bao ha sostituito nell'equazione da cui era partito, così non ha imparato niente di nuovo. Doveva usare la seconda equazione: $2x - (7 - x) = 2$, quindi $3x = 9$, $x = 3$ e $y = 4$.
:::

::: pitfall pit:sub-half-answer (Metà risposta)
Mai risolve $y = x + 4$, $3x + y = 16$ e trova $4x + 4 = 16$, quindi $x = 3$. Scrive «la risposta è 3». Ma il sistema chiede una coppia. Il Passo 4 dà $y = 3 + 4 = 7$, e la soluzione è $(3, 7)$. Verifica: $9 + 7 = 16$. Finisci sempre con entrambe le incognite e verifica entrambe le equazioni.
:::

::: check chk:sub-method
1. Risolvi il sistema $y = x + 3$, $2x + y = 12$ con il metodo di sostituzione.
2. Risolvi il sistema $x = 2y$, $x + y = 9$ con il metodo di sostituzione.
3. Risolvi il sistema $y = 4 - x$, $3x - y = 8$ con il metodo di sostituzione.
4. Tuan scrive $y = 5 - x$ da $x + y = 5$, la sostituisce in $x + y = 5$ e ottiene $5 = 5$. Che cosa non va?
:::
