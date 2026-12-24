---
title: Qualsiasi disequazione di primo grado e il punto di prova
source: content/S14-linear-functions/11-half-planes/02-hpl-test.md
source_hash: "2ca23830"
translator: agent
reviewed_by: ""
---

Il club dell'inizio del capitolo deve rispettare $2x + 5y \leq 20$. Questa disequazione non è nella forma $y \leq mx + b$, ma possiamo portarla in quella forma, come abbiamo fatto per le disequazioni di primo grado in S11. Togli $2x$ da entrambi i membri: $5y \leq 20 - 2x$. Dividi entrambi i membri per il numero positivo 5: $y \leq -\frac{2}{5}x + 4$. Quindi, per il @thm:hpl-above, le soluzioni sono i punti sulla retta $y = -\frac{2}{5}x + 4$, cioè la retta $2x + 5y = 20$, o sotto la retta.

## Ogni disequazione di primo grado determina un semipiano

Gli stessi passaggi valgono per ogni [[linear-inequality|disequazione di primo grado]] in due incognite. Bisogna solo fare attenzione al segno del coefficiente di $y$.

::: proposition prop:hpl-general (Le soluzioni di px + qy < r)
Siano $p$, $q$ e $r$ numeri, con $p$ e $q$ non entrambi nulli.

1. Se $q > 0$, le soluzioni di $px + qy < r$ sono i punti sotto la retta $px + qy = r$.
2. Se $q < 0$, sono i punti sopra questa retta.
3. Se $q = 0$, la retta è la retta verticale $x = \frac{r}{p}$. Le soluzioni sono i punti alla sua sinistra quando $p > 0$ e alla sua destra quando $p < 0$.

Quindi le soluzioni formano sempre un semipiano aperto con la retta di confine $px + qy = r$. Con $\leq$ il semipiano è chiuso, e con $>$ e $\geq$ è l'altro semipiano.
:::

::: proof
Togli $px$ da entrambi i membri: $qy < r - px$. Se $q > 0$, dividi per $q$ e mantieni il verso della disequazione: $y < -\frac{p}{q}x + \frac{r}{q}$. Per il @thm:hpl-above, le soluzioni sono sotto la retta $y = -\frac{p}{q}x + \frac{r}{q}$, che è la retta $px + qy = r$. Se $q < 0$, dividendo per $q$ la disequazione si inverte, come in S11: $y > -\frac{p}{q}x + \frac{r}{q}$. Quindi le soluzioni sono sopra la retta. Se $q = 0$, allora $p \neq 0$ e la disequazione è $px < r$. Con $p > 0$ diventa $x < \frac{r}{p}$, i punti a sinistra della retta verticale. Con $p < 0$ diventa $x > \frac{r}{p}$, i punti a destra. Con $\leq$ si aggiungono i punti della retta, e con $>$ e $\geq$ si prende l'altro lato.
:::

Ad esempio, $x \geq 3$ è un semipiano chiuso: i punti sulla retta verticale $x = 3$ o alla sua destra.

## Il punto di prova

Per la @prop:hpl-general, le soluzioni sono tutti i punti da una parte della retta di confine e nessun punto dall'altra. Quindi basta un solo punto per stabilire qual è il lato giusto.

::: proposition prop:hpl-test (Un punto di prova basta)
Sia $T$ un punto che non sta sulla retta $px + qy = r$. Se $T$ è una soluzione di $px + qy < r$, allora le soluzioni sono i punti dalla parte di $T$. Se $T$ non è una soluzione, le soluzioni sono i punti dall'altra parte.
:::

::: proof
Per la @prop:hpl-general, le soluzioni formano uno dei due semipiani aperti della retta. $T$ appartiene a uno di essi. Se $T$ è una soluzione, le soluzioni formano il semipiano di $T$. Altrimenti formano l'altro semipiano.
:::

Il punto $(0, 0)$ è il punto di prova più comodo, perché $p \times 0 + q \times 0 = 0$. Possiamo usarlo ogni volta che la retta di confine non lo contiene. La @fig:hpl-test mostra una prova.

::: figure fig:hpl-test {fig=s14-hpl-test width=0.6}
Le soluzioni di $3x - 2y > 6$. La retta di confine $3x - 2y = 6$ è tratteggiata e passa per $(2, 0)$ e $(0, -3)$. Il punto di prova $(0, 0)$ non è una soluzione, quindi le soluzioni sono il semipiano ombreggiato dall'altro lato, sotto la retta.
:::

::: example ex:hpl-origin (La prova per 3x − 2y > 6)
La retta di confine $3x - 2y = 6$ passa per $(2, 0)$ e $(0, -3)$, non per $(0, 0)$. Prova con $(0, 0)$: $3 \times 0 - 2 \times 0 = 0$, e $0 > 6$ è falso. Quindi le soluzioni sono dal lato della retta che non contiene $(0, 0)$, cioè sotto la retta. Questo è coerente con la @prop:hpl-general: la disequazione è $>$ e $q = -2 < 0$, quindi le soluzioni sono il semipiano sotto la retta.
:::

::: example ex:hpl-on-line (Un controesempio: un punto di prova sulla retta)
Lan prova $x + y \leq 0$ con $(0, 0)$ e ottiene $0 \leq 0$, che è vero. Ombreggia il lato di $(0, 0)$. Ma $(0, 0)$ sta sulla retta di confine $x + y = 0$, quindi non sta da nessuna delle due parti, e la prova non dice nulla sui lati. Un punto fuori dalla retta risolve il dubbio: $(1, 0)$ dà $1 \leq 0$, che è falso. Quindi le soluzioni sono dal lato che non contiene $(1, 0)$, sotto e a sinistra della retta.
:::

::: example ex:hpl-budget (Il budget del club)
Disegna le soluzioni di $2x + 5y \leq 20$.

Passo 1. La retta di confine $2x + 5y = 20$ interseca gli assi in $(10, 0)$ e $(0, 4)$. Disegnala per questi due punti.

Passo 2. La disequazione è $\leq$, quindi la retta è continua.

Passo 3. Prova con $(0, 0)$: $0 \leq 20$ è vero. Quindi ombreggia il lato di $(0, 0)$, sotto la retta.

Passo 4. Nel problema, $x$ e $y$ contano penne e quaderni, quindi sono numeri naturali, cioè interi con $x \geq 0$ e $y \geq 0$. Il club può comprare i punti a coordinate intere del triangolo con vertici $(0, 0)$, $(10, 0)$ e $(0, 4)$. Per $y = 0, 1, 2, 3, 4$ ci sono $11 + 8 + 6 + 3 + 1 = 29$ punti di questo tipo.
:::

::: pitfall pit:hpl-flip (Un segno non invertito)
Bao scrive $3x - 2y > 6$ come $-2y > 6 - 3x$, e poi come $y > \frac{3}{2}x - 3$. Ombreggia sopra la retta. Ma dividendo per $-2$ la disequazione si inverte: $y < \frac{3}{2}x - 3$. Un punto di prova rivela l'errore: $(0, 0)$ sta sopra la retta e non è una soluzione.
:::

::: check chk:hpl-test
1. Usa il punto di prova $(0, 0)$ per stabilire il lato delle soluzioni di $x + 2y \geq 4$.
2. Scrivi $4x + 2y < 8$ nella forma $y < mx + b$. Le soluzioni stanno sopra o sotto la retta di confine?
3. Descrivi le soluzioni di $x < -1$ e spiega come disegni la retta di confine.
4. Le soluzioni di $-x + 3y \geq 6$ stanno sopra o sotto la retta di confine? Usa la @prop:hpl-general.
:::
