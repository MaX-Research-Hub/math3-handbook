---
title: Sottrarre numeri decimali
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/04-dadd-subtracting.md
source_hash: "b785da76"
translator: agent
reviewed_by: ""
---

Per sottrarre numeri decimali usiamo lo stesso metodo dell'addizione. Allinea le virgole, riempi gli spazi vuoti con degli zeri e sottrai ogni colonna da destra verso sinistra. Quando una colonna non ha abbastanza, scomponiamo una parte della posizione a sinistra, come hai fatto in S2, Capitolo 5.

## Togliere da un intero

Lan ha 1 m di nastro. Taglia 0.37 m per fare un fiocco. Quanto resta? Guarda la @fig:dadd-one-minus. Il quadrato intero è 1 m. Le prime 37 caselle sono tratteggiate: è la parte che Lan taglia.

::: figure fig:dadd-one-minus {fig=s6-dadd-one-minus width=0.4}
Un quadrato da cento. Le prime 37 caselle, 3 colonne e 7 caselle, sono tratteggiate. Le altre 63 caselle sono colorate.
:::

Le caselle colorate sono quelle che restano. Ci sono 6 colonne intere e 3 caselle, quindi restano 63 caselle: $1 - 0.37 = 0.63$ m.

Puoi trovare il risultato anche con le coppie che fanno 100. 37 e 63 fanno 100, quindi 37 centesimi e 63 centesimi fanno 1 intero. Per togliere un decimale da 1, trova quanti centesimi gli mancano per arrivare a 100.

## Scomporre un'unità o un decimo

Calcola $5.2 - 1.75$. Il numero 5.2 non ha centesimi, quindi scrivilo come 5.20. Ora le virgole sono una sotto l'altra, come nella @fig:dadd-sub-columns.

::: figure fig:dadd-sub-columns {fig=s6-dadd-sub-columns width=0.45}
$5.20 - 1.75$ in colonna. Lo 0 di 5.20 è colorato. I 2 decimi sono cancellati e diventano 11, gli 0 centesimi diventano 10, e le 5 unità diventano 4. La differenza è 3.45.
:::

- *Centesimi.* $0 - 5$ non si può fare. Scomponi 1 dei 2 decimi in 10 centesimi. Ora c'è 1 decimo e 10 centesimi. $10 - 5 = 5$.
- *Decimi.* $1 - 7$ non si può fare. Scomponi 1 delle 5 unità in 10 decimi. Ora ci sono 4 unità e $1 + 10 = 11$ decimi. $11 - 7 = 4$.
- *Unità.* $4 - 1 = 3$.

Quindi $5.2 - 1.75 = 3.45$. Controlla con un'addizione: $3.45 + 1.75 = 5.20$. I riporti della verifica disfano i cambi della sottrazione.

::: example ex:dadd-zeros-across (Zero nel numero in alto)
Calcola $4 - 2.36$. Scrivi 4 come 4.00. Non ci sono centesimi né decimi da scomporre, quindi prima scomponi 1 delle 4 unità in 10 decimi. Poi scomponi 1 di questi 10 decimi in 10 centesimi. Ora ci sono 3 unità, 9 decimi e 10 centesimi. I centesimi: $10 - 6 = 4$. I decimi: $9 - 3 = 6$. Le unità: $3 - 2 = 1$. Quindi $4 - 2.36 = 1.64$.
:::

::: pitfall pit:dadd-empty-place (Uno spazio vuoto non è una cifra libera)
In $5.2 - 1.75$, alcuni scrivono 5 nei centesimi del risultato. Vedono uno spazio vuoto sopra il 5 e ricopiano giù il 5, come se lo spazio vuoto non ci fosse. Ottengono 3.55. Ma lo spazio vuoto vale 0 centesimi, e non possiamo togliere 5 centesimi da 0 centesimi senza un cambio. Scrivi prima lo 0. Così vedi che devi scomporre un decimo.
:::

## Contare in avanti sulla linea dei numeri

C'è un secondo modo per sottrarre, spesso più facile a mente. La differenza è la distanza tra due numeri sulla linea dei numeri. Quindi $5.2 - 1.75$ è la distanza da 1.75 a 5.2. Contiamo in avanti da 1.75 con salti facili, come nella @fig:dadd-count-up.

::: figure fig:dadd-count-up {fig=s6-dadd-count-up width=0.95}
Una linea dei numeri da 1 a 6. I salti vanno da 1.75 a 2, da 2 a 5 e da 5 a 5.2. Sono etichettati +0.25, +3 e +0.2.
:::

- Da 1.75 al numero naturale successivo, 2, c'è un salto di 0.25.
- Da 2 a 5 c'è un salto di 3.
- Da 5 a 5.2 c'è un salto di 0.2.

I salti danno $0.25 + 3 + 0.2 = 3.45$. È lo stesso risultato del metodo in colonna. Spesso chi dà il resto in un negozio conta in avanti così.

::: proposition prop:dadd-check-sub (Controllare una sottrazione con un'addizione)
Per i numeri decimali $a$, $b$ e $d$, se $a - b = d$, allora $d + b = a$.
:::

::: proof (Perché funziona)
Sulla linea dei numeri, $a - b = d$ significa che la distanza da $b$ ad $a$ è $d$. Quindi un salto di $d$ da $b$ arriva ad $a$, come nella @fig:dadd-count-up. Questo significa che $b + d = a$, e $b + d$ è uguale a $d + b$.
:::

::: example ex:dadd-heights (Quanto è più alto?)
Kim è alta 1.42 m. Suo fratello è alto 1.8 m. Di quanto è più alto suo fratello? Conta in avanti da 1.42. Un salto di 0.08 arriva a 1.5 e un salto di 0.3 arriva a 1.8. I salti fanno 0.38, quindi il fratello è più alto di 0.38 m. Verifica: $1.42 + 0.38 = 1.80$.
:::

::: check chk:dadd-subtracting
1. Calcola $1 - 0.45$ e $1 - 0.08$.
2. Calcola $6.3 - 2.58$ in colonna. Controlla il risultato con un'addizione.
3. Calcola $3.1 - 2.85$ contando in avanti sulla linea dei numeri.
:::
