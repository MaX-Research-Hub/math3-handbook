---
title: "Tracciare il grafico di un polinomio"
source: content/S17-functions-and-graphs/10-polynomial-graphs/04-pgr-sketch.md
source_hash: "27fd3227"
translator: agent
reviewed_by: ""
---

Ora mettiamo insieme i fatti delle prime tre sezioni. Uno schizzo non è un disegno esatto. Mostra le radici giuste, il comportamento giusto in ogni radice, i segni giusti e gli estremi giusti. Con qualche valore calcolato è un'immagine fedele della funzione.

## Un metodo in sei passi

Per tracciare il grafico di un polinomio $p$:

1. Scomponi $p$ il più possibile: usa fattori comuni, il teorema di Ruffini e il teorema delle radici razionali (@thm:rrt-rational-root).
2. Elenca le radici reali con le loro molteplicità.
3. Calcola l'intercetta verticale $p(0)$.
4. Determina il comportamento agli estremi dal termine di grado massimo (@thm:pgr-ends).
5. Costruisci uno schema dei segni (@thm:pgr-sign-between).
6. Calcola qualche altro valore, per esempio uno in ogni intervallo tra le radici. Poi disegna una curva liscia per i punti che rispetta i segni, attraversa nelle radici di molteplicità dispari e tocca in quelle di molteplicità pari.

Il grafico di un polinomio non ha salti né spigoli. È un'unica curva liscia dall'estremo sinistro all'estremo destro. Questi fatti si dimostrano in N1. Noi li usiamo per il disegno, ma tutti gli enunciati che dimostriamo derivano dall'algebra.

::: example ex:pgr-sketch-cubic (Una cubica con una radice doppia)
Traccia il grafico di $p(x) = x^3 - 3x + 2$.

1. Le radici razionali candidate sono $\pm 1$ e $\pm 2$. Qui $p(1) = 0$. La regola di Ruffini dà $p(x) = (x - 1)(x^2 + x - 2) = (x - 1)^2 (x + 2)$.
2. Le radici sono 1, doppia, e $-2$, semplice.
3. $p(0) = 2$.
4. Il termine di grado massimo è $x^3$: il grafico scende a sinistra e sale a destra.
5. Segni: $+$ su $(1, \infty)$, $+$ su $(-2, 1)$, $-$ su $(-\infty, -2)$.
6. $p(-1) = -1 + 3 + 2 = 4$, $p(2) = 4$ e $p(-3) = -16$.

Il grafico sale dal basso a sinistra, attraversa l'asse in $-2$, sale fino a un massimo, scende per toccare l'asse in 1 e risale. La @fig:pgr-cubic lo mostra.
:::

::: figure fig:pgr-cubic {fig=s17-pgr-cubic width=0.6}
Il grafico di $y = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$. Attraversa l'asse $x$ in $-2$, lo tocca in 1 e ha un massimo in $(-1, 4)$. La retta tratteggiata $y = 4$ tocca il grafico in $(-1, 4)$ e lo incontra di nuovo in $(2, 4)$.
:::

## Massimi e minimi da radici doppie

Dove esattamente si trova il massimo della cubica nell'@ex:pgr-sketch-cubic? Il valore in $-1$ è 4. Guardiamo la retta orizzontale $y = 4$:
$$ p(x) - 4 = x^3 - 3x - 2 = (x + 1)^2 (x - 2). $$
Il numero $-1$ è una radice doppia di $p(x) - 4$. Per $x < 2$ il fattore $x - 2$ è negativo e $(x + 1)^2 \ge 0$, quindi $p(x) - 4 \le 0$. Quindi $p(x) \le 4$ per ogni $x < 2$, con uguaglianza solo in $x = -1$. Il punto $(-1, 4)$ è il punto più alto del grafico a sinistra di $x = 2$. La retta $y = 4$ tocca lì il grafico, come nella @fig:pgr-cubic.

::: proposition prop:pgr-level-touch (Una radice doppia di p meno c)
Sia $c$ un numero e sia $a$ una radice di $p(x) - c$ di molteplicità pari. Allora vicino ad $a$ il grafico di $p$ sta da una parte della retta $y = c$ e la tocca in $(a, c)$. Se la molteplicità è dispari, il grafico attraversa la retta $y = c$ in $(a, c)$.
:::

::: proof
Applichiamo il @thm:pgr-cross-touch al polinomio $p(x) - c$. I suoi valori sono positivi dove il grafico di $p$ sta sopra la retta $y = c$, e negativi dove sta sotto.
:::

Quindi un massimo o un minimo si manifesta come radice doppia di $p(x) - c$, dove $c$ è il valore nel massimo o nel minimo. Per trovare $c$ in generale serve la derivata di N1. Ma quando un buon valore di $c$ si indovina dal grafico, l'algebra può confermarlo, come sopra.

## Polinomi pari e dispari

La simmetria dimezza il lavoro. Un polinomio pari ha un grafico simmetrico rispetto all'asse $y$, e un polinomio dispari ha un grafico simmetrico rispetto all'origine (@prop:eo-polynomial).

::: example ex:pgr-sketch-quartic (Un polinomio pari di quarto grado)
Traccia il grafico di $p(x) = x^4 - 5x^2 + 4$.

Il polinomio è pari. Poniamo $u = x^2$: $u^2 - 5u + 4 = (u - 1)(u - 4)$. Quindi
$$ p(x) = (x^2 - 1)(x^2 - 4) = (x + 2)(x + 1)(x - 1)(x - 2). $$
Ci sono quattro radici semplici, $\pm 1$ e $\pm 2$. L'intercetta è $p(0) = 4$. Il termine di grado massimo $x^4$ porta entrambi gli estremi in alto. Segni da destra: $+$ su $(2, \infty)$, $-$ su $(1, 2)$, $+$ su $(-1, 1)$, $-$ su $(-2, -1)$, $+$ su $(-\infty, -2)$.

Per i minimi, completiamo il quadrato in $u$: $p = \left(x^2 - \frac52\right)^2 - \frac94$. Quindi $p(x) \ge -\frac94$, con uguaglianza esattamente quando $x^2 = \frac52$, cioè $x = \pm \sqrt{2.5} \approx \pm 1.58$. Il grafico nella @fig:pgr-quartic ha la forma di una W.
:::

::: figure fig:pgr-quartic {fig=s17-pgr-quartic width=0.6}
Il grafico di $y = x^4 - 5x^2 + 4$, simmetrico rispetto all'asse $y$. Attraversa l'asse $x$ in $\pm 1$ e $\pm 2$, ha l'intercetta $(0, 4)$ e i suoi punti più bassi in $x = \pm\sqrt{2.5}$, dove $y = -\frac94$.
:::

::: example ex:pgr-sketch-negative (Un coefficiente direttore negativo)
Traccia il grafico di $p(x) = -x^3 + 3x^2 - 4$.

I candidati sono $\pm 1$, $\pm 2$ e $\pm 4$. Qui $p(-1) = 1 + 3 - 4 = 0$. La divisione per $x + 1$ dà $p(x) = (x + 1)(-x^2 + 4x - 4) = -(x + 1)(x - 2)^2$. Le radici sono $-1$, semplice, e 2, doppia. L'intercetta è $-4$. Il termine di grado massimo $-x^3$ dà: sale a sinistra, scende a destra. Segni: $-$ su $(2, \infty)$, $-$ su $(-1, 2)$, $+$ su $(-\infty, -1)$. Il grafico attraversa in $-1$, scende sotto l'asse, risale per toccare l'asse in 2 da sotto e scende di nuovo. Poiché 2 è una radice doppia di $p(x) - 0$, il punto $(2, 0)$ è un massimo per la @prop:pgr-level-touch.
:::

## Quante svolte?

Una retta orizzontale incontra il grafico di un polinomio di grado $n$ al massimo $n$ volte (@cor:rft-horizontal). Questo limita le ondulazioni. Una cubica non può avere la forma di una W: una W attraversa qualche retta orizzontale quattro volte. In N1 la derivata mostra che il grafico di grado $n$ ha al massimo $n - 1$ svolte. Per uno schizzo, il limite sul numero di punti d'incontro basta a escludere la maggior parte dei disegni sbagliati.

::: pitfall pit:pgr-midpoint (Il massimo non è a metà)
Si è tentati di mettere un massimo o un minimo a metà tra due radici. Per $x^3 - 3x + 2$ le radici sono $-2$ e 1, e il punto intermedio è $-0.5$. Ma $p(-0.5) = 3.375$, mentre il massimo è $p(-1) = 4$. Usa valori calcolati, oppure il metodo delle radici doppie, non il punto intermedio. Per un polinomio di secondo grado il punto intermedio è corretto, per la simmetria della parabola. Per gradi superiori è di solito sbagliato.
:::

::: check chk:pgr-sketch
1. Traccia il grafico di $x^3 - x^2 - 4x + 4$. Scomponilo prima.
2. Traccia il grafico di $x^2 (x - 3)$ e dimostra che $(2, -4)$ è il punto più basso del grafico per $x > 0$. Suggerimento: scomponi $x^2 (x - 3) + 4$.
3. Spiega perché il grafico di un polinomio di grado 4 non può attraversare l'asse $x$ esattamente tre volte e avere una quarta radice dove tocca l'asse.
:::
