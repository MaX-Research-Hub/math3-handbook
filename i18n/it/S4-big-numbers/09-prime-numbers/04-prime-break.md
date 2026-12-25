---
title: Scomporre i numeri in fattori primi
source: content/S4-big-numbers/09-prime-numbers/04-prime-break.md
source_hash: "d71b9ce2"
translator: agent
reviewed_by: ""
---

Un numero composto si scompone nel prodotto di due numeri più piccoli. A volte questi numeri si scompongono di nuovo. Alla fine restano solo numeri primi. I numeri primi sono come i mattoni di un muro: con le moltiplicazioni costruiscono ogni numero naturale più grande di 1.

## Numeri piccoli

La @fig:prime-break-arrays mostra tre gruppi di tessere.

::: figure fig:prime-break-arrays {fig=s4-prime-break-arrays width=1}
Nove tessere formano 3 righe di 3, quindi $9 = 3 \times 3$. Ventuna tessere formano 3 righe di 7, quindi $21 = 3 \times 7$. Diciassette tessere formano una sola riga, quindi 17 è primo.
:::

Nove tessere formano un quadrato di 3 righe di 3. Quindi $9 = 3 \times 3$ e 3 è primo. Ventuna tessere formano 3 righe di 7. Quindi $21 = 3 \times 7$ e tutti e due, 3 e 7, sono primi. Ma 17 tessere formano solo una riga. Il numero 17 è primo, quindi non si scompone in fattori. È già un mattone.

## Passo dopo passo

Ora prendi un numero più grande, 60. Si scomponi in molti modi. Comincia con $60 = 6 \times 10$. Né 6 né 10 sono primi, quindi scomponi anche loro: $6 = 2 \times 3$ e $10 = 2 \times 5$. Ora tutti i numeri sono primi:

$$
60 = 6 \times 10 = 2 \times 3 \times 2 \times 5.
$$

La @fig:prime-break-60 mostra questi passaggi e un secondo modo di cominciare.

::: figure fig:prime-break-60 {fig=s4-prime-break-60 width=1}
Due modi per scomporre 60 in fattori primi. (a) $60 = 6 \times 10$, poi $6 = 2 \times 3$ e $10 = 2 \times 5$. (b) $60 = 4 \times 15$, poi $4 = 2 \times 2$ e $15 = 3 \times 5$. In tutti e due i casi si arriva a 2, 2, 3 e 5.
:::

Nel secondo modo, $60 = 4 \times 15$, poi $4 = 2 \times 2$ e $15 = 3 \times 5$. Di solito scriviamo i fattori primi dal più piccolo al più grande:

$$
60 = 2 \times 2 \times 3 \times 5.
$$

I due modi portano agli stessi fattori primi: due 2, un 3 e un 5. Prova un terzo modo, $60 = 2 \times 30$, e ritrovi gli stessi fattori primi. S10 spiega perché succede sempre così.

::: example ex:prime-break-36 (Scomporre 36)
Scomponi 36 in fattori primi.

*Risposta.* $36 = 6 \times 6$. Ogni 6 è $2 \times 3$. Quindi $36 = 2 \times 3 \times 2 \times 3$, oppure $2 \times 2 \times 3 \times 3$ con i fattori primi in ordine. Verifica: $2 \times 2 = 4$, $3 \times 3 = 9$, e $4 \times 9 = 36$.
:::

::: proposition prop:prime-break (Ogni numero si scompone in fattori primi)
Ogni numero naturale più grande di 1 è un numero primo, oppure un prodotto di numeri primi.
:::

::: proof (Perché funziona)
Prendi un numero naturale più grande di 1. Se è primo, abbiamo finito. Se è composto, si scompone in due numeri più piccoli, come $60 = 6 \times 10$ nella @fig:prime-break-60. Tutti e due sono più grandi di 1. Ora fai lo stesso con ogni numero più piccolo: tienilo se è primo, scomponilo se è composto. A ogni passaggio i numeri diventano più piccoli, e nessun numero può essere più piccolo di 2. Quindi la scomposizione deve fermarsi. Quando si ferma, nessun numero si può più scomporre, quindi ogni numero che resta è primo.
:::

::: example ex:prime-break-84 (Comincia da un numero primo piccolo)
Scomponi 84 in fattori primi.

*Risposta.* Dividi per il numero primo più piccolo che va bene. 84 è pari: $84 = 2 \times 42$. 42 è pari: $42 = 2 \times 21$. 21 è dispari, ma $21 = 3 \times 7$. Ora 7 è primo. Quindi $84 = 2 \times 2 \times 3 \times 7$. Verifica: $4 \times 3 = 12$ e $12 \times 7 = 84$.
:::

::: pitfall pit:prime-not-finished (Scomporre finché tutti i divisori sono primi)
Ben scrive $60 = 2 \times 30$ e si ferma. Ma 30 non è primo: $30 = 2 \times 15$, e $15 = 3 \times 5$. Ben deve continuare finché ogni numero non è primo. Inoltre, non scrivere 1 nel prodotto: 1 non è primo, e $\times 1$ non cambia nulla.
:::

::: check chk:prime-break
1. Scomponi 18 in fattori primi.
2. Scomponi 100 in fattori primi.
3. Lan scrive $48 = 6 \times 8$ e dice di aver finito. Ha finito? Completa il suo lavoro.
:::
