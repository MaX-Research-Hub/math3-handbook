---
title: Il principio dei cassetti infinito
source: content/D1-discrete-mathematics/04-pigeonhole/06-infinite-pigeonhole.md
source_hash: "545815db"
translator: agent
reviewed_by: ""
---

Metti infiniti oggetti in un numero finito di scatole. Allora qualche scatola ne riceve infiniti. Questa è la forma infinita del principio. Non conta nulla, ma ha la stessa forma del @thm:pigeonhole, ed è il primo passo della teoria di Ramsey nel Capitolo 14.

::: theorem thm:pigeonhole-infinite (Principio dei cassetti infinito)
Sia $A$ un [[infinite-set|insieme infinito]], $B$ un [[finite-set|insieme]] finito e $f : A \to B$ una funzione. Allora qualche fibra $f^{-1}(b)$ con $b \in B$ è infinita.
:::

::: lean thm:pigeonhole-infinite
:::

Questo è il **principio dei cassetti infinito**. In altre parole: un'unione finita di insiemi finiti è finita.

::: proof
Supponi che ogni fibra $f^{-1}(b)$ sia finita. Le fibre sono a due a due disgiunte e la loro unione è $A$, quindi per il @thm:sum-rule l'insieme $A$ è finito con $\lvert A \rvert = \sum_{b \in B} \lvert f^{-1}(b) \rvert$. Questo contraddice l'ipotesi che $A$ sia infinito.
:::

La dimostrazione non dice quale fibra sia infinita, e spesso nessuno lo sa. Scrivi le cifre decimali di $\pi = 3.14159\ldots$. Ci sono infiniti posti e dieci cifre, quindi qualche cifra compare in infiniti posti. Poiché $\pi$ è irrazionale, il suo sviluppo decimale non termina con un blocco ripetuto, quindi almeno due cifre compaiono infinite volte. Ma nessuno ha dimostrato che la cifra 7 compaia infinite volte. Mathlib enuncia il @thm:pigeonhole-infinite come `Finite.exists_infinite_fiber`.

Per le successioni, il teorema si legge così.

::: corollary cor:pig-constant-subsequence (Una sottosuccessione costante)
Sia $(a_n)_{n \ge 1}$ una successione che prende solo un numero finito di valori. Allora $(a_n)$ ha una sottosuccessione costante.
:::

::: proof
Applica il @thm:pigeonhole-infinite all'applicazione $n \mapsto a_n$ dagli interi positivi all'insieme finito dei valori. Qualche valore $v$ ha una fibra infinita $\{n_1 < n_2 < n_3 < \cdots\}$, e $a_{n_1}, a_{n_2}, \dots$ è una sottosuccessione con tutti i termini uguali a $v$.
:::

::: lean cor:pig-constant-subsequence
:::

## Sottosuccessioni monotone infinite

Il teorema di Erdős-Szekeres ha una forma infinita. La sua dimostrazione usa il @thm:pigeonhole-infinite più e più volte, e questo uso ripetuto è lo schema del teorema di Ramsey infinito nel Capitolo 14.

::: proposition prop:pig-infinite-monotone (Sottosuccessioni monotone infinite)
Ogni successione $(a_n)_{n \ge 1}$ di numeri reali ha una sottosuccessione strettamente crescente oppure una sottosuccessione non crescente.
:::

::: proof
Per indici $i < j$ chiama la coppia $(i, j)$ *in crescita* se $a_i < a_j$ e *in calo* se $a_i \ge a_j$. Scegli gli indici $i_1 < i_2 < \cdots$ e gli insiemi infiniti $S_0 \supseteq S_1 \supseteq \cdots$ passo per passo.

Parti da $S_0 = \{1, 2, 3, \dots\}$. Al passo $k \ge 1$ sia $i_k$ l'elemento minimo di $S_{k-1}$. Ogni $j$ in $S_{k-1}$ con $j > i_k$ rende la coppia $(i_k, j)$ in crescita o in calo; questa è un'applicazione da un insieme infinito a un insieme di due colori. Per il @thm:pigeonhole-infinite un colore, chiamiamolo $c_k$, ha una fibra infinita, e sia $S_k$ quella fibra. Allora $S_k \subseteq S_{k-1}$, tutti gli elementi di $S_k$ sono maggiori di $i_k$, e la coppia $(i_k, j)$ ha il colore $c_k$ per ogni $j \in S_k$.

Poiché $i_l \in S_{l-1} \subseteq S_k$ per $l > k$, ogni coppia $(i_k, i_l)$ con $k < l$ ha il colore $c_k$: il colore dipende solo dal primo indice. Applica ora ancora una volta il @thm:pigeonhole-infinite, all'applicazione $k \mapsto c_k$. Qualche colore $c$ è il colore $c_k$ per infiniti $k$, diciamo $k_1 < k_2 < \cdots$. Se $c$ è in crescita, allora $a_{i_{k_1}} < a_{i_{k_2}} < \cdots$; se $c$ è in calo, allora $a_{i_{k_1}} \ge a_{i_{k_2}} \ge \cdots$.
:::

::: lean prop:pig-infinite-monotone
:::

N1, Capitolo 3, dimostra lo stesso fatto con i picchi, cioè i termini maggiori o uguali a ogni termine successivo, e lo usa per il teorema di Bolzano-Weierstrass. La dimostrazione qui non usa alcun ordine sui numeri reali oltre al confronto tra due termini, quindi funziona per qualsiasi regola che assegni a ogni coppia uno tra due colori. Questo è il teorema di Ramsey infinito per le coppie, e il Capitolo 14 lo dimostra con gli stessi passaggi.

Il @thm:erdos-szekeres è una forma finita della proposizione, con una stima esplicita: $rs + 1$ termini bastano. La forma infinita non ha nessuna stima da enunciare. Nel Capitolo 14 le due forme si ritrovano insieme nei numeri di Ramsey.

::: check chk:pig-infinite
1. Dimostra che tra infiniti interi, infiniti hanno lo stesso resto nella divisione per 7.
2. Il @thm:pigeonhole-infinite vale quando $B$ è infinito? Fai un esempio.
3. Segui la dimostrazione della @prop:pig-infinite-monotone per tre passi su $a_n = (-1)^n/n$. Quali colori $c_1, c_2, c_3$ si ottengono, e quale sottosuccessione monotona fornisce la dimostrazione?
:::
