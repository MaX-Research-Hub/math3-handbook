---
title: Sottoshift di tipo finito
source: content/N10-dynamical-systems/08-symbolic-dynamics/03-symb-sft.md
source_hash: "7bf2a8b2"
translator: agent
reviewed_by: ""
---

L'applicazione logistica dell'introduzione usa ogni successione di $0$ e $1$. Altre applicazioni usano solo alcune successioni: nell'applicazione a tenda con la partizione della @sec:symb-markov, il simbolo $2$ è sempre seguito da $3$. Questa sezione studia gli insiemi di successioni definiti da un elenco di parole vietate e conta i loro punti periodici.

## Sottoshift

::: definition def:symb-sft (Sottoshift di tipo finito)
Un **sottoshift** è un insieme chiuso $X \subseteq \Sigma_N$ con $\sigma(X) \subseteq X$; lo shift di $X$ è la restrizione di $\sigma$ a $X$. Per un insieme $F$ di parole, sia $X_F$ l'insieme delle successioni in cui nessuna parola di $F$ compare. Se $F$ è finito, $X_F$ è un **sottoshift di tipo finito**.

Per una matrice $A$ di tipo $N \times N$ con elementi $0$ e $1$, sia
$$ \Sigma_A = \{ s \in \Sigma_N : A_{s_i s_{i+1}} = 1 \text{ per ogni } i \ge 0 \} . $$ {#eq:symb-sigma-a}
Questo è $X_F$ per l'insieme $F$ delle parole $ij$ di lunghezza $2$ con $A_{ij} = 0$.
:::

L'insieme $X_F$ è un sottoshift per ogni $F$. Se nessuna parola di $F$ compare in $s$, nessuna compare in $\sigma(s)$, e il complementare di $X_F$ è l'unione degli aperti $\sigma^{-k}([w])$ con $w \in F$ e $k \ge 0$. Prendi un sottoshift di tipo finito con parole vietate di lunghezza al più $m + 1$. Diventa un $\Sigma_A$ se prendi come simboli le sue parole ammesse di lunghezza $m$, così le matrici $A$ descrivono tutti i sottoshift di tipo finito. Lavoriamo con $\Sigma_A$, e assumiamo sempre che ogni riga e ogni colonna di $A$ contenga un $1$, così ogni simbolo ha un successivo e un precedente possibile.

Una matrice si disegna come un grafo. I suoi vertici sono i simboli, con un arco da $i$ a $j$ quando $A_{ij} = 1$, cioè quando $j$ può seguire $i$. I punti di $\Sigma_A$ sono i cammini infiniti nel grafo, letti come le successioni dei loro vertici. Il grafo del volume A2 ha un arco da $j$ a $i$ quando $A_{ij} > 0$; è il grafo della trasposta $A^{\mathsf T}$, con gli archi invertiti, e ha gli stessi cammini letti all'indietro. In particolare $A$ è irriducibile nel senso della @def:man-irreducible se e solo se c'è un cammino da ogni vertice a ogni vertice nel nostro grafo, ed è primitiva quando $A^m > 0$ per qualche $m$.

L'esempio più semplice vieta una parola.

::: example ex:symb-golden-mean (Il sottoshift della sezione aurea)
Il **sottoshift della sezione aurea** è il sottoshift $\Sigma_A$ di $\Sigma_2$ con
$$ A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} , $$
l'insieme delle successioni in cui la parola $11$ non compare. Il suo grafo ha un cappio in $0$, un arco da $0$ a $1$ e un arco di ritorno (@fig:symb-graphs). Il polinomio caratteristico di $A$ è $t^2 - t - 1$, con radici $\varphi = (1 + \sqrt5)/2$, la sezione aurea, e $-1/\varphi$. Questa è l'origine del nome.
:::

Il secondo esempio della @fig:symb-graphs è la matrice
$$ B = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix} , $$ {#eq:symb-matrix-b}
il cui grafo ha un cappio in $0$ e il ciclo $0 \to 1 \to 2 \to 0$. In $\Sigma_B$ un $1$ è sempre seguito da un $2$ e un $2$ da un $0$. Il polinomio caratteristico di $B$ è $t^3 - t^2 - 1$.

::: figure fig:symb-graphs {fig=n10-symb-graphs panels=2 width=1.0}
I grafi di due sottoshift di tipo finito. (a) Il sottoshift della sezione aurea con la matrice $A$ dell'@ex:symb-golden-mean: la parola $11$ è vietata. (b) Lo shift della matrice $B$ dell'@eq:symb-matrix-b. Ogni vertice è un simbolo, e un arco da $i$ a $j$ significa che $j$ può seguire $i$. Le due matrici sono primitive: $A^2 > 0$ e $B^4 > 0$.
:::

## Conteggio con le matrici

Una parola $w_0 \ldots w_{n-1}$ è ammessa in $\Sigma_A$ quando $A_{w_i w_{i+1}} = 1$ per $0 \le i < n - 1$, cioè quando è un cammino di $n - 1$ archi nel grafo. Poiché ogni vertice ha un arco uscente, ogni parola ammessa è l'inizio di un punto di $\Sigma_A$. L'elemento $(A^k)_{ij}$ è la somma dei prodotti $A_{i v_1} A_{v_1 v_2} \cdots A_{v_{k-1} j}$ su tutti i vertici $v_1, \ldots, v_{k-1}$, quindi conta i cammini di $k$ archi da $i$ a $j$. Quindi il numero $W_n$ di parole ammesse di lunghezza $n$ è la somma degli elementi di $A^{n-1}$.

::: theorem thm:symb-trace (Punti periodici e tracce)
Sia $A$ una matrice di $0$ e $1$. Per ogni $n \ge 1$ il numero di punti $s \in \Sigma_A$ con $\sigma^n(s) = s$ è
$$ N_n = \operatorname{tr} A^n . $$ {#eq:symb-trace}
:::

::: proof
Un punto con $\sigma^n(s) = s$ è $s = \overline{s_0 \ldots s_{n-1}}$, per la dimostrazione del @thm:symb-shift. Appartiene a $\Sigma_A$ se e solo se tutte le sue coppie consecutive sono ammesse: $A_{s_0 s_1} = \cdots = A_{s_{n-2} s_{n-1}} = 1$ e $A_{s_{n-1} s_0} = 1$. Questi sono i cammini chiusi $s_0 \to s_1 \to \cdots \to s_{n-1} \to s_0$ di $n$ archi. Il numero di cammini chiusi da $i$ a $i$ è $(A^n)_{ii}$, e la somma su $i$ è $\operatorname{tr} A^n$.
:::

Per il sottoshift della sezione aurea, le tracce di $A^n$ sono $1, 3, 4, 7, 11, 18, 29$ per $n = 1, \ldots, 7$, i numeri di Lucas, e i numeri di parole sono i numeri di Fibonacci $W_n = F_{n+2}$: $2, 3, 5, 8, 13, \ldots$. Il punto fisso è $\overline{0}$, e i tre punti di periodo $2$ sono $\overline{0}$, $\overline{01}$ e $\overline{10}$. Per l'@eq:orb-divisor-sum ci sono $P_n = \sum_{d \mid n} \mu_M(n/d) \operatorname{tr} A^d$ punti di periodo minimo $n$.

I conti si possono verificare con una ricerca diretta, che elenca tutte le $N^n$ parole e controlla ogni coppia. La ricerca richiede circa $n N^n$ passi. Le potenze di $A$ richiedono $O(N^3 \log n)$ passi con l'elevamento a potenza rapido, quello che usa il programma.

::: algorithm alg:symb-count (Parole e punti periodici di un sottoshift di tipo finito)
1. In ingresso: una matrice $A$ di tipo $N \times N$ di $0$ e $1$ e una lunghezza $n \ge 1$.
2. Calcola $A^{n-1}$ e $A^n$ con l'elevamento a potenza rapido.
3. Poni $W_n$ uguale alla somma degli elementi di $A^{n-1}$: è il numero di parole ammesse di lunghezza $n$.
4. Poni $N_n \leftarrow \operatorname{tr} A^n$: è il numero di punti con $\sigma^n(s) = s$.
5. Per $n$ piccolo, verifica: elenca tutte le parole $w$ di lunghezza $n$, conta quelle con $A_{w_i w_{i+1}} = 1$ per $i < n - 1$, e tra queste quelle con $A_{w_{n-1} w_0} = 1$.
6. In uscita: $W_n$ e $N_n$.
:::

La funzione `Periodic` del pacchetto Go `shift` calcola $N_n$ con il passo 4, `Words` calcola $W_n$, e `Search` esegue il passo 5. La funzione `Prime` usa l'inversione di Möbius dell'@eq:orb-divisor-sum.

```go file=examples/N10/shift/shift.go region=count
var t int64
p := Pow(a, n)
for i := range p {
    t += p[i][i]
}
return t
```

Per la matrice $B$ dell'@eq:symb-matrix-b, i due metodi danno $N_n = 1, 1, 4, 5, 6, 10, 15, 21, \ldots$ per $n = 1, 2, \ldots$. Il teorema di Cayley-Hamilton dà $B^3 = B^2 + I$, quindi $N_n = N_{n-1} + N_{n-3}$ per $n \ge 4$.

::: check chk:symb-sft
1. Scrivi la matrice del sottoshift di $\Sigma_3$ in cui un simbolo non è mai seguito da se stesso, e trova il numero dei suoi punti fissi.
2. Elenca i punti di $\Sigma_B$ con $\sigma^3(s) = s$, per la matrice $B$ dell'@eq:symb-matrix-b.
3. Perché l'insieme delle successioni di $\Sigma_2$ che contengono la parola $11$ non è un sottoshift?
:::
