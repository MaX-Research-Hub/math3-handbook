---
title: La formula
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/01-qf-formula.md
source_hash: "93027dce"
translator: agent
reviewed_by: ""
---

Partiamo dalla fine del Capitolo 7. Sia $a \ne 0$. Per la @prop:cs-equivalent, l'equazione $ax^2 + bx + c = 0$ ha le stesse soluzioni di
$$ \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
Il membro di sinistra è un quadrato e quello di destra è un numero. Quindi si applica la @prop:cs-shifted-square. L'unica cosa che resta da fare è scrivere la radice quadrata del membro di destra in una forma comoda.

## Derivazione della formula

Poni $D = b^2 - 4ac$. Supponi $D \ge 0$. La radice quadrata del membro di destra è
$$ \sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{\sqrt{4a^2}} = \frac{\sqrt{D}}{2|a|}, $$
per la regola della radice di un quoziente (@prop:surd-quotient) e per la regola $\sqrt{t^2} = |t|$ con $t = 2a$ (@prop:surd-sqrt-square). Le soluzioni sono quindi
$$ x + \frac{b}{2a} = \pm\frac{\sqrt{D}}{2|a|}. $$
Il valore assoluto non crea problemi. Se $a > 0$, allora $2|a| = 2a$. Se $a < 0$, allora $2|a| = -2a$ e il segno cambia solo l'ordine dei due numeri della coppia $\pm$. In entrambi i casi la coppia di numeri $\pm\frac{\sqrt{D}}{2|a|}$ è la coppia $\pm\frac{\sqrt{D}}{2a}$. Dunque
$$ x = -\frac{b}{2a} \pm \frac{\sqrt{D}}{2a} = \frac{-b \pm \sqrt{D}}{2a}. $$

::: definition def:qf-formula (Formula risolutiva)
La **formula risolutiva** per l'equazione $ax^2 + bx + c = 0$ con $a \ne 0$ è
$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}. $$ {#eq:qf-formula}
Il segno $\pm$ dà due numeri, uno con $+$ e uno con $-$.
:::

Riuniamo i passaggi in un teorema. Ogni passaggio è un'equivalenza, quindi la formula dà tutte le radici e solo le radici.

::: theorem thm:qf-formula (La formula risolutiva)
Siano $a$, $b$ e $c$ numeri con $a \ne 0$ e sia $b^2 - 4ac \ge 0$. Allora le radici di $ax^2 + bx + c = 0$ sono
$$ x_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a} \quad\text{e}\quad x_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}, $$
e l'equazione non ha altre radici.
:::

::: proof
Poni $D = b^2 - 4ac$, quindi $D \ge 0$.

| Passaggio | Motivo |
|---|---|
| $ax^2 + bx + c = 0$ | l'equazione di partenza |
| $\iff \left(x + \frac{b}{2a}\right)^2 = \frac{D}{4a^2}$ | @prop:cs-equivalent |
| $\iff x + \frac{b}{2a} = \sqrt{\frac{D}{4a^2}}$ oppure $x + \frac{b}{2a} = -\sqrt{\frac{D}{4a^2}}$ | @prop:cs-shifted-square, poiché $\frac{D}{4a^2} \ge 0$ |
| $\iff x + \frac{b}{2a} = \frac{\sqrt{D}}{2a}$ oppure $x + \frac{b}{2a} = -\frac{\sqrt{D}}{2a}$ | $\sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{2\lvert a\rvert}$ e $\pm\frac{1}{2\lvert a\rvert}$ è la coppia $\pm\frac{1}{2a}$ |
| $\iff x = \frac{-b + \sqrt{D}}{2a}$ oppure $x = \frac{-b - \sqrt{D}}{2a}$ | sottrai $\frac{b}{2a}$ |

Il segno $\iff$ significa che le due righe hanno le stesse soluzioni. Quindi le soluzioni della prima riga sono esattamente i due numeri dell'ultima riga.
:::

Quando $D = 0$, i due numeri $x_1$ e $x_2$ coincidono nel numero $-\frac{b}{2a}$ e l'equazione ha una sola radice. La Sezione 2 esamina questo caso e il caso $D < 0$. La @fig:qf-steps raccoglie i passaggi della derivazione.

::: figure fig:qf-steps {fig=s15-qf-steps width=1}
La derivazione della formula risolutiva in cinque passaggi. Ogni freccia è un passaggio che conserva le soluzioni: dividere per $a$, portare il termine noto a destra, aggiungere il quadrato della metà del coefficiente di $x$, scrivere il quadrato e prendere la radice quadrata.
:::

## Usare la formula

Per usare la formula, prima scrivi l'equazione in forma normale $ax^2 + bx + c = 0$. Poi leggi $a$, $b$ e $c$ con i loro segni, calcola $b^2 - 4ac$ e sostituisci i numeri nell'@eq:qf-formula.

::: example ex:qf-opening
Risolvi $2x^2 + 3x - 1 = 0$.

Qui $a = 2$, $b = 3$, $c = -1$. Quindi $b^2 - 4ac = 9 - 4 \cdot 2 \cdot (-1) = 9 + 8 = 17$ e
$$ x = \frac{-3 \pm \sqrt{17}}{4}. $$
Il risultato coincide con la soluzione dell'introduzione.
:::

::: example ex:qf-whole
Risolvi $x^2 - 5x + 6 = 0$.

Qui $a = 1$, $b = -5$, $c = 6$. Quindi $b^2 - 4ac = 25 - 24 = 1$ e
$$ x = \frac{5 \pm 1}{2}, $$
cioè $x = 3$ oppure $x = 2$. Scomporre dà le stesse radici più in fretta: $x^2 - 5x + 6 = (x - 2)(x - 3)$.
:::

::: example ex:qf-simplify
Risolvi $3x^2 - 2x - 2 = 0$.

Qui $b^2 - 4ac = 4 + 24 = 28$ e $\sqrt{28} = 2\sqrt{7}$. Quindi
$$ x = \frac{2 \pm 2\sqrt{7}}{6} = \frac{1 \pm \sqrt{7}}{3}. $$
Abbiamo diviso per 2 numeratore e denominatore. Il numeratore ha due termini ed entrambi si dividono.
:::

::: example ex:qf-negative-a
Risolvi $-x^2 + 4x - 1 = 0$.

Qui $a = -1$, $b = 4$, $c = -1$. Quindi $b^2 - 4ac = 16 - 4 = 12$ e $\sqrt{12} = 2\sqrt{3}$. Allora
$$ x = \frac{-4 \pm 2\sqrt{3}}{-2} = 2 \mp \sqrt{3}. $$
Le radici sono $2 - \sqrt{3}$ e $2 + \sqrt{3}$. Si potrebbe anche moltiplicare prima l'equazione per $-1$: $x^2 - 4x + 1 = 0$ ha le stesse radici e un coefficiente direttore positivo.
:::

Il segno $\mp$ nell'esempio precedente significa «meno oppure più». La coppia è la stessa di quella con $\pm$, ma in ordine diverso.

::: pitfall pit:qf-bar
La barra di frazione della formula sta sotto tutto il numeratore $-b \pm \sqrt{D}$. La forma $x = -b \pm \frac{\sqrt{D}}{2a}$ è sbagliata. Per $x^2 - 5x + 6 = 0$ darebbe $5 \pm \frac{1}{2}$, e $5.5$ non è una radice. Sulla calcolatrice metti le parentesi attorno al numeratore.
:::

::: pitfall pit:qf-signs
Leggi i segni insieme ai coefficienti. In $x^2 - 5x + 6 = 0$ il coefficiente $b$ è $-5$, quindi $-b = 5$ e $b^2 = 25$. In $2x^2 + 3x - 1 = 0$ il coefficiente $c$ è $-1$, quindi $-4ac = +8$. Quasi tutti gli errori con la formula sono errori di segno.
:::

## Una verifica con i decimali

Le radici di un'equazione con radicali sono difficili da verificare esattamente. Una verifica con i decimali è rapida. Per $x = \frac{1 + \sqrt{7}}{3} \approx 1.2153$ nell'@ex:qf-simplify:
$$ 3 \cdot 1.2153^2 - 2 \cdot 1.2153 - 2 \approx 4.4309 - 2.4306 - 2 = 0.0003. $$
Il risultato è vicino a 0, come deve essere. Non è esattamente 0 perché $1.2153$ è un valore approssimato.

::: check chk:qf-formula
1. Risolvi con la formula: (a) $x^2 + 4x - 21 = 0$ (b) $2x^2 - 5x + 1 = 0$ (c) $-3x^2 + x + 1 = 0$.
2. Scrivi $5x = 2 - 3x^2$ in forma normale e risolvi.
3. Uno studente risolve $x^2 + 3x - 4 = 0$ e scrive $x = -3 \pm \frac{5}{2}$. Trova l'errore e scrivi le radici.
4. Perché la formula richiede $a \ne 0$? Che cosa succede se $a = 0$?
:::
