---
title: Inversione rispetto a una circonferenza
source: content/G2-classical-geometry/11-disc-half-plane/01-pdh-inversion.md
source_hash: "6737915e"
translator: agent
reviewed_by: ""
---

La riflessione rispetto a una retta fissa la retta e scambia i suoi due lati. L'inversione fa lo stesso per una circonferenza: fissa la circonferenza e scambia l'interno con l'esterno.

::: definition def:pdh-inversion (Inversione rispetto a una circonferenza)
Sia $C$ una circonferenza di centro $O$ e raggio $r$. L'**inversione rispetto alla circonferenza** $C$ manda ogni punto $P \ne O$ nel punto $P'$ sulla semiretta da $O$ per $P$ con
$$OP \cdot OP' = r^2.$$
Scriviamo $\iota_C$, oppure $\iota_{a,r}$ quando $C$ ha centro $a$ e raggio $r$.
:::

::: lean def:pdh-inversion
:::

Un punto di $C$ è fisso, un punto interno a $C$ va all'esterno, e un punto vicino a $O$ va molto lontano. Inoltre $OP' \cdot OP = r^2$, quindi $\iota_C(P') = P$, cioè $\iota_C \circ \iota_C$ è l'identità. Il centro non ha immagine. Aggiungiamo un punto $\infty$ al piano e poniamo $\iota_C(O) = \infty$ e $\iota_C(\infty) = O$. Allora $\iota_C$ è una biiezione di $\mathbb{C} \cup \{ \infty \}$.

## La formula

Nel piano complesso la semiretta da $a$ per $z$ è l'insieme dei punti $a + t(z - a)$ con $t > 0$.

::: proposition prop:pdh-inversion-complex (Inversione in forma complessa)
L'inversione rispetto alla circonferenza di centro $a$ e raggio $r$ è
$$\iota_{a,r}(z) = a + \frac{r^2}{\overline{z} - \overline{a}}.$$
:::

::: proof
L'immagine è $a + t(z - a)$ con $t > 0$ e $t |z - a|^2 = r^2$. Quindi $t = r^2 / |z - a|^2$. Per la @prop:cx-conj-rules, $|z - a|^2 = (z - a)(\overline{z} - \overline{a})$, quindi $t(z - a) = r^2 / (\overline{z} - \overline{a})$.
:::

::: lean prop:pdh-inversion-complex
:::

Per la circonferenza unitaria la formula è $\iota_{0,1}(z) = 1 / \overline{z}$. L'applicazione $s(z) = a + rz$ è una similitudine (@prop:ipl-complex-form), e
$$\iota_{a,r} = s \circ \iota_{0,1} \circ s^{-1},$$
poiché $s(1 / \overline{w})$ con $w = (z - a)/r$ dà $a + r^2 / (\overline{z} - \overline{a})$.

## Circonferenze e rette in una sola famiglia

Una retta per $O$ va in sé stessa con $\iota_C$. Una retta che non passa per $O$ va in una circonferenza, come mostra la @fig:pdh-inversion. Per trattare insieme rette e circonferenze diamo loro una sola equazione.

::: definition def:pdh-generalized-circle (Circonferenza generalizzata)
Una **circonferenza generalizzata** è l'insieme dei punti $z$ del piano tali che
$$A |z|^2 + \overline{B} z + B \overline{z} + C = 0,$$
dove $A$ e $C$ sono reali, $B$ è complesso e $|B|^2 > AC$. Aggiungiamo il punto $\infty$ quando $A = 0$.
:::

::: lean def:pdh-generalized-circle
:::

La terna $(A, B, C)$ è determinata dall'insieme a meno di un fattore reale diverso da $0$. Se $A \ne 0$, dividiamo per $A$. Con $|z + B/A|^2 = |z|^2 + (\overline{B} z + B \overline{z})/A + |B|^2/A^2$ l'equazione diventa
$$\Big| z + \frac{B}{A} \Big|^2 = \frac{|B|^2 - AC}{A^2},$$
cioè la circonferenza di centro $-B/A$ e raggio $\sqrt{|B|^2 - AC} / |A|$. Se $A = 0$, allora $B \ne 0$ e l'equazione è $2 \operatorname{Re}(\overline{B} z) + C = 0$, una retta di vettore normale $B$. Viceversa la circonferenza $|z - c| = r$ è la terna $(1, -c, |c|^2 - r^2)$ (@prop:plane-circle), e ogni retta ha una terna con $A = 0$. Le circonferenze per $0$ sono le terne con $C = 0$.

::: theorem thm:pdh-inversion-circles (L'inversione manda le circonferenze in circonferenze) {lean="none: Mathlib has the image of a sphere through the centre of an inversion, but not the image of each generalized circle"}
Un'inversione manda ogni circonferenza generalizzata in una circonferenza generalizzata. Per la circonferenza unitaria, l'immagine della terna $(A, B, C)$ è la terna $(C, B, A)$.
:::

::: proof
Sia $\iota = \iota_{0,1}$ e sia $w = \iota(z) = 1 / \overline{z}$, quindi $z = 1 / \overline{w}$. Sostituiamo nell'equazione e moltiplichiamo per $|w|^2 = w \overline{w}$:
$$\frac{A}{|w|^2} + \frac{\overline{B}}{\overline{w}} + \frac{B}{w} + C = 0 \iff A + \overline{B} w + B \overline{w} + C |w|^2 = 0.$$
Quindi $w$ appartiene alla terna $(C, B, A)$, e vale ancora $|B|^2 > CA$. Anche i punti $0$ e $\infty$ corrispondono: $0$ appartiene a $(A, B, C)$ esattamente quando $C = 0$, e allora $\infty$ appartiene all'immagine, il cui primo elemento è $0$. Per un'altra circonferenza usiamo $\iota_{a,r} = s \circ \iota \circ s^{-1}$. Una similitudine manda le rette in rette e le circonferenze in circonferenze.
:::

Quindi una circonferenza per il centro $O$ va in una retta che non passa per $O$, una circonferenza che non passa per $O$ va in una circonferenza che non passa per $O$, e le rette per $O$ restano fisse come insiemi.

::: figure fig:pdh-inversion {fig=g2-pdh-inversion width=0.62}
Inversione rispetto alla circonferenza unitaria. Il punto $P$ e la sua immagine $P'$ stanno su una semiretta da $O$ con $OP \cdot OP' = 1$. La retta $\operatorname{Re} z = 1/2$ va nella circonferenza $|z - 1| = 1$ per $O$, e la circonferenza piccola intorno a $1.6 i$ va in una circonferenza interna.
:::

::: example ex:pdh-inversion-line (Una retta diventa una circonferenza)
La retta $\operatorname{Re} z = 1/2$ è $z + \overline{z} - 1 = 0$, la terna $(0, 1, -1)$. L'inversione rispetto alla circonferenza unitaria dà $(-1, 1, 0)$, cioè $-|z|^2 + z + \overline{z} = 0$, ovvero $|z - 1|^2 = 1$. I punti $1/2$ e $1/2 \pm i/2$ della retta vanno in $2$ e $1 \pm i$, che stanno su questa circonferenza.
:::

La riflessione rispetto a una retta ha una formula della stessa forma. Per la retta $\overline{B} z + B \overline{z} + C = 0$, la riflessione sposta $z$ lungo il vettore normale $B$ del doppio della sua distanza dalla retta, e un breve calcolo dà $z \mapsto -(B \overline{z} + C) / \overline{B}$. Per una circonferenza, la @prop:pdh-inversion-complex con la terna $(1, -a, |a|^2 - r^2)$ dà $-(B \overline{z} + C)/(\overline{z} + \overline{B})$. Sono due casi di una sola formula: l'applicazione
$$z \mapsto -\frac{B \overline{z} + C}{A \overline{z} + \overline{B}}$$
è l'inversione rispetto alla terna $(A, B, C)$ quando $A \ne 0$, e la riflessione rispetto a essa quando $A = 0$. D'ora in poi chiamiamo la riflessione rispetto a una retta anche inversione rispetto a quella retta.

## Angoli

::: theorem thm:pdh-inversion-angles (L'inversione conserva gli angoli) {lean="none: Mathlib has the derivative of an inversion, but not the fact that it keeps angles"}
Se due curve si incontrano in un punto $P \ne O$ formando un angolo $\theta$, le loro immagini mediante un'inversione si incontrano in $\iota(P)$ formando un angolo $\theta$. L'inversione inverte l'orientamento.
:::

::: proof
Grazie alla similitudine $s$ basta considerare la circonferenza unitaria. In coordinate reali $\iota(x) = x / |x|^2$. Le sue derivate parziali sono
$$\frac{\partial}{\partial x_j} \frac{x_i}{|x|^2} = \frac{\delta_{ij}}{|x|^2} - \frac{2 x_i x_j}{|x|^4},$$
quindi la derivata in $x$ è la matrice $|x|^{-2} (I - 2 u u^{\mathsf{T}})$ con $u = x / |x|$. La matrice $I - 2 u u^{\mathsf{T}}$ è la riflessione rispetto alla retta per $0$ perpendicolare a $u$. Conserva l'angolo tra due vettori tangenti e ha determinante $-1$, e il fattore $|x|^{-2} > 0$ non cambia nulla.
:::

La dimostrazione mostra anche di quanto allunga l'inversione. Intorno a $x$ moltiplica le lunghezze piccole per $|x|^{-2}$, e per $\iota_{a,r}$ per $r^2 / |z - a|^2$. Useremo questo fatto nella @sec:pdh-metric.

## Circonferenze ortogonali

::: definition def:pdh-orthogonal-circles (Circonferenze ortogonali)
Due circonferenze che si incontrano in un punto $P$ sono **circonferenze ortogonali** se le loro tangenti in $P$ sono perpendicolari. Una retta e una circonferenza sono ortogonali se la retta passa per il centro della circonferenza.
:::

::: lean def:pdh-orthogonal-circles
:::

::: lemma lem:pdh-power-of-point (Circonferenze ortogonali e potenza di un punto) {lean="none: this library has not stated it yet"}
Siano $C_1$ e $C_2$ due circonferenze di centri $O_1$, $O_2$ e raggi $r_1$, $r_2$. Queste condizioni sono equivalenti.

1. $C_1$ e $C_2$ sono ortogonali.
2. $O_1 O_2^2 = r_1^2 + r_2^2$.
3. La potenza di $O_1$ rispetto a $C_2$ è $r_1^2$.

Per le terne $(A_1, B_1, C_1)$ e $(A_2, B_2, C_2)$ di due circonferenze generalizzate: le circonferenze sono ortogonali esattamente quando $2 \operatorname{Re}(B_1 \overline{B_2}) = A_1 C_2 + A_2 C_1$.
:::

::: proof
Supponiamo che $C_1$ e $C_2$ si incontrino in $P$. La tangente a $C_2$ in $P$ è perpendicolare a $O_2 P$ (@thm:cir-tangent-radius). Quindi le tangenti sono perpendicolari esattamente quando $O_2 P$ sta sulla tangente a $C_1$, cioè quando $O_1 P \perp O_2 P$. Per il teorema di Pitagora e il suo inverso, questo equivale alla condizione 2. Se vale la condizione 2, allora $|r_1 - r_2| < O_1 O_2 < r_1 + r_2$, quindi le circonferenze si incontrano davvero. La condizione 3 è la condizione 2 con la potenza della @def:cir-power, $O_1 O_2^2 - r_2^2$. Per le terne con $A_1 = A_2 = 1$, i centri sono $-B_1$ e $-B_2$, e la condizione 2 si scrive $|B_1 - B_2|^2 = |B_1|^2 - C_1 + |B_2|^2 - C_2$, cioè $2 \operatorname{Re}(B_1 \overline{B_2}) = C_1 + C_2$. Il caso di una retta, con $A_1 = 0$, dice che la retta passa per il centro $-B_2$.
:::

La circonferenza unitaria è la terna $(1, 0, -1)$. Una circonferenza generalizzata $(A, B, C)$ le è ortogonale esattamente quando $0 = -A + C$, cioè quando $A = C$. Queste sono le circonferenze del teorema seguente, disegnate nella @fig:pdh-orthogonal.

::: theorem thm:pdh-orthogonal-fixed (Le circonferenze ortogonali sono fisse) {lean="none: this library has not stated it yet"}
Sia $C$ una circonferenza di centro $O$.

1. L'inversione $\iota_C$ manda ogni circonferenza ortogonale a $C$ in sé stessa.
2. Se $P \ne O$ non sta su $C$, ogni circonferenza per $P$ e $\iota_C(P)$ è ortogonale a $C$.
:::

::: proof
1. Sia $D$ ortogonale a $C$. Per il @lem:pdh-power-of-point la potenza di $O$ rispetto a $D$ è $r^2 > 0$, quindi $O$ sta all'esterno di $D$. Sia $P$ un punto di $D$. La retta $OP$ incontra $D$ in $P$ e in un secondo punto $Q$, con $Q = P$ quando la retta è tangente. Per la @prop:cir-power, $OP \cdot OQ = r^2$. Poiché $O$ è esterno a $D$, $Q$ sta sulla semiretta da $O$ per $P$. Quindi $Q = \iota_C(P)$, e $\iota_C$ manda $D$ in $D$. Poiché $\iota_C$ è l'inversa di sé stessa, manda $D$ su tutta $D$.
2. Sia $D$ una circonferenza per $P$ e $P' = \iota_C(P)$. I punti $P$ e $P'$ stanno su una semiretta da $O$, quindi $O$ è esterno a $D$, e per la @prop:cir-power la potenza di $O$ è $OP \cdot OP' = r^2$. Quindi $D$ è ortogonale a $C$ per il @lem:pdh-power-of-point.
:::

::: figure fig:pdh-orthogonal {fig=g2-pdh-orthogonal width=0.6}
Tre circonferenze ortogonali alla circonferenza unitaria $C$. In un punto d'incontro i raggi delle due circonferenze sono perpendicolari, quindi $O_1 O^2 = 1 + r_1^2$. La circonferenza per $P$ e $P' = \iota_C(P)$ è una di queste, e $\iota_C$ manda ciascuna di esse in sé stessa.
:::

::: check chk:pdh-inversion
1. Trova l'immagine di $2 + 2i$ mediante l'inversione rispetto alla circonferenza unitaria.
2. Trova l'immagine della circonferenza $|z - 2| = 1$ mediante l'inversione rispetto alla circonferenza unitaria.
3. Le circonferenze $|z| = 1$ e $|z - 2| = \sqrt{3}$ sono ortogonali?
:::
