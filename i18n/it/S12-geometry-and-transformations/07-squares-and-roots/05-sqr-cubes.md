---
title: Cubi e radici cubiche
source: content/S12-geometry-and-transformations/07-squares-and-roots/05-sqr-cubes.md
source_hash: "da1497a8"
translator: agent
reviewed_by: ""
---

Un cubo con spigolo $s$ ha volume $s \cdot s \cdot s = s^3$. Questo è il cubo di $s$, la potenza di $s$ con esponente 3. La @fig:sqr-cubes mostra i cubi con spigoli da 1 a 4, formati da cubetti unitari. Un cubo di spigolo 3 è formato da 3 strati di 3 file di 3 cubetti unitari, quindi il suo volume è $3^3 = 27$.

::: figure fig:sqr-cubes {fig=s12-sqr-cubes width=0.85}
I cubi con spigoli 1, 2, 3 e 4 contengono 1, 8, 27 e 64 cubetti unitari.
:::

I cubi dei numeri interi sono $0, 1, 8, 27, 64, 125, 216, 343, 512, 729$ e $1000$. Crescono più in fretta dei quadrati. Quando lo spigolo raddoppia, l'area di una faccia si moltiplica per 4, ma il volume si moltiplica per $2^3 = 8$.

## Cubi di numeri negativi

Un numero negativo ha un cubo negativo. Per esempio, $(-2)^3 = (-2) \cdot (-2) \cdot (-2) = 4 \cdot (-2) = -8$. I primi due fattori danno un numero positivo, e il terzo lo rende di nuovo negativo. Quindi quadrati e cubi si comportano in modo diverso. I numeri 2 e $-2$ hanno lo stesso quadrato, ma cubi diversi: 8 e $-8$.

::: proposition prop:sqr-cube-order (I cubi conservano l'ordine)
Siano $x < y$ due numeri qualsiasi. Allora $x^3 < y^3$.
:::

::: proof
Ci sono tre casi.

Se $0 \le x < y$, allora $x^2 < y^2$ per la @prop:sqr-order. Moltiplichiamo $x \le y$ per $x^2 \ge 0$, e moltiplichiamo $x^2 < y^2$ per $y > 0$. Questo dà $x^3 = x^2 \cdot x \le x^2 \cdot y < y^2 \cdot y = y^3$.

Se $x < 0 \le y$, allora $x^3$ è negativo e $y^3$ è 0 o positivo, quindi $x^3 < y^3$.

Se $x < y < 0$, allora $0 < -y < -x$. Per il primo caso, $(-y)^3 < (-x)^3$, cioè $-y^3 < -x^3$. Prendiamo l'opposto di entrambi i membri, il che inverte la disuguaglianza: $x^3 < y^3$.
:::

## La radice cubica

::: definition def:sqr-cube-root (Radice cubica)
La **radice cubica** di un numero $a$ è il numero il cui cubo è $a$. Si scrive $\sqrt[3]{a}$. Quindi $\left(\sqrt[3]{a}\right)^3 = a$.
:::

Per una radice cubica, $a$ può essere negativo, e non c'è nessuna condizione sul segno della radice. Quindi $\sqrt[3]{64} = 4$, $\sqrt[3]{-27} = -3$, $\sqrt[3]{0.001} = 0.1$ e $\sqrt[3]{\frac{8}{125}} = \frac{2}{5}$. Anche qui la definizione dice «il numero», e anche questa è un'affermazione da dimostrare.

::: theorem thm:sqr-one-cube-root (Una sola radice cubica)
Per ogni numero $a$, esiste esattamente un numero $x$ tale che $x^3 = a$.
:::

::: proof
Esiste al massimo un numero così: per la @prop:sqr-cube-order, due numeri diversi hanno cubi diversi. Ne esiste almeno uno. Per $a \ge 0$, prendiamo lo spigolo di un cubo di volume $a$. Per $a < 0$, prendiamo lo spigolo $e$ di un cubo di volume $-a$. Allora $(-e)^3 = -e^3 = -(-a) = a$.
:::

La @fig:sqr-cube-graph mostra il grafico di $y = x^3$. Cresce da sinistra verso destra senza interruzioni, e scende sotto 0 a sinistra. Quindi ogni retta orizzontale lo incontra esattamente una volta. La retta $y = 8$ lo incontra in $x = 2$, e la retta $y = -8$ in $x = -2$. Confronta con la @fig:sqr-equation, dove una retta sotto 0 non incontrava il grafico di $y = x^2$.

::: figure fig:sqr-cube-graph {fig=s12-sqr-cube-graph width=0.55}
La curva $y = x^3$ incontra la retta $y = 8$ una volta, in $x = 2$, e la retta $y = -8$ una volta, in $x = -2$. Quindi $\sqrt[3]{8} = 2$ e $\sqrt[3]{-8} = -2$.
:::

Una radice cubica che non è un numero intero si trova tra due numeri interi, come una radice quadrata. Poiché $4^3 = 64 < 100 < 125 = 5^3$, la radice $\sqrt[3]{100}$ sta tra 4 e 5. Stringendo si ottengono altre cifre: $4.6^3 = 97.336$ e $4.7^3 = 103.823$, quindi $4.6 < \sqrt[3]{100} < 4.7$.

::: example ex:sqr-tank (Lo spigolo di un serbatoio cubico)
Un serbatoio d'acqua a forma di cubo contiene $27\,000$ litri. Un metro cubo è 1000 litri, quindi il serbatoio contiene $27\ \text{m}^3$. Il suo spigolo è $\sqrt[3]{27} = 3$ m.
:::

::: example ex:sqr-double-cube (Raddoppiare il volume)
Un cubo ha spigolo 1 m e volume $1\ \text{m}^3$. Un secondo cubo deve avere volume doppio, $2\ \text{m}^3$. Il suo spigolo è $\sqrt[3]{2}$ m, non 2 m. Un cubo di spigolo 2 m ha volume 8 volte tanto. Poiché $1.25^3 \approx 1.95$ e $1.26^3 \approx 2.0004$, lo spigolo è circa $1.26$ m.
:::

::: pitfall pit:sqr-cube-third (La radice cubica non è un terzo)
La radice cubica di 27 è 3, e $27 \div 3 = 9$. Quindi la radice cubica non è il numero diviso per 3. Lo stesso vale per la radice quadrata: $\sqrt{16} = 4$ non è $16 \div 2 = 8$. Verifica ogni radice: il suo cubo deve ridare il numero.
:::

::: check chk:sqr-cubes
1. Calcola $5^3$, $(-4)^3$ e $0.2^3$.
2. Trova $\sqrt[3]{125}$, $\sqrt[3]{-1}$ e $\sqrt[3]{\frac{1}{8}}$.
3. Tra quali due numeri interi si trova $\sqrt[3]{50}$?
4. Un cubo ha volume $216\ \text{cm}^3$. Quanto è lungo uno spigolo?
:::
