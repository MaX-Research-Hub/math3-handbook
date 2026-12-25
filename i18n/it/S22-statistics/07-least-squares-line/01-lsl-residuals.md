---
title: "Residui"
source: content/S22-statistics/07-least-squares-line/01-lsl-residuals.md
source_hash: "d1b5c9e7"
translator: agent
reviewed_by: ""
---

Una retta $y = a + bx$ dà un valore per ogni $x$. Per un punto $(x_i, y_i)$ dei dati, la retta dà il valore previsto $\hat{y}_i = a + b x_i$, che si legge «y cappuccio». Il punto sta sopra la retta, sulla retta o sotto. Misuriamo l'errore nella direzione di $y$, perché la retta serve a prevedere $y$.

## Residui e loro quadrati

::: definition def:lsl-residual (Residuo e somma dei quadrati dei residui)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ coppie di valori e sia $y = a + bx$ una retta. Il **residuo** del punto $i$ è
$$ e_i = y_i - \hat{y}_i = y_i - (a + b x_i) . $$
La **somma dei quadrati dei residui** della retta è $\sum_{i=1}^{n} e_i^2$.
:::

In S14 il residuo era chiamato errore del punto. Un punto sopra la retta ha residuo positivo, e un punto sotto ha residuo negativo. Nella @fig:lsl-opening i residui sono i segmenti verticali.

Perché i quadrati? In S14 abbiamo dimostrato che i residui hanno somma 0 esattamente quando la retta passa per il punto delle medie (@prop:trd-means). Quindi ogni retta per $(\bar{x}, \bar{y})$ ha somma 0, piatta o ripida che sia. La somma dei residui non può scegliere tra queste rette. I quadrati non sono mai negativi, quindi un residuo positivo e uno negativo non possono compensarsi. Inoltre i quadrati puniscono gli errori grandi più di quelli piccoli e portano a calcoli algebrici che si possono svolgere completando il quadrato.

::: example ex:lsl-residuals (Residui di due rette)
Prendiamo i cinque alunni dell'@ex:crr-study, con le ore $x = 1, 2, 3, 4, 5$ e i punteggi $y = 50, 55, 65, 60, 70$.

Per la retta $y = 50 + 4x$, i valori previsti sono 54, 58, 62, 66, 70. I residui sono $-4, -3, 3, -6, 0$, e la somma dei quadrati dei residui è $16 + 9 + 9 + 36 + 0 = 70$.

Per la retta $y = 46.5 + 4.5x$, i valori previsti sono 51, 55.5, 60, 64.5, 69. I residui sono $-1, -0.5, 5, -4.5, 1$, e la somma dei quadrati dei residui è $1 + 0.25 + 25 + 20.25 + 1 = 47.5$. La seconda retta si adatta meglio ai punti. La Sezione 2 mostra che nessuna retta fa meglio di 47.5.
:::

## La costante migliore

Cominciamo dalle rette più semplici, le rette orizzontali $y = c$. Queste prevedono lo stesso valore $c$ per ogni punto, qualunque sia il suo $x$. Quale $c$ è il migliore?

::: proposition prop:lsl-constant (La media è la costante migliore)
Sia $y_1, \dots, y_n$ una lista con media $\bar{y}$ e deviazione standard $\sigma_y$. Per ogni numero $c$,
$$ \sum_{i=1}^{n} (y_i - c)^2 = n\sigma_y^2 + n(\bar{y} - c)^2 . $$
Quindi la somma dei quadrati è minima esattamente quando $c = \bar{y}$, e il suo valore minimo è $n\sigma_y^2$.
:::

::: proof
Scriviamo $y_i - c = (y_i - \bar{y}) + (\bar{y} - c)$ ed eleviamo al quadrato:
$$ (y_i - c)^2 = (y_i - \bar{y})^2 + 2(\bar{y} - c)(y_i - \bar{y}) + (\bar{y} - c)^2 . $$
Sommiamo su $i$ usando la @prop:sig-add, la @prop:sig-factor e la @prop:sig-constant. I primi termini danno $n\sigma_y^2$, per la definizione di $\sigma_y$. I termini centrali danno $2(\bar{y} - c) \sum (y_i - \bar{y}) = 0$, poiché gli scarti dalla media hanno somma 0 (@prop:zsc-mean-sd). L'ultimo termine è lo stesso per ogni $i$, quindi la somma è $n(\bar{y} - c)^2$.

Il primo termine $n\sigma_y^2$ non dipende da $c$. Il secondo termine non è mai negativo ed è 0 esattamente quando $c = \bar{y}$. Questa è la @prop:cs-least con la variabile $c$, il vertice $h = \bar{y}$ e $k = n\sigma_y^2$.
:::

::: example ex:lsl-constant (Ancora i punteggi)
I cinque punteggi hanno media 60 e scarti $-10, -5, 5, 0, 10$. I loro quadrati hanno somma 250, quindi $5\sigma_y^2 = 250$. Per la @prop:lsl-constant, la retta $y = c$ ha somma dei quadrati dei residui $250 + 5(c - 60)^2$. Per $c = 55$ è $250 + 125 = 375$. La @fig:lsl-constant mostra la parabola.
:::

::: figure fig:lsl-constant {fig=s22-lsl-constant width=1}
(a) I cinque punteggi con la retta orizzontale $y = 60$ e i loro residui. (b) La somma dei quadrati dei residui della retta $y = c$ è $250 + 5(c - 60)^2$, minima nella media $c = 60$.
:::

La proposizione dà un nuovo motivo per usare la media: è il valore singolo che prevede meglio una lista nel senso dei quadrati. Dà anche una nuova lettura della varianza. La varianza $\sigma_y^2$ è la media dei quadrati dei residui della costante migliore. La retta $y = \bar{y}$ ignora $x$, quindi la usiamo come riferimento. Una retta che usa $x$ dovrebbe fare meglio di $n\sigma_y^2$.

::: pitfall pit:lsl-horizontal (I residui sono verticali)
Un residuo è la distanza verticale dal punto alla retta, non la distanza minima. La distanza minima si misura sulla perpendicolare alla retta. Con le distanze verticali, la retta che troviamo è la migliore per prevedere $y$ da $x$. La Sezione 5 mostra che prevedere $x$ da $y$ richiede una retta diversa.
:::

::: remark rem:lsl-median
Se si sommano i valori assoluti $|y_i - c|$ al posto dei quadrati, la costante migliore è una mediana della lista, non la media. L'@exr:lsl-median verifica questo per una lista breve. I quadrati sono più facili da trattare algebricamente e portano alla media.
:::

::: check chk:lsl-residuals
Per i quattro punti $(0, 1)$, $(1, 3)$, $(2, 2)$, $(3, 6)$ e la retta $y = 1 + x$, trova i residui e la somma dei quadrati dei residui. Poi trova la retta orizzontale migliore e la sua somma dei quadrati dei residui.
:::
