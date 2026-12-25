---
title: "La formula da una somma telescopica"
source: content/S20-sequences-and-series/09-squares-and-cubes/03-sqc-telescoping.md
source_hash: "5ffbbb09"
translator: agent
reviewed_by: ""
---

Le dimostrazioni della @sec:sqc-squares-proof partono dalla formula. Qui troviamo la formula senza doverla indovinare. Lo strumento è la somma telescopica del Capitolo 6, e l'idea è quella dell'@ex:sig-again-gauss, ma con una potenza in più.

## Cubi che si ripiegano

Per il [[cube-of-sum|cubo di un binomio]], per ogni numero intero $k$,
$$ (k + 1)^3 - k^3 = 3k^2 + 3k + 1. $$
La @fig:sqc-cube-shell mostra il caso $k = 3$. Prendi un cubo di lato $k + 1$ formato da cubetti. Al suo interno c'è un cubo di lato $k$. Il resto è composto da tre lastre di $k$ per $k$ per 1, tre aste di $k$ per 1 per 1 dove due lastre si incontrano, e un cubetto nell'angolo dove si incontrano tutte e tre.

::: figure fig:sqc-cube-shell {fig=s20-sqc-cube-shell width=0.85}
Il cubo di lato 4 a pezzi: un cubo di lato 3, tre lastre di $3 \cdot 3$ cubetti, tre aste di 3 cubetti e un cubetto. Quindi $4^3 = 3^3 + 3 \cdot 3^2 + 3 \cdot 3 + 1$, cioè $64 = 27 + 27 + 9 + 1$.
:::

Ora sommiamo l'uguaglianza per $k = 1, 2, \dots, n$. Il primo membro è una somma telescopica, e per il @thm:sig-telescope con $b_k = k^3$,
$$ \sum_{k=1}^{n} \left((k + 1)^3 - k^3\right) = (n + 1)^3 - 1. $$
Il secondo membro si spezza con le regole per le somme della @prop:sig-add, della @prop:sig-factor e della @prop:sig-constant:
$$ \sum_{k=1}^{n} \left(3k^2 + 3k + 1\right) = 3\sum_{k=1}^{n} k^2 + 3\sum_{k=1}^{n} k + n = 3P_n + 3T_n + n. $$
I due membri sono uguali, quindi $3P_n = (n + 1)^3 - 1 - n - 3T_n$. L'unica incognita è $P_n$, e la possiamo ricavare.

::: proposition prop:sqc-derive (La somma dei quadrati, ricavata)
Per ogni numero intero $n \ge 1$, $3P_n = (n + 1)^3 - (n + 1) - 3T_n$, e quindi $P_n = \frac{n(n + 1)(2n + 1)}{6}$.
:::

::: proof
La prima equazione è il calcolo qui sopra, con $1 + n = n + 1$. Ogni parte del suo secondo membro ha il fattore $n + 1$:
$$ (n + 1)^3 - (n + 1) - \frac{3n(n + 1)}{2} = (n + 1)\left((n + 1)^2 - 1 - \frac{3n}{2}\right) = (n + 1)\,\frac{2n^2 + 4n - 3n}{2} = \frac{(n + 1)\,n\,(2n + 1)}{2}. $$
Dividiamo per 3.
:::

::: example ex:sqc-fold-check (Verifica con i numeri)
Per $n = 4$: il primo membro è $5^3 - 1 = 124$. Il secondo membro è $3 \cdot 30 + 3 \cdot 10 + 4 = 90 + 30 + 4 = 124$.
:::

## Lo stesso metodo per ogni potenza

Il metodo non chiede di indovinare niente, quindi funziona anche per potenze più alte. Scrivi $(k + 1)^{m+1} - k^{m+1}$ come somma di potenze di $k$, somma per $k$ da 1 a $n$ e usa la somma telescopica al primo membro. Il secondo membro contiene $(m + 1)\sum k^m$ e somme di potenze inferiori, che già conosciamo. Quindi troviamo le somme di potenze una dopo l'altra.

Con $(k + 1)^4 - k^4 = 4k^3 + 6k^2 + 4k + 1$ il metodo dà la somma dei cubi. La stessa somma si trova nella @sec:sqc-cubes con un metodo diverso, e l'@exr:sqc-cubes-fold ti chiede di trovarla con questo metodo. Con $(k + 1)^5 - k^5$ si ottiene
$$ \sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}, $$
e l'@exr:sqc-fourth ti chiede di fare i passaggi. Le formule si allungano a ogni potenza, ma il metodo resta lo stesso.

## Quanto è grande la somma?

La formula dà $P_n = \frac{n^3}{3} + \frac{n^2}{2} + \frac{n}{6}$. Per $n$ grande, il primo termine è molto più grande degli altri due. Una piramide con base quadrata di lato $n$ e altezza $n$ ha volume $\frac13 n^2 \cdot n = \frac{n^3}{3}$, per il [[volume-of-pyramid|volume di una piramide]] di S12. Quindi una pila di $n$ strati contiene circa tante palline quanti sono i cubi unitari che riempiono la piramide solida.

::: proposition prop:sqc-bounds (La somma è compresa tra due piramidi)
Per ogni numero intero $n \ge 1$,
$$ \frac{n^3}{3} < P_n < \frac{(n + 1)^3}{3}. $$
:::

::: proof
Per il @thm:sqc-squares, $P_n - \frac{n^3}{3} = \frac{n^2}{2} + \frac{n}{6} > 0$. Inoltre $\frac{(n + 1)^3}{3} = \frac{n^3}{3} + n^2 + n + \frac13$, quindi
$$ \frac{(n + 1)^3}{3} - P_n = \frac{n^2}{2} + \frac{5n}{6} + \frac13 > 0. $$
:::

La @fig:sqc-volume mostra i due limiti per $n = 6$. Le barre di altezze $1, 4, \dots, 36$ e larghezza 1 hanno area totale $P_6 = 91$. In (a) stanno sugli intervalli da 0 a 6, e ogni barra sporge oltre la curva $y = x^2$. In (b) le stesse barre sono spostate di un posto a destra, da 1 a 7, e ogni barra resta sotto la curva. In N1, *Analisi*, imparerai che l'area sotto la curva da 0 a $a$ è $\frac{a^3}{3}$, quindi la figura dà $72 < 91 < 114\frac13$.

::: figure fig:sqc-volume {fig=s20-sqc-volume width=0.95}
Barre di altezze $1, 4, 9, 16, 25, 36$ e la curva $y = x^2$. In (a) le barre stanno sugli intervalli da 0 a 6 e sporgono oltre la curva. In (b) stanno sugli intervalli da 1 a 7 e restano sotto la curva.
:::

Archimede usò la formula per la somma dei quadrati, scritta con segmenti, per trovare le aree di spirali e i volumi di solidi [@heath1897, pagine 107-109 e 162]. I suoi limiti erano dello stesso tipo della @prop:sqc-bounds.

::: check chk:sqc-telescoping
1. Verifica $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ per $k = 5$.
2. Calcola $\sum_{k=1}^{10} \left((k + 1)^3 - k^3\right)$ in due modi.
3. Verifica la @prop:sqc-bounds per $n = 10$.
4. Che cosa è maggiore, $1^2 + 2^2 + \dots + 100^2$ oppure $350\,000$? Rispondi senza la formula, con la @prop:sqc-bounds.
:::
