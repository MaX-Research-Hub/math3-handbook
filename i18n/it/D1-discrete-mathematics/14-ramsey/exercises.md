---
title: Esercizi
source: content/D1-discrete-mathematics/14-ramsey/exercises.md
source_hash: "096ca407"
translator: agent
reviewed_by: ""
---

::: exercise exr:ram-small-values {level=1}
1. Dimostra che $R(s, t) \le R(s', t')$ quando $s \le s'$ e $t \le t'$.
2. Generalizza l'@ex:ram-blocks: usa $t - 1$ blocchi di $s - 1$ vertici per dimostrare che $R(s, t) > (s - 1)(t - 1)$.
3. Stima $R(3, 5)$ dall'alto con l'@eq:ram-recursion e dal basso con la parte 2. Confronta entrambe le stime con la @fig:ramsey-table.
:::

::: exercise exr:ram-petersen {level=1}
Il grafo di Petersen ha i vertici esterni $0, \dots, 4$ con gli archi $\{i, i + 1 \bmod 5\}$, i vertici interni $5, \dots, 9$ con gli archi $\{5 + i, 5 + (i + 2 \bmod 5)\}$, e i raggi $\{i, 5 + i\}$.

1. Dimostra che il grafo di Petersen non ha triangoli.
2. Trova un insieme indipendente di cardinalità 4 in esso.
3. Dimostra che non ha un insieme indipendente di cardinalità 5. (Un insieme indipendente ha al più 2 vertici esterni e al più 2 vertici interni.)
4. Colora di rosso gli archi del grafo di Petersen e di blu gli altri archi di $K_{10}$. Che cosa dimostra questa colorazione riguardo a $R(3, 5)$?
:::

::: exercise exr:ram-schur-small {level=1}
1. Dividi $\{1, \dots, 8\}$ in tre insiemi privi di somme.
2. L'insieme delle potenze di 2, $\{1, 2, 4, 8, \dots\}$, è privo di somme? E l'insieme delle potenze di 3?
3. Dimostra che $\{n + 1, \dots, 2n + 1\}$ è un sottoinsieme privo di somme di $\{1, \dots, 2n + 1\}$ con $n + 1$ elementi.
:::

::: exercise exr:ram-infinite-examples {level=1}
Colora la coppia $\{i, j\}$ di interi positivi distinti nel modo seguente. In ogni caso, trova un insieme monocromatico infinito e stabilisci se esiste un insieme infinito nell'altro colore.

1. Rosso se $3$ divide $j - i$, blu altrimenti.
2. Rosso se $i + j$ è un numero primo, blu altrimenti.
3. Rosso se $i$ e $j$ hanno lo stesso numero di cifre decimali, blu altrimenti.
:::

::: exercise exr:ram-binomial-bound {level=2}
1. Dimostra con l'@eq:ram-binomial che $R(3, t) \le t(t + 1)/2$ per $t \ge 1$.
2. Calcola questa stima per $t = 4, 5, 6$ e confrontala con i valori $R(3, 4) = 9$, $R(3, 5) = 14$ e $R(3, 6) = 18$.
3. Dimostra che $\binom{2m}{m} \ge 4^m / (2m + 1)$. Concludi che l'@eq:ram-binomial per $s = t = k$ non può dare una stima della forma $c^k$ con $c < 4$.
:::

::: exercise exr:ram-multicolor-bound {level=2}
1. Dimostra per induzione su $r$ che l'@eq:ram-triangle-colors dà $R_r(3) \le 3 \cdot r!$ per ogni $r \ge 1$.
2. Calcola le stime che l'@eq:ram-triangle-colors dà per $R_4(3)$ e $R_5(3)$ e confrontale con $3 \cdot 4!$ e $3 \cdot 5!$.
3. Deduci dal @thm:schur che ogni colorazione di $\{1, \dots, 3 \cdot r! - 1\}$ con $r$ colori ha $x$, $y$ e $x + y$ di uno stesso colore.
:::

::: exercise exr:ram-erdos-small {level=2}
La dimostrazione del @thm:erdos-lower-bound funziona per ogni $n$ con $\binom{n}{k} \, 2^{1 - \binom{k}{2}} < 1$.

1. Per $k = 4$, trova il più grande $n$ tale che $\binom{n}{4} \, 2^{-5} < 1$. Quale stima dal basso per $R(4, 4)$ ne deriva? Confrontala con $2^{k/2}$ e con $R(4, 4) = 18$.
2. Fai lo stesso per $k = 5$.
3. Usa $\binom{n}{k} \le n^k / k!$ e $k! \ge (k/e)^k$ per far vedere che la dimostrazione per conteggio dà $R(k, k) > k \, 2^{k/2} / (2e)$ per $k \ge 3$. Di quanto migliora il @thm:erdos-lower-bound?
:::

::: exercise exr:ram-sum-free-size {level=2}
Sia $A \subseteq \{1, \dots, N\}$ un insieme privo di somme e sia $m$ l'elemento massimo di $A$.

1. Dimostra che i numeri $m - a$ con $a \in A$ e $a < m$ non appartengono ad $A$.
2. Deduci che $2|A| - 1 \le m \le N$, quindi $|A| \le (N + 1)/2$.
3. Trova tutti i sottoinsiemi privi di somme di $\{1, \dots, 5\}$ con 3 elementi.
:::

::: exercise exr:ram-search {level=2 compute=true}
Il pacchetto Go `examples/D1/ramsey` contiene la funzione `Search` dell'@alg:ramsey-search e la funzione `Paley`.

1. Esegui `Search` per $(s, t) = (3, 4)$ su $K_8$ e su $K_9$, e per $(3, 5)$ su $K_{13}$. Che cosa dimostrano i risultati?
2. I quadrati modulo 17 sono $1, 2, 4, 8, 9, 13, 15, 16$. Il grafo di Paley $P_{17}$ ha i vertici $0, \dots, 16$, e $i$ e $j$ sono uniti da un arco quando $j - i$ è un quadrato modulo 17. Spiega perché questa regola non dipende dall'ordine di $i$ e $j$.
3. Usa il programma per verificare che $P_{17}$ non ha né clique né insiemi indipendenti di cardinalità 4. Concludi che $R(4, 4) = 18$, con la stima $R(4, 4) \le 18$ dell'@eq:ram-recursion.
:::

::: exercise exr:ram-lean {level=2 lean=true}
Le colorazioni finite possono essere verificate da un computer, e il comando `decide` di Lean lo fa all'interno di una dimostrazione.

1. Definisci la colorazione dell'@ex:ram-k5 come funzione `pent : Fin 5 → Fin 5 → Bool`, dove `true` significa rosso. Dimostra con `decide` che tre vertici distinti non formano mai un triangolo monocromatico.
2. Definisci la colorazione della @fig:schur-coloring come funzione sui numeri naturali. Dimostra con `decide` che per nessuna coppia $x, y \ge 1$ con $x + y \le 13$ si ha $x$, $y$ e $x + y$ dello stesso colore.
3. Perché lo stesso metodo non può dimostrare in pratica che $R(4, 5) \le 25$?
:::

::: lean exr:ram-lean
:::

::: exercise exr:ram-infinite-monotone {level=2}
1. Deduci la @prop:pig-infinite-monotone dalla @prop:ramsey-infinite-pairs.
2. Usa il teorema di Ramsey infinito con tre colori per dimostrare: ogni successione di numeri reali ha una sottosuccessione infinita strettamente crescente, strettamente decrescente o costante.
3. Da' una successione che non ha una sottosuccessione infinita strettamente crescente né una sottosuccessione infinita costante.
:::

::: exercise exr:ram-r34 {level=3}
In questo esercizio dimostri che $R(3, 4) = 9$.

1. Considera una colorazione di $K_9$ senza triangolo rosso e senza $K_4$ blu. Dimostra che ogni vertice ha al più 3 archi rossi e al più 5 archi blu.
2. Deduci che ogni vertice ha esattamente 3 archi rossi e usa il lemma delle strette di mano (@thm:handshake) per giungere a una contraddizione. Quindi $R(3, 4) \le 9$.
3. Colora gli archi di $K_8$ sui vertici $0, \dots, 7$: l'arco $\{i, j\}$ è rosso se $j - i \equiv \pm 1$ oppure $4 \pmod 8$. Dimostra che non esiste un triangolo rosso né un $K_4$ blu. Quindi $R(3, 4) > 8$.
4. Generalizza la parte 2: se $R(s - 1, t)$ e $R(s, t - 1)$ sono entrambi pari, allora $R(s, t) \le R(s - 1, t) + R(s, t - 1) - 1$.
:::

::: exercise exr:ram-goodman {level=3}
Colora gli archi di $K_6$ in rosso e blu. Chiama «angolo» una coppia di archi con un vertice comune e «misto» un angolo i cui due archi hanno colori diversi.

1. Un vertice con $r$ archi rossi ha $r(5 - r)$ angoli misti. Dimostra che questo numero è al più 6.
2. Dimostra che un triangolo non monocromatico ha esattamente due angoli misti, e un triangolo monocromatico non ne ha alcuno.
3. Deduci che al più 18 dei 20 triangoli non sono monocromatici, quindi ogni colorazione ha almeno due triangoli monocromatici.
4. Trova una colorazione di $K_6$ con esattamente due triangoli monocromatici.
:::

::: exercise exr:ram-vdw-9 {level=3}
Dimostra che $W(2, 3) = 9$: ogni colorazione di $\{1, \dots, 9\}$ in rosso e blu ha una progressione aritmetica monocromatica di 3 termini. Con l'@ex:ram-vdw questo dà il valore esatto.
:::

::: exercise exr:ram-r333 {level=4}
Greenwood e Gleason trovarono una colorazione di $K_{16}$ con tre colori e senza triangolo monocromatico. Considera il campo $\mathbb{F}_{16}$ con 16 elementi come insieme dei vertici. I cubi non nulli formano un sottogruppo $C$ di ordine 5 del gruppo moltiplicativo, e il gruppo moltiplicativo è l'unione delle tre classi laterali $C$, $gC$ e $g^2 C$ per un generatore $g$.

1. Colora l'arco $\{x, y\}$ con la classe laterale che contiene $x - y$. Spiega perché il colore non dipende dall'ordine di $x$ e $y$.
2. Dimostra che esiste un triangolo monocromatico se e solo se esistono $a, b \in C$ con $a + b \in C$.
3. Dimostra che non esistono tali $a$ e $b$. Concludi che $R(3, 3, 3) = 17$.
:::

## Parliamone

- La dimostrazione del @thm:erdos-lower-bound mostra che quasi ogni colorazione è buona, ma non ne dà una esplicita. Discuti se una dimostrazione così ti dice qualcosa sulla colorazione, e se la trovi convincente quanto una costruzione.
- Un computer ha dimostrato che $R(4, 5) = 25$ e $S(5) = 160$ mediante ricerche troppo ampie perché una persona possa verificarle. Discuti che cosa rende affidabile un risultato del genere e che cosa aggiungerebbe una verifica con un assistente di dimostrazione.
- «Il disordine completo è impossibile.» Trova un enunciato nella vita quotidiana o in un'altra disciplina con la forma del teorema di Ramsey. Indica che cosa gioca il ruolo dei colori e dell'insieme monocromatico.
