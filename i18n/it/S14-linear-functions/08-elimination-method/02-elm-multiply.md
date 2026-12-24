---
title: Moltiplicare prima
source: content/S14-linear-functions/08-elimination-method/02-elm-multiply.md
source_hash: "0ab11347"
translator: agent
reviewed_by: ""
---

Considera il sistema $x + 2y = 7$, $3x - y = 7$. Sommando si ottiene $4x + y = 14$, sottraendo si ottiene $-2x + 3y = 0$. Nessuna delle due operazioni elimina un'incognita. Però i coefficienti di $y$ sono 2 e $-1$. Se moltiplichiamo la seconda equazione per 2, diventano 2 e $-2$, che sono opposti. In questa sezione prima moltiplichiamo, poi sommiamo o sottraiamo.

## Perché moltiplicare è lecito

::: proposition prop:elm-multiply (Moltiplicare, poi sommare)
Siano $a$, $b$, $c$, $d$, $e$, $f$, $h$ e $k$ numeri con $h \neq 0$. Il sistema $ax + by = c$, $dx + ey = f$ ha le stesse soluzioni del sistema
$$ax + by = c, \qquad (hd + ka)x + (he + kb)y = hf + kc.$$
:::

::: proof
Poiché $h \neq 0$, moltiplicare la seconda equazione per $h$ non cambia le soluzioni, come nel Capitolo 6. Quindi il sistema ha le stesse soluzioni di $ax + by = c$, $hdx + hey = hf$. Per il @thm:elm-add, nemmeno aggiungere $k$ volte la prima equazione alla seconda le cambia. Questo dà il secondo sistema della proposizione.
:::

La condizione $h \neq 0$ è importante. Se moltiplichiamo un'equazione per 0, otteniamo $0 = 0$, e l'informazione contenuta in quell'equazione va perduta.

## Esempi

La @fig:elm-multiply mostra il sistema iniziale e la retta che si ottiene con la riduzione.

::: figure fig:elm-multiply {fig=s14-elm-multiply width=0.55}
Le rette $x + 2y = 7$ e $3x - y = 7$ si incontrano in $(3, 2)$. Il doppio della seconda equazione, sommato alla prima, dà $7x = 21$. La sua retta $x = 3$ passa per lo stesso punto.
:::

::: example ex:elm-roadmap (Moltiplicare un'equazione)
Risolvi il sistema $x + 2y = 7$, $3x - y = 7$.

Passo 1. Moltiplica la seconda equazione per 2: $6x - 2y = 14$. Ora i coefficienti di $y$ sono 2 e $-2$.

Passo 2. Sommala alla prima equazione: $7x = 21$.

Passo 3. Quindi $x = 3$.

Passo 4. Sostituisci $x = 3$ nella prima equazione: $3 + 2y = 7$, quindi $y = 2$.

Verifica: $3 + 4 = 7$ e $9 - 2 = 7$. La soluzione è $(3, 2)$.
:::

::: example ex:elm-both (Moltiplicare entrambe le equazioni)
Risolvi il sistema $2x + 3y = 12$, $5x - 4y = 7$.

Passo 1. Per eliminare $y$, rendi i suoi coefficienti 12 e $-12$. Moltiplica la prima equazione per 4 e la seconda per 3: $8x + 12y = 48$ e $15x - 12y = 21$.

Passo 2. Somma: $23x = 69$.

Passo 3. Quindi $x = 3$.

Passo 4. Sostituisci $x = 3$ nella prima equazione: $6 + 3y = 12$, quindi $y = 2$.

Verifica: $6 + 6 = 12$ e $15 - 8 = 7$. La soluzione è $(3, 2)$.
:::

Nel Capitolo 7 abbiamo risolto lo stesso sistema con il metodo di sostituzione, con una frazione al Passo 1. Qui non compare nessuna frazione. Per eliminare invece $x$, moltiplica per 5 e per 2, così i coefficienti sono 10 e 10, e poi sottrai.

::: example ex:elm-zero-times (Un controesempio: moltiplicare per 0)
Tuan vuole eliminare $x$ dal sistema $x + 2y = 7$, $3x - y = 7$. Moltiplica la seconda equazione per 0 e ottiene $0 = 0$. Questo è vero, ma il sistema $x + 2y = 7$, $0 = 0$ ha infinite soluzioni, come $(7, 0)$ e $(1, 3)$. Tuan ha perso la seconda equazione. La @prop:elm-multiply richiede $h \neq 0$. Per eliminare $x$, moltiplica la prima equazione per 3 e sottraila dalla seconda: $-7y = -14$, quindi $y = 2$.
:::

::: pitfall pit:elm-both-sides (Moltiplica entrambi i membri)
Lan moltiplica $3x - y = 7$ per 2 e scrive $6x - 2y = 7$. Ha moltiplicato il membro di sinistra ma non quello di destra. La nuova equazione deve essere $6x - 2y = 14$. Moltiplica ogni termine dell'equazione, su entrambi i membri.
:::

::: check chk:elm-multiply
1. Risolvi il sistema $x + 3y = 10$, $2x - y = 6$.
2. Risolvi il sistema $3x + 2y = 12$, $2x + 3y = 13$.
3. Risolvi il sistema $4x - 3y = 1$, $3x + 2y = 22$.
4. Mai moltiplica $2x + y = 5$ per 3 e scrive $6x + 3y = 5$. Qual è il suo errore?
:::
