---
title: Risolvere le disequazioni
source: content/S11-expressions-and-equations/10-inequalities/03-solving-inequalities.md
source_hash: "d8728a48"
translator: agent
reviewed_by: ""
---

Pensa a un numero. Moltiplicalo per $3$ e sottrai $4$. Il risultato è minore di $11$. A quali numeri puoi aver pensato? In simboli la domanda è $3x - 4 < 11$. Il numero $2$ funziona, perché $3 \cdot 2 - 4 = 2 < 11$. Il numero $6$ non funziona, perché $3 \cdot 6 - 4 = 14$. Per trovare tutti i numeri, usiamo le mosse della @sec:moves-that-keep-the-order.

::: definition def:ine-linear (Disequazione di primo grado)
Una **disequazione di primo grado** in $x$ è una disequazione i cui due membri sono [[linear-expression|espressioni di primo grado]] in $x$. Risolvere una disequazione di primo grado significa trovare il suo [[solution-set|insieme delle soluzioni]].
:::

::: lean def:ine-linear
:::

Quindi $3x - 4 < 11$, $-2x + 1 \ge 7$ e $5 - x \ge 2x + 8$ sono disequazioni di primo grado. Le risolviamo come risolviamo le equazioni di primo grado, con una regola in più: una moltiplicazione o divisione per un numero negativo inverte il verso.

::: example ex:ine-solve-1 (Risolvi $3x - 4 < 11$)
Passo 1. Aggiungi $4$ a entrambi i membri: $3x < 15$.

Passo 2. Dividi entrambi i membri per $3$. Il numero $3$ è positivo, quindi il verso resta: $x < 5$.

Passo 3. Disegna l'insieme delle soluzioni. È la semiretta a sinistra di $5$, con un punto vuoto in $5$, perché $5 < 5$ è falso.

Passo 4. Prova un numero dentro e un numero fuori. Per $x = 2$: $3 \cdot 2 - 4 = 2$ e $2 < 11$ è vero. Per $x = 6$: $3 \cdot 6 - 4 = 14$ e $14 < 11$ è falso.
:::

La @fig:ine-solve-1 mostra il risultato. Un triangolo pieno indica un numero di prova che dà una frase vera. Un triangolo bianco indica uno che dà una frase falsa.

::: figure fig:ine-solve-1 {fig=s11-ine-solve-1 width=0.75}
L'insieme delle soluzioni di $3x - 4 < 11$ è la semiretta $x < 5$. Il numero di prova $2$ è dentro e rende la frase vera. Il numero di prova $6$ è fuori e la rende falsa.
:::

::: example ex:ine-solve-2 (Risolvi $-2x + 1 \ge 7$)
Passo 1. Sottrai $1$ da entrambi i membri: $-2x \ge 6$.

Passo 2. Dividi entrambi i membri per $-2$. Il numero $-2$ è negativo, quindi inverti il verso: $x \le -3$.

Passo 3. Disegna la semiretta a sinistra di $-3$, con un punto pieno in $-3$, come nella @fig:ine-solve-2.

Passo 4. Verifica. Per $x = -5$: $-2 \cdot (-5) + 1 = 11$ e $11 \ge 7$ è vero. Per $x = 0$: $-2 \cdot 0 + 1 = 1$ e $1 \ge 7$ è falso. Per l'estremo $x = -3$: $-2 \cdot (-3) + 1 = 7$ e $7 \ge 7$ è vero, quindi il punto è pieno.
:::

::: figure fig:ine-solve-2 {fig=s11-ine-solve-2 width=0.75}
L'insieme delle soluzioni di $-2x + 1 \ge 7$ è la semiretta $x \le -3$. Il numero di prova $-5$ è dentro, e il numero di prova $0$ è fuori.
:::

Quando $x$ compare in entrambi i membri, prima porta i termini in $x$ in un solo membro. Scegli il membro in cui il coefficiente di $x$ resta positivo: così non devi dividere per un numero negativo.

::: example ex:ine-solve-3 (Risolvi $5 - x \ge 2x + 8$)
Passo 1. Aggiungi $x$ a entrambi i membri: $5 \ge 3x + 8$.

Passo 2. Sottrai $8$ da entrambi i membri: $-3 \ge 3x$.

Passo 3. Dividi entrambi i membri per $3$: $-1 \ge x$. Rileggi partendo dalla lettera: $x \le -1$.

Passo 4. Verifica. Per $x = -2$: il primo membro è $7$, il secondo membro è $4$, e $7 \ge 4$ è vero. Per $x = 0$: il primo membro è $5$, il secondo membro è $8$, e $5 \ge 8$ è falso.
:::

L'insieme delle soluzioni di una disequazione di primo grado di solito è una semiretta. La disequazione $x^2 < 4$ non è di primo grado, perché $x^2$ non è un'espressione di primo grado. Le sue soluzioni sono i numeri tra $-2$ e $2$, come $-1.5$, $0$ e $1.9$. I numeri $-3$ e $3$ non sono soluzioni, perché $9 < 4$ è falso. Quindi il suo insieme delle soluzioni non è una semiretta, e le mosse di questa sezione non lo trovano.

::: pitfall pit:ine-boundary-only (Controllare solo l'estremo)
Per $3x - 4 < 11$ l'estremo è $5$. Provando $5$ si ottiene $11 < 11$, che è falso. Questo ti dice che il punto è vuoto, ma non ti dice da che parte va la semiretta. Le risposte $x < 5$ e $x > 5$ hanno entrambe un punto vuoto in $5$. Per sapere da che parte va, prova un numero dentro la semiretta e uno fuori.
:::

::: check chk:ine-solve
1. Risolvi $4x + 3 \le 19$ e disegna l'insieme delle soluzioni.
2. Risolvi $7 - 3x > 1$.
3. Risolvi $2x - 5 \ge 4x + 1$.
4. $4.9$ è una soluzione di $3x - 4 < 11$?
:::
