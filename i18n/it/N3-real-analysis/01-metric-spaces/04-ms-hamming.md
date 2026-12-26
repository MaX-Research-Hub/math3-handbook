---
title: Stringhe e codici
source: content/N3-real-analysis/01-metric-spaces/04-ms-hamming.md
source_hash: "ca05058a"
translator: agent
reviewed_by: ""
---

Una parola di lunghezza $n$ su un alfabeto $\Sigma$ è un elenco $u = u_1 u_2 \dots u_n$ di $n$ lettere di $\Sigma$. L'alfabeto può essere le 26 lettere dell'inglese, le quattro basi A, C, G e T del DNA, oppure i due bit 0 e 1. Un correttore ortografico cerca la parola del dizionario più vicina a una parola battuta male. Chi riceve un messaggio cerca la parola di codice più vicina a una parola disturbata dal rumore. Entrambi hanno bisogno di una distanza tra le parole.

## La distanza di Hamming

::: definition def:ms-hamming-distance (Distanza di Hamming)
Sia $\Sigma^n$ l'insieme delle parole di lunghezza $n$ su un alfabeto $\Sigma$. La **distanza di Hamming** di due parole $u$ e $v$ di $\Sigma^n$ è il numero di posizioni in cui differiscono:
$$ d_H(u, v) = \#\{ i : 1 \le i \le n, \ u_i \ne v_i \} . $$
:::

::: lean def:ms-hamming-distance
:::

Per esempio $d_H(\mathtt{karolin}, \mathtt{kathrin}) = 3$, poiché le due parole differiscono nelle posizioni 3, 4 e 5, e $d_H(\mathtt{1011101}, \mathtt{1001001}) = 2$. La distanza di Hamming è una metrica su $\Sigma^n$. È almeno 0, ed è 0 solo quando le parole coincidono in ogni posizione. È simmetrica. Per la disuguaglianza triangolare, prendiamo tre parole $u$, $v$ e $w$. Se $u_i \ne w_i$ in una posizione $i$, allora $u_i \ne v_i$ oppure $v_i \ne w_i$, altrimenti $u_i = v_i = w_i$. Quindi l'insieme delle posizioni in cui $u$ e $w$ differiscono è contenuto nell'unione di due insiemi: le posizioni in cui $u$ e $v$ differiscono e le posizioni in cui $v$ e $w$ differiscono. Contando si ottiene $d_H(u, w) \le d_H(u, v) + d_H(v, w)$.

Per i bit c'è un'immagine. Una parola di $\{0, 1\}^n$ è un vertice del cubo $[0, 1]^n$, e $d_H(u, v)$ è il numero minimo di spigoli del cubo su un cammino da $u$ a $v$ (@fig:ms-hamming-cube). Ogni spigolo cambia un bit, quindi un cammino da $u$ a $v$ richiede almeno $d_H(u, v)$ spigoli, e cambiare i bit discordanti uno alla volta fornisce un cammino con esattamente quel numero di spigoli. Per i bit, $d_H(u, v) = \sum_i |u_i - v_i|$ è anche la distanza del taxi $d_1$ di $\mathbb{R}^n$ tra i due vertici.

::: figure fig:ms-hamming-cube {fig=n3-ms-hamming-cube width=0.55}
Le otto parole di $\{0, 1\}^3$ come vertici di un cubo; il vertice di una parola ha le sue lettere come coordinate. Due parole sono collegate da uno spigolo quando differiscono in una posizione. I vertici evidenziati sono le parole a distanza al più 1 da $\mathtt{000}$, e il cammino spesso di tre spigoli mostra $d_H(\mathtt{000}, \mathtt{111}) = 3$.
:::

## La distanza di modifica

La distanza di Hamming confronta solo parole della stessa lunghezza e conta una lettera mancante come tanti errori. Le parole $\mathtt{abcdef}$ e $\mathtt{bcdefa}$ differiscono in ciascuna delle sei posizioni, anche se due modifiche trasformano la prima nella seconda: cancella la prima lettera e aggiungila in fondo. Una distanza tra stringhe di qualsiasi lunghezza conta le modifiche.

Una modifica di una stringa è una delle tre operazioni: inserire una lettera in una posizione, cancellare una lettera, o sostituire una lettera con un'altra. Sia $\Sigma^*$ l'insieme di tutte le stringhe finite su $\Sigma$, inclusa la stringa vuota.

::: definition def:ms-edit-distance (Distanza di modifica)
La **distanza di modifica** $d_E(s, t)$ di due stringhe $s$ e $t$ di $\Sigma^*$ è il numero minimo di modifiche che trasformano $s$ in $t$.
:::

Un numero finito di modifiche basta sempre: cancella tutte le lettere di $s$, poi inserisci le lettere di $t$. Quindi $d_E(s, t)$ è un numero finito, al più la somma delle lunghezze. La distanza di modifica è chiamata anche distanza di Levenshtein, dal suo primo studio [@levenshtein1966].

::: theorem thm:ms-edit-distance (La distanza di modifica è una metrica)
La distanza di modifica è una metrica su $\Sigma^*$. Per due stringhe $s$ e $t$ di lunghezze $m$ e $n$,
$$ |m - n| \le d_E(s, t) \le \max(m, n) , $$
e per $m = n$ vale anche $d_E(s, t) \le d_H(s, t)$.
:::

::: proof
Nessuna modifica trasforma $s$ in $s$, quindi $d_E(s, s) = 0$. Se $s \ne t$, è necessaria almeno una modifica, quindi $d_E(s, t) \ge 1$. Per la simmetria, ogni modifica può essere annullata da una modifica: un'inserzione con una cancellazione, una cancellazione con un'inserzione, e una sostituzione con una sostituzione. Quindi un elenco di $k$ modifiche da $s$ a $t$, annullato in ordine inverso, è un elenco di $k$ modifiche da $t$ a $s$. Per la disuguaglianza triangolare, facciamo seguire a un elenco minimo di modifiche da $r$ a $s$ un elenco minimo da $s$ a $t$. Il risultato è un elenco di $d_E(r, s) + d_E(s, t)$ modifiche da $r$ a $t$, e l'elenco minimo non è più lungo.

Ogni modifica cambia la lunghezza al più di 1, il che dà la limitazione inferiore. Per quella superiore, sia $m \le n$: sostituiamo le lettere di $s$ che differiscono dalle prime $m$ lettere di $t$, poi inseriamo le ultime $n - m$ lettere di $t$. Questo richiede al più $m + (n - m) = n$ modifiche. Per $m = n$, sostituire le lettere discordanti richiede $d_H(s, t)$ modifiche.
:::

## Calcolo della distanza di modifica

Provare tutti gli elenchi di modifiche richiederebbe molto tempo. Una tabella delle distanze tra prefissi delle due stringhe funziona meglio. Sia $s = a_1 \dots a_m$ e $t = b_1 \dots b_n$, e sia $D(i, j)$ la distanza di modifica dalle prime $i$ lettere di $s$ alle prime $j$ lettere di $t$. Allora $D(i, 0) = i$ e $D(0, j) = j$, poiché solo cancellazioni o solo inserzioni possono servire. Per $i, j \ge 1$,
$$ D(i, j) = \min \big( D(i - 1, j - 1) + [a_i \ne b_j], \ D(i - 1, j) + 1, \ D(i, j - 1) + 1 \big) , $$ {#eq:ms-edit-recursion}
dove $[a_i \ne b_j]$ vale 1 quando le lettere differiscono e 0 quando coincidono.

::: proposition prop:ms-edit-recursion (La ricorsione della distanza di modifica)
I numeri $D(i, j)$ soddisfano l'@eq:ms-edit-recursion.
:::

::: proof
Siano $s_i$ e $t_j$ le prime $i$ lettere di $s$ e le prime $j$ lettere di $t$. Il secondo membro è almeno $D(i, j)$. Per ottenere il primo termine, trasformiamo $s_{i-1}$ in $t_{j-1}$ davanti alla lettera $a_i$, poi sostituiamo $a_i$ con $b_j$ se differiscono. Per ottenere il secondo, cancelliamo $a_i$ e trasformiamo $s_{i-1}$ in $t_j$. Per ottenere il terzo, trasformiamo $s_i$ in $t_{j-1}$ e inseriamo $b_j$ in fondo.

Per la disuguaglianza opposta, prendiamo un elenco minimo di modifiche da $s_i$ a $t_j$ e seguiamo l'ultima lettera $a_i$ lungo l'elenco. Possono verificarsi tre casi. Se $a_i$ viene cancellata in un passo, omettiamo quella cancellazione e tutte le sostituzioni di quella lettera. Ciò che resta trasforma $s_{i-1}$ in $t_j$ con almeno una modifica in meno, quindi $D(i, j) \ge D(i - 1, j) + 1$. Se $a_i$ sopravvive come ultima lettera di $t_j$, le modifiche sulle altre lettere trasformano $s_{i-1}$ in $t_{j-1}$, e se $a_i \ne b_j$ l'elenco sostituisce anche $a_i$ almeno una volta; quindi $D(i, j) \ge D(i - 1, j - 1) + [a_i \ne b_j]$. Se $a_i$ sopravvive ma non come ultima lettera, allora $b_j$ deriva da una lettera inserita dopo di essa. Omettendo quell'inserzione e le sostituzioni di quella lettera si trasforma $s_i$ in $t_{j-1}$, quindi $D(i, j) \ge D(i, j - 1) + 1$. In ogni caso $D(i, j)$ è almeno il secondo membro.
:::

La ricorsione riempie la tabella riga per riga, ogni casella a partire da tre caselle precedenti. Questo è il metodo di Wagner e Fischer [@wagner1974], un caso di programmazione dinamica.

::: algorithm alg:ms-edit-distance (Distanza di modifica con una tabella)
1. date le stringhe $s = a_1 \dots a_m$ e $t = b_1 \dots b_n$
2. per $i = 0, \dots, m$, poni $D(i, 0) = i$; per $j = 0, \dots, n$, poni $D(0, j) = j$
3. per $i = 1, \dots, m$
4. | per $j = 1, \dots, n$
5. | | poni $D(i, j)$ secondo l'@eq:ms-edit-recursion
6. restituisci $D(m, n)$
:::

La tabella ha $(m + 1)(n + 1)$ caselle e ciascuna richiede un numero fisso di passi, quindi il lavoro è proporzionale a $mn$. La funzione Go segue l'algoritmo. Legge le stringhe $s$ e $t$ come elenchi `a` e `b` di rune, le lettere di Go, così che `a[i-1]` sia $a_i$:

```go file=examples/N3/editdist/editdist.go region=table
// D[i][j] is the distance from the first i letters of a
// to the first j letters of b.
D := make([][]int, m+1)
for i := range D {
    D[i] = make([]int, n+1)
    D[i][0] = i // delete i letters
}
for j := 0; j <= n; j++ {
    D[0][j] = j // insert j letters
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        sub := D[i-1][j-1]
        if a[i-1] != b[j-1] {
            sub++ // substitute the last letter
        }
        del := D[i-1][j] + 1 // delete the last letter of a
        ins := D[i][j-1] + 1 // insert the last letter of b
        D[i][j] = min(sub, del, ins)
    }
}
return D[m][n]
```

I test del pacchetto verificano valori noti, come $d_E(\mathtt{kitten}, \mathtt{sitting}) = 3$. Verificano anche le tre proprietà di una metrica e i limiti del @thm:ms-edit-distance su migliaia di stringhe casuali sull'alfabeto $\{\mathtt{a}, \mathtt{b}, \mathtt{c}\}$.

::: example ex:ms-edit-table (Da flaw a lawn)
La tabella per $s = \mathtt{flaw}$ e $t = \mathtt{lawn}$ ha una riga per ogni prefisso di $s$ e una colonna per ogni prefisso di $t$:

| | $\varnothing$ | l | a | w | n |
| --- | --- | --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 | 3 | 4 |
| f | 1 | 1 | 2 | 3 | 4 |
| l | 2 | 1 | 2 | 3 | 4 |
| a | 3 | 2 | 1 | 2 | 3 |
| w | 4 | 3 | 2 | 1 | 2 |

Per esempio la casella nella riga a e colonna a vale $D(2, 1) + 0 = 1$, poiché le lettere coincidono: trasforma $\mathtt{fl}$ in $\mathtt{l}$ con una cancellazione e conserva la $\mathtt{a}$. L'ultima casella è $d_E(\mathtt{flaw}, \mathtt{lawn}) = 2$: cancella la $\mathtt{f}$ e inserisci una $\mathtt{n}$. La distanza di Hamming delle due parole è 4, poiché differiscono in ogni posizione.
:::

## Codici che correggono errori

Una linea rumorosa trasmette parole di $\{0, 1\}^n$ e a volte inverte un bit. Per rilevare e correggere le inversioni, il mittente usa solo alcune delle parole, le parole di codice, e il ricevitore sostituisce ogni parola ricevuta con la parola di codice più vicina. Un [codice binario]{.idx} di lunghezza $n$ è un insieme $C \subseteq \{0, 1\}^n$ con almeno due parole, e la sua [distanza minima]{.idx} è la minima distanza di Hamming tra due parole di codice distinte.

::: proposition prop:ms-code-corrects (Codici che correggono errori)
Sia $C$ un codice binario con distanza minima almeno $2e + 1$. Se viene trasmessa una parola di codice $c$ e al più $e$ bit vengono invertiti, allora $c$ è l'unica parola di codice più vicina alla parola ricevuta.
:::

::: proof
Sia $r$ la parola ricevuta, quindi $d_H(c, r) \le e$. Per ogni altra parola di codice $c'$, la disuguaglianza triangolare dà
$$ d_H(c', r) \ge d_H(c', c) - d_H(c, r) \ge (2e + 1) - e = e + 1 > d_H(c, r) . $$
:::

::: lean prop:ms-code-corrects
:::

La dimostrazione usa solo la disuguaglianza triangolare, quindi vale in ogni spazio metrico. Un buon codice richiede una distanza minima grande e molte parole di codice, e il teorema successivo mostra che i due obiettivi competono.

::: theorem thm:ms-packing-bound (Limite di impacchettamento)
Sia $C$ un codice binario di lunghezza $n$ con distanza minima almeno $2e + 1$. Allora
$$ |C| \cdot \sum_{i=0}^{e} \binom{n}{i} \le 2^n . $$
:::

::: proof
Per ogni parola di codice $c$, sia $S_c$ l'insieme delle parole $u$ con $d_H(c, u) \le e$. Una parola a distanza $i$ da $c$ differisce da essa in un insieme di $i$ posizioni, e ogni insieme di $i$ posizioni fornisce una parola di questo tipo. Quindi $S_c$ ha $\sum_{i=0}^{e} \binom{n}{i}$ parole. Gli insiemi $S_c$ per parole di codice diverse sono disgiunti: una parola $u$ in $S_c \cap S_{c'}$ darebbe $d_H(c, c') \le d_H(c, u) + d_H(u, c') \le 2e$. Quindi nel complesso gli insiemi contengono $|C| \sum_{i \le e} \binom{n}{i}$ parole distinte di $\{0, 1\}^n$, che ha $2^n$ parole.
:::

Per un errore, $e = 1$, il limite dà $|C|(n + 1) \le 2^n$, quindi $|C| \le 16$ per $n = 7$. Un codice che raggiunge il limite è detto perfetto: gli insiemi $S_c$ coprono allora tutte le parole, e ogni parola ricevuta è a distanza al più $e$ da una e una sola parola di codice. Hamming trovò un codice perfetto con 16 parole di lunghezza 7 [@hamming1950], e l'@exr:ms-hamming-perfect lo verifica.

::: check chk:ms-hamming
1. Calcola $d_H(\mathtt{10110}, \mathtt{01100})$ e $d_E(\mathtt{10110}, \mathtt{01100})$.
2. Calcola $d_E(\mathtt{abc}, \mathtt{ca})$ con la tabella dell'@alg:ms-edit-distance.
3. Che cosa dà il limite di impacchettamento per codici di lunghezza 5 che correggono un errore? Trova un codice di questo tipo con 2 parole.
:::

## Il codice di Hamming di A1 {#sec:ms-hamming-link link=A1}

A1 costruisce il codice di Hamming come [[null-space|spazio nullo]] sul campo con due elementi, nell'@alg:hamming, e mostra che la sua distanza minima è 3. Quindi il limite di impacchettamento vale con uguaglianza, $16 \cdot (1 + 7) = 2^7$. La sindrome di A1 indica direttamente il bit invertito, quindi il ricevitore trova la parola di codice più vicina senza confrontare la parola ricevuta con tutte e 16.
