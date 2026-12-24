---
title: Circonferenze e tangenti
source: content/S16-euclidean-geometry/12-coordinate-proofs/05-cop-circles.md
source_hash: "f35559fb"
translator: agent
reviewed_by: ""
---

Una circonferenza è l'insieme dei punti che hanno una distanza fissa dal centro. La formula della distanza trasforma questa definizione in un'equazione. Questa sezione usa i termini tangente, secante e potenza di un punto del Capitolo 8. Chi arriva qui dal Capitolo 7 ha bisogno soltanto della @def:cir-tangent e della @def:cir-power.

::: definition def:cop-circle-equation (Equazione della circonferenza)
Sia data una circonferenza di centro $C = (a, b)$ e raggio $r > 0$. L'**equazione della circonferenza** con questo centro e questo raggio è
$$ (x - a)^2 + (y - b)^2 = r^2 . $$ {#eq:cop-circle}
:::

Un punto $P = (x, y)$ appartiene alla circonferenza quando $CP = r$. I numeri $CP$ e $r$ non sono negativi, quindi questa condizione vale esattamente quando $CP^2 = r^2$, e per l'@eq:cop-distance questo equivale all'@eq:cop-circle. Quindi i punti della circonferenza sono esattamente i punti le cui coordinate soddisfano l'equazione. Quando il centro è l'origine, l'equazione è $x^2 + y^2 = r^2$.

## Dall'equazione al centro

Se sviluppiamo l'@eq:cop-circle, otteniamo un'equazione della forma
$$ x^2 + y^2 + dx + ey + f = 0 . $$
Per tornare indietro, si completa il quadrato in $x$ e in $y$, come in S15.

::: example ex:cop-circle-square (Trovare il centro e il raggio)
Prendi $x^2 + y^2 - 6x + 4y - 12 = 0$. Completa i quadrati:
$$ (x^2 - 6x + 9) + (y^2 + 4y + 4) = 12 + 9 + 4 , \qquad (x - 3)^2 + (y + 2)^2 = 25 . $$
Quindi i punti formano la circonferenza di centro $(3, -2)$ e raggio 5.

Non ogni equazione di questa forma rappresenta una circonferenza. L'equazione $x^2 + y^2 + 2x + 5 = 0$ diventa $(x + 1)^2 + y^2 = -4$. Il membro di sinistra non è mai negativo, quindi nessun punto la soddisfa. Allo stesso modo, $(x + 1)^2 + y^2 = 0$ ha come unico punto $(-1, 0)$.
:::

## Una retta e una circonferenza

Per trovare i punti comuni a una retta e a una circonferenza, si sostituisce l'equazione della retta nell'equazione della circonferenza. Si ottiene un'equazione di secondo grado in una incognita.

::: example ex:cop-line-circle (I punti comuni a una retta e a una circonferenza)
Trova i punti comuni alla circonferenza $x^2 + y^2 = 25$ e alla retta $y = x + 1$.

Sostituisci $y = x + 1$ nell'equazione della circonferenza: $x^2 + (x + 1)^2 = 25$, quindi $2x^2 + 2x - 24 = 0$, cioè $x^2 + x - 12 = 0$. Si scompone come $(x - 3)(x + 4) = 0$, quindi $x = 3$ oppure $x = -4$. I punti comuni sono $(3, 4)$ e $(-4, -3)$, e la retta è secante.
:::

Un'equazione di secondo grado ha due, una oppure nessuna radice reale, a seconda che il suo discriminante sia positivo, nullo o negativo. Ciascuna radice dà un punto comune. Quindi una retta incontra una circonferenza in due punti, in un punto oppure non la incontra affatto. Il Capitolo 8 ha trovato gli stessi tre casi a partire dalla distanza $d$ del centro dalla retta (la @prop:cir-line-distance). In coordinate, il caso di una tangente corrisponde al caso di un discriminante uguale a 0. L'@exr:cop-line-circle usa questo fatto per trovare le tangenti in una famiglia di rette.

Con due circonferenze il lavoro è lo stesso. Prendi le circonferenze $x^2 + y^2 = 25$ e $(x - 6)^2 + y^2 = 25$. Se si sottrae la seconda equazione dalla prima, i quadrati $x^2$ e $y^2$ si semplificano e resta $12x - 36 = 0$. Quindi ogni punto comune sta sulla retta $x = 3$, e allora $y^2 = 16$: le circonferenze si incontrano in $(3, 4)$ e $(3, -4)$. In generale, la differenza di due equazioni di circonferenze di centri diversi è l'equazione di una retta, quindi i punti comuni a due circonferenze sono i punti comuni a una circonferenza e a una retta. Provengono da un'equazione di secondo grado e le loro coordinate richiedono al massimo radici quadrate. Il Capitolo 11 usa questo fatto nella sua discussione delle lunghezze costruibili con riga e compasso.

## La tangente in un punto

::: proposition prop:cop-tangent (La tangente in un punto della circonferenza)
Sia $P = (p, q)$ un punto della circonferenza $x^2 + y^2 = r^2$. La tangente alla circonferenza in $P$ è la retta
$$ px + qy = r^2 . $$ {#eq:cop-tangent}
:::

::: proof
I numeri $p$ e $q$ non sono entrambi nulli, perché $p^2 + q^2 = r^2 > 0$. Quindi l'@eq:cop-tangent è l'equazione di una retta $\ell$ (@sec:cop-lines). Il punto $P$ appartiene a $\ell$, perché $p \cdot p + q \cdot q = r^2$.

Sia $Q = (x, y)$ un punto qualsiasi di $\ell$ e sia $O$ l'origine. Per l'@eq:cop-distance,
$$ PQ^2 = (x - p)^2 + (y - q)^2 = (x^2 + y^2) - 2(px + qy) + (p^2 + q^2) = OQ^2 - 2r^2 + r^2 = OQ^2 - r^2 . $$
Quindi $OQ^2 = r^2 + PQ^2$, come nella @fig:cop-circle (a). Se $Q \ne P$, allora $OQ > r$ e $Q$ non appartiene alla circonferenza. Quindi $\ell$ incontra la circonferenza solo in $P$, e $\ell$ è una tangente in $P$ (@def:cir-tangent). Per il @thm:cir-tangent-radius (b), ogni tangente in $P$ è perpendicolare a $OP$, e per il @thm:prf-perpendicular-unique esiste una sola retta per $P$ perpendicolare a $OP$. Quindi $\ell$ è la tangente in $P$.
:::

::: figure fig:cop-circle {fig=s16-cop-circle width=0.8}
(a) La circonferenza $x^2 + y^2 = 4$ e la tangente in $P$. Per ogni punto $Q$ della tangente, $OQ^2 = r^2 + PQ^2$, quindi $Q$ è esterno alla circonferenza quando $Q \ne P$. (b) Un punto $P$ della circonferenza di diametro $AB$: i coefficienti angolari di $PA$ e $PB$ hanno prodotto $-1$.
:::

La dimostrazione è il teorema di Pitagora nel triangolo $OPQ$, trovato con l'algebra. Se $p \ne 0$ e $q \ne 0$, la retta $OP$ ha coefficiente angolare $\frac{q}{p}$, e la tangente ha coefficiente angolare $-\frac{p}{q}$. Il prodotto è $-1$, come deve essere per il @thm:cop-perpendicular.

::: example ex:cop-tangent (Una tangente con numeri)
Il punto $(3, 4)$ appartiene alla circonferenza $x^2 + y^2 = 25$. La tangente in quel punto è $3x + 4y = 25$. Per una circonferenza di centro $(a, b)$ diverso dall'origine, si sposta l'origine nel centro: la tangente nel punto $(p, q)$ dell'@eq:cop-circle è $(p - a)(x - a) + (q - b)(y - b) = r^2$.
:::

## L'angolo in una semicirconferenza

::: example ex:cop-thales (L'angolo in una semicirconferenza con i coefficienti angolari)
Dimostriamo di nuovo il @cor:cir-semicircle (a). Metti il centro della circonferenza nell'origine e il diametro $AB$ sull'asse $x$: $A = (-r, 0)$ e $B = (r, 0)$. Sia $P = (x, y)$ un punto della circonferenza diverso da $A$ e $B$. Allora $y \ne 0$, quindi $x^2 = r^2 - y^2 < r^2$ e $x \ne \pm r$. Le rette $PA$ e $PB$ hanno coefficienti angolari $\frac{y}{x + r}$ e $\frac{y}{x - r}$, e
$$ \frac{y}{x + r} \cdot \frac{y}{x - r} = \frac{y^2}{x^2 - r^2} = \frac{y^2}{-y^2} = -1 . $$
Per il @thm:cop-perpendicular, $PA \perp PB$, quindi $\angle APB = 90^\circ$. L'inverso, parte (b), è l'@exr:cop-thales-converse.
:::

## La potenza di un punto

::: remark rem:cop-power (La potenza di un punto come prodotto delle radici)
Il Capitolo 8 ha dimostrato che $PA \cdot PB = |OP^2 - r^2|$ per ogni retta per $P$ che incontra la circonferenza in $A$ e $B$ (@prop:cir-power). Le coordinate danno una seconda dimostrazione. Metti il centro nell'origine, sia $P = (p, q)$ e scrivi $f = p^2 + q^2 - r^2$ per la potenza di $P$. Una retta per $P$ è l'insieme dei punti
$$ X_t = (p + t u,\ q + t v) $$
per tutti i numeri $t$, dove $u^2 + v^2 = 1$, e $P X_t = |t|$ (@exr:cop-line-points). Il punto $X_t$ sta sulla circonferenza quando
$$ (p + tu)^2 + (q + tv)^2 = r^2 , \qquad \text{cioè} \qquad t^2 + 2(pu + qv)\,t + f = 0 . $$
Se la retta incontra la circonferenza in $A = X_{t_1}$ e $B = X_{t_2}$, allora $t_1$ e $t_2$ sono le radici di questa equazione e il loro prodotto è $f$ (S15, Capitolo 11). Quindi $PA \cdot PB = |t_1| \cdot |t_2| = |f|$, e il prodotto è lo stesso per tutte le rette per $P$. Per una tangente da $P$ le due radici coincidono in un'unica radice $t_0$, e $PT^2 = t_0^2 = f$.
:::

::: check chk:cop-circles
1. Trova il centro e il raggio della circonferenza $x^2 + y^2 + 8x - 2y + 8 = 0$.
2. Trova la tangente alla circonferenza $x^2 + y^2 = 10$ nel punto $(1, -3)$.
3. La retta $x + y = 4$ incontra la circonferenza $x^2 + y^2 = 4$?
:::
