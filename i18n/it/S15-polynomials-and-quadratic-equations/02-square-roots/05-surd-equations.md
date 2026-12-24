---
title: L'equazione $x^2 = c$
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/05-surd-equations.md
source_hash: "c2c783c5"
translator: agent
reviewed_by: ""
---

Una piastrella quadrata ha area 20 cm². Il suo lato $s$ soddisfa $s^2 = 20$, quindi $s = \sqrt{20} = 2\sqrt{5} \approx 4.47$ cm. Ora lasciamo la piastrella e facciamo una domanda solo sui numeri: quali numeri $x$ soddisfano $x^2 = 20$? Il numero $2\sqrt{5}$ lo soddisfa, e anche $-2\sqrt{5}$, perché $\left(-2\sqrt{5}\right)^2 = 4 \cdot 5 = 20$. Ce ne sono altri?

## Due, una o nessuna soluzione

::: proposition prop:surd-square-equation (L'equazione $x^2 = c$)
Sia $c$ un numero.

1. Se $c > 0$, l'equazione $x^2 = c$ ha esattamente due soluzioni, $x = \sqrt{c}$ e $x = -\sqrt{c}$.
2. Se $c = 0$, ne ha esattamente una, $x = 0$.
3. Se $c < 0$, non ha soluzioni.
:::

::: proof
Caso 3. Il quadrato di ogni numero è 0 o positivo (Capitolo 1), quindi non è mai uguale a un numero negativo $c$.

Caso 1. Prima di tutto, entrambi i numeri sono soluzioni: $\left(\sqrt{c}\right)^2 = c$, e $\left(-\sqrt{c}\right)^2 = \left(\sqrt{c}\right)^2 = c$ per la regola dei segni nelle potenze pari. Sono diversi, perché $\sqrt{c} > 0$. Sia ora $x$ una soluzione qualsiasi. Allora $|x| \ge 0$ e $|x|^2 = x^2 = c$. Per il @lem:surd-unique, $|x| = \sqrt{c}$. Quindi $x = \sqrt{c}$ oppure $x = -\sqrt{c}$, e non esiste un'altra soluzione.

Caso 2. Il numero 0 è una soluzione. Se $x^2 = 0$, allora $|x|^2 = 0$, quindi $|x| = \sqrt{0} = 0$ per il @lem:surd-unique, e $x = 0$.
:::

Le due soluzioni del caso 1 differiscono solo per il segno. Le scriviamo insieme come $x = \pm\sqrt{c}$, che si legge «più o meno radice di $c$». Il segno $\pm$ è un modo breve di scrivere due numeri, uno con $+$ e uno con $-$.

La @fig:surd-parabola mostra i tre casi. Le soluzioni di $x^2 = c$ sono le prime coordinate dei punti in cui il grafico di $y = x^2$ incontra la retta orizzontale $y = c$.

::: figure fig:surd-parabola {fig=s15-surd-parabola width=0.8}
Il grafico di $y = x^2$ e tre rette orizzontali. La retta $y = 5$ incontra il grafico nei due punti con $x = \pm\sqrt{5} \approx \pm 2.24$. La retta $y = 0$ lo tocca nell'unico punto con $x = 0$. La retta $y = -2$ non lo incontra.
:::

::: example ex:surd-square-equation
Risolvi le equazioni.

(a) $x^2 = 49$. Qui $c = 49 > 0$, quindi $x = \pm 7$.

(b) $x^2 = 12$. Quindi $x = \pm\sqrt{12} = \pm 2\sqrt{3}$.

(c) $3x^2 = 15$. Dividi entrambi i membri per 3: $x^2 = 5$, quindi $x = \pm\sqrt{5}$.

(d) $x^2 + 9 = 0$. Allora $x^2 = -9$, che non ha soluzioni.

(e) $4x^2 - 1 = 0$. Allora $x^2 = \frac{1}{4}$, quindi $x = \pm\frac{1}{2}$.
:::

::: pitfall pit:surd-plus-minus (È $\sqrt{9} = \pm 3$?)
No. Il numero $\sqrt{9}$ è un solo numero, 3, perché una radice quadrata non è mai negativa. L'equazione $x^2 = 9$ ha due soluzioni, $x = 3$ e $x = -3$. Il $\pm$ nasce dall'equazione, non dalla radice. Scrivi $x = \pm\sqrt{9} = \pm 3$, non $\sqrt{9} = \pm 3$.
:::

::: pitfall pit:surd-lose-root (È $x = \sqrt{c}$ la risposta completa?)
No. L'equazione $x^2 = 16$ ha anche la soluzione $x = -4$. Quando estrai la radice da entrambi i membri di $x^2 = c$, ottieni $|x| = \sqrt{c}$, non $x = \sqrt{c}$, per la @prop:surd-sqrt-square. Solo quando sappiamo che $x \ge 0$, come per il lato di un quadrato, scartiamo la soluzione negativa.
:::

## Il quadrato di un numero traslato

Lo stesso metodo risolve $(x - h)^2 = c$. Trattiamo $x - h$ come un'unica incognita $u$.

::: example ex:surd-shifted
Risolvi $(x - 3)^2 = 5$.

Poni $u = x - 3$. Allora $u^2 = 5$, quindi $u = \pm\sqrt{5}$ per la @prop:surd-square-equation. Quindi $x - 3 = \sqrt{5}$ oppure $x - 3 = -\sqrt{5}$. Perciò $x = 3 + \sqrt{5}$ oppure $x = 3 - \sqrt{5}$, che scriviamo come $x = 3 \pm \sqrt{5}$.

Verifica per $x = 3 + \sqrt{5}$: $(x - 3)^2 = \left(\sqrt{5}\right)^2 = 5$. La verifica per $3 - \sqrt{5}$ è identica.

In decimali, $x \approx 5.24$ oppure $x \approx 0.76$. Le due soluzioni si trovano alla stessa distanza $\sqrt{5}$ sui due lati di 3 (@fig:surd-shifted).
:::

::: figure fig:surd-shifted {fig=s15-surd-shifted width=0.85}
Le soluzioni $3 - \sqrt{5}$ e $3 + \sqrt{5}$ di $(x - 3)^2 = 5$ sulla retta dei numeri. Entrambe distano $\sqrt{5} \approx 2.24$ da 3, una su ciascun lato.
:::

::: example ex:surd-shifted-more
(a) $(x + 2)^2 = 18$. Allora $x + 2 = \pm\sqrt{18} = \pm 3\sqrt{2}$, quindi $x = -2 \pm 3\sqrt{2}$.

(b) $(2x - 1)^2 = 9$. Allora $2x - 1 = \pm 3$. Quindi $2x = 4$ oppure $2x = -2$, e $x = 2$ oppure $x = -1$.

(c) $(x - 4)^2 + 7 = 0$. Allora $(x - 4)^2 = -7$, e non c'è soluzione.

(d) $2(x + 1)^2 = 6$. Allora $(x + 1)^2 = 3$, quindi $x = -1 \pm \sqrt{3}$.
:::

Alcune equazioni a prima vista non sembrano della forma $(x - h)^2 = c$. L'equazione $x^2 - 6x + 9 = 5$ è l'equazione dell'@ex:surd-shifted sotto un'altra forma, perché $x^2 - 6x + 9 = (x - 3)^2$. Il Capitolo 7 mostra che ogni equazione $x^2 + bx + c = 0$ si può portare in questa forma $(x - h)^2 = k$. È così che i Capitoli 7 e 8 risolvono ogni equazione di secondo grado.

## Lunghezze che sono radicali

Le equazioni $x^2 = c$ compaiono spesso in geometria, dove si scarta la soluzione negativa.

::: example ex:surd-diagonal
Un quadrato ha diagonale 10 cm. Quanto misura il suo lato? Chiamiamo $s$ il lato in cm, con $s > 0$. Per il teorema di Pitagora, $s^2 + s^2 = 10^2$, quindi $2s^2 = 100$ e $s^2 = 50$. Perciò $s = \sqrt{50} = 5\sqrt{2} \approx 7.07$ cm. La soluzione $-5\sqrt{2}$ dell'equazione non è una lunghezza.
:::

::: example ex:surd-triangle-height
Un triangolo equilatero ha lati di 6 cm. La sua altezza lo divide in due triangoli rettangoli con ipotenusa 6 e un cateto 3. Per l'altezza $h > 0$ otteniamo $h^2 + 3^2 = 6^2$, quindi $h^2 = 27$ e $h = \sqrt{27} = 3\sqrt{3} \approx 5.20$ cm. L'area del triangolo è $\frac{1}{2} \cdot 6 \cdot 3\sqrt{3} = 9\sqrt{3} \approx 15.6$ cm².
:::

La @fig:surd-line colloca sulla retta dei numeri alcuni dei radicali di questo capitolo, con la loro prima cifra decimale.

::: figure fig:surd-line {fig=s15-surd-line width=1}
Radicali sulla retta dei numeri: $\sqrt{2} \approx 1.41$, $\sqrt{3} \approx 1.73$, $\sqrt{5} \approx 2.24$, $2\sqrt{2} = \sqrt{8} \approx 2.83$, $\sqrt{10} \approx 3.16$ e $2\sqrt{3} = \sqrt{12} \approx 3.46$. Ciascuno si trova tra due numeri interi, come mostra la @prop:surd-increasing.
:::

::: check chk:surd-equations
1. Risolvi $x^2 = 81$, $x^2 = 32$ e $x^2 = -4$.
2. Risolvi $(x + 5)^2 = 7$ e $(3x - 2)^2 = 16$.
3. Un amico scrive $\sqrt{25} = \pm 5$. Che cosa c'è di sbagliato?
4. Un quadrato ha area 72 cm². Trova il suo lato in forma semplificata.
:::
