---
title: Raccogliere un fattore
source: content/S11-expressions-and-equations/03-like-terms/04-taking-out-a-factor.md
source_hash: "0a854275"
translator: agent
reviewed_by: ""
---

Un rettangolo ha area $4x + 12$ e un lato è $4$. Quanto è lungo l'altro lato? La @fig:lik-factor-area mostra il rettangolo in due parti, di aree $4x$ e $12$. La parte di area $4x$ ha altezza $4$, quindi la sua larghezza è $x$. La parte di area $12$ ha altezza $4$, quindi la sua larghezza è $3$. L'altro lato è $x + 3$, e $4x + 12 = 4(x + 3)$.

::: figure fig:lik-factor-area {fig=s11-lik-factor-area width=0.75}
Un modello dell'area letto al contrario. In (a) sono note l'altezza $4$ e le aree $4x$ e $12$. In (b) ogni larghezza è l'area divisa per $4$, quindi il rettangolo misura $4$ per $x + 3$.
:::

Questa è la proprietà distributiva letta da destra a sinistra: $ab + ac = a(b + c)$. Un fattore presente in ogni termine esce davanti a una parentesi.

::: definition def:lik-factorize (Raccogliere un fattore) {lean="none: the name of a step of work, not a statement"}
Un **fattore comune** dei termini di una somma è un numero o una lettera che è fattore di ogni termine. **Raccogliere un fattore** da una somma significa scriverla come prodotto. Qui raccogliamo un fattore comune: $ab + ac = a(b + c)$.
:::

::: example ex:lik-factor (Raccogliere un fattore comune)
Raccogli un fattore da $6a - 9$.

Passo 1. Trova un fattore comune dei termini: $6a = 3 \cdot 2a$ e $9 = 3 \cdot 3$, quindi $3$ è un fattore comune.

Passo 2. Scrivi ogni termine come $3$ per una parte: $6a - 9 = 3 \cdot 2a - 3 \cdot 3$.

Passo 3. Usa la proprietà distributiva da destra a sinistra: $3 \cdot 2a - 3 \cdot 3 = 3(2a - 3)$.

Passo 4. Controlla sviluppando: $3(2a - 3) = 6a - 9$.
:::

Gli stessi passi funzionano quando il fattore comune è una lettera:

$$
\begin{aligned} x^2 + 3x &= x \cdot x + x \cdot 3 && \text{ogni termine è } x \text{ per una parte} \\ &= x(x + 3) && \text{raccogli } x \end{aligned}
$$

## Il massimo fattore comune

I termini di $12x + 18$ hanno molti fattori comuni: $2$, $3$ e $6$. Ciascuno dà un prodotto:

$$
12x + 18 = 2(6x + 9) = 3(4x + 6) = 6(2x + 3)
$$

Tutte e tre sono giuste, ma in $2(6x + 9)$ la parentesi ha ancora il fattore comune $3$. Raccogli il massimo fattore comune, qui $6$: così non resta nessun fattore comune nella parentesi, a parte $1$ e $-1$.

Non tutte le somme hanno un fattore comune. I termini di $4x + 7$ hanno come unici fattori comuni $1$ e $-1$, perché $7$ non è multiplo di $2$ e $4x$ non ha il fattore $7$. Raccogliendo $1$ si ottiene $1 \cdot (4x + 7)$, che non cambia nulla. Quindi $4x + 7$ è una somma che lasciamo com'è.

::: pitfall pit:lik-lost-one (5x + 5 è 5(x + 1), non 5x)
Quando raccogli $5$ dal termine $5$, resta $1$, perché $5 = 5 \cdot 1$. Quindi $5x + 5 = 5(x + 1)$. Se scrivi $5x$ o $5(x)$, perdi il termine $5$: per $x = 2$, $5x + 5 = 15$, ma $5x = 10$. Sviluppa il risultato per controllarlo.
:::

Raccogliere un fattore aiuta anche con somme di numeri. In $37 \cdot 4 + 37 \cdot 6$ il fattore $37$ è comune, quindi la somma è $37(4 + 6) = 37 \cdot 10 = 370$.

::: check chk:lik-factor
1. Raccogli un fattore da $7x + 14$.
2. Raccogli il massimo fattore comune da $10a - 15$.
3. Raccogli un fattore da $y^2 - 4y$.
4. Calcola a mente $23 \cdot 8 + 23 \cdot 2$.
:::
