---
title: Il prodotto ruota e dilata
source: content/S23-vectors-and-complex-numbers/08-polar-form/03-multiplication.md
source_hash: "16be31a5"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 abbiamo moltiplicato $a + bi$ e $c + di$ con la regola $i^2 = -1$. Il risultato $(ac - bd) + (ad + bc)i$ non fa vedere niente di geometrico. In forma trigonometrica il prodotto diventa semplice.

::: theorem thm:polar-product (Il prodotto in forma trigonometrica)
Siano $z = r(\cos\alpha + i\sin\alpha)$ e $w = s(\cos\beta + i\sin\beta)$. Allora
$$ zw = rs\big(\cos(\alpha + \beta) + i\sin(\alpha + \beta)\big). $$ {#eq:polar-product}
:::

Idea della dimostrazione: svolgere il prodotto e riconoscere nella parte reale e in quella immaginaria le due formule di addizione (@eq:polar-addition).

::: proof
Per la regola del prodotto,
$$ zw = rs\big[(\cos\alpha\cos\beta - \sin\alpha\sin\beta) + i(\sin\alpha\cos\beta + \cos\alpha\sin\beta)\big]. $$
Per l'@eq:polar-addition, la parte reale tra parentesi è $\cos(\alpha + \beta)$ e la parte immaginaria è $\sin(\alpha + \beta)$.
:::

::: lean thm:polar-product
:::

Quindi, per moltiplicare due numeri complessi, si moltiplicano i moduli e si sommano gli argomenti. Poiché $rs > 0$, l'@eq:polar-product è una forma trigonometrica di $zw$, da cui ricaviamo due fatti.

::: corollary cor:polar-mod-arg (Modulo e argomento di un prodotto)
Per i numeri complessi $z \ne 0$ e $w \ne 0$:

1. $|zw| = |z|\,|w|$;
2. se $\alpha$ è un argomento di $z$ e $\beta$ è un argomento di $w$, allora $\alpha + \beta$ è un argomento di $zw$.
:::

::: lean cor:polar-mod-arg
:::

Il primo fatto vale anche per $z = 0$ oppure $w = 0$, poiché entrambi i membri sono allora $0$.

## La rappresentazione geometrica

Fissiamo $w = s(\cos\beta + i\sin\beta)$ e moltiplichiamo ogni numero complesso $z$ per $w$. Il modulo di $z$ viene moltiplicato per $s$ e l'argomento aumenta di $\beta$. Quindi la moltiplicazione per $w$ ruota il piano attorno a $0$ dell'angolo $\beta$ e dilata ogni distanza da $0$ del fattore $s = |w|$ (@fig:polar-product).

::: figure fig:polar-product {fig=s23-polar-product width=0.95}
Moltiplicazione per $w = 1 + \sqrt{3}\,i$, con $|w| = 2$ e $\arg w = \pi/3$, applicata a $z = 1 + i$. (a) I due numeri. (b) Ruota $z$ attorno a $0$ di $\pi/3$. (c) Dilata il risultato di $2$. Il punto finale è $zw = (1 - \sqrt{3}) + (1 + \sqrt{3})i$.
:::

::: example ex:polar-product
Siano $z = 1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ e $w = 1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$. Per il @thm:polar-product,
$$ zw = 2\sqrt{2}\left(\cos\frac{7\pi}{12} + i\sin\frac{7\pi}{12}\right). $$
Svolgendo il prodotto, $zw = 1 + \sqrt{3}\,i + i - \sqrt{3} = (1 - \sqrt{3}) + (1 + \sqrt{3})i$. Confrontiamo le parti reali: $2\sqrt{2}\cos\frac{7\pi}{12} = 1 - \sqrt{3}$. Abbiamo così trovato il valore esatto $\cos 105^\circ = \frac{1 - \sqrt{3}}{2\sqrt{2}} = \frac{\sqrt{2} - \sqrt{6}}{4}$.
:::

Il numero $i = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2}$ ha modulo $1$. Quindi la moltiplicazione per $i$ è un quarto di giro attorno a $0$, senza dilatazione (@fig:polar-times-i). In componenti, $i(a + bi) = -b + ai$. È la rotazione che manda $(a, b)$ in $(-b, a)$ della @sec:angle del Capitolo 3. Analogamente, la moltiplicazione per $-1$ è un mezzo giro, e quella per $-i$ è un quarto di giro in senso orario.

::: figure fig:polar-times-i {fig=s23-polar-times-i width=0.5}
La moltiplicazione per $i$ è un quarto di giro: $z = 3 + i$, $iz = -1 + 3i$, $i^2 z = -3 - i$ e $i^3 z = 1 - 3i$. Quattro quarti di giro danno $i^4 z = z$.
:::

La moltiplicazione per un numero reale positivo $s$ dà solo una dilatazione, poiché $\arg s = 0$. La moltiplicazione per un numero di modulo $1$ dà solo una rotazione.

::: remark rem:polar-similar
La moltiplicazione per $z$ manda $0$ in $0$, $1$ in $z$ e $w$ in $zw$. Poiché ruota e dilata l'intero piano, il triangolo di vertici $0$, $1$, $w$ e il triangolo di vertici $0$, $z$, $zw$ sono simili (@fig:polar-similar-triangles). Se ne ricava una costruzione del prodotto con riga e compasso: sul lato da $0$ a $z$ si costruisce un triangolo simile al triangolo $0$, $1$, $w$.
:::

::: figure fig:polar-similar-triangles {fig=s23-polar-similar-triangles width=0.45}
Il triangolo $0$, $1$, $w$ con $w = 1 + i$ e la sua immagine $0$, $z$, $zw$ mediante la moltiplicazione per $z = 2 + i$. Ogni lato ruota di un angolo $\theta = \arg z$ e si allunga del fattore $|z| = \sqrt{5}$.
:::

## Quozienti

La divisione è moltiplicazione per un inverso, quindi divide i moduli e sottrae gli argomenti.

::: proposition prop:polar-quotient (Il quoziente in forma trigonometrica)
Siano $z = r(\cos\alpha + i\sin\alpha)$ e $w = s(\cos\beta + i\sin\beta)$. Allora
$$ \frac{1}{w} = \frac{1}{s}\big(\cos(-\beta) + i\sin(-\beta)\big) \quad\text{e}\quad \frac{z}{w} = \frac{r}{s}\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big). $$
:::

::: proof
Per il @thm:polar-product, $w$ moltiplicato per il primo secondo membro dà $s \cdot \frac{1}{s}(\cos 0 + i\sin 0) = 1$. Quindi il primo secondo membro è $1/w$. Allora $z/w = z \cdot (1/w)$ e il @thm:polar-product dà la seconda formula.
:::

::: lean prop:polar-quotient
:::

Per esempio, $\dfrac{1 + \sqrt{3}\,i}{1 + i} = \dfrac{2}{\sqrt{2}}\left(\cos\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right) + i\sin\left(\dfrac{\pi}{3} - \dfrac{\pi}{4}\right)\right) = \sqrt{2}\left(\cos\dfrac{\pi}{12} + i\sin\dfrac{\pi}{12}\right)$.

## L'argomento principale di un prodotto

Il @cor:polar-mod-arg afferma che $\arg z + \arg w$ è un argomento di $zw$. Non afferma che sia l'argomento principale.

::: remark rem:polar-arg-product
Sia $z = w = -1 + i$. Allora $\arg z + \arg w = 3\pi/4 + 3\pi/4 = 3\pi/2$, che è maggiore di $\pi$. Il prodotto è $zw = (-1 + i)^2 = -2i$ e $\arg(zw) = -\pi/2$ (@fig:polar-arg-sum). I due angoli differiscono di $2\pi$. La regola corretta è
$$ \arg(zw) = \arg z + \arg w + 2\pi k, $$
dove l'intero $k$ vale $-1$, $0$ oppure $1$, scelto in modo che il secondo membro appartenga a $(-\pi, \pi]$. La somma $\arg z + \arg w$ sta tra $-2\pi$ e $2\pi$, quindi uno di questi tre valori di $k$ funziona sempre.
:::

::: figure fig:polar-arg-sum {fig=s23-polar-arg-sum width=0.45}
Per $z = w = -1 + i$ la somma degli argomenti principali è $3\pi/2$, mentre il prodotto $zw = -2i$ ha $\arg(zw) = -\pi/2$. I due angoli danno la stessa semiretta.
:::

In Mathlib, la libreria di Lean, lo stesso fatto è enunciato per angoli presi modulo $2\pi$: l'argomento di un prodotto è la somma degli argomenti come angolo, ma non come numero reale.

::: check chk:polar-product
1. Calcola $2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) \cdot 3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$.
2. Senza svolgere il prodotto, trova $|(3 + 4i)(5 - 12i)|$.
3. Descrivi la moltiplicazione per $-2$ e per $3i$ come rotazione e dilatazione.
4. Sia $z = w = -i$. Trova $\arg z + \arg w$ e $\arg(zw)$.
:::
