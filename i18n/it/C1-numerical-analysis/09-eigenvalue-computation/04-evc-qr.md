---
title: L'algoritmo QR
source: content/C1-numerical-analysis/09-eigenvalue-computation/04-evc-qr.md
source_hash: "5592b750"
translator: agent
reviewed_by: ""
---

I metodi finora trovano un autovalore alla volta. Per trovarli tutti iteriamo su un'intera base alla volta, mantenendo la base ortonormale così che le colonne non ruotino tutte verso $v_1$. Questa idea, organizzata bene, è l'algoritmo QR dell'@alg:nla-qr. Questa sezione mostra perché funziona e perché gli shift lo rendono veloce.

## Iterazione simultanea

::: definition def:evc-simultaneous (Iterazione simultanea)
Sia $A$ una matrice $n \times n$ e sia $\hat Q_0$ una matrice $n \times p$ a colonne ortonormali. L'**iterazione simultanea** calcola, per $k = 1, 2, \dots$,
$$ Z_k = A \hat Q_{k - 1} , \qquad Z_k = \hat Q_k \hat R_k , $$
dove $\hat Q_k \hat R_k$ è la fattorizzazione QR di $Z_k$ con diagonale positiva in $\hat R_k$.
:::

::: lean def:evc-simultaneous
:::

La prima colonna di $\hat Q_k$ esegue il metodo delle potenze. Il sottospazio generato dalle prime $i$ colonne è $A^k$ applicato a quello generato dalle prime $i$ colonne di $\hat Q_0$, e la fattorizzazione QR ne sceglie semplicemente una base ortonormale. Quando $\lvert \lambda_i \rvert > \lvert \lambda_{i + 1} \rvert$, questo sottospazio tende al sottospazio invariante generato da $v_1, \dots, v_i$, con velocità $\lvert \lambda_{i + 1} / \lambda_i \rvert$ [@golubvanloan2013, Sezione 7.3]. Così la colonna $i$ di $\hat Q_k$, che è ortogonale alle prime $i - 1$, tende alla direzione in quel sottospazio ortogonale a $v_1, \dots, v_{i - 1}$.

Esempio: per una matrice reale simmetrica $A$ queste direzioni sono gli autovettori $v_1, \dots, v_n$ stessi, e $\hat Q_k^{\mathsf T} A \hat Q_k$ tende alla matrice diagonale degli autovalori.

Un caso contrario: se $A$ è una rotazione del piano di $90°$, allora $\lvert \lambda_1 \rvert = \lvert \lambda_2 \rvert = 1$, e la prima colonna di $\hat Q_k$ ruota di $90°$ a ogni passo senza convergere.

## L'algoritmo QR è un'iterazione simultanea

L'algoritmo QR senza shift pone $A_0 = A$ e, per $k \ge 1$, fattorizza $A_{k - 1} = Q_k R_k$ e moltiplica i fattori nell'altro ordine:

```go file=examples/C1/eigen/eigen.go region=qr-unshifted
q, r := QR(a)       // A_k = Q_{k+1} R_{k+1}
a = Mul(r, q)       // A_{k+1} = R_{k+1} Q_{k+1} = Q_{k+1}^T A_k Q_{k+1}
Qbar = Mul(Qbar, q) // the product Q_1 ... Q_{k+1}
```

::: theorem thm:evc-qr-simultaneous (QR e iterazione simultanea)
Sia $A$ invertibile, prendi le fattorizzazioni QR con diagonale positiva in $R_k$, e sia $\bar Q_k = Q_1 Q_2 \cdots Q_k$ e $\bar R_k = R_k \cdots R_2 R_1$. Allora
$$ A^{k} = \bar Q_k \bar R_k , \qquad A_k = \bar Q_k^{\mathsf T} A \bar Q_k . $$ {#eq:evc-qr-power}
Quindi $\bar Q_k$ è uguale alla matrice $\hat Q_k$ dell'iterazione simultanea con $p = n$ e $\hat Q_0 = I$.
:::

::: proof
Poiché $R_k = Q_k^{\mathsf T} A_{k - 1}$, si ha $A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$, e per induzione ottieni $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$. Per le potenze, il caso $k = 1$ è $A = Q_1 R_1$. Se $A^{k - 1} = \bar Q_{k - 1} \bar R_{k - 1}$, allora
$$ A^{k} = A \bar Q_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} A_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} Q_k R_k \bar R_{k - 1} = \bar Q_k \bar R_k , $$
dove il secondo passaggio usa $A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1}$. Per l'ultima affermazione, supponi $\hat Q_{k - 1} = \bar Q_{k - 1}$. Allora $Z_k = A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1} = \bar Q_k R_k$, una fattorizzazione QR con diagonale positiva. Poiché $Z_k$ è invertibile, questa fattorizzazione è unica, quindi $\hat Q_k = \bar Q_k$.
:::

::: lean thm:evc-qr-simultaneous
:::

Così l'elemento $(i, j)$ di $A_k$ è $q_i^{\mathsf T} A q_j$ per le colonne $q_i$ di $\bar Q_k$. Per una matrice simmetrica $A$ con $\lvert \lambda_1 \rvert > \dots > \lvert \lambda_n \rvert$, gli elementi fuori diagonale tendono a 0 e l'elemento sottodiagonale $(j + 1, j)$ decresce di circa $\lvert \lambda_{j + 1} / \lambda_j \rvert$ per passo [@trefethenbau1997, Lezione 28]. L'algoritmo QR svolge questo lavoro senza calcolare esplicitamente $A^k$, e i fattori ortogonali lo rendono stabile all'indietro. Il volume A2 riduce prima $A$ a forma di Hessenberg (@thm:nla-hessenberg), poiché un passo QR mantiene quella forma e costa allora $O(n^{2})$ flop (@thm:nla-qr-step); una matrice simmetrica diventa tridiagonale, e un passo costa $O(n)$.

La @fig:evc-qr (a) esegue 40 passi senza shift sulla matrice tridiagonale $B$ della @fig:evc-rqi. I quattro elementi sottodiagonali decrescono secondo i rapporti $0.73$, $0.71$, $0.60$ e $0.14$. Solo l'ultima converge in tempi ragionevoli.

## Deflazione e shift

Quando l'elemento $h_{n, n - 1}$ è inferiore all'unità di arrotondamento per $\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$, lo poni a 0. La matrice è allora a blocchi triangolari, $h_{nn}$ è un autovalore di una matrice a quella distanza da $H$, e l'iterazione continua sul blocco principale $(n - 1) \times (n - 1)$. Questo passaggio è la **deflazione**. Se qualche altro elemento sottodiagonale diventa trascurabile, il problema si divide in due problemi più piccoli nello stesso modo.

L'ultima riga converge più velocemente, e uno shift la rende ancora più veloce. Un passo con shift $s$ fattorizza $A_{k - 1} - sI = Q_k R_k$ e pone $A_k = R_k Q_k + sI$. Per il @thm:evc-qr-simultaneous applicato a $A - sI$, l'ultima colonna di $\bar Q_k$ esegue l'iterazione inversa con shift $s$ (@exr:nla-qr-power), quindi $h_{n, n - 1}$ decresce del fattore $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ della @prop:evc-inverse-rate. Con $s = h_{nn}$, che è il quoziente di Rayleigh dell'ultima colonna, si ottiene l'iterazione del quoziente di Rayleigh, e per una matrice simmetrica la convergenza è cubica. C'è però un caso in cui fallisce.

::: example ex:evc-qr-stall
Prendi $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, con autovalori $1$ e $-1$. Lo shift di Rayleigh è $h_{22} = 0$. La fattorizzazione QR è $A = A \cdot I$, quindi $RQ = A$, e l'iterazione non si muove. Il vettore $e_2$ ha quoziente di Rayleigh 0, esattamente a metà tra i due autovalori, e l'iterazione inversa che parte da lì non sceglie nessuno dei due.
:::

::: definition def:evc-wilkinson-shift (Sfasamento di Wilkinson)
Sia il blocco $2 \times 2$ terminale di $H$ pari a $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$. Lo **shift di Wilkinson** è l'autovalore di questo blocco più vicino a $d$. Per un blocco simmetrico ($c = b$) è
$$ s = d - \frac{\operatorname{sign}(\delta) \, b^{2}}{\lvert \delta \rvert + \sqrt{\delta^{2} + b^{2}}} , \qquad \delta = \frac{a - d}{2} , $$ {#eq:evc-wilkinson-shift}
con $\operatorname{sign}(0) = 1$.
:::

::: lean def:evc-wilkinson-shift
:::

Nell'@ex:evc-qr-stall il blocco è tutta la matrice, e lo shift di Wilkinson è un autovalore esatto, quindi un passo basta per la deflazione. In generale lo shift è buono quanto lo shift di Rayleigh vicino alla convergenza, poiché allora $b$ è piccolo e $s - d = O(b^{2})$. Lontano dalla convergenza usa più informazioni della matrice. Wilkinson dimostrò che per una matrice tridiagonale simmetrica l'algoritmo QR con questo shift converge sempre [@wilkinson1968], e in pratica occorrono due o tre passi per autovalore. Il ciclo con shift di `Eig`, con il test di deflazione, è:

```go file=examples/C1/eigen/eigen.go region=qr-shifted
if cmplx.Abs(h[n-1][n-2]) <= eps*(cmplx.Abs(h[n-1][n-1])+cmplx.Abs(h[n-2][n-2])) {
    eig = append(eig, h[n-1][n-1]) // deflation: h_nn is an eigenvalue
    n, since = n-1, 0
    continue
}
s := Wilkinson(h[n-2][n-2], h[n-2][n-1], h[n-1][n-2], h[n-1][n-1])
if since > 0 && since%10 == 0 { // an exceptional shift breaks a rare cycle
    s = h[n-1][n-1] + complex(0.75*cmplx.Abs(h[n-1][n-2]), 0.5*cmplx.Abs(h[n-1][n-2]))
}
qrStep(h, n, s) // the leading n by n block becomes RQ + sI
steps, since = steps+1, since+1
```

La @fig:evc-qr (b) lo esegue su $B$. Ogni elemento sottodiagonale aspetta di diventare l'ultimo del blocco attivo, e poi scende sotto $10^{-12}$ in due o tre passi. L'intera esecuzione richiede 9 passi per cinque autovalori.

::: figure fig:evc-qr {fig=c1-evc-qr width=0.95}
Gli elementi sottodiagonali $\lvert h_{j + 1, j} \rvert$ degli iterati QR per la matrice tridiagonale $B$. (a) Senza shift ciascuno decresce del fattore $\lambda_{j + 1} / \lambda_j$; la linea in colore è $j = 4$, con fattore $0.14$. (b) Con lo shift di Wilkinson e la deflazione tutti e cinque gli autovalori vengono determinati in 9 passi.
:::

Una matrice reale non simmetrica può avere autovalori complessi, e allora lo shift di Wilkinson è complesso. `Eig` lavora con aritmetica complessa. Francis invece combina i due passi con shift $s$ e $\bar s$ in un solo passo in aritmetica reale, e lo applica implicitamente alla matrice di Hessenberg [@francis1962]. Questo doppio shift è alla base del metodo in LAPACK (@exr:nla-francis). Con esso, tutti gli autovalori di una matrice densa $n \times n$ costano circa $10 n^{3}$ flop, e gli autovettori circa $15 n^{3}$ in più [@golubvanloan2013, Sezione 7.5].

::: pitfall pit:evc-no-hessenberg
Non eseguire passi QR su una matrice piena. Ogni passo costerebbe allora $O(n^{3})$ flop, contro $O(n^{2})$ sulla forma di Hessenberg, e la riduzione a quella forma costa circa quanto uno o due di quei passi.
:::

::: check chk:evc-qr
1. Dimostra che $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ per un passo QR senza shift.
2. Gli autovalori di una matrice simmetrica $A$ sono $8, 4, 2, 1$. Con quale fattore decresce ogni elemento sottodiagonale senza shift?
3. Calcola lo shift di Wilkinson del blocco $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.
:::
