---
title: La dimostrazione in una frase di Zagier
source: content/T1-elementary-number-theory/06-sums-of-squares/02-sqs-zagier.md
source_hash: "d76b526c"
translator: agent
reviewed_by: ""
---

Nel 1990 Don Zagier pubblicò una dimostrazione del teorema dei due quadrati in una sola frase [@zagier1990]. Non le serve una radice quadrata di $-1$: conta le soluzioni di un'equazione modulo 2 e si basa su un fatto elementare sulle involuzioni.

## Involuzioni e punti fissi

Un'applicazione $f$ da un insieme finito $S$ a se stessa è un'involuzione se $f(f(s)) = s$ per ogni $s$. Un punto tale che $f(s) = s$ è un punto fisso. Gli altri punti si raggruppano a coppie $\{s, f(s)\}$ con $f(s) \neq s$. Quindi il numero dei punti fissi ha la stessa parità di $|S|$. In particolare, se $|S|$ è dispari, ogni involuzione di $S$ ha un punto fisso.

## L'insieme dei mulini a vento

Fissa un primo $p \equiv 1 \pmod 4$ e sia
$$
S = \{ (x, y, z) : x, y, z \text{ interi positivi}, \ x^2 + 4 y z = p \} .
$$
L'insieme $S$ è finito, poiché $x, y, z < p$. Non è vuoto, perché contiene $(1, 1, (p - 1)/4)$. Lo scambio $(x, y, z) \mapsto (x, z, y)$ è un'involuzione di $S$, e i suoi punti fissi hanno $y = z$, cioè $p = x^2 + (2y)^2$. Quindi basta mostrare che $|S|$ è dispari. Per farlo, Zagier usa una seconda involuzione.

::: proposition prop:sqs-zagier-involution (Involuzione di Zagier)
L'applicazione
$$
\iota(x, y, z) = \begin{cases} (x + 2z, \ z, \ y - x - z) & \text{se } x < y - z, \\ (2y - x, \ y, \ x - y + z) & \text{se } y - z < x < 2y, \\ (x - 2y, \ x - y + z, \ y) & \text{se } x > 2y \end{cases}
$$
è un'involuzione di $S$ con esattamente un punto fisso, $(1, 1, (p - 1)/4)$.
:::

::: proof
Prima di tutto, i tre casi coprono $S$. Se $x = y - z$, allora $p = (y - z)^2 + 4yz = (y + z)^2$ è un quadrato. Se $x = 2y$, allora $p = 4y(y + z)$ è pari. Nessuna delle due cose può succedere per un primo $p \equiv 1 \pmod 4$.

Poi, $\iota$ manda $S$ in $S$. Nel primo caso, $(x + 2z)^2 + 4z(y - x - z) = x^2 + 4yz$, e le nuove coordinate sono positive poiché $y - x - z > 0$. Gli altri due casi si verificano allo stesso modo. Una verifica diretta dei tre casi mostra che $\iota(\iota(s)) = s$ (@exr:sqs-zagier).

Infine, i punti fissi. Nel primo caso il nuovo $x$ è maggiore, e nel terzo è minore, quindi un punto fisso deve trovarsi nel secondo caso, dove $2y - x = x$ implica $x = y$. Allora $p = x^2 + 4xz = x(x + 4z)$. Poiché $p$ è primo e $x < x + 4z$, ottieni $x = 1$, quindi $y = 1$ e $z = (p - 1)/4$.
:::

Ora la dimostrazione del @thm:sqs-two-squares-prime in una riga. L'involuzione $\iota$ ha un punto fisso, quindi $|S|$ è dispari. Allora anche lo scambio ha un punto fisso, il che dà $p = x^2 + (2y)^2$.

La @fig:sqs-zagier-windmill mostra perché $S$ si chiama insieme dei mulini a vento. Il numero $x^2 + 4yz$ è l'area di un quadrato di lato $x$ con quattro rettangoli $y \times z$ attorno, come le pale di un mulino a vento. L'applicazione $\iota$ conserva il profilo del mulino a vento e ridisegna il quadrato centrale. Zagier osserva che la dimostrazione è una semplificazione di un ragionamento di Heath-Brown [@zagier1990].

::: figure fig:sqs-zagier-windmill {fig=t1-sqs-zagier-windmill width=0.95}
I tre punti di $S$ per $p = 13$, ognuno rappresentato come un quadrato di lato $x$ (arancione) con quattro rettangoli $y \times z$ (blu). (a) Il punto fisso $(1, 1, 3)$. (b) e (c) I punti $(1, 3, 1)$ e $(3, 1, 1)$ hanno lo stesso profilo, e $\iota$ li scambia. Lo scambio fissa $(3, 1, 1)$, il che dà $13 = 3^2 + 2^2$.
:::

La dimostrazione mostra che una soluzione esiste, ma non la trova in fretta. Applicando a turno le due involuzioni si raggiunge comunque il punto fisso dello scambio, dopo al più $|S|$ passi.
