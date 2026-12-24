---
title: Un punto e la pendenza
source: content/S14-linear-functions/04-two-points/01-tpt-point-slope.md
source_hash: "457a70df"
translator: agent
reviewed_by: ""
---

Una rampa per le sedie a rotelle parte dallo scalino di una porta. Su un piano con l'unità di 1 m, la cima della rampa si trova nel punto $(2, 1)$, e la rampa scende con pendenza $-\tfrac{1}{12}$ verso la strada. Un costruttore vuole l'equazione della retta della rampa, così può calcolare la sua altezza in ogni punto. Conosce un punto della retta e la sua pendenza, ma non sa dove la retta interseca l'asse verticale. In questa sezione scriviamo l'equazione di una retta a partire da un punto e dalla pendenza.

## L'equazione dal criterio del Capitolo 2

Prendi la retta $L$ per il punto $(2, 1)$ con pendenza $\tfrac{3}{2}$. La @fig:tpt-point-slope la mostra. Quali punti $(x, y)$ stanno su $L$?

::: figure fig:tpt-point-slope {fig=s14-tpt-point-slope width=0.6}
La retta per $(2, 1)$ con pendenza $\tfrac{3}{2}$. Da $(2, 1)$ a un punto $(x, y)$ della retta, la variazione orizzontale è $x - 2$ e la variazione verticale è $y - 1$. Il loro rapporto è sempre $\tfrac{3}{2}$.
:::

Il Capitolo 2 ci ha dato un criterio. Un punto $(x, y)$ con $x \neq 2$ sta su $L$ esattamente quando la pendenza da $(2, 1)$ a $(x, y)$ è $\tfrac{3}{2}$:
$$\frac{y - 1}{x - 2} = \frac{3}{2}.$$
Moltiplichiamo entrambi i membri per $x - 2$, che non è 0, e otteniamo
$$y - 1 = \tfrac{3}{2}(x - 2).$$
Anche il punto $(2, 1)$ stesso soddisfa questa equazione, perché $1 - 1 = 0$ e $\tfrac{3}{2} \times (2 - 2) = 0$. Quindi questa unica equazione descrive tutta la retta. I numeri che vi compaiono sono la pendenza $\tfrac{3}{2}$ e le due coordinate del punto $(2, 1)$. Arriviamo così alla forma della definizione che segue.

::: definition def:tpt-point-slope (Forma punto-pendenza) {lean="none: the school name for the equation y minus y1 equals m times x minus x1 of the line through one point with the slope m"}
Siano $m$, $x_1$ e $y_1$ dei numeri. Un'equazione
$$y - y_1 = m(x - x_1)$$
è in **forma punto-pendenza**. Riguarda il punto $(x_1, y_1)$ e la pendenza $m$.
:::

I piccoli 1 sotto $x$ e $y$ fanno parte dei nomi. Le lettere $x_1$ e $y_1$ sono due numeri fissi, le coordinate di un punto noto. Le lettere $x$ e $y$ senza indici rappresentano le coordinate di un punto qualsiasi. Alcuni esempi della forma:

1. $y - 5 = 2(x - 3)$ riguarda il punto $(3, 5)$ e la pendenza 2.
2. $y - 1 = -4(x - 6)$ riguarda il punto $(6, 1)$ e la pendenza $-4$.
3. $y + 2 = \tfrac{1}{3}(x - 9)$ riguarda il punto $(9, -2)$ e la pendenza $\tfrac{1}{3}$, perché $y + 2 = y - (-2)$.
4. $y - 7 = 5(x + 1)$ riguarda il punto $(-1, 7)$ e la pendenza 5, perché $x + 1 = x - (-1)$.

## Il teorema

Ora dimostriamo che la forma punto-pendenza dà sempre la retta, per qualsiasi punto e qualsiasi pendenza.

::: theorem thm:tpt-point-slope (La retta per un punto con una data pendenza)
Sia $L$ la retta per il punto $P = (x_1, y_1)$ con pendenza $m$. Allora $L$ è il grafico dell'equazione
$$y - y_1 = m(x - x_1).$$
In forma esplicita, questa è la retta $y = mx + (y_1 - m x_1)$. Quindi l'intercetta di $L$ è $y_1 - m x_1$.
:::

::: proof
Mostriamo che un punto $C = (x, y)$ sta su $L$ esattamente quando le sue coordinate soddisfano l'equazione. Ci sono due casi.

Caso 1: $x \neq x_1$. Per il criterio del Capitolo 2, $C$ sta su $L$ esattamente quando la pendenza da $P$ a $C$ è $m$, cioè quando
$$\frac{y - y_1}{x - x_1} = m.$$
Il numero $x - x_1$ non è 0. Quindi possiamo moltiplicare entrambi i membri per questo numero, e poi tornare indietro dividendo. Questa condizione equivale a $y - y_1 = m(x - x_1)$.

Caso 2: $x = x_1$. Allora il membro di destra dell'equazione è $m \times 0 = 0$, quindi l'equazione dice $y = y_1$, cioè $C = P$. E $P$ è l'unico punto di $L$ con prima coordinata $x_1$. Infatti, se un secondo punto di $L$ avesse questa prima coordinata, allora $L$ passerebbe per due punti uno sopra l'altro, e $L$ sarebbe verticale. Ma $L$ ha una pendenza, quindi non è verticale. Quindi anche in questo caso $C$ sta su $L$ esattamente quando $C$ soddisfa l'equazione.

Infine, sviluppiamo l'equazione: $y - y_1 = mx - m x_1$, quindi $y = mx + (y_1 - m x_1)$. Questa è la forma esplicita, e la sua intercetta è $y_1 - m x_1$.
:::

L'ultima riga dà un secondo modo per trovare $b$. Sostituisci il punto noto in $y = mx + b$ e risolvi rispetto a $b$: $y_1 = m x_1 + b$, quindi $b = y_1 - m x_1$. Entrambi i modi danno lo stesso numero, perché entrambi derivano dalla stessa equazione.

## Usare la forma punto-pendenza

::: example ex:tpt-use (Da un punto e una pendenza a un'equazione)
Scrivi l'equazione della retta per $(-3, 4)$ con pendenza $-2$, in forma punto-pendenza e in forma esplicita.

Passo 1. Leggi i numeri: $x_1 = -3$, $y_1 = 4$ e $m = -2$.

Passo 2. Sostituiscili nella forma: $y - 4 = (-2)(x - (-3))$, cioè $y - 4 = -2(x + 3)$.

Passo 3. Sviluppa la parentesi: $y - 4 = -2x - 6$.

Passo 4. Aggiungi 4 a entrambi i membri: $y = -2x - 2$.

Passo 5. Verifica con il punto: $(-2) \times (-3) - 2 = 6 - 2 = 4$. Il punto $(-3, 4)$ sta sulla retta.
:::

::: example ex:tpt-ramp (La rampa)
La rampa dell'ingresso passa per $(2, 1)$ con pendenza $-\tfrac{1}{12}$. La sua equazione è $y - 1 = -\tfrac{1}{12}(x - 2)$. Per $x = 8$, cioè 6 m dallo scalino della porta, l'altezza è
$$y = 1 - \tfrac{1}{12} \times 6 = 1 - \tfrac{1}{2} = \tfrac{1}{2}.$$
Quindi la rampa lì è alta $\tfrac{1}{2}$ m. Raggiunge la strada, all'altezza 0, quando $-\tfrac{1}{12}(x - 2) = -1$, cioè $x - 2 = 12$ e $x = 14$. La rampa è lunga 12 m sul piano.
:::

## Una retta, molte equazioni

La retta della @fig:tpt-point-slope passa per $(2, 1)$ e anche per $(6, 7)$. Perciò ammette due equazioni in forma punto-pendenza:
$$y - 1 = \tfrac{3}{2}(x - 2) \quad \text{e} \quad y - 7 = \tfrac{3}{2}(x - 6).$$
Sembrano diverse. Ma sviluppa entrambe. La prima dà $y = \tfrac{3}{2}x - 3 + 1 = \tfrac{3}{2}x - 2$. La seconda dà $y = \tfrac{3}{2}x - 9 + 7 = \tfrac{3}{2}x - 2$. Sono la stessa equazione in forma esplicita, e quindi rappresentano la stessa retta. Questo accade sempre. Per il teorema del Capitolo 3, una retta non verticale ha una sola equazione in forma esplicita. Perciò tutte le equazioni punto-pendenza di una retta, una per ciascuno dei suoi punti, diventano la stessa equazione $y = mx + b$ quando le sviluppiamo.

Quindi una retta ha molte equazioni in forma punto-pendenza, ma una sola in forma esplicita. La forma punto-pendenza è rapida da scrivere. La forma esplicita è quella per confrontare rette e per dare una risposta.

::: example ex:tpt-not-form (Un controesempio)
L'equazione $2(y - 1) = x - 4$ non è in forma punto-pendenza, perché $y - 1$ ha il fattore 2 davanti. Descrive comunque una retta. Dividi entrambi i membri per 2: $y - 1 = \tfrac{1}{2}(x - 4)$. Ora è in forma punto-pendenza, con il punto $(4, 1)$ e la pendenza $\tfrac{1}{2}$.

Nemmeno l'equazione $y - 3 = 2(x^{2} - 1)$ è in forma punto-pendenza, e non si può mettere in questa forma. La parentesi contiene $x^{2}$, non $x$. Il suo grafico non è una retta: la pendenza da $(0, 1)$ a $(1, 3)$ è 2, e la pendenza da $(1, 3)$ a $(2, 9)$ è 6.
:::

## Rette verticali

La forma punto-pendenza richiede una pendenza. Una retta verticale non ha pendenza, quindi non ha equazione in forma punto-pendenza. La sua equazione è $x = x_1$, dove $x_1$ è la prima coordinata di uno qualsiasi dei suoi punti, come nel Capitolo 3. Per esempio, la retta verticale per $(5, -2)$ è $x = 5$.

::: pitfall pit:tpt-sign (Il segno del punto)
Minh legge il punto di $y - 4 = 2(x + 3)$ come $(3, 4)$. Ma la forma ha segni meno: $y - y_1$ e $x - x_1$. Poiché $x + 3 = x - (-3)$, il punto è $(-3, 4)$. Verifica: per $x = -3$ il membro di destra è $2 \times 0 = 0$, quindi $y = 4$. Per $x = 3$ il membro di destra è 12, e $y = 16$, non 4. Un rapido controllo con il punto fa scoprire questo errore.
:::

::: check chk:tpt-point-slope
1. Indica il punto e la pendenza di $y - 6 = 3(x - 2)$, $y + 1 = -\tfrac{1}{2}(x - 4)$ e $y = 5(x + 2)$.
2. Scrivi l'equazione della retta per $(1, -5)$ con pendenza 4, in forma punto-pendenza e in forma esplicita.
3. Dimostra che $y - 2 = -3(x - 1)$ e $y + 4 = -3(x - 3)$ descrivono la stessa retta.
4. Sai scrivere in forma punto-pendenza la retta per $(-2, 7)$ e $(-2, 1)$? Scrivi la sua equazione.
:::
