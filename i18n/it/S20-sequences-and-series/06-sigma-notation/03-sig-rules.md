---
title: "Regole per le somme"
source: content/S20-sequences-and-series/06-sigma-notation/03-sig-rules.md
source_hash: "32abade8"
translator: agent
reviewed_by: ""
---

Una somma lunga è spesso composta da somme più semplici che conosciamo. Le regole di questa sezione scompongono una somma. Ogni regola è una proprietà dell'addizione o della moltiplicazione, vista nei volumi da S1 a S10, usata molte volte insieme.

## Costanti e fattori

::: proposition prop:sig-constant (Un termine costante)
Per ogni numero $c$ e ogni numero intero $n \ge 1$,
$$ \sum_{k=1}^{n} c = nc. $$
:::

::: proof
La somma ha $n$ termini per la @prop:sig-count, e ogni termine è $c$. Una somma di $n$ termini tutti uguali a $c$ è $n \cdot c$.
:::

::: proposition prop:sig-factor (Un fattore comune)
Per ogni numero $c$,
$$ \sum_{k=m}^{n} c\,a_k = c \sum_{k=m}^{n} a_k. $$
:::

::: proof
Il primo membro è $c a_m + c a_{m+1} + \dots + c a_n$. Per la proprietà distributiva è uguale a $c(a_m + a_{m+1} + \dots + a_n)$, che è il secondo membro.
:::

Quindi un fattore che non dipende dall'indice si può portare fuori dalla somma. Per esempio, $\sum_{k=1}^{10} 5k = 5 \sum_{k=1}^{10} k = 5 \cdot 55 = 275$. Un fattore che contiene l'indice non si può portare fuori: $\sum_{k=1}^{3} k \cdot k$ è $1 + 4 + 9 = 14$, ma $3 \sum_{k=1}^{3} k = 18$.

## Una somma di due somme

::: proposition prop:sig-add (Una somma di due somme)
$$ \sum_{k=m}^{n} \left(a_k + b_k\right) = \sum_{k=m}^{n} a_k + \sum_{k=m}^{n} b_k. $$
Lo stesso vale con $-$ al posto di $+$ nei due membri.
:::

::: proof
Il primo membro è $(a_m + b_m) + (a_{m+1} + b_{m+1}) + \dots + (a_n + b_n)$. L'addizione non dipende dall'ordine né dalle parentesi. Quindi possiamo prima sommare tutti gli $a_k$, poi tutti i $b_k$, e infine sommare i due risultati. Per il caso $-$, si usa $a_k - b_k = a_k + (-1)b_k$ e la @prop:sig-factor.
:::

La @fig:sig-add mostra la regola con le barre. Ogni colonna ha una parte scura $a_k$ e una parte chiara $b_k$ sopra. Possiamo contare l'area totale per colonne, oppure contare tutte le parti scure e poi tutte le parti chiare.

::: figure fig:sig-add {fig=s20-sig-add width=0.65}
Cinque colonne. La colonna $k$ ha una parte scura $a_k = k$ e una parte chiara $b_k = 2$ sopra. L'area totale è $\sum_{k=1}^{5} (k + 2) = 25$. Le parti scure danno $\sum_{k=1}^{5} k = 15$, e le parti chiare danno $\sum_{k=1}^{5} 2 = 10$.
:::

Le tre regole insieme dicono che la somma è lineare: per numeri $c$ e $d$,
$$ \sum_{k=m}^{n} \left(c\,a_k + d\,b_k\right) = c\sum_{k=m}^{n} a_k + d\sum_{k=m}^{n} b_k. $$

::: example ex:sig-linear (Usa le regole)
Calcola $\sum_{k=1}^{20} (3k + 2)$. Con le regole,
$$ \sum_{k=1}^{20} (3k + 2) = 3 \sum_{k=1}^{20} k + \sum_{k=1}^{20} 2 = 3 \cdot \frac{20 \cdot 21}{2} + 20 \cdot 2 = 630 + 40 = 670. $$
Verifica con il @thm:gau-sum: i termini vanno da 5 a 62, quindi la somma è $\frac{20(5 + 62)}{2} = 670$.
:::

## Spezzare l'intervallo

::: proposition prop:sig-split (Spezzare l'intervallo)
Per numeri interi $m \le p < n$,
$$ \sum_{k=m}^{n} a_k = \sum_{k=m}^{p} a_k + \sum_{k=p+1}^{n} a_k. $$
:::

::: proof
Il primo membro è $a_m + \dots + a_p + a_{p+1} + \dots + a_n$. Mettiamo tra parentesi i termini fino ad $a_p$ e tra altre parentesi i termini da $a_{p+1}$ in poi. La prima parentesi è la prima somma a destra e la seconda parentesi è la seconda somma.
:::

La regola è utile soprattutto al contrario. Una somma che non parte da 1 è la differenza di due somme che partono da 1:
$$ \sum_{k=p+1}^{n} a_k = \sum_{k=1}^{n} a_k - \sum_{k=1}^{p} a_k. $$
Nota che la seconda somma si ferma a $p$, un termine prima dell'inizio $p + 1$. La @fig:sig-split lo mostra per $\sum_{k=5}^{12} k$.

::: figure fig:sig-split {fig=s20-sig-split width=0.65}
Una scalinata con i gradini $1, 2, \dots, 12$. I gradini chiari da 1 a 4 formano $\sum_{k=1}^{4} k = 10$, e i gradini scuri da 5 a 12 formano $\sum_{k=5}^{12} k$. L'intera scala è $\sum_{k=1}^{12} k = 78$, quindi la parte scura è $78 - 10 = 68$.
:::

::: example ex:sig-middle-range (Da 10 a 50)
$$ \sum_{k=10}^{50} k = \sum_{k=1}^{50} k - \sum_{k=1}^{9} k = \frac{50 \cdot 51}{2} - \frac{9 \cdot 10}{2} = 1275 - 45 = 1230. $$
La risposta $1275 - 55 = 1220$ è sbagliata, perché toglie anche il termine 10. Ci sono $50 - 10 + 1 = 41$ termini, e la loro media è $\frac{10 + 50}{2} = 30$, quindi la somma è $41 \cdot 30 = 1230$.
:::

## Che cosa le regole non dicono

Le regole riguardano somme e fattori costanti. Non esiste una regola per un prodotto di termini, per il quadrato di una somma o per un quoziente.

::: pitfall pit:sig-product (Una somma di prodotti non è un prodotto di somme)
Sara scrive $\sum_{k=1}^{3} k^2 = \left(\sum_{k=1}^{3} k\right)^2$. Il primo membro è $1 + 4 + 9 = 14$, ma il secondo membro è $6^2 = 36$. Allo stesso modo, $\sum a_k b_k$ non è $\left(\sum a_k\right)\left(\sum b_k\right)$ e $\sum \frac{1}{a_k}$ non è $\frac{1}{\sum a_k}$. Basta un [[counterexample|controesempio]] per dimostrare che una regola è falsa.
:::

La @fig:sig-product mostra perché. Sviluppa il prodotto $(a_1 + a_2 + a_3)(b_1 + b_2 + b_3)$. Ogni $a_i$ incontra ogni $b_j$, quindi il prodotto ha 9 termini, uno per ogni cella di una griglia 3 per 3. La somma $a_1 b_1 + a_2 b_2 + a_3 b_3$ ha solo le 3 celle sulla diagonale. Le altre 6 celle mancano.

::: figure fig:sig-product {fig=s20-sig-product width=0.6}
Il prodotto $(a_1 + a_2 + a_3)(b_1 + b_2 + b_3)$ come una griglia di 9 celle. La cella nella riga $i$ e nella colonna $j$ è $a_i b_j$. Le celle scure sulla diagonale formano $\sum_{k=1}^{3} a_k b_k$, solo 3 delle 9 celle.
:::

::: check chk:sig-rules
1. Calcola $\sum_{k=1}^{30} (2k - 1)$ con le regole.
2. Calcola $\sum_{k=21}^{40} k$.
3. Sai che $\sum_{k=1}^{10} a_k = 12$ e $\sum_{k=1}^{10} b_k = 5$. Calcola $\sum_{k=1}^{10} (4a_k - b_k + 1)$.
4. $\sum_{k=1}^{4} (k + 1)^2$ è uguale a $\sum_{k=1}^{4} k^2 + \sum_{k=1}^{4} 1$? Calcola entrambi i membri.
:::
