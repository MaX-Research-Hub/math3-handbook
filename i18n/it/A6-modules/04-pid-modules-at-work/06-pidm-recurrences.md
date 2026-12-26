---
title: Ricorrenze ed equazioni differenziali
source: content/A6-modules/04-pid-modules-at-work/06-pidm-recurrences.md
source_hash: "b3dd8fd9"
translator: agent
reviewed_by: ""
---

## Successioni come modulo

Sia $k$ un campo e sia $S = k^{\mathbb{N}}$ lo spazio delle successioni $a = (a_0, a_1, a_2, \dots)$. L'operatore di traslazione $\sigma(a) = (a_1, a_2, \dots)$ è lineare, quindi $S$ è un $k[x]$-modulo con $x \cdot a = \sigma(a)$, come nella @def:canf-module-of-operator. Per un polinomio monico $f = x^d + c_{d-1}x^{d-1} + \dots + c_0$,
$$ (f \cdot a)_n = a_{n+d} + c_{d-1}a_{n+d-1} + \dots + c_0 a_n . $$
Quindi le successioni che soddisfano la ricorrenza lineare $a_{n+d} = -c_{d-1}a_{n+d-1} - \dots - c_0a_n$ sono gli elementi del sottomodulo
$$ S_f = \{ a \in S : f \cdot a = 0 \} . $$
Una successione in $S_f$ è determinata dai primi $d$ termini, e ogni scelta dei primi $d$ termini si realizza, quindi $S_f$ è uno spazio vettoriale di dimensione $d$ su $k$. A1 ha risolto queste ricorrenze con gli autovettori (@prop:eig-recurrence), e l'@ex:eig-repeated-root ha mostrato che una radice multipla richiede di più.

::: lemma lem:pidm-primary (Scomposizione di un modulo annullato da un prodotto)
Sia $F$ un campo, $M$ un $F[x]$-modulo e $f = f_1 f_2 \cdots f_s$ con $f_1, \dots, f_s \in F[x]$ a due a due coprimi. Se $fM = 0$, allora
$$ M = M_1 \oplus \dots \oplus M_s, \qquad M_i = \{ m \in M : f_i m = 0 \} . $$
:::

::: proof
Questa è la dimostrazione del @thm:minp-primary-decomposition, punto 1, che usa solo il fatto che $f$ annulla il modulo. Sia $q_i = f / f_i$. Nessun polinomio irriducibile divide tutti i $q_i$, quindi esistono $s_i$ tali che $s_1q_1 + \dots + s_sq_s = 1$. Sia $e_i = s_iq_i$. Ogni $m \in M$ si scrive come $m = \sum e_i m$, e $f_i e_i m = s_i f m = 0$, quindi $e_i m \in M_i$. Se $m_1 + \dots + m_s = 0$ con $m_i \in M_i$, moltiplichiamo per $e_j$: per $i \neq j$, $f_i$ divide $q_j$, quindi $e_j m_i = 0$, e $e_j m_j = m_j - \sum_{i \neq j} e_i m_j = m_j$. Dunque $m_j = 0$, e la somma è diretta.
:::

::: lean lem:pidm-primary
:::

## Le soluzioni di una ricorrenza lineare

::: theorem thm:pidm-recurrence (Ricorrenze lineari) {lean="none: this library has not stated the form of the solutions and their basis yet"}
Sia $k$ un campo di caratteristica $0$ e sia $f = (x - \lambda_1)^{m_1} \cdots (x - \lambda_s)^{m_s}$ con $\lambda_i \in k$ distinti e non nulli.

1. $S_f = S_{(x - \lambda_1)^{m_1}} \oplus \dots \oplus S_{(x - \lambda_s)^{m_s}}$.
2. Per $\lambda \neq 0$ e $m \geq 1$, $S_{(x - \lambda)^m} = \{ (p(n)\lambda^n)_{n \geq 0} : p \in k[t], \ \deg p < m \}$, dove $\deg 0 = -\infty$.
3. Le successioni $(n^j \lambda_i^n)_n$ con $1 \leq i \leq s$ e $0 \leq j < m_i$ formano una base di $S_f$.
:::

::: proof
1. I fattori $(x - \lambda_i)^{m_i}$ sono a due a due coprimi, poiché i $\lambda_i$ sono distinti. Applichiamo il @lem:pidm-primary a $M = S_f$.

2. Poiché $\lambda \neq 0$, ogni successione è della forma $a_n = \lambda^n b_n$ per una successione $b$. Sia $\Delta b = (b_{n+1} - b_n)_n$ la differenza. Allora
$$ ((x - \lambda) \cdot a)_n = \lambda^{n+1}b_{n+1} - \lambda^{n+1}b_n = \lambda^{n+1}(\Delta b)_n , $$
e per induzione $((x - \lambda)^m \cdot a)_n = \lambda^{n+m}(\Delta^m b)_n$. Quindi $a \in S_{(x - \lambda)^m}$ esattamente quando $\Delta^m b = 0$. Sia $\binom{t}{j} = t(t - 1) \cdots (t - j + 1)/j!$, un polinomio di grado $j$ in $k[t]$, che richiede $j! \neq 0$ in $k$. La regola di Pascal dà $\Delta \binom{n}{j} = \binom{n}{j - 1}$ per $j \geq 1$, e $\Delta \binom{n}{0} = 0$. I $\binom{t}{j}$ con $j < m$ formano una base dei polinomi di grado minore di $m$, quindi $\Delta^m$ annulla $(p(n))_n$ quando $\deg p < m$. Viceversa, sia $\Delta^m b = 0$. Per $m = 1$, $b$ è costante. Per $m > 1$, per induzione $\Delta b = \sum_{j < m - 1} c_j \binom{n}{j}$, e
$$ b_n = b_0 + \sum_{l < n} (\Delta b)_l = b_0 + \sum_{j < m - 1} c_j \binom{n}{j + 1} , $$
per la formula $\sum_{l < n} \binom{l}{j} = \binom{n}{j + 1}$. Quindi $b_n = p(n)$ con $\deg p < m$.

3. I polinomi $t^j$, $j < m$, formano una base dei polinomi di grado inferiore a $m$. L'applicazione $p \mapsto (p(n)\lambda^n)_n$ è iniettiva: se $p(n) = 0$ per ogni $n \in \mathbb{N}$, allora $p$ ha infinite radici, poiché $0, 1, 2, \dots$ sono distinti in un campo di caratteristica $0$, e quindi $p = 0$. Dunque le $(n^j\lambda^n)_n$ con $j < m$ formano una base di $S_{(x - \lambda)^m}$, e il punto 1 unisce queste basi.
:::

Il teorema vale con $\lambda_i$ in un'estensione del campo quando $f$ non si spezza su $k$; su $\mathbb{Q}$ possiamo prendere $\lambda_i \in \mathbb{C}$.

::: example ex:pidm-recurrence (Una radice doppia)
La ricorrenza $a_{n+2} = 4a_{n+1} - 4a_n$ dell'@ex:eig-repeated-root ha $f = x^2 - 4x + 4 = (x - 2)^2$. Per il teorema le sue soluzioni sono $a_n = (c_0 + c_1n)2^n$. Con condizioni iniziali $a_0 = 1$, $a_1 = 4$ si ha $c_0 = 1$ e $2(1 + c_1) = 4$, quindi $a_n = (1 + n)2^n$: $1, 4, 12, 32, 80, \dots$ Con condizioni iniziali $a_0 = 0$, $a_1 = 2$ si ha $a_n = n2^n$, il doppio della soluzione $n2^{n-1}$ trovata in A1.
:::

La @fig:pidm-recurrence mostra entrambe le soluzioni dopo la divisione per $2^n$.

::: figure fig:pidm-recurrence {fig=a6-pidm-recurrence width=0.9}
I termini di $a_{n+2} = 4a_{n+1} - 4a_n$ per $n = 0, \dots, 8$, divisi per $2^n$, per le condizioni iniziali $(1, 4)$ e $(0, 2)$. I quozienti $1 + n$ e $n$ stanno su rette: in $a_n = p(n)2^n$ il polinomio $p$ ha grado inferiore a $2$, la molteplicità della radice $2$.
:::

## Equazioni differenziali lineari

Lo stesso ragionamento funziona per le funzioni. Sia $C^\infty$ lo spazio delle funzioni lisce $\mathbb{R} \to \mathbb{C}$, un $\mathbb{C}[x]$-modulo con $x \cdot g = g'$, la derivata, che scriviamo $D$.

::: proposition prop:pidm-exp-jordan (Le soluzioni di $(D - \lambda)^m g = 0$) {lean="none: the proof needs the Jordan normal form, which Mathlib does not have"}
Per $\lambda \in \mathbb{C}$ e $m \geq 1$,
$$ \{ g \in C^\infty : (D - \lambda)^m g = 0 \} = \{ p(t)e^{\lambda t} : p \in \mathbb{C}[t], \ \deg p < m \} . $$
Quindi per un polinomio monico $f = \prod (x - \lambda_i)^{m_i}$ con i $\lambda_i$ distinti, le soluzioni di $f(D)g = 0$ hanno come base $t^je^{\lambda_it}$, $0 \leq j < m_i$, e formano uno spazio di dimensione $\deg f$.
:::

::: proof
Scriviamo $g = e^{\lambda t}h$. Allora $(D - \lambda)g = \lambda e^{\lambda t}h + e^{\lambda t}h' - \lambda e^{\lambda t}h = e^{\lambda t}h'$, e per induzione $(D - \lambda)^m g = e^{\lambda t}h^{(m)}$. Quindi $(D - \lambda)^m g = 0$ esattamente quando $h^{(m)} = 0$, cioè quando $h$ è un polinomio di grado inferiore a $m$. Per l'ultimo passaggio, una funzione su $\mathbb{R}$ con derivata $0$ è costante. Applichiamo questo alla parte reale e alla parte immaginaria, e integriamo $m$ volte. Per la seconda affermazione, il @lem:pidm-primary applicato al modulo $\{g : f(D)g = 0\}$ mostra che è la somma diretta dei nuclei degli operatori $(D - \lambda_i)^{m_i}$. Per la prima affermazione, il nucleo relativo a $\lambda_i$ è l'insieme dei $p(t)e^{\lambda_it}$ con $\deg p < m_i$. In questo nucleo i $t^je^{\lambda_it}$ con $j < m_i$ sono linearmente indipendenti: se $p(t)e^{\lambda_it} = 0$ per ogni $t$, allora $p(t) = 0$ per ogni $t$ reale, poiché $e^{\lambda_it} \neq 0$, quindi $p = 0$. Le basi delle componenti danno insieme una base della somma.
:::

Per un sistema $u' = Au$ con $A$ una matrice complessa $n \times n$, il punto di vista dei moduli determina la forma delle soluzioni prima di qualsiasi calcolo. Sia $u$ una soluzione. Allora $D^ju = A^ju$ per ogni $j$, quindi $p(D)u = p(A)u$ per ogni polinomio $p$. Con $p = m_A$, il polinomio minimo, $m_A(D)u = 0$, quindi ogni coordinata di $u$ è annullata da $m_A(D)$. Se $m_A = \prod (x - \lambda_i)^{e_i}$, ogni coordinata di ogni soluzione è una combinazione dei $t^je^{\lambda_it}$ con $j < e_i$, per la @prop:pidm-exp-jordan. L'esponente $e_i$ è la dimensione del blocco di Jordan più grande per $\lambda_i$, in accordo con il @thm:jor-exp-block. La dimostrazione del @thm:linear-ode di A1 funziona allo stesso modo su $\mathbb{C}$, e il teorema dà la soluzione con dato iniziale assegnato come $e^{tA}u(0)$.

::: check chk:pidm-recurrences
1. Risolvi $a_{n+2} = 6a_{n+1} - 9a_n$ con $a_0 = 1$ e $a_1 = 6$.
2. Dai una base delle soluzioni di $g''' - 3g'' + 3g' - g = 0$.
3. Una matrice $A$ di tipo $3 \times 3$ ha $m_A = (x - 1)^2$. Quali funzioni possono comparire come coordinate delle soluzioni di $x' = Ax$?
:::
