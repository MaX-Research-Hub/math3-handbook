---
title: Che cosa chiede la sottrazione
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/01-what-subtraction-asks.md
source_hash: "83e2540f"
translator: agent
reviewed_by: ""
---

Quanto fa $7 - 3$? Sai già che fa 4, ma perché? Un motivo è che $3 + 4 = 7$. La differenza $7 - 3$ è il numero che si aggiunge a 3 per ottenere 7. Nei libri precedenti hai usato questa idea per controllare una sottrazione con un'addizione. In questa sezione diventa il significato della sottrazione, per tutti i numeri.

## L'addendo mancante

Con i numeri naturali, alcune sottrazioni non hanno risposta. Non esiste un numero naturale che sommato a 5 dia 2. Ma ora abbiamo i numeri negativi. Se aggiungi $-3$ a 5, ottieni $5 + (-3) = 2$. Quindi la domanda «che cosa devo aggiungere a 5 per ottenere 2?» ha una risposta, ed è $-3$.

::: definition def:isb-difference (Differenza) {lean="none: the school meaning of a - b as the missing addend; Mathlib defines subtraction on Int and Rat directly"}
Per due numeri $a$ e $b$, la differenza $a - b$ è il numero che si aggiunge a $b$ per ottenere $a$. Quindi $b + (a - b) = a$.
:::

Per esempio, $7 - 3 = 4$ perché $3 + 4 = 7$, e $2 - 5 = -3$ perché $5 + (-3) = 2$.

## La sottrazione sulla retta dei numeri

Nel Capitolo 3 la somma $b + c$ è uno spostamento: parti da $b$ e spostati di $c$. La differenza $a - b$ è lo spostamento $c$ che ti porta da $b$ ad $a$. Per trovarlo, metti un punto su $b$ e un punto su $a$, e guarda lo spostamento dal primo punto al secondo.

::: proposition prop:isb-move (Una differenza è uno spostamento)
La differenza $a - b$ è lo spostamento da $b$ ad $a$ sulla retta dei numeri. È positivo quando $a$ sta a destra di $b$, negativo quando $a$ sta a sinistra di $b$, e 0 quando $a = b$. La sua grandezza è il numero di unità da $b$ ad $a$.
:::

::: proof
Per la definizione, $b + (a - b) = a$. A parole: parti da $b$, spostati di $a - b$, e arrivi ad $a$. Quindi $a - b$ è lo spostamento da $b$ ad $a$. Uno spostamento verso destra è un numero positivo, e uno spostamento verso sinistra è un [[negative-number|numero negativo]], come nel Capitolo 3. Uno spostamento che finisce dove inizia è 0.
:::

La @fig:isb-missing mostra tre differenze come spostamenti. Ogni spostamento parte da un punto vuoto, su $b$, e finisce su un punto pieno, su $a$.

::: figure fig:isb-missing {fig=s10-isb-missing width=1}
Una differenza è uno spostamento. (a) $7 - 3$: lo spostamento da 3 a 7 è $+4$. (b) $2 - 5$: lo spostamento da 5 a 2 è $-3$. (c) $-1 - (-4)$: lo spostamento da $-4$ a $-1$ è $+3$.
:::

::: example ex:isb-missing (Differenze come spostamenti)
1. $7 - 3 = 4$. Lo spostamento da 3 a 7 va di 4 unità a destra. Controllo: $3 + 4 = 7$.
2. $2 - 5 = -3$. Lo spostamento da 5 a 2 va di 3 unità a sinistra. Controllo: $5 + (-3) = 2$.
3. $-1 - (-4) = 3$. Lo spostamento da $-4$ a $-1$ va di 3 unità a destra. Controllo: $-4 + 3 = -1$.
4. $-6 - 2 = -8$. Lo spostamento da 2 a $-6$ va di 2 unità a sinistra fino a 0, e poi di altre 6. Controllo: $2 + (-8) = -6$.
:::

::: example ex:isb-missing-non (Un controesempio)
Leo dice: «$2 - 5$ non ha risposta, perché non puoi togliere 5 da 2.» Per i numeri naturali Leo ha ragione. Ma la domanda della sottrazione è «che cosa devo aggiungere a 5 per ottenere 2?», e per i numeri interi questa domanda ha una risposta. La risposta è $-3$, perché $5 + (-3) = 2$. Con i numeri interi ogni sottrazione ha una risposta.
:::

## Un metodo con gli spostamenti

::: example ex:isb-move-method (Sottrarre con uno spostamento)
Calcola $-4 - 3$.

Passo 1. Il numero dopo il segno meno è $b = 3$. Metti un punto vuoto su 3. Da qui parte lo spostamento.

Passo 2. Il primo numero è $a = -4$. Metti un punto pieno su $-4$. Qui finisce lo spostamento.

Passo 3. Conta le unità da 3 a $-4$. Ci sono 3 unità da 3 a 0, e altre 4 da 0 a $-4$. Sono 7 unità, verso sinistra.

Passo 4. Uno spostamento di 7 unità verso sinistra è $-7$. Quindi $-4 - 3 = -7$.

Passo 5. Controlla con un'addizione: $3 + (-7) = -4$. È corretto.
:::

::: pitfall pit:isb-order (In quale direzione va lo spostamento?)
La differenza $a - b$ è lo spostamento da $b$ ad $a$, dal secondo numero al primo. Non è lo spostamento da $a$ a $b$. L'ordine conta: $2 - 5 = -3$, ma $5 - 2 = 3$. Se non sei sicuro, controlla con un'addizione: $b + (a - b)$ deve dare $a$.
:::

::: check chk:isb-what-subtraction-asks
1. Calcola ogni differenza con uno spostamento sulla retta dei numeri: $6 - 9$, $-2 - 5$ e $-3 - (-8)$.
2. Quale numero si aggiunge a $-4$ per ottenere 3? Scrivi la domanda come una sottrazione.
3. Calcola $4 - 4$ e $-4 - (-4)$.
4. $9 - 12$ è positivo o negativo? Spiega con la retta dei numeri, senza fare calcoli.
:::
