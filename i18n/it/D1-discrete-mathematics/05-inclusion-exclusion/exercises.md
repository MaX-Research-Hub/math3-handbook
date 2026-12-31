---
title: Esercizi
source: content/D1-discrete-mathematics/05-inclusion-exclusion/exercises.md
source_hash: "cde5a8eb"
translator: agent
reviewed_by: ""
---

::: exercise exr:ie-survey {level=1}
In un sondaggio su 50 persone, 28 bevono caffè, 20 bevono tè e 12 bevono entrambi.

1. Quante persone non bevono nessuno dei due?
2. Quante persone bevono caffè ma non tè?
3. Quante persone bevono esattamente uno dei due?
:::

::: exercise exr:ie-divisible-120 {level=1}
Tra i numeri $1, \dots, 120$:

1. Quanti sono divisibili per 2, 3 o 5?
2. Quanti sono divisibili per 4 o 6?
3. Quanti sono divisibili per 6, 10 o 15? (Trova prima ogni intersezione, come nel @pit:ie-intersections.)
:::

::: exercise exr:ie-small-derangements {level=1}
1. Elenca le permutazioni di $[4]$ con esattamente un punto fisso, e verifica che ce ne siano $4 D_3$.
2. Calcola $D_9$ e $D_{10}$ con la @prop:ie-derangement-step, partendo da $D_8 = 14833$.
3. Verifica $D_5$ con l'@eq:ie-derangements.
:::

::: exercise exr:ie-totient-values {level=1}
Calcola $\varphi(45)$, $\varphi(97)$, $\varphi(360)$, $\varphi(1001)$ e $\varphi(1024)$ con il @thm:totient-formula. (Nota che $1001 = 7 \cdot 11 \cdot 13$.)
:::

::: exercise exr:ie-none-of-235 {level=2}
Tra i numeri $1, \dots, 1000$:

1. Quanti non sono divisibili per nessuno tra 2, 3 e 5?
2. Quanti sono divisibili per 2 o 3, ma non per 5?
3. Quanti sono divisibili per esattamente uno tra 2, 3 e 5?
:::

::: exercise exr:ie-derangement-recurrence {level=2}
Dimostra che $D_n = (n - 1)(D_{n-1} + D_{n-2})$ per $n \ge 2$ mediante un conteggio, senza usare l'@eq:ie-derangements. (Suggerimento: sia $\sigma$ una dismutazione di $[n]$ e $i = \sigma(n)$. Distingui il caso $\sigma(i) = n$ dal caso $\sigma(i) \ne n$.)
:::

::: exercise exr:ie-secret-santa {level=2}
Sei amici scrivono ciascuno il proprio nome su una carta, e poi ognuno pesca una carta a caso, con tutte le disposizioni ugualmente probabili.

1. Qual è la probabilità che nessuno peschi il proprio nome?
2. Qual è la probabilità che esattamente una persona peschi il proprio nome?
3. Dimostra che per $n \ge 1$ amici le due probabilità differiscono di $1/n!$.
:::

::: exercise exr:ie-digit-strings {level=2}
1. Quante stringhe di 6 cifre decimali contengono ciascuna delle cifre 1, 2 e 3 almeno una volta?
2. Quante ne contengono almeno una tra 1, 2 e 3?
:::

::: exercise exr:ie-surjection-small {level=2}
1. Calcola $\operatorname{Sur}(7, 3)$ con l'@eq:ie-surjections.
2. Una partizione di $[7]$ in tre blocchi non vuoti ha blocchi di dimensioni 5, 1, 1 oppure 4, 2, 1 oppure 3, 3, 1 oppure 3, 2, 2. Conta le partizioni di ogni tipo, e verifica che diano $S(7, 3) = \operatorname{Sur}(7, 3) / 3!$.
3. In quanti modi 7 lavori diversi possono essere assegnati a 4 operai in modo che ogni operaio riceva almeno un lavoro?
:::

::: exercise exr:ie-derangements-compute {level=2 compute=true}
Scrivi un programma che conti le dismutazioni di $[n]$ per $n \le 9$ elencando tutte le permutazioni, per esempio con la regola della permutazione successiva del Capitolo 2.

1. Confronta i conteggi con l'@eq:ie-derangements e con la @prop:ie-derangement-step.
2. Conta anche le permutazioni di $[n]$ con esattamente $k$ punti fissi, e confronta con l'@ex:ie-fixed-points.
3. Quanto tempo impiega il tuo programma per $n = 9$, $10$ e $11$? Spiega la crescita.
:::

::: exercise exr:ie-totient-lean {level=2 lean=true}
In Lean con Mathlib, `Nat.totient n` è $\varphi(n)$, e `Nat.totient_prime_pow` afferma che per un primo `p` e `0 < n`, `φ (p ^ n) = p ^ (n - 1) * (p - 1)`.

1. Dimostra `Nat.totient 8 = 4` a partire da `Nat.totient_prime_pow` e `Nat.prime_two`.
2. Enuncia in Lean la formula $\varphi(p^a) = p^a - p^{a-1}$ dell'@ex:ie-totient-values, per un primo $p$ e $a \ge 1$, e dimostrala a partire da `Nat.totient_prime_pow`.
:::

::: lean exr:ie-totient-lean
:::

::: exercise exr:ie-exactly-k {level=3}
Mantieni la notazione della Sezione 6, e sia $N_k$ il numero di elementi di $U$ che soddisfano esattamente $k$ delle proprietà.

1. Dimostra che $N_k = \sum_{j=k}^{n} (-1)^{j-k} \binom{j}{k} S_j$. (Suggerimento: un elemento con $m$ proprietà viene contato $\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j}$ volte; usa $\binom{m}{j} \binom{j}{k} = \binom{m}{k} \binom{m-k}{j-k}$.)
2. Applicalo alle permutazioni di $[n]$ con $A_i$ l'insieme delle permutazioni che fissano $i$, e ritrova il conteggio $\binom{n}{k} D_{n-k}$ dell'@ex:ie-fixed-points.
:::

::: exercise exr:ie-surjection-formula {level=3}
1. Ordina le $k^n$ funzioni da $[n]$ a $[k]$ secondo la loro immagine, e dimostra che $k^n = \sum_{j=0}^{k} \binom{k}{j} \operatorname{Sur}(n, j)$.
2. Usa la parte 1 per calcolare $\operatorname{Sur}(n, 1)$, $\operatorname{Sur}(n, 2)$ e $\operatorname{Sur}(n, 3)$ uno dopo l'altro, e confronta con l'@eq:ie-surjections.
3. Dimostra per conteggio che $S(n, n - 1) = \binom{n}{2}$ per $n \ge 2$, e verifica con la @prop:ie-stirling-formula per $n = 4$.
:::

::: exercise exr:ie-totient-product {level=3}
1. Dimostra di nuovo la @prop:pc-phi-multiplicative a partire dal @thm:totient-formula. Dove nella dimostrazione si usa la condizione $\gcd(m, n) = 1$?
2. Dimostra che $\sum_{d \mid n} \varphi(d) = n$, dove la somma è estesa ai divisori positivi $d$ di $n$. (Suggerimento: ordina i numeri $m \in [n]$ secondo $d = \gcd(m, n)$, e mostra che ce ne sono $\varphi(n/d)$ per ogni $d$.)
3. Verifica la parte 2 per $n = 30$.
:::

::: exercise exr:ie-no-successions {level=3}
Quante permutazioni di $[n]$, scritte come parole, non hanno alcuna posizione in cui $i$ sia seguito direttamente da $i + 1$? Per esempio 2143 non ne ha alcuna, mentre 3124 ne ha una, l'1 seguito dal 2.

1. Sia $A_i$ l'insieme delle permutazioni in cui $i + 1$ segue direttamente $i$, per $1 \le i \le n - 1$. Dimostra che $\lvert A_J \rvert = (n - \lvert J \rvert)!$.
2. Deduci che la risposta è $\sum_{j=0}^{n-1} (-1)^j \binom{n-1}{j} (n-j)!$, e calcolala per $n = 4$ e $n = 5$.
:::

::: exercise exr:ie-union-bounds {level=3}
1. Dimostra la stima dell’unione $\lvert A_1 \cup \dots \cup A_n \rvert \le \sum_i \lvert A_i \rvert$ per induzione su $n$, usando la @prop:ie-two-sets.
2. Dimostra $\lvert A_1 \cup \dots \cup A_n \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$ sempre per induzione, e confronta con il @thm:bonferroni per $t = 2$.
3. Mostra che per tre insiemi la disuguaglianza della parte 2 è esatta quando nessun elemento appartiene a tutti e tre. Trova quattro insiemi per cui il secondo membro è negativo.
:::

::: exercise exr:ie-menage {level=4 source=touchard1934}
Il problema del ménage di E. Lucas [@lucas1891]: $n$ coppie di coniugi, con $n \ge 2$, sono sedute a un tavolo rotondo con $2n$ sedie numerate, uomini e donne alternati, e nessuno è seduto accanto al proprio coniuge. Sia $M_n$ il numero di disposizioni.

1. Fai sedere prima le donne, in $2 \cdot n!$ modi. Mostra che gli uomini possono poi essere sistemati in $U_n$ modi, dove $U_n$ conta le permutazioni $\sigma$ di $[n]$ con $\sigma(i) \ne i$ e $\sigma(i) \ne i + 1$ per ogni $i$, con $n + 1$ interpretato come 1.
2. Mostra che $k$ coppie disgiunte a due a due possono essere scelte tra $2n$ punti su una circonferenza, ciascuna coppia formata da due punti vicini, in $\frac{2n}{2n - k} \binom{2n - k}{k}$ modi.
3. Deduci la formula di Touchard
$$ U_n = \sum_{k=0}^{n} (-1)^k \frac{2n}{2n - k} \binom{2n - k}{k} (n - k)! , $$
e calcola $U_3$, $U_4$, $U_5$ e $M_4$.
:::

## Parliamone

- Spiega a un amico perché i segni nell'@eq:ie-general si alternano, usando un singolo elemento e i suoi insiemi come nella @fig:ie-count, prima di mostrare la formula.
- La formula per $D_n$ ha dei segni, ma $D_n$ conta qualcosa. Discutete altri conteggi di questo capitolo in cui una somma con segni dà un intero positivo, e come si potrebbe vederlo senza la formula.
- Nel @thm:totient-formula l'universo è $[n]$ e le proprietà sono «divisibile per $p_i$». Scegli un altro problema di questo capitolo e indica a un compagno il suo universo e le sue proprietà; questi scriverà allora $\lvert A_J \rvert$.
- Quando è meglio interrompere la somma prima, come nella Sezione 6, invece di calcolare tutti i $2^n$ termini? Discuti con un esempio in cui gli insiemi sono grandi.
- La probabilità che nessun ospite riceva il proprio cappello cambia ben poco con il numero degli ospiti. Discuti perché questo è meno strano di quanto appaia a prima vista.
