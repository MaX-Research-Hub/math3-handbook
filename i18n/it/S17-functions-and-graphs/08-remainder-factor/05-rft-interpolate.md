---
title: Un polinomio che passa per punti dati
source: content/S17-functions-and-graphs/08-remainder-factor/05-rft-interpolate.md
source_hash: "4f9a2b43"
translator: agent
reviewed_by: ""
---

Per due punti con prima coordinata diversa passa esattamente una retta. In S14, Capitolo 4, l'abbiamo trovata a partire dalla pendenza. Ora prendiamo tre punti, $(0, 1)$, $(1, 3)$ e $(2, 7)$. Non stanno su un'unica retta: la pendenza dal primo al secondo è 2, e dal secondo al terzo è 4. Esiste una parabola $y = ax^2 + bx + c$ che passi per tutti e tre? Ed esiste una sola? In questa sezione rispondiamo a queste domande per un numero qualsiasi di punti.

## Il polinomio interpolante

::: definition def:rft-interpolating (Polinomio interpolante)
Siano dati $n + 1$ numeri distinti $x_0, x_1, \ldots, x_n$ e siano $y_0, y_1, \ldots, y_n$ dei numeri. Un polinomio $p$ nullo o di grado al massimo $n$ tale che $p(x_i) = y_i$ per $i = 0, 1, \ldots, n$ è un **polinomio interpolante** per i punti $(x_0, y_0), \ldots, (x_n, y_n)$. I numeri $x_i$ sono i *nodi*.
:::

Il grafico di un polinomio interpolante passa per tutti i punti assegnati. Per due punti il polinomio interpolante ha grado al massimo 1 e il suo grafico è la retta per i due punti. Per un punto $(x_0, y_0)$ è il numero $y_0$.

## Esistenza e unicità

L'idea principale è costruire il polinomio con parti semplici. Per ogni nodo $x_i$ vogliamo un polinomio $L_i$ che valga 1 in $x_i$ e 0 in tutti gli altri nodi. Per il teorema di Ruffini, $L_i$ deve avere i fattori $x - x_j$ per ogni $j \ne i$. Quindi proviamo il loro prodotto e dividiamo per il suo valore in $x_i$:
$$ L_i(x) = \frac{(x - x_0) \cdots (x - x_{i-1})(x - x_{i+1}) \cdots (x - x_n)}{(x_i - x_0) \cdots (x_i - x_{i-1})(x_i - x_{i+1}) \cdots (x_i - x_n)}. $$
Il numeratore ha $n$ fattori, uno per ogni nodo tranne $x_i$. I nodi sono distinti, quindi il denominatore è un prodotto di numeri diversi da 0 e la frazione è definita.

::: theorem thm:rft-interpolation (Interpolazione)
Siano dati $n + 1$ numeri distinti $x_0, \ldots, x_n$ e siano $y_0, \ldots, y_n$ dei numeri. Esiste un unico polinomio interpolante $p$ per i punti $(x_0, y_0), \ldots, (x_n, y_n)$:
$$ p(x) = y_0\,L_0(x) + y_1\,L_1(x) + \cdots + y_n\,L_n(x). $$
:::

::: proof
Esistenza. Ciascun $L_i$ è un numero moltiplicato per un prodotto di $n$ fattori di grado 1, quindi ha grado $n$. Nel nodo $x_i$, il numeratore e il denominatore coincidono, così $L_i(x_i) = 1$. In un altro nodo $x_j$, il numeratore ha il fattore $x_j - x_j = 0$, quindi $L_i(x_j) = 0$. Ora prendiamo $p = y_0L_0 + \cdots + y_nL_n$. Per la @prop:poly-degree-sum, $p$ è 0 oppure ha grado al massimo $n$. Nel nodo $x_j$ tutti i termini sono 0 tranne $y_j\,L_j(x_j) = y_j$. Quindi $p(x_j) = y_j$ per ogni $j$.

Unicità. Siano $p$ e $q$ due polinomi interpolanti per gli stessi punti. Entrambi sono nulli o di grado al massimo $n$ e coincidono negli $n + 1$ nodi distinti. Per il @thm:rft-identity, hanno gli stessi coefficienti, quindi $p = q$.
:::

La formula per $p$ è la *forma di Lagrange*. La @fig:rft-lagrange la mostra per i tre punti all'inizio di questa sezione.

::: example ex:rft-lagrange
Per i nodi 0, 1, 2 otteniamo
$$ L_0(x) = \frac{(x - 1)(x - 2)}{(0 - 1)(0 - 2)} = \frac{(x - 1)(x - 2)}{2}, \quad L_1(x) = \frac{x(x - 2)}{1 \cdot (-1)} = -x(x - 2), \quad L_2(x) = \frac{x(x - 1)}{2 \cdot 1}. $$
Per i valori 1, 3 e 7:
$$ p(x) = \frac{(x - 1)(x - 2)}{2} - 3x(x - 2) + \frac{7x(x - 1)}{2} = \frac{8x^2 - 10x + 2}{2} - 3x^2 + 6x = x^2 + x + 1. $$
Verifica: $p(0) = 1$, $p(1) = 3$ e $p(2) = 7$. Per il teorema, $y = x^2 + x + 1$ è l'unica parabola o retta che passa per i tre punti.
:::

::: figure fig:rft-lagrange {fig=s17-rft-lagrange width=1}
(a) Le parti $L_0$, $L_1$ e $L_2$ per i nodi 0, 1 e 2. Ciascuna vale 1 nel proprio nodo e interseca l'asse $x$ negli altri due nodi. (b) La somma $1 \cdot L_0 + 3 \cdot L_1 + 7 \cdot L_2 = x^2 + x + 1$ passa per i punti $(0, 1)$, $(1, 3)$ e $(2, 7)$.
:::

## Un secondo metodo: un punto alla volta

La forma di Lagrange dà il polinomio in un solo passo. Un altro metodo aggiunge un punto alla volta ed è spesso più breve a mano. Si parte dal numero 1, che va bene per il primo punto $(0, 1)$. Per far passare anche il secondo punto si aggiunge un multiplo di $x$, che è 0 nel primo nodo: $1 + bx$ con $1 + b = 3$, quindi $b = 2$. Per far passare il terzo punto si aggiunge un multiplo di $x(x - 1)$, che è 0 nei primi due nodi: $1 + 2x + c\,x(x - 1)$ con $1 + 4 + 2c = 7$, quindi $c = 1$. Il risultato è
$$ 1 + 2x + x(x - 1) = x^2 + x + 1, $$
lo stesso polinomio, come promette la parte di unicità del teorema.

::: example ex:rft-sequence
Una successione inizia con $1, 3, 7, 13, 21$. Le differenze tra i termini vicini sono $2, 4, 6, 8$ e aumentano di 2 ogni volta. Questo suggerisce un polinomio di grado 2 nella posizione $n = 0, 1, 2, 3, 4$. Il polinomio per i primi tre punti $(0, 1)$, $(1, 3)$ e $(2, 7)$ è $x^2 + x + 1$, come sopra. Dà anche $3^2 + 3 + 1 = 13$ e $4^2 + 4 + 1 = 21$, quindi va bene per tutti e cinque i termini.
:::

L'esempio trova un polinomio che va bene per i termini assegnati. Non dimostra che la successione continui in questo modo. Della successione conosciamo solo i cinque numeri dati, e molte regole li producono.

## Elenchi che non determinano il termine successivo

::: example ex:rft-same-node
Questo è un controesempio. Non esiste un polinomio interpolante per i punti $(1, 2)$ e $(1, 5)$. Un polinomio ha un solo valore in 1, quindi il suo grafico non può passare per entrambi i punti. Il teorema richiede nodi distinti. Gli stessi nodi con gli stessi valori, come $(1, 2)$ ripetuto due volte, danno un punto e non due.
:::

::: pitfall pit:rft-next-term
Un elenco di valori non determina il valore successivo. L'elenco 1, 2, 4, 8, 16 fa pensare alle potenze di 2, con 32 come termine successivo. Ma il polinomio interpolante per i punti $(n, 2^n)$ con $n = 0, 1, 2, 3, 4$ è
$$ p(x) = \frac{x^4 - 2x^3 + 11x^2 + 14x + 24}{24}, $$
e $p(5) = 31$ (@fig:rft-powers-of-two). Entrambe le regole danno 1, 2, 4, 8, 16 e poi divergono. Infatti, per ogni numero $c$ esiste un polinomio che passa per i cinque punti e per $(5, c)$. Quindi una congettura sul termine successivo ha bisogno di un motivo, non basta una regolarità.
:::

::: figure fig:rft-powers-of-two {fig=s17-rft-powers-of-two width=0.8}
I punti $(n, 2^n)$ per $n = 0, 1, 2, 3, 4$ e il polinomio interpolante che passa per quei punti. In 5 la curva ha altezza 31, mentre $2^5 = 32$ (il punto vuoto).
:::

::: check chk:rft-interpolate
1. Trova il polinomio interpolante per i punti $(1, 4)$ e $(3, 10)$.
2. Trova il polinomio di grado al massimo 2 che passa per $(0, 3)$, $(1, 2)$ e $(2, 3)$.
3. Quattro punti stanno sulla retta $y = 2x - 1$. Qual è il loro polinomio interpolante?
4. Perché non esiste un polinomio interpolante per i punti $(2, 0)$ e $(2, 1)$?
:::
