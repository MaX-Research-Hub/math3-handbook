---
title: "Chicchi su una scacchiera"
source: content/S18-exponentials-and-logarithms/01-doubling/01-dbl-chessboard.md
source_hash: "a977b6fe"
translator: agent
reviewed_by: ""
---

Numera le caselle della scacchiera da 1 a 64. La casella 1 contiene 1 chicco, la casella 2 contiene 2 chicchi, e ogni casella contiene il doppio della casella precedente.

## I chicchi su una casella

Ogni passo da una casella alla successiva moltiplica la quantità per 2. Dalla casella 1 alla casella $n$ ci sono $n - 1$ passi, quindi la casella $n$ contiene
$$ 1 \cdot \underbrace{2 \cdot 2 \cdots 2}_{n - 1 \text{ fattori}} = 2^{n-1} \text{ chicchi}. $$
Anche la casella 1 rispetta la regola, poiché $2^0 = 1$ ([[zero-exponent|esponente zero]]). L'ultima casella contiene $2^{63}$ chicchi. Le potenze di 2 crescono rapidamente, e un fatto aiuta a stimarle: $2^{10} = 1024$, che è vicino a $10^3$.

::: example ex:dbl-last-square
Stima $2^{63}$ e la massa del riso sull'ultima casella. Un chicco di riso ha una massa di circa 25 mg.

Scriviamo $2^{63} = 2^3 \cdot \left(2^{10}\right)^6 \approx 8 \cdot \left(10^3\right)^6 = 8 \times 10^{18}$. Il valore esatto è $2^{63} = 9\,223\,372\,036\,854\,775\,808 \approx 9.2 \times 10^{18}$. La stima è un po' bassa, perché $1024$ è un po' più di $1000$.

La massa è circa $9.2 \times 10^{18} \cdot 25 \text{ mg} = 2.3 \times 10^{20} \text{ mg}$. Una tonnellata è $10^9$ mg, quindi la massa è di $2.3 \times 10^{11}$ tonnellate. Tutto il mondo produce meno di $10^9$ tonnellate di riso in un anno. L'ultima casella richiede più di 200 anni di raccolto.
:::

## I chicchi sull'intera scacchiera

Le prime caselle contengono $1, 2, 4, 8, 16$ chicchi. Sommaloli via via in una tabella:

| caselle | 1 | da 1 a 2 | da 1 a 3 | da 1 a 4 | da 1 a 5 |
|---|---|---|---|---|---|
| chicchi in totale | 1 | 3 | 7 | 15 | 31 |

Ogni totale è uno in meno di una potenza di 2: $3 = 4 - 1$, $7 = 8 - 1$, $15 = 16 - 1$. Il totale sulle prime $n$ caselle sembra essere uno in meno del numero di chicchi sulla casella $n + 1$. Ecco la dimostrazione.

::: proposition prop:dbl-sum (La somma dei raddoppi)
Per ogni numero intero $n \ge 1$,
$$ 1 + 2 + 4 + \dots + 2^{n-1} = 2^n - 1. $$
:::

::: proof
Chiamiamo $S$ la somma e moltiplichiamola per 2. Ogni termine si sposta di una posizione:
$$ 2S = 2 + 4 + 8 + \dots + 2^{n-1} + 2^n. $$
Le somme $2S$ e $S$ hanno in comune i termini $2, 4, \dots, 2^{n-1}$. Quando si sottrae $S$ da $2S$, questi termini si annullano. Restano solo $2^n$ da $2S$ e $1$ da $S$:
$$ S = 2S - S = 2^n - 1. $$
:::

La @fig:dbl-sum mostra lo stesso fatto con delle strisce. Dà anche un secondo modo di leggere il risultato: ogni casella contiene un chicco più di tutte le caselle precedenti messe insieme.

::: figure fig:dbl-sum {fig=s18-dbl-sum width=0.85}
La somma dei raddoppi con le strisce. Le strisce di lunghezza 1, 2, 4 e 8 riempiono una striscia di lunghezza 16, tranne un'unità. Allo stesso modo, $1 + 2 + \dots + 2^{n-1}$ è inferiore di 1 a $2^n$.
:::

Per la scacchiera, $n = 64$, e il totale è
$$ 2^{64} - 1 = 18\,446\,744\,073\,709\,551\,615 \approx 1.8 \times 10^{19} \text{ chicchi}. $$
Sono circa $4.6 \times 10^{11}$ tonnellate di riso, il raccolto di più di 500 anni. Il re non poteva pagare.

## Piegare un foglio di carta

Il raddoppio non è solo una storia. Piega a metà un foglio di carta, più e più volte. Ogni piega raddoppia il numero di strati, quindi dopo $n$ pieghe la pila ha $2^n$ strati (@fig:dbl-fold).

::: figure fig:dbl-fold {fig=s18-dbl-fold width=0.9}
Un foglio piegato a metà più volte, visto di lato. Dopo 0, 1, 2, 3 e 4 pieghe la pila ha 1, 2, 4, 8 e 16 strati. La larghezza si dimezza a ogni piega e lo spessore raddoppia.
:::

::: example ex:dbl-paper-moon
Un foglio di carta è spesso 0.1 mm. Quanto sarebbe spessa la pila dopo 42 pieghe, se si potesse piegarlo così tante volte?

La pila ha $2^{42}$ strati, e $2^{42} = 4\,398\,046\,511\,104 \approx 4.4 \times 10^{12}$. Il suo spessore è $4.4 \times 10^{12} \cdot 0.1 \text{ mm} = 4.4 \times 10^{11} \text{ mm}$. Un chilometro è $10^6$ mm, quindi la pila è spessa circa $440\,000$ km. La Luna dista circa $384\,000$ km dalla Terra. La pila arriverebbe oltre la Luna.
:::

In pratica, nessuno piega un foglio più di una dozzina di volte, perché la pila diventa troppo spessa e troppo corta. I numeri mostrano il perché: dopo 12 pieghe la pila ha 4096 strati.

::: check chk:dbl-chessboard
1. Quanti chicchi ci sono sulla casella 10 della scacchiera? Quanti ce ne sono sulle caselle da 1 a 10 messe insieme?
2. Usa la somma dei raddoppi per calcolare $1 + 2 + 4 + \dots + 1024$.
3. Stima $2^{30}$ con $2^{10} \approx 10^3$. Il valore esatto è maggiore o minore della stima?
4. Lan risparmia 1 moneta il giorno 1, 2 monete il giorno 2, 4 monete il giorno 3, e così via. In quale giorno il suo totale supera per la prima volta 1000 monete?
:::
