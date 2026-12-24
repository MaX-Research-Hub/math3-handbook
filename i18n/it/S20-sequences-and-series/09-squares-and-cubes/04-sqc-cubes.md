---
title: "La somma dei cubi"
source: content/S20-sequences-and-series/09-squares-and-cubes/04-sqc-cubes.md
source_hash: "9569e909"
translator: agent
reviewed_by: ""
---

Ora sommiamo i cubi. Scriviamo $C_n = 1^3 + 2^3 + \dots + n^3$ per la somma dei primi $n$ cubi. Le prime somme sono
$$ C_1 = 1, \quad C_2 = 9, \quad C_3 = 36, \quad C_4 = 100, \quad C_5 = 225. $$
Sono i quadrati $1^2, 3^2, 6^2, 10^2, 15^2$, e $1, 3, 6, 10, 15$ sono i numeri triangolari. Quindi congetturiamo che $C_n = T_n^2$. Poiché $T_n = 1 + 2 + \dots + n$, la congettura dice: la somma dei primi $n$ cubi è il quadrato della somma dei primi $n$ numeri interi. Lo dimostriamo in tre modi.

## Righe di numeri dispari

Scrivi i numeri dispari $1, 3, 5, 7, \dots$ in righe di 1, 2, 3, 4, ... numeri, come nella @fig:sqc-nicomachus. Somma ogni riga. Le somme sono i cubi.

::: figure fig:sqc-nicomachus {fig=s20-sqc-nicomachus width=0.6}
I numeri dispari in righe di $1, 2, 3, 4, 5$ numeri. Le somme delle righe sono $1, 8, 27, 64, 125$, i cubi dei numeri da $1$ a $5$.
:::

::: proposition prop:sqc-odd-rows (Una riga di numeri dispari)
Per ogni numero intero $k \ge 1$, i $k$ numeri dispari da $k^2 - k + 1$ a $k^2 + k - 1$ hanno somma $k^3$.
:::

::: proof
I numeri $k^2 - k + 1, k^2 - k + 3, \dots, k^2 + k - 1$ formano una [[arithmetic-sequence|progressione aritmetica]] con ragione 2. Dal primo all'ultimo numero ci sono $\frac{(k^2 + k - 1) - (k^2 - k + 1)}{2} + 1 = k$ termini. Per il @thm:gau-sum, la loro somma è il numero dei termini moltiplicato per la media del primo e dell'ultimo termine: $k \cdot \frac{2k^2}{2} = k^3$.
:::

Le righe si susseguono senza salti. L'ultimo numero della riga $k$ è $k^2 + k - 1$, e il primo numero della riga $k + 1$ è $(k + 1)^2 - (k + 1) + 1 = k^2 + k + 1$, il numero dispari successivo. La riga 1 inizia con 1.

::: theorem thm:sqc-cubes (La somma dei primi n cubi)
Per ogni numero intero $n \ge 1$,
$$ 1^3 + 2^3 + \dots + n^3 = \left(\frac{n(n + 1)}{2}\right)^2 = T_n^2. $$
:::

::: proof
Per la @prop:sqc-odd-rows, $1^3 + 2^3 + \dots + n^3$ è la somma delle prime $n$ righe di numeri dispari. Queste righe contengono $1 + 2 + \dots + n = T_n$ numeri, e sono i primi $T_n$ numeri dispari, poiché le righe si susseguono senza salti. Per la @prop:gau-odd, la somma dei primi $m$ numeri dispari è $m^2$. Con $m = T_n$, la somma è $T_n^2$.
:::

::: example ex:sqc-cubes-ten (Dieci cubi)
$1^3 + 2^3 + \dots + 10^3 = T_{10}^2 = 55^2 = 3025$. I cubi da 11 a 20 hanno somma $T_{20}^2 - T_{10}^2 = 210^2 - 55^2 = 44\,100 - 3025 = 41\,075$.
:::

## Una dimostrazione per induzione

Il passo induttivo per i cubi è breve, perché due numeri triangolari consecutivi hanno per somma un quadrato.

::: proof
Ecco una seconda dimostrazione del @thm:sqc-cubes. [[induction-base|Passo base]]: $1^3 = 1 = T_1^2$. [[induction-step|Passo induttivo]]: supponiamo $C_n = T_n^2$ per un certo $n \ge 1$. Allora $C_{n+1} = T_n^2 + (n + 1)^3$, e dobbiamo dimostrare che è uguale a $T_{n+1}^2$. Per la differenza di due quadrati,
$$ T_{n+1}^2 - T_n^2 = \left(T_{n+1} - T_n\right)\left(T_{n+1} + T_n\right) = (n + 1) \cdot (n + 1)^2 = (n + 1)^3. $$
Qui $T_{n+1} - T_n = n + 1$ è la nuova riga della scala, e $T_n + T_{n+1} = (n + 1)^2$ per la @prop:gau-neighbours. Quindi $C_{n+1} = T_{n+1}^2$, e per induzione il teorema vale per ogni $n \ge 1$.
:::

## Un quadrato di prodotti

Una terza dimostrazione usa la tavola pitagorica. Moltiplica $T_n$ per sé stesso e sviluppa il prodotto:
$$ T_n^2 = (1 + 2 + \dots + n)(1 + 2 + \dots + n) = \sum_{i=1}^{n} \sum_{j=1}^{n} i\,j. $$
Quindi $T_n^2$ è la somma di tutti i numeri nella tavola dei prodotti $i \cdot j$ per $i, j$ da 1 a $n$. Taglia la tavola in strisce a L, come nella @fig:sqc-times-table. La striscia a L numero $k$ contiene la riga $k$ fino alla colonna $k$, e la colonna $k$ sopra la riga $k$.

::: figure fig:sqc-times-table {fig=s20-sqc-times-table width=0.42}
La tavola dei prodotti da 1 a 5, divisa in cinque strisce a L. La striscia a L del 3 contiene $3, 6, 9$ e $6, 3$, con somma 27.
:::

La striscia a L numero $k$ contiene il pezzo di riga $k \cdot 1 + k \cdot 2 + \dots + k \cdot k = k\,T_k$ e il pezzo di colonna $1 \cdot k + 2 \cdot k + \dots + (k - 1) \cdot k = k\,T_{k-1}$. Per la @prop:gau-neighbours, la loro somma è $k\left(T_k + T_{k-1}\right) = k \cdot k^2 = k^3$. L'intera tavola è la somma delle $n$ strisce a L, quindi $T_n^2 = 1^3 + 2^3 + \dots + n^3$.

Lo stesso taglio funziona con le aree. Nella @fig:sqc-gnomon-square un quadrato di lato $T_4 = 10$ è diviso in quattro strisce a L, e la striscia numero $k$ ha larghezza $k$. La striscia a L numero $k$ è composta da $k$ quadrati di lato $k$, quindi la sua area è $k \cdot k^2 = k^3$. Per un $k$ pari, uno dei $k$ quadrati è tagliato in due metà, che si incontrano all'angolo della L.

::: figure fig:sqc-gnomon-square {fig=s20-sqc-gnomon-square width=0.42}
Un quadrato di lato $1 + 2 + 3 + 4 = 10$ suddiviso in strisce a L di larghezza 1, 2, 3, 4. La striscia a L di larghezza $k$ contiene $k$ quadrati di lato $k$. Quindi $10^2 = 1^3 + 2^3 + 3^3 + 4^3$.
:::

## Cubi e quadrati di somme

Il teorema dice che la somma dei cubi di $1, 2, \dots, n$ è il quadrato della loro somma. È un fatto che riguarda i numeri $1, 2, \dots, n$. Non è una regola che vale per tutte le somme.

::: pitfall pit:sqc-cube-rule (La regola dei cubi non è una regola generale)
Tom calcola $2^3 + 3^3 + 4^3$ come $(2 + 3 + 4)^2 = 81$. Ma $8 + 27 + 64 = 99$. La regola $\sum k^3 = \left(\sum k\right)^2$ vale quando la somma parte da 1 e include tutti i numeri interi fino a $n$. Per altri numeri non funziona, proprio come fallisce la somma dei prodotti nel @pit:sig-product. Tom può scrivere la somma come $C_4 - C_1 = 100 - 1 = 99$.
:::

::: check chk:sqc-cubes
1. Calcola $1^3 + 2^3 + \dots + 20^3$.
2. Quali numeri dispari formano la riga 7 della @fig:sqc-nicomachus? Verifica che la loro somma sia $7^3$.
3. Calcola $\sum_{k=6}^{10} k^3$.
4. $C_n$ è un quadrato per ogni $n$? E $P_n$?
:::
