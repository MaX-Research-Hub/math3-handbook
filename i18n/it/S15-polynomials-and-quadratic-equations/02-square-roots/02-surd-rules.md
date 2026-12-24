---
title: Prodotti e quozienti di radicali
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/02-surd-rules.md
source_hash: "590b59f6"
translator: agent
reviewed_by: ""
---

Calcola $\sqrt{4} \cdot \sqrt{9}$ e $\sqrt{4 \cdot 9}$. La prima espressione dà $2 \cdot 3 = 6$ e la seconda $\sqrt{36} = 6$. I due risultati sono uguali. Prova $\sqrt{2} \cdot \sqrt{8}$ con la calcolatrice: mostra $1.41421\ldots \times 2.82842\ldots = 4.0000\ldots$, e $\sqrt{16} = 4$. Anche questa volta i risultati sono uguali. Questa sezione dimostra che accade sempre e dà la regola analoga per i quozienti.

Tutte le dimostrazioni si basano su un unico fatto. Due numeri non negativi con lo stesso quadrato sono uguali.

::: lemma lem:surd-unique (Quadrati uguali)
Siano $x \ge 0$ e $y \ge 0$ con $x^2 = y^2$. Allora $x = y$.
:::

::: proof
Supponi che $x < y$. Allora $y > 0$, perché $y > x \ge 0$. Da $x < y$ segue $x \cdot x \le x \cdot y < y \cdot y$, quindi $x^2 < y^2$. Questo è falso. Allo stesso modo $y < x$ darebbe $y^2 < x^2$, che è pure falso. Quindi $x = y$.
:::

Il lemma fornisce un criterio per le radici quadrate. Per dimostrare che un numero $x$ è uguale a $\sqrt{c}$, mostriamo due cose: $x \ge 0$ e $x^2 = c$. Allora $x$ e $\sqrt{c}$ sono entrambi non negativi e hanno lo stesso quadrato $c$, quindi sono uguali.

## La regola del prodotto

::: proposition prop:surd-product (La radice di un prodotto)
Siano $a \ge 0$ e $b \ge 0$. Allora $\sqrt{a} \cdot \sqrt{b} = \sqrt{ab}$.
:::

::: proof
Usiamo il criterio con $x = \sqrt{a} \cdot \sqrt{b}$ e $c = ab$.

| Passo | Motivo |
| --- | --- |
| $\sqrt{a} \ge 0$ e $\sqrt{b} \ge 0$ | significato della radice, @rem:surd-sqrt |
| $x = \sqrt{a}\sqrt{b} \ge 0$ | prodotto di due numeri non negativi |
| $x^2 = \left(\sqrt{a}\right)^2 \left(\sqrt{b}\right)^2$ | potenza di un prodotto, Capitolo 1 |
| $x^2 = ab$ | $\left(\sqrt{a}\right)^2 = a$ e $\left(\sqrt{b}\right)^2 = b$ |
| $x = \sqrt{ab}$ | @lem:surd-unique, poiché $\sqrt{ab} \ge 0$ e $\left(\sqrt{ab}\right)^2 = ab$ |
:::

La @fig:surd-product mostra l'esempio $\sqrt{2} \cdot \sqrt{8} = 4$ come area. Su una griglia è disegnato un rettangolo con lati $\sqrt{2}$ e $\sqrt{8}$. I suoi lati sono diagonali e la sua area si può contare dalla griglia.

::: figure fig:surd-product {fig=s15-surd-product width=0.85}
(a) Un rettangolo inclinato su una griglia di quadrati unitari. Un lato si sposta di 1 a destra e 1 in alto, quindi la sua lunghezza è $\sqrt{2}$. L'altro lato si sposta di 2 a destra e 2 in basso, quindi la sua lunghezza è $\sqrt{8}$. (b) La sua area: il quadrato 3 per 3 che lo circonda, di area 9, meno quattro triangoli rettangoli di aree $\frac{1}{2}, \frac{1}{2}, 2, 2$. Quindi l'area è $9 - 5 = 4$, e $\sqrt{2} \cdot \sqrt{8} = 4 = \sqrt{16}$.
:::

::: example ex:surd-product
(a) $\sqrt{3} \cdot \sqrt{12} = \sqrt{36} = 6$.

(b) $\sqrt{5} \cdot \sqrt{7} = \sqrt{35}$.

(c) $\sqrt{2} \cdot \sqrt{3} \cdot \sqrt{6} = \sqrt{6} \cdot \sqrt{6} = 6$.

(d) $\left(2\sqrt{3}\right)\left(5\sqrt{6}\right) = 10\sqrt{18}$. Nella sezione successiva semplifichiamo $\sqrt{18}$ in $3\sqrt{2}$, quindi il prodotto è $30\sqrt{2}$.

(e) $\left(\sqrt{7}\right)^3 = \sqrt{7} \cdot \sqrt{7} \cdot \sqrt{7} = 7\sqrt{7}$.
:::

La regola funziona anche da destra a sinistra: $\sqrt{ab} = \sqrt{a}\sqrt{b}$. In questa direzione trasforma una radice in un prodotto, ed è il passaggio principale per semplificare un radicale.

::: pitfall pit:surd-negative (È vero che $\sqrt{-4} \cdot \sqrt{-9} = \sqrt{36}$?)
No. La regola vale solo per $a \ge 0$ e $b \ge 0$. Le radici $\sqrt{-4}$ e $\sqrt{-9}$ non hanno significato tra i nostri numeri, quindi non ne ha nemmeno il loro prodotto. In S23 le radici quadrate di numeri negativi ricevono un significato come numeri complessi, e lì la regola non vale: il prodotto è $-6$, non 6.
:::

## La regola del quoziente

::: proposition prop:surd-quotient (La radice di un quoziente)
Siano $a \ge 0$ e $b > 0$. Allora $\dfrac{\sqrt{a}}{\sqrt{b}} = \sqrt{\dfrac{a}{b}}$.
:::

::: proof
Sia $x = \frac{\sqrt{a}}{\sqrt{b}}$. Poiché $b > 0$, si ha $\sqrt{b} > 0$, quindi il quoziente esiste. Non è negativo, perché divide un numero non negativo per un numero positivo. Per la potenza di un quoziente (Capitolo 1), $x^2 = \frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$. Per il @lem:surd-unique, $x = \sqrt{\frac{a}{b}}$.
:::

::: example ex:surd-quotient
(a) $\dfrac{\sqrt{75}}{\sqrt{3}} = \sqrt{25} = 5$.

(b) $\sqrt{\dfrac{9}{16}} = \dfrac{\sqrt{9}}{\sqrt{16}} = \dfrac{3}{4}$.

(c) $\sqrt{\dfrac{5}{36}} = \dfrac{\sqrt{5}}{6}$.

(d) $\sqrt{0.0002} = \sqrt{\dfrac{2}{10\,000}} = \dfrac{\sqrt{2}}{100} \approx 0.0141$.
:::

La parte (d) mostra un uso della regola: una potenza di dieci con esponente pari esce dalla radice come potenza di dieci con l'esponente dimezzato. Allo stesso modo, $\sqrt{2\,000\,000} = \sqrt{2 \cdot 10^6} = 10^3\sqrt{2} \approx 1414$.

## Radici di potenze

La regola del prodotto e le proprietà delle potenze si combinano. Per $a \ge 0$ e un numero intero $n \ge 1$, il numero $a^n$ è non negativo e $\left(a^n\right)^2 = a^{2n}$. Quindi $\sqrt{a^{2n}} = a^n$ per il @lem:surd-unique. Per esempio, $\sqrt{3^4} = 3^2 = 9$ e $\sqrt{x^6} = |x|^3$.

L'ultimo esempio richiede il valore assoluto. Se $x < 0$, allora $x^3 < 0$, e una radice non è mai negativa. Con $|x|$ al posto di $x$ tutto torna: $|x|^6 = x^6$ e $|x|^3 \ge 0$. Quando sappiamo che le lettere indicano numeri positivi, possiamo togliere i valori assoluti.

::: example ex:surd-letters
Siano $x > 0$ e $y > 0$. Allora

(a) $\sqrt{x^3} = \sqrt{x^2 \cdot x} = \sqrt{x^2}\sqrt{x} = x\sqrt{x}$;

(b) $\sqrt{18x^2y^5} = \sqrt{9x^2y^4} \cdot \sqrt{2y} = 3xy^2\sqrt{2y}$;

(c) $\dfrac{\sqrt{12x^5}}{\sqrt{3x}} = \sqrt{\dfrac{12x^5}{3x}} = \sqrt{4x^4} = 2x^2$.
:::

::: pitfall pit:surd-cancel (Possiamo semplificare dentro e fuori una radice?)
No. In $\frac{\sqrt{12}}{3}$ non possiamo semplificare il 3 con il 12, perché 12 sta sotto la radice e 3 no. Per prima cosa porta entrambi i numeri dalla stessa parte del segno di radice: $\frac{\sqrt{12}}{3} = \frac{2\sqrt{3}}{3}$, oppure $\frac{\sqrt{12}}{3} = \frac{\sqrt{12}}{\sqrt{9}} = \sqrt{\frac{4}{3}}$. Entrambi sono corretti, e nessuno dei due dà $\sqrt{4} = 2$.
:::

::: check chk:surd-rules
1. Calcola $\sqrt{2} \cdot \sqrt{32}$, $\sqrt{6} \cdot \sqrt{15} \cdot \sqrt{10}$ e $\dfrac{\sqrt{98}}{\sqrt{2}}$.
2. Scrivi $\sqrt{\dfrac{7}{25}}$ e $\sqrt{0.03}$ con un numero intero sotto la radice.
3. Sia $x > 0$. Semplifica $\sqrt{25x^8}$ e $\sqrt{x^5}$.
4. Perché $\sqrt{-2} \cdot \sqrt{-8} = 4$ non è un uso corretto della regola del prodotto?
:::
