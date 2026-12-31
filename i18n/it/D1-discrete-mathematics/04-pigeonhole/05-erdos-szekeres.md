---
title: Il teorema di Erdős-Szekeres
source: content/D1-discrete-mathematics/04-pigeonhole/05-erdos-szekeres.md
source_hash: "5b377183"
translator: agent
reviewed_by: ""
---

Prendi la successione $4, 7, 2, 9, 5, 1, 8, 3, 10, 6$. Ha la sottosuccessione crescente $4, 7, 9, 10$ di lunghezza 4: i termini mantengono il loro ordine nella successione, ma se ne possono saltare alcuni. Ha anche la sottosuccessione decrescente $7, 5, 3$ di lunghezza 3. Il teorema di questa sezione dice che ogni successione di 10 numeri distinti ha una sottosuccessione crescente di lunghezza 4 oppure una decrescente di lunghezza 4. In una successione abbastanza lunga un po' di ordine è inevitabile.

Una successione $a_1, \dots, a_N$ è *crescente* se $a_1 < a_2 < \dots < a_N$ e *decrescente* se $a_1 > a_2 > \dots > a_N$. Una sottosuccessione è $a_{i_1}, a_{i_2}, \dots, a_{i_k}$ con $i_1 < i_2 < \dots < i_k$; la sua lunghezza è $k$.

::: theorem thm:erdos-szekeres (Teorema di Erdős-Szekeres)
Siano $r, s \ge 1$ numeri interi. Ogni successione di $rs + 1$ numeri reali distinti ha una sottosuccessione crescente di lunghezza $r + 1$ oppure una sottosuccessione decrescente di lunghezza $s + 1$.
:::

::: lean thm:erdos-szekeres
:::

Questo è il **teorema di Erdős-Szekeres**. La breve dimostrazione qui sotto è di Seidenberg [@seidenberg1959]. Assegna a ogni termine un'etichetta, e le etichette fanno da scatole.

::: proof
Sia $a_1, \dots, a_N$ la successione, con $N = rs + 1$. Per ogni posizione $i$ sia $u_i$ la lunghezza di una sottosuccessione crescente di lunghezza massima che termina in $a_i$, e $d_i$ la lunghezza di una sottosuccessione decrescente di lunghezza massima che termina in $a_i$. Assegna alla posizione $i$ l'etichetta $(u_i, d_i)$.

Due posizioni diverse non hanno mai la stessa etichetta. Prendi due posizioni $i < j$. Se $a_i < a_j$, metti $a_j$ dopo una sottosuccessione crescente di lunghezza massima che termina in $a_i$; questo dà una sottosuccessione crescente di lunghezza $u_i + 1$ che termina in $a_j$, quindi $u_j > u_i$. Se $a_i > a_j$, lo stesso ragionamento con una sottosuccessione decrescente dà $d_j > d_i$. Poiché i numeri sono distinti, vale uno dei due casi, e le etichette sono diverse.

Supponi ora che nessuna sottosuccessione crescente abbia lunghezza $r + 1$ e nessuna sottosuccessione decrescente abbia lunghezza $s + 1$. Allora $1 \le u_i \le r$ e $1 \le d_i \le s$ per ogni $i$, quindi le etichette appartengono a un insieme di $rs$ coppie. Ci sono $rs + 1$ posizioni con etichette distinte, il che contraddice il @thm:pigeonhole.
:::

La @fig:erdos-szekeres-labels mostra le etichette per la successione qui sopra, con $r = s = 3$. La dimostrazione dà più di quanto afferma il teorema: l'etichetta $(u_i, d_i)$ di ogni posizione si può calcolare dalle etichette a sinistra di essa, quindi la dimostrazione è anche un algoritmo che trova la sottosuccessione.

::: figure fig:erdos-szekeres-labels {fig=d1-erdos-szekeres-labels width=0.85}
La successione $4, 7, 2, 9, 5, 1, 8, 3, 10, 6$ come punti $(i, a_i)$, ciascuno con la sua etichetta $(u_i, d_i)$. Le dieci etichette sono diverse. Nove di esse appartengono a $\{1, 2, 3\}^2$, quindi la decima, $(4, 1)$ sul termine 10, deve stare fuori. La sottosuccessione crescente evidenziata $4, 7, 9, 10$ ha lunghezza $u = 4$.
:::

Il valore $rs + 1$ è il migliore possibile. Scrivi $rs$ numeri in $r$ blocchi di $s$ numeri ciascuno, fai sì che ogni blocco sia decrescente e che ogni blocco abbia numeri più grandi di quello che lo precede. Per $r = 3$ e $s = 2$ questo dà
$$ 2, 1, \ 4, 3, \ 6, 5 . $$
Una sottosuccessione crescente prende al più un termine da ogni blocco, quindi la sua lunghezza è al più $r$. Una sottosuccessione decrescente resta in un solo blocco, quindi la sua lunghezza è al più $s$. La funzione `Extremal` in `examples/D1/lis` costruisce questa successione, e il test la verifica per tutti $r, s \le 3$.

::: corollary cor:pig-monotone-sqrt (Sottosuccessioni monotone di lunghezza circa la radice quadrata)
Ogni successione di $N$ numeri reali distinti ha una sottosuccessione monotona di lunghezza almeno $\lceil \sqrt{N} \rceil$.
:::

::: proof
Sia $r = \lceil \sqrt{N} \rceil - 1$. Allora $r < \sqrt{N}$, quindi $r^2 + 1 \le N$. Applica il @thm:erdos-szekeres con $s = r$ ai primi $r^2 + 1$ termini: esiste una sottosuccessione monotona di lunghezza $r + 1 = \lceil \sqrt{N} \rceil$.
:::

::: lean cor:pig-monotone-sqrt
:::

## Ordinamento a pile

La **sottosuccessione crescente più lunga** di una successione è una sottosuccessione crescente della massima lunghezza possibile. Possono essercene diverse, ma hanno tutte la stessa lunghezza. Le etichette di Seidenberg ne trovano una in tempo $O(N^2)$: per ogni $u_i$ bisogna esaminare tutte le posizioni a sinistra di essa. Un gioco di carte fa di meglio.

Distribuisci i termini da sinistra a destra su pile disposte in fila. Ogni termine va sulla pila più a sinistra la cui cima è maggiore o uguale al termine. Se non c'è una tale pila, il termine inizia una nuova pila a destra. Quando il termine $x$ va sulla pila $j > 0$, registra anche la cima attuale della pila $j - 1$ come suo *collegamento a ritroso*.

::: algorithm alg:patience-sorting (Ordinamento a pile)
In ingresso: una successione $a_1, \dots, a_N$ di numeri.

1. inizia senza pile
2. per $i$ da 1 a $N$:
3. $\quad$ trova la pila più a sinistra $j$ la cui cima sia almeno $a_i$, con una ricerca binaria sulle cime
4. $\quad$ se non c'è nessuna, inizia una nuova pila $j$ a destra
5. $\quad$ metti $a_i$ sulla pila $j$; se $j > 0$, collega $a_i$ alla cima della pila $j - 1$
6. dalla cima dell'ultima pile, segui i collegamenti a ritroso e stampa i termini in ordine inverso
:::

::: lean alg:patience-sorting
:::

Per $3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, 7$ il gioco termina con sei pile, con cime $1, 2, 3, 5, 7, 9$ da sinistra a destra, e i collegamenti a ritroso danno $1, 2, 3, 5, 8, 9$.

::: proposition prop:patience-sorting (L'ordinamento a pile è corretto)
L'@alg:patience-sorting produce una sottosuccessione crescente, e la sua lunghezza, cioè il numero delle pile, è la lunghezza della sottosuccessione crescente più lunga. Richiede tempo $O(N \log N)$.
:::

::: proof
Innanzitutto, le cime crescono da sinistra a destra a ogni passo, quindi si può usare la ricerca binaria. All'inizio è vero. Se $a_i$ va sulla pila $j$, la cima della pila $j - 1$ è più piccola di $a_i$ e la vecchia cima della pila $j$ è almeno $a_i$, quindi l'ordine si conserva. Una nuova pila a destra prende un termine più grande di tutte le cime.

Sia $L$ il numero delle pile alla fine. Ogni pile, letta dal fondo verso l'alto, è una sottosuccessione che non cresce, poiché ogni nuovo termine su una pile è al più la vecchia cima. Quindi una sottosuccessione crescente ha al più un termine in ogni pile, e la sua lunghezza è al più $L$.

Quando $a_i$ va sulla pila $j > 0$, il suo collegamento a ritroso punta a un termine precedente sulla pila $j - 1$ che è più piccolo di $a_i$. Parti dalla cima dell'ultima pile e segui i collegamenti. Visitano le pile $L - 1, L - 2, \dots, 0$, e ogni passo va a un termine precedente e più piccolo. Quindi i termini, letti in ordine inverso, formano una sottosuccessione crescente di lunghezza $L$.

Ognuno degli $N$ passi è una ricerca binaria tra al più $N$ cime, che richiede tempo $O(\log N)$.
:::

::: lean prop:patience-sorting
:::

Il programma distribuisce le pile nello stesso modo. La slice `tops` contiene le posizioni delle cime, e `sort.Search` è la ricerca binaria.

```go file=examples/D1/lis/lis.go region=patience
tops := []int{}             // tops[j] is the index of the top entry of pile j
back := make([]int, len(a)) // back[i] is the top of the pile to the left when a[i] was placed
for i, x := range a {
    j := sort.Search(len(tops), func(j int) bool { return a[tops[j]] >= x })
    if j == len(tops) {
        tops = append(tops, i) // x is larger than every top: a new pile
    } else {
        tops[j] = i // x goes on pile j
    }
    back[i] = -1
    if j > 0 {
        back[i] = tops[j-1]
    }
}
out := make([]int, len(tops))
if len(tops) == 0 {
    return out
}
i := tops[len(tops)-1] // the top of the last pile ends a longest subsequence
for k := len(tops) - 1; k >= 0; k-- {
    out[k] = a[i]
    i = back[i]
}
return out
```

Le pile danno una seconda dimostrazione del @thm:erdos-szekeres. Prendi $rs + 1$ numeri distinti e distribuiscili. Se ci sono almeno $r + 1$ pile, esiste una sottosuccessione crescente di lunghezza $r + 1$. Altrimenti $rs + 1$ termini stanno su al più $r$ pile, e per il @thm:pigeonhole-general qualche pila contiene almeno $\lceil (rs + 1)/r \rceil = s + 1$ termini. Letta dal fondo verso l'alto, quella pila è una sottosuccessione decrescente di lunghezza $s + 1$, poiché i termini sono distinti.

## Permutazioni casuali

Il @cor:pig-monotone-sqrt garantisce una sottosuccessione monotona di lunghezza $\sqrt{N}$, e l'esempio dei blocchi mostra che nessuna stima migliore vale per tutte le successioni. Che cosa fa una successione tipica? Ulam lo chiese nel 1961 per una permutazione casuale di $1, \dots, N$, con tutte le $N!$ disposizioni ugualmente probabili. Sia $L_N$ la lunghezza della sua sottosuccessione crescente più lunga.

La @fig:monotone-subsequence mostra una permutazione casuale di 60 numeri. La sua sottosuccessione crescente più lunga ha lunghezza 15, quasi il doppio dell'8 che il teorema garantisce. Questo è tipico. Nel 1977 Logan e Shepp [@logan1977] e Vershik e Kerov [@vershik1977] dimostrarono che la media di $L_N$ è circa $2\sqrt{N}$: il rapporto tra la media e $\sqrt{N}$ tende a 2 al crescere di $N$. La funzione `MeanLongest` in `examples/D1/lis` distribuisce permutazioni casuali su pile; il suo test trova un rapporto tra 1.5 e 2 per $N = 100$, $1000$ e $10\,000$, perché il rapporto si avvicina a 2 dal basso e lentamente. L'@exr:pig-random-lis dimostra la parte facile di questo risultato, una stima della forma $c\sqrt{N}$ dall'alto e dal basso.

::: figure fig:monotone-subsequence {fig=d1-monotone-subsequence width=0.75}
Una permutazione casuale di $1, \dots, 60$, disegnata come i punti $(i, \pi(i))$. Una sottosuccessione crescente di lunghezza massima, di lunghezza 15, è unita da una linea continua, e una sottosuccessione decrescente di lunghezza massima, 13, da una tratteggiata. Il @cor:pig-monotone-sqrt garantisce solo 8, mentre $2\sqrt{60} \approx 15.5$.
:::

::: check chk:pig-monotone
1. Calcola le etichette $(u_i, d_i)$ della successione $3, 1, 4, 5, 9, 2, 6$, e trova da esse una sottosuccessione crescente di lunghezza massima.
2. Distribuisci la stessa sequenza su pile. Quali sono le pile alla fine?
3. Scrivi una successione di 9 numeri distinti senza sottosuccessione monotona di lunghezza 4.
:::
