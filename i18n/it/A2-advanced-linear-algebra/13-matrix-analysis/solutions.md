---
title: Soluzioni
source: content/A2-advanced-linear-algebra/13-matrix-analysis/solutions.md
source_hash: "613e2baf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:man-norms
1. $\lVert x \rVert_1 = 7$, $\lVert x \rVert_2 = 5$ e $\lVert x \rVert_\infty = 4$.
2. Le somme delle colonne sono $4$ e $6$, quindi $\lVert A \rVert_1 = 6$. Le somme delle righe sono $3$ e $7$, quindi $\lVert A \rVert_\infty = 7$. Inoltre $\lVert A \rVert_F = \sqrt{1 + 4 + 9 + 16} = \sqrt{30}$.
3. $\lVert A \rVert = \lVert A^2 \rVert \le \lVert A \rVert^2$, e poiché $\lVert A \rVert > 0$ segue $\lVert A \rVert \ge 1$.
:::

::: answer chk:man-spectral-radius
1. La prima è triangolare con l'autovalore $1$ due volte, quindi $\rho = 1$. La seconda ha gli autovalori $\pm 2$, quindi $\rho = 2$.
2. Sì. L'unico autovalore è $0.5$, quindi $\rho(A) = 0.5 < 1$ e $A^k \to 0$ per il @thm:man-gelfand, benché $\lVert A \rVert_\infty = 100.5$.
3. $\rho(A) = 0.5$, quindi la somma è $(I - A)^{-1} = \frac{1}{0.75} \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix} = \begin{bmatrix} 4/3 & 2/3 \\ 2/3 & 4/3 \end{bmatrix}$.
:::

::: answer chk:man-perturbation
1. $\det A = 0.01$ e $A^{-1} = \begin{bmatrix} 101 & -100 \\ -100 & 100 \end{bmatrix}$. Quindi $\lVert A \rVert_\infty = 2.01$, $\lVert A^{-1} \rVert_\infty = 201$ e $\kappa_\infty(A) = 404.01$.
2. Per l'@eq:man-residual-bound l'errore relativo è al massimo $10^8 \cdot 10^{-15} = 10^{-7}$, quindi circa sette cifre sono corrette.
3. $r = b - y = (0, 1)$ e $\lVert y \rVert_2 = 1$, quindi $E = r y^{\mathsf T} = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$, con $\lVert E \rVert_2 = 1$.
:::

::: answer chk:man-gershgorin
1. I dischi hanno centri $4$, $0$ e $-4$ e raggi $1$, $2$ e $1$. Intersecano l'asse reale in $[3, 5]$, $[-2, 2]$ e $[-5, -3]$, e sono disgiunti. Quindi ciascuno contiene un autovalore, ed esso è reale, poiché la matrice è simmetrica.
2. Sì. La matrice è a diagonale strettamente dominante: $3 > 2$, $4 > 3$ e $2 > 1$.
3. Per la @prop:man-bauer-fike con $\kappa_2(V) = 1$, ogni autovalore sta entro $0.1$ da $1$, $2$ o $3$. I tre dischi sono disgiunti, e il ragionamento del @thm:man-gershgorin per $A + tE$ colloca un autovalore in ciascuno.
:::

::: answer chk:man-min-max
1. Per il @cor:man-interlacing, $5 \ge \mu_1 \ge 2 \ge \mu_2 \ge -1$.
2. $E$ è simmetrica, quindi $\lVert E \rVert_2 = \rho(E) \le \lVert E \rVert_\infty \le 10 \cdot 0.01 = 0.1$. Per il @cor:man-weyl ogni autovalore si sposta al massimo di $0.1$.
3. $a_{ii} = R_A(e_i) \le \lambda_1(A)$ per il @thm:man-courant-fischer con $k = 1$.
:::

::: answer chk:man-perron-frobenius
1. La prima è irriducibile ma non primitiva. La seconda non è irriducibile: $a_{21} = 0$, quindi nel grafo non esiste un cammino da 1 a 2. La terza è primitiva, poiché il suo quadrato $\begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ è positivo.
2. Il grafo ha il ciclo $1 \to 3 \to 2 \to 1$, quindi la matrice è irriducibile. Le somme delle righe sono $3$, $4$ e $3$, quindi $3 \le r \le 4$ per il @cor:man-collatz-wielandt.
3. Gli autovalori sono $0$ e $3$, quindi $r = 3$. Da $x_1 + x_2 = 3x_1$ si ottiene $x_2 = 2x_1$, e il vettore di Perron è $(1, 2)/3$.
:::

::: answer chk:man-markov
1. Gli autovalori sono $1$ e $0.7$, e come nell'@exr:man-two-state-rate si ha $P^k x - q = 0.7^k (x - q)$. Serve $0.7^k \le 10^{-6}$, quindi $k \ge 6 / \log_{10}(1/0.7) \approx 38.7$, e $39$ passi bastano.
2. $\gamma = (1 + \cos(\pi/2))/2 = 1/2$. Gli autovalori sono $1$, $1/2$, $0$ e $1/2$.
3. La sua matrice ha l'autovalore $\cos \pi = -1$. Dallo stato 1 il cammino si trova in uno stato dispari dopo un numero pari di passi e in uno stato pari dopo un numero dispari, quindi $P^k e_1$ si alterna tra due vettori.
:::

## Esercizi

::: solution exr:man-norms-compute
1. $\lVert x \rVert_1 = 5$, $\lVert x \rVert_2 = 3$ e $\lVert x \rVert_\infty = 2$, e $2 \le 3 \le 5 \le 3 \cdot 2$.
2. Le somme delle colonne e quelle delle righe sono tutte $3$, quindi $\lVert A \rVert_1 = \lVert A \rVert_\infty = 3$. $A$ è simmetrica con autovalori $3$ e $1$, quindi $\lVert A \rVert_2 = 3$. Inoltre $\lVert A \rVert_F = \sqrt{4 + 1 + 1 + 4} = \sqrt{10} \approx 3.16$.
3. $\rho(A) = 3$. Coincide con le tre norme operatore, come consente la @prop:man-rho-norm, ed è minore di $\lVert A \rVert_F$.
:::

::: solution exr:man-gershgorin-compute
1. I dischi di riga hanno centri $4$, $1$ e $0.5$ e raggi $2$, $0.2$ e $0.2$. Sono disgiunti, quindi ciascuno contiene un autovalore. I dischi di colonna hanno raggi $0.1$, $2.2$ e $0.1$. Il secondo contiene il terzo, quindi i dischi di colonna danno un autovalore nel disco di centro $4$ e raggio $0.1$, e due nell'unione degli altri.
2. La matrice è reale, quindi i suoi autovalori non reali vengono a coppie $\lambda$ e $\overline{\lambda}$. Un disco con centro reale è simmetrico rispetto all'asse reale. Se contenesse un $\lambda$ non reale, conterrebbe anche $\overline{\lambda}$, cioè due autovalori.
3. L'elemento $(i, j)$ di $S^{-1} A S$ è $a_{ij} s_j / s_i$. I raggi diventano $2/10 = 0.2$, $0.1 \cdot 10 + 0.1 = 1.1$ e $0.2$. Il primo disco, di centro $4$ e raggio $0.2$, non incontra nessun altro, poiché il secondo termina in $2.1$. Quindi l'autovalore massimo sta in $[3.8, 4.2]$. Esso vale $4.065$.
:::

::: solution exr:man-cond-compute
1. $\det A = -1$ e $A^{-1} = \begin{bmatrix} -7 & 10 \\ 5 & -7 \end{bmatrix}$. Entrambe hanno somma di riga massima $17$, quindi $\kappa_\infty(A) = 289$.
2. $x = (0, 0.1)$ e $x' = (-0.17, 0.22)$.
3. La variazione di $x$ è $(-0.17, 0.12)$, di norma massima $0.17$, e la variazione relativa è $0.17 / 0.1 = 1.7$. La variazione relativa di $b$ è $0.01$. Il rapporto $170$ è inferiore a $\kappa_\infty(A) = 289$, e la maggiorazione $2.89$ è verificata.
:::

::: solution exr:man-interlacing-check
1. $A$ ha autovalori $2 + \sqrt{2} \approx 3.414$, $2$ e $2 - \sqrt{2} \approx 0.586$. La sottomatrice principale $2 \times 2$ ha $3$ e $1$, e la sottomatrice principale $1 \times 1$ ha $2$.
2. $3.414 \ge 3 \ge 2 \ge 1 \ge 0.586$, e $3 \ge 2 \ge 1$.
3. La sottomatrice è $2I$, con autovalori $2$ e $2$, e $3.414 \ge 2 \ge 2 \ge 2 \ge 0.586$.
:::

::: solution exr:man-irreducible-check
La prima matrice ha gli archi $2 \to 1$, $3 \to 2$ e $1 \to 3$, un ciclo che passa per tutti i vertici, quindi è irriducibile. Le sue potenze sono matrici di permutazione, quindi non è primitiva. La seconda ha in più l'arco $2 \to 3$, quindi ha cicli di lunghezza 3 e 2. È primitiva, e il minimo $m$ è $5$. Le sue somme di riga sono $1$, $1$ e $2$, quindi $1 \le r \le 2$; in effetti $r \approx 1.325$ è la radice reale di $x^3 = x + 1$. La terza è triangolare superiore, quindi nel suo grafo non esiste un arco da un indice minore a uno maggiore, ed è riducibile.
:::

::: solution exr:man-two-state-rate
1. La traccia è $2 - a - b$, quindi gli autovalori sono $1$ e $1 - a - b$. Lo stato stazionario è $q = (b, a)/(a + b)$.
2. Le componenti di $x - q$ hanno somma $0$, quindi $x - q = c(1, -1)$. Inoltre $P(1, -1) = (1 - a - b)(1, -1)$. Quindi $P^k x - q = P^k (x - q) = (1 - a - b)^k (x - q)$.
3. $P$ è primitiva a meno che $a = b = 1$. Se $a, b < 1$ allora $P > 0$; se una di esse vale $1$ allora $P^2 > 0$. Per $a = b = 1$, $P$ è la permutazione ciclica, con autovalore $-1$, e $P^k x$ oscilla a meno che $x = q$.
:::

::: solution exr:man-one-norm
Per ogni $x$, $\lVert Ax \rVert_1 = \sum_i |\sum_j a_{ij} x_j| \le \sum_j |x_j| \sum_i |a_{ij}|$, che è al massimo la somma di colonna massima moltiplicata per $\lVert x \rVert_1$. Se la colonna $j$ ha la somma massima, allora $x = e_j$ raggiunge la maggiorazione. Le somme di colonna dei $|a_{ji}|$, cioè degli elementi di $A^*$, sono le somme di riga degli $|a_{ij}|$, quindi $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$.
:::

::: solution exr:man-frobenius
1. $\lVert A \rVert_F^2 = \operatorname{tr}(A^* A)$ è la somma degli autovalori $\sigma_i^2$ di $A^* A$, di cui $r$ sono non nulli. Quindi $\sigma_1^2 \le \lVert A \rVert_F^2 \le r \sigma_1^2$, e $\lVert A \rVert_2 = \sigma_1$.
2. Siano $b_j$ le colonne di $B$. Allora $\lVert AB \rVert_F^2 = \sum_j \lVert A b_j \rVert_2^2 \le \lVert A \rVert_2^2 \sum_j \lVert b_j \rVert_2^2 = \lVert A \rVert_2^2 \lVert B \rVert_F^2$.
3. Ogni norma operatore ha $\lVert I \rVert = 1$, mentre $\lVert I \rVert_F = \sqrt{n}$.
:::

::: solution exr:man-normal-powers
1. Per il @thm:spec-complex, $A = U \Lambda U^*$ con $U$ unitaria. Allora $\lVert A \rVert_2 = \lVert \Lambda \rVert_2 = \max |\lambda_i| = \rho(A)$. La potenza $A^k = U \Lambda^k U^*$ è anch'essa normale, quindi $\lVert A^k \rVert_2 = \rho(A^k) = \rho(A)^k$.
2. $\lVert A \rVert_2 \approx 2.31$ e $A^2 = \begin{bmatrix} 0.81 & 3.4 \\ 0 & 0.64 \end{bmatrix}$ ha $\lVert A^2 \rVert_2 \approx 3.55$, mentre $\rho(A) = 0.9$. La matrice non è normale: l'elemento $(1, 1)$ di $A A^*$ è $4.81$, mentre quello di $A^* A$ è $0.81$.
:::

::: solution exr:man-iteration
1. $D x_{k+1} = b - R x_k$ dà $x_{k+1} = -D^{-1} R x_k + D^{-1} b$, quindi $B = -D^{-1} R$ e $c = D^{-1} b$. Un punto fisso soddisfa $Dx + Rx = b$, cioè $Ax = b$.
2. La riga $i$ di $B$ ha elementi $-a_{ij}/a_{ii}$ per $j \ne i$ e $0$ sulla diagonale, quindi la somma dei valori assoluti dei suoi elementi è $R_i / |a_{ii}| < 1$. Quindi $\rho(B) \le \lVert B \rVert_\infty < 1$ per la @prop:man-rho-norm.
3. La soluzione è $(1, 1)$, e $\lVert B \rVert_\infty = 1/3$. I passi danno $x_1 = (1.25, 1.333)$, $x_2 = (0.917, 0.917)$ e $x_3 = (1.021, 1.028)$.
:::

::: solution exr:man-diag-dominant
Gli autovalori sono reali per il @thm:cip-self-adjoint-real. Per il @thm:man-gershgorin ciascuno sta in un disco $|z - a_{ii}| \le R_i$ con $R_i < a_{ii}$, quindi ciascuno è positivo, e $A$ è definita positiva. Il viceversa è falso: $\begin{bmatrix} 2 & 2 \\ 2 & 3 \end{bmatrix}$ ha autovalori $(5 \pm \sqrt{17})/2 > 0$, ma la sua prima riga non è dominante.
:::

::: solution exr:man-row-sums
1. $A \mathbf{1} = c \mathbf{1}$ con $\mathbf{1} > 0$, quindi per il punto 3 del @thm:man-perron-frobenius $\mathbf{1}$ è un multiplo del vettore di Perron e $c = r$. Il vettore di Perron è $\mathbf{1}/n$.
2. Le somme di riga di $P^{\mathsf T}$ sono le somme di colonna di $P$, tutte $1$, e $P^{\mathsf T}$ è irriducibile. Quindi $\rho(P) = \rho(P^{\mathsf T}) = 1$.
3. Il grafo ha gli archi $2 \to 1$, $1 \to 2$, $3 \to 2$ e $2 \to 3$, quindi la matrice è irriducibile. Tutte le somme di riga valgono $4$, quindi $r = 4$.
:::

::: solution exr:man-steady-exists
1. Per l'@exr:man-row-sums, $\rho(P) = 1$, e il @thm:man-perron-frobenius fornisce un autovettore $x > 0$ relativo a $1$. Lo normalizziamo in modo che le componenti sommino a $1$ per ottenere uno stato stazionario $q > 0$. Ogni stato stazionario è un autovettore $y \ge 0$ relativo a $1$, quindi è un multiplo di $x$ per il punto 3, e la condizione di somma $1$ fissa il multiplo.
2. $q = (1, 1, 1, 1)/4$. Allora $P e_1 = (e_2 + e_4)/2$ e $P^2 e_1 = (e_1 + e_3)/2$, e da lì in poi i due vettori si alternano.
:::

::: solution exr:man-hilbert-digits
Su una macchina di prova le stime sono state $2.84 \times 10^4$, $3.39 \times 10^{10}$ e $3.9 \times 10^{16}$. Gli errori massimi sono stati $5 \times 10^{-13}$, $7 \times 10^{-7}$ e $2.5 \times 10^{-2}$, contro $\kappa_1 u \approx 3 \times 10^{-12}$, $4 \times 10^{-6}$ e $4$. Quindi $y$ ha circa 12, 6 e 1 cifre corrette. Per $n = 12$ la maggiorazione non promette nulla, e il risultato è comunque un po' migliore della maggiorazione, come nella @fig:man-error-bound. Le ultime cifre possono differire su un'altra macchina.
:::

::: hint exr:man-weyl-general
Prendi il sottospazio generato dagli autovettori di $A$ relativi a $\lambda_i, \dots, \lambda_n$, il sottospazio generato da quelli di $B$ relativi a $\lambda_j, \dots, \lambda_n$ e il sottospazio generato da quelli di $A + B$ relativi a $\lambda_1, \dots, \lambda_{i+j-1}$. Confronta le dimensioni per trovare un vettore $x \ne 0$ in tutti e tre, e confronta i quozienti di Rayleigh in $x$.
:::

::: hint exr:man-jordan-split
Il vettore $(1, \lambda, \dots, \lambda^{n-1})$ è un autovettore per ogni radice $n$-esima $\lambda$ di $\varepsilon$. Quindi $V = DF$ con $D = \operatorname{diag}(1, \delta, \dots, \delta^{n-1})$, $\delta = |\varepsilon|^{1/n}$, e $F$ con colonne ortogonali di uguale lunghezza. Nella parte 2 la maggiorazione è $\kappa_2(V) |\varepsilon|$.
:::

::: hint exr:man-periodic
Sia $Aw = \lambda w$. Il passo 5 della dimostrazione del @thm:man-perron-frobenius dà $|w| = x > 0$ dopo una normalizzazione, quindi $w = Dx$ con $D$ diagonale e $|d_{ii}| = 1$. Sia $C = e^{-i\theta} D^{-1} A D$. Allora $Cx = rx$ e $|c_{ij}| = a_{ij}$; dimostra che $C = A$. I numeri $e^{i\theta}$ formano allora un gruppo moltiplicativo finito.
:::
