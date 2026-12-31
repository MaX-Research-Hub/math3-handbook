---
title: Il problema dei buoi di Archimede
source: content/T1-elementary-number-theory/08-pell/07-pell-cattle.md
source_hash: "1557e0e4"
translator: agent
reviewed_by: ""
---

Nel 1773 Lessing pubblicò una poesia greca che aveva trovato nella biblioteca di Wolfenbüttel [@lenstra2002]. In 22 distici elegiaci, rivolti a Eratostene, chiede il numero dei buoi del dio Sole. Oggi si attribuisce generalmente ad Archimede. La sua risposta è una soluzione di un'equazione di Pell, e questa sezione segue l'esposizione di Lenstra [@lenstra2002].

## Le condizioni

Ci sono quattro mandrie di tori: bianchi, neri, maculati e bruni, con $W$, $X$, $Y$ e $Z$ tori. Le vacche degli stessi colori sono $w$, $x$, $y$ e $z$. Le prime sette condizioni sono lineari:
$$
\begin{aligned} W &= \left(\tfrac12 + \tfrac13\right) X + Z, & X &= \left(\tfrac14 + \tfrac15\right) Y + Z, & Y &= \left(\tfrac16 + \tfrac17\right) W + Z, \\ w &= \left(\tfrac13 + \tfrac14\right)(X + x), & x &= \left(\tfrac14 + \tfrac15\right)(Y + y), \\ y &= \left(\tfrac15 + \tfrac16\right)(Z + z), & z &= \left(\tfrac16 + \tfrac17\right)(W + w). \end{aligned}
$$
I tori soddisfano le prime tre condizioni esattamente quando $(W, X, Y, Z) = m(2226, 1602, 1580, 891)$ per un intero positivo $m$. Le vacche sono intere esattamente quando $4657 \mid m$. Con $m = 4657 l$ le vacche sono $l(7206360, 4893246, 3515820, 5439213)$. La poesia dice che chi risolve fino a qui è competente ma non ancora saggio.

Per la saggezza servono altre due condizioni: $W + X$ è un quadrato e $Y + Z$ è un numero triangolare. Qui $W + X = 4657 \cdot 3828 \, l$ e $4657 \cdot 3828 = 2^2 \cdot 3 \cdot 11 \cdot 29 \cdot 4657$. Quindi $W + X$ è un quadrato esattamente quando $l = a t^2$ con $a = 3 \cdot 11 \cdot 29 \cdot 4657$ e $t$ intero. Un numero $T$ è triangolare esattamente quando $8T + 1$ è un quadrato. Con $T = Y + Z = 4657 \cdot 2471 \, l$ questo diventa
$$
h^2 - D t^2 = 1, \qquad D = 2 \cdot 3 \cdot 7 \cdot 11 \cdot 29 \cdot 353 \cdot (2 \cdot 4657)^2 = 410286423278424 .
$$
Per il @thm:pell-existence il problema ha infinite soluzioni.

## Quanto è grande la risposta

Il periodo di $\sqrt D$ ha lunghezza 203254, quindi l'@alg:pell-fundamental è impossibile da eseguire a mano. Nel 1880 Amthor usò il fattore quadrato di $D$. Scrivi $D = D_0 \cdot 9314^2$ con $D_0 = 4729494$. Il periodo di $\sqrt{D_0}$ ha lunghezza solo 92 e dà la soluzione fondamentale $u$ di $x^2 - D_0 y^2 = 1$, un intero di 45 cifre. Una soluzione $u^n = h + 9314 t\sqrt{D_0}$ risolve l'equazione dei buoi esattamente quando $9314$ divide il coefficiente di $\sqrt{D_0}$. Il più piccolo $n$ con questa proprietà è 2329 [@lenstra2002].

Quindi il più piccolo $h$ ha 103273 cifre, e il numero minimo di buoi è $50389082 \, a t^2$. Amthor trovò che ha 206545 cifre. Diede le sue prime quattro cifre come 7766, ma la quarta era sbagliata. Il numero completo fu calcolato per la prima volta nel 1965 da Williams, German e Zarnke all'Università di Waterloo [@williams1965]. Inizia con 77602714 e finisce con 55081800, e una stampa su carta ne riempie 47 pagine [@lenstra2002].

Lenstra osservò che la risposta ha una formula chiusa breve [@lenstra2002]. Con
$$
w = 300426607914281713365\sqrt{609} + 84129507677858393258\sqrt{7766},
$$
si ha $w^2 = u$, e la $j$-esima soluzione ha $l = k_j$ con
$$
k_j = \frac{\left(w^{4658 j} - w^{-4658 j}\right)^2}{368238304} .
$$
Il numero totale di buoi è allora $50389082 \, k_j$. Quindi un problema la cui risposta non si può scrivere su una pagina ha una risposta che si può scrivere in due righe. La differenza tra risolvere un'equazione e scrivere la sua soluzione in cifre è il tema della rassegna di Lenstra.

::: check chk:pell-cattle
1. Verifica che $(W, X, Y, Z) = (2226, 1602, 1580, 891)$ soddisfa le tre condizioni sui tori.
2. Perché $T$ è triangolare esattamente quando $8T + 1$ è un quadrato?
3. Verifica che $609 \cdot 7766 = 4729494$.
:::
