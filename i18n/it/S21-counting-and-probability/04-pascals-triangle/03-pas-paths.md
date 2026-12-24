---
title: "Cammini su un reticolo"
source: content/S21-counting-and-probability/04-pascals-triangle/03-pas-paths.md
source_hash: "f594664b"
translator: agent
reviewed_by: ""
---

Le strade di una città formano una griglia quadrata. Mia cammina dall'angolo $(0, 0)$ all'angolo $(4, 3)$, che si trova 4 isolati a est e 3 isolati a nord. Perché la strada sia la più breve, ogni isolato va percorso verso est o verso nord. Quanti cammini diversi esistono?

Disegniamo la griglia nel piano con i punti $(x, y)$ che hanno coordinate intere. Un passo a destra aggiunge 1 a $x$, e un passo in alto aggiunge 1 a $y$.

::: definition def:pas-path (Cammino su reticolo)
Un **cammino su reticolo** è un cammino sulla griglia da un punto a un altro punto in cui ogni passo va di un'unità a destra o di un'unità in alto. Scriviamo R (dall'inglese *right*) per un passo a destra e U (da *up*) per un passo in alto.
:::

Quindi un cammino su reticolo è una stringa di lettere R e U. Il cammino RRURUUR percorre 2 isolati a destra, 1 isolato in alto, 1 isolato a destra, 2 isolati in alto e 1 isolato a destra. Finisce in $(4, 3)$.

::: theorem thm:pas-paths (Il numero di cammini su reticolo)
Siano $a$ e $b$ numeri interi con $a, b \ge 0$. Il numero di cammini su reticolo da $(0, 0)$ a $(a, b)$ è
$$ \binom{a + b}{a} = \frac{(a + b)!}{a! \, b!}. $$
:::

::: proof
Un cammino su reticolo da $(0, 0)$ ad $(a, b)$ ha esattamente $a$ passi R ed esattamente $b$ passi U, quindi ha $a + b$ passi. La sua stringa ha $a + b$ lettere, di cui $a$ lettere R. Cammini diversi hanno stringhe diverse, e ogni stringa di questo tipo determina un cammino che finisce in $(a, b)$. Quindi i cammini corrispondono alle stringhe.

Una stringa di $a + b$ lettere con $a$ lettere R è determinata dalle posizioni delle lettere R. Queste posizioni formano un sottoinsieme di $a$ elementi dell'insieme delle $a + b$ posizioni, quindi ci sono $\binom{a + b}{a}$ stringhe. La formula segue dal @thm:cmb-formula, e anche dal @thm:pmn-repeats.
:::

Per Mia, $a = 4$ e $b = 3$, quindi ci sono $\binom{7}{4} = 35$ cammini.

## La griglia e il triangolo

C'è un secondo modo di contare i cammini, con un numero in ogni punto. Consideriamo l'ultimo passo di un cammino verso il punto $(x, y)$, con $x, y \ge 1$. Se l'ultimo passo è R, il cammino proviene da $(x - 1, y)$. Se l'ultimo passo è U, il cammino proviene da $(x, y - 1)$. Quindi, per il principio di addizione,
$$ \text{(cammini verso } (x, y)) = \text{(cammini verso } (x - 1, y)) + \text{(cammini verso } (x, y - 1)). $$
Sui due bordi $x = 0$ e $y = 0$ c'è un solo cammino verso ogni punto. La @fig:pas-paths mostra i numeri per la griglia di Mia.

::: figure fig:pas-paths {fig=s21-pas-paths width=0.6}
Il numero di cammini su reticolo da $(0, 0)$ a ogni punto della griglia. Ogni numero è la somma del numero alla sua sinistra e del numero che gli sta sotto. Il cammino RRURUUR è in colore.
:::

Con $n = x + y$ e $k = x$, questa somma è la regola di Tartaglia: $\binom{x + y}{x} = \binom{x + y - 1}{x - 1} + \binom{x + y - 1}{x}$. I numeri su ogni diagonale $x + y = n$ della griglia sono la riga $n$ del triangolo di Tartaglia. Quindi la griglia è il triangolo ruotato di $45^\circ$.

::: example ex:pas-through (Passare per un incrocio)
Quanti cammini di Mia passano per l'incrocio $(2, 2)$? Un cammino che passa per $(2, 2)$ ha due parti. Da $(0, 0)$ a $(2, 2)$ ci sono $\binom{4}{2} = 6$ cammini. Da $(2, 2)$ a $(4, 3)$ il cammino richiede 2 passi R e 1 passo U, quindi ci sono $\binom{3}{2} = 3$ cammini. Per il principio di moltiplicazione ci sono $6 \cdot 3 = 18$ cammini che passano per $(2, 2)$. Gli altri $35 - 18 = 17$ cammini non passano per $(2, 2)$.
:::

Il numero di cammini su reticolo da un punto $(p, q)$ a un punto $(p + a, q + b)$ è ancora $\binom{a + b}{a}$, perché contano solo i numeri di passi R e U.

::: example ex:pas-blocked (Una strada chiusa)
L'isolato da $(1, 1)$ a $(2, 1)$ è chiuso. Quanti cammini da $(0, 0)$ a $(3, 2)$ non lo usano? In tutto i cammini sono $\binom{5}{3} = 10$. Un cammino che usa l'isolato va da $(0, 0)$ a $(1, 1)$ in 2 modi, e da $(2, 1)$ a $(3, 2)$ in 2 modi. Quindi $2 \cdot 2 = 4$ cammini usano l'isolato chiuso, e $10 - 4 = 6$ non lo usano.
:::

::: pitfall pit:pas-not-power (Non è $2^{a + b}$)
Ogni passo è R o U, e un cammino verso $(a, b)$ ha $a + b$ passi. Ma il numero di cammini non è $2^{a + b}$. Le stringhe di $a + b$ lettere R e U sono $2^{a + b}$, e la maggior parte non ha esattamente $a$ lettere R. Per $(2, 2)$ ci sono $2^4 = 16$ stringhe ma solo $\binom{4}{2} = 6$ cammini.
:::

::: check chk:pas-paths
1. Quanti cammini su reticolo vanno da $(0, 0)$ a $(3, 3)$?
2. Disegna il cammino URRURRU. Dove finisce?
3. Quanti cammini su reticolo vanno da $(0, 0)$ a $(5, 2)$? Trova il numero in due modi: con il @thm:pas-paths, e con i numeri nei punti della griglia.
4. Quanti cammini su reticolo da $(0, 0)$ a $(4, 4)$ passano per $(1, 3)$?
:::
