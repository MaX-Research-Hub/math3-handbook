---
title: "La somma di una progressione aritmetica"
source: content/S20-sequences-and-series/03-gauss-sum/03-gau-arith-series.md
source_hash: "e0f76264"
translator: agent
reviewed_by: ""
---

La classe di Büttner dovette sommare una serie aritmetica, e non è detto che i numeri fossero quelli da 1 a 100. In questa sezione sommiamo i [[sequence-term|termini]] di una qualsiasi [[arithmetic-sequence|progressione aritmetica]]. Il trucco delle due righe funziona anche qui.

## Le somme di una successione

::: definition def:gau-first-terms (La somma dei primi $n$ termini)
Sia $a_1, a_2, a_3, \dots$ una [[number-sequence|successione]]. La **somma dei primi n termini** è
$$ S_n = a_1 + a_2 + \dots + a_n. $$
Quindi $S_1 = a_1$, $S_2 = a_1 + a_2$, $S_3 = a_1 + a_2 + a_3$, e così via. Le somme formano una nuova successione $S_1, S_2, S_3, \dots$. Ogni termine è la differenza di due somme: $S_n$ contiene il termine $a_n$ mentre $S_{n - 1}$ no, quindi $a_n = S_n - S_{n - 1}$ per $n \ge 2$.
:::

Per la successione $1, 2, 3, \dots$ le somme sono i numeri triangolari 1, 3, 6, 10, ... della @sec:gau-triangular.

::: definition def:gau-arith-series (Serie aritmetica)
Una **serie aritmetica** è la somma dei termini di una progressione aritmetica, come $3 + 5 + 7 + \dots + 13$. In questo capitolo la serie ha un ultimo termine. Il Capitolo 10 spiega che cosa significa una somma senza ultimo termine.
:::

## Due formule

La @fig:gau-bars mostra la successione $3, 5, 7, 9, 11, 13$ come barre. Una copia, capovolta, si incastra sopra. Ogni colonna ha allora altezza $3 + 13 = 16$, perché le barre crescono di 2 e la copia decresce di 2. Quindi i due gruppi di barre riempiono un rettangolo di $6 \cdot 16 = 96$ quadratini, e la somma è $\frac{96}{2} = 48$.

::: figure fig:gau-bars {fig=s20-gau-bars width=0.85}
Le barre di $3, 5, 7, 9, 11, 13$, scure, e una copia capovolta, chiara. Ognuna delle 6 colonne ha altezza $3 + 13 = 16$, quindi $2S_6 = 6 \cdot 16$ e $S_6 = 48$.
:::

::: theorem thm:gau-sum (La somma di una serie aritmetica)
Sia $a_1, a_2, \dots$ una progressione aritmetica con ragione $d$. Per ogni numero intero $n \ge 1$,
$$ S_n = \frac{n(a_1 + a_n)}{2} = \frac{n\left(2a_1 + (n - 1)d\right)}{2}. $$
:::

::: proof
I termini sono $a_k = a_1 + (k - 1)d$. Scriviamo la somma in ordine diretto e in ordine inverso:
$$ S_n = a_1 + a_2 + \dots + a_n, \qquad S_n = a_n + a_{n - 1} + \dots + a_1. $$
Nella colonna $k$ stanno $a_k$ e $a_{n + 1 - k}$, e
$$ a_k + a_{n + 1 - k} = a_1 + (k - 1)d + a_1 + (n - k)d = 2a_1 + (n - 1)d = a_1 + a_n. $$
Quindi ciascuna delle $n$ colonne dà $a_1 + a_n$, e $2S_n = n(a_1 + a_n)$. Per la seconda forma, sostituiamo $a_n = a_1 + (n - 1)d$ nella prima.
:::

Usa la prima forma quando conosci il primo e l'ultimo termine, e la seconda forma quando conosci il primo termine e la ragione. Per $a_1 = 1$ e $d = 1$ entrambe le forme danno $\frac{n(n + 1)}{2}$, la formula della @prop:gau-first-n.

C'è una seconda dimostrazione, che usa la @prop:gau-first-n. Ogni termine è $a_1$ più un certo numero di passi di grandezza $d$:
$$ S_n = n a_1 + d\left(0 + 1 + 2 + \dots + (n - 1)\right) = n a_1 + d \cdot \frac{(n - 1)n}{2}. $$
Questa è di nuovo la seconda forma.

## La media dei termini

Dividiamo la prima formula per $n$: la [[mean|media]] dei $n$ termini è $\frac{S_n}{n} = \frac{a_1 + a_n}{2}$. Quindi la media di tutti i termini è la media del primo e dell'ultimo termine. La @fig:gau-balance mostra perché. I termini stanno a coppie a distanze uguali sopra e sotto la media, quindi le distanze si annullano. A parole, la somma è il numero di termini volte la media del primo e dell'ultimo termine.

::: figure fig:gau-balance {fig=s20-gau-balance width=0.85}
I termini di $4, 7, 10, 13, 16, 19, 22$ come punti. La linea tratteggiata è alla media $\frac{4 + 22}{2} = 13$. Il primo e l'ultimo termine distano 9 dalla media, il secondo e il penultimo distano 6, e così via. La somma è $7 \cdot 13 = 91$.
:::

::: example ex:gau-seats (I posti in un teatro)
Un teatro ha 30 file. La fila 1 ha 20 sedili, e ogni fila ne ha 2 in più rispetto alla fila davanti. Quanti sono i sedili?

Le file formano una progressione aritmetica con $a_1 = 20$ e $d = 2$. L'ultima fila ha $a_{30} = 20 + 29 \cdot 2 = 78$ sedili. Quindi il teatro ha $\frac{30(20 + 78)}{2} = 15 \cdot 98 = 1470$ sedili.
:::

## Conta prima i termini

Ogni formula richiede il numero di termini $n$. Contali con attenzione. Nel Capitolo 2 hai visto che da $a_1$ ad $a_n$ la progressione compie $n - 1$ passi. Quindi $n = \frac{a_n - a_1}{d} + 1$.

::: example ex:gau-count (La somma $5 + 8 + 11 + \dots + 95$)
La ragione è 3. Da 5 a 95 la progressione cresce di 90, cioè di $\frac{90}{3} = 30$ passi. Quindi ha $30 + 1 = 31$ termini, e la somma è $\frac{31(5 + 95)}{2} = 1550$.

 Allo stesso modo, i multipli di 7 a due cifre sono $14, 21, \dots, 98$. Compiono $\frac{98 - 14}{7} = 12$ passi, quindi sono 13 e la loro somma è $\frac{13(14 + 98)}{2} = 728$.
:::

::: pitfall pit:gau-steps (I passi non sono i termini)
Ana scrive: «Da 5 a 95 con passi di 3 ci sono $\frac{95 - 5}{3} = 30$ termini, quindi la somma è $\frac{30 \cdot 100}{2} = 1500$.» Ha contato i passi, non i termini. Una staccionata con 30 spazi ha 31 pali. Prova la regola su un caso breve: da 5 a 11 con passi di 3 ci sono i 3 termini 5, 8, 11, ma solo 2 passi.
:::

## Le somme seguono una regola di secondo grado

Sviluppiamo la seconda forma del @thm:gau-sum:
$$ S_n = \frac{d}{2} n^2 + \left(a_1 - \frac{d}{2}\right) n. $$
Quindi $S_n = pn^2 + qn$ con numeri fissi $p$ e $q$. La regola è di secondo grado in $n$, senza termine noto. Vale anche il viceversa.

::: proposition prop:gau-quadratic (Somme con una regola di secondo grado)
Siano $p$ e $q$ dei numeri. Se le somme di una successione sono $S_n = pn^2 + qn$ per ogni $n \ge 1$, allora la successione è aritmetica, con $a_1 = p + q$ e ragione $d = 2p$.
:::

::: proof
Prima di tutto, $a_1 = S_1 = p + q$. Per $n \ge 2$,
$$ a_n = S_n - S_{n - 1} = pn^2 + qn - p(n - 1)^2 - q(n - 1) = 2pn - p + q. $$
Questo dà anche $a_1 = p + q$ per $n = 1$. Inoltre $a_{n + 1} - a_n = 2p(n + 1) - 2pn = 2p$ per ogni $n$, quindi la successione è aritmetica con ragione $2p$.
:::

Per esempio, se $S_n = 3n^2 + n$, allora $a_1 = 4$, $d = 6$, e la successione è $4, 10, 16, \dots$. Verifica: $S_2 = 3 \cdot 4 + 2 = 14 = 4 + 10$.

::: example ex:gau-largest (Quando la somma è massima?)
La successione $19, 17, 15, \dots$ ha $a_1 = 19$ e $d = -2$. Le sue somme sono
$$ S_n = \frac{n\left(38 - 2(n - 1)\right)}{2} = n(20 - n) = 20n - n^2. $$
I termini sono positivi fino ad $a_{10} = 1$, e negativi da $a_{11} = -1$ in poi. Quindi le somme crescono fino a $S_{10}$ e poi decrescono. La somma massima è $S_{10} = 10 \cdot 10 = 100$. Poiché $S_{20} = 0$, i 20 termini si annullano a coppie, come $19 + (-19)$. La @fig:gau-parabola mostra le somme come punti su una parabola.
:::

::: figure fig:gau-parabola {fig=s20-gau-parabola width=0.85}
Le somme $S_n = 20n - n^2$ della successione $19, 17, 15, \dots$ da $n = 1$ a 21. I punti stanno sulla parabola $y = 20x - x^2$. Salgono fino alla somma massima $S_{10} = 100$, ricadono a $S_{20} = 0$ e scendono sotto 0.
:::

::: check chk:gau-arith-series
1. Calcola $2 + 6 + 10 + \dots + 98$.
2. Una progressione aritmetica ha $a_1 = 7$ e $d = 4$. Calcola $S_{20}$.
3. Le somme di una successione sono $S_n = 2n^2 + 5n$. Calcola $a_1$, $d$ e $a_{10}$.
4. Quanti termini ha la successione $12, 17, 22, \dots, 497$?
:::
