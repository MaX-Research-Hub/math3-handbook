---
title: Nessuna soluzione o infinite soluzioni
source: content/S14-linear-functions/07-substitution-method/03-sub-special.md
source_hash: "4885f4f5"
translator: agent
reviewed_by: ""
---

Bao risolve il sistema $y = 2x + 3$, $4x - 2y = 1$ per sostituzione. Ottiene $4x - 2(2x + 3) = 1$, poi $4x - 4x - 6 = 1$, cioè $-6 = 1$. La $x$ è sparita e l'equazione è falsa. Bao ha sbagliato? No. Nel Capitolo 6 abbiamo visto che alcuni sistemi non hanno soluzioni, mentre altri ne hanno infinite. In questa sezione vediamo come la sostituzione mette in evidenza questi casi.

## L'equazione dopo la sostituzione

La sostituzione porta sempre a un'equazione della stessa forma. Nel sistema $y = mx + b$, $px + qy = r$, il Passo 2 dà $px + q(mx + b) = r$. Sviluppa e raccogli i termini in $x$:
$$(p + qm)x = r - qb.$$
Questa è un'equazione $ax = b$ come in S11, Capitolo 12, con $a = p + qm$. Lì, un'equazione di questo tipo ha esattamente una soluzione quando $a \neq 0$. Quando $a = 0$, non ha soluzioni se il membro di destra non è 0, e ogni numero è soluzione se il membro di destra è 0. Allora l'equazione $0 = 0$ è un'[[identity|identità]].

::: theorem thm:sub-cases (Che cosa mostra la sostituzione)
Considera il sistema $y = mx + b$, $px + qy = r$.

1. Se $p + qm \neq 0$, il sistema ha esattamente una soluzione. La sua prima coordinata è $x = \frac{r - qb}{p + qm}$.
2. Se $p + qm = 0$ e $r - qb \neq 0$, il sistema non ha soluzioni.
3. Se $p + qm = 0$ e $r - qb = 0$, le coppie $(x, mx + b)$ per ogni numero $x$ sono soluzioni, quindi il sistema ha infinite soluzioni.
:::

::: proof
Per il @thm:sub-works, le soluzioni del sistema sono le coppie $(x, mx + b)$ per cui $x$ risolve $px + q(mx + b) = r$. Questa equazione è equivalente a $(p + qm)x = r - qb$.

Caso 1. Se $p + qm \neq 0$, dividi per $p + qm$. Esiste esattamente un $x$ che funziona, $x = \frac{r - qb}{p + qm}$, e dà esattamente una coppia.

Caso 2. Se $p + qm = 0$, il membro di sinistra è $0 \times x = 0$ per ogni $x$. Se inoltre $r - qb \neq 0$, l'equazione diventa $0 = r - qb$, che è falsa. Nessun $x$ funziona, quindi non c'è soluzione.

Caso 3. Se $p + qm = 0$ e $r - qb = 0$, l'equazione diventa $0 = 0$, che è vera per ogni $x$. Quindi ogni coppia $(x, mx + b)$ è una soluzione, e sono infinite.
:::

I tre casi corrispondono ai tre casi del Capitolo 6. Se $q \neq 0$, la seconda retta ha pendenza $-\frac{p}{q}$, e $p + qm = 0$ dice che questa pendenza è uguale a $m$. Quindi le rette sono parallele nel Caso 2 e coincidono nel Caso 3.

## Due esempi

La @fig:sub-cases mostra i due sistemi degli esempi seguenti. Ognuno ha come prima equazione $y = 2x + 3$.

::: figure fig:sub-cases {fig=s14-sub-cases width=0.85}
A sinistra: $y = 2x + 3$ e $4x - 2y = 1$ danno rette parallele, e la sostituzione porta all'equazione falsa $-6 = 1$. A destra: $y = 2x + 3$ e $4x - 2y = -6$ danno la stessa retta, e la sostituzione porta all'equazione vera $-6 = -6$.
:::

::: example ex:sub-none (Nessuna soluzione)
Risolvi il sistema $y = 2x + 3$, $4x - 2y = 1$.

Passo 1. La prima equazione dà $y = 2x + 3$.

Passo 2. Sostituisci: $4x - 2(2x + 3) = 1$.

Passo 3. Sviluppa: $4x - 4x - 6 = 1$, quindi $-6 = 1$. Questa è falsa per ogni $x$.

Quindi il sistema non ha soluzioni. Qui $p + qm = 4 + (-2) \times 2 = 0$ e $r - qb = 1 - (-2) \times 3 = 7$: è il Caso 2. La seconda equazione dà $y = 2x - \frac{1}{2}$, una retta parallela alla prima.
:::

::: example ex:sub-many (Infinite soluzioni)
Risolvi il sistema $y = 2x + 3$, $4x - 2y = -6$.

Passo 2. Sostituisci: $4x - 2(2x + 3) = -6$.

Passo 3. Sviluppa: $4x - 4x - 6 = -6$, quindi $-6 = -6$. Questa è vera per ogni $x$.

Quindi ogni coppia $(x, 2x + 3)$ è una soluzione: per esempio $(0, 3)$, $(1, 5)$ e $(-2, -1)$. Verifica $(1, 5)$: $4 - 10 = -6$. La seconda equazione è la prima moltiplicata per $-2$ e riordinata, quindi le due equazioni danno la stessa retta.
:::

Per scrivere la risposta nel Caso 3, indica le coppie con una lettera: «tutte le coppie $(x, 2x + 3)$». La parola «infinite» non dice quali siano le coppie.

::: example ex:sub-zero-answer (Un controesempio: x = 0)
Risolvi il sistema $y = x + 2$, $3x + y = 2$. La sostituzione dà $3x + (x + 2) = 2$, quindi $4x = 0$ e $x = 0$. Allora $y = 2$. Questo sistema ha una soluzione, $(0, 2)$. L'equazione $4x = 0$ non è un caso particolare: il coefficiente di $x$ è 4, non 0. Il numero 0 è una soluzione qui, come qualsiasi altro numero.
:::

::: pitfall pit:sub-zero (Leggere 0 = 0 come x = 0)
Mai risolve $y = x - 1$, $2x - 2y = 2$. Ottiene $2x - 2x + 2 = 2$, cioè $2 = 2$, poi $0 = 0$. Scrive «$x = 0$, quindi la soluzione è $(0, -1)$». Ma l'equazione $0 = 0$ non dice che $x$ è 0. Dice che ogni $x$ funziona. Il sistema ha infinite soluzioni, tutte le coppie $(x, x - 1)$, e $(0, -1)$ è solo una di queste. Confronta $4x = 0$, che dice $x = 0$, con $0 \times x = 0$, che non dice nulla su $x$.
:::

::: check chk:sub-special
1. Risolvi il sistema $y = 3x - 1$, $6x - 2y = 2$.
2. Risolvi il sistema $y = -x + 4$, $2x + 2y = 5$.
3. Risolvi il sistema $y = 5x$, $2x + y = 0$.
4. Per quale valore di $r$ il sistema $y = x + 3$, $x - y = r$ ha infinite soluzioni? Che cosa succede per gli altri valori di $r$?
:::
