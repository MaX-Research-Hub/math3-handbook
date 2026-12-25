---
title: Sottrarre un numero negativo
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/03-subtracting-a-negative.md
source_hash: "dbed8f3c"
translator: agent
reviewed_by: ""
---

Torniamo alla domanda iniziale. Al mattino la temperatura è di $-3$ °C e nel pomeriggio è di 5 °C. L'aumento è $5 - (-3)$. Mai ha contato 8 gradi sul termometro. Ora la regola della @sec:adding-the-opposite ci dice perché: $5 - (-3) = 5 + 3 = 8$.

## L'opposto di un numero negativo

Per sottrarre $-3$, aggiungi l'opposto di $-3$. Per il Capitolo 2, l'opposto di $-3$ è 3. Quindi sottrarre $-3$ equivale ad aggiungere 3.

::: proposition prop:isb-minus-negative (Sottrarre un numero negativo)
Per due numeri qualsiasi $a$ e $b$,
$$a - (-b) = a + b.$$
:::

::: proof
Usiamo il @thm:isb-add-opposite con $-b$ al posto di $b$. Otteniamo $a - (-b) = a + (-(-b))$. L'opposto dell'opposto di $b$ è $b$ stesso, per il Capitolo 2. Quindi $a - (-b) = a + b$.
:::

Uno schema conferma la regola. Nella tabella, il numero che sottraiamo diminuisce di 1 a ogni riga. Quindi la differenza aumenta di 1 a ogni riga. Lo schema prosegue oltre 0 e dà $5 - (-3) = 8$. La dimostrazione mostra che lo schema è corretto.

| Differenza | Valore |
| --- | --- |
| $5 - 2$ | $3$ |
| $5 - 1$ | $4$ |
| $5 - 0$ | $5$ |
| $5 - (-1)$ | $6$ |
| $5 - (-2)$ | $7$ |
| $5 - (-3)$ | $8$ |

## Togliere un debito

I gettoni offrono un terzo punto di vista. Per calcolare $2 - (-3)$, devi togliere 3 gettoni negativi. Parti da 2 gettoni positivi e aggiungi 3 coppie che si annullano, come nella @fig:isb-take-negative. Poi togli i 3 gettoni negativi. Restano cinque gettoni positivi, quindi $2 - (-3) = 5$.

::: figure fig:isb-take-negative {fig=s10-isb-take-negative width=0.9}
$2 - (-3)$ con i gettoni. (a) Il numero 2 come 5 gettoni positivi e 3 gettoni negativi. (b) I 3 gettoni negativi vengono tolti e restano 5 gettoni positivi. Quindi $2 - (-3) = 5$.
:::

I gruppi nella @fig:isb-take-negative e nella @fig:isb-take-positive partono allo stesso modo. Quando togli i gettoni positivi, il valore diminuisce. Quando togli i gettoni negativi, il valore aumenta. Il denaro racconta la stessa storia. Pensa a un gettone negativo come a un debito di 1. Se ti tolgono un debito di 3, sei più ricco di 3.

::: example ex:isb-minus-negative (Sottrarre numeri negativi)
1. $5 - (-2) = 5 + 2 = 7$.
2. $-7 - (-3) = -7 + 3 = -4$.
3. $-3 - (-8) = -3 + 8 = 5$.
4. $0 - (-6) = 0 + 6 = 6$.
5. $-2.5 - (-1.5) = -2.5 + 1.5 = -1$.
:::

::: example ex:isb-minus-non (Un controesempio)
Leo scrive $-3 - 5 = 2$ e dice: «Meno per meno fa più». Ma in $-3 - 5$ c'è una sola sottrazione. Il primo trattino è il segno del numero negativo $-3$ e fa parte del numero. Il secondo trattino significa «sottrai». Qui non c'è un «meno per meno». Con la regola, $-3 - 5 = -3 + (-5) = -8$. Sulla retta, lo spostamento da 5 a $-3$ è di 8 unità verso sinistra.
:::

## Molte addizioni e sottrazioni

La sottrazione non ha la proprietà commutativa: $8 - 3 = 5$, ma $3 - 8 = -5$. Non ha nemmeno la proprietà associativa: $(10 - 4) - 3 = 3$, ma $10 - (4 - 3) = 9$. Quindi non cambiare l'ordine né i raggruppamenti in una sottrazione. Puoi però prima trasformare ogni sottrazione in un'addizione. Allora hai una somma e le proprietà dell'addizione valgono di nuovo.

::: example ex:isb-long (Un calcolo lungo)
Calcola $7 - 12 - (-3) + (-5) - (-9)$.

Passo 1. Trasforma ogni sottrazione nell'addizione dell'opposto: $7 + (-12) + 3 + (-5) + 9$.

Passo 2. Somma i numeri positivi: $7 + 3 + 9 = 19$.

Passo 3. Somma i numeri negativi: $-12 + (-5) = -17$.

Passo 4. Somma i due risultati: $19 + (-17) = 2$.

Passo 5. Controlla da sinistra a destra: $7 - 12 = -5$, poi $-5 - (-3) = -2$, poi $-2 + (-5) = -7$, poi $-7 - (-9) = 2$. Le due risposte coincidono.
:::

::: pitfall pit:isb-minus-five (Leggi ad alta voce ogni trattino)
In $-3 - 5$ e $-3 - 6$, le risposte sono $-8$ e $-9$. Non sono 2, $-2$, 3 né $-3$. Leggi ad alta voce ogni trattino con il suo significato: «meno tre, sottrai cinque». Solo la sottrazione di un numero negativo diventa un'addizione. Un trattino all'inizio dell'espressione appartiene al numero.
:::

::: check chk:isb-subtracting-a-negative
1. Calcola $4 - (-6)$, $-4 - (-6)$ e $-4 - 6$.
2. Calcola $-3 - 6$ e $-3 - (-6)$.
3. A mezzanotte la temperatura è di $-8$ °C e a mezzogiorno è di 3 °C. Di quanti gradi è salita? Scrivi l'aumento come differenza.
4. Calcola $10 - 4 - (-2) - 9$.
:::
