---
title: Il metodo di Newton in spazi di Banach
source: content/N3-real-analysis/11-banach-derivatives/08-bder-newton.md
source_hash: "51623bc0"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema della funzione inversa risolve $f(x) = y$ con la derivata fissa $A = Df(a)$. Il metodo di Newton usa invece la derivata nel punto corrente. N1 ha dimostrato che converge quadraticamente per funzioni reali (@thm:newton-quadratic). La stessa dimostrazione vale negli spazi di Banach, con la disuguaglianza del valor medio al posto della formula di Taylor.

## Convergenza quadratica

Sia $f \colon U \to Y$ di classe $C^1$. Il passo di Newton da $x \in U$ con $Df(x)$ invertibile è
$$ N(x) = x - Df(x)^{-1} f(x) . $$ {#eq:bder-newton-step}
In pratica non si calcola l'inversa. Si risolve l'equazione lineare $Df(x) s = -f(x)$ per il passo $s$, e si pone $N(x) = x + s$.

::: theorem thm:bder-newton (Il metodo di Newton converge quadraticamente)
Siano $X$ e $Y$ spazi di Banach, sia $U \subseteq X$ aperto, sia $f \colon U \to Y$ di classe $C^1$, e sia $p \in U$ con $f(p) = 0$ e $Df(p)$ invertibile. Sia $\beta = \lVert Df(p)^{-1} \rVert$, sia $B(p, \rho) \subseteq U$, e sia $Df$ lipschitziana su $B(p, \rho)$ con costante $L > 0$. Sia $r = \min(\rho, 1/(4\beta L))$. Allora per ogni $x_0 \in B(p, r)$ le iterate di Newton $x_{k+1} = N(x_k)$ sono definite, appartengono a $B(p, r)$ e soddisfano
$$ \lVert x_{k+1} - p \rVert \le 2 \beta L \, \lVert x_k - p \rVert^2 \le \tfrac12 \lVert x_k - p \rVert . $$ {#eq:bder-newton-quadratic}
Quindi $x_k \to p$.
:::

::: proof
Sia $x \in B(p, r)$. Allora $\lVert Df(x) - Df(p) \rVert \le L \lVert x - p \rVert < 1/(4\beta)$. Per la @prop:bder-inverse-operators, $Df(x)$ è invertibile con
$$ \lVert Df(x)^{-1} \rVert \le \frac{\beta}{1 - \frac14} = \frac{4\beta}{3} . $$
Poiché $f(p) = 0$,
$$ N(x) - p = Df(x)^{-1} \big( Df(x)(x - p) - f(x) + f(p) \big) = Df(x)^{-1} \big( f(p) - f(x) - Df(x)(p - x) \big) . $$
La palla $B(p, r)$ è convessa. Sul segmento da $x$ a $p$ si ha $\lVert Df(z) - Df(x) \rVert \le L \lVert x - p \rVert$, quindi l'@eq:bder-mean-value con $T = Df(x)$ dà
$$ \lVert f(p) - f(x) - Df(x)(p - x) \rVert \le L \lVert x - p \rVert^2 . $$
Dunque $\lVert N(x) - p \rVert \le \frac{4\beta}{3} L \lVert x - p \rVert^2 \le 2\beta L \lVert x - p \rVert^2$. Poiché $\lVert x - p \rVert < 1/(4\beta L)$, il secondo membro è al più $\frac12 \lVert x - p \rVert$, quindi $N(x) \in B(p, r)$. Un'induzione su $k$ dà l'@eq:bder-newton-quadratic.
:::

La stima dell'@eq:bder-newton-quadratic significa che il numero di cifre esatte raddoppia a ogni passo, quando l'errore è piccolo. Sia $e_k = 2\beta L \lVert x_k - p \rVert$. Allora $e_{k+1} \le e_k^2$, quindi $e_k \le e_0^{2^k}$.

Il teorema suppone l'esistenza di una soluzione $p$. Un teorema di Kantorovich dimostra che la soluzione esiste, con ipotesi da controllare quasi solo nel punto iniziale $x_0$. Dà anche il raggio di una palla che contiene la soluzione.

::: theorem thm:bder-kantorovich (Kantorovich)
Siano $X$ e $Y$ spazi di Banach, sia $U \subseteq X$ aperto, e sia $f \colon U \to Y$ di classe $C^1$ con $Df$ lipschitziana su $U$ con costante $L$. Sia $x_0 \in U$ con $Df(x_0)$ invertibile, e siano $\beta = \lVert Df(x_0)^{-1} \rVert$ ed $\eta = \lVert Df(x_0)^{-1} f(x_0) \rVert$. Sia
$$ h = \beta L \eta \le \tfrac12 , \qquad t^* = \frac{1 - \sqrt{1 - 2h}}{\beta L} , $$
e sia la palla chiusa $\bar B(x_0, t^*)$ contenuta in $U$. Allora le iterate di Newton da $x_0$ sono definite, appartengono a $\bar B(x_0, t^*)$ e convergono a una soluzione $p$ di $f(p) = 0$ in questa palla.
:::

Non dimostriamo qui il teorema. La dimostrazione confronta le iterate con il metodo di Newton per il polinomio reale di secondo grado $q(t) = \frac12 \beta L t^2 - t + \eta$, la cui radice minore è $t^*$ (@exr:bder-kantorovich). Il numero $\eta$ è la lunghezza del primo passo di Newton. Quindi un primo passo breve, un $\beta$ piccolo e un $L$ piccolo insieme garantiscono una soluzione vicina a $x_0$.

## Un problema al contorno su una griglia

Torniamo a $-u'' = \lambda e^u$ con $u(0) = u(1) = 0$, dall'@ex:bder-integral-equation. Scegliamo $n$ punti interni $x_i = i h$ con $h = 1/(n + 1)$, e sostituiamo $u''(x_i)$ con la seconda differenza. Ponendo $u_0 = u_{n+1} = 0$ il problema diventa il sistema $F(u) = 0$ in $\mathbb{R}^n$, dove
$$ F_i(u) = \frac{-u_{i-1} + 2 u_i - u_{i+1}}{h^2} - \lambda e^{u_i} \qquad (i = 1, \dots, n) . $$
La derivata $DF(u)$ è la matrice tridiagonale con $2/h^2 - \lambda e^{u_i}$ sulla diagonale e $-1/h^2$ ai lati. Un sistema tridiagonale si può risolvere per eliminazione in circa $8n$ operazioni, senza riempimento.

::: algorithm alg:bder-newton (Il metodo di Newton per il problema discreto)
1. dati $\lambda$, $n$, un punto iniziale $u \in \mathbb{R}^n$ e una tolleranza $\tau$
2. poni $h = 1/(n + 1)$
3. ripeti
4. | poni $f_i = -F_i(u)$ per $i = 1, \dots, n$
5. | poni $b_i = 2/h^2 - \lambda e^{u_i}$ e $a_i = c_i = -1/h^2$ per $i = 1, \dots, n$
6. | risolvi il sistema tridiagonale con le diagonali $a$, $b$, $c$ e il termine noto $f$ per ottenere $s$
7. | poni $u = u + s$
8. finché $\lVert s \rVert_\infty \le \tau$
9. restituisci $u$
:::

Il programma Go `newtonbvp` segue l'algoritmo. I passi da 4 a 7 corrispondono a queste righe, dove `SolveTridiag` è l'eliminazione del passo 6.

```go file=examples/N3/newtonbvp/newtonbvp.go region=step
f := Residual(lambda, u)
for i := 0; i < n; i++ {
    a[i] = -1 / (h * h)
    b[i] = 2/(h*h) - lambda*math.Exp(u[i])
    c[i] = -1 / (h * h)
    f[i] = -f[i]
}
s, err := SolveTridiag(a, b, c, f)
if err != nil {
    return res, err
}
for i := range u {
    u[i] += s[i]
}
```

Per $\lambda = 1$ e $n = 99$ il programma trova due soluzioni, mostrate nella @fig:bder-newton-bvp. Partendo da $u = 0$ le norme dei passi sono $0.1395$, $1.045 \cdot 10^{-3}$, $6.02 \cdot 10^{-8}$ e poi circa $10^{-16}$, e le norme del massimo di $F$ sono $1$, $1.02 \cdot 10^{-2}$, $6.28 \cdot 10^{-7}$ e $4.39 \cdot 10^{-13}$. I rapporti $1.045 \cdot 10^{-3} / 0.1395^2 = 0.054$ e $6.02 \cdot 10^{-8} / (1.045 \cdot 10^{-3})^2 = 0.055$ sono quasi uguali, come prevede l'@eq:bder-newton-quadratic. La soluzione ha $u(\tfrac12) = 0.140541$. Differisce dalla soluzione esatta dell'equazione differenziale di $1.42 \cdot 10^{-6}$ nei punti della griglia, un errore dell'ordine di $h^2$ dovuto alla seconda differenza.

::: figure fig:bder-newton-bvp {fig=n3-bder-newton-bvp width=0.95}
Il problema $-u'' = e^u$, $u(0) = u(1) = 0$ su $99$ punti interni. (a) Le due soluzioni, con massimi $0.1405$ e $4.0915$. (b) Il metodo di Newton da $u_0 = 12 x(1 - x)$. Le iterate $u_1$ e $u_2$ hanno massimi $5.80$ e $4.94$, e le iterate proseguono verso la soluzione superiore, disegnata in nero.
:::

La soluzione superiore ha $u(\tfrac12) = 4.0915$. Il metodo di Newton la trova partendo da un punto iniziale vicino: da $12 x(1 - x)$ i massimi delle iterate sono $3$, $5.80$, $4.94$, $4.46$, $4.15$, $4.094$ e $4.091$, e in nove passi si raggiunge la tolleranza $10^{-12}$. Da $10 x(1 - x)$ le iterate convergono alla soluzione inferiore. La stima del @thm:bder-newton vale in un intorno di una soluzione, ma non dice nulla sul punto iniziale che porta a ciascuna soluzione.

Un metodo più semplice tiene la stessa matrice per tutti i passi, come fa la dimostrazione del teorema della funzione inversa. L'iterazione del punto fisso $T u_{k+1} = \lambda e^{u_k}$, dove $T$ è la matrice della seconda differenza, è una contrazione vicino alla soluzione inferiore. La @fig:bder-quadratic la confronta con il metodo di Newton. Il suo errore si moltiplica per $0.1145$ a ogni passo, quindi richiede circa quindici passi per raggiungere il livello di arrotondamento, che il metodo di Newton raggiunge in tre passi. Inoltre trova solo la soluzione inferiore, poiché non è una contrazione vicino a quella superiore.

::: figure fig:bder-quadratic {fig=n3-bder-quadratic width=0.62}
Gli errori $\max_i |u_k(x_i) - u(x_i)|$ per la soluzione inferiore, da $u_0 = 0$, su scala logaritmica. Il metodo di Newton (punti) ha errori $0.1405$, $1.0 \cdot 10^{-3}$ e $6.0 \cdot 10^{-8}$, poi raggiunge il livello di arrotondamento. L'iterazione del punto fisso (quadrati) guadagna circa una cifra per passo, con rapporto $0.1145$.
:::

::: check chk:bder-newton
1. Scrivi un passo di Newton per $f(A) = A^2 - C$ su $L(X)$, dove il passo $S$ risolve un'equazione lineare in $S$. Qual è l'equazione?
2. Nel @thm:bder-newton siano $\beta = 1$, $L = 2$ e $\lVert x_0 - p \rVert = 0.1$. Stima $\lVert x_3 - p \rVert$.
3. Per il problema discreto con $\lambda = 0$, dimostra che un passo di Newton da qualsiasi punto iniziale dà la soluzione $u = 0$.
:::
