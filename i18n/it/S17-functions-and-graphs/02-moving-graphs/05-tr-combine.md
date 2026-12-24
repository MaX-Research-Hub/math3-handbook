---
title: "Diverse trasformazioni insieme"
source: content/S17-functions-and-graphs/02-moving-graphs/05-tr-combine.md
source_hash: "722738b2"
translator: agent
reviewed_by: ""
---

Il grafico di $y = -2(x + 1)^2 + 3$ è una parabola. Possiamo trovare il suo vertice con S15, ma possiamo anche vedere tutto il grafico in una volta. È la parabola $y = x^2$ dopo quattro trasformazioni: una traslazione, una dilatazione, una simmetria e una seconda traslazione. In questa sezione dimostriamo un teorema che copre tutte queste combinazioni e impariamo l'ordine delle trasformazioni.

## Un teorema per tutte le trasformazioni

Tutte le trasformazioni di questo capitolo modificano un punto $(p, q)$ con una regola della forma $x \mapsto$ (numero) $\cdot\, x +$ (numero) su ciascuna coordinata. Il teorema seguente le riunisce.

::: theorem thm:tr-combined (Trasformazioni combinate)
Sia $f$ una funzione, siano $a \ne 0$, $b \ne 0$, $h$ e $k$ numeri, e sia
$$ g(x) = a f\big(b(x - h)\big) + k $$
per ogni $x$ tale che $b(x - h)$ appartiene al dominio di $f$. Allora un punto $(p, q)$ appartiene al grafico di $f$ esattamente quando il punto
$$ \left(\frac{p}{b} + h, \ aq + k\right) $$
appartiene al grafico di $g$.
:::

::: proof
Sia $(p, q)$ un punto del grafico di $f$, quindi $p$ appartiene al dominio di $f$ e $q = f(p)$. Poniamo $x = \frac{p}{b} + h$. Allora $b(x - h) = b \cdot \frac{p}{b} = p$, che appartiene al dominio di $f$. Quindi $x$ appartiene al dominio di $g$, e $g(x) = a f(p) + k = aq + k$.

Ora sia $(c, r)$ un punto del grafico di $g$. Poniamo $p = b(c - h)$. Allora $p$ appartiene al dominio di $f$. Poniamo $q = f(p)$. Allora $r = g(c) = a f(p) + k = aq + k$, e $\frac{p}{b} + h = (c - h) + h = c$. Quindi $(c, r)$ è il punto $\left(\frac{p}{b} + h, aq + k\right)$ per un punto $(p, q)$ del grafico di $f$.
:::

I teoremi precedenti sono casi particolari. La traslazione verticale ha $a = b = 1$ e $h = 0$. La traslazione orizzontale ha $a = b = 1$ e $k = 0$. Le dilatazioni hanno $h = k = 0$, e le simmetrie hanno $a = -1$ oppure $b = -1$.

## L'ordine delle trasformazioni

Il teorema dà anche l'ordine. La nuova prima coordinata $\frac{p}{b} + h$ si ottiene da $p$ in due passi: prima si divide per $b$, poi si aggiunge $h$. La nuova seconda coordinata $aq + k$ si ottiene da $q$ in due passi: prima si moltiplica per $a$, poi si aggiunge $k$. Quindi in ogni direzione la dilatazione, con la sua simmetria quando il fattore è negativo, viene prima della traslazione. Le trasformazioni orizzontali e quelle verticali agiscono su coordinate diverse, quindi non interferiscono tra loro.

::: example ex:tr-parabola-steps
Disegna $y = -2(x + 1)^2 + 3$. Qui $f(x) = x^2$, $a = -2$, $b = 1$, $h = -1$ e $k = 3$. Il punto $(p, q)$ va in $(p - 1, -2q + 3)$. La @fig:tr-steps mostra i passi.

(a) Trasla la parabola di 1 verso sinistra: $y = (x + 1)^2$. Il vertice va in $(-1, 0)$.

(b) Portala al doppio dell'altezza: $y = 2(x + 1)^2$.

(c) Riflettila rispetto all'asse $x$: $y = -2(x + 1)^2$.

(d) Trasla di 3 verso l'alto: $y = -2(x + 1)^2 + 3$. Il vertice è $(-1, 3)$.

I punti $(0, 0)$, $(1, 1)$ e $(-1, 1)$ vanno in $(-1, 3)$, $(0, 1)$ e $(-2, 1)$. La parabola è rivolta verso il basso e la sua immagine è $(-\infty, 3]$.
:::

::: figure fig:tr-steps {fig=s17-tr-steps width=1}
Da $y = x^2$ a $y = -2(x + 1)^2 + 3$ in quattro passi. In ogni pannello la curva tratteggiata è il risultato del passo. (a) 1 verso sinistra. (b) Dilatazione di 2. (c) Simmetria rispetto all'asse $x$. (d) 3 verso l'alto.
:::

## L'argomento deve avere la forma b(x - h)

Per leggere $h$ da una formula, scrivi l'argomento di $f$ come $b(x - h)$. Prima raccogli il fattore $b$.

::: example ex:tr-root-steps
Disegna $y = \sqrt{4 - 2x}$ e trova il suo dominio. Scrivi $4 - 2x = -2(x - 2)$. Quindi $f(x) = \sqrt x$, $a = 1$, $b = -2$, $h = 2$ e $k = 0$. Il punto $(p, q)$ va in $\left(-\frac{p}{2} + 2, q\right)$. La @fig:tr-root mostra i passi.

(a) Comprimi il grafico di $\sqrt x$ alla metà della sua larghezza: $y = \sqrt{2x}$.

(b) Riflettilo rispetto all'asse $y$: $y = \sqrt{-2x}$.

(c) Trasla di 2 verso destra: $y = \sqrt{-2(x - 2)} = \sqrt{4 - 2x}$.

L'estremo $(0, 0)$ va in $(2, 0)$. Il punto $(4, 2)$ va in $(0, 2)$, e infatti $\sqrt{4 - 0} = 2$. Il dominio di $\sqrt x$ è $p \ge 0$, quindi il dominio di $g$ è l'insieme dei numeri $2 - \frac{p}{2}$ con $p \ge 0$, cioè $(-\infty, 2]$. Questo è coerente con la condizione $4 - 2x \ge 0$. L'immagine è $[0, \infty)$.
:::

::: figure fig:tr-root {fig=s17-tr-root width=1}
Da $y = \sqrt x$ a $y = \sqrt{4 - 2x}$ in tre passi. In ogni pannello la curva tratteggiata è il risultato del passo. (a) Compressione alla metà della larghezza. (b) Simmetria rispetto all'asse $y$. (c) 2 verso destra. L'estremo si sposta da $(0, 0)$ a $(2, 0)$.
:::

::: pitfall pit:tr-factor-first (Raccogli prima il fattore)
Il grafico di $f(2x - 6)$ non è il grafico di $f(2x)$ traslato di 6 verso destra. Scrivi $2x - 6 = 2(x - 3)$. Quindi $h = 3$, e il grafico è quello di $f(2x)$ traslato di 3 verso destra. Per $f(x) = x^2$, il vertice di $(2x - 6)^2$ è in $x = 3$, dove $2x - 6 = 0$.
:::

::: pitfall pit:tr-order (Trasformazioni dell'argomento nell'ordine sbagliato)
Le trasformazioni dell'argomento non danno sempre lo stesso risultato se se ne cambia l'ordine. Rifletti il grafico di $\sqrt x$ rispetto all'asse $y$, e poi traslalo di 2 verso destra. La simmetria sostituisce $x$ con $-x$ e dà $\sqrt{-x}$. La traslazione sostituisce $x$ con $x - 2$ e dà $\sqrt{-(x - 2)} = \sqrt{2 - x}$, con dominio $(-\infty, 2]$. Nell'altro ordine si ottiene $\sqrt{x - 2}$ e poi $\sqrt{-x - 2}$, con dominio $(-\infty, -2]$. Ogni trasformazione sostituisce $x$ nella formula corrente e non modifica le altre parti.
:::

## Tutte le parabole sono un'unica parabola

Il teorema mostra che tutte le parabole hanno una sola forma, con scale diverse.

::: proposition prop:tr-all-parabolas (Un'unica forma per tutte le parabole)
Sia $a \ne 0$. Il grafico di $y = ax^2 + bx + c$ è l'immagine del grafico di $y = x^2$ mediante una dilatazione verticale di fattore $|a|$, una simmetria rispetto all'asse $x$ quando $a < 0$, e due traslazioni.
:::

::: proof
Con il completamento del quadrato di S15, $ax^2 + bx + c = a(x - h)^2 + k$ con $h = -\frac{b}{2a}$ e $k = c - \frac{b^2}{4a}$. Applica il @thm:tr-combined con $f(x) = x^2$, il fattore $a$, il fattore 1 sull'argomento, e le traslazioni $h$ e $k$. Un fattore $a < 0$ è la dilatazione di fattore $|a|$ unita alla simmetria rispetto all'asse $x$.
:::

::: example ex:tr-fraction-moved
Nell'@ex:dom-range-fraction abbiamo trovato che $\frac{x + 1}{x - 2}$ non assume mai il valore 1. Ora vediamo perché. Scrivi $x + 1 = (x - 2) + 3$. Allora
$$ \frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}. $$
Questa espressione ha la forma $a f(x - h) + k$ con $f(x) = \frac1x$, $a = 3$, $h = 2$ e $k = 1$. La funzione $\frac1x$ non assume mai il valore 0, quindi $\frac{3}{x - 2}$ non assume mai 0 e la somma non assume mai 1. Il grafico è quello di $\frac1x$ dilatato a tre volte la sua altezza, traslato di 2 verso destra e di 1 verso l'alto.
:::

::: check chk:tr-combine
1. Il punto $(2, 4)$ appartiene al grafico di $f$. Quale punto appartiene al grafico di $y = 3f(x - 1) - 2$, e quale al grafico di $y = -f(2x) + 1$?
2. Descrivi il grafico di $y = \frac12 (x - 4)^2 - 1$ come trasformazioni del grafico di $y = x^2$. Indica il vertice e l'immagine.
3. Trova $h$ per il grafico di $y = \sqrt{3x + 6}$, scritto come $\sqrt{3(x - h)}$. Trova il dominio.
4. Il grafico di $y = x^2$ viene traslato di 2 verso sinistra, poi riflettuto rispetto all'asse $y$. Scrivi la formula. È la stessa della formula nell'altro ordine?
:::
