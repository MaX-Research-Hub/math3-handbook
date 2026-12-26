---
title: Stabilità all'indietro
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/02-nla-stability.md
source_hash: "b09df988"
translator: agent
reviewed_by: ""
---

Un algoritmo calcola un'applicazione $f$ da dati a risposte, come $(A, b) \mapsto A^{-1} b$, e restituisce $\hat{y}$ al posto di $y = f(x)$. La distanza da $\hat{y}$ a $y$ è l'errore in avanti. Spesso è difficile stimarlo direttamente, e la @fig:nla-backward-error mostra l'altra domanda da porsi: per quali dati $\hat{y}$ è la risposta esatta?

::: figure fig:nla-backward-error {fig=a2-nla-backward-error width=0.9}
L'applicazione esatta $f$ manda $x$ in $y$, e l'algoritmo restituisce $\hat{y}$. Se $\hat{y} = f(\hat{x})$, la distanza da $x$ a $\hat{x}$ è un errore all'indietro, e la distanza da $y$ a $\hat{y}$ è l'errore in avanti.
:::

::: definition def:nla-backward-stable (Algoritmo stabile all'indietro) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
Un algoritmo per $f$ è **stabile all'indietro** se per ogni ingresso $x$ il suo risultato $\hat{y}$ secondo l'@eq:nla-model è $f(\hat{x})$ per un certo $\hat{x}$ con $\lVert \hat{x} - x \rVert \le c \, u \lVert x \rVert$. Qui $c$ dipende dalla dimensione del problema ma non da $x$ né da $u$.
:::

I dati di un calcolo sono raramente esatti. Provengono da misure o da un calcolo precedente con i suoi errori. Un algoritmo stabile all'indietro fornisce la risposta esatta a un problema entro l'incertezza dei suoi dati, e non si può pretendere di più da un algoritmo. Il prodotto scalare è stabile all'indietro per la @prop:nla-dot, con $c = \gamma_n / u \approx n$, se si lascia variare solo $y$. L'errore in avanti segue quindi dal condizionamento del problema: finché $\kappa \, c \, u$ è piccolo,
$$ \text{errore relativo in avanti} \lesssim \kappa \times \text{errore relativo all'indietro} . $$ {#eq:nla-rule}
Per un sistema lineare questo è il @thm:man-perturbation con $E = \hat{A} - A$ e $e = 0$. Quindi un risolutore stabile all'indietro perde circa $\log_{10} \kappa(A)$ delle 16 cifre decimali di `float64`, come mostrava la @fig:man-error-bound, e la perdita dipende dal problema, non dal risolutore.

Non ogni algoritmo accurato è stabile all'indietro. Il prodotto esterno $x y^{\mathsf T}$ viene calcolato con un errore relativo al massimo $u$ in ogni elemento, ma la matrice calcolata ha di solito rango 2 (@exr:nla-outer-product), quindi non è $\hat{x} \hat{y}^{\mathsf T}$ per nessuna coppia di vettori.

## QR di Householder ed eliminazione

Le due fattorizzazioni di A1 si comportano diversamente. La QR di Householder (@alg:householder-qr) moltiplica per riflessioni, che sono ortogonali, e un'applicazione ortogonale non ingrandisce gli errori nella 2-norma.

::: proposition prop:nla-householder-stable (La QR di Householder è stabile all'indietro) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
Sia $\hat{R}$ il fattore triangolare che l'@alg:householder-qr calcola per una matrice $A$ di dimensione $m \times n$ secondo l'@eq:nla-model. Esiste una $Q$ ortogonale con $A + \Delta A = Q \hat{R}$, e ogni colonna soddisfa $\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$ con $c_{mn}$ un multiplo modesto di $mn$.
:::

Non dimostriamo questo fatto; [@higham2002], Capitolo 19, lo fa. L'eliminazione è diversa, perché i suoi moltiplicatori possono essere grandi. Con il pivoting parziale ogni moltiplicatore ha modulo al massimo 1, ma gli elementi di $U$ possono comunque crescere. Il [fattore di crescita]{.idx} dell'eliminazione su $A$ è
$$ \rho_n = \frac{\max_{i, j} \lvert u_{ij} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
dove il massimo nel numeratore è esteso a tutte le matrici intermedie dell'eliminazione. L'analisi dell'errore di Wilkinson [@wilkinson1961], nella forma di [@higham2002], Capitolo 9, mostra che $\hat{L}$ e $\hat{U}$ calcolati soddisfano $\hat{L} \hat{U} = PA + \Delta A$ con $\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ elemento per elemento. Con $\lvert \hat{l}_{ij} \rvert \le 1$ ciò dà $\lvert \Delta a_{ij} \rvert \le \gamma_n \, n \rho_n \max \lvert a_{ij} \rvert$. Quindi l'eliminazione con pivoting parziale è stabile all'indietro quando $\rho_n$ è piccolo.

::: proposition prop:nla-growth (Il fattore di crescita) {lean="none: the proof follows the entries through each step of elimination with partial pivoting, and it is long"}
L'eliminazione con pivoting parziale su una matrice invertibile $n \times n$ ha $\rho_n \le 2^{n - 1}$. Il limite è raggiunto dalla matrice $W_n$ con 1 sulla diagonale e nell'ultima colonna, $-1$ sotto la diagonale e 0 altrove.
:::

::: proof
Un passo sostituisce $a_{ij}$ con $a_{ij} - l_{ik} a_{kj}$ con $\lvert l_{ik} \rvert \le 1$, quindi l'elemento più grande al massimo raddoppia. Ci sono $n - 1$ passi. Per $W_n$ non ci sono scambi di righe, poiché tutti i candidati a pivot hanno modulo 1, e il passo $k$ raddoppia l'ultima colonna sotto la riga $k$. Quindi l'ultima colonna di $U$ è $(1, 2, 4, \dots, 2^{n - 1})$. La @fig:nla-growth-factor confronta questo limite con la crescita per matrici casuali.
:::

::: figure fig:nla-growth-factor {fig=a2-nla-growth-factor width=0.95}
Il fattore di crescita dell'eliminazione con pivoting parziale per $n = 2, \dots, 40$. La matrice $W_n$ di Wilkinson (punti) raggiunge $2^{n - 1}$. Per matrici casuali con elementi normali indipendenti (cerchi, la media di 25 matrici per ogni $n$) la crescita resta sotto 10.
:::

Per $n = 60$ il limite $2^{59}$ volte $u$ è maggiore di 1, quindi il limite non promette nulla. La @fig:nla-growth-factor mostra che le matrici che si incontrano in pratica si comportano molto meglio. Perché una crescita grande sia così rara non è ancora del tutto chiaro; [@trefethenbau1997], Lezione 22, ne discute. Le librerie usano il pivoting parziale perché è economico e, in pratica, stabile.

::: check chk:nla-stability
1. Un risolutore per $Ax = b$ con $\kappa(A) = 10^{8}$ è stabile all'indietro con $c = 10$. Quante cifre corrette puoi aspettarti in `float64`?
2. Esegui l'eliminazione con pivoting parziale su $W_3$ e trova $\rho_3$.
3. Perché una $Q$ ortogonale dà $\lVert Q (v + e) - Qv \rVert_2 = \lVert e \rVert_2$?
:::
