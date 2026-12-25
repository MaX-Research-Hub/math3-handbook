---
title: Arrotondare al numero naturale più vicino
source: content/S6-decimals-and-percent/03-comparing-rounding/04-rnd-nearest-whole.md
source_hash: "56777b1f"
translator: agent
reviewed_by: ""
---

La vecchia bilancia di Ben mostra solo chilogrammi interi. Per la zucca di Lan di 2.3 kg mostra 2 kg. La zucca sta tra 2 kg e 3 kg ed è più vicina a 2 kg. In S2, Capitolo 7, hai arrotondato i numeri naturali alle decine più vicine. Ora arrotondiamo i numeri decimali al numero naturale più vicino.

## Quale numero naturale è più vicino?

Guarda la @fig:rnd-nearest-whole. La linea va da 3 a 4 ed è divisa in decimi. Il numero 3.4 dista 4 decimi da 3 e 6 decimi da 4. È più vicino a 3, quindi 3.4 arrotondato dà 3. Il numero 3.7 dista 7 decimi da 3 e 3 decimi da 4. È più vicino a 4, quindi 3.7 arrotondato dà 4.

::: figure fig:rnd-nearest-whole {fig=s6-rnd-nearest-whole width=1}
Una linea dei numeri da 3 a 4 divisa in decimi. La linea tratteggiata segna 3.5, il punto medio. Una freccia va da 3.4 a 3 e un'altra freccia va da 3.7 a 4.
:::

La linea tratteggiata segna il punto medio, 3.5. Dista 5 decimi da 3 e 5 decimi da 4. I due numeri naturali sono ugualmente vicini. Come in S2, Capitolo 7, ci si è messi d'accordo su una regola: un numero che sta esattamente a metà si arrotonda per eccesso. Quindi 3.5 arrotondato dà 4.

Quando arrotondiamo, scriviamo il simbolo $\approx$. Scriviamo $3.4 \approx 3$ e lo leggiamo «3.4 è circa uguale a 3» oppure «3.4 è circa 3». Due numeri sono **circa uguali** quando sono vicini tra loro. Il simbolo $=$ dice che due numeri sono uguali. Il simbolo $\approx$ dice che sono vicini, ma magari non uguali.

::: proposition prop:rnd-whole (Arrotondare al numero naturale più vicino)
Per arrotondare un numero decimale al numero naturale più vicino, guarda la sua cifra dei decimi. Se la cifra dei decimi è 0, 1, 2, 3 o 4, arrotonda per difetto: tieni la parte intera. Se la cifra dei decimi è 5, 6, 7, 8 o 9, arrotonda per eccesso: aggiungi 1 alla parte intera.
:::

::: proof (Perché funziona)
Prendi 3.4 e 3.48. La parte intera è 3 per tutti e due, quindi ogni numero sta tra 3 e 4. La cifra dei decimi è 4, quindi ogni numero è minore di 3.5: 3.48 è 348 centesimi e 3.5 è 350 centesimi. Un numero minore di 3.5 è più vicino a 3 che a 4. Ora prendi 3.7 e 3.52. La cifra dei decimi è 5 o più, quindi ogni numero è 3.5 o più. Un numero maggiore di 3.5 è più vicino a 4, e per la regola il numero 3.5 si arrotonda per eccesso. Quindi solo la cifra dei decimi decide, e le cifre dopo non contano.
:::

::: example ex:rnd-whole-list (Arrotondare alcuni numeri decimali)
Arrotonda al numero naturale più vicino. 6.8 ha 8 decimi, quindi $6.8 \approx 7$. 12.49 ha 4 decimi, quindi $12.49 \approx 12$. 0.5 ha 5 decimi, quindi $0.5 \approx 1$. 9.6 ha 6 decimi, quindi si arrotonda per eccesso a $9 + 1 = 10$. 4.05 ha 0 decimi, quindi $4.05 \approx 4$.
:::

::: example ex:rnd-measure (Arrotondare una misura)
Kim misura la sua matita. È lunga 14.7 cm. La sua amica le chiede quanto è lunga. Kim risponde «circa 15 cm», perché 14.7 ha 7 decimi: $14.7 \approx 15$.
:::

::: pitfall pit:rnd-in-steps (Arrotondare in un solo passaggio)
Kim arrotonda 2.47 al numero naturale più vicino. Prima lo arrotonda a 2.5 e poi arrotonda 2.5 a 3. Ma 2.47 è minore di 2.5, quindi è più vicino a 2 che a 3. Guarda la cifra dei decimi del numero stesso: è 4. Quindi $2.47 \approx 2$. Non arrotondare a passaggi.
:::

::: check chk:rnd-whole
1. Arrotonda al numero naturale più vicino: 5.6; 5.06; 19.5 e 0.38.
2. Quali numeri con una cifra decimale si arrotondano a 8?
3. Lan dice che $3.49 \approx 4$, perché con un 9 si arrotonda per eccesso. Ha ragione? Spiega.
:::
