---
title: L'esponenziale di una matrice
source: content/A1-linear-algebra/09-markov-graphs-odes/05-matrix-exponential.md
source_hash: "c0f5f08c"
translator: agent
reviewed_by: ""
---

L'equazione $x' = ax$ ha soluzione $e^{at}x_0$. Possiamo scrivere la soluzione di $\mathbf{x}' = A\mathbf{x}$ come $e^{tA}\mathbf{x}_0$, con una matrice nell'esponente? La formula @eq:dyn-solution richiede una base di autovettori, e alcune matrici non ce l'hanno, come lo scorrimento della @sec:multiplicities. Questa sezione definisce l'esponenziale di ogni matrice quadrata mediante la serie di potenze di $e^x$, e mostra che $e^{tA}\mathbf{x}_0$ è l'unica soluzione, per ogni $A$.

Oltre ai fatti elencati nella @sec:linear-odes, questa sezione usa tre fatti dell'analisi sulle serie:

- $e^x = \sum_{k=0}^{\infty} x^k/k!$, $\cos x = \sum_{k=0}^{\infty} (-1)^kx^{2k}/(2k)!$ e $\sin x = \sum_{k=0}^{\infty} (-1)^kx^{2k+1}/(2k+1)!$ per ogni $x$ reale;
- se $|u_k| \le v_k$ per ogni $k$ e $\sum v_k$ converge, allora $\sum u_k$ converge;
- una serie di potenze $\sum c_kt^k$ che converge per ogni $t$ ha derivata $\sum kc_kt^{k-1}$, termine per termine.

## La definizione

::: definition def:matrix-exponential (Esponenziale di una matrice)
L'**esponenziale di una matrice** di una matrice $A$ di dimensioni $n \times n$ è
$$ e^{A} = \sum_{k=0}^{\infty} \frac{A^k}{k!} = I + A + \frac{A^2}{2!} + \frac{A^3}{3!} + \cdots , $$ {#eq:dyn-exp}
dove la serie converge elemento per elemento. Per un numero reale $t$ scriviamo $e^{tA}$ per l'esponenziale di $tA$.
:::

La serie converge per ogni $A$. Sia $m$ il valore massimo in modulo di un elemento di $A$. Per induzione su $k$, ogni elemento di $A^k$ ha modulo al massimo $n^{k-1}m^k \le (nm)^k$: un elemento di $A^{k+1} = A^kA$ è una somma di $n$ prodotti, ciascuno di modulo al massimo $(nm)^k \cdot m$. Quindi l'elemento $(i, j)$ del termine $t^kA^k/k!$ ha modulo al massimo $(|t|nm)^k/k!$, e questi numeri hanno somma $e^{|t|nm}$. Per il secondo fatto, ogni elemento dell'@eq:dyn-exp converge.

::: example ex:dyn-exp-examples (Quattro esponenziali)
1. Per una matrice diagonale $D = \operatorname{diag}(d_1, \dots, d_n)$, le potenze sono $D^k = \operatorname{diag}(d_1^k, \dots, d_n^k)$, e la serie dà $e^{tD} = \operatorname{diag}(e^{td_1}, \dots, e^{td_n})$.
2. Per $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, $N^2 = 0$, quindi la serie si interrompe: $e^{tN} = I + tN = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$.
3. Per $A = \lambda I + N$, le matrici $\lambda I$ e $N$ commutano, e la formula binomiale dà $A^k = \lambda^kI + k\lambda^{k-1}N$. Allora $e^{tA} = \sum_k \frac{t^k\lambda^k}{k!}I + \sum_{k \ge 1} \frac{t^k\lambda^{k-1}}{(k-1)!}N = e^{\lambda t}(I + tN)$. La matrice $A$ non è diagonalizzabile, e le soluzioni di $\mathbf{x}' = A\mathbf{x}$ contengono $te^{\lambda t}$.
4. Per $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, le potenze si ripetono con periodo 4: $J^2 = -I$, $J^3 = -J$, $J^4 = I$. I termini pari della serie danno $(1 - t^2/2! + t^4/4! - \cdots)I = (\cos t)I$, e i termini dispari danno $(\sin t)J$. Quindi $e^{tJ} = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$, la rotazione di angolo $t$.
:::

Il quarto esponenziale spiega @prop:dyn-rotation: la matrice rotazione-dilatazione $C = aI + bJ$ soddisfa $e^{tC} = e^{at}e^{btJ}$, perché $aI$ commuta con $J$. La @fig:exp-series mostra come le somme parziali della serie si avvicinano alla rotazione.

::: figure fig:exp-series {fig=a1-exp-series width=0.65}
Le somme parziali $S_N(t) = \sum_{k=0}^{N} t^kJ^k/k!$ di $e^{tJ}$, applicate a $\mathbf{x}_0 = (1, 0)$, per $0 \le t \le 2\pi$ e $N = 2, 4, 8$ e 16. La soluzione esatta $e^{tJ}\mathbf{x}_0$ è la circonferenza goniometrica (in colore). Ogni somma parziale segue la circonferenza per $t$ piccolo e poi se ne allontana, tanto più tardi quanto più grande è $N$; $S_{16}$ se ne allontana solo vicino a $t = 2\pi$.
:::

## Matrici diagonalizzabili

Per una matrice diagonalizzabile la serie non è necessaria. L'esponenziale si ricava dagli autovalori, come le potenze.

::: theorem thm:exp-diagonal (L'esponenziale di una matrice diagonalizzabile)
Se $A = PDP^{-1}$ con $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, allora
$$ e^{tA} = Pe^{tD}P^{-1}, \qquad e^{tD} = \operatorname{diag}(e^{\lambda_1 t}, \dots, e^{\lambda_n t}) . $$
:::

::: proof
Per ogni $k$, $A^k = PD^kP^{-1}$ (@sec:diagonalization). Quindi le somme parziali soddisfano
$$ \sum_{k=0}^{N} \frac{t^kA^k}{k!} = P\Bigl(\sum_{k=0}^{N} \frac{t^kD^k}{k!}\Bigr)P^{-1} . $$
Ogni elemento del membro di destra è una combinazione fissa degli elementi della somma centrale, con coefficienti provenienti da $P$ e $P^{-1}$, quindi converge alla stessa combinazione degli elementi di $e^{tD}$. Per $N \to \infty$, entrambi i membri convergono, e $e^{tA} = Pe^{tD}P^{-1}$. Il valore di $e^{tD}$ è il primo caso dell'@ex:dyn-exp-examples.
:::

::: lean thm:exp-diagonal
:::

::: example ex:dyn-exp-saddle (L'esponenziale della sella)
Per $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ dell'@ex:dyn-saddle, $P = \begin{bmatrix} 1 & 1 \\ 2 & -2 \end{bmatrix}$ e $P^{-1} = \frac14\begin{bmatrix} 2 & 1 \\ 2 & -1 \end{bmatrix}$. Allora
$$ e^{tA} = P\begin{bmatrix} e^{3t} & 0 \\ 0 & e^{-t} \end{bmatrix}P^{-1} = \begin{bmatrix} (e^{3t} + e^{-t})/2 & (e^{3t} - e^{-t})/4 \\ e^{3t} - e^{-t} & (e^{3t} + e^{-t})/2 \end{bmatrix} . $$
La sua prima colonna è la soluzione da $(1, 0)$ che l'@ex:dyn-saddle ha trovato. Il suo determinante è $e^{2t}$, e $2 = \operatorname{tr} A$.
:::

## La soluzione di $\mathbf{x}' = A\mathbf{x}$

::: theorem thm:linear-ode (La soluzione di un sistema lineare)
Per ogni matrice reale $n \times n$ $A$ e ogni $\mathbf{x}_0 \in \mathbb{R}^n$, l'unica soluzione di $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x}(0) = \mathbf{x}_0$ è $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$.
:::

::: proof
Ogni elemento di $e^{tA}$ è una serie di potenze in $t$ che converge per ogni $t$. Per il terzo fatto, la sua derivata è la serie delle derivate:
$$ \frac{d}{dt}e^{tA} = \sum_{k \ge 1} \frac{kt^{k-1}A^k}{k!} = A\sum_{k \ge 1} \frac{t^{k-1}A^{k-1}}{(k-1)!} = Ae^{tA} . $$
Lo stesso calcolo con $A$ a destra dà $e^{tA}A$, quindi $A$ ed $e^{tA}$ commutano. Allora $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$ ha $\mathbf{x}' = Ae^{tA}\mathbf{x}_0 = A\mathbf{x}$, e $\mathbf{x}(0) = I\mathbf{x}_0 = \mathbf{x}_0$.

La regola del prodotto vale per prodotti di funzioni a valori matrici, elemento per elemento, purché si mantenga l'ordine dei fattori. Per prima cosa, $W(t) = e^{tA}e^{-tA}$ ha $W' = Ae^{tA}e^{-tA} - e^{tA}Ae^{-tA} = 0$, perché $A$ commuta con $e^{tA}$. Quindi $W$ è costante e $W(t) = W(0) = I$. Ora sia $\mathbf{x}$ una soluzione qualsiasi, e poniamo $\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$. Allora $\mathbf{z}' = -Ae^{-tA}\mathbf{x} + e^{-tA}A\mathbf{x} = \mathbf{0}$, quindi $\mathbf{z}(t) = \mathbf{z}(0) = \mathbf{x}_0$. Moltiplichiamo per $e^{tA}$: $\mathbf{x}(t) = e^{tA}e^{-tA}\mathbf{x}(t) = e^{tA}\mathbf{x}_0$.
:::

La dimostrazione mostra che $e^{-tA}$ è l'inversa di $e^{tA}$, quindi $e^{tA}$ è invertibile per ogni $A$ e $t$. La stessa idea dà $e^{(s+t)A} = e^{sA}e^{tA}$: per un $s$ fissato, entrambi i membri sono funzioni matriciali di $t$ le cui colonne soddisfano $\mathbf{x}' = A\mathbf{x}$, con le stesse colonne per $t = 0$. Quindi la soluzione al tempo $s + t$ è la soluzione al tempo $t$ che parte dalla soluzione al tempo $s$. La matrice $e^{hA}$ porta ogni stato avanti di un tempo $h$, e i campioni $\mathbf{x}(0), \mathbf{x}(h), \mathbf{x}(2h), \dots$ sono l'iterazione $\mathbf{u}_{k+1} = e^{hA}\mathbf{u}_k$. Per il @thm:exp-diagonal gli autovalori di $e^{hA}$ sono i numeri $e^{h\lambda_i}$.

::: pitfall pit:dyn-exp-sum ($e^{A+B}$ non è sempre $e^Ae^B$)
Per i numeri, $e^{a+b} = e^ae^b$. Per le matrici questo vale quando $AB = BA$, ma non in generale: l'@exr:dyn-exp-sum fornisce due matrici $2 \times 2$ con $e^{A+B} \ne e^Ae^B$. Inoltre, $e^{tA}$ non è la matrice dei numeri $e^{ta_{ij}}$. Per esempio, la matrice nulla ha esponenziale $I$, non la matrice di tutti 1.
:::

## Calcolo dell'esponenziale

Per un $tA$ piccolo, pochi termini della serie danno $e^{tA}$ con precisione piena. Per un $tA$ grande i termini prima crescono e poi si compensano tra loro. Per il numero $-20$, il termine più grande di $\sum (-20)^k/k!$ è circa $4 \cdot 10^7$, mentre $e^{-20} \approx 2 \cdot 10^{-9}$. Un errore di arrotondamento di $10^{-16}$ relativo al termine più grande è già maggiore del risultato. Il metodo di [riduzione ed elevamento al quadrato]{.idx} evita i termini grandi con la regola $e^{tA} = (e^{tA/2^s})^{2^s}$ [@molervanloan2003].

::: algorithm alg:expm (Riduzione ed elevamento al quadrato)
1. scegli il più piccolo $s \ge 0$ per cui $B = tA/2^s$ ha norma $\max_i \sum_j |b_{ij}| \le \tfrac12$
2. $E \gets I + B + B^2/2! + \dots + B^{12}/12!$
3. ripeti $s$ volte: $E \gets E^2$
4. restituisci $E$
:::

```go file=examples/A1/ode/expm.go region=expm
s := 0
for x := math.Abs(t) * norm(a); x > 0.5; x /= 2 {
    s++ // halve until the norm of tA / 2^s is at most 1/2
}
b := scaled(a, t/math.Ldexp(1, s))
e, term := identity(n), identity(n)
for k := 1; k <= Terms; k++ {
    term = scaled(mul(term, b), 1/float64(k)) // B^k / k!
    addTo(e, term)
}
for range s {
    e = mul(e, e) // e^{2B} = e^B e^B
}
return e
```

Con la norma di $B$ al massimo $\tfrac12$, la norma di $B^k$ è al massimo $2^{-k}$, e i termini dopo $B^{12}/12!$ cambiano ogni elemento di meno di $2^{-12}/13! \approx 4 \cdot 10^{-14}$. Ogni elevamento al quadrato raddoppia il passo di tempo e richiede un prodotto tra matrici, quindi il costo è di circa $12 + s$ prodotti. I test del programma lo confrontano con il @thm:exp-diagonal, con le rotazioni $e^{tJ}$ e con $e^{tN} = I + tN$. I programmi usati in pratica sostituiscono il polinomio di Taylor con una funzione razionale migliore, e scelgono il suo grado e $s$ in base alla norma [@molervanloan2003].

::: check chk:dyn-exp
1. Calcola $e^{tA}$ per $A = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$ e per $A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$.
2. Quanto vale $e^{0}$ per la matrice nulla, e quanto vale $e^{tI}$?
3. Dimostra che $\det e^{tA} = e^{t\operatorname{tr} A}$ per una $A$ diagonalizzabile.
:::
