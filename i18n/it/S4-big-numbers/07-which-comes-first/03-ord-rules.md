---
title: L'ordine delle operazioni
source: content/S4-big-numbers/07-which-comes-first/03-ord-rules.md
source_hash: "dbe3cc93"
translator: agent
reviewed_by: ""
---

Ora conosci due regole: prima le parentesi; poi moltiplicazioni e divisioni prima di addizioni e sottrazioni. Resta una domanda. Che cosa fai quando due segni sono dello stesso tipo?

## Tre passi

Ecco l'accordo completo. Lo chiamiamo **ordine delle operazioni**.

1. Calcola prima la parte tra parentesi.
2. Poi moltiplica e dividi, da sinistra a destra.
3. Poi addiziona e sottrai, da sinistra a destra.

La @fig:s4-ord-levels mostra l'ordine come una scala con tre gradini. Parti dal gradino più in alto. Quando non c'è più nulla da fare su un gradino, scendi al gradino successivo. Sui due gradini più bassi, le frecce dicono «da sinistra a destra».

::: figure fig:s4-ord-levels {fig=s4-ord-levels width=0.8}
L'ordine delle operazioni come una scala. Il passo 1 è le parentesi. Il passo 2 è moltiplica e dividi. Il passo 3 è addiziona e sottrai. Nei passi 2 e 3, calcola da sinistra a destra.
:::

La moltiplicazione e la divisione sono sullo stesso gradino, quindi nessuna delle due viene prima. Falle nell'ordine in cui le leggi, da sinistra a destra. Lo stesso vale per l'addizione e la sottrazione.

## Togli, poi togli ancora

Ben ha 20 carte. Ne dà 5 a Lan e poi 3 a Kim. Quante carte ha adesso? L'espressione è $20 - 5 - 3$. Calcola da sinistra a destra:
$$20 - 5 - 3 = 15 - 3 = 12.$$
Ben ha 12 carte. Guarda la @fig:s4-ord-hops. Da 20 si salta indietro di 5 e si arriva a 15. Poi si salta indietro di 3 e si arriva a 12.

::: figure fig:s4-ord-hops {fig=s4-ord-hops width=0.85}
Due salti indietro da 20: un salto di 5 fino a 15, poi un salto di 3 fino a 12. Anche un solo salto lungo, di 8, porta da 20 a 12.
:::

Il salto lungo nella @fig:s4-ord-hops mostra un'altra cosa. Ben dà via in tutto $5 + 3 = 8$ carte, e anche $20 - 8$ fa 12. Questo vale sempre.

::: proposition prop:ord-take-two (Togliere due numeri)
Togliere un numero e poi un altro è lo stesso che togliere la loro somma:
$$a - b - c = a - (b + c).$$
Per esempio, $20 - 5 - 3 = 20 - (5 + 3) = 12$.
:::

::: proof (Perché funziona)
Guarda la linea dei numeri nella @fig:s4-ord-hops. Togliere $b$ è un salto indietro di $b$. Poi togliere $c$ è un salto indietro di $c$ dal punto in cui sei arrivato. I due salti insieme tornano indietro di $b + c$ in tutto. Un solo salto indietro di $b + c$ da $a$ arriva allo stesso numero.
:::

::: pitfall pit:ord-add-first (Non fare prima il pezzo a destra)
Lan calcola $20 - 5 - 3$ così: «$5 - 3 = 2$, e $20 - 2 = 18$». Ma così trova $20 - (5 - 3)$. Questa è un'espressione diversa. Ben dà via 5 carte e poi altre 3 carte. Non dà via 5 carte e ne riprende 3. Per la @prop:ord-take-two, il valore è $20 - (5 + 3) = 12$. Allo stesso modo, $20 - 5 + 3 = 15 + 3 = 18$, non $20 - 8 = 12$.
:::

## Dividi, poi moltiplica

La stessa regola vale per $\times$ e $\div$. Ben ha 24 uova in 4 scatole uguali. Prende 2 scatole. Quante uova prende? L'espressione è $24 \div 4 \times 2$. Calcola da sinistra a destra:
$$24 \div 4 \times 2 = 6 \times 2 = 12.$$
Ogni scatola ha $24 \div 4 = 6$ uova, e 2 scatole hanno 12 uova.

Se moltiplichi prima, trovi $4 \times 2 = 8$ e $24 \div 8 = 3$. Questo è il valore di $24 \div (4 \times 2)$, un'espressione diversa. Non corrisponde alla storia: Ben prende più di 3 uova.

::: example ex:ord-same-step (Segni sullo stesso gradino)
Calcola il valore di ogni espressione.

1. $30 - 10 + 5$
2. $36 \div 6 \times 3$
3. $8 \times 5 \div 4$

*Risposta.* Calcola sempre da sinistra a destra.

1. $30 - 10 + 5 = 20 + 5 = 25$.
2. $36 \div 6 \times 3 = 6 \times 3 = 18$.
3. $8 \times 5 \div 4 = 40 \div 4 = 10$.
:::

::: example ex:ord-all-steps (Tutti e tre i passi)
Calcola il valore di $40 - 12 \div (5 - 2) \times 3$.

*Risposta.* Il passo 1 è le parentesi. Il passo 2 è la divisione, poi la moltiplicazione, da sinistra a destra. Il passo 3 è la sottrazione.
$$40 - 12 \div (5 - 2) \times 3 = 40 - 12 \div 3 \times 3 = 40 - 4 \times 3 = 40 - 12 = 28.$$
:::

::: check chk:ord-rules
1. Calcola il valore di $50 - 20 - 10$ e di $50 - 20 + 10$.
2. Calcola il valore di $18 \div 3 \times 2$.
3. Calcola il valore di $5 \times (8 - 2) \div 3$.
:::
