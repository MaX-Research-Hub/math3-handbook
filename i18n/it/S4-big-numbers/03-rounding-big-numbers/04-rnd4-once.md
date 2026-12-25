---
title: Arrotonda una volta sola, e attento ai 9
source: content/S4-big-numbers/03-rounding-big-numbers/04-rnd4-once.md
source_hash: "e2288049"
translator: agent
reviewed_by: ""
---

Quando arrotondi, due cose possono creare problemi: arrotondare due volte, e i 9.

## Arrotonda solo una volta

Ben deve arrotondare 4349 al centinaio più vicino. Pensa: «Alla decina più vicina, 4349 fa 4350. E 4350 arrotondato per eccesso fa 4400». Guarda la @fig:s4-rnd4-twice per vedere che cosa non va.

::: figure fig:s4-rnd4-twice {fig=s4-rnd4-twice width=1}
4349 dista 49 da 4300 e 51 da 4400. È prima del punto medio, quindi si arrotonda a 4300. Il percorso tratteggiato sopra la linea arrotonda due volte, prima a 4350 e poi a 4400, e finisce al centinaio sbagliato.
:::

4349 dista 49 da 4300 e 51 da 4400. Quindi 4300 è più vicino, e 4349 si arrotonda a 4300. Quando Ben ha arrotondato prima a 4350, ha portato il numero nel punto medio. Poi la regola del punto medio lo ha fatto salire. Il secondo passo è partito da 4350, non da 4349.

::: pitfall pit:rnd4-twice (Non arrotondare due volte)
Per arrotondare a una posizione, arrotonda il numero stesso, una volta sola. Guarda solo la cifra subito dopo la posizione di arrotondamento. In 4349 quella cifra è la cifra delle decine, 4, quindi arrotonda per difetto: 4300. Il 9 delle unità non conta.
:::

::: example ex:rnd4-once (Solo la cifra successiva)
Arrotonda $27\,489$ al migliaio più vicino.

*Risposta.* La cifra delle migliaia è 7, e la cifra successiva è 4. Quindi arrotonda per difetto: $27\,000$. L'8 e il 9 a destra non contano. Se arrotondi a più riprese partendo da destra, ottieni $27\,490$, poi $27\,500$, poi $28\,000$, che è sbagliato.
:::

## Arrotondare i 9

Arrotonda 9960 al centinaio più vicino. La cifra delle centinaia è 9, e la cifra successiva, la cifra delle decine, è 6. Quindi arrotonda per eccesso: aggiungi un centinaio. Ma la cifra delle centinaia è già 9. La @fig:s4-rnd4-nine mostra che cosa succede.

::: figure fig:s4-rnd4-nine {fig=s4-rnd4-nine width=1}
In alto: 9960 dista 60 da 9900 e 40 da $10\,000$, quindi si arrotonda per eccesso a $10\,000$. In basso: 99 centinaia più un altro centinaio fanno 100 centinaia, quindi i 9 diventano 0, e un 1 entra in una nuova posizione a sinistra.
:::

9960 è 99 centinaia e 60 in più. Un centinaio in più fa 100 centinaia, e 100 centinaia sono $10\,000$. Sulla linea dei numeri, 9960 è tra 9900 e $10\,000$, ed è più vicino a $10\,000$. Quindi 9960 si arrotonda a $10\,000$. Il numero arrotondato ha cinque cifre, una in più di 9960.

È lo stesso che succede quando aggiungi uno e con i 9 c'è il riporto: $99 + 1 = 100$. Ogni 9 diventa 0, e l'1 passa alla posizione successiva a sinistra.

::: example ex:rnd4-nines (Arrotondare i 9)
Arrotonda $39\,700$ al migliaio più vicino, e $996\,000$ alla decina di migliaia più vicina.

*Risposta.* In $39\,700$ la cifra delle migliaia è 9 e la cifra successiva è 7, quindi arrotonda per eccesso. 39 migliaia più un'altra fanno 40 migliaia: $40\,000$. In $996\,000$ la cifra delle decine di migliaia è 9 e la cifra successiva è 6, quindi arrotonda per eccesso. 99 decine di migliaia più un'altra fanno 100 decine di migliaia: $1\,000\,000$.
:::

::: check chk:rnd4-once
1. Arrotonda 2449 al centinaio più vicino.
2. Arrotonda 6951 al centinaio più vicino e alla decina più vicina.
3. Arrotonda $199\,800$ al migliaio più vicino.
:::
