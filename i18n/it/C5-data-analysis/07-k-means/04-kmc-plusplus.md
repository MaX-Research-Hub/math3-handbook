---
title: k-means++
source: content/C5-data-analysis/07-k-means/04-kmc-plusplus.md
source_hash: "2a568333"
translator: agent
reviewed_by: ""
---

Un avvio uniforme colloca i centri dove i punti sono densi. Un buon avvio dovrebbe raggiungere anche i gruppi piccoli e lontani. Arthur e Vassilvitskii hanno proposto di scegliere ogni nuovo centro con una probabilità che cresce con la sua distanza dai centri scelti finora [@arthur2007].

::: definition def:kmc-plusplus (Inizializzazione k-means++)
Sia $M$ un insieme non vuoto di centri. Per un punto $x$ sia $D(x) = \min_{m \in M} \lVert x - m \rVert$. L'inizializzazione **k-means++** sceglie $k$ centri tra i punti. Il primo centro è un punto scelto in modo uniforme. Finché sono stati scelti meno di $k$ centri, il centro successivo è $x_i$ con probabilità
$$ \frac{D(x_i)^2}{\sum_{l=1}^{n} D(x_l)^2} , $$ {#eq:kmc-d2}
dove $D$ si riferisce ai centri scelti finora. Questa regola è chiamata campionamento $D^2$.
:::

::: lean def:kmc-plusplus
:::

Un punto che è già un centro ha $D = 0$, quindi non viene mai scelto due volte. Se tutti i $D(x_l)$ sono 0, i punti distinti sono meno di $k$ e un programma si ferma. L'algoritmo di Lloyd parte quindi dai $k$ semi.

::: algorithm alg:kmc-plusplus (Inizializzazione k-means++)
1. scegli $c$ in modo uniforme da $\{1, \dots, n\}$ e poni $M \leftarrow (x_c)$
2. $d_i \leftarrow \lVert x_i - x_c \rVert^2$ per $i = 1, \dots, n$
3. finché $M$ ha meno di $k$ centri:
4. | estrai $u$ in modo uniforme da $[0, d_1 + \dots + d_n)$
5. | poni $c \leftarrow$ il più piccolo indice con $d_1 + \dots + d_c > u$
6. | aggiungi $x_c$ a $M$ e poni $d_i \leftarrow \min(d_i, \lVert x_i - x_c \rVert^2)$ per ogni $i$
7. restituisci $M$
:::

Le righe 4 e 5 estraggono $c$ con l'@eq:kmc-d2, usando le somme cumulative dei $d_i$. La riga 6 mantiene aggiornato $d_i = D(x_i)^2$, così l'inizializzazione costa $O(nkp)$ operazioni, quanto un passo dell'algoritmo di Lloyd. La funzione `SeedPlusPlus` del pacchetto `cluster` segue le righe.

```go file=examples/C5/cluster/kmeans.go region=kmc-plusplus
n := len(X)
M := [][]float64{append([]float64(nil), X[r.Intn(n)]...)}
d2 := make([]float64, n)
for i, x := range X {
    d2[i] = SqDist(x, M[0])
}
cum := make([]float64, n)
for len(M) < k {
    total := 0.0
    for i := range d2 {
        total += d2[i]
        cum[i] = total
    }
    u, c := r.Float()*total, 0
    for c < n-1 && cum[c] <= u { // the first point with cum[c] > u
        c++
    }
    M = append(M, append([]float64(nil), X[c]...))
    for i, x := range X {
        d2[i] = math.Min(d2[i], SqDist(x, X[c]))
    }
}
```

## La garanzia

::: theorem thm:kmc-plusplus (Arthur e Vassilvitskii) {lean="none: Mathlib has no model of the k-means++ seeding as a random sequence of centres, over which the proof runs its induction; lem:kmc-uncovered-cluster is stated for one step"}
Sia $M$ l'insieme dei $k$ centri dell'inizializzazione k-means++. Allora
$$ E \, \varphi(M) \le 8 (\ln k + 2) \, W_k . $$
:::

Enunciamo il teorema senza dimostrazione, e l'@exr:kmc-plusplus segue la dimostrazione. La stima riguarda i semi prima dell'algoritmo di Lloyd. L'algoritmo di Lloyd può solo ridurre il costo, per la parte 1 del @thm:kmc-lloyd-terminates, poiché $\varphi$ dei semi è il costo della prima partizione rispetto ai semi. Arthur e Vassilvitskii forniscono anche dati per cui il fattore di ordine $\log k$ è necessario. Nessuna stima analoga vale per l'inizializzazione uniforme. Due gruppi vicini e un punto lontano possono rendere il rapporto grande quanto si vuole (@chk:kmc-plusplus).

La dimostrazione si basa su due lemmi relativi a un cluster $A$ di una partizione ottima. Per un insieme $A$ di indici e centri $M$, poni $\varphi_A(M) = \sum_{i \in A} \min_{m \in M} \lVert x_i - m \rVert^2$, la parte di $\varphi(M)$ che proviene da $A$. Il primo lemma riguarda il primo centro, che è uniforme.

::: lemma lem:kmc-first-centre (Il primo centro)
Sia $A$ un insieme non vuoto di indici e sia $a$ scelto in modo uniforme da $A$. Allora $E \, \varphi_A(\{x_a\}) = 2 W(A)$.
:::

::: proof
Per l'@eq:kmc-pairs,
$$ E \, \varphi_A(\{x_a\}) = \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2 = 2 W(A) . $$
:::

::: lean lem:kmc-first-centre
:::

Il secondo lemma dice che un centro successivo ottiene quasi lo stesso risultato, benché sia estratto con l'@eq:kmc-d2 e non in modo uniforme. Dato che il campionamento $D^2$ sceglie un punto di $A$, il punto è $x_a$ con probabilità $D(x_a)^2 / \sum_{i \in A} D(x_i)^2$.

::: lemma lem:kmc-uncovered-cluster (Un cluster senza un centro)
Sia $M$ un insieme di centri e $A$ un insieme di indici con $\sum_{i \in A} D(x_i)^2 > 0$. Scegli $a \in A$ con probabilità $D(x_a)^2 / \sum_{i \in A} D(x_i)^2$. Allora
$$ E \, \varphi_A(M \cup \{x_a\}) \le 8 W(A) . $$
:::

::: proof
Dopo che $x_a$ entra tra i centri, il punto $x_i$ costa $\min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2$. Fissa $a$. Per ogni $l \in A$, la disuguaglianza triangolare dà $D(x_a) \le D(x_l) + \lVert x_l - x_a \rVert$, e $(s + t)^2 \le 2 s^2 + 2 t^2$ dà $D(x_a)^2 \le 2 D(x_l)^2 + 2 \lVert x_l - x_a \rVert^2$. La media su $l \in A$ è
$$ D(x_a)^2 \le \frac{2}{|A|} \sum_{l \in A} D(x_l)^2 + \frac{2}{|A|} \sum_{l \in A} \lVert x_l - x_a \rVert^2 . $$
Poni $\Sigma = \sum_{l \in A} D(x_l)^2$. Allora
$$ E \, \varphi_A(M \cup \{x_a\}) = \sum_{a \in A} \frac{D(x_a)^2}{\Sigma} \sum_{i \in A} \min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2 . $$
Sostituisci $D(x_a)^2$ con la sua stima. Nella prima parte maggiora il minimo con $\lVert x_i - x_a \rVert^2$, e nella seconda con $D(x_i)^2$. La prima parte diventa $\frac{2}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2$. Nella seconda parte il fattore $\sum_{i \in A} D(x_i)^2 = \Sigma$ si semplifica, e si ottiene $\frac{2}{|A|} \sum_{a \in A} \sum_{l \in A} \lVert x_l - x_a \rVert^2$. Per l'@eq:kmc-pairs ogni parte vale $2 \cdot 2 W(A)$, quindi la somma è al massimo $8 W(A)$.
:::

::: lean lem:kmc-uncovered-cluster
:::

Il teorema segue dai lemmi per induzione sul numero dei cluster ottimali privi di un centro. Un'estrazione può cadere in un cluster che ha già un centro, e queste estrazioni sprecate moltiplicano il fattore 8 per $1 + H_{k-1}$, con il numero armonico $H_{k-1} = 1 + \frac12 + \dots + \frac{1}{k-1} \le 1 + \ln k$. Questo dà $8 (\ln k + 2)$.

## Una prova con un ottimo noto

Per confrontare le inizializzazioni servono dati il cui ottimo sia noto. I dati simulati della @fig:kmc-plusplus hanno nove gruppi da 10 a 50 punti, di 5 in 5, in tutto 270, uniformi in dischi di raggio 1 attorno ai punti $(20 i, 20 j)$ per $i, j = 0, 1, 2$. I gruppi hanno $W^* = 130.36$ e due punti di gruppi diversi distano almeno $\Delta = 18.13$.

I gruppi sono la partizione ottimale per $k = 9$. Considera una partizione in al massimo nove cluster. Se ogni cluster è contenuto in un solo gruppo, allora ogni gruppo richiede un proprio cluster e la partizione coincide con i gruppi. Altrimenti un certo cluster $C$ contiene punti di almeno due gruppi. Sia $q$ il numero massimo di suoi punti appartenenti a un gruppo. Almeno $|C|(|C| - q)$ coppie ordinate di $C$ provengono da gruppi diversi, ciascuna con distanza al quadrato almeno $\Delta^2$. Per l'@eq:kmc-pairs,
$$ W(C) \ge \frac{1}{2 |C|} \, |C| (|C| - q) \, \Delta^2 \ge \frac{\Delta^2}{2} = 164.41 > W^* . $$

La @fig:kmc-plusplus esegue l'algoritmo di Lloyd 100 volte a partire da semi uniformi e 100 volte a partire da semi k-means++. I semi uniformi raggiungono l'ottimo in 4 esecuzioni. Il loro rapporto medio rispetto a $W^*$ è 63.56 e il peggiore è 176.34. I semi k-means++ lo raggiungono in 94 esecuzioni, con rapporto medio 2.16 e peggiore 22.57. I semi k-means++ costano in media $4.29 W^*$ prima che l'algoritmo di Lloyd cominci, ben al disotto della stima $8 (\ln 9 + 2) = 33.58$ del @thm:kmc-plusplus. I semi uniformi costano in media $243.65 W^*$.

::: figure fig:kmc-plusplus {fig=c5-kmc-plusplus width=0.8}
Il rapporto $W / W^*$ tra il costo finale dell'algoritmo di Lloyd e l'ottimo, per 100 esecuzioni da semi uniformi e 100 esecuzioni da semi k-means++, su scala logaritmica. Ogni scatola copre la metà centrale dei rapporti, con la mediana indicata da una linea e i baffi che arrivano al rapporto minimo e a quello massimo. I punti sono i 100 rapporti. Le mediane sono 57.67 e 1.
:::

::: check chk:kmc-plusplus
1. I centri scelti finora sono 0 e 10 sulla retta, e gli altri punti sono 1, 4 e 9. Trova la probabilità con cui il campionamento $D^2$ sceglie ogni punto.
2. Perché la stima del @thm:kmc-plusplus vale ancora dopo che l'algoritmo di Lloyd è stato eseguito a partire dai semi?
3. I dati sono $m$ punti in 0, $m$ punti in 1 e un punto in $L$, con $k = 2$ e $L$ grande. Trova $W_2$. Dimostra che due semi uniformi tralasciano il punto in $L$ con probabilità $(2m - 1)/(2m + 1)$ e che in tal caso i semi costano almeno $(L - 1)^2$.
:::
