---
title: Due valori per le espressioni di primo grado
source: content/S11-expressions-and-equations/04-same-expressions/03-two-values-for-linear.md
source_hash: "716008fa"
translator: agent
reviewed_by: ""
---

Una tabella non può dimostrare che due espressioni sono equivalenti. Per un certo tipo di espressione, invece, una tabella breve basta. Ricorda che una [[linear-expression|espressione di primo grado]] è un'espressione che si può scrivere nella forma $ax + b$, con numeri $a$ e $b$. Un solo valore non basta, nemmeno per le espressioni di primo grado. La @fig:sam-lines-meet mostra $2x + 3$ e $x + 5$. Coincidono per $x = 2$, dove valgono tutte e due $7$, e per nessun altro numero.

::: figure fig:sam-lines-meet {fig=s11-sam-lines-meet width=0.6}
I punti di $2x + 3$ e di $x + 5$ stanno su due rette. Le rette si incontrano in un solo punto, $(2, 7)$. Lontano da $x = 2$ i valori sono diversi.
:::

Due valori bastano. Ecco il motivo.

::: proposition prop:sam-two-values (Due valori decidono per le espressioni di primo grado)
Siano $a$, $b$, $c$ e $d$ dei numeri. Supponiamo che $ax + b$ e $cx + d$ abbiano lo stesso valore per $x = 0$ e lo stesso valore per $x = 1$. Allora $a = c$ e $b = d$, quindi le due espressioni sono equivalenti.
:::

::: proof
Per $x = 0$ la prima espressione vale $a \cdot 0 + b = b$ e la seconda vale $d$. I valori coincidono, quindi $b = d$. Per $x = 1$ i valori sono $a + b$ e $c + d$. Anche questi coincidono, quindi $a + b = c + d$. Poiché $b = d$, togliamo lo stesso numero da entrambi i membri e otteniamo $a = c$. Le due espressioni hanno lo stesso coefficiente e lo stesso termine noto, quindi sono la stessa espressione e hanno lo stesso valore per ogni $x$.
:::

::: lean prop:sam-two-values
:::

La @fig:sam-curve dà un'immagine della proposizione. Per due punti passa una sola retta. L'immagine non è una dimostrazione, ma fa capire perché due punti fissano una retta.

::: figure fig:sam-curve {fig=s11-sam-curve width=0.5}
La retta $3x + 2$ e la curva $x^2 + 2x + 2$ passano entrambe per $(0, 2)$ e $(1, 5)$. Dopo $x = 1$ la curva si allontana dalla retta.
:::

::: example ex:sam-two-values (Il criterio dei due valori)
Le espressioni $5(x - 1) + 2(3 - x)$ e $3x + 1$ sono equivalenti?

Passo 1. Controlla che entrambe siano di primo grado. Sviluppa la prima: $5x - 5 + 6 - 2x$. Ha solo termini in $x$ e termini noti, quindi è di primo grado.

Passo 2. Prendi $x = 0$. La prima vale $5 \cdot (-1) + 2 \cdot 3 = 1$. La seconda vale $1$.

Passo 3. Prendi $x = 1$. La prima vale $5 \cdot 0 + 2 \cdot 2 = 4$. La seconda vale $3 + 1 = 4$.

Passo 4. I valori coincidono, quindi per la @prop:sam-two-values le espressioni sono equivalenti. Se [[simplify|semplifichi]] la prima, ottieni proprio $3x + 1$.
:::

Il criterio richiede il Passo 1. Se un'espressione non è di primo grado, due valori non decidono nulla.

::: example ex:sam-not-linear (Il criterio non funziona con un quadrato)
La @fig:sam-curve-table confronta $3x + 2$ con $x^2 + 2x + 2$. Per $x = 0$ entrambe valgono $2$. Per $x = 1$ entrambe valgono $5$. Per $x = 2$ la prima vale $8$ e la seconda vale $10$. La seconda espressione ha un termine $x^2$, quindi non è di primo grado e la proposizione non si applica.
:::

::: figure fig:sam-curve-table {fig=s11-sam-curve-table width=0.65}
$3x + 2$ e $x^2 + 2x + 2$ coincidono nelle colonne incorniciate, per $x = 0$ e $x = 1$. Le altre colonne mostrano che non sono equivalenti.
:::

::: pitfall pit:sam-not-linear (Controlla che le espressioni siano di primo grado)
Prima di usare due valori, assicurati che entrambe le espressioni siano di primo grado. Togli le parentesi e cerca $x^2$, $x \cdot x$ oppure un $x$ a denominatore. Se ne trovi uno, il criterio dei due valori non dimostra nulla. Usa una dimostrazione con le lettere oppure cerca un controesempio.
:::

::: remark rem:sam-any-two (Altre coppie di valori)
I valori $0$ e $1$ rendono i conti facili, ma vanno bene due numeri diversi qualsiasi. Nell'@exr:sam-any-two-values lo dimostri con $x = 2$ e $x = 5$.
:::

::: check chk:sam-linear
1. Usa il criterio dei due valori su $4(x + 2) - x$ e $3x + 8$.
2. Le espressioni $2x + 1$ e $x + 3$ coincidono per $x = 2$. Sono equivalenti?
3. Perché non si può usare il criterio dei due valori su $x^2$ e su $x$?
:::
