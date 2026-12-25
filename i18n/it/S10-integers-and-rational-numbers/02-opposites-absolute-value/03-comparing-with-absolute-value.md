---
title: Confronto con il valore assoluto
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/03-comparing-with-absolute-value.md
source_hash: "b45361c8"
translator: agent
reviewed_by: ""
---

Due sub nuotano sotto la stessa barca. Mai è a $-12$ m e Leo è a $-20$ m, come nella @fig:opp-depths. Chi è più in profondità? Leo è a 20 m dalla superficie e Mai a 12 m, quindi Leo è più in profondità. Come quote, $-20 < -12$, quindi la quota di Leo è il numero minore. La distanza maggiore da 0 corrisponde al numero minore. Come possiamo trasformare questo in una regola che vale per tutti i numeri?

::: figure fig:opp-depths {fig=s10-opp-depths width=0.6}
Due sub sotto una barca. Mai è a $-12$ m e Leo è a $-20$ m. Leo è più in profondità: la sua quota ha il [[absolute-value-as-distance|valore assoluto]] maggiore, ed è il numero minore.
:::

## Confrontare due numeri

La regola viene dal Capitolo 1: tra due [[negative-number|numeri negativi]], quello più lontano da 0 è il minore. Con i valori assoluti possiamo scrivere questa regola in forma breve. La @fig:opp-compare la mostra per $-8$ e $-3$.

::: figure fig:opp-compare {fig=s10-opp-compare width=1}
I numeri $-8$ e $-3$. La graffa da $-3$ a 0 ha lunghezza $\lvert -3 \rvert = 3$, e la graffa da $-8$ a 0 ha lunghezza $\lvert -8 \rvert = 8$. Il valore assoluto maggiore corrisponde al punto più a sinistra, quindi $-8 < -3$.
:::

::: proposition prop:opp-compare (Confronto con il valore assoluto)
1. Tra due numeri positivi, quello con il valore assoluto maggiore è il maggiore.
2. Tra due numeri negativi, quello con il valore assoluto maggiore è il minore.
:::

::: proof
1. Un numero positivo è uguale al suo valore assoluto, quindi per i numeri positivi un valore assoluto maggiore è un numero maggiore.
2. Due numeri negativi stanno a sinistra di 0. Il valore assoluto di ciascuno è la sua distanza da 0. Quello con il valore assoluto maggiore si trova più lontano da 0 a sinistra, quindi è più a sinistra. Sulla retta dei numeri, più a sinistra significa minore.
:::

Quando i due numeri hanno segni diversi, i valori assoluti non servono: il numero negativo è il minore. Quando uno dei due è 0, il numero negativo è minore di 0 e quello positivo è maggiore.

::: example ex:opp-compare (Confronto con i valori assoluti)
Confronta $-4.7$ e $-4.07$.

Passo 1. Guarda i segni. Entrambi i numeri sono negativi, quindi usa la regola 2.

Passo 2. Calcola i valori assoluti. $\lvert -4.7 \rvert = 4.7$ e $\lvert -4.07 \rvert = 4.07$.

Passo 3. Confronta i valori assoluti. $4.7 = 4.70$ e $4.70 > 4.07$.

Passo 4. Inverti l'ordine per i numeri negativi. Il numero con il valore assoluto maggiore è il minore: $-4.7 < -4.07$.
:::

::: example ex:opp-compare-non (Un controesempio)
Leo dice: «Il valore assoluto maggiore dà sempre il numero maggiore, quindi $-9 > 2$.» La regola 1 vale solo per i numeri positivi. Un numero negativo è sempre minore di un numero positivo, quindi $-9 < 2$, anche se $\lvert -9 \rvert = 9$ è maggiore di $\lvert 2 \rvert = 2$.
:::

## Due risposte, o nessuna

Quali numeri hanno valore assoluto 3? Sono i numeri che distano 3 unità da 0. Sono due, uno per parte, come mostra la @fig:opp-two-answers: $3$ e $-3$.

::: figure fig:opp-two-answers {fig=s10-opp-two-answers width=1}
I numeri con valore assoluto 3: i due punti $3$ e $-3$, ciascuno a 3 unità da 0.
:::

Quindi una domanda come «$\lvert x \rvert = 3$, quanto vale $x$?» ha due risposte, $x = 3$ e $x = -3$. La domanda $\lvert x \rvert = 0$ ha una sola risposta, $x = 0$. La domanda $\lvert x \rvert = -2$ non ha risposta, perché nessuna distanza è negativa.

## Entro una distanza da 0

Spesso vogliamo tutti i numeri che sono vicini a 0, non solo quelli a una distanza precisa. La @fig:opp-within mostra i numeri il cui valore assoluto è 3 o meno. Riempiono la retta da $-3$ a $3$, estremi inclusi. Questa condizione si scrive $\lvert x \rvert \le 3$.

::: figure fig:opp-within {fig=s10-opp-within width=1}
I numeri $x$ con $\lvert x \rvert \le 3$: tutti i punti da $-3$ a $3$, estremi inclusi. Sono i numeri che distano al massimo 3 unità da 0.
:::

I valori assoluti descrivono bene gli errori. In un gioco, un barattolo contiene 50 fagioli e quattro amici provano a indovinare quanti sono. Mai dice 46, Leo dice 53, Kim dice 49 e Ben dice 52. L'errore di una stima è la stima meno 50: Mai $-4$, Leo $+3$, Kim $-1$ e Ben $+2$. La @fig:opp-guesses mostra gli errori su una retta. Il segno ti dice se la stima era troppo bassa o troppo alta. Il valore assoluto ti dice di quanto si è sbagliato. La stima migliore ha l'errore con il valore assoluto minore. È la stima di Kim, con $\lvert -1 \rvert = 1$.

::: figure fig:opp-guesses {fig=s10-opp-guesses width=1}
Gli errori di quattro stime sui 50 fagioli nel barattolo: Mai $-4$, Kim $-1$, Ben $2$ e Leo $3$. L'errore di Kim è il più vicino a 0, quindi la sua stima è la migliore.
:::

::: pitfall pit:opp-one-answer (Guarda da entrambe le parti)
Quando cerchi i numeri con un dato valore assoluto, è facile trovare solo quello positivo. La domanda «quali numeri distano 3 unità da 0?» ha una risposta da ogni parte di 0. Disegna la retta e guarda a sinistra e a destra.
:::

::: check chk:opp-comparing-with-absolute-value
1. Scrivi $<$ oppure $>$: $-15$ e $-51$; $-0.6$ e $-0.06$; $-\tfrac{2}{3}$ e $-\tfrac{3}{4}$.
2. Trova tutti i numeri $x$ con $\lvert x \rvert = 8$. Trova tutti i numeri $x$ con $\lvert x \rvert = -8$.
3. Quali numeri interi $x$ hanno $\lvert x \rvert \le 2$?
4. Un sacchetto di farina dovrebbe contenere 1000 g. I sacchetti con un errore maggiore di 15 g vengono scartati. Un sacchetto contiene 982 g. Viene scartato?
:::
