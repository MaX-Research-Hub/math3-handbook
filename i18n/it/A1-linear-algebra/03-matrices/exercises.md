---
title: Esercizi
source: content/A1-linear-algebra/03-matrices/exercises.md
source_hash: "768d66ec"
translator: agent
reviewed_by: ""
---

::: exercise exr:products-small {level=1}
Siano $A = \begin{bmatrix} 1 & 2 \\ 0 & -1 \end{bmatrix}$, $B = \begin{bmatrix} 3 & 1 \\ 2 & 0 \end{bmatrix}$ e $C = \begin{bmatrix} 1 & 0 & 2 \\ -1 & 1 & 0 \end{bmatrix}$.

1. Calcola $AB$, $BA$ e $A^2$.
2. Quale tra i prodotti $AC$ e $CA$ è definito? Calcolalo e indica le sue dimensioni.
3. Calcola $A\mathbf{x}$ per $\mathbf{x} = (2, -1)$ come combinazione delle colonne di $A$.
:::

::: exercise exr:inverses-small {level=1}
Trova l'inversa di ogni matrice, oppure dimostra che non ne esiste. Verifica ogni inversa che trovi con un prodotto.

1. $\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$
4. $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$
:::

::: exercise exr:lu-three {level=1}
1. Trova la fattorizzazione LU di $A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{bmatrix}$.
2. Usa i fattori per risolvere $A\mathbf{x} = (4, 10, 24)$ con due sistemi triangolari.
3. Dimostra che $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ non ammette fattorizzazione LU, e trova una matrice di permutazione $P$ tale che $PA$ la ammetta.
:::

::: exercise exr:transpose-practice {level=1}
Siano $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}$ e $B = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 1 & 0 \end{bmatrix}$.

1. Calcola $(AB)^{\mathsf T}$ e $B^{\mathsf T}A^{\mathsf T}$, e verifica che sono uguali.
2. Calcola $A^{\mathsf T}A$, e verifica che è simmetrica.
3. Calcola il prodotto delle matrici simmetriche $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ e $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. È simmetrica?
:::

::: exercise exr:powers {level=1}
1. Calcola $A^2$ e $A^3$ per $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$. Indovina $A^n$ e dimostra la tua congettura per induzione.
2. Calcola $D^n$ per $D = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$.
3. Calcola $R^2$ e $R^4$ per la rotazione $R = R_{90}$ della @sec:matrices-as-maps, e di' che cosa fanno al piano.
4. Trova una matrice $N \neq 0$ di tipo $2 \times 2$ tale che $N^2 = 0$.
:::

::: exercise exr:geometric-maps {level=2}
Trova la matrice di ogni applicazione del piano dalle immagini di $\mathbf{e}_1$ e $\mathbf{e}_2$.

1. La riflessione rispetto all'asse $y$.
2. La rotazione di $45^\circ$.
3. La proiezione sulla retta $y = x$, che manda ogni punto nel punto della retta più vicino.
4. La riflessione rispetto alla retta $y = x$, seguita dalla rotazione di $90^\circ$. Calcola la matrice come prodotto e identifica l'applicazione ottenuta.
5. Sia $P$ la matrice del punto 3. Dimostra che $P^2 = P$ e spiega il risultato con un disegno.
:::

::: exercise exr:commuting {level=2}
1. Trova tutte le matrici $B$ $2 \times 2$ tali che $AB = BA$ per $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$.
2. Trova tutte le matrici $B$ $2 \times 2$ tali che $DB = BD$ per $D = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$.
3. Dimostra che una matrice $2 \times 2$ che commuta con ogni matrice $2 \times 2$ è un multiplo $cI$ dell'identità.
:::

::: exercise exr:block-triangular-inverse {level=2}
1. Siano $A$ e $D$ matrici quadrate invertibili. Usa la @prop:block-product per verificare l'@eq:block-triangular-inverse: moltiplica la matrice a blocchi per l'inversa proposta in entrambi gli ordini.
2. Usa la formula per trovare l'inversa di
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 1 & 2 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. Trova l'inversa di una matrice triangolare inferiore a blocchi $\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}$ con $A$ e $D$ invertibili.
:::

::: exercise exr:counting-walks {level=2}
Considera il cammino con quattro vertici e gli archi $1$-$2$, $2$-$3$ e $3$-$4$.

1. Scrivi la sua matrice di adiacenza $A$, e calcola $A^2$ e $A^3$.
2. Elenca le passeggiate di lunghezza 3 dal vertice 1 al vertice 2, e confronta con $A^3$.
3. Dimostra che per ogni grafo, $(A^2)_{ii}$ è il grado del vertice $i$.
4. Spiega perché $(A^k)_{ij} = 0$ per questo cammino quando $k + i + j$ è dispari.
:::

::: exercise exr:translation-trick {level=2}
Scrivi il punto $(x, y)$ del piano come il vettore $(x, y, 1)$ di $\mathbb{R}^3$. Per numeri $a$ e $b$, poni
$$ T(a, b) = \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} . $$

1. Dimostra che $T(a, b)$ manda $(x, y, 1)$ in $(x + a, y + b, 1)$, quindi trasla il piano secondo il vettore $(a, b)$.
2. Dimostra che $T(a, b)T(c, d) = T(a + c, b + d)$, e trova l'inversa di $T(a, b)$.
3. Per una matrice $M$ di tipo $2 \times 2$, chiama $\hat M$ la matrice $3 \times 3$ a blocchi $\begin{bmatrix} M & \mathbf{0} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}$. Dimostra che $\hat M$ agisce su $(x, y)$ come $M$ e mantiene l'ultima componente uguale a 1.
4. La rotazione di $90^\circ$ attorno al punto $(1, 0)$ si ottiene «traslando $(1, 0)$ nell'origine, ruotando, traslando di nuovo». Scrivi la sua matrice come prodotto di tre matrici, calcolala, e verifica che lascia fisso il punto $(1, 0)$.
:::

::: exercise exr:symmetric-split {level=2}
1. Sia $A$ una matrice quadrata. Dimostra che $S = \tfrac12 (A + A^{\mathsf T})$ è simmetrica, che $K = \tfrac12 (A - A^{\mathsf T})$ è antisimmetrica, e che $A = S + K$.
2. Dimostra che questa decomposizione è unica: se $A = S' + K'$ con $S'$ simmetrica e $K'$ antisimmetrica, allora $S' = S$ e $K' = K$.
3. Decomponi $\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix}$ in questo modo.
4. Dimostra che $\mathbf{x}^{\mathsf T}K\mathbf{x} = 0$ per ogni matrice antisimmetrica $K$ e ogni vettore $\mathbf{x}$. Deduci che $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$.
:::

::: exercise exr:one-sided-inverse-proof {level=3 lean=true}
Dimostra il @thm:one-sided-inverse dal @cor:more-unknowns, senza usare la forma a scala ridotta. Siano $A$ e $B$ matrici $n \times n$ con $AB = I$.

1. Dimostra che $B\mathbf{x} = \mathbf{0}$ solo per $\mathbf{x} = \mathbf{0}$.
2. Sia $\mathbf{y}$ un vettore di $\mathbb{R}^n$. Applica il @cor:more-unknowns alla matrice $[\,B \;\, \mathbf{y}\,]$ di tipo $n \times (n + 1)$, e dimostra che $\mathbf{y} = B\mathbf{z}$ per un opportuno $\mathbf{z}$.
3. Deduci che $BA\mathbf{y} = \mathbf{y}$ per ogni $\mathbf{y}$, quindi $BA = I$.
:::

::: exercise exr:nilpotent {level=3}
Una matrice quadrata $N$ è nilpotente quando $N^k = 0$ per un certo $k \geq 1$.

1. Dimostra che $(I - N)(I + N + N^2 + \dots + N^{k-1}) = I$ quando $N^k = 0$. Quindi $I - N$ è invertibile.
2. Trova $(I - N)^{-1}$ per $N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$.
3. Dimostra che ogni matrice $n \times n$ triangolare superiore a diagonale nulla soddisfa $N^n = 0$.
4. Dimostra che una matrice nilpotente non è mai invertibile.
:::

::: exercise exr:second-difference-lu {level=3}
Sia $K_n$ la matrice $n \times n$ delle seconde differenze della @sec:lu, con 2 sulla diagonale e $-1$ accanto ad essa.

1. Dimostra per induzione su $k$ che l'eliminazione su $K_n$ non richiede scambi di righe, che il $k$-esimo pivot è $\tfrac{k+1}{k}$, e che il moltiplicatore nella riga $k + 1$ è $-\tfrac{k}{k+1}$.
2. Deduci che $L$ e $U$ hanno lo schema della @fig:lu-pattern, e che il prodotto dei pivot è $n + 1$.
3. Verifica che l'inversa di $K_3$ è $\tfrac14 \begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$, e che non ha nessun elemento nullo.
:::

::: exercise exr:triangular-products {level=3}
1. Dimostra che il prodotto di due matrici $n \times n$ triangolari inferiori è triangolare inferiore, e che il prodotto di due matrici triangolari inferiori unitarie è triangolare inferiore unitaria.
2. Dimostra che una matrice triangolare inferiore unitaria è invertibile, e che la sua inversa è triangolare inferiore unitaria.
3. Dimostra gli stessi fatti per le matrici triangolari superiori a elementi diagonali non nulli.
4. Dimostra che una matrice che è contemporaneamente triangolare inferiore unitaria e triangolare superiore è $I$. Con i punti da 1 a 3, questo completa la dimostrazione dell'unicità nel @thm:lu.
:::

::: exercise exr:trace-ab {level=3}
La traccia $\operatorname{tr} A$ di una matrice quadrata $A$ è la somma dei suoi elementi diagonali.

1. Dimostra che $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ per una matrice $A$ di tipo $m \times n$ e una matrice $B$ di tipo $n \times m$, anche quando $AB$ e $BA$ hanno dimensioni diverse.
2. Dimostra che non esistono due matrici $n \times n$ che soddisfino $AB - BA = I$.
3. Trova tre matrici $2 \times 2$, $A$, $B$ e $C$, con $\operatorname{tr}(ABC) \neq \operatorname{tr}(ACB)$. Quindi la traccia non resta la stessa per ogni cambio di ordine.
:::

::: exercise exr:strassen {level=4 compute=true source=strassen1969}
Nel 1969 Volker Strassen scoprì che due matrici $2 \times 2$ possono essere moltiplicate con 7 moltiplicazioni invece di 8 [@strassen1969]. Siano $A$ e $B$ matrici $2 \times 2$, e poni
$$ \begin{aligned} M_1 &= (a_{11} + a_{22})(b_{11} + b_{22}), & M_2 &= (a_{21} + a_{22})\,b_{11}, & M_3 &= a_{11}(b_{12} - b_{22}), \\ M_4 &= a_{22}(b_{21} - b_{11}), & M_5 &= (a_{11} + a_{12})\,b_{22}, & M_6 &= (a_{21} - a_{11})(b_{11} + b_{12}), \\ M_7 &= (a_{12} - a_{22})(b_{21} + b_{22}) . \end{aligned} $$

1. Dimostra che $AB = \begin{bmatrix} M_1 + M_4 - M_5 + M_7 & M_3 + M_5 \\ M_2 + M_4 & M_1 - M_2 + M_3 + M_6 \end{bmatrix}$. Verifica che la dimostrazione non usa mai $xy = yx$, quindi le formule valgono quando gli elementi sono blocchi quadrati della stessa dimensione.
2. Per $n = 2^k$, applica le formule a blocchi di dimensione $n/2$, e poi di nuovo all'interno di ogni prodotto di blocchi. Dimostra che il prodotto di due matrici $n \times n$ richiede allora $7^k = n^{\log_2 7}$ moltiplicazioni tra numeri, dove $\log_2 7 \approx 2.807$.
3. Ogni passo richiede anche 18 addizioni di blocchi. Dimostra che il numero totale di operazioni è al massimo una costante per $n^{\log_2 7}$.
4. Scrivi un programma che usa le formule per blocchi grandi e l'@alg:matrix-product sotto una soglia $s$. Trova con delle prove il valore migliore di $s$ sul tuo computer, e il valore di $n$ a partire dal quale il programma è più veloce dell'@alg:matrix-product. Misura anche l'errore massimo rispetto al prodotto diretto per elementi casuali.
:::

::: exercise exr:band-lu-count {level=4 source=golubvanloan2013}
Una matrice $A$ di tipo $n \times n$ ha banda $w$ quando $a_{ij} = 0$ per $|i - j| > w$. Supponi che l'eliminazione su $A$ non richieda scambi di righe.

1. Dimostra che $L$ e $U$ mantengono la banda: $l_{ij} = 0$ per $i - j > w$ e $u_{ij} = 0$ per $j - i > w$.
2. Conta le operazioni dell'eliminazione nell'@alg:lu quando si omettono gli elementi fuori dalla banda. Dimostra che il conteggio è circa $2nw^2$ quando $w$ è piccolo rispetto a $n$. Per il caso tridiagonale $w = 1$, mostra che la fattorizzazione e le due risoluzioni triangolari richiedono insieme circa $8n$ operazioni.
3. Ora ammetti scambi di righe per il pivoting parziale. Mostra con un esempio con $w = 1$ che $U$ può avere due diagonali non nulle sopra la diagonale principale. Spiega perché non ne ha mai più di $2w$.

Golub e Van Loan trattano le matrici a banda e questi conteggi in [@golubvanloan2013, Sezione 4.3].
:::

## Parliamone

- Spiega a un amico perché $AB$ e $BA$ sono spesso diverse, con due applicazioni del piano: una rotazione e uno scorrimento. Prova entrambi gli ordini su un disegno di una casa su carta quadrettata.
- Discuti con un compagno o una compagna perché l'inversa di un prodotto inverte l'ordine, $(AB)^{-1} = B^{-1}A^{-1}$. Metti prima i calzini e poi le scarpe: in che ordine li togli?
- Insegna a qualcuno l'idea che una matrice sposta ogni punto del piano. Fai una griglia e un piccolo disegno, chiedi di scegliere una matrice $2 \times 2$, e tracciate insieme il disegno trasformato.
- Un piccolo progetto: raduna un gruppo di amici e scrivi chi conosce chi come matrice di adiacenza. Calcola $A^2$ e $A^3$ con un programma, e trova le due persone con il maggior numero di amici in comune. Mostra i risultati al gruppo, senza nomi se lo preferiscono.
