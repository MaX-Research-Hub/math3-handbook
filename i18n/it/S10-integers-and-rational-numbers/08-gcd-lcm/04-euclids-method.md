---
title: Algoritmo di Euclide
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/04-euclids-method.md
source_hash: "3fdb7613"
translator: agent
reviewed_by: ""
---

Calcola $\gcd(1071, 462)$. Le scomposizioni in fattori primi non sono facili da trovare. Euclide descrisse un metodo che non richiede nessuna scomposizione. Si basa su un fatto sulla sottrazione.

::: proposition prop:gcl-subtract (Un divisore comune divide la differenza)
Sia $a$ maggiore di $b$. Ogni divisore comune di $a$ e $b$ divide $a - b$. Ogni divisore comune di $a - b$ e $b$ divide $a$. Quindi $\gcd(a, b) = \gcd(a - b, b)$.
:::

::: proof
Sia $d$ un divisore di $a$ e $b$, quindi $a = d \times m$ e $b = d \times n$. Allora $a - b = d \times (m - n)$, quindi $d$ divide $a - b$. Ora sia $d$ un divisore di $a - b$ e $b$. Allora $a = (a - b) + b$ è una somma di due multipli di $d$, quindi $d$ divide $a$. Le coppie $a, b$ e $a - b, b$ hanno quindi gli stessi divisori comuni, e perciò lo stesso massimo comune divisore.
:::

Possiamo così sostituire il numero maggiore con la differenza, più volte. I numeri diventano più piccoli, ma il massimo comune divisore non cambia. Quando i due numeri sono uguali, il MCD è quel numero. Per 18 e 12: $\gcd(18, 12) = \gcd(6, 12) = \gcd(6, 6) = 6$.

La @fig:gcl-squares mostra gli stessi passi con un rettangolo di 18 per 12. Ritaglia il quadrato più grande, di lato 12. Resta una striscia di 6 per 12. Ritaglia dalla striscia quadrati di lato 6. L'ultimo quadrato ha lato $\gcd(18, 12) = 6$, e con quadrati di questa misura si ricopre tutto il rettangolo.

::: figure fig:gcl-squares {fig=s10-gcl-squares width=0.6}
L'algoritmo di Euclide su un rettangolo di 18 per 12: ritaglia un quadrato di lato 12, poi due quadrati di lato 6. L'ultimo quadrato ha lato $\gcd(18, 12) = 6$.
:::

## I resti rendono il calcolo più veloce

Quando un numero è molto più grande dell'altro, bisogna sottrarre lo stesso numero molte volte. La divisione con resto fa tutte queste sottrazioni in un solo passo. Se $a = q \times b + r$, sottraendo $b$ da $a$ per $q$ volte resta $r$. Quindi $\gcd(a, b) = \gcd(b, r)$. Ripeti finché il resto è 0. L'ultimo resto diverso da 0 è il MCD.

::: example ex:gcl-euclid (Algoritmo di Euclide)
1. $\gcd(84, 126)$: $126 = 1 \times 84 + 42$ e $84 = 2 \times 42 + 0$. Quindi $\gcd(84, 126) = 42$.
2. $\gcd(1071, 462)$: $1071 = 2 \times 462 + 147$, poi $462 = 3 \times 147 + 21$, poi $147 = 7 \times 21 + 0$. Quindi $\gcd(1071, 462) = 21$.
3. $\gcd(35, 12)$: $35 = 2 \times 12 + 11$, $12 = 1 \times 11 + 1$, $11 = 11 \times 1 + 0$. Quindi il MCD è 1, e 35 e 12 sono primi tra loro.
:::

::: example ex:gcl-euclid-non (Un controesempio)
Leo pensa che $\gcd(a, b)$ sia sempre $a - b$. Per 18 e 12 funziona per caso: $18 - 12 = 6$. Ma per 20 e 8, $20 - 8 = 12$, e 12 non divide 8. La differenza è un passo del metodo, non la risposta: $\gcd(20, 8) = \gcd(12, 8) = \gcd(4, 8) = \gcd(4, 4) = 4$.
:::

## Un metodo con i resti

::: example ex:gcl-method-euclid (Ridurre ai minimi termini con i resti)
Riduci $\tfrac{391}{493}$ ai minimi termini.

Passo 1. Dividi il numero maggiore per il minore: $493 = 1 \times 391 + 102$.

Passo 2. Dividi 391 per il resto 102: $391 = 3 \times 102 + 85$.

Passo 3. Continua: $102 = 1 \times 85 + 17$, e $85 = 5 \times 17 + 0$.

Passo 4. L'ultimo resto diverso da 0 è 17. Quindi $\gcd(391, 493) = 17$.

Passo 5. Dividi: $391 \div 17 = 23$ e $493 \div 17 = 29$. Quindi $\tfrac{391}{493} = \tfrac{23}{29}$.
:::

::: pitfall pit:gcl-last-remainder (La risposta non è 0)
Il metodo si ferma quando il resto è 0. Ma il MCD è il resto del passo precedente, l'ultimo diverso da 0. Nell'esempio qui sopra, il MCD è 17, non 0.
:::

::: check chk:gcl-euclids-method
1. Usa la sottrazione per calcolare $\gcd(45, 27)$.
2. Usa i resti per calcolare $\gcd(252, 198)$.
3. Usa l'algoritmo di Euclide per stabilire se 221 e 323 sono primi tra loro.
4. Perché il MCD non cambia quando sostituisci $a$ con $a - b$?
:::
