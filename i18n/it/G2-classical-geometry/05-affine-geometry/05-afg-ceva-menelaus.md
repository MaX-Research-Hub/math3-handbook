---
title: Ceva e Menelao
source: content/G2-classical-geometry/05-affine-geometry/05-afg-ceva-menelaus.md
source_hash: "6d7fb956"
translator: agent
reviewed_by: ""
---

I teoremi di Ceva e Menelao usano solo rette e rapporti di punti su rette. In questa sezione $ABC$ è un triangolo in un piano affine su un campo $F$, e i punti sono dati dalle loro coordinate baricentriche rispetto ad $A$, $B$, $C$.

## Rapporti orientati su un lato

Per un punto $P \ne C$ della retta $BC$, il rapporto orientato $\overline{BP} / \overline{PC}$ della @def:afg-ratio è il $\lambda$ tale che $P - B = \lambda (C - P)$. Su $\mathbb{R}$ è negativo quando $P$ sta all'esterno del segmento.

Scriviamoamo $(x : y : z)$ per il punto con coordinate baricentriche $(x, y, z)/(x + y + z)$, quando $x + y + z \ne 0$. Il punto $P = (0 : p_2 : p_3)$ della retta $BC$ è $(p_2 B + p_3 C)/(p_2 + p_3)$. Allora $P - B$ e $C - P$ sono $p_3$ e $p_2$ volte il vettore $(C - B)/(p_2 + p_3)$, quindi
$$ \frac{\overline{BP}}{\overline{PC}} = \frac{p_3}{p_2} . $$ {#eq:afg-side-ratio}
Ogni valore $\lambda \ne -1$ si realizza, per $P = (0 : 1 : \lambda)$.

::: lemma lem:afg-collinear-det (Punti allineati) {lean="none: this library has not stated it yet"}
Tre punti con coordinate baricentriche $(x_i : y_i : z_i)$, $i = 1, 2, 3$, sono allineati esattamente quando
$$ \det \begin{bmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{bmatrix} = 0 . $$
:::

::: proof
Moltiplicare una riga per una costante non cambia il fatto che il determinante sia $0$, quindi possiamo supporre che ogni riga $(x_i, y_i, z_i)$ della matrice $M$ abbia somma $1$. Se $cM = 0$ per un vettore riga $c$, sommando le colonne si ottiene $\sum_i c_i = 0$. Per pesi con $\sum_i c_i = 0$, il vettore $\sum_i c_i X_i$ è $(\sum_i c_i y_i)(B - A) + (\sum_i c_i z_i)(C - A)$, e $\sum_i c_i x_i = -\sum_i c_i y_i - \sum_i c_i z_i$. Quindi $cM = 0$ con $c \ne 0$ è una dipendenza affine dei tre punti, il che significa che sono allineati.
:::

## I due teoremi

Siano $P$, $Q$, $R$ punti delle rette $BC$, $CA$, $AB$, nessuno dei quali un vertice del triangolo. Scriviamo
$$ P = (0 : p_2 : p_3) , \qquad Q = (q_1 : 0 : q_3) , \qquad R = (r_1 : r_2 : 0) , $$
con tutti e sei i numeri non nulli. Per l'@eq:afg-side-ratio,
$$ \frac{\overline{BP}}{\overline{PC}} \cdot \frac{\overline{CQ}}{\overline{QA}} \cdot \frac{\overline{AR}}{\overline{RB}} = \frac{p_3}{p_2} \cdot \frac{q_1}{q_3} \cdot \frac{r_2}{r_1} . $$ {#eq:afg-ratio-product}
Una retta per un vertice e un punto della retta del lato opposto, come $AP$ nella @fig:afg-ceva, è una [ceviana]{.idx}.

::: theorem thm:afg-ceva (Teorema di Ceva) {lean="none: the proof is long and is left to a later pass"}
Le ceviane $AP$, $BQ$, $CR$ passano per un punto o sono parallele esattamente quando il prodotto @eq:afg-ratio-product è $1$.
:::

::: proof
I punti $(1 - t) A + t P$, $t \ne 0$, della retta $AP$ sono i punti $(x : y : z)$ con $y : z = p_2 : p_3$. Allo stesso modo, $BQ$ contiene i punti con $x : z = q_1 : q_3$, e $CR$ quelli con $x : y = r_1 : r_2$. Un vettore $xA + yB + zC$ con $x + y + z = 0$ ha la direzione di $AP$ esattamente quando $y : z = p_2 : p_3$.

Supponiamo che il prodotto sia $1$, e poniamo $(x, y, z) = (q_1 / q_3, \ p_2 / p_3, \ 1)$. Allora $y : z = p_2 : p_3$, $x : z = q_1 : q_3$, e $x : y = q_1 p_3 : q_3 p_2 = r_1 : r_2$. Se $x + y + z \ne 0$, il punto $(x : y : z)$ appartiene alle tre ceviane. Altrimenti $xA + yB + zC$ è la loro direzione comune.

Viceversa, le ceviane si incontrino in $X = (x : y : z)$, oppure siano parallele con direzione $xA + yB + zC$. Se $X = A$, allora $A$ appartiene a $BQ$, quindi $Q$ appartiene alle rette $AB$ e $CA$, e $Q = A$, che abbiamo escluso. Quindi $y : z = p_2 : p_3$, $x : z = q_1 : q_3$ e $x : y = r_1 : r_2$, e il prodotto è $(z/y)(x/z)(y/x) = 1$.
:::

::: figure fig:afg-ceva {fig=g2-afg-ceva width=0.55}
Teorema di Ceva per il punto $X = (0.25 : 0.35 : 0.4)$. I tre rapporti sono $0.4/0.35$, $0.25/0.4$ e $0.35/0.25$, con prodotto $1$.
:::

Il secondo teorema riguarda una retta che incontra le tre rette dei lati, come nella @fig:afg-menelaus.

::: theorem thm:afg-menelaus (Teorema di Menelao) {lean="none: the proof is long and is left to a later pass"}
I punti $P$, $Q$, $R$ sono allineati esattamente quando il prodotto @eq:afg-ratio-product è $-1$.
:::

::: proof
Per il @lem:afg-collinear-det, i punti sono allineati esattamente quando
$$ \det \begin{bmatrix} 0 & p_2 & p_3 \\ q_1 & 0 & q_3 \\ r_1 & r_2 & 0 \end{bmatrix} = p_2 q_3 r_1 + p_3 q_1 r_2 = 0 , $$
cioè quando $p_3 q_1 r_2 / (p_2 q_3 r_1) = -1$.
:::

::: figure fig:afg-menelaus {fig=g2-afg-menelaus width=0.55}
Teorema di Menelao. La retta incontra $CA$ e $AB$ all'interno dei lati e la retta $BC$ all'esterno, quindi un rapporto è negativo e il prodotto è $-1$.
:::

## Il baricentro e il teorema di Varignon

::: proposition prop:afg-centroid (Baricentro)
Sia $F$ di caratteristica diversa da $2$ e $3$. Le tre mediane di un triangolo $ABC$ si incontrano nel baricentro $G = \tfrac13 (A + B + C)$. Se $M$ è il punto medio di $BC$, allora $\overline{AG} / \overline{GM} = 2$.
:::

::: proof
$G = \tfrac13 A + \tfrac23 M$ appartiene alla mediana $AM$, e $G - A = \tfrac23 (M - A) = 2 (M - G)$. Le altre mediane si trattano allo stesso modo.
:::

::: lean prop:afg-centroid
:::

::: proposition prop:afg-varignon (Teorema di Varignon)
Siano $A$, $B$, $C$, $D$ quattro punti in uno spazio affine, e siano $K$, $L$, $M$, $N$ i punti medi di $AB$, $BC$, $CD$, $DA$. Allora $L - K = M - N = \tfrac12 (C - A)$. Quindi $KLMN$ è un parallelogramma, oppure i suoi quattro punti sono allineati.
:::

::: proof
$L - K = \tfrac12 (B + C) - \tfrac12 (A + B) = \tfrac12 (C - A)$, e $M - N = \tfrac12 (C + D) - \tfrac12 (D + A) = \tfrac12 (C - A)$.
:::

::: lean prop:afg-varignon
:::

## Dimostrazioni affini di teoremi euclidei

Gli enunciati di questa sezione usano solo rette, punti medi e rapporti tra segmenti paralleli, e le biiezioni affini conservano queste nozioni (@prop:afg-ratio-kept). Per il @thm:afg-maps-basis, ogni triangolo in $\mathbb{R}^2$ è l'immagine di un triangolo equilatero tramite una biiezione affine. Quindi un enunciato di questo tipo vale per ogni triangolo se vale per uno equilatero, come nell'@exr:afg-medians. Il metodo non funziona per le altezze, poiché queste coinvolgono gli angoli.

Menelao di Alessandria dimostrò il suo teorema intorno all'anno $100$ [@heath1921], Giovanni Ceva il suo nel 1678 [@ceva1678] e Pierre Varignon il suo nel 1731 [@varignon1731].

::: check chk:afg-ceva-menelaus
1. Sia $P$ il punto medio di $BC$ e $Q$ il punto di $CA$ con $\overline{CQ}/\overline{QA} = 2$. Quale punto $R$ di $AB$ fa sì che $AP$, $BQ$, $CR$ si incontrino in un punto?
2. Per quale punto $R$ della retta $AB$ i punti $P$, $Q$, $R$ della domanda 1 sono allineati?
3. Il punto $(1 : 1 : -2)$ è ben definito? E $(1 : 1 : -1)$?
:::
