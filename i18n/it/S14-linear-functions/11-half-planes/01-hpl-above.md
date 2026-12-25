---
title: Sopra e sotto una retta
source: content/S14-linear-functions/11-half-planes/01-hpl-above.md
source_hash: "96c1e6d6"
translator: agent
reviewed_by: ""
---

Prendi la retta $y = x + 1$ e i tre punti $(2, 5)$, $(2, 3)$ e $(2, 1)$, uno sopra l'altro. Per $x = 2$ la retta ha $y = 3$, quindi il punto di mezzo sta sulla retta. Il punto $(2, 5)$ sta sopra la retta, e $5 > 2 + 1$. Il punto $(2, 1)$ sta sotto la retta, e $1 < 2 + 1$. Quindi la disequazione $y > x + 1$ sembra individuare i punti sopra la retta. In questa sezione dimostriamo che è davvero così.

## Semipiani

Una retta divide il piano in due parti, una per ogni lato della retta.

::: definition def:hpl-half-plane (Semipiano e retta di confine) {lean="none: the school names for the set of points on one side of a line in the plane, with or without the line, and for that line"}
I punti del piano che stanno da una parte di una retta formano un **semipiano**. La retta è la **retta di confine** del semipiano. Un semipiano è chiuso quando contiene la sua retta di confine, ed è aperto quando non la contiene.
:::

Per una retta $y = mx + b$ non verticale, un punto $(x_0, y_0)$ sta sopra la retta quando si trova sopra il punto della retta con la stessa prima coordinata, cioè il punto $(x_0, mx_0 + b)$. Sta sotto la retta quando si trova sotto quel punto. I due semipiani della retta sono i punti sopra la retta e i punti sotto la retta.

::: theorem thm:hpl-above (Le soluzioni di y > mx + b)
Le soluzioni di $y > mx + b$ sono i punti sopra la retta $y = mx + b$. Le soluzioni di $y < mx + b$ sono i punti sotto la retta. Le soluzioni di $y \geq mx + b$ e di $y \leq mx + b$ sono gli stessi semipiani insieme alla retta.
:::

::: proof
Prendi un punto $(x_0, y_0)$. Il punto $(x_0, mx_0 + b)$ sta sulla retta e sulla stessa verticale di $(x_0, y_0)$. Quindi $(x_0, y_0)$ sta sopra la retta esattamente quando $y_0 > mx_0 + b$, cioè esattamente quando $(x_0, y_0)$ è una soluzione di $y > mx + b$. Allo stesso modo, sta sotto la retta esattamente quando $y_0 < mx_0 + b$, e sta sulla retta esattamente quando $y_0 = mx_0 + b$. La disequazione $y \geq mx + b$ significa $y > mx + b$ oppure $y = mx + b$, quindi le sue soluzioni sono i punti sopra la retta e i punti sulla retta. Lo stesso vale per $\leq$.
:::

Quindi l'[[solution-set|insieme delle soluzioni]] di una disequazione stretta, con $<$ o $>$, è un semipiano aperto. Disegniamo la sua retta di confine tratteggiata, per mostrare che i punti della retta non sono soluzioni. L'insieme delle soluzioni di una disequazione con $\leq$ o $\geq$ è un semipiano chiuso, e disegniamo la sua retta di confine continua. La @fig:hpl-two mostra entrambi i tipi.

::: figure fig:hpl-two {fig=s14-hpl-two width=0.95}
A sinistra: le soluzioni di $y > x + 1$, il semipiano aperto sopra la retta tratteggiata $y = x + 1$. A destra: le soluzioni di $y \leq -\frac{1}{2}x + 2$, il semipiano chiuso sotto la retta continua $y = -\frac{1}{2}x + 2$.
:::

::: example ex:hpl-points (Tre punti e y ≥ 2x − 1)
Quali tra i punti $(1, 1)$, $(3, 4)$ e $(0, 0)$ sono soluzioni di $y \geq 2x - 1$?

Per $(1, 1)$: $2 \times 1 - 1 = 1$, e $1 \geq 1$ è vero. Il punto sta sulla retta di confine, quindi è una soluzione. Per $(3, 4)$: $2 \times 3 - 1 = 5$, e $4 \geq 5$ è falso. Il punto sta sotto la retta. Per $(0, 0)$: $2 \times 0 - 1 = -1$, e $0 \geq -1$ è vero. Il punto sta sopra la retta.
:::

::: example ex:hpl-quarters (Un controesempio: due quadranti)
Le soluzioni di $x \times y > 0$ sono i punti le cui coordinate hanno lo stesso segno. Riempiono il primo e il terzo [[quadrant|quadrante]] di S10, senza gli assi. Questo insieme non è un semipiano. I punti $(1, 1)$ e $(-1, -1)$ sono soluzioni, ma $(0, 0)$, che si trova a metà strada tra loro, non lo è. Nella @sec:hpl-systems dimostriamo che un semipiano contiene sempre il punto a metà strada tra due suoi punti. La disequazione $x \times y > 0$ non è di primo grado, perché moltiplica le due incognite.
:::

## Disegnare un semipiano

::: example ex:hpl-draw (Le soluzioni di y < −2x + 4)
Disegna le soluzioni di $y < -2x + 4$.

Passo 1. Disegna la retta di confine $y = -2x + 4$. Passa per $(0, 4)$ e $(2, 0)$.

Passo 2. La disequazione è stretta, quindi disegna la retta tratteggiata.

Passo 3. Per il @thm:hpl-above, le soluzioni di $y < -2x + 4$ stanno sotto la retta. Ombreggia quella parte.

Passo 4. Verifica con un punto: $(0, 0)$ dà $0 < 4$, che è vero, e $(0, 0)$ sta sotto la retta, nella parte ombreggiata.
:::

::: pitfall pit:hpl-dashed (Una retta continua per una disequazione stretta)
Minh disegna $y > x + 1$ con una retta continua. Allora il suo disegno dice che $(0, 1)$ è una soluzione. Ma $1 > 0 + 1$ è falso. Con $<$ e $>$, la retta di confine non appartiene alle soluzioni, quindi disegnala tratteggiata. Con $\leq$ e $\geq$, disegnala continua.
:::

::: check chk:hpl-above
1. Quali tra i punti $(0, 0)$, $(1, 5)$ e $(2, 3)$ sono soluzioni di $y > 2x - 1$?
2. Descrivi le soluzioni di $y \leq 3$.
3. Scrivi una disequazione per i punti strettamente sopra la retta che passa per $(0, 1)$ con pendenza 2.
4. La retta di confine è continua o tratteggiata per $y \geq x - 4$ e per $y < 5x$?
:::
