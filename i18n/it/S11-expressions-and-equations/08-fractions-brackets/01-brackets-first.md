---
title: Prima le parentesi
source: content/S11-expressions-and-equations/08-fractions-brackets/01-brackets-first.md
source_hash: "b17d10aa"
translator: agent
reviewed_by: ""
---

Pensa a un numero. Togli 2 e moltiplica per 3. Un amico pensa allo stesso numero, aggiunge 1 e moltiplica per 2. Entrambi ottenete lo stesso risultato. Con $x$ per il numero, l'equazione è

$$
3(x - 2) = 2(x + 1).
$$

La lettera è dentro le parentesi, quindi non puoi ancora spostare un termine né dividere. Prima [[expand|sviluppiamo]] le parentesi con la [[distributive-law|proprietà distributiva]]. La @fig:fra-expand-tiles mostra entrambi i membri con le [[algebra-tile|tessere algebriche]]: tre righe di $x - 2$ danno tre tessere lunghe e sei tessere unità negative, e due righe di $x + 1$ danno due tessere lunghe e due tessere unità.

::: figure fig:fra-expand-tiles {fig=s11-fra-expand-tiles width=0.75}
Ogni riga è una copia della parentesi. Tre copie di $x - 2$ danno $3x$ e sei tessere di $-1$, quindi $3(x - 2) = 3x - 6$. Due copie di $x + 1$ danno $2x$ e due tessere di $1$, quindi $2(x + 1) = 2x + 2$.
:::

Dopo lo sviluppo l'equazione non ha più parentesi, e la risolvi con le mosse del Capitolo 7.

::: example ex:fra-brackets (Sviluppa, poi risolvi)
Risolvi $3(x - 2) = 2(x + 1)$.

$$
\begin{aligned} 3(x - 2) &= 2(x + 1) && \text{l'equazione} \\ 3x - 6 &= 2x + 2 && \text{sviluppa entrambe le parentesi} \\ x - 6 &= 2 && \text{togli } 2x \text{ da entrambi i membri} \\ x &= 8 && \text{aggiungi } 6 \text{ a entrambi i membri} \end{aligned}
$$

Verifica nell'equazione iniziale: $3(8 - 2) = 3 \cdot 6 = 18$ e $2(8 + 1) = 2 \cdot 9 = 18$. Entrambi i membri valgono 18, quindi $x = 8$ è la [[solution|soluzione]]. Copri la parte destra di ogni riga e rifai i passi su un foglio.
:::

Ogni passo dà un'equazione con le stesse soluzioni di quella precedente. Sviluppare trasforma un'espressione in una equivalente, quindi non cambia le soluzioni. Una [[table-of-values|tabella dei valori]] mostra la stessa risposta in un altro modo. La @fig:fra-brackets-table elenca i valori dei due membri per alcuni numeri. Coincidono in un solo punto.

::: figure fig:fra-brackets-table {fig=s11-fra-brackets-table width=0.7}
I valori di $3(x - 2)$ e $2(x + 1)$ da $x = 5$ a $10$. La prima riga cresce di 3 e la seconda di 2, quindi la prima raggiunge la seconda. Sono uguali solo per $x = 8$.
:::

## Un meno davanti a una parentesi

Un segno meno davanti a una parentesi moltiplica ogni termine dentro la parentesi per $-1$. Quindi $-(x - 3) = -x + 3$, e $-2(x - 3) = -2x + 6$.

::: example ex:fra-minus-bracket (Un meno davanti alla parentesi)
Risolvi $5 - 2(x - 3) = x + 2$.

$$
\begin{aligned} 5 - 2(x - 3) &= x + 2 && \text{l'equazione} \\ 5 - 2x + 6 &= x + 2 && \text{sviluppa: } -2 \cdot (-3) = 6 \\ 11 - 2x &= x + 2 && \text{riduci i termini simili} \\ 9 &= 3x && \text{aggiungi } 2x \text{ e togli } 2 \\ x &= 3 && \text{dividi entrambi i membri per } 3 \end{aligned}
$$

Verifica: $5 - 2(3 - 3) = 5 - 0 = 5$ e $3 + 2 = 5$.
:::

::: pitfall pit:fra-minus-bracket (Il meno va su ogni termine)
In $5 - 2(x - 3)$, il fattore è $-2$, non $2$. Se scrivi $5 - 2x - 6$, ottieni l'equazione $-1 - 2x = x + 2$ e la risposta sbagliata $x = -1$. La verifica mostra l'errore: $5 - 2(-1 - 3) = 5 + 8 = 13$, ma $-1 + 2 = 1$. Moltiplica ogni termine nella parentesi per $-2$, segno compreso.
:::

## Quando non sviluppare

Non sempre il primo passo è sviluppare. Se un membro è un numero per una parentesi e l'altro membro è un numero, puoi prima dividere.

::: example ex:fra-divide-first (Dividi prima)
In $4(x + 1) = 20$ puoi sviluppare e ottenere $4x + 4 = 20$, poi $4x = 16$ e $x = 4$. Puoi anche dividere entrambi i membri per 4 subito: $x + 1 = 5$, quindi $x = 4$. I due modi danno la stessa risposta. Il secondo è più breve perché 20 è un multiplo di 4.
:::

Questo non vale per $3(x - 2) = 2(x + 1)$: nessuna divisione elimina tutte e due le parentesi in un colpo solo. Lì prima sviluppi.

::: check chk:fra-brackets
1. Risolvi $4(x - 3) = 2(x + 1)$ e verifica la risposta.
2. Risolvi $7 - (x - 2) = 3$.
3. Risolvi $6(x + 2) = 30$ in due modi: prima sviluppando, poi dividendo subito.
:::
