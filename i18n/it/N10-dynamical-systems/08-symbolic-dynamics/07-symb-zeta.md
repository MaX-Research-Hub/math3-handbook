---
title: La funzione zeta
source: content/N10-dynamical-systems/08-symbolic-dynamics/07-symb-zeta.md
source_hash: "1f77bac2"
translator: agent
reviewed_by: ""
---

I numeri $N_n$ di punti con $f^n(x) = x$ formano una successione, un numero per ogni $n$. Artin e Mazur racchiusero la successione in un'unica serie di potenze, come la funzione zeta di Riemann racchiude i numeri primi. Per un sottoshift di tipo finito la serie è l'inverso di un polinomio, quindi un numero finito di valori determina tutti i conti.

## La funzione zeta di un'applicazione

::: definition def:symb-zeta (Funzione zeta)
Sia $f$ un'applicazione con un numero finito di punti $x$ tali che $f^n(x) = x$ per ogni $n \ge 1$, e sia $N_n$ il loro numero. La **funzione zeta di Artin-Mazur** di $f$ è la serie di potenze
$$ \zeta_f(t) = \exp \Big( \sum_{n = 1}^{\infty} \frac{N_n}{n}\, t^n \Big) . $$ {#eq:symb-zeta}
:::

La serie è una serie formale di potenze in $t$ e converge in un intorno di $0$ quando $N_n$ cresce al più in modo esponenziale. Per lo shift completo su $N$ simboli, $N_n = N^n$ per il @thm:symb-shift, e
$$ \zeta(t) = \exp \Big( \sum_{n \ge 1} \frac{(Nt)^n}{n} \Big) = \exp\big( -\log(1 - Nt) \big) = \frac{1}{1 - Nt} \qquad \Big( |t| < \frac1N \Big) . $$
Lo stesso calcolo con le orbite periodiche al posto dei punti dà un prodotto. Sia $O_d$ il numero di orbite periodiche di periodo minimo $d$. Un punto con $f^n(x) = x$ ha periodo minimo $d$ che divide $n$, per il @lem:orb-prime-period, quindi $N_n = \sum_{d \mid n} d\, O_d$, che è l'@eq:orb-divisor-sum contata per orbite. Allora
$$ \sum_{n \ge 1} \frac{N_n}{n} t^n = \sum_{d \ge 1} O_d \sum_{k \ge 1} \frac{d\, t^{dk}}{dk} = - \sum_{d \ge 1} O_d \log(1 - t^d) , $$
e quindi
$$ \zeta_f(t) = \prod_{\gamma} \frac{1}{1 - t^{|\gamma|}} , $$ {#eq:symb-euler}
un prodotto sulle orbite periodiche $\gamma$ di $f$, dove $|\gamma|$ è il numero di punti di $\gamma$. Questo è l'analogo del prodotto di Eulero della funzione zeta di Riemann sui numeri primi, con le orbite periodiche al posto dei primi.

## Sottoshift di tipo finito

::: theorem thm:symb-zeta (Bowen e Lanford)
Sia $A$ una matrice di $0$ e $1$, e sia $\lambda$ l'autovalore di modulo massimo. La funzione zeta dello shift su $\Sigma_A$ è
$$ \zeta(t) = \frac{1}{\det(I - tA)} $$ {#eq:symb-zeta-det}
per $|t| < 1/\lambda$, e come serie formale di potenze. In particolare è l'inverso di un polinomio di grado al più $N$.
:::

::: proof
Siano $\lambda_1, \ldots, \lambda_N$ gli autovalori complessi di $A$, contati con le loro molteplicità. Allora $\operatorname{tr} A^n = \sum_k \lambda_k^n$, poiché gli autovalori di $A^n$ sono i numeri $\lambda_k^n$, e $\det(I - tA) = \prod_k (1 - \lambda_k t)$. Per il @thm:symb-trace, per $|t| < 1/\lambda$,
$$ \sum_{n \ge 1} \frac{\operatorname{tr} A^n}{n} t^n = \sum_{k = 1}^{N} \sum_{n \ge 1} \frac{(\lambda_k t)^n}{n} = - \sum_{k = 1}^{N} \log(1 - \lambda_k t) , $$
con il ramo principale del logaritmo, poiché $|\lambda_k t| < 1$. L'esponenziale è $\prod_k (1 - \lambda_k t)^{-1} = 1/\det(I - tA)$. Due serie di potenze che coincidono su un disco intorno a $0$ hanno gli stessi coefficienti, quindi l'identità vale anche come identità di serie formali.
:::

Per lo shift della sezione aurea, $\det(I - tA) = 1 - t - t^2$, e
$$ \zeta(t) = \frac{1}{1 - t - t^2} = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + \cdots , $$
con i numeri di Fibonacci come coefficienti. Per l'@eq:symb-euler i coefficienti contano anche i modi di scrivere $n$ come somma di lunghezze di orbite periodiche, con ripetizioni. Lo shift della sezione aurea ha un'orbita di lunghezza $1$, una di lunghezza $2$ e una di lunghezza $3$, e $3 = 1 + 1 + 1 = 1 + 2 = 3$ in tre modi. Per la matrice $B$ dell'@eq:symb-matrix-b, $\det(I - tB) = 1 - t - t^3$, e i coefficienti di $1/(1 - t - t^3)$ sono $1, 1, 1, 2, 3, 4, 6, 9, \ldots$. La @fig:symb-zeta confronta i conti con le tracce.

::: figure fig:symb-zeta {fig=n10-symb-zeta panels=1 width=0.8}
I numeri $N_n$ di punti con $\sigma^n(s) = s$ nello shift della matrice $B$ dell'@eq:symb-matrix-b, per $n = 1, \ldots, 12$. Le barre sono $\operatorname{tr} B^n = 1, 1, 4, 5, 6, 10, 15, 21, 31, 46, 67, 98$, e i punti vuoti sono i conti di una ricerca esaustiva di tutte le $3^n$ parole. Soddisfano $N_n = N_{n-1} + N_{n-3}$, e $\exp(\sum N_n t^n/n) = 1/(1 - t - t^3)$ fino a $t^{12}$, in aritmetica esatta. La curva tratteggiata è $\lambda^n$ con $\lambda = 1.4656$.
:::

Il teorema dà i numeri $N_n$ a partire dagli $N$ coefficienti di $\det(I - tA)$, con la derivata logaritmica: $\sum_{n \ge 1} N_n t^{n-1} = -\frac{d}{dt} \log \det(I - tA)$. La funzione `Zeta` del pacchetto `shift` procede nel verso opposto. Trova i coefficienti di $\det(I - tA)$ dalle prime $N$ tracce con le identità di Newton, e inverte il polinomio come serie di potenze.

Per una partizione di Markov la funzione zeta del sottoshift e la funzione zeta dell'applicazione differiscono sull'insieme piccolo dove la codifica non è biunivoca. Per l'applicazione a tenda con la partizione dell'@eq:symb-tent-matrix, $\det(I - tM) = (1 - 2t)(1 + t)$, mentre l'applicazione a tenda stessa ha $N_n = 2^n$ e $\zeta_T(t) = 1/(1 - 2t)$. Il fattore $1/(1 + t)$ è il contributo del punto fisso $\frac23$, codificato dall'orbita $\{ \overline{23}, \overline{32} \}$ di lunghezza $2$ al posto di un'orbita di lunghezza $1$. Per l'@eq:symb-euler sostituisce $1/(1 - t)$ con $1/(1 - t^2)$, e $(1 - t)/(1 - t^2) = 1/(1 + t)$.

::: check chk:symb-zeta
1. Trova la funzione zeta dello shift su $\Sigma_A$ con $A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, dalla definizione e dall'@eq:symb-zeta-det.
2. Un'applicazione ha $\zeta_f(t) = 1/(1 - 3t)$. Quanti punti di periodo minimo $2$ ha?
3. Trova i primi tre coefficienti di $1/(1 - t - t^3)$ e le orbite dello shift di $B$ che l'@eq:symb-euler usa per trovarli.
:::
