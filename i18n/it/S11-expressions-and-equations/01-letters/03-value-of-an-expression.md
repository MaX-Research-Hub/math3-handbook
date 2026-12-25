---
title: Il valore di un'espressione
source: content/S11-expressions-and-equations/01-letters/03-value-of-an-expression.md
source_hash: "f9503163"
translator: agent
reviewed_by: ""
---

L'espressione $3n + 2$ è come una macchina. Un numero entra, la macchina lo moltiplica per 3 e aggiunge 2, e un numero esce. La @fig:let-machine mette 5 nella macchina: $5 \cdot 3 = 15$, poi $15 + 2 = 17$.

::: figure fig:let-machine {fig=s11-let-machine width=0.6}
L'espressione $3n + 2$ come macchina con due passi. Quando entra $5$, esce $17$: $17$ è il valore di $3n + 2$ per $n = 5$.
:::

::: definition def:let-value (Sostituzione e valore) {lean="none: a word of school algebra; in Lean the value is a computation"}
**Sostituire** un numero a una lettera significa scrivere il numero in ogni posto in cui compare la lettera. Quando sostituisci un numero a ogni lettera di un'espressione e calcoli, il numero che ottieni è il **valore dell'espressione** per quei numeri.
:::

Quindi il valore di $3n + 2$ per $n = 5$ è $17$, e il suo valore per $n = 10$ è $32$. Un'espressione ha molti valori, uno per ogni numero che sostituisci. L'espressione $7$ ha lo stesso valore per ogni $n$.

## Sostituire con le parentesi

Quando sostituisci, scrivi il numero tra parentesi. Le parentesi tengono insieme il numero e sono importanti soprattutto per i numeri negativi e per le potenze. Poi calcola nell'ordine solito: parentesi, potenze, moltiplicazioni e divisioni, addizioni e sottrazioni.

::: example ex:let-value-steps (Un valore passo per passo)
Calcola il valore di $2a^2 - 3a + 1$ per $a = 4$ e per $a = -2$.

Per $a = 4$:

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (4)^2 - 3 \cdot (4) + 1 && \text{sostituisci con le parentesi} \\ &= 2 \cdot 16 - 3 \cdot 4 + 1 && \text{prima le potenze} \\ &= 32 - 12 + 1 && \text{poi i prodotti} \\ &= 21 && \text{poi le somme, da sinistra a destra} \end{aligned}
$$

Per $a = -2$:

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (-2)^2 - 3 \cdot (-2) + 1 && \text{sostituisci con le parentesi} \\ &= 2 \cdot 4 + 6 + 1 && \text{potenze e prodotti} \\ &= 15 && \text{poi le somme} \end{aligned}
$$

Copri la parte destra di ogni riga e rifai i passi su un foglio.
:::

Un'espressione può avere più di una lettera. Allora serve un numero per ogni lettera.

::: example ex:let-two-letters (Due lettere)
Il perimetro di un rettangolo con lati $a$ e $b$ è $2a + 2b$. Per $a = 7$ e $b = 4$ il valore è $2 \cdot 7 + 2 \cdot 4 = 14 + 8 = 22$. Per $a = 2.5$ e $b = 1.5$ è $5 + 3 = 8$.
:::

## Prima le potenze, poi i prodotti

In $2n^2$ l'esponente riguarda solo $n$, non $2n$. Quindi $2n^2$ significa $2 \cdot n \cdot n$. Per elevare al quadrato $2n$, scrivi le parentesi: $(2n)^2 = 2n \cdot 2n$. La @fig:let-powers mostra la differenza per $n = 3$.

::: figure fig:let-powers {fig=s11-let-powers width=0.6}
Per $n = 3$: $2n^2$ è due quadrati di $9$ quadratini ciascuno, $18$ in tutto. $(2n)^2$ è un quadrato di lato $6$, con $36$ quadratini.
:::

::: pitfall pit:let-digits (3n non è una fila di cifre)
Per $n = 5$ il valore di $3n$ è $3 \cdot 5 = 15$, non $35$. La forma breve $3n$ nasconde il segno di moltiplicazione. Quando sostituisci, rimetti il segno: $3n = 3 \cdot (5)$.
:::

::: pitfall pit:let-minus-square (Un numero negativo richiede le parentesi)
Per $x = -3$, il valore di $x^2$ è $(-3)^2 = 9$. Se scrivi $-3^2$ senza parentesi, l'ordine delle operazioni eleva prima al quadrato il 3 e dà $-9$. Sostituisci sempre con le parentesi.
:::

::: pitfall pit:let-equals-chain (Il segno «=» non significa «il risultato è»)
Per calcolare $3n + 2$ con $n = 5$, alcuni scrivono $3 \cdot 5 = 15 + 2 = 17$. Leggilo dall'inizio: dice che $3 \cdot 5$ è uguale a $17$, il che è falso. Il segno «$=$» dice che le espressioni nei suoi due membri hanno lo stesso valore. Non significa «e il risultato è». Scrivi ogni passo come una nuova espressione uguale alla precedente: $3 \cdot 5 + 2 = 15 + 2 = 17$. Qui ogni «$=$» è vero.
:::

::: check chk:let-value
1. Calcola il valore di $4x - 7$ per $x = 3$ e per $x = -1$.
2. Calcola il valore di $5n^2$ e di $(5n)^2$ per $n = 2$.
3. Calcola il valore di $ab - a$ per $a = 6$ e $b = 3$.
4. La riga $2 \cdot 4 = 8 + 1 = 9$ è vera? Scrivila correttamente.
:::
