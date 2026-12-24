---
title: Due rette parallele hanno pendenze uguali
source: content/S14-linear-functions/05-parallel-perpendicular/01-ppl-parallel.md
source_hash: "4f5baba2"
translator: agent
reviewed_by: ""
---

Le rotaie di una ferrovia devono mantenersi alla stessa distanza l'una dall'altra, quindi non si incontrano mai. Su una griglia, due rotaie potrebbero essere le rette $y = \tfrac{1}{2}x + 3$ e $y = \tfrac{1}{2}x - 1$. Nel Capitolo 3 abbiamo dimostrato che due rette con la stessa pendenza e intercette diverse non si incontrano mai. Qui dimostriamo anche il viceversa: due rette che non si incontrano mai hanno la stessa pendenza. Quindi, per le rette non verticali, «parallele» e «pendenze uguali» dicono la stessa cosa.

## Rette parallele

Ricorda da S12 che due rette in un piano sono parallele quando non si incontrano mai. In questo libro una retta non è parallela a sé stessa: parliamo di rette parallele solo per due rette diverse. La @fig:ppl-parallel mostra quattro rette parallele con pendenza $\tfrac{1}{2}$.

::: figure fig:ppl-parallel {fig=s14-ppl-parallel width=0.6}
Le rette $y = \tfrac{1}{2}x + b$ per $b = -3$, $-1$, 1 e 3. Hanno tutte la stessa pendenza $\tfrac{1}{2}$ e non si incontrano mai. Ognuna è la retta $y = \tfrac{1}{2}x - 3$ traslata verso l'alto.
:::

::: theorem thm:ppl-parallel (Rette parallele e pendenze)
Sia $L_1$ la retta $y = m_1 x + b_1$ e $L_2$ la retta $y = m_2 x + b_2$, e supponi che siano rette diverse. Allora $L_1$ e $L_2$ sono parallele esattamente quando $m_1 = m_2$.
:::

::: proof
Un punto $(x, y)$ appartiene a entrambe le rette esattamente quando $y = m_1 x + b_1$ e $y = m_2 x + b_2$. Quindi le rette si incontrano in un punto con prima coordinata $x$ esattamente quando
$$m_1 x + b_1 = m_2 x + b_2, \quad \text{cioè} \quad (m_1 - m_2)x = b_2 - b_1.$$

Supponi che $m_1 \neq m_2$. Allora $x = \frac{b_2 - b_1}{m_1 - m_2}$ risolve questa equazione. Poniamo $y = m_1 x + b_1$. Il punto $(x, y)$ appartiene a $L_1$, e appartiene anche a $L_2$ perché $m_2 x + b_2 = m_1 x + b_1 = y$. Quindi le rette si incontrano e non sono parallele.

Supponi che $m_1 = m_2$. Le rette sono diverse, quindi per il teorema del Capitolo 3 sull'equazione di una retta, $b_1 \neq b_2$. L'equazione diventa $0 \times x = b_2 - b_1$. Il membro di sinistra è 0 per ogni $x$, mentre quello di destra non è 0. Quindi l'equazione non ha soluzioni e le rette non si incontrano mai. Sono parallele.

Quindi le rette sono parallele quando $m_1 = m_2$, e si incontrano quando $m_1 \neq m_2$.
:::

La dimostrazione dà molto più del teorema. Quando le pendenze sono diverse, trova il punto d'incontro delle rette. Per $y = 2x + 1$ e $y = -x + 7$ otteniamo $2x + 1 = -x + 7$, quindi $3x = 6$, $x = 2$ e $y = 5$. Le rette si incontrano in $(2, 5)$. I Capitoli da 6 a 8 studiano più in dettaglio questi punti di incontro.

## Rette verticali

Il teorema non dice nulla sulle rette verticali, poiché non hanno pendenza. Due rette verticali diverse $x = k_1$ e $x = k_2$, con $k_1 \neq k_2$, non si incontrano mai: un punto appartenente a entrambe avrebbe prima coordinata $k_1$ e $k_2$ contemporaneamente. Quindi due rette verticali qualsiasi, se diverse, sono parallele. Una retta verticale $x = k$ e una retta $y = mx + b$ si incontrano sempre, nel punto $(k, mk + b)$. Quindi una retta verticale non è mai parallela a una retta che ha pendenza.

Possiamo riassumere tutti i casi in una sola frase. Due rette diverse sono parallele esattamente quando sono entrambe verticali, oppure entrambe hanno pendenza e le pendenze sono uguali.

## Verificare se due rette sono parallele

::: example ex:ppl-test (Le rette sono parallele?)
Stabilisci se le rette $2x + 3y = 6$ e $4x + 6y = 5$ sono parallele.

Passo 1. Risolvi ogni equazione rispetto a $y$. La prima dà $3y = -2x + 6$, quindi $y = -\tfrac{2}{3}x + 2$. La seconda dà $6y = -4x + 5$, quindi $y = -\tfrac{2}{3}x + \tfrac{5}{6}$.

Passo 2. Confronta le pendenze. Entrambe valgono $-\tfrac{2}{3}$.

Passo 3. Confronta le intercette. Sono 2 e $\tfrac{5}{6}$, quindi le rette sono diverse.

Passo 4. Per il @thm:ppl-parallel le rette sono parallele.
:::

Il Passo 3 è importante. Le equazioni $2x + 3y = 6$ e $4x + 6y = 12$ danno anch'esse la stessa pendenza, ma la seconda è la prima con entrambi i membri raddoppiati. Hanno la stessa intercetta 2 e descrivono un'unica retta, non due rette parallele.

::: example ex:ppl-not-parallel (Un controesempio)
Le rette $y = 3x + 1$ e $y = -3x + 1$ si somigliano: stessa ripidità e stessa intercetta. Ma le loro pendenze sono 3 e $-3$, che sono diverse. Quindi non sono parallele. Si incontrano in $(0, 1)$, dove una sale verso destra e l'altra scende. Una stessa ripidità non basta: le pendenze devono essere uguali, segno compreso.
:::

## La retta parallela per un punto

Per un punto esterno a una retta passa esattamente una retta parallela a quella data, come dice S12. Con le pendenze possiamo dimostrarlo di nuovo e scrivere l'equazione della parallela.

::: proposition prop:ppl-parallel-through (La parallela per un punto)
Sia $L$ la retta $y = mx + b$, e sia $P = (x_1, y_1)$ un punto che non appartiene a $L$. La retta per $P$ parallela a $L$ è
$$y - y_1 = m(x - x_1).$$
:::

::: proof
La retta $K$ con questa equazione passa per $P$ e ha pendenza $m$, per la forma punto-pendenza del Capitolo 4. Non coincide con $L$, poiché $P$ appartiene a $K$ ma non a $L$. Quindi $K$ e $L$ sono due rette diverse con la stessa pendenza e sono parallele per il @thm:ppl-parallel. Qualsiasi altra retta per $P$ parallela a $L$ è o verticale, e allora incontra $L$, o ha pendenza. La sua pendenza deve essere $m$, per il @thm:ppl-parallel. Quindi è la retta per $P$ con pendenza $m$, cioè $K$.
:::

::: example ex:ppl-through (Scrivere una retta parallela)
Scrivi l'equazione della retta per $(4, -1)$ parallela a $y = -\tfrac{3}{4}x + 5$.

Passo 1. La retta data ha pendenza $-\tfrac{3}{4}$, quindi anche la nuova retta ha pendenza $-\tfrac{3}{4}$.

Passo 2. Forma punto-pendenza: $y - (-1) = -\tfrac{3}{4}(x - 4)$, cioè $y + 1 = -\tfrac{3}{4}x + 3$.

Passo 3. Risolvi rispetto a $y$: $y = -\tfrac{3}{4}x + 2$.

Passo 4. Controlla il punto: $(-\tfrac{3}{4}) \times 4 + 2 = -3 + 2 = -1$. Inoltre l'intercetta verticale 2 è diversa da 5, quindi le due rette sono diverse.
:::

::: pitfall pit:ppl-same-b (Stessa intercetta, non parallele)
Tuan pensa che $y = 2x + 4$ e $y = 5x + 4$ siano parallele perché «entrambe hanno il 4». Ma il 4 è l'intercetta: entrambe le rette passano per $(0, 4)$, quindi lì si incontrano. Due rette con la stessa intercetta e pendenze diverse si incontrano sempre sull'asse verticale. Per riconoscere due rette parallele, guarda i coefficienti di $x$, non i termini noti.
:::

::: check chk:ppl-parallel
1. Quali di queste rette sono parallele a $y = 4x - 3$: $y = 4x + 7$, $y = -4x - 3$, $y = 3 + 4x$, $8x - 2y = 1$?
2. Le rette $x - 2y = 4$ e $3x - 6y = 12$ sono parallele? Spiega.
3. Scrivi l'equazione della retta per $(-2, 5)$ parallela a $y = 3x - 1$.
4. Scrivi l'equazione della retta per $(6, 2)$ parallela all'asse verticale e quella della retta per $(6, 2)$ parallela all'asse orizzontale.
:::
