---
title: Rango del tensore e moltiplicazione rapida di matrici
source: content/A2-advanced-linear-algebra/11-tensor-products/07-tp-rank.md
source_hash: "835fd1b8"
translator: agent
reviewed_by: ""
---

Il metodo scolastico moltiplica due matrici $n \times n$ con $n^3$ moltiplicazioni e $n^3 - n^2$ addizioni. Nel 1969 Strassen trovò un modo di moltiplicare due matrici $2 \times 2$ con sette moltiplicazioni invece di otto, e lo usò per moltiplicare matrici $n \times n$ con circa $n^{2.81}$ operazioni [@strassen1969]. Questa sezione mostra che la sua scoperta è un enunciato sul rango di un tensore con tre fattori e che ogni limite su tale rango dà un limite sul costo della moltiplicazione di matrici.

## Applicazioni bilineari come tensori

Siano $U$, $V$ e $W$ a dimensione finita. Per il @thm:tp-universal, un'applicazione bilineare $\beta : U \times V \to W$ è un'applicazione lineare $L : U \otimes V \to W$ con $\beta(a, b) = L(a \otimes b)$. Per il @thm:tp-hom e le regole del @thm:tp-isomorphisms, le applicazioni lineari $U \otimes V \to W$ sono gli elementi di
$$ (U \otimes V)^{*} \otimes W \cong U^{*} \otimes V^{*} \otimes W, $$ {#eq:tp-bilinear-tensor}
e un tensore puro $u \otimes v \otimes w$ con $u \in U^{*}$, $v \in V^{*}$, $w \in W$ è l'applicazione bilineare $(a, b) \mapsto u(a)\,v(b)\,w$. Scrivere quindi il tensore di $\beta$ come somma di $r$ tensori puri equivale a scrivere
$$ \beta(a, b) = \sum_{k=1}^{r} u_k(a)\, v_k(b)\, w_k \qquad \text{per ogni } a \in U,\ b \in V. $$ {#eq:tp-bilinear-algorithm}
Letto come un programma, l'@eq:tp-bilinear-algorithm calcola $r$ funzionali lineari in $a$ e $r$ in $b$, le moltiplica a coppie e restituisce combinazioni degli $r$ prodotti. I funzionali e le combinazioni richiedono solo addizioni e moltiplicazioni per costanti, quindi il rango del tensore di $\beta$ è il minor numero di prodotti di cui ha bisogno un programma di questa forma.

L'applicazione più importante è il prodotto di matrici. Per matrici $A$ di dimensione $m \times n$ e $B$ di dimensione $n \times p$, siano $E_{ij}$ le matrici elementari e $E^{*}_{ij}$ la base duale, in modo che $E^{*}_{ij}(A) = a_{ij}$. Poiché $(AB)_{il} = \sum_j a_{ij} b_{jl}$, il tensore di $(A, B) \mapsto AB$ è
$$ \langle m, n, p \rangle = \sum_{i=1}^{m} \sum_{j=1}^{n} \sum_{l=1}^{p} E^{*}_{ij} \otimes E^{*}_{jl} \otimes E_{il}, $$ {#eq:tp-matmul-tensor}
una somma di $mnp$ tensori puri. Questo è il metodo scolastico, e mostra che il rango di $\langle m, n, p \rangle$ è al massimo $mnp$. Per matrici $2 \times 2$ è 8.

## I sette prodotti di Strassen

::: proposition prop:tp-strassen (Identità di Strassen)
Siano $A$ e $B$ matrici $2 \times 2$ con elementi $A_{ij}$, $B_{ij}$ in un anello, non necessariamente commutativo. Formiamo i sette prodotti
$$ \begin{aligned} M_1 &= (A_{11} + A_{22})(B_{11} + B_{22}), & M_2 &= (A_{21} + A_{22}) B_{11}, & M_3 &= A_{11}(B_{12} - B_{22}), \\ M_4 &= A_{22}(B_{21} - B_{11}), & M_5 &= (A_{11} + A_{12}) B_{22}, & M_6 &= (A_{21} - A_{11})(B_{11} + B_{12}), \\ M_7 &= (A_{12} - A_{22})(B_{21} + B_{22}). \end{aligned} $$ {#eq:tp-strassen-products}
Allora gli elementi di $C = AB$ sono
$$ C_{11} = M_1 + M_4 - M_5 + M_7, \quad C_{12} = M_3 + M_5, \quad C_{21} = M_2 + M_4, \quad C_{22} = M_1 - M_2 + M_3 + M_6. $$ {#eq:tp-strassen-sums}
Quindi il rango di $\langle 2, 2, 2 \rangle$ è al massimo 7.
:::

::: proof
Sviluppiamo ogni prodotto e teniamo l'elemento di $A$ a sinistra in ogni termine. Per $C_{12}$, $M_3 + M_5 = A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}$, e l'@exr:tp-strassen-expand ottiene gli altri tre elementi nello stesso modo. Nessun passo cambia l'ordine di due fattori, quindi la dimostrazione vale in ogni anello. Ciascun $M_k$ è $u_k(A)\,v_k(B)$ per funzionali lineari $u_k$ e $v_k$, e l'@eq:tp-strassen-sums scrive $AB = \sum_{k=1}^{7} u_k(A)\, v_k(B)\, W_k$ per matrici fisse $W_k$ con elementi $0$ e $\pm 1$. Questa è l'@eq:tp-bilinear-algorithm con $r = 7$.
:::

::: lean prop:tp-strassen
:::

La @fig:tp-strassen-products disegna i sette tensori puri $u_k \otimes v_k \otimes W_k$. Lo script della figura verifica che la loro somma sia il tensore dell'@eq:tp-matmul-tensor per $m = n = p = 2$, il che costituisce una seconda dimostrazione della @prop:tp-strassen.

::: figure fig:tp-strassen-products {fig=a2-tp-strassen-products width=1}
I sette prodotti di Strassen. La riga $k$ mostra tre griglie $2 \times 2$ per i blocchi di $A$, di $B$ e di $C$. Nelle prime due griglie una cella segnata con $+$ o $-$ entra nel fattore di $M_k$ con quel segno. Nella terza griglia una cella segnata è un elemento di $C$ che riceve $+M_k$ o $-M_k$. Ciascuna riga è un tensore puro $u_k \otimes v_k \otimes W_k$, e la somma delle sette righe è il tensore $\langle 2, 2, 2 \rangle$ del prodotto.
:::

L'anello nella @prop:tp-strassen può essere un anello di matrici. Quindi se $n$ è pari puoi dividere $A$ e $B$ in quattro blocchi di dimensione $n/2$, calcolare i sette prodotti di blocchi con lo stesso metodo e assemblare $C$ con l'@eq:tp-strassen-sums. La regola del prodotto a blocchi di A1 (@prop:block-product) dice che il risultato è $AB$.

::: algorithm alg:tp-strassen (Prodotto di Strassen)
1. siano $A$ e $B$ matrici $n \times n$, e sia $c$ una soglia di arresto
2. se $n \le c$, restituisci $AB$ col metodo scolastico
3. se $n$ è dispari, aggiungi una riga nulla e una colonna nulla a $A$ e a $B$, applica questo algoritmo, e cancella l'ultima riga e colonna del risultato
4. dividi $A$ e $B$ in quattro blocchi di dimensione $n/2$
5. calcola $M_1, \dots, M_7$ dell'@eq:tp-strassen-products, ciascuno con questo algoritmo
6. forma i quattro blocchi di $C$ con l'@eq:tp-strassen-sums, e restituisci $C$
:::

La funzione Go `Strassen` in `examples/A2/strassen/strassen.go` segue questi passi.

Contiamo le operazioni per $n = 2^k$ e la soglia $c = 1$. Sia $T(n)$ il numero di addizioni, sottrazioni e moltiplicazioni tra numeri. Il passo 5 fa 10 somme di blocchi e il passo 6 ne fa 8, ciascuna di $(n/2)^2$ elementi, quindi
$$ T(1) = 1, \qquad T(n) = 7\,T(n/2) + 18 \left(\frac{n}{2}\right)^{2}. $$
La soluzione è $T(n) = 7 n^{\log_2 7} - 6 n^2$. Poiché $\log_2 7 \approx 2.807$, questo è $O(n^{2.81})$, contro $2n^3 - n^2$ del metodo scolastico. A causa delle addizioni in più, il conteggio di Strassen è il minore solo a partire da $n = 1024$, quindi conviene fermarsi a una soglia. Un solo passo del metodo di Strassen, seguito dal metodo scolastico, richiede $7\bigl(2(n/2)^3 - (n/2)^2\bigr) + 18(n/2)^2 = \tfrac74 n^3 + \tfrac{11}{4} n^2$ operazioni, meno di $2n^3 - n^2$ non appena $n > 15$.

Il conteggio delle operazioni non è il tempo. La @fig:tp-strassen-speed mostra i tempi delle due funzioni Go su un solo core, con soglia 64. Il prodotto di Strassen è più veloce da $n = 1536$, e a $n = 2048$ è 1.51 volte più veloce, mentre il conteggio delle moltiplicazioni prevede $(8/7)^5 \approx 1.95$. Ogni somma di blocchi in `Strassen` alloca una nuova matrice, e le librerie che usano il metodo eseguono le somme sul posto.

::: figure fig:tp-strassen-speed {fig=a2-tp-strassen-speed width=1}
Tempi del prodotto scolastico `Plain` e di `Strassen` con soglia 64, dai test di `examples/A2/strassen`, su un solo core di un server AMD EPYC con Go 1.26. (a) I due tempi in secondi rispetto a $n$, entrambi su scala logaritmica. (b) Il tempo di `Plain` diviso per il tempo di `Strassen`: il prodotto di Strassen è più veloce sopra la linea a 1, che il rapporto attraversa tra $n = 1024$ e $n = 1536$.
:::

## L'esponente della moltiplicazione di matrici

::: definition def:tp-omega (Esponente della moltiplicazione di matrici) {lean="none: the definition counts the arithmetic operations of an algorithm, and Mathlib has no model of algebraic algorithms and their cost"}
L'**esponente della moltiplicazione di matrici** su un campo $F$ è l'estremo inferiore $\omega$ di tutti i $\tau$ tali che due matrici $n \times n$ su $F$ possano essere moltiplicate con $O(n^{\tau})$ addizioni, sottrazioni e moltiplicazioni in $F$.
:::

Il prodotto ha $n^2$ elementi e ciascuno richiede almeno un'operazione, quindi $2 \le \omega \le 3$. L'algoritmo di Strassen dà $\omega \le \log_2 7$. La stessa dimostrazione funziona per ogni algoritmo bilineare.

::: theorem thm:tp-rank-omega (Il rango limita l'esponente) {lean="none: the statement uses the exponent of matrix multiplication, which needs a model of algorithms and their cost that Mathlib does not have"}
Se il tensore $\langle m, m, m \rangle$ ha rango al massimo $r$, allora $\omega \le \log_m r$.
:::

::: proof
Scriviamo $AB = \sum_{k=1}^{r} u_k(A)\, v_k(B)\, W_k$ per matrici $m \times m$, come nell'@eq:tp-bilinear-algorithm, e sia $s$ il numero di addizioni e moltiplicazioni per costanti che usa oltre agli $r$ prodotti. Con $B = I$ le matrici $W_k$ generano tutte le matrici $m \times m$, quindi $r \ge m^2$. Ciascun prodotto mantiene il fattore di $A$ a sinistra, quindi la formula vale quando gli elementi sono blocchi. Per $n = m^k$, dividiamo le matrici in $m^2$ blocchi di dimensione $m^{k-1}$ e applichiamo la formula ricorsivamente. Il costo soddisfa $C(0) = 1$ e
$$ C(k) \le r\, C(k-1) + s\, m^{2(k-1)}. $$
Poiché $r \ge m^2$, questo dà $C(k) \le (1 + sk)\, r^k = (1 + s \log_m n)\, n^{\log_m r}$. Altre dimensioni $n$ vengono completate con zeri, quindi il costo è $O(n^{\tau + \varepsilon})$ con $\tau = \log_m r$ per ogni $\varepsilon > 0$.
:::

Questo trasforma una questione su tutte le dimensioni $n$ in una questione sul rango di tensori fissi. Il rango di $\langle 2, 2, 2 \rangle$ è esattamente 7 [@winograd1971]. Il rango di $\langle 3, 3, 3 \rangle$ non è noto, e un rango minore o uguale a 21 batterebbe $\log_2 7$.

I limiti su $\omega$ dopo il 1979 usano tensori che sono limiti di tensori di rango piccolo, come il tensore $t$ dell'@eq:tp-w-tensor. La @fig:tp-omega-bounds mostra il record anno per anno. Il limite $\omega < 2.3755$ di Coppersmith e Winograd, del 1990, ha resistito vent'anni. Il miglior limite pubblicato a dicembre 2026 è $\omega < 2.371339$, del 2025 [@almanduan2025]. Con lo stesso metodo, preprint del 2026 abbassano solo le ultime cifre, per esempio a $2.371177$ [@dupont2026]. È una congettura che $\omega = 2$. Due preprint di OpenAI fanno altre affermazioni: $\omega \le \frac94$ su $\mathbb{C}$, datato 2 ottobre 2026 [@openai2026t], e $\omega = \frac94$ su ogni campo, datato 24 novembre 2026 [@openai2026u]. Se la seconda affermazione è corretta, la congettura è falsa. Non sono stati sottoposti a revisione paritaria al momento della scrittura, e questo capitolo non li usa.

::: figure fig:tp-omega-bounds {fig=a2-tp-omega-bounds width=0.85}
Maggiorazioni di $\omega$ in base all'anno di pubblicazione, dal $\log_2 7 \approx 2.807$ di Strassen nel 1969 a $2.371339$ nel 2025. Ciascun punto è una maggiorazione pubblicata, e la linea a gradini è la migliore ottenuta fino a ogni anno. Il bordo in basso, a 2, è la minorazione, e la linea tratteggiata a 3 è il metodo scolastico. L'elenco degli articoli è nel file dati accanto allo script della figura.
:::

Le costanti nascoste in questi limiti sono così grandi che i metodi converrebbero solo per matrici molto più grandi di quelle che un computer può contenere. Il metodo di Strassen è l'eccezione, e ha un costo in termini di accuratezza. I suoi errori di arrotondamento sono limitati solo in termini di $\|A\|\,\|B\|$, quindi un elemento piccolo di $AB$ può perdere tutte le sue cifre [@higham2002, Capitolo 23]. Il Capitolo 14 ritorna agli errori della virgola mobile.

::: check chk:tp-rank
1. Calcola $AB$ per $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ e $B = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$ con i sette prodotti della @prop:tp-strassen.
2. Quale limite superiore per $\omega$ darebbe un algoritmo che moltiplica matrici $3 \times 3$ con 23 moltiplicazioni? È migliore di $\log_2 7$?
3. Perché la dimostrazione del @thm:tp-rank-omega richiede che gli elementi delle matrici possano non commutare?
:::
