---
title: Il minimo comune denominatore
source: content/S5-fractions/06-different-denominators/04-least-common-denominator.md
source_hash: "cf6da54d"
translator: agent
reviewed_by: ""
---

Il prodotto dei denominatori funziona sempre. Però può dare parti piccole. Prendi $\frac{1}{4} + \frac{1}{6}$. Il prodotto è $4 \times 6 = 24$, quindi possiamo contare in ventiquattresimi: $\frac{6}{24} + \frac{4}{24} = \frac{10}{24}$. È giusto, ma i ventiquattresimi sono piccoli e i numeri sono grandi. Esiste una parte più grande che va bene sia per i quarti sia per i sesti? Nel Capitolo 4 hai incontrato un denominatore comune più piccolo. Ora gli diamo un nome.

## Multipli dei denominatori

Una parte va bene per i quarti quando il suo denominatore è un multiplo di 4. Va bene per i sesti quando il suo denominatore è un multiplo di 6. Quindi cerchiamo i numeri che sono multipli sia di 4 sia di 6. In S4, Capitolo 8, hai elencato i multipli con i salti sulla linea dei numeri. La @fig:common-multiples mostra i salti di 4 e i salti di 6.

::: figure fig:common-multiples {fig=s5-common-multiples width=0.95}
Una linea dei numeri da 0 a 24. I salti di 4 sopra la linea cadono su 4, 8, 12, 16, 20, 24. I salti di 6 sotto la linea cadono su 6, 12, 18, 24. Tutti e due cadono su 12 e su 24.
:::

- Multipli di 4: 4, 8, **12**, 16, 20, **24**, ...
- Multipli di 6: 6, **12**, 18, **24**, ...

I due tipi di salti cadono tutti e due su 12 e su 24. Il primo punto in cui si incontrano è 12. Quindi i dodicesimi vanno bene per i quarti e per i sesti, e 12 è il numero più piccolo che va bene. Chiamiamo 12 il **minimo comune denominatore** di $\frac{1}{4}$ e $\frac{1}{6}$. È il minimo comune multiplo dei due denominatori.

::: definition def:common-least (Minimo comune denominatore)
Il minimo comune denominatore di due frazioni è il numero più piccolo che è multiplo di entrambi i denominatori.
:::

Ora sommiamo in dodicesimi. Quattro quarti fanno 12 dodicesimi, quindi ogni quarto è 3 dodicesimi. Ogni sesto è 2 dodicesimi. La @fig:common-quarters-sixths lo mostra con le strisce.

$$\frac{1}{4} + \frac{1}{6} = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}$$

::: figure fig:common-quarters-sixths {fig=s5-common-quarters-sixths width=0.95}
Tre strisce della stessa lunghezza. In alto: un quarto, che è 3 dodicesimi. Al centro: un sesto, che è 2 dodicesimi. In basso: una striscia in dodicesimi, con 3 colorate e 2 tratteggiate, cinque dodicesimi.
:::

La somma $\frac{10}{24}$, trovata con il prodotto, è la stessa quantità di $\frac{5}{12}$: taglia ogni dodicesimo in 2 parti uguali, e 5 dodicesimi diventano 10 ventiquattresimi. Entrambe le risposte sono giuste. Con il minimo comune denominatore, i numeri sono più piccoli, e spesso non serve semplificare alla fine.

## Come trovarlo

1. Prendi il denominatore più grande.
2. È un multiplo del denominatore più piccolo? Se sì, è il minimo comune denominatore.
3. Se no, prendi il multiplo successivo del denominatore più grande e controlla di nuovo.

È un modo veloce, senza scrivere i due elenchi. Elenchi solo i multipli del numero più grande e provi ciascuno.

::: example ex:common-sixths-eighths (Sesti e ottavi)
Calcola $\frac{5}{6} + \frac{3}{8}$. Il denominatore maggiore è 8. L'8 è un multiplo di 6? No. E il 16? No. E il 24? Sì, $6 \times 4 = 24$. Quindi il minimo comune denominatore è 24. Allora $\frac{5}{6} = \frac{5 \times 4}{6 \times 4} = \frac{20}{24}$ e $\frac{3}{8} = \frac{3 \times 3}{8 \times 3} = \frac{9}{24}$. La somma è $\frac{29}{24}$, che è più di 1. Il prodotto dei denominatori è 48, quindi in quarantottesimi i numeri sarebbero il doppio.
:::

::: example ex:common-three-nine (Quando uno è multiplo dell'altro)
Calcola $\frac{2}{3} + \frac{2}{9}$. Il denominatore più grande 9 è un multiplo di 3. Quindi 9 è il minimo comune denominatore, come nella @sec:rename-one. $\frac{2}{3} = \frac{6}{9}$, e la somma è $\frac{8}{9}$.
:::

::: example ex:common-no-shared (Quando il prodotto è il minimo)
Calcola $\frac{1}{3} + \frac{1}{4}$. Multipli di 4: 4, 8, 12. Il primo che è un multiplo di 3 è 12, che è $3 \times 4$. Quindi qui il minimo comune denominatore è il prodotto. $\frac{1}{3} + \frac{1}{4} = \frac{4}{12} + \frac{3}{12} = \frac{7}{12}$.
:::

::: pitfall pit:common-any-common (Qualsiasi denominatore comune è giusto)
Alcuni pensano che il prodotto dei denominatori dia una risposta sbagliata. Non è così. Qualsiasi denominatore comune dà la quantità giusta. Con il più piccolo i numeri restano piccoli. Se usi uno più grande, puoi semplificare la risposta alla fine, come nel Capitolo 3.
:::

::: check chk:least-common-denominator
1. Elenca i primi cinque multipli di 6 e di 9. Qual è il minimo comune denominatore di $\frac{1}{6}$ e $\frac{1}{9}$?
2. Calcola $\frac{1}{6} + \frac{2}{9}$.
3. Calcola $\frac{3}{10} + \frac{1}{4}$ con il minimo comune denominatore.
:::
