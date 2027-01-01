---
title: Iterazione inversa e iterazione del quoziente di Rayleigh
source: content/C1-numerical-analysis/09-eigenvalue-computation/03-evc-inverse.md
source_hash: "de825ba8"
translator: agent
reviewed_by: ""
---

Il metodo delle potenze trova solo l'autovalore di modulo maggiore, e lentamente se $\lambda_2$ ne è vicino in modulo. Uno shift e l'inversione rimediano a entrambi i difetti. Se $A v = \lambda v$ e $\sigma$ non è un autovalore, allora $(A - \sigma I)^{-1} v = (\lambda - \sigma)^{-1} v$. L'autovalore di $A$ più vicino a $\sigma$ diventa l'autovalore dominante di $(A - \sigma I)^{-1}$, e tanto più dominante diventa quanto più $\sigma$ gli si avvicina.

## Iterazione inversa

L'**iterazione inversa** è il metodo delle potenze applicato a $(A - \sigma I)^{-1}$ (@alg:inverse-iteration). Fattorizziamo $A - \sigma I = PLU$ una volta sola, come nel Capitolo 7, e ogni passo risolve due sistemi triangolari:

```go file=examples/C1/eigen/eigen.go region=inverse
y := luSolve(b, p, x) // solve (A - sigma I) y = x_k
x = unit(y)           // x_{k+1} = y / ||y||
rq = append(rq, Rayleigh(A, x))
```

::: proposition prop:evc-inverse-rate (Velocità dell'iterazione inversa) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
Sia $A$ diagonalizzabile, sia $\lambda_j$ l'autovalore più vicino a $\sigma$ e $\lambda_k$ il successivo più vicino, con $\lvert \lambda_j - \sigma \rvert < \lvert \lambda_k - \sigma \rvert$, e sia $x_0$ con una componente non nulla lungo $v_j$. Allora l'iterazione inversa converge alla retta generata da $v_j$, con
$$ \sin \angle(x_m, v_j) \le C \, \Bigl\lvert \frac{\lambda_j - \sigma}{\lambda_k - \sigma} \Bigr\rvert^{m} . $$ {#eq:evc-inverse-rate}
Se $A$ è reale simmetrica, la disuguaglianza @eq:evc-power-tan vale per la tangente con questo rapporto, e l'errore sul quoziente di Rayleigh cala come il suo quadrato.
:::

::: proof
La matrice $(A - \sigma I)^{-1}$ ha gli autovettori di $A$ e gli autovalori $(\lambda_i - \sigma)^{-1}$. Il più grande in modulo è $(\lambda_j - \sigma)^{-1}$ e il successivo è $(\lambda_k - \sigma)^{-1}$; il loro rapporto è quello dell'enunciato. Applica il @thm:evc-power-rate e per il quoziente il @thm:evc-rayleigh-symmetric.
:::

La @fig:evc-inverse traccia il rapporto in funzione di $\sigma$ per una matrice con autovalori 1, 2 e 4. È nullo in ogni autovalore e vale 1 a metà strada fra due autovalori. Uno shift a meno di un decimo della distanza tra gli autovalori dà un fattore di circa 0.1 per passo.

::: figure fig:evc-inverse {fig=c1-evc-inverse width=0.8}
Il rapporto $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$ dell'iterazione inversa in funzione dello shift $\sigma$, per gli autovalori 1, 2 e 4 (punti in colore). I cerchi vuoti sono velocità misurate da esecuzioni dell'iterazione inversa con $\sigma = 0.3, 1.8, 2.6, 4.5$.
:::

## La risoluzione quasi singolare

Un buon shift rende $A - \sigma I$ quasi singolare, e il Capitolo 7 avverte che sistemi di questo tipo si risolvono con un errore grande. Qui l'errore non fa danno. La soluzione $y$ di $(A - \sigma I) y = x$ ha la componente $c_j / (\lambda_j - \sigma)$ lungo $v_j$, che è grande, mentre le altre sono di grandezza normale. La stabilità all'indietro del risolutore (@thm:dls-wilkinson) dice che il $\hat y$ calcolato risolve esattamente $(A + E - \sigma I) \hat y = x$, con $\lVert E \rVert$ dell'ordine di $u \lVert A \rVert$ quando la crescita è modesta. Quindi $\hat y$ è un passo esatto dell'iterazione inversa per $A + E$. L'errore grande in $\hat y$ è lungo la direzione di $v_j$ e cambia la lunghezza di $\hat y$, non la sua direzione [@wilkinson1965]. Poiché conta solo la direzione, il passo è buono quanto un passo esatto, e un autovalore noto a piena precisione dà il suo autovettore in uno o due passi (@exr:evc-inverse-exact).

## L'iterazione del quoziente di Rayleigh

L'iterazione inversa con shift fisso converge linearmente. Lo shift migliore è l'autovalore stesso, e la migliore stima a disposizione è il quoziente di Rayleigh del vettore corrente. L'**iterazione del quoziente di Rayleigh** cambia lo shift a ogni passo:

```go file=examples/C1/eigen/eigen.go region=rqi
s := Rayleigh(A, x) // the shift is the Rayleigh quotient of x_k
sigma = append(sigma, s)
b := shifted(A, s)
p := lu(b)
x = unit(luSolve(b, p, x)) // x_{k+1} solves (A - sigma_k I) y = x_k, scaled
```

Ogni passo richiede una nuova fattorizzazione, che costa $\frac{2}{3} n^{3}$ flop per una matrice densa ma solo $O(n)$ per una tridiagonale. Per le matrici simmetriche la convergenza è cubica.

::: theorem thm:evc-rqi-cubic (Convergenza cubica dell'iterazione del quoziente di Rayleigh) {lean="none: the proof is long: a bound of the Rayleigh quotient and an induction on the angles of the iterates"}
Sia $A$ reale simmetrica con un autovalore semplice $\lambda_j$, autovettore unitario $v_j$ e distanza $g = \min_{i \ne j} \lvert \lambda_i - \lambda_j \rvert$, e sia $M = 2(\lambda_{\max} - \lambda_{\min})/g$. Sia $\theta_k = \angle(x_k, v_j)$ per le iterate dell'iterazione del quoziente di Rayleigh e supponi che $M \tan^{2} \theta_0 < 1$. Allora ogni shift $\sigma_k$ sta entro $g/2$ da $\lambda_j$ e, finché nessun $\sigma_k$ è uguale a $\lambda_j$,
$$ \tan \theta_{k + 1} \le M \tan^{3} \theta_k . $$ {#eq:evc-rqi-cubic}
:::

::: proof
Scrivi $x_k = \sum_i c_i v_i$ con $\lVert x_k \rVert = 1$ e supponi $M \tan^{2} \theta_k < 1$. Per il @thm:evc-rayleigh-symmetric,
$$ \lvert \sigma_k - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k \le \tfrac{g}{2} M \tan^{2} \theta_k < \tfrac{g}{2} , $$
quindi $\lvert \lambda_i - \sigma_k \rvert \ge g/2$ per $i \ne j$. Il vettore successivo è un multiplo di $\sum_i c_i (\lambda_i - \sigma_k)^{-1} v_i$, quindi
$$ \tan \theta_{k + 1} = \frac{\bigl( \sum_{i \ne j} c_i^{2} (\lambda_i - \sigma_k)^{-2} \bigr)^{1/2}}{\lvert c_j \rvert \, \lvert \lambda_j - \sigma_k \rvert^{-1}} \le \frac{\lvert \lambda_j - \sigma_k \rvert}{g/2} \tan \theta_k \le \frac{2 (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k}{g} \tan \theta_k , $$
che è al più $M \tan^{3} \theta_k$. Allora $M \tan^{2} \theta_{k + 1} \le (M \tan^{2} \theta_k)^{3} < 1$, e l'induzione su $k$ completa la dimostrazione.
:::

Ostrowski dimostrò la velocità cubica in una serie di articoli iniziata nel 1957 [@ostrowski1957]. Così il numero di cifre esatte del vettore si triplica a ogni passo, e quello dell'autovalore, che ne ha il doppio, si triplica pure. La @fig:evc-rqi confronta i due metodi su una matrice tridiagonale $5 \times 5$. L'iterazione inversa con lo shift fisso $2.6$ guadagna un fattore 4 per passo sull'autovalore. L'iterazione del quoziente di Rayleigh ha bisogno di due passi per trovare l'autovalore giusto e poi raggiunge la piena precisione in altri tre.

::: figure fig:evc-rqi {fig=c1-evc-rqi width=0.8}
L'errore $\lvert R(x_k) - 3 \rvert$ per la matrice tridiagonale con diagonale $1, \dots, 5$ e fuori diagonale 1, da $x_0 = (1, 1, 0, 0, 0)$. In nero: iterazione inversa con $\sigma = 2.6$, velocità $(0.4/0.81)^{2} \approx 0.25$. In colore: l'iterazione del quoziente di Rayleigh; il cerchio vuoto significa che l'errore è 0 in virgola mobile.
:::

Per una matrice non simmetrica il quoziente di Rayleigh è preciso solo al primo ordine e l'iterazione converge quadraticamente vicino a un autovalore semplice. Il teorema è locale. Da un punto di partenza sfavorevole l'iterazione converge per quasi ogni $x_0$, ma verso un autovalore difficile da prevedere [@parlett1998].

::: pitfall pit:evc-rqi-target
Non usare l'iterazione del quoziente di Rayleigh per trovare un autovalore particolare partendo da una stima grossolana. Potrebbe convergere rapidamente a un altro. Esegui prima qualche passo di iterazione inversa con uno shift fisso vicino all'autovalore cercato, oppure usa la bisezione (Sezione 5) per localizzarlo.
:::

::: check chk:evc-inverse
1. Gli autovalori sono $1, 2, 4$ e $\sigma = 2.2$. Quale autovettore trova l'iterazione inversa e con che velocità?
2. Perché nell'iterazione inversa non è un problema che $A - \sigma I$ sia mal condizionato?
3. Nell'iterazione del quoziente di Rayleigh sia $\tan\theta_0 = 10^{-2}$ e $M = 10$. Limita $\tan\theta_2$.
:::
