---
title: Equazioni a due passi
source: content/S11-expressions-and-equations/06-undo-it/02-two-step-equations.md
source_hash: "2661d5cf"
translator: agent
reviewed_by: ""
---

Nell'equazione $3x + 5 = 20$ su $x$ sono stati fatti due passi. Prima $x$ è stato moltiplicato per 3, poi si è aggiunto 5. Il risultato è 20. La @fig:und-machine mostra i due passi come macchine. La riga in alto funziona in avanti. La riga in basso funziona all'indietro, da 20 a $x$.

::: figure fig:und-machine {fig=s11-und-machine width=0.6}
(a) In avanti, $x$ entra in «per 3», poi in «più 5», ed esce 20. (b) All'indietro, 20 entra prima in «meno 5», poi in «diviso 3», ed esce 5. (c) Lo stesso lavoro su una sola riga.
:::

Per tornare indietro si annulla per primo l'ultimo passo. Pensa alle scarpe e ai calzini. La mattina metti prima i calzini, poi le scarpe. La sera togli prima le scarpe, poi i calzini. Un'equazione funziona nello stesso modo: il passo fatto per ultimo è quello che annulli per primo.

::: algorithm alg:und-two-step (Risolvi un'equazione a due passi)
1. Trova i passi fatti sull'incognita, in ordine. Usa l'ordine delle operazioni.
2. Annulla l'ultimo passo: applica l'operazione inversa a entrambi i membri.
3. Annulla il passo precedente nello stesso modo.
4. Controlla la risposta nell'equazione di partenza.
:::

Ogni passo dell'algoritmo aggiunge lo stesso numero a entrambi i membri o moltiplica entrambi i membri per lo stesso numero diverso da 0. Per il @thm:bal-moves, ogni passo conserva l'insieme delle soluzioni. Quindi l'ultima riga, $x = 5$, ha la stessa soluzione dell'equazione di partenza.

::: example ex:und-two-step (Risolvi 3x + 5 = 20)
I passi in avanti sono «per 3», poi «più 5». Annulla prima «più 5».

$$
\begin{aligned} 3x + 5 &= 20 && \text{l'equazione} \\ 3x &= 15 && \text{sottrai 5 da entrambi i membri} \\ x &= 5 && \text{dividi entrambi i membri per 3} \end{aligned}
$$

Verifica: $3 \cdot 5 + 5 = 15 + 5 = 20$.
:::

Uno schema a barre mostra gli stessi due passi. Nella @fig:und-bar-two, tre parti uguali e una parte di 5 formano 20. Togli il 5, e le tre parti formano 15. Dividi 15 in tre parti uguali, e ogni parte è 5.

::: figure fig:und-bar-two {fig=s11-und-bar-two width=0.55}
(a) Tre parti $x$ e una parte $5$ formano $20$. (b) Senza il $5$, le tre parti formano $15$. (c) Una delle tre parti uguali di $15$ è $5$.
:::

::: example ex:und-two-step-minus (Risolvi 2x - 7 = 15)
I passi in avanti sono «per 2», poi «meno 7». Annulla prima «meno 7».

$$
\begin{aligned} 2x - 7 &= 15 && \text{l'equazione} \\ 2x &= 22 && \text{aggiungi 7 a entrambi i membri} \\ x &= 11 && \text{dividi entrambi i membri per 2} \end{aligned}
$$

Verifica: $2 \cdot 11 - 7 = 22 - 7 = 15$.
:::

::: example ex:und-two-step-divide (Risolvi x/4 + 3 = 8)
I passi in avanti sono «diviso 4», poi «più 3». Annulla prima «più 3».

$$
\begin{aligned} \frac{x}{4} + 3 &= 8 && \text{l'equazione} \\ \frac{x}{4} &= 5 && \text{sottrai 3 da entrambi i membri} \\ x &= 20 && \text{moltiplica entrambi i membri per 4} \end{aligned}
$$

Verifica: $20 \div 4 + 3 = 5 + 3 = 8$.
:::

## Le parentesi cambiano l'ordine

Le parentesi ti dicono quale passo viene prima. In $\frac{x + 3}{2} = 9$, la linea di frazione funziona come una parentesi attorno a $x + 3$. Quindi i passi in avanti sono prima «più 3», poi «diviso 2». Ora la divisione è l'ultimo passo, e la annulli per prima.

::: example ex:und-brackets (Risolvi (x + 3)/2 = 9)
$$
\begin{aligned} \frac{x + 3}{2} &= 9 && \text{l'equazione} \\ x + 3 &= 18 && \text{moltiplica entrambi i membri per 2} \\ x &= 15 && \text{sottrai 3 da entrambi i membri} \end{aligned}
$$

Verifica: $(15 + 3) \div 2 = 18 \div 2 = 9$.
:::

::: example ex:und-not-two-step (Un caso diverso: x in entrambi i membri)
L'equazione $3x + 5 = x + 9$ ha l'incognita in entrambi i membri. Nessuna fila di macchine trasforma $x$ in un numero noto, quindi non puoi annullare i passi uno per uno partendo da un numero. Il Capitolo 7 mostra come risolverla.
:::

::: pitfall pit:und-order (Annullare nell'ordine sbagliato)
Per risolvere $3x + 5 = 20$, alcuni dividono prima per 3: $20 \div 3 = \frac{20}{3}$, poi $\frac{20}{3} - 5 = \frac{5}{3}$. Così annullano il primo passo prima dell'ultimo. La @fig:und-order confronta i due ordini. Solo l'ordine giusto supera la verifica.
:::

::: figure fig:und-order {fig=s11-und-order width=0.75}
(a) Prima sottrai 5, poi dividi per 3: nella verifica la risposta 5 dà 20. (b) Prima dividi per 3, poi sottrai 5: nella verifica la risposta $\frac{5}{3}$ dà 10, non 20.
:::

::: check chk:und-two-step
1. Risolvi $4x + 1 = 29$.
2. Risolvi $5x - 12 = 23$.
3. Risolvi $\frac{x}{3} - 2 = 4$.
4. Quale passo annulli per primo in $\frac{x - 6}{5} = 2$? Risolvila.
:::
