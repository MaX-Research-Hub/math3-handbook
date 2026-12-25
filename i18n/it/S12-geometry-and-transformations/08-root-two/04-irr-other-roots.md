---
title: Altre radici
source: content/S12-geometry-and-transformations/08-root-two/04-irr-other-roots.md
source_hash: "9373b171"
translator: agent
reviewed_by: ""
---

$\sqrt{3}$ è una frazione? La dimostrazione per $\sqrt{2}$ usava i numeri pari, cioè i multipli di 2. Per $\sqrt{3}$ servono i multipli di 3, e i fattori primi danno una dimostrazione che vale per ogni radice in una volta sola.

Ricorda che un numero intero $n > 1$ ha una scomposizione in fattori primi, e che ogni albero dei fattori di $n$ dà gli stessi primi con gli stessi esponenti. Un quadrato $m^2$ ha la scomposizione di $m$ scritta due volte. Quindi nella scomposizione di un quadrato ogni esponente è pari, e un numero con soli esponenti pari è un quadrato. La @fig:irr-pairs mostra questo con cartellini su cui sono scritti i fattori primi.

::: figure fig:irr-pairs {fig=s12-irr-pairs width=0.8}
(a) I primi di $36 = 2 \cdot 2 \cdot 3 \cdot 3$ formano coppie, quindi 36 è il quadrato di $2 \cdot 3 = 6$. (b) I primi di $40 = 2 \cdot 2 \cdot 2 \cdot 5$ lasciano un 2 e un 5 spaiati, quindi 40 non è un quadrato.
:::

::: theorem thm:irr-whole-root (La radice di un numero intero)
Sia $n$ un numero intero. Se $n$ è un quadrato perfetto, allora $\sqrt{n}$ è un numero intero. Se $n$ non è un quadrato perfetto, allora $\sqrt{n}$ è irrazionale.
:::

::: proof
Se $n = m^2$ con $m$ numero intero, allora $\sqrt{n} = m$. Ora sia $n$ un numero intero che non è un quadrato perfetto, quindi $n > 1$. Supponiamo che $\sqrt{n}$ sia razionale. È positivo, quindi $\sqrt{n} = \frac{p}{q}$ con $p$ e $q \ge 1$ numeri interi. Allora $p^2 = n q^2$. Prendiamo un primo $r$ e contiamo quante volte compare come fattore in ciascun membro. In $p^2$ e in $q^2$, il numero di fattori $r$ è pari. A destra, il numero di fattori $r$ è quello in $n$ più il numero pari in $q^2$. I due membri sono lo stesso numero, con la stessa scomposizione, quindi anche il numero di fattori $r$ in $n$ è pari. Questo vale per ogni primo $r$, quindi $n$ è un quadrato perfetto. Questo contraddice la scelta di $n$. Quindi $\sqrt{n}$ non è una frazione ed è irrazionale.
:::

::: example ex:irr-roots (Razionale o irrazionale?)
1. $\sqrt{40}$ è irrazionale, perché $40 = 2^3 \cdot 5$ ha esponenti dispari. Per questo i suoi decimali non finiscono mai nella @sec:sqr-between.
2. $\sqrt{9} = 3$ e $\sqrt{144} = 12$ sono razionali.
3. $\sqrt{72}$ è irrazionale, perché $72 = 2^3 \cdot 3^2$ ha l'esponente dispari 3.
4. $\sqrt{0.25} = 0.5 = \frac{1}{2}$ è razionale, perché $0.25 = \frac{1}{4}$ e $\left(\frac{1}{2}\right)^2 = \frac{1}{4}$.
:::

Quindi tra le radici $\sqrt{1}, \sqrt{2}, \ldots, \sqrt{20}$, solo $\sqrt{1}$, $\sqrt{4}$, $\sqrt{9}$ e $\sqrt{16}$ sono razionali. Le altre sedici sono irrazionali.

## Somme e prodotti

Da un numero irrazionale possiamo costruirne molti altri.

::: proposition prop:irr-sum (Razionale più irrazionale)
Sia $r$ un numero razionale e $x$ un numero irrazionale. Allora $r + x$ è irrazionale, e per $r \ne 0$, $r \cdot x$ è irrazionale.
:::

::: proof
Supponiamo che $r + x = s$ sia razionale. Allora $x = s - r$, e una differenza di due numeri razionali è razionale. Questo contraddice il fatto che $x$ è irrazionale. Per il prodotto, supponiamo che $r \cdot x = s$ sia razionale. Allora anche $x = s \div r$ è razionale, il che è impossibile.
:::

Quindi $1 + \sqrt{2}$, $3\sqrt{2}$ e $\frac{\sqrt{2}}{2}$ sono irrazionali. Ma due numeri irrazionali possono dare un risultato razionale.

::: pitfall pit:irr-product (Irrazionale per irrazionale)
È falso che il prodotto di due numeri irrazionali sia sempre irrazionale. Il numero $\sqrt{2}$ è irrazionale, ma $\sqrt{2} \cdot \sqrt{2} = 2$. Anche $\sqrt{2} \cdot \sqrt{8} = \sqrt{16} = 4$. Allo stesso modo, $\sqrt{2} + \left(-\sqrt{2}\right) = 0$ è una somma di due numeri irrazionali.
:::

## Il numero pi greco

Il [[pi-ratio|numero pi greco]], $\pi$, è il rapporto tra la lunghezza di una circonferenza e il suo diametro. L'hai incontrato con il valore $\pi \approx 3.14$. Anche $\pi$ è irrazionale: nessuna frazione è uguale a $\pi$. La frazione $\frac{22}{7} \approx 3.1429$ è vicina, ma non è uguale. La dimostrazione di questo fatto richiede molto più di quanto contiene questo libro, quindi la enunciamo senza dimostrazione.

::: pitfall pit:irr-calculator (Un decimale lungo sullo schermo)
Una calcolatrice mostra $\frac{1}{7} = 0.142857143$ e $\sqrt{2} = 1.414213562$. Entrambi sembrano decimali lunghi senza uno schema. Ma $\frac{1}{7}$ è razionale: le sue cifre si ripetono con il ciclo 142857, e lo schermo è troppo corto per mostrarlo. Non puoi capire dallo schermo se un numero è razionale. Ti serve una dimostrazione.
:::

::: check chk:irr-other-roots
1. Quali di questi numeri sono razionali: $\sqrt{49}$, $\sqrt{50}$, $\sqrt{121}$, $\sqrt{200}$?
2. $5 + \sqrt{3}$ è razionale? Indica un motivo.
3. Trova due numeri irrazionali il cui prodotto sia 3.
:::
