---
title: Scegliere quale incognita isolare
source: content/S14-linear-functions/07-substitution-method/02-sub-choosing.md
source_hash: "a4de21bc"
translator: agent
reviewed_by: ""
---

Spesso nessuna delle due equazioni è già nella forma $y = \dots$ o $x = \dots$. Prendiamo il sistema $3x + y = 5$, $2x - 3y = 7$. Il Passo 1 del metodo di sostituzione ci chiede di risolvere un'equazione rispetto a un'incognita. Le scelte possibili sono quattro: $x$ oppure $y$, dalla prima o dalla seconda equazione. Alcune scelte danno numeri interi, altre danno frazioni. In questa sezione dimostriamo che il Passo 1 è sempre possibile e impariamo a scegliere bene.

## Risolvere un'equazione rispetto a un'incognita

::: proposition prop:sub-solve-for (Risolvere rispetto a y)
Siano $p$, $q$ e $r$ numeri con $q \neq 0$. L'equazione $px + qy = r$ ha le stesse soluzioni dell'equazione
$$y = \frac{r - px}{q}.$$
Allo stesso modo, se $p \neq 0$, ha le stesse soluzioni di $x = \frac{r - qy}{p}$.
:::

::: proof
Sottrai $px$ da entrambi i membri di $px + qy = r$. Si ottiene l'[[equivalent-equations|equazione equivalente]] $qy = r - px$. Poiché $q \neq 0$, possiamo dividere entrambi i membri per $q$ e si ottiene l'equazione equivalente $y = \frac{r - px}{q}$. Ogni passaggio è invertibile: moltiplica per $q$, poi aggiungi $px$. Quindi le due equazioni hanno le stesse soluzioni. La dimostrazione per $x$ è identica, con $x$ e $y$ scambiati.
:::

La proposizione richiede $q \neq 0$. L'equazione $2x + 0 \times y = 6$ non si può risolvere rispetto a $y$: non dice nulla su $y$. Dà invece $x = 3$.

Quindi il Passo 1 è sempre possibile quando l'equazione contiene l'incognita. Grazie al @thm:sub-works, il metodo funziona per ogni sistema di due equazioni lineari in cui un'equazione contiene $y$ oppure $x$. La scelta dell'equazione e dell'incognita cambia il lavoro, ma non la risposta.

## Una buona scelta

Cerca un'incognita con coefficiente 1 oppure $-1$. Quindi il Passo 1 non produce frazioni. La @fig:sub-choose mostra i quattro passi per il sistema visto sopra.

::: figure fig:sub-choose {fig=s14-sub-choose width=0.9}
Risolvere il sistema $3x + y = 5$, $2x - 3y = 7$. Nella prima equazione $y$ ha coefficiente 1, quindi risolviamo rispetto a $y$. L'espressione $5 - 3x$ va, tra parentesi, nella seconda equazione. Le frecce sono numerate secondo i passi del metodo.
:::

::: example ex:sub-choose (Un coefficiente uguale a 1)
Risolvi il sistema $3x + y = 5$, $2x - 3y = 7$.

Passo 1. In $3x + y = 5$ l'incognita $y$ ha coefficiente 1. Sottrai $3x$: $y = 5 - 3x$.

Passo 2. Sostituisci nella seconda equazione, tra parentesi: $2x - 3(5 - 3x) = 7$.

Passo 3. [[expand|Sviluppa]]: $2x - 15 + 9x = 7$, quindi $11x - 15 = 7$, $11x = 22$ e $x = 2$.

Passo 4. Allora $y = 5 - 3 \times 2 = -1$.

Verifica: $3 \times 2 + (-1) = 5$ e $2 \times 2 - 3 \times (-1) = 4 + 3 = 7$. La soluzione è $(2, -1)$.
:::

::: pitfall pit:sub-brackets (Parentesi dimenticate)
Nell'@ex:sub-choose, Lan scrive $2x - 3 \times 5 - 3x = 7$, senza parentesi. Ottiene $-x - 15 = 7$ e $x = -22$. Ma l'espressione intera $5 - 3x$ prende il posto di $y$, quindi $-3$ moltiplica entrambi i suoi termini: $-3(5 - 3x) = -15 + 9x$. Scrivi sempre l'espressione sostituita tra parentesi, poi svolgi il prodotto. Una verifica in entrambe le equazioni rivela l'errore: con $x = -22$ e $y = 5 - 3 \times (-22) = 71$ si ottiene $2 \times (-22) - 3 \times 71 = -257$, non 7.
:::

## Quando nessun coefficiente è 1

Se nessun coefficiente è 1 o $-1$, il Passo 1 produce una frazione. Il metodo funziona comunque. Per eliminare la frazione, moltiplica entrambi i membri della nuova equazione per il denominatore. La @fig:sub-fractions mostra il sistema dell'esempio successivo.

::: figure fig:sub-fractions {fig=s14-sub-fractions width=0.55}
Le rette $2x + 3y = 12$ e $5x - 4y = 7$ si incontrano in $(3, 2)$. Nessun coefficiente è 1, ma la sostituzione dà comunque il punto esatto.
:::

::: example ex:sub-fractions (Frazioni nel Passo 1)
Risolvi il sistema $2x + 3y = 12$, $5x - 4y = 7$.

Passo 1. Risolvi la prima equazione rispetto a $x$, come nella @prop:sub-solve-for: $x = \frac{12 - 3y}{2}$.

Passo 2. Sostituisci: $5 \times \frac{12 - 3y}{2} - 4y = 7$.

Passo 3. Moltiplica entrambi i membri per 2: $5(12 - 3y) - 8y = 14$. Svolgi il prodotto: $60 - 15y - 8y = 14$, quindi $-23y = -46$ e $y = 2$.

Passo 4. Allora $x = \frac{12 - 3 \times 2}{2} = \frac{6}{2} = 3$.

Verifica: $6 + 6 = 12$ e $15 - 8 = 7$. La soluzione è $(3, 2)$.
:::

::: example ex:sub-bad-choice (Un controesempio: una scelta difficile)
Nell'@ex:sub-choose, Tuan risolve la seconda equazione $2x - 3y = 7$ rispetto a $x$: $x = \frac{7 + 3y}{2}$. È corretto, ma introduce una frazione. Ottiene $3 \times \frac{7 + 3y}{2} + y = 5$, poi $21 + 9y + 2y = 10$, $11y = -11$ e $y = -1$. La risposta è la stessa, $(2, -1)$, ma il lavoro è più lungo. Una scelta non è sbagliata, è solo più facile o più difficile di un'altra.
:::

::: check chk:sub-choosing
1. Risolvi il sistema $x - 4y = 2$, $3x + 2y = 20$. Rispetto a quale incognita risolvi per prima?
2. Risolvi il sistema $2x + y = 1$, $3x - 2y = 12$.
3. Tuan risolve $x + y = 5$, $3x - 2y = 5$. Scrive $y = 5 - x$, poi $3x - 2 \times 5 - x = 5$. Trova il suo errore e risolvi il sistema.
4. Risolvi il sistema $2x + 3y = 7$, $3x + 2y = 8$.
:::
