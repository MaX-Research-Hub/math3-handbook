---
title: Successioni come serie formali di potenze
source: content/D1-discrete-mathematics/07-generating-functions/01-formal-power-series.md
source_hash: "918b44ba"
translator: agent
reviewed_by: ""
---

Per il teorema binomiale (@prop:bin-expansion), il polinomio $(1 + x)^n$ contiene tutta la riga $n$ del triangolo di Tartaglia: il coefficiente di $x^k$ è $\binom{n}{k}$. L'algebra con i polinomi fornisce così informazioni sui numeri. Per esempio, $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$. Il coefficiente di $x^k$ nel primo membro raccoglie i prodotti $\binom{m}{j}\binom{n}{k-j}$, mentre nel secondo è $\binom{m+n}{k}$. Questa è l'identità di Vandermonde (@thm:vandermonde), senza alcun conteggio. Un polinomio ha solo un numero finito di coefficienti. Per contenere una successione infinita servono somme con un numero infinito di termini.

## Serie formali di potenze

::: definition def:formal-power-series (Serie formale di potenze)
Una **serie formale di potenze** è una successione $(a_0, a_1, a_2, \dots)$ di numeri reali, scritta come
$$ A(x) = \sum_{n \ge 0} a_n x^n = a_0 + a_1 x + a_2 x^2 + \dots . $$
Il numero $a_n$ è il coefficiente di $x^n$ in $A(x)$, e lo scriviamo $[x^n] A(x)$. Due serie formali di potenze sono uguali quando hanno lo stesso coefficiente di $x^n$ per ogni $n \ge 0$.
:::

::: lean def:formal-power-series
:::

La lettera $x$ è un simbolo che segna le posizioni dei coefficienti. Non è un numero, e in questo capitolo non mettiamo mai un numero al suo posto, tranne nel collegamento della Sezione 7. Quindi la questione della convergenza non si pone: $\sum_{n \ge 0} n! \, x^n$ è una serie formale di potenze come le altre, benché non converga per nessun $x \ne 0$. Un polinomio è una serie formale di potenze con un numero finito di coefficienti non nulli. I coefficienti possono anche essere numeri complessi; tutte le regole seguenti restano invariate. Diciamo «serie» per «serie formale di potenze» quando non è possibile confusione.

::: definition def:ordinary-generating-function (Funzione generatrice ordinaria)
La **funzione generatrice ordinaria** di una successione $(a_n)_{n \ge 0}$ è la serie formale di potenze $\sum_{n \ge 0} a_n x^n$.
:::

::: lean def:ordinary-generating-function
:::

Quindi una successione e la sua funzione generatrice sono lo stesso oggetto scritto in due modi. L'aggettivo «ordinaria» la distingue dalle funzioni generatrici esponenziali della Sezione 6, e lo omettiamo quando non è possibile confusione. Alcuni primi esempi:

- la successione $1, 1, 1, \dots$ ha funzione generatrice $\sum_{n \ge 0} x^n = 1 + x + x^2 + \dots$;
- la successione $\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}, 0, 0, \dots$ ha funzione generatrice $(1 + x)^n$;
- la successione $0, 1, 1, 2, 3, 5, 8, \dots$ dei numeri di Fibonacci ha funzione generatrice $F(x) = \sum_{n \ge 0} F_n x^n$, che la Sezione 3 scrive come frazione;
- il numero $a_n$ di parole di lunghezza $n$ sull'alfabeto $\{0, 1\}$ senza due 1 consecutivi dà $1 + 2x + 3x^2 + 5x^3 + \dots$.

## Somme e prodotti

Le serie si sommano e si moltiplicano per numeri termine a termine: il coefficiente di $x^n$ in $A(x) + B(x)$ è $a_n + b_n$, e in $c A(x)$ è $c a_n$. Il prodotto imita il prodotto dei polinomi. Per moltiplicare $\sum a_i x^i$ per $\sum b_j x^j$, si moltiplica ogni termine per ogni termine e si raccolgono le potenze: $a_i x^i \cdot b_j x^j = a_i b_j x^{i+j}$. I termini con $i + j = n$ sono in numero finito, quindi il coefficiente di $x^n$ è una somma finita.

::: proposition prop:convolution-product (Prodotto come convoluzione)
Definiamo il prodotto di $A(x) = \sum a_n x^n$ e $B(x) = \sum b_n x^n$ come la serie $A(x) B(x) = \sum c_n x^n$ con
$$ c_n = \sum_{k=0}^{n} a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$ {#eq:gf-convolution}
Questo prodotto coincide con il prodotto dei polinomi, ed è commutativo e associativo. Si distribuisce rispetto alla somma, e la serie $1 = 1 + 0x + 0x^2 + \dots$ è il suo elemento unità.
:::

::: proof
Per i polinomi, il coefficiente di $x^n$ nel prodotto è la stessa somma, con $a_k = 0$ o $b_{n-k} = 0$ per gli indici grandi. La somma @eq:gf-convolution è la somma degli $a_i b_j$ sulle coppie $(i, j)$ di interi $i, j \ge 0$ con $i + j = n$. Questa descrizione non cambia quando si scambiano $A$ e $B$, quindi il prodotto è commutativo. Il coefficiente di $x^n$ in $(A(x) B(x)) C(x)$ è
$$ \sum_{k + l = n} \Bigl( \sum_{i + j = k} a_i b_j \Bigr) c_l = \sum_{i + j + l = n} a_i b_j c_l , $$
una somma sulle terne $(i, j, l)$ di interi $i, j, l \ge 0$ con $i + j + l = n$. Lo stesso calcolo per $A(x) (B(x) C(x))$ dà la stessa somma, quindi il prodotto è associativo. Il coefficiente di $x^n$ in $A(x)(B(x) + C(x))$ è $\sum a_k (b_{n-k} + c_{n-k})$, che è il coefficiente in $A(x) B(x) + A(x) C(x)$. Infine, il prodotto per $1$ dà $c_n = 1 \cdot a_n$.
:::

::: lean prop:convolution-product
:::

Una successione $(c_n)$ ottenuta da $(a_n)$ e $(b_n)$ con l'@eq:gf-convolution è la convoluzione delle due successioni. La @fig:gf-convolution mostra da dove provengono i suoi termini. Scrivi i prodotti $a_i b_j$ in una tabella, con $i$ che indica la colonna e $j$ la riga. Allora $c_n$ è la somma delle voci della tabella sulla diagonale $i + j = n$.

::: figure fig:gf-convolution {fig=d1-convolution width=0.85}
I prodotti $a_i b_j$ in una tabella, con $i$ che indica la colonna e $j$ la riga. Il coefficiente $c_n$ di $x^n$ in $A(x) B(x)$ è la somma lungo la diagonale $i + j = n$; la diagonale ombreggiata dà $c_4$. Con $a_i = i + 1$ e $b_j = 1$, le somme sono $c_n = 1 + 2 + \dots + (n + 1)$.
:::

La moltiplicazione per $x^m$ trasla una serie: $x^m A(x) = \sum_{n \ge m} a_{n-m} x^n$. In particolare il coefficiente di $x^n$ in $x^m A(x)$ è 0 per $n < m$.

## Il significato combinatorio del prodotto

La convoluzione è il motivo per cui le funzioni generatrici contano. Supponi che gli oggetti di una classe $\mathcal{A}$ abbiano ciascuno una dimensione, un numero in $\{0, 1, 2, \dots\}$, e che esattamente $a_k$ oggetti abbiano dimensione $k$. Sia $\mathcal{B}$ una seconda classe di questo tipo, con $b_k$ oggetti di dimensione $k$. Conta le coppie $(\alpha, \beta)$, con $\alpha$ in $\mathcal{A}$ e $\beta$ in $\mathcal{B}$, le cui dimensioni hanno somma $n$. Per la regola della somma sulla dimensione $k$ di $\alpha$ e la regola del prodotto per ogni $k$, ce ne sono $\sum_{k} a_k b_{n-k}$. Quindi la funzione generatrice delle coppie, contate per la somma delle dimensioni, è il prodotto delle due funzioni generatrici. La regola si estende a terne e tuple più lunghe per la @prop:convolution-product. Due esempi ne mostrano il funzionamento.

::: example ex:gf-dice (Due dadi)
Un dado mostra uno tra $1, \dots, 6$, ciascuno in un solo modo, quindi la sua funzione generatrice per il numero di punti è $x + x^2 + \dots + x^6$. Il numero di modi in cui un dado rosso e un dado blu mostrano in tutto $n$ punti è il coefficiente di $x^n$ in
$$ (x + x^2 + \dots + x^6)^2 = x^2 + 2x^3 + 3x^4 + 4x^5 + 5x^6 + 6x^7 + 5x^8 + 4x^9 + 3x^{10} + 2x^{11} + x^{12} . $$
Quindi il 7 esce in 6 dei 36 modi. L'@exr:gf-sicherman chiede altri due dadi con la stessa tabella di somme.
:::

::: example ex:gf-binary-words (Parole senza due 1 consecutivi)
Sia $a_n$ il numero di parole di lunghezza $n$ su $\{0, 1\}$ senza due 1 consecutivi, come nell'elenco precedente. Taglia una parola di questo tipo dopo ogni 0. Ogni pezzo è $0$ o $10$, tranne l'ultimo pezzo, che è vuoto o $1$. Quindi una parola è una successione di pezzi di dimensione 1 e 2, seguita da una coda di dimensione 0 o 1. Le successioni di pezzi di dimensione 1 e 2 con dimensione totale $m$ sono i ricoprimenti di una striscia nel Capitolo 6, contati da $F_{m+1}$ (@prop:rec-square-domino). La coda ha funzione generatrice $1 + x$. Quindi $a_n = F_{n+1} + F_n = F_{n+2}$ per la regola del prodotto per le funzioni generatrici.
:::

## Derivate

In analisi la derivata di $x^n$ è $n x^{n-1}$. Copiamo questa regola come definizione, senza limiti.

La derivata di $A(x) = \sum_{n \ge 0} a_n x^n$ è la serie formale di potenze
$$ A'(x) = \sum_{n \ge 1} n a_n x^{n-1} = \sum_{n \ge 0} (n + 1) a_{n+1} x^n . $$

::: proposition prop:gf-derivative (Regole per la derivata)
Per le serie formali di potenze $A(x)$ e $B(x)$ e un numero $c$,
$$ (A + B)' = A' + B' , \qquad (cA)' = c A' , \qquad (AB)' = A'B + AB' . $$
Una serie ha derivata 0 esattamente quando è una costante $a_0$.
:::

::: proof
Le prime due regole valgono coefficiente per coefficiente. Per il prodotto, il coefficiente di $x^n$ in $(AB)'$ è $(n + 1)$ volte il coefficiente di $x^{n+1}$ in $AB$, cioè
$$ (n + 1) \sum_{k=0}^{n+1} a_k b_{n+1-k} = \sum_{k=0}^{n+1} k \, a_k b_{n+1-k} + \sum_{k=0}^{n+1} (n + 1 - k) \, a_k b_{n+1-k} . $$
Nella prima somma il termine $k = 0$ è nullo, e il termine per $k \ge 1$ è $(k a_k) b_{n-(k-1)}$; quindi la prima somma è il coefficiente di $x^n$ in $A' B$. Allo stesso modo la seconda somma è il coefficiente di $x^n$ in $A B'$. Infine, $A' = 0$ significa $(n + 1) a_{n+1} = 0$ per ogni $n \ge 0$, cioè $a_m = 0$ per ogni $m \ge 1$.
:::

::: lean prop:gf-derivative
:::

Per induzione, la regola del prodotto dà $(A^k)' = k A^{k-1} A'$ per ogni $k \ge 1$. La derivata ci permette di passare da successioni come $a_n$ a $n a_n$, e la Sezione 4 la usa per trovare i numeri di Catalan.

::: check chk:gf-formal
1. Trova il coefficiente di $x^3$ in $(1 + 2x + 3x^2 + 4x^3)(1 - x + x^2 - x^3)$.
2. Qual è il coefficiente di $x^5$ in $x^2 (1 + x)^4$?
3. Trova la derivata di $\sum_{n \ge 0} x^n$ e scrivi i suoi coefficienti.
:::
