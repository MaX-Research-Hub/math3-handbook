---
title: Esercizi
source: content/C1-numerical-analysis/08-iterative-methods/exercises.md
source_hash: "472b405e"
translator: agent
reviewed_by: ""
---

::: exercise exr:itm-jacobi-gs-steps {level=1}
Sia $A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix}$ e $b = (2, 4, 10)^{\mathsf T}$.

1. Verifica che $x^{*} = (1, 2, 3)^{\mathsf T}$.
2. Esegui due passi di Jacobi e due di Gauss-Seidel partendo da $x_0 = 0$, e calcola l'errore $\lVert x^{*} - x_2 \rVert_\infty$ di ciascuno.
3. Determina $\rho(G_J)$ e $\rho(G_{GS})$.
:::

::: exercise exr:itm-laplacian-n3 {level=1}
Sia $m = 3$, quindi $h = \frac{1}{4}$.

1. Scrivi $A_1$ e calcola i suoi autovalori mediante la @prop:itm-laplacian-eigen, con tre cifre.
2. Verifica direttamente che $(\sin\frac{\pi}{4}, \sin\frac{\pi}{2}, \sin\frac{3\pi}{4})^{\mathsf T}$ è un autovettore.
3. Calcola $\kappa_2(A_1)$ e confrontalo con $\cot^{2}(\pi/8)$ e con la stima $4/(\pi^{2} h^{2})$.
:::

::: exercise exr:itm-cg-step {level=1}
Sia $A = \begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$ e $b = (1, 1)^{\mathsf T}$.

1. Esegui a mano due passi del metodo del gradiente coniugato partendo da $x_0 = 0$, usando frazioni. Scrivi $\alpha_0$, $x_1$, $r_1$, $\beta_0$, $p_1$, $\alpha_1$ e $x_2$.
2. Verifica che $x_2$ risolve il sistema, come promette il @cor:itm-cg-distinct.
3. Verifica che $r_1^{\mathsf T} r_0 = 0$ e $p_1^{\mathsf T} A p_0 = 0$.
:::

::: exercise exr:itm-jacobi-spd-diverges {level=2}
Sia $A$ la matrice $3 \times 3$ con 1 sulla diagonale e il numero $a$ in tutti gli altri posti.

1. Determina gli autovalori di $A$ e dimostra che $A$ è definita positiva esattamente quando $-\frac{1}{2} < a < 1$.
2. Determina gli autovalori di $G_J$. Dimostra che il metodo di Jacobi diverge per qualche punto di partenza quando $\frac{1}{2} \le a < 1$, benché $A$ sia definita positiva.
3. Che cosa afferma la @prop:itm-gauss-seidel-spd per queste matrici?
:::

::: exercise exr:itm-gs-1d {level=2}
Sia $A = \operatorname{tridiag}(-1, 2, -1)$ di ordine 3.

1. Calcola esplicitamente $G_{GS} = (D - L)^{-1} U$.
2. Determina i suoi autovalori e confrontali con i quadrati degli autovalori $\cos(k\pi/4)$ di $G_J$.
3. Perché l'autovalore nullo di $G_J$ non produce un autovalore di $G_{GS}$ nella relazione della @prop:itm-model-rates, e da dove provengono i due autovalori nulli di $G_{GS}$?
:::

::: exercise exr:itm-sor-two {level=2}
Sia $A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ e $\omega = 2$.

1. Dimostra che $G_2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$.
2. Determina i suoi autovalori e dimostra che $G_2^{3} = I$.
3. Descrivi cosa fa il metodo SOR con $\omega = 2$ su questo sistema partendo da $x_0 \ne x^{*}$, e mettilo in relazione con la @prop:itm-kahan-bound.
:::

::: exercise exr:itm-descent-identity {level=2}
Sia $A$ simmetrica definita positiva.

1. Dimostra che il metodo della discesa più ripida raggiunge $x^{*}$ in un passo se e solo se l'errore iniziale $e_0$ è un autovettore di $A$.
2. Dimostra che per $A = cI$ con $c > 0$ ogni punto di partenza porta a $x^{*}$ in un passo, e che per ogni altra $A$ esiste un punto di partenza per cui questo non succede.
3. Trova un punto di partenza per $A = \operatorname{diag}(1, 4)$ e $b = 0$ per cui il metodo della discesa più ripida non termina mai.
:::

::: exercise exr:itm-jacobi-digits {level=2}
Considera il problema modello con $h = \frac{1}{100}$, quindi $n = 99^{2} = 9{,}801$.

1. Usa l'@eq:itm-steps e la @prop:itm-model-rates per stimare il numero di passi di Jacobi, Gauss-Seidel e SOR ottimale per sei cifre.
2. Stima il numero di passi del gradiente coniugato dall'@eq:itm-cg-steps con $\varepsilon = 10^{-6}$.
3. Con i costi $6n$, $6n$, $8n$ e $16n$ flop per passo, confronta il lavoro totale dei quattro metodi.
:::

::: exercise exr:itm-cg-monotone {level=2}
1. Usa il @thm:nla-cg-optimal per dimostrare che il gradiente coniugato non aumenta mai la norma $A$ dell'errore.
2. Sia $A = \operatorname{diag}(1, 100)$ e $b = (1, 0.1)^{\mathsf T}$. Esegui un passo del gradiente coniugato partendo da $x_0 = 0$. Calcola $\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2$ e $\lVert e_1 \rVert_A / \lVert e_0 \rVert_A$.
3. Che cosa significa la parte 2 per un criterio di arresto sul residuo?
:::

::: exercise exr:itm-gs-dominant {level=3}
Sia $A$ strettamente diagonalmente dominante per righe, e $\gamma = \lVert G_J \rVert_\infty < 1$.

1. Sia $y = G_{GS} x$ con $\lVert x \rVert_\infty = 1$. Scrivi l'equazione per $y_i$ nella forma dell'@eq:itm-gauss-seidel con $b = 0$.
2. Dimostra per induzione su $i$ che $\lvert y_i \rvert \le \gamma$.
3. Concludi che $\lVert G_{GS} \rVert_\infty \le \lVert G_J \rVert_\infty$ e che Gauss-Seidel converge.
:::

::: exercise exr:itm-sor-2x2 {level=3}
Sia $A = \begin{pmatrix} 1 & -a \\ -a & 1 \end{pmatrix}$ con $0 < a < 1$.

1. Dimostra direttamente che gli autovalori $\lambda$ di $G_\omega$ soddisfano $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} a^{2}$.
2. Determina $\omega_{\mathrm{opt}}$ e $\rho(G_{\omega_{\mathrm{opt}}})$ come funzioni di $a$.
3. Per $a = 0.99$, confronta $\rho$ per Jacobi, Gauss-Seidel e SOR ottimale, e il numero di passi necessari per otto cifre di ciascuno.
:::

::: exercise exr:itm-cg-cluster {level=3}
Sia $A$ simmetrica definita positiva con tutti gli autovalori in $[a, b]$, tranne $r$ autovalori $\mu_1, \dots, \mu_r > b$.

1. Dimostra che per $k \ge r$ l'errore del gradiente coniugato soddisfa
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{b/a} - 1}{\sqrt{b/a} + 1} \right)^{k - r} \lVert e_0 \rVert_A . $$
2. Applica questo risultato alla matrice con autovalori raggruppati della @fig:itm-clusters. Quante passi promette la stima per otto cifre?
3. Perché il ragionamento fornisce una stima molto peggiore quando un valore anomalo $\mu$ si trova sotto $a$, vicino a 0?
:::

::: exercise exr:itm-laplacian-kronecker {level=3}
Il prodotto di Kronecker di $B$ ($p \times p$) e $C$ ($q \times q$) è la matrice $pq \times pq$ $B \otimes C$ con i blocchi $b_{ij} C$.

1. Dimostra che nell'ordine riga per riga $A_2 = I \otimes A_1 + A_1 \otimes I$, dove $I$ è l'identità di ordine $m$.
2. Dimostra che $(B \otimes C)(v \otimes w) = (Bv) \otimes (Cw)$ e usalo per dedurre la parte 2 della @prop:itm-laplacian-eigen.
3. Scrivi il laplaciano discreto tridimensionale nello stesso modo e determinane gli autovalori e il numero di condizionamento.
:::

::: exercise exr:itm-young {level=4 source=young1954}
Leggi l'articolo di Young sulle matrici ordinate in modo coerente. Riporta la sua definizione di proprietà A e di ordine consistente, e dimostra la relazione $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$ in questa generalità. Poi completa la dimostrazione della @prop:itm-optimal-omega: dimostra che la radice reale maggiore decresce in $\omega$ al di sotto di $\omega_{\mathrm{opt}}$. Verifica il risultato con la curva della @fig:itm-sor-omega.
:::

::: exercise exr:itm-hestenes {level=4 source=hestenes1952}
Leggi l'articolo di Hestenes e Stiefel. Individua dove trattano il metodo come metodo iterativo e cosa dicono sugli errori di arrotondamento e sul comportamento della norma del residuo. Confronta le loro raccomandazioni con il @pit:itm-cg-rounding e il @pit:itm-cg-stopping.
:::

::: exercise exr:itm-counts {level=2 compute=true}
Usa il pacchetto Go di questo capitolo per risolvere il problema modello con $b$ uguale a 1 in ogni componente, fino al residuo relativo $10^{-8}$.

1. Per $m = 16, 32$ e $64$, registra il numero di passi di Jacobi, Gauss-Seidel, SOR con $\omega_{\mathrm{opt}}$ e gradiente coniugato, e confrontalo con le previsioni dell'@eq:itm-steps e dell'@eq:itm-cg-steps.
2. Per $m = 32$ e $64$, esegui SOR con $\omega_{\mathrm{opt}} - 0.05$ e $\omega_{\mathrm{opt}} + 0.05$. Quale errore costa di più e perché?
3. Approssima il numero di passi di ciascun metodo con $c\,h^{-\alpha}$ e determina $\alpha$.
:::

## Approfondimenti

- Un collega dice: «I metodi iterativi sono per chi non può permettersi abbastanza memoria. Con un terabyte di memoria uso sempre la fattorizzazione di Cholesky.» Per quali problemi è giusto e per quali no?
- Jacobi è più lento di Gauss-Seidel su un processore, ma ogni suo passo può essere eseguito in parallelo su tutti i processori. Come confronteresti i due metodi su una macchina con $10^{4}$ processori?
- Il gradiente coniugato fu pubblicato come metodo diretto nel 1952 e fu ignorato per vent'anni. Che cosa cambiò per renderlo un metodo standard? C'è una lezione per il giudizio su nuovi algoritmi?
- Progetto breve: scrivi un programma Go che risolve il problema modello con $f = 1$ mediante gradiente coniugato con tre precondizionatori: nessuno, IC(0) e Gauss-Seidel simmetrico (una passata in avanti e una all'indietro). Confronta il numero di passi e il tempo per $m = 32, 64, 128, 256$.
