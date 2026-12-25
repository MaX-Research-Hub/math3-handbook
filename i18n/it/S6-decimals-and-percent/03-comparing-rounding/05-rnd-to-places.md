---
title: Arrotondare a una o due cifre decimali
source: content/S6-decimals-and-percent/03-comparing-rounding/05-rnd-to-places.md
source_hash: "472b9162"
translator: agent
reviewed_by: ""
---

Ben corre per 60 m e Kim misura il tempo con un cronometro. Il cronometro mostra 9.47 secondi. Kim scrive il tempo in una tabella che ha una cifra decimale per ogni tempo. Il numero naturale più vicino, 9, è troppo lontano da 9.47. Allora Kim arrotonda il tempo a una cifra decimale, al decimo più vicino.

## Guarda la cifra della posizione successiva

La regola è la stessa dei numeri naturali. Per arrotondare a una cifra decimale, guarda la cifra dei centesimi, la cifra nella posizione successiva a destra. Per arrotondare a due cifre decimali, guarda la cifra dei millesimi. Se questa cifra è 5 o più, arrotonda per eccesso. Se è 4 o meno, arrotonda per difetto.

Il tempo 9.47 ha 7 centesimi. 7 è più di 5, quindi arrotondiamo per eccesso: $9.47 \approx 9.5$. Il tempo di Ben nella tabella è 9.5 secondi.

Guarda la @fig:rnd-to-places (a). La linea va da 2.9 a 3.0 ed è divisa in centesimi. Il numero 2.97 è oltre il punto medio, 2.95. Quindi 2.97, con una cifra decimale, si arrotonda per eccesso a 3.0. I 9 decimi e 1 decimo in più formano 10 decimi, che sono un intero. Scriviamo $2.97 \approx 3.0$. In (b), la linea va da 0.34 a 0.35 ed è divisa in millesimi. Il numero 0.348 è oltre il punto medio, 0.345. Quindi, con due cifre decimali, $0.348 \approx 0.35$.

::: figure fig:rnd-to-places {fig=s6-rnd-to-places width=1}
Due linee dei numeri con una linea tratteggiata nel punto medio di ciascuna. (a) Da 2.9 a 3.0, in centesimi: una freccia porta 2.97 a 3.0. (b) Da 0.34 a 0.35, in millesimi: una freccia porta 0.348 a 0.35.
:::

::: proposition prop:rnd-half-step (Di quanto si sposta un numero con l'arrotondamento)
Quando arrotondi al numero naturale più vicino, il numero arrotondato è a una distanza di al massimo 0.5 dal numero. Quando arrotondi a una cifra decimale, è a una distanza di al massimo 0.05 dal numero. Quando arrotondi a due cifre decimali, è a una distanza di al massimo 0.005 dal numero.
:::

::: proof (Perché funziona)
Prendi una cifra decimale. Il numero è tra due decimi vicini, come 2.9 e 3.0. Questi due decimi distano 0.1 l'uno dall'altro, e il punto medio è a 0.05 da ciascuno di essi. L'arrotondamento dà il decimo più vicino, oppure quello superiore quando il numero è esattamente nel punto medio. Il numero non è mai a più di 0.05 dal decimo più vicino, ed è esattamente a 0.05 da ciascuno di essi nel punto medio. Lo stesso ragionamento vale per i numeri naturali, che distano 1 l'uno dall'altro, e per i centesimi, che distano 0.01 l'uno dall'altro.
:::

::: example ex:rnd-one-place (Arrotonda a una cifra decimale)
Arrotonda a una cifra decimale. 6.042 ha 4 centesimi, quindi $6.042 \approx 6.0$. 0.96 ha 6 centesimi, quindi si arrotonda per eccesso: 9 decimi e 1 decimo in più sono 10 decimi, quindi $0.96 \approx 1.0$. 15.35 ha 5 centesimi, quindi $15.35 \approx 15.4$.
:::

::: example ex:rnd-two-places (Arrotonda a due cifre decimali)
Arrotonda a due cifre decimali. 1.204 ha 4 millesimi, quindi $1.204 \approx 1.20$. 5.995 ha 5 millesimi, quindi si arrotonda per eccesso: 99 centesimi e 1 centesimo in più formano un intero, quindi $5.995 \approx 6.00$.
:::

::: pitfall pit:rnd-keep-zero (Mantieni lo zero)
Ben arrotonda 2.97 a una cifra decimale e scrive 3. I numeri 3 e 3.0 sono uguali. Ma la domanda chiede una cifra decimale, quindi la risposta deve avere una cifra dopo la virgola. Lo 0 in 3.0 dice a chi legge che il numero è arrotondato al decimo più vicino. Scrivi $2.97 \approx 3.0$.
:::

::: check chk:rnd-places
1. Arrotonda 4.762 a una cifra decimale e a due cifre decimali.
2. Arrotonda 0.096 a due cifre decimali.
3. Un numero con due cifre decimali, arrotondato a una cifra decimale, dà 1.4. Qual è il più piccolo numero possibile? Qual è il più grande?
:::
