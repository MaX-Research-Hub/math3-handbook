---
title: La norma e la distanza
source: content/N2-multivariable-calculus/01-rn/02-rn-norm.md
source_hash: "fa8c4907"
translator: agent
reviewed_by: ""
---

Quanto dista il punto $(4, 6)$ dal punto $(1, 2)$ del piano? Il vettore che li congiunge è $(3, 4)$ e per il teorema di Pitagora la distanza è $\sqrt{3^2 + 4^2} = 5$. Nello spazio, applicando due volte Pitagora si ottiene la lunghezza $\sqrt{a^2 + b^2 + c^2}$ della diagonale di un parallelepipedo con spigoli $a$, $b$ e $c$. In $\mathbb{R}^n$ non abbiamo un disegno, quindi prendiamo la stessa formula come definizione.

::: definition def:euclidean-norm (Norma euclidea)
La **norma euclidea** di un vettore $\mathbf{x}$ in $\mathbb{R}^n$ è il numero
$$ \lVert \mathbf{x} \rVert = \sqrt{\mathbf{x} \cdot \mathbf{x}} = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2} . $$
:::

::: lean def:euclidean-norm
:::

Questa è la lunghezza di A1 (@def:length) sotto un secondo nome. Usiamo la parola «norma» perché la @sec:rn-other-norms incontra altre norme, e la norma euclidea è quella che deriva dal prodotto scalare. Per $n = 1$ è $\sqrt{x^2} = |x|$, il valore assoluto di N1. Per la @prop:length-rules, $\lVert \mathbf{x} \rVert \ge 0$ con uguaglianza solo per $\mathbf{x} = \mathbf{0}$, e $\lVert c\mathbf{x} \rVert = |c| \, \lVert \mathbf{x} \rVert$ per ogni numero $c$.

## La disuguaglianza di Cauchy-Schwarz

A1 ha dimostrato la disuguaglianza $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ con una proiezione (@thm:cauchy-schwarz). La @fig:rn-cauchy-schwarz richiama il disegno. Scritta in coordinate, è una disuguaglianza tra somme di numeri, e ammette una dimostrazione che usa solo la disuguaglianza $2ab \le a^2 + b^2$ per i numeri reali. Questa disuguaglianza vale perché $a^2 + b^2 - 2ab = (a - b)^2 \ge 0$.

::: figure fig:rn-cauchy-schwarz {fig=n2-cauchy-schwarz width=0.7}
La proiezione di $\mathbf{y}$ sulla retta di $\mathbf{x}$ è il vettore $\mathbf{p}$, di lunghezza $|\mathbf{x} \cdot \mathbf{y}| / \lVert \mathbf{x} \rVert$. I vettori $\mathbf{p}$ e $\mathbf{y} - \mathbf{p}$ formano un angolo retto, quindi $\mathbf{p}$ non è più lungo di $\mathbf{y}$. Questa è la disuguaglianza di Cauchy-Schwarz, con uguaglianza quando $\mathbf{y}$ sta sulla retta.
:::

::: proposition prop:rn-cauchy-schwarz-sums (Disuguaglianza di Cauchy-Schwarz per le somme)
Siano $x_1, \dots, x_n$ e $y_1, \dots, y_n$ numeri reali. Allora
$$ \Big| \sum_{i=1}^{n} x_i y_i \Big| \le \sum_{i=1}^{n} |x_i y_i| \le \Big( \sum_{i=1}^{n} x_i^2 \Big)^{1/2} \Big( \sum_{i=1}^{n} y_i^2 \Big)^{1/2} . $$ {#eq:rn-cauchy-schwarz}
In forma vettoriale, $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ per ogni $\mathbf{x}$ e $\mathbf{y}$ in $\mathbb{R}^n$.
:::

::: proof
La prima disuguaglianza è la disuguaglianza triangolare di N1 (@thm:reals-triangle), applicata $n - 1$ volte. Per la seconda, se $\mathbf{x} = \mathbf{0}$ oppure $\mathbf{y} = \mathbf{0}$ entrambi i membri valgono 0. Altrimenti poniamo $\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$ e $\mathbf{v} = \mathbf{y} / \lVert \mathbf{y} \rVert$, così che $\sum u_i^2 = \sum v_i^2 = 1$. Dalla disuguaglianza $2ab \le a^2 + b^2$ con $a = |u_i|$ e $b = |v_i|$,
$$ \sum_{i=1}^{n} |u_i v_i| \le \sum_{i=1}^{n} \frac{u_i^2 + v_i^2}{2} = \frac{1 + 1}{2} = 1 . $$
Poiché $|x_i y_i| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert \, |u_i v_i|$, moltiplicando per $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ si ottiene la seconda disuguaglianza.
:::

::: lean prop:rn-cauchy-schwarz-sums
:::

La dimostrazione mostra anche quando vale l'uguaglianza. Il passo $2|u_i||v_i| \le u_i^2 + v_i^2$ è un'uguaglianza solo quando $|u_i| = |v_i|$, e la prima disuguaglianza è un'uguaglianza solo quando tutti i prodotti $x_i y_i$ hanno lo stesso segno. Insieme, $|\mathbf{x} \cdot \mathbf{y}| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ vale per vettori non nulli solo quando $\mathbf{u} = \mathbf{v}$ oppure $\mathbf{u} = -\mathbf{v}$, cioè quando $\mathbf{y}$ è un multiplo di $\mathbf{x}$. Questo è coerente con A1.

Per la disuguaglianza, il quoziente $\mathbf{x} \cdot \mathbf{y} / (\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert)$ sta tra $-1$ e $1$ per vettori non nulli, e l'angolo di A1 (@def:angle) esiste in ogni $\mathbb{R}^n$. Come in A1, la disuguaglianza triangolare ne segue (@thm:triangle-inequality):
$$ \lVert \mathbf{x} + \mathbf{y} \rVert^2 = \lVert \mathbf{x} \rVert^2 + 2\, \mathbf{x} \cdot \mathbf{y} + \lVert \mathbf{y} \rVert^2 \le \lVert \mathbf{x} \rVert^2 + 2 \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert + \lVert \mathbf{y} \rVert^2 = \big( \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert \big)^2 , $$
quindi $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$.

::: example ex:rn-cauchy-schwarz-uses (Due usi della disuguaglianza di Cauchy-Schwarz)
1. Per numeri positivi $a_1, \dots, a_n$, poniamo $x_i = \sqrt{a_i}$ e $y_i = 1/\sqrt{a_i}$. Allora $\sum x_i y_i = n$, e l'@eq:rn-cauchy-schwarz dà $n^2 \le (a_1 + \dots + a_n)(1/a_1 + \dots + 1/a_n)$. Per $n = 2$, $a_1 = 1$ e $a_2 = 4$ dice che $4 \le 5 \cdot \tfrac54$.
2. Con $y_i = 1$ per ogni $i$, si ottiene $|x_1 + \dots + x_n| \le \sqrt n \, \lVert \mathbf{x} \rVert$. Quindi la media di $n$ numeri è al più la radice quadrata della media dei loro quadrati.
:::

## La distanza

::: definition def:distance-rn (Distanza in $\mathbb{R}^n$)
La **distanza** tra due punti $\mathbf{x}$ e $\mathbf{y}$ di $\mathbb{R}^n$ è il numero
$$ d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert = \sqrt{(x_1 - y_1)^2 + \dots + (x_n - y_n)^2} . $$
:::

::: lean def:distance-rn
:::

Per $n = 1$ è $|x - y|$, la distanza di N1. Per i punti $(1, 2, 3, 4)$ e $(2, 0, 3, 6)$ di $\mathbb{R}^4$ la distanza è $\sqrt{1 + 4 + 0 + 4} = 3$.

::: proposition prop:rn-distance-rules (Proprietà della distanza)
Per tutti i punti $\mathbf{x}$, $\mathbf{y}$ e $\mathbf{z}$ di $\mathbb{R}^n$:

1. $d(\mathbf{x}, \mathbf{y}) \ge 0$, e $d(\mathbf{x}, \mathbf{y}) = 0$ solo quando $\mathbf{x} = \mathbf{y}$;
2. $d(\mathbf{x}, \mathbf{y}) = d(\mathbf{y}, \mathbf{x})$;
3. $d(\mathbf{x}, \mathbf{z}) \le d(\mathbf{x}, \mathbf{y}) + d(\mathbf{y}, \mathbf{z})$.
:::

::: proof
I punti 1 e 2 seguono dalle proprietà della norma, con $\lVert -\mathbf{v} \rVert = \lVert \mathbf{v} \rVert$. Per il punto 3, applichiamo la disuguaglianza triangolare a $\mathbf{x} - \mathbf{z} = (\mathbf{x} - \mathbf{y}) + (\mathbf{y} - \mathbf{z})$.
:::

::: lean prop:rn-distance-rules
:::

Il punto 3 si chiama anch'esso disuguaglianza triangolare: un passaggio per $\mathbf{y}$ non è mai più breve della strada diretta. Una funzione sulle coppie di punti con le tre proprietà della @prop:rn-distance-rules è una [metrica]{.idx}. I volumi successivi studiano gli spazi con una metrica, e gran parte del Capitolo 2 vale in ciascuno di essi.

La distanza controlla le coordinate. Poiché $\lVert \mathbf{x} \rVert^2$ è una somma di quadrati che contiene $x_i^2$,
$$ |x_i - y_i| \le d(\mathbf{x}, \mathbf{y}) \quad \text{per ogni } i . $$ {#eq:rn-coordinate-bound}
Quindi se due punti sono vicini, ogni coppia di coordinate è vicina. Vale anche il viceversa: se $|x_i - y_i| \le \delta$ per ogni $i$, allora $d(\mathbf{x}, \mathbf{y}) \le \sqrt{n\delta^2} = \sqrt n \, \delta$. Nella @sec:rn-other-norms queste due proprietà diventano disuguaglianze tra norme.

::: pitfall
La norma non è la somma dei valori assoluti delle coordinate. Per $\mathbf{x} = (3, 4)$, $\lVert \mathbf{x} \rVert = 5$, mentre $|3| + |4| = 7$. Allo stesso modo $\lVert \mathbf{x} + \mathbf{y} \rVert$ è in generale più piccola di $\lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$: per $\mathbf{x} = (1, 0)$ e $\mathbf{y} = (0, 1)$ i due membri sono $\sqrt 2$ e $2$.
:::

::: check chk:rn-norm
1. Calcola $\lVert (1, -2, 2, 4) \rVert$ e la distanza tra $(1, 1, 1)$ e $(3, -1, 0)$.
2. Verifica la disuguaglianza di Cauchy-Schwarz per $\mathbf{x} = (1, 2, 3)$ e $\mathbf{y} = (4, 5, 6)$, e trova i vettori $\mathbf{y}$ per cui vale l'uguaglianza con questo $\mathbf{x}$.
3. Trova tutti i punti $\mathbf{x}$ di $\mathbb{R}^2$ tali che $d(\mathbf{x}, (0, 0)) = d(\mathbf{x}, (2, 0))$.
:::
