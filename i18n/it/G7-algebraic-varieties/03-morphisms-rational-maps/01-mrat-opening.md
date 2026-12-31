---
title: Punti razionali di una circonferenza
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/01-mrat-opening.md
source_hash: "4482f73c"
translator: agent
reviewed_by: ""
---

## Un punto dà tutti gli altri

Sia $\operatorname{char} k \ne 2$ e sia $C$ la circonferenza $x^2 + y^2 = 1$. Il punto $P = (-1, 0)$ appartiene a $C$. Una retta per $P$ con pendenza $t$ è $y = t(x + 1)$. In un punto comune con $C$ si ha
$$ 0 = x^2 + t^2(x + 1)^2 - 1 = (x + 1)\bigl( (1 + t^2)x - (1 - t^2) \bigr) . $$
Il primo fattore dà $P$. Se $t^2 \ne -1$, il secondo fattore dà un altro punto:
$$ (x, y) = \left( \frac{1 - t^2}{1 + t^2} , \ \frac{2t}{1 + t^2} \right) , \qquad t = \frac{y}{x + 1} . $$ {#eq:mrat-circle}
Le due formule sono inverse l'una dell'altra. Per il primo punto $x + 1 = \frac{2}{1 + t^2}$, quindi $\frac{y}{x + 1} = t$. Viceversa, ogni punto di $C$ eccetto $P$ è il secondo punto sulla sua retta per $P$. Tutte e due le formule usano solo le operazioni di un campo. Così un $t$ razionale dà un punto razionale, e ogni punto razionale di $C$ eccetto $P$ viene da un $t$ razionale.

::: example ex:mrat-triples (Triangoli rettangoli a lati interi)
Per $t = m/n$ il punto è $\left( \frac{n^2 - m^2}{n^2 + m^2}, \frac{2mn}{n^2 + m^2} \right)$. Togliendo il denominatore ottieni $(n^2 - m^2)^2 + (2mn)^2 = (n^2 + m^2)^2$. I valori $t = \tfrac12$ e $t = \tfrac23$ danno le terne $(3, 4, 5)$ e $(5, 12, 13)$.
:::

## Un'applicazione con due formule

Qual è il valore di $t$ in $P$ stesso? La formula $y/(x + 1)$ dà $0/0$. L'equazione della circonferenza aiuta. Dice $y \cdot y = (1 - x)(x + 1)$, quindi per punti con $y \ne 0$
$$ \frac{y}{x + 1} = \frac{1 - x}{y} . $$ {#eq:mrat-two-formulas}
In $P$ la nuova formula è $2/0$. Questo non è un elemento di $k$, ma è un punto della retta proiettiva. Scrivi la pendenza come punto di $\mathbb{P}^1$ in coordinate omogenee. Allora
$$ \varphi(x, y) = [x + 1 : y] = [y : 1 - x] . $$ {#eq:mrat-circle-map}
In ogni punto di $C$ almeno una delle due espressioni non è $[0 : 0]$, e quando tutte e due hanno senso coincidono. Quindi $\varphi$ è definita su tutta $C$, e $\varphi(P) = [0 : 1]$. Questa è la pendenza della retta verticale, che è la tangente in $P$. L'ombra della lampada è il punto all'infinito del muro.

C'è un problema anche nella direzione opposta. Se $t = i$ è una radice quadrata di $-1$, allora l'@eq:mrat-circle ha denominatore $0$. In coordinate omogenee l'applicazione è $[s : t] \mapsto [s^2 - t^2 : 2st : s^2 + t^2]$, e $[1 : \pm i]$ va in $[2 : \pm 2i : 0] = [1 : \pm i : 0]$. Questi sono i due punti all'infinito di $C$. Quindi la chiusura proiettiva della circonferenza e la retta proiettiva corrispondono punto per punto, senza eccezioni.

L'esempio mostra che cosa deve permettere una definizione di applicazione.

- Un'applicazione può essere definita in ogni punto anche se nessuna formula per essa è definita in ogni punto.
- Un'applicazione dovrebbe essere data da quozienti di polinomi vicino a ogni punto, e i quozienti possono cambiare da punto a punto.
- Con le varietà proiettive, i valori che sembravano infiniti diventano punti come tutti gli altri.

La prossima sezione comincia dalle funzioni, cioè dalle applicazioni in $k$.

::: check chk:mrat-opening
1. Quale punto della circonferenza corrisponde a $t = \tfrac34$, e quale terna di interi?
2. Calcola $\varphi(1, 0)$ e $\varphi(0, 1)$ con tutte e due le espressioni nell'@eq:mrat-circle-map, dove hanno senso.
3. Per quali $t$ la retta $y = t(x + 1)$ incontra la circonferenza solo in $P$, su $\mathbb{C}$?
:::
