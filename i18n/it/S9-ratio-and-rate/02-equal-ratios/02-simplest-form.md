---
title: Ridurre ai minimi termini
source: content/S9-ratio-and-rate/02-equal-ratios/02-simplest-form.md
source_hash: "19364bd3"
translator: agent
reviewed_by: ""
---

Una classe ha 12 ragazze e 18 ragazzi. Il rapporto tra ragazze e ragazzi è $12 : 18$. È corretto, ma è difficile da immaginare. Dividi entrambi i termini per 2 e ottieni $6 : 9$. Dividi entrambi i termini per 3 e ottieni $2 : 3$. Ora l'immagine è facile: per ogni 2 ragazze ci sono 3 ragazzi. Tutti e tre i rapporti sono equivalenti, per la @prop:eqr-same-mix, e $2 : 3$ ha i numeri interi più piccoli.

## Il massimo comune divisore

Puoi passare da $12 : 18$ a $2 : 3$ in un solo passo. Il massimo comune divisore di 12 e 18 è 6. Metti le ragazze in gruppi di 6 e i ragazzi in gruppi di 6, come nella @fig:eqr-gcf. Ci sono 2 gruppi di ragazze e 3 gruppi di ragazzi. Quindi $12 : 18 = 2 : 3$.

::: figure fig:eqr-gcf {fig=s9-eqr-gcf width=0.85}
12 ragazze e 18 ragazzi in gruppi di 6. Ci sono 2 gruppi di ragazze e 3 gruppi di ragazzi, quindi $12 : 18 = 2 : 3$. I gruppi contengono 6 perché 6 è il massimo comune divisore di 12 e 18.
:::

::: definition def:eqr-simplest (Ridotto ai minimi termini) {lean="none: school language; the proposition below gives the content"}
Un rapporto tra numeri interi è **ridotto ai minimi termini** quando i suoi termini non hanno un divisore comune maggiore di 1.
:::

Il rapporto $2 : 3$ è ridotto ai minimi termini, perché l'unico divisore comune di 2 e 3 è 1. Il rapporto $6 : 9$ non è ridotto ai minimi termini, perché 3 è un divisore comune di 6 e 9. Il rapporto $4 : 9$ è ridotto ai minimi termini, anche se né 4 né 9 sono numeri primi. I divisori di 4 sono 1, 2 e 4, e i divisori di 9 sono 1, 3 e 9, e solo 1 compare in entrambe le liste.

::: proposition prop:eqr-gcf (Dividere per il massimo comune divisore)
Siano $a$ e $b$ numeri interi maggiori di 0, e sia $g$ il loro massimo comune divisore. Allora $a \div g : b \div g$ è equivalente a $a : b$, ed è ridotto ai minimi termini.
:::

::: proof
Il rapporto $a \div g : b \div g$ è equivalente a $a : b$ per la @prop:eqr-same-mix, perché abbiamo diviso entrambi i termini per lo stesso numero. Ora supponiamo che i suoi termini abbiano ancora un divisore comune $f$ maggiore di 1. Allora $a \div g$ è $f$ volte un numero intero, quindi $a$ è $f \times g$ volte un numero intero. Allo stesso modo, $b$ è $f \times g$ volte un numero intero. Quindi $f \times g$ è un divisore comune di $a$ e $b$, ed è maggiore di $g$. Ma non è possibile, perché $g$ è il massimo comune divisore. Quindi i termini non hanno un divisore comune maggiore di 1.
:::

::: example ex:eqr-simplify (Ridurre un rapporto ai minimi termini)
Scrivi $24 : 36$ ridotto ai minimi termini.

Passo 1. Trova il massimo comune divisore. I divisori di 24 sono 1, 2, 3, 4, 6, 8, 12, 24. I divisori di 36 sono 1, 2, 3, 4, 6, 9, 12, 18, 36. Il massimo comune divisore è 12.

Passo 2. Dividi entrambi i termini per 12. $24 \div 12 = 2$ e $36 \div 12 = 3$.

Passo 3. Scrivi la risposta. $24 : 36 = 2 : 3$.
:::

Puoi anche dividere in piccoli passi: $24 : 36 = 12 : 18 = 6 : 9 = 2 : 3$. Funziona, ma devi continuare finché non resta nessun divisore comune.

Anche un rapporto di tre termini si può ridurre ai minimi termini. Il massimo comune divisore di 6, 9 e 15 è 3, quindi $6 : 9 : 15 = 2 : 3 : 5$.

## Decimali e frazioni

Una ricetta usa 1.5 tazze di latte per ogni 2 tazze di farina. Il rapporto $1.5 : 2$ è corretto, ma un rapporto tra numeri interi è più facile da leggere. Moltiplica entrambi i termini per 2: $1.5 \times 2 = 3$ e $2 \times 2 = 4$. Quindi $1.5 : 2 = 3 : 4$, come nella @fig:eqr-decimals.

::: figure fig:eqr-decimals {fig=s9-eqr-decimals width=0.85}
Trasformare un rapporto in numeri interi. (a) $1.5 : 2$ moltiplicato per 2 dà $3 : 4$. (b) $\tfrac{1}{2} : \tfrac{3}{4}$ moltiplicato per 4 dà $2 : 3$.
:::

Per i decimali, moltiplica per 10, 100 o 1000 finché entrambi i termini diventano numeri interi, poi riduci ai minimi termini. Per le frazioni, moltiplica per un denominatore comune. In $\tfrac{1}{2} : \tfrac{3}{4}$, il denominatore comune è 4, e $\tfrac{1}{2} \times 4 = 2$ e $\tfrac{3}{4} \times 4 = 3$. Quindi $\tfrac{1}{2} : \tfrac{3}{4} = 2 : 3$.

::: example ex:eqr-decimals (Un rapporto di decimali)
Una corda è lunga 0.6 m e un'altra 1.5 m. Scrivi il rapporto tra le lunghezze ridotto ai minimi termini.

Passo 1. Ottieni numeri interi. Moltiplica entrambi i termini per 10: $0.6 : 1.5 = 6 : 15$.

Passo 2. Riduci ai minimi termini. Il massimo comune divisore di 6 e 15 è 3, quindi $6 : 15 = 2 : 5$.

Passo 3. Controlla. $0.6 \div 2 = 0.3$ e $1.5 \div 5 = 0.3$, quindi entrambe le corde sono fatte di pezzi da 0.3 m: 2 pezzi e 5 pezzi.
:::

Quando le quantità hanno unità diverse, convertile prima in una sola unità, come nella @sec:order-and-units. Il rapporto tra 50 cm e 2 m è $50 : 200$, cioè $1 : 4$ ridotto ai minimi termini.

::: pitfall pit:eqr-stop-early (Non fermarti troppo presto)
Leo riduce $18 : 27$ e divide entrambi i termini per 3. Ottiene $6 : 9$ e si ferma. Ma 6 e 9 hanno ancora il divisore comune 3, quindi $6 : 9$ non è ridotto ai minimi termini. Il rapporto ridotto ai minimi termini è $2 : 3$. Dividi per il massimo comune divisore oppure, prima di fermarti, controlla se nella risposta è rimasto un divisore comune.
:::

::: check chk:eqr-simplest-form
1. Scrivi $15 : 25$ e $28 : 42$ ridotti ai minimi termini.
2. $8 : 15$ è ridotto ai minimi termini? Spiega.
3. Scrivi $2.5 : 4$ come rapporto tra numeri interi ridotto ai minimi termini.
4. Scrivi $\tfrac{2}{3} : \tfrac{5}{6}$ come rapporto tra numeri interi ridotto ai minimi termini.
5. Scrivi il rapporto tra 400 g e 1 kg ridotto ai minimi termini.
:::
