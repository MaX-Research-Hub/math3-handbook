---
title: "Quanto bene si adatta la retta?"
source: content/S22-statistics/07-least-squares-line/04-lsl-fit.md
source_hash: "5c761fa5"
translator: agent
reviewed_by: ""
---

Ogni lista di coppie con $\sigma_x > 0$ ha una retta dei minimi quadrati, anche una nuvola rotonda o i punti di una parabola. Servono quindi modi per dire quanto bene la retta si adatta. Questa sezione misura l'entità dei residui e cerca eventuali regolarità.

## I residui della retta migliore

::: theorem thm:lsl-residuals (I residui della retta dei minimi quadrati)
Siano $e_1, \dots, e_n$ i residui della retta dei minimi quadrati di coppie con $\sigma_x > 0$ e $\sigma_y > 0$. Allora:

1. i residui hanno somma 0, quindi la loro media è 0;
2. $\sum_{i=1}^{n} (x_i - \bar{x}) e_i = 0$;
3. la media degli $e_i^2$ è $\sigma_y^2 (1 - r^2)$, quindi la deviazione standard dei residui è $\sigma_e = \sigma_y \sqrt{1 - r^2}$.
:::

::: proof
Per la @sec:lsl-line, $e_i = (y_i - \bar{y}) - b(x_i - \bar{x})$ con $b = r\frac{\sigma_y}{\sigma_x}$.

1. Gli scarti di $y$ e di $x$ hanno somma 0, quindi $\sum e_i = 0 - b \cdot 0 = 0$.

2. Per la @prop:sig-add, la @prop:sig-factor e la @prop:crr-formula,
$$ \sum (x_i - \bar{x}) e_i = \sum (x_i - \bar{x})(y_i - \bar{y}) - b \sum (x_i - \bar{x})^2 = n r \sigma_x \sigma_y - r\frac{\sigma_y}{\sigma_x} \cdot n\sigma_x^2 = 0 . $$

3. Per il @thm:lsl-line, $\sum e_i^2 = n\sigma_y^2(1 - r^2)$. Dividiamo per $n$. La media dei residui è 0 per il punto 1, quindi la media dei loro quadrati è la loro varianza.
:::

Il punto 2 dice che i residui non hanno associazione lineare con $x$: se $\sigma_e > 0$, la loro correlazione con $x$ è 0, per la @prop:crr-formula. La retta ha tolto tutta la tendenza lineare: in ciò che resta non ce n'è più.

Il punto 3 dà l'entità di un errore tipico. Per le bibite, $\sigma_e = 27.97 \sqrt{1 - 0.9662^2} = 7.2$ bibite. Per i cinque alunni, $\sigma_e = 5\sqrt{2} \cdot \sqrt{0.19} = 3.08$ punti.

## La quota di varianza

::: definition def:lsl-r2 (Coefficiente di determinazione)
Il **coefficiente di determinazione** della retta dei minimi quadrati è
$$ 1 - \frac{\text{somma dei quadrati dei residui della retta}}{\text{somma dei quadrati dei residui della retta } y = \bar{y}} . $$
:::

La retta $y = \bar{y}$ è la retta migliore che non usa $x$, con somma dei quadrati dei residui $n\sigma_y^2$ (@prop:lsl-constant). La retta dei minimi quadrati ha $n\sigma_y^2(1 - r^2)$. Quindi il coefficiente di determinazione è
$$ 1 - \frac{n\sigma_y^2 (1 - r^2)}{n\sigma_y^2} = r^2 . $$
È la quota della varianza di $y$ che la retta spiega con $x$, e $1 - r^2$ è la quota che resta nei residui.

::: proposition prop:lsl-split (La varianza si divide in due)
I valori previsti $\hat{y}_i$ della retta dei minimi quadrati hanno media $\bar{y}$ e varianza $r^2 \sigma_y^2$. Quindi
$$ \sigma_y^2 = r^2 \sigma_y^2 + \sigma_y^2 (1 - r^2) , $$
la varianza delle previsioni più la varianza dei residui.
:::

::: proof
Qui $\hat{y}_i = \bar{y} + b(x_i - \bar{x})$. Gli scarti di $x$ hanno somma 0, quindi la media degli $\hat{y}_i$ è $\bar{y}$. I loro scarti sono $b(x_i - \bar{x})$, quindi per la @prop:sig-factor la loro varianza è $b^2 \sigma_x^2 = r^2 \frac{\sigma_y^2}{\sigma_x^2} \sigma_x^2 = r^2 \sigma_y^2$. Per il @thm:lsl-residuals, i residui hanno varianza $\sigma_y^2 (1 - r^2)$. Le due varianze hanno somma $\sigma_y^2$.
:::

::: example ex:lsl-r2 (La quota per le bibite)
Per le bibite, $r^2 = 0.9662^2 = 0.934$. La temperatura spiega circa il 93% della varianza delle vendite. La somma dei quadrati dei residui è 623.6, contro $12\sigma_y^2 = 9390.7$ per la retta $y = \bar{y}$. Per i due test dell'@ex:lsl-tests, $r^2 = 0.37$: il primo test spiega solo circa un terzo della varianza del secondo.
:::

::: pitfall pit:lsl-r2 (r quadro è più piccolo di r)
Una correlazione di 0.5 sembra la metà, ma spiega solo una quota $0.5^2 = 25\%$ della varianza. La deviazione standard dei residui è $\sqrt{1 - 0.25} = 0.87$ di $\sigma_y$. Quindi una correlazione di 0.5 riduce l'errore tipico di una previsione solo del 13%.
:::

## Grafici dei residui

I numeri $r^2$ e $\sigma_e$ dicono quanto sono grandi i residui. Non dicono se una retta è la forma giusta. Per questo disegniamo i residui.

::: definition def:lsl-residual-plot (Grafico dei residui)
Il **grafico dei residui** di una retta è il grafico a dispersione dei punti $(x_i, e_i)$: ogni valore di $x$ con il residuo del rispettivo punto.
:::

Per il @thm:lsl-residuals, i residui della retta dei minimi quadrati hanno media 0 e nessuna associazione lineare con $x$. Quando una retta è la forma giusta, il grafico dei residui è una striscia attorno a 0 senza regolarità. Una curva, un ventaglio che si allarga, o un singolo punto lontano nel grafico dei residui sono un campanello d'allarme. La @fig:lsl-residuals mostra un buon grafico e uno cattivo.

::: figure fig:lsl-residuals {fig=s22-lsl-residuals width=1}
I grafici dei residui dei gruppi I e II di Anscombe [@anscombe1973] per la loro retta comune $y = 3 + 0.5x$. Il gruppo I non mostra regolarità. I residui del gruppo II seguono un arco, quindi una curva si adatta meglio al gruppo II di una retta.
:::

::: example ex:lsl-anscombe (Due gruppi con la stessa retta)
I gruppi I e II della @fig:crr-anscombe hanno la stessa retta dei minimi quadrati $y = 3 + 0.5x$ e lo stesso $r^2 = 0.816^2 = 0.67$. La @fig:lsl-residuals mostra i loro grafici dei residui. Per il gruppo I, i residui si disperdono sopra e sotto 0 per tutti i valori di $x$. Per il gruppo II, sono negativi a entrambi gli estremi e positivi al centro. La retta sbaglia in modo sistematico, quindi non è la forma giusta per il gruppo II.
:::

::: check chk:lsl-fit
La retta dei minimi quadrati di alcune coppie ha $r = -0.8$ e $\sigma_y = 15$. (a) Quale quota della varianza di $y$ spiega la retta? (b) Calcola la deviazione standard dei residui. (c) Il grafico dei residui mostra un ventaglio: residui piccoli per $x$ piccoli, grandi per $x$ grandi. Che cosa ci dice?
:::
