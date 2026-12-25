---
title: Semplificare
source: content/S11-expressions-and-equations/03-like-terms/05-simplifying.md
source_hash: "b5afb82c"
translator: agent
reviewed_by: ""
---

Ana e Ben scrivono $3(x + 2) - 2(x - 1)$ in una forma più breve. Ana ottiene $x + 8$. Ben ottiene $x + 4$. Chi ha ragione? Costruiscono le tabelle dei valori nella @fig:lik-check-table. I valori dell'espressione di Ana coincidono con quelli dell'espressione di partenza per ogni numero della tabella. Quelli dell'espressione di Ben sono sempre diversi, quindi Ben ha commesso un errore.

::: figure fig:lik-check-table {fig=s11-lik-check-table width=0.6}
Due verifiche con una tabella dei valori. In (a) i valori di $3(x + 2) - 2(x - 1)$ e di $x + 8$ coincidono in ogni colonna. In (b) i valori di $3(x + 2) - 2(x - 1)$ e di $x + 4$ differiscono in ogni colonna.
:::

Ben ha sviluppato $-2(x - 1)$ ottenendo $-2x - 2$. Il fattore $-2$ per il termine $-1$ dà $+2$, quindi il risultato giusto è $-2x + 2$. Allora $3x + 6 - 2x + 2 = x + 8$, come ha trovato Ana.

## Espressioni di primo grado

$x + 8$ e $x + 4$ hanno la stessa forma: un numero per $x$, più un numero.

::: definition def:lik-linear-expression (Espressione di primo grado)
Un'**espressione di primo grado** in $x$ è un'espressione che si può scrivere come $ax + b$, dove $a$ e $b$ sono numeri.
:::

::: lean def:lik-linear-expression
:::

Per esempio, $3x - 5$, $7 - x$, $\frac{x}{2}$ e $4$ sono espressioni di primo grado: $7 - x = (-1)x + 7$, $\frac{x}{2} = \frac{1}{2}x + 0$ e $4 = 0x + 4$. L'espressione $3(x + 2) - 2(x - 1)$ è anch'essa di primo grado, perché è uguale a $x + 8$.

L'espressione $x^2 + 1$ non è di primo grado. Nella sua tabella dei valori per $x = 0, 1, 2, 3$ i valori sono $1, 2, 5, 10$, e gli incrementi $1, 3, 5$ non sono costanti. La tabella di $ax + b$ ha incremento costante $a$. Anche l'espressione $\frac{1}{x}$ non è di primo grado: non ha valore per $x = 0$, mentre $ax + b$ ha un valore per ogni numero.

::: definition def:lik-simplify (Semplificare) {lean="none: the name of a step of work, not a statement"}
**Semplificare** un'espressione di primo grado significa scriverla come $ax + b$, con il termine in $x$ per primo e il termine noto per ultimo. Chiamiamo $ax + b$ la sua **forma più semplice**. Un termine con coefficiente $0$ si omette.
:::

## Come semplificare

Per semplificare un'espressione di primo grado, segui questi passi:

1. Sviluppa ogni parentesi. Attenzione al segno meno davanti a una parentesi.
2. Riduci i termini simili: i termini in $x$ e i termini noti.
3. Scrivi il termine in $x$ per primo e il termine noto per ultimo.
4. Verifica con un numero: sostituisci lo stesso numero nell'espressione di partenza e nel risultato.

::: example ex:lik-simplify (Semplificare)
Semplifica $5(2x - 1) - (3x - 4)$.

$$
\begin{aligned} 5(2x - 1) - (3x - 4) &= 10x - 5 - 3x + 4 && \text{sviluppa ogni parentesi} \\ &= (10x - 3x) + (-5 + 4) && \text{riduci i termini simili} \\ &= 7x - 1 && \text{riduci} \end{aligned}
$$

Verifica con $x = 1$: l'espressione di partenza dà $5 \cdot 1 - (-1) = 6$, e il risultato dà $7 - 1 = 6$.
:::

Usa un numero come $1$, $2$ o $3$ per la verifica. Il numero $0$ nasconde gli errori nei termini in $x$, perché ciascuno di essi vale $0$ per $x = 0$.

## Che cosa può mostrare una verifica

Una verifica con i numeri può trovare un errore. Se i valori differiscono per un numero, le due espressioni sono diverse, come nel caso di Ben. Se i valori coincidono per alcuni numeri, il risultato è probabilmente giusto, ma la tabella non lo dimostra: il numero dopo potrebbe dare valori diversi. Lo dimostrano i passi del calcolo, perché ogni passo usa una proprietà vera per tutti i numeri. Nel Capitolo 4 impari che per le espressioni di primo grado bastano due numeri.

::: pitfall pit:lik-check-zero (Una verifica con 0 può nascondere un errore)
Lina semplifica $4(x + 1) - x$ ottenendo $5x + 4$. Per $x = 0$ le due espressioni danno $4$, quindi la verifica non rivela nessun errore. Per $x = 1$ l'espressione di partenza dà $8 - 1 = 7$, ma $5x + 4 = 9$. Il risultato giusto è $3x + 4$.
:::

::: check chk:lik-simplify
1. Semplifica $2(3x + 4) + 5x - 1$.
2. Semplifica $6 - 2(x - 3)$.
3. $\frac{x + 6}{2}$ è un'espressione di primo grado? Se sì, scrivila come $ax + b$.
4. Tom semplifica $3(x - 2) - (x + 1)$ ottenendo $2x - 5$. Verifica il suo risultato con $x = 1$. Ha ragione?
:::
