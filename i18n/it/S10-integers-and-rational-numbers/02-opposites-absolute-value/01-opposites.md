---
title: Opposti
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/01-opposites.md
source_hash: "c516a119"
translator: agent
reviewed_by: ""
---

Un ascensore sale di 4 piani e poi scende di 4 piani. Un sub scende di 6 m e poi risale di 6 m. Su un conto bancario entrano 50 e poi ne escono 50. In ogni caso il secondo spostamento annulla il primo e si torna al punto di partenza. Spostamenti come questi sono coppie che stanno insieme. Sulla retta dei numeri, quale numero fa coppia con $4$ in questo senso?

## L'immagine simmetrica rispetto a 0

Nel Capitolo 1 abbiamo costruito la retta dei numeri completa come immagine simmetrica della semiretta rispetto a 0. L'immagine di 4 è $-4$. Si trova alla stessa distanza da 0, 4 unità, ma dall'altra parte. La @fig:opp-pairs mostra tre coppie così, ognuna unita da un arco tratteggiato sopra 0. Gli archi mostrano che i due numeri di una coppia stanno insieme.

::: figure fig:opp-pairs {fig=s10-opp-pairs width=1}
Tre coppie di opposti: $1.5$ e $-1.5$, $4$ e $-4$, $6$ e $-6$. Ogni arco ha il centro in 0, così i due numeri di una coppia sono alla stessa distanza da 0.
:::

::: definition def:opp-opposite (L'opposto di un numero) {lean="none: school language for negation as the mirror image in 0; Lean has Neg.neg"}
L'**opposto** di un numero è il numero alla stessa distanza da 0, ma dall'altra parte di 0. L'opposto di 0 è 0 stesso. Scriviamo l'opposto di un numero $a$ come $-a$ e lo leggiamo «l'opposto di $a$».
:::

Quindi l'opposto di $4$ è $-4$, e l'opposto di $-4$ è $4$. I due numeri sono opposti l'uno dell'altro. Diciamo anche che $4$ e $-4$ sono numeri opposti.

::: example ex:opp-opposites (Opposti)
1. L'opposto di $9$ è $-9$.
2. L'opposto di $-2.5$ è $2.5$.
3. L'opposto di $\tfrac{3}{4}$ è $-\tfrac{3}{4}$.
4. L'opposto di $0$ è $0$, perché 0 è alla distanza 0 da sé stesso e non ha un'altra parte.
:::

::: example ex:opp-not-opposite (Un controesempio)
Leo dice: «L'opposto di 4 è $\tfrac{1}{4}$, perché lo si capovolge». Ma $\tfrac{1}{4}$ sta dalla stessa parte di 4 rispetto a 0 e non è alla stessa distanza da 0. Quindi $\tfrac{1}{4}$ non è l'opposto di 4. È un altro compagno di 4, il suo reciproco, che hai incontrato con la divisione tra frazioni.
:::

## L'opposto dell'opposto

Prendi l'opposto di 3: è $-3$. Ora prendi l'opposto di $-3$. È il numero alla stessa distanza da 0 di $-3$, ma dall'altra parte, cioè di nuovo $3$. La @fig:opp-double mostra i due passi. In simboli, $-(-3) = 3$.

::: figure fig:opp-double {fig=s10-opp-double width=1}
L'opposto dell'opposto. Sopra la retta, 3 va alla sua immagine simmetrica $-3$. Sotto la retta, $-3$ torna alla sua immagine simmetrica $3$. Quindi $-(-3) = 3$.
:::

::: proposition prop:opp-twice (L'opposto dell'opposto)
Per ogni numero $a$, l'opposto dell'opposto di $a$ è $a$:
$$-(-a) = a.$$
:::

::: proof
L'opposto $-a$ è alla stessa distanza da 0 di $a$, ma dall'altra parte. L'opposto di $-a$ è di nuovo alla stessa distanza da 0, ma dalla parte opposta a $-a$, cioè dalla parte di $a$. Quindi è il punto che sta dalla parte di $a$, alla distanza di $a$ da 0, cioè $a$ stesso. Quando $a$ è 0, entrambi gli opposti sono 0.
:::

L'immagine simmetrica di un'immagine simmetrica dà di nuovo la figura di partenza. Allo stesso modo, il secondo passo annulla il primo, come con l'ascensore e il sub all'inizio di questa sezione.

## Le tre funzioni del trattino

In questo libro il trattino ha tre funzioni.

1. In $-4$ è il segno negativo. Ti dice che il numero si trova 4 unità a sinistra di 0.
2. In $-a$ e in $-(-3)$ significa «l'opposto di». Ti dice di prendere l'immagine simmetrica rispetto a 0.
3. In $7 - 4$ significa «sottrarre». Sta tra due numeri. Lo incontrerai con i numeri negativi nel Capitolo 4.

Le prime due funzioni sono in realtà una sola. Il numero $-4$ si trova 4 unità a sinistra di 0, e anche l'opposto di $4$ si trova 4 unità a sinistra di 0. Quindi «meno quattro» e «l'opposto di quattro» sono nomi dello stesso numero. Per questo possiamo leggere $-a$ come «l'opposto di $a$» per ogni $a$, anche quando $a$ è negativo. Molte calcolatrici hanno un tasto apposta per le prime due funzioni, spesso segnato $(-)$, e un tasto $-$ per la terza.

::: example ex:opp-chains (Catene di opposti)
Calcola $-(-(-7))$.

Passo 1. Parti dalla parentesi più interna. L'opposto di $-7$ è $7$, quindi $-(-7) = 7$.

Passo 2. Passa all'opposto successivo. L'opposto di $7$ è $-7$.

Passo 3. Scrivi la risposta. $-(-(-7)) = -7$.

Ogni opposto porta il numero dall'altra parte di 0. Un numero pari di trattini lo riporta dalla parte di partenza, e un numero dispari di trattini lo lascia dall'altra parte.
:::

::: pitfall pit:opp-negative (L'opposto di un numero non è per forza negativo)
Leo legge $-a$ come «un numero negativo». Questo è vero solo quando $a$ è positivo. Se $a = -4$, allora $-a = -(-4) = 4$, che è positivo. Il trattino in $-a$ significa «dall'altra parte di 0», non «a sinistra di 0». Quindi $-a$ è negativo quando $a$ è positivo, positivo quando $a$ è negativo, e 0 quando $a$ è 0.
:::

::: check chk:opp-opposites
1. Scrivi l'opposto di ogni numero: $12$, $-0.4$, $-\tfrac{2}{3}$, $0$.
2. Calcola $-(-15)$ e $-(-(-2.5))$.
3. Per quale numero $a$ è $-a$ uguale a $a$?
4. In $8 - (-3)$, di' quale funzione ha ogni trattino.
:::
