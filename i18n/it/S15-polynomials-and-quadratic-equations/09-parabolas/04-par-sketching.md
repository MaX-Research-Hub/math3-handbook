---
title: Disegnare una parabola
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/04-par-sketching.md
source_hash: "daae1cfd"
translator: agent
reviewed_by: ""
---

Uno schizzo non è un grafico preciso. Mostra la forma e i punti importanti: il vertice, le intersezioni con gli assi e la concavità. Con il @thm:par-vertex possiamo trovare questi punti senza una tabella di valori.

## Un metodo

::: example ex:par-sketch
Disegna uno schizzo di $y = x^2 - 2x - 3$ (@fig:par-sketch).

1. Concavità: $a = 1 > 0$, quindi la parabola ha la concavità rivolta verso l'alto.
2. Vertice: $x = -\frac{-2}{2} = 1$, e $y = 1 - 2 - 3 = -4$. Il vertice è $(1, -4)$ e l'asse è $x = 1$.
3. Intercetta verticale: $(0, -3)$.
4. Intercette orizzontali: $x^2 - 2x - 3 = (x - 3)(x + 1)$, quindi le radici sono $-1$ e $3$. I punti sono $(-1, 0)$ e $(3, 0)$.
5. Punto speculare: l'intercetta verticale $(0, -3)$ si trova a 1 unità a sinistra dell'asse. La sua immagine simmetrica $(2, -3)$ si trova a 1 unità a destra dell'asse e appartiene anche lei al grafico.
6. Traccia una curva liscia a forma di U per questi cinque punti, simmetrica rispetto a $x = 1$.
:::

::: figure fig:par-sketch {fig=s15-par-sketch width=0.7}
Lo schizzo di $y = x^2 - 2x - 3$: il vertice $(1, -4)$, l'asse $x = 1$, le intersezioni $(-1, 0)$, $(3, 0)$ e $(0, -3)$, e il punto simmetrico $(2, -3)$.
:::

Il metodo generale prevede gli stessi passaggi.

1. Trova la concavità dal segno di $a$.
2. Trova il vertice: $h = -\frac{b}{2a}$, e la sua altezza è il valore in $h$. Disegna l'asse $x = h$ come linea tratteggiata.
3. Segna l'intercetta verticale $(0, c)$ e la sua immagine simmetrica $(2h, c)$.
4. Calcola $D$. Se $D \ge 0$, risolvi l'equazione e segna le intercette orizzontali.
5. Se hai meno di cinque punti, aggiungi un punto da una tabella di valori, e la sua immagine simmetrica.
6. Traccia una curva liscia. Vicino al vertice è piatta; lontano dal vertice è ripida.

L'immagine simmetrica di $(0, c)$ è $(2h, c)$, perché l'asse si trova esattamente a metà tra $x = 0$ e $x = 2h$.

::: example ex:par-sketch-surd
Disegna uno schizzo di $y = -\frac12 x^2 + 2x + 1$.

La parabola ha concavità rivolta verso il basso. Il vertice ha $x = -\frac{2}{2 \cdot (-1/2)} = 2$ e $y = -2 + 4 + 1 = 3$. Quindi il vertice è $(2, 3)$. L'intercetta verticale è $(0, 1)$ e la sua immagine simmetrica è $(4, 1)$. Per le intercette orizzontali, moltiplica $-\frac12 x^2 + 2x + 1 = 0$ per $-2$: $x^2 - 4x - 2 = 0$. La formula risolutiva ridotta dà $x = 2 \pm \sqrt{6}$, cioè circa $-0.45$ e $4.45$. Segna questi cinque punti e disegna l'arco.
:::

Per uno schizzo i valori decimali $-0.45$ e $4.45$ sono sufficienti. Nella risposta a una domanda sulle intersezioni con gli assi, dai i valori esatti $2 \pm \sqrt6$.

::: pitfall pit:par-pointed
Una parabola non ha uno spigolo nel vertice. Vicino al vertice la curva è quasi orizzontale. Uno schizzo con una V appuntita nel vertice è il grafico di una funzione diversa.
:::

## L'asse dalle radici

Quando il polinomio è scomposto in fattori, l'asse è più facile da trovare.

::: proposition prop:par-factored-axis (L'asse dalle radici)
Sia $a \ne 0$. L'asse di simmetria di $y = a(x - r)(x - s)$ è la retta $x = \frac{r + s}{2}$, a metà tra le radici.
:::

::: proof
Sviluppa: $a(x - r)(x - s) = ax^2 - a(r + s)x + ars$. Quindi $b = -a(r + s)$ e per il @thm:par-vertex l'asse è
$$ x = -\frac{b}{2a} = \frac{a(r + s)}{2a} = \frac{r + s}{2}. $$
:::

::: example ex:par-factored
Disegna uno schizzo di $y = 2(x + 1)(x - 3)$ (@fig:par-factored).

Le radici sono $-1$ e $3$, quindi l'asse è $x = \frac{-1 + 3}{2} = 1$. L'altezza del vertice è $2(1 + 1)(1 - 3) = -8$. L'intercetta verticale è $2 \cdot 1 \cdot (-3) = -6$ e la sua immagine simmetrica è $(2, -6)$. La parabola ha la concavità rivolta verso l'alto, perché $a = 2 > 0$.
:::

::: figure fig:par-factored {fig=s15-par-factored width=0.7}
La parabola $y = 2(x + 1)(x - 3)$. L'asse $x = 1$ si trova a metà tra le radici $-1$ e $3$.
:::

La @prop:par-factored-axis ha una forma più generale. Due punti di una parabola alla stessa altezza sono immagini simmetriche. Quindi l'asse si trova a metà strada tra loro.

::: proposition prop:par-equal-values (Valori uguali)
Sia $f(x) = ax^2 + bx + c$ con $a \ne 0$ e sia $p \ne q$. Se $f(p) = f(q)$, allora l'asse di simmetria del grafico è $x = \frac{p + q}{2}$.
:::

::: proof
Sottrai: $f(p) - f(q) = a(p^2 - q^2) + b(p - q) = (p - q)\bigl(a(p + q) + b\bigr)$. Questa espressione è uguale a 0 e $p - q \ne 0$, quindi $a(p + q) + b = 0$ per la legge di annullamento del prodotto (@thm:zp-zero-product). Quindi $p + q = -\frac{b}{a}$ e $\frac{p + q}{2} = -\frac{b}{2a}$. Per il @thm:par-vertex questo è l'asse.
:::

::: example ex:par-equal-values
Una parabola $y = ax^2 + bx + c$ passa per $(-2, 5)$ e $(6, 5)$. Il suo asse è quindi $x = \frac{-2 + 6}{2} = 2$. Non conosciamo né $a$, né $b$, né $c$, ma conosciamo l'asse.
:::

::: pitfall pit:par-mid-not-vertex
Il punto medio delle radici dà la coordinata $x$ del vertice. Non dà la sua altezza. Per trovare l'altezza, sostituisci questa $x$ nel polinomio.
:::

::: check chk:par-sketching
1. Disegna uno schizzo di $y = x^2 + 4x$ e $y = -x^2 + 4$. Segna il vertice e tutte le intersezioni.
2. Trova l'immagine simmetrica dell'intercetta verticale per $y = x^2 - 6x + 2$.
3. Trova l'asse e il vertice di $y = -3(x - 2)(x - 6)$.
4. Una parabola passa per $(1, 7)$ e $(9, 7)$. Trova il suo asse.
:::
