---
title: Il campo di variazione
source: content/S13-data-and-chance/04-range-quartiles/01-spr-range.md
source_hash: "fdad330b"
translator: agent
reviewed_by: ""
---

Il modo più semplice per dire quanto sono dispersi i ritardi di Minh è indicare il ritardo più breve e quello più lungo. La linea A va da 5 a 7 minuti, e la linea B da 1 a 10 minuti. La differenza tra i due estremi è un numero che misura la dispersione.

## Massimo meno minimo

::: definition def:spr-range (Campo di variazione) {lean="none: the school name for the greatest value of data minus the least value"}
Il **campo di variazione** di dati quantitativi è il valore massimo meno il valore minimo.
:::

Il campo di variazione della linea A è $7 - 5 = 2$ minuti, e quello della linea B è $10 - 1 = 9$ minuti. Il campo di variazione maggiore dice che i ritardi della linea B sono più dispersi. Il campo di variazione non è mai negativo, ed è 0 solo quando tutti i valori sono uguali.

::: example ex:spr-temps (Due città)
In una settimana, le temperature massime in una città sul mare sono state 21, 22, 22, 23, 23, 24 e 26 gradi. In una città di montagna sono state 14, 18, 22, 25, 27, 28 e 27 gradi.

Passo 1. Il campo di variazione sul mare è $26 - 21 = 5$ gradi.

Passo 2. Il valore minimo in montagna è 14 e il massimo è 28, quindi il campo di variazione è $28 - 14 = 14$ gradi.

Passo 3. Il tempo in montagna cambia molto di più da un giorno all'altro.
:::

Il campo di variazione mantiene l'unità dei dati. I ritardi in minuti danno un campo di variazione in minuti, e le temperature in gradi danno un campo di variazione in gradi.

::: proposition prop:spr-range-shift (Spostare e moltiplicare i dati)
Quando si aggiunge lo stesso numero $k$ a ogni dato, il campo di variazione non cambia. Quando ogni valore è moltiplicato per lo stesso numero positivo $k$, il campo di variazione è moltiplicato per $k$.
:::

::: proof
Sia $a$ il valore minimo e $b$ il valore massimo, quindi il campo di variazione è $b - a$. Aggiungere $k$ mantiene l'ordine dei valori, quindi il nuovo valore minimo è $a + k$ e il massimo è $b + k$. Il nuovo campo di variazione è $(b + k) - (a + k) = b - a$. Moltiplicare per un $k$ positivo mantiene anch'esso l'ordine, poiché $x \leq y$ esattamente quando $k \times x \leq k \times y$. Il nuovo campo di variazione è $k \times b - k \times a = k \times (b - a)$.
:::

Quindi un bonus di 3 punti per ogni alunno sposta i voti, ma non li disperde. Raddoppiare ogni prezzo raddoppia il campo di variazione dei prezzi.

::: example ex:spr-not-range (Un controesempio: «da 1 a 10»)
Leo scrive: «Il campo di variazione della linea B è da 1 a 10». Così dà i due estremi, ma non è il campo di variazione. Il campo di variazione è un solo numero, la differenza $10 - 1 = 9$. Due coppie di estremi possono dare lo stesso campo di variazione: ritardi da 1 a 10 e ritardi da 21 a 30 hanno entrambi campo di variazione 9.
:::

::: pitfall pit:spr-two-values (Il campo di variazione vede solo due valori)
Il campo di variazione usa solo il valore minimo e il valore massimo. Se un giorno la linea A avesse avuto un ritardo di 25 minuti, il suo campo di variazione passerebbe da 2 a 20. Eppure in 8 giorni su 9 non è cambiato nulla. Un solo valore anomalo può rendere grande il campo di variazione. La Sezione 3 dà un indice che non ha questo problema.
:::

::: check chk:spr-range
1. Trova il campo di variazione di 12, 7, 19, 3, 15.
2. Il campo di variazione di alcuni dati è 0. Che cosa puoi dire sui valori?
3. Le masse di alcuni pacchi hanno campo di variazione 4 kg. A ogni pacco si aggiunge 1 kg di imballaggio. Qual è il nuovo campo di variazione?
4. Indica due insiemi di dati con campo di variazione 6, uno con 3 valori e uno con 6 valori.
:::
