---
title: Soluzioni
source: content/C1-numerical-analysis/07-direct-methods/solutions.md
source_hash: "7cb867c1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dls-lu
1. $y_1 = 3$ e $y_2 = 4 - 2 \cdot 3 = -2$.
2. $\frac{2}{3} \cdot 100^{3} \approx 6.7 \cdot 10^{5}$ flop.
3. La fattorizzazione costa $\frac{2}{3} \cdot 300^{3} = 1.8 \cdot 10^{7}$ flop e le 50 risoluzioni costano $50 \cdot 2 \cdot 300^{2} = 9 \cdot 10^{6}$. La fattorizzazione è il doppio.
:::

::: answer chk:dls-pivoting
1. Scambia le righe: $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $L = \begin{pmatrix} 1 & 0 \\ \frac{1}{2} & 1 \end{pmatrix}$ e $U = \begin{pmatrix} 4 & 1 \\ 0 & \frac{1}{2} \end{pmatrix}$.
2. L'ultima colonna di $U$ è $(1, 2, 4)^{\mathsf T}$, quindi $\rho_3 = 4$.
3. Il pivot è l'elemento più grande della sua colonna, quindi ogni moltiplicatore è un elemento diviso per uno più grande. Ma un passo aggiunge un multiplo della riga pivot alle altre righe e gli elementi possono comunque raddoppiare a ogni passo.
:::

::: answer chk:dls-backward
1. La dimostrazione limita l'errore di ogni elemento con le grandezze dei termini sommati, che sono i prodotti $\hat{l}_{ik} \hat{u}_{kj}$. Questi possono essere molto più grandi di $a_{ij}$ quando gli elementi crescono, e un limite in $\lvert A \rvert$ sarebbe allora falso.
2. L'errore relativo è circa $\kappa u \approx 10^{6} \cdot 1.1 \cdot 10^{-16} \approx 10^{-10}$, quindi circa 10 cifre corrette. Un fattore di crescita pari a 4 cambia questo risultato di meno di una cifra.
3. Nessuna delle due modifiche cambierebbe molto. La crescita con il pivoting parziale è già piccola per queste matrici, quindi l'errore all'indietro resta vicino a $u$, e l'errore in avanti è determinato da $\kappa$.
:::

::: answer chk:dls-refinement
1. Riutilizza i fattori: il residuo costa $2n^{2}$ flop e le due risoluzioni triangolari altri $2n^{2}$.
2. $\varphi/(1 - 2\eta) = 10^{-16}/(1/2) = 2 \cdot 10^{-16}$.
3. Allora $\eta$ non è inferiore a $\frac{1}{2}$: le correzioni calcolate possono essere sbagliate in ogni cifra e l'ipotesi del @thm:dls-refinement non è soddisfatta.
:::

::: answer chk:dls-band
1. Ampiezza di banda inferiore 0 e superiore 1.
2. $8 \cdot 1{,}000 - 7 = 7{,}993$ flop.
3. Per righe, sì: $3 > 2$ in ogni riga. Per colonne, no: la prima colonna ha $3 = 1 + 2$.
:::

::: answer chk:dls-sparse
1. `Val` $= (1, 1, 1)$, `Col` $= (0, 1, 2)$ e `RowPtr` $= (0, 1, 2, 3)$.
2. Il vertice 2 ha come vicini 1 e 3, quindi appare l'unico arco di riempimento $\{1, 3\}$.
3. Una foglia ha grado 1, il grado minimo di un albero connesso con più di un vertice, e ogni albero ha foglie. Eliminare una foglia toglie un solo arco e non ne crea di nuovi, e il resto è di nuovo un albero. Quindi non c'è alcun riempimento.
:::

::: answer chk:dls-least-squares
1. Le equazioni normali danno un errore di circa $\kappa^{2} u \approx 10^{-6}$, quindi circa 6 cifre; QR dà circa $\kappa u \approx 10^{-11}$, quindi circa 11 cifre.
2. Le riflessioni applicate a $b$ danno direttamente $Q^{\mathsf T} b$. Formare $Q$ costerebbe più flop e $m^{2}$ o $mn$ numeri di memoria, e non è necessario.
3. Quando $\operatorname{fl}(1 + \epsilon^{2}) = 1$, cioè quando $\epsilon^{2} \le u$, ovvero $\epsilon \lesssim 1.05 \cdot 10^{-8}$.
:::

## Esercizi

::: hint exr:dls-lu-3x3
Il primo pivot è 8, nella terza riga. Al secondo passo confronta i valori assoluti dei due elementi nella colonna 2.
:::

::: solution exr:dls-lu-3x3
1. Il passo 1 porta la riga 3 in cima, con i moltiplicatori $\frac{1}{4}$ e $\frac{1}{2}$. Il passo 2 scambia le righe rimanenti, poiché $\lvert -\frac{3}{4} \rvert > \lvert -\frac{1}{2} \rvert$. Il risultato è
$$ P = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} , \quad L = \begin{pmatrix} 1 & 0 & 0 \\ \frac{1}{4} & 1 & 0 \\ \frac{1}{2} & \frac{2}{3} & 1 \end{pmatrix} , \quad U = \begin{pmatrix} 8 & 7 & 9 \\ 0 & -\frac{3}{4} & -\frac{5}{4} \\ 0 & 0 & -\frac{2}{3} \end{pmatrix} . $$
2. Gli elementi sotto la diagonale sono $\frac{1}{4}$, $\frac{1}{2}$ e $\frac{2}{3}$.
3. $Pb = (24, 4, 10)^{\mathsf T}$. La sostituzione in avanti dà $y = (24, -2, -\frac{2}{3})^{\mathsf T}$ e la sostituzione all'indietro dà $x = (1, 1, 1)^{\mathsf T}$.
:::

::: hint exr:dls-forward-cost
La riga $i$ richiede $i - 1$ prodotti, $i - 1$ sottrazioni e una divisione.
:::

::: solution exr:dls-forward-cost
1. La riga $i$ costa $2(i - 1) + 1 = 2i - 1$ flop e $\sum_{i = 1}^{n} (2i - 1) = n^{2}$.
2. Con 1 sulla diagonale non c'è divisione, quindi il costo è $n^{2} - n$.
:::

::: hint exr:dls-thomas-4
Qui $a_i = c_i = -1$ e $b_i = 2$, quindi $m_i = -1/u_{i - 1}$ e $u_i = 2 + m_i$.
:::

::: solution exr:dls-thomas-4
La passata in avanti dà $u = (2, \frac{3}{2}, \frac{4}{3}, \frac{5}{4})$, $m = (-\frac{1}{2}, -\frac{2}{3}, -\frac{3}{4})$ per $i = 2, 3, 4$, e $y = (1, \frac{1}{2}, \frac{1}{3}, \frac{5}{4})$. La passata all'indietro dà $x_4 = 1$, $x_3 = (\frac{1}{3} + 1)/\frac{4}{3} = 1$, $x_2 = (\frac{1}{2} + 1)/\frac{3}{2} = 1$ e $x_1 = (1 + 1)/2 = 1$. Verifica: $2 - 1 = 1$, $-1 + 2 - 1 = 0$ due volte e $-1 + 2 = 1$.
:::

::: hint exr:dls-growth-given
Elenca tutti gli elementi di $A$ e di ogni matrice dell'eliminazione e prendi il più grande.
:::

::: solution exr:dls-growth-given
1. Senza pivoting, l'elemento $(2, 2)$ diventa $1 - 10 \cdot 1 = -9$, quindi $\rho_2 = 9$. Con il pivoting parziale le righe vengono scambiate, l'elemento diventa $1 - 0.1 = 0.9$ e $\rho_2 = 1$.
2. I candidati nella colonna 1 hanno lo stesso valore assoluto, quindi non c'è scambio. L'elemento $(2, 2)$ diventa $-2 - 2 = -4$, quindi $\rho_2 = 4/2 = 2$.
:::

::: hint exr:dls-no-pivot-fails
Per la parte 2, calcola la distanza tra i numeri in virgola mobile vicino a $1/\epsilon$ e quando $1$ o $2$ è minore della sua metà.
:::

::: solution exr:dls-no-pivot-fails
1. $LU$ ha l'elemento $(1, 1)$ uguale a $u_{11}$, quindi $u_{11} = 0$. L'elemento $(2, 1)$ è $l_{21} u_{11} = 0$, ma deve essere 1.
2. Il moltiplicatore è $1/\epsilon = 2^{k}$ con $k \ge 55$. Sotto $2^{k}$ la distanza tra i numeri in virgola mobile è $2^{k - 53} \ge 4$. Quindi $\operatorname{fl}(1 - 2^{k}) = -2^{k}$ e anche $\operatorname{fl}(2 - 2^{k}) = -2^{k}$, poiché 2 è al massimo metà della distanza e un caso di parità viene arrotondato al vicino pari $-2^{k}$. Allora $\hat{x}_2 = 1$ e $\hat{x}_1 = (1 - 1)/\epsilon = 0$. Per $\epsilon = u/2 = 2^{-54}$ la distanza sotto $2^{54}$ è 2, quindi $2^{54} - 2$ è esatto mentre $1 - 2^{54}$ è un caso di parità che viene arrotondato a $-2^{54}$. Allora $\hat{x}_2 = 1 - 2^{-53}$ e $\hat{x}_1 = 2^{-53}/2^{-54} = 2$, di nuovo sbagliato.
3. $A_\epsilon^{-1} = \frac{1}{\epsilon - 1} \begin{pmatrix} 1 & -1 \\ -1 & \epsilon \end{pmatrix}$, quindi $\lVert A_\epsilon \rVert_\infty = 2$, $\lVert A_\epsilon^{-1} \rVert_\infty = 2/(1 - \epsilon)$ e $\kappa_\infty \approx 4$. Il problema è ben condizionato e l'eliminazione con pivoting parziale lo risolve con piena precisione. L'errore deriva dalla crescita $\rho_2 \approx 1/\epsilon$.
:::

::: hint exr:dls-wilkinson-growth
A ogni passo la riga pivot ha un 1 sulla diagonale, zeri alla sua destra tranne che nell'ultima colonna.
:::

::: solution exr:dls-wilkinson-growth
1. $W_4 = \begin{pmatrix} 1 & 0 & 0 & 1 \\ -1 & 1 & 0 & 1 \\ -1 & -1 & 1 & 1 \\ -1 & -1 & -1 & 1 \end{pmatrix}$. Tutti i candidati nella colonna 1 hanno valore assoluto 1, quindi la prima riga resta al suo posto. Sommando la riga 1 alle righe 2, 3 e 4 si ottengono le righe $(0, 1, 0, 2)$, $(0, -1, 1, 2)$ e $(0, -1, -1, 2)$. Il passo 2 aggiunge la nuova riga 2 alle ultime due righe: $(0, 0, 1, 4)$ e $(0, 0, -1, 4)$. Il passo 3 dà $(0, 0, 0, 8)$. Quindi l'ultima colonna di $U$ è $(1, 2, 4, 8)^{\mathsf T}$.
2. Sommando la riga pivot $j$ a una riga sottostante cambia solo la colonna $j$, che diventa 0, e l'ultima colonna, poiché la riga pivot è nulla altrove. Quindi gli elementi $-1$ nella colonna $k$ sotto la diagonale restano invariati fino al passo $k$. Lì il pivot è 1 e i moltiplicatori sono $-1$.
:::

::: hint exr:dls-dominance-columns
La prima colonna ha $\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert$.
:::

::: solution exr:dls-dominance-columns
1. $\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert \ge \lvert a_{i1} \rvert$ per ogni $i \ge 2$, quindi $a_{11}$ è il candidato più grande e non c'è scambio.
2. La formula $a'_{ij} = a_{ij} - a_{i1} a_{1j}/a_{11}$ non cambia quando $A$ viene sostituita da $A^{\mathsf T}$ e $(i, j)$ da $(j, i)$. Quindi il blocco rimanente di $A^{\mathsf T}$ è la trasposta del blocco rimanente di $A$. Poiché $A^{\mathsf T}$ è strettamente diagonalmente dominante per righe, lo è anche il suo blocco rimanente per il @thm:dls-diagonal-dominance, e il blocco rimanente di $A$ è strettamente diagonalmente dominante per colonne.
3. Per induzione, le parti 1 e 2 si applicano a ogni passo.
:::

::: hint exr:dls-band-pivot
Dimostra che all'inizio del passo $k$ le righe nelle posizioni $k, \dots, k + p$ hanno elementi non nulli solo fino alla colonna $k + p + q$ e che le righe sotto la posizione $k + p$ non sono state toccate.
:::

::: solution exr:dls-band-pivot
1. Al passo 1 le righe $1, \dots, p + 1$ di $A$ hanno elementi non nulli solo fino alla colonna $p + 1 + q$ e le righe sottostanti non sono state toccate. Supponi che l'affermazione del suggerimento valga al passo $k$. Solo le righe nelle posizioni $k, \dots, k + p$ possono avere un elemento non nullo nella colonna $k$, perché una riga di $A$ di indice $i > k + p$ ha zeri nelle colonne $j < i - p$. Quindi la riga pivot è una di queste e ha elementi non nulli solo fino alla colonna $k + p + q$; diventa la riga $k$ di $U$, con ampiezza di banda superiore al massimo $p + q$. Le righe $k + 1, \dots, k + p$ ricevono multipli della riga pivot, quindi anch'esse terminano alla colonna $k + p + q$ al più tardi, e la riga $k + p + 1$ di $A$ termina alla colonna $k + 1 + p + q$. Questa è l'affermazione al passo $k + 1$. I moltiplicatori del passo $k$ sono nelle righe $k + 1, \dots, k + p$.
2. Il passo 1 scambia le righe 1 e 2, poiché $2 > 1$: la riga pivot $(2, 1, 1)$ ha un elemento non nullo nella colonna 3. La seconda riga diventa $(0, \frac{1}{2}, -\frac{1}{2})$. Il passo 2 la scambia con $(0, 1, 1)$ e l'ultima riga diventa $(0, 0, -1)$. Quindi $U = \begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & -1 \end{pmatrix}$, con ampiezza di banda superiore $2 = p + q$.
:::

::: hint exr:dls-triangular-2
Usa la seconda forma del modello standard, $\operatorname{fl}(x \mathbin{\mathrm{op}} y) = (x \mathbin{\mathrm{op}} y)/(1 + \delta)$, per la sottrazione e le divisioni.
:::

::: solution exr:dls-triangular-2
$\hat{y}_1 = b_1 / (l_{11}(1 + \delta_1))$. Per la seconda riga, $p = l_{21} \hat{y}_1 (1 + \delta_2)$, $s (1 + \delta_3) = b_2 - p$ e $\hat{y}_2 = s/(l_{22}(1 + \delta_4))$. Quindi $b_1 = l_{11}(1 + \delta_1) \hat{y}_1$ e $b_2 = l_{21}(1 + \delta_2) \hat{y}_1 + l_{22}(1 + \delta_3)(1 + \delta_4) \hat{y}_2$. Allora $\Delta l_{11} = \delta_1 l_{11}$, $\Delta l_{21} = \delta_2 l_{21}$ e $\Delta l_{22} = ((1 + \delta_3)(1 + \delta_4) - 1) l_{22}$. I primi due in valore assoluto sono al massimo $u \lvert l_{ij} \rvert \le \gamma_2 \lvert l_{ij} \rvert$ e l'ultimo al massimo $\gamma_2 \lvert l_{22} \rvert$ per il @lem:nla-gamma.
:::

::: hint exr:dls-inverse-cost
Se l'uno di $Pe_j$ si trova nella posizione $k$, allora $y_1 = \dots = y_{k - 1} = 0$.
:::

::: solution exr:dls-inverse-cost
1. La sostituzione in avanti inizia dalla riga $k$ e le righe $k, \dots, n$ costano circa $(n - k)^{2}$ flop. Ogni $k$ compare una volta, quindi il totale è circa $\sum_{k} (n - k)^{2} \approx \frac{1}{3} n^{3}$.
2. La fattorizzazione costa $\frac{2}{3} n^{3}$, le sostituzioni in avanti $\frac{1}{3} n^{3}$ e le $n$ sostituzioni all'indietro $n \cdot n^{2} = n^{3}$. Il totale è $2n^{3}$, tre volte $\frac{2}{3} n^{3}$.
3. Con i fattori: $\frac{2}{3} n^{3} + 2kn^{2}$. Con l'inversa: $2n^{3} + 2kn^{2}$. L'inversa non conviene mai, ed è meno precisa (@pit:dls-inverse).
:::

::: hint exr:dls-cholesky-solve
Per la parte 1 confronta $(1 + \gamma_a)(1 + \gamma_b) = 1/((1 - au)(1 - bu))$ con $1 + \gamma_{a + b}$.
:::

::: solution exr:dls-cholesky-solve
1. $(1 - au)(1 - bu) = 1 - (a + b)u + abu^{2} \ge 1 - (a + b)u$, quindi $(1 + \gamma_a)(1 + \gamma_b) \le 1 + \gamma_{a + b}$, che è la prima disuguaglianza. La seconda segue, poiché $\gamma_a \gamma_b \ge 0$.
2. Per la dimostrazione del @thm:dls-cholesky-stable, $\hat{L} \hat{L}^{\mathsf T} = A + \Delta A_0$ con $\lvert \Delta A_0 \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$. Per il @thm:dls-triangular-backward, $(\hat{L} + \Delta L_1) \hat{y} = b$ e $(\hat{L}^{\mathsf T} + \Delta L_2) \hat{x} = \hat{y}$ con $\lvert \Delta L_1 \rvert \le \gamma_n \lvert \hat{L} \rvert$ e $\lvert \Delta L_2 \rvert \le \gamma_n \lvert \hat{L} \rvert^{\mathsf T}$. Quindi $(A + \Delta A_0 + \Delta L_1 \hat{L}^{\mathsf T} + \hat{L} \Delta L_2 + \Delta L_1 \Delta L_2) \hat{x} = b$, e l'errore è al massimo $(\gamma_{n + 1} + 2\gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le (\gamma_{n + 1} + \gamma_{2n}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$ per la parte 1.
3. Come nella dimostrazione del @thm:dls-cholesky-stable, $(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2 \le \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$. Quindi $\lvert \Delta a_{ij} \rvert \le \gamma_{3n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$.
:::

::: hint exr:dls-cholesky-positive
Per la parte 1, prendi $x = (t, y)$ con $t = -\sum_{j \ge 2} a_{1j} y_j / a_{11}$ e calcola $x^{\mathsf T} A x$.
:::

::: solution exr:dls-cholesky-positive
1. $a_{11} = e_1^{\mathsf T} A e_1 > 0$. Scrivi $c = (a_{12}, \dots, a_{1n})^{\mathsf T}$ e $B$ per il blocco in basso a destra. Con $x$ come nel suggerimento, $x^{\mathsf T} A x = a_{11} t^{2} + 2t c^{\mathsf T} y + y^{\mathsf T} B y = y^{\mathsf T} B y - (c^{\mathsf T} y)^{2}/a_{11} = y^{\mathsf T} S y$, dove $S$ è il blocco rimanente. Per $y \ne 0$ anche $x \ne 0$, quindi $y^{\mathsf T} S y > 0$. $S$ è simmetrica perché lo è $A$.
2. $a'_{ii} = a_{ii} - a_{i1}^{2}/a_{11} \le a_{ii}$. La sottomatrice principale $2 \times 2$ nelle righe e colonne $i$ e $j$ è definita positiva, quindi il suo determinante $a_{ii} a_{jj} - a_{ij}^{2}$ è positivo.
3. Per induzione ogni blocco rimanente è definito positivo, quindi ogni pivot è positivo. I suoi elementi sono al massimo $\sqrt{a'_{ii} a'_{jj}} \le \max_i a_{ii}$ in valore assoluto, e ogni elemento di $U$ è un elemento di un tale blocco. Quindi nessun elemento supera $\max_i a_{ii} \le \max_{i, j} \lvert a_{ij} \rvert$ e $\rho_n \le 1$.
:::

::: hint exr:dls-arrow-fill
Nel primo ordine, il passo 1 aggiunge un multiplo della prima riga completa a ogni altra riga.
:::

::: solution exr:dls-arrow-fill
1. Il passo 1 pone $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ per $i, j \ge 2$, e $a_{i1} a_{1j} \ne 0$ per tutti essi. Senza cancellazione il blocco rimanente è pieno, quindi $L$ e $U$ sono piene. Il riempimento consiste in tutti gli zeri di $A$: $n^{2} - (3n - 2) = (n - 1)(n - 2)$ elementi.
2. Ora la riga e la colonna dense sono in ultima posizione. Al passo $k < n$ l'unico elemento non nullo sotto il pivot è nella riga $n$, e la riga pivot ha un elemento non nullo solo nella colonna $n$ oltre al pivot. Quindi il passo cambia solo l'elemento $(n, n)$, che è già non nullo.
3. Il primo ordine costa circa $\frac{2}{3} n^{3}$ flop. Il secondo costa una divisione, un prodotto e una sottrazione per ogni $k < n$, quindi $3(n - 1)$ flop.
4. Il grafo è una stella con centro 1. Eliminare il centro connette tutti gli altri $n - 1$ vertici tra loro, il che genera $(n - 1)(n - 2)/2$ nuovi archi, ciascuno dei quali produce un elemento di $L$ e uno di $U$. Eliminare una foglia toglie un solo arco e non crea riempimento.
:::

::: hint exr:dls-lauchli
$A^{\mathsf T} A = \epsilon^{2} I + \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$.
:::

::: solution exr:dls-lauchli
1. La matrice di tutti 1 ha autovalori 2 e 0, quindi $A^{\mathsf T} A$ ha $2 + \epsilon^{2}$ e $\epsilon^{2}$. I valori singolari di $A$ sono le loro radici quadrate e $\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$.
2. $A (1, 1)^{\mathsf T} = (2, \epsilon, \epsilon)^{\mathsf T} = b$.
3. Per $\epsilon \le 2^{-27}$, $\epsilon^{2} \le 2^{-54} = u/2$, e $1 + \epsilon^{2}$ è al massimo a metà strada tra 1 e il successivo numero in virgola mobile, quindi viene arrotondato a 1. La $A^{\mathsf T} A$ calcolata è la matrice di tutti 1, che è singolare. Per $\epsilon = 10^{-6}$, $\kappa_2(A) \approx 1.4 \cdot 10^{6}$ e $\kappa_2(A)^{2} u \approx 2 \cdot 10^{12} \cdot 1.1 \cdot 10^{-16} \approx 2 \cdot 10^{-4}$. In altre parole, il valore $1 + \epsilon^{2}$ memorizzato conserva solo circa 4 cifre di $\epsilon^{2}$, e la soluzione dipende esattamente da queste cifre.
:::

::: hint exr:dls-compute-growth
Riempi le matrici con `rand.NormFloat64` da `math/rand/v2` con un seme fisso e chiama `Growth` su ciascuna.
:::

::: solution exr:dls-compute-growth
1. Un'esecuzione sulla macchina di prova ha dato le medie 1.54, 3.53, 6.01, 8.25 e 12.5 per $n = 10, 50, 100, 200$ e $500$, e il valore massimo 18.3 per $n = 500$. Altri semi cambiano le medie di pochi punti percentuali.
2. La retta dei minimi quadrati per $(\log n, \log \bar{\rho}_n)$ ha pendenza $\alpha \approx 0.55$, vicina alla pendenza 0.54 delle medie nella @fig:dls-growth. Quindi $\rho_n$ cresce approssimativamente come $\sqrt{n}$.
3. $2^{499} \approx 1.6 \cdot 10^{150}$, mentre la crescita osservata è inferiore a 20. Il caso peggiore non dice niente sulle matrici casuali.
:::
