---
title: Diverse disequazioni insieme
source: content/S14-linear-functions/11-half-planes/03-hpl-systems.md
source_hash: "ee9999cd"
translator: agent
reviewed_by: ""
---

Quali punti soddisfano contemporaneamente $y \geq 1$, $y \leq x + 1$ e $x + y \leq 7$? Ciascuna disequazione determina un semipiano chiuso. Un punto soddisfa tutte e tre le disequazioni quando appartiene a tutti e tre i semipiani. Le soluzioni sono quindi la parte comune dei semipiani, una regione del piano.

## La regione e i suoi vertici

Più disequazioni che devono valere insieme formano un sistema di disequazioni, come le equazioni nel Capitolo 6. La parte comune dei loro semipiani è la regione del sistema. Dove due rette di confine si incontrano, la regione può avere un vertice. Un vertice appartiene a due rette di confine, quindi è la soluzione di un [[system-of-equations|sistema]] di due equazioni, e lo troviamo con i metodi dei Capitoli da 6 a 8.

::: example ex:hpl-triangle (Un triangolo)
Trova la regione di $y \geq 1$, $y \leq x + 1$ e $x + y \leq 7$, e i suoi vertici.

Passo 1. Disegna le tre rette di confine, continue, perché tutte e tre le disequazioni hanno $\leq$ oppure $\geq$. La regione è sopra $y = 1$, sotto $y = x + 1$ e sotto $x + y = 7$.

Passo 2. Trova i vertici. Le rette $y = 1$ e $y = x + 1$ si incontrano dove $1 = x + 1$, cioè in $(0, 1)$. Le rette $y = 1$ e $x + y = 7$ si incontrano in $(6, 1)$. Per $y = x + 1$ e $x + y = 7$, il metodo di sostituzione dà $x + (x + 1) = 7$, quindi $x = 3$ e il vertice è $(3, 4)$.

Passo 3. Verifica ogni vertice con la disequazione che resta. $(0, 1)$: $0 + 1 \leq 7$. $(6, 1)$: $1 \leq 6 + 1$. $(3, 4)$: $4 \geq 1$. Sono tutte vere, quindi tutti e tre i punti sono vertici della regione.

Passo 4. Controlla un punto interno, come $(3, 2)$: $2 \geq 1$, $2 \leq 4$ e $5 \leq 7$. La regione è il triangolo con vertici $(0, 1)$, $(6, 1)$ e $(3, 4)$.
:::

La @fig:hpl-triangle mostra i tre semipiani e la loro parte comune.

::: figure fig:hpl-triangle {fig=s14-hpl-triangle width=0.6}
La regione di $y \geq 1$, $y \leq x + 1$ e $x + y \leq 7$: il triangolo ombreggiato con vertici $(0, 1)$, $(6, 1)$ e $(3, 4)$. Ciascun lato del triangolo appartiene a una retta di confine.
:::

## Nessuna rientranza

Il triangolo non ha rientranze: presi due suoi punti qualsiasi, contiene il punto a metà strada tra loro. Questo vale per ogni semipiano e quindi per ogni regione di un sistema di disequazioni lineari.

::: proposition prop:hpl-midpoint (Il punto medio resta nella regione)
Se i punti $(x_1, y_1)$ e $(x_2, y_2)$ sono soluzioni di $px + qy \leq r$, allora lo è anche il loro punto medio $\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$. Lo stesso vale per $<$, $\geq$ e $>$. Quindi se due punti appartengono alla regione di un sistema di disequazioni lineari, anche il loro punto medio vi appartiene.
:::

::: proof
Nel punto medio, il membro di sinistra è
$$p \times \frac{x_1 + x_2}{2} + q \times \frac{y_1 + y_2}{2} = \frac{(px_1 + qy_1) + (px_2 + qy_2)}{2}.$$
Sia $px_1 + qy_1$ sia $px_2 + qy_2$ sono al più $r$, quindi la loro somma è al più $2r$ e la sua metà è al più $r$. Le dimostrazioni per $<$, $\geq$ e $>$ sono analoghe. Se i due punti soddisfano ogni disequazione di un sistema, allora con questo ragionamento anche il punto medio soddisfa ogni disequazione.
:::

I due quadranti del controesempio nella @sec:hpl-above contengono $(1, 1)$ e $(-1, -1)$, ma non il loro punto medio. Quindi, per la @prop:hpl-midpoint, non sono la regione di alcun sistema di disequazioni lineari.

::: example ex:hpl-empty (Un controesempio: nessuna regione)
Il sistema $y > x + 2$ e $y < x - 1$ non ha soluzioni. Le rette di confine sono parallele. Il primo semipiano è sopra la retta più alta e il secondo è sotto la retta più bassa. Una soluzione dovrebbe soddisfare $x + 2 < y < x - 1$, quindi $x + 2 < x - 1$, cioè $2 < -1$, il che è falso. Un sistema di disequazioni, come un sistema di equazioni, può non avere soluzioni.
:::

::: pitfall pit:hpl-corner (Un vertice su una retta tratteggiata)
Per il sistema $x \geq 0$, $y \geq 0$ e $x + y < 4$, il vertice $(4, 0)$ secondo Mai è una soluzione. Ma $4 + 0 < 4$ è falso. Il vertice appartiene alla retta tratteggiata $x + y = 4$, quindi non fa parte della regione. Un vertice è soluzione solo se appartiene a rette continue.
:::

::: check chk:hpl-systems
1. $(2, 2)$ è soluzione del sistema $y \geq 1$, $y \leq x + 1$, $x + y \leq 7$? E $(5, 3)$?
2. Trova i vertici della regione di $x \geq 0$, $y \geq 0$ e $x + 2y \leq 8$.
3. Il sistema $y \geq 2x + 1$, $y \leq 2x - 3$ ha soluzioni? Spiega.
4. I punti $(1, 4)$ e $(5, 0)$ sono soluzioni di $x + y \leq 5$. Senza fare calcoli, il loro punto medio è una soluzione? Poi verifica.
:::
