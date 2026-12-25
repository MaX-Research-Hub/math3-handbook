---
title: La forma ax = b
source: content/S11-expressions-and-equations/12-how-many-solutions/02-the-form-ax-equals-b.md
source_hash: "df01b818"
translator: agent
reviewed_by: ""
---

Ogni equazione di primo grado di questo capitolo si è ridotta a un'equazione breve con l'incognita da una parte e un numero dall'altra. Guarda tre di queste: $3x = 12$, $0x = 5$ e $0x = 0$. La @fig:how-axb le mostra come bilance. Nella prima, tre scatole bilanciano dodici unità. Nelle ultime due, sul piatto di sinistra non c'è nessuna scatola, perché $0x$ vale $0$ per ogni $x$.

::: figure fig:how-axb {fig=s11-how-axb width=0.9}
Tre equazioni della forma $ax = b$. (a) $3x = 12$ è in equilibrio quando ogni scatola pesa $4$. (b) $0x = 5$ ha un piatto di sinistra vuoto e $5$ unità a destra, quindi si inclina a destra per ogni $x$. (c) $0x = 0$ ha due piatti vuoti, quindi è in equilibrio per ogni $x$.
:::

Il numero $a$ davanti a $x$ decide in quale caso siamo. Se $a$ non è $0$, puoi dividere per esso. Se $a$ è $0$, il primo membro vale $0$ per ogni numero, e resta da guardare solo $b$.

## Il teorema

Nel teorema, $a$ e $b$ sono numeri fissi, e $x$ è l'incognita.

::: theorem thm:how-ax-b (I tre casi di ax = b)
Siano $a$ e $b$ numeri.

(a) Se $a \ne 0$, l'equazione $ax = b$ ha esattamente una soluzione, $x = \frac{b}{a}$.

(b) Se $a = 0$ e $b \ne 0$, l'equazione $ax = b$ non ha soluzioni.

(c) Se $a = 0$ e $b = 0$, ogni numero è una soluzione di $ax = b$.
:::

::: proof
(a) Sia $a \ne 0$. Dividiamo entrambi i membri di $ax = b$ per $a$. È una mossa del Capitolo 5 con un numero diverso da $0$, quindi non cambia l'insieme delle soluzioni. La nuova equazione è $x = \frac{b}{a}$, e la sua unica soluzione è $\frac{b}{a}$. Quindi $ax = b$ ha esattamente questa soluzione. Verifica: $a \cdot \frac{b}{a} = b$.

(b) Sia $a = 0$ e $b \ne 0$. Per ogni numero $x$, il primo membro vale $0 \cdot x = 0$. Il secondo membro è $b$, che non è $0$. Quindi i due membri sono diversi per ogni numero, e nessun numero è una soluzione.

(c) Sia $a = 0$ e $b = 0$. Per ogni numero $x$, il primo membro vale $0 \cdot x = 0$, e il secondo membro è $0$. Quindi l'enunciato è vero per ogni numero, e l'equazione è un'identità.
:::

::: lean thm:how-ax-b
:::

Le tre parti coprono tutte le coppie di numeri $a$ e $b$: o $a \ne 0$, oppure $a = 0$, e in questo caso o $b \ne 0$ oppure $b = 0$. La @fig:how-decide mette in ordine le due domande.

::: figure fig:how-decide {fig=s11-how-decide width=0.7}
Due domande decidono l'insieme delle soluzioni di $ax = b$. Prima chiedi se $a \ne 0$. Se non lo è, chiedi se $b = 0$.
:::

::: example ex:how-three-cases (Il teorema su tre equazioni)
Passo 1. $-4x = 10$. Qui $a = -4 \ne 0$, quindi l'unica soluzione è $x = \frac{10}{-4} = -\frac{5}{2}$.

Passo 2. $0x = -7$. Qui $a = 0$ e $b = -7 \ne 0$, quindi non ci sono soluzioni.

Passo 3. $0x = 0$. Qui $a = 0$ e $b = 0$, quindi ogni numero è una soluzione.
:::

::: pitfall pit:how-divide-by-a (Non dividere per a quando a = 0)
Da $0x = 5$, alcuni scrivono $x = \frac{5}{0}$. Ma $\frac{5}{0}$ non è un numero. Puoi dividere per $a$ solo nel caso (a). Quando $a = 0$, guarda $b$ e usa il caso (b) o il caso (c).
:::

## Ogni equazione di primo grado arriva a questa forma

Un'equazione di primo grado ha un'[[linear-expression|espressione di primo grado]] in ciascun membro. Con le mosse del Capitolo 5 puoi ridurla alla forma $ax = b$:

- sviluppa le parentesi e riduci i termini simili in ciascun membro;
- elimina il termine con $x$ di destra togliendolo da entrambi i membri;
- elimina il numero di sinistra togliendolo da entrambi i membri.

Ogni mossa non cambia l'insieme delle soluzioni. Quindi l'equazione finale $ax = b$ ha le stesse soluzioni dell'equazione iniziale, e il teorema ti dice quante sono.

::: example ex:how-reduce (Tre equazioni ridotte ad ax = b)
Risolvi $5x - 2(x - 4) = x + 2$.

$$
\begin{aligned} 5x - 2(x - 4) &= x + 2 && \text{l'equazione} \\ 3x + 8 &= x + 2 && \text{Passo 1: sviluppa e riduci} \\ 2x + 8 &= 2 && \text{Passo 2: togli } x \text{ da entrambi i membri} \\ 2x &= -6 && \text{Passo 3: togli } 8 \text{ da entrambi i membri} \end{aligned}
$$

Passo 4: usa il teorema. Qui $a = 2$ e $b = -6$, quindi l'unica soluzione è $x = -3$. Verifica: $5 \cdot (-3) - 2 \cdot (-7) = -1$ e $-3 + 2 = -1$.

Gli stessi passi riducono $3(x + 2) - x = 2x + 1$ a $0x = -5$, che non ha soluzioni. Riducono $4(x - 1) + 2 = 2(2x - 1)$ a $0x = 0$, che è un'identità. La @fig:how-reduce elenca i tre risultati.
:::

::: figure fig:how-reduce {fig=s11-how-reduce width=0.85}
Tre equazioni di primo grado e la forma $ax = b$ a cui portano le mosse. I numeri $a$ e $b$ decidono le soluzioni.
:::

::: example ex:how-not-linear (Un caso diverso: un'equazione che non arriva ad ax = b)
L'equazione $x^2 = 4$ non è di primo grado, perché contiene il quadrato di $x$. Nessuna mossa del Capitolo 5 la riduce alla forma $ax = b$, e il teorema non si applica. Ha due soluzioni, $-2$ e $2$, e un'equazione di primo grado non può mai avere esattamente due soluzioni.
:::

L'ultima frase segue dal teorema. Un'equazione di primo grado arriva alla forma $ax = b$, e $ax = b$ ha una soluzione, nessuna soluzione, oppure ogni numero. Quindi non può mai avere due o tre soluzioni.

::: pitfall pit:how-collect-first (Riduci prima di decidere)
In $3x + 2 = x + 2x + 2$ i due membri sembrano diversi. Ma riduci i termini simili a destra: $x + 2x = 3x$. Allora l'equazione è $3x + 2 = 3x + 2$, un'identità. Riduci l'equazione alla forma $ax = b$ prima di decidere quante soluzioni ha.
:::

::: check chk:how-form
1. Scrivi l'insieme delle soluzioni di $7x = 0$, di $0x = 7$ e di $0x = 0$.
2. Riduci $2(3x - 1) = 6x + 4$ alla forma $ax = b$ e scrivi il suo insieme delle soluzioni.
3. Riduci $4x - (x - 5) = 3x + 5$ alla forma $ax = b$ e scrivi il suo insieme delle soluzioni.
4. Un'equazione di primo grado può avere esattamente le due soluzioni $1$ e $2$? Spiega perché.
:::
