---
title: L'equazione di Laplace discreta
source: content/N9-partial-differential-equations/03-laplace-equation/09-plp-discrete.md
source_hash: "e429cebd"
translator: agent
reviewed_by: ""
---

## Valori medi su una griglia

Sia $Q = (0, 1)^2$ e $h = \frac1N$ con $N \ge 2$. I punti della griglia sono $(ih, jh)$ con $0 \le i, j \le N$. Un punto della griglia è interno se appartiene a $Q$, ed è un punto di bordo se appartiene a $\partial Q$ e non è un vertice. Ogni punto interno $P$ ha quattro vicini $P_{\mathrm e}, P_{\mathrm w}, P_{\mathrm n}, P_{\mathrm s}$ alla distanza $h$ a est, ovest, nord e sud. Per una funzione $U$ sulla griglia sia
$$ \Delta_h U(P) = \frac{U(P_{\mathrm e}) + U(P_{\mathrm w}) + U(P_{\mathrm n}) + U(P_{\mathrm s}) - 4U(P)}{h^2} . $$ {#eq:plp-discrete-laplacian}
L'equazione $\Delta_h U(P) = 0$ dice che $U(P)$ è la media dei valori nei quattro vicini. Quindi la proprietà del valor medio è qui la definizione, e il principio del massimo segue come al solito.

::: lemma lem:plp-discrete-maximum (Principio del massimo discreto)
Sia $\Delta_h W \ge 0$ in tutti i punti interni. Allora il massimo di $W$ sui punti interni e di bordo è raggiunto in un punto di bordo.
:::

::: proof
Sia $M$ il massimo, raggiunto in un punto interno $P$. Allora $M = W(P)$ è al più la media dei valori nei quattro vicini, e nessuno di loro supera $M$. Quindi tutti e quattro sono uguali a $M$. Passa da $P$ a ovest e ripeti il ragionamento. Dopo al più $N - 1$ passi si raggiunge un punto di bordo con valore $M$.
:::

::: lean lem:plp-discrete-maximum
:::

Le equazioni a cinque punti per $-\Delta u = f$ su $Q$, $u = g$ su $\partial Q$, sono
$$ -\Delta_h U = f \ \text{ nei punti interni} , \qquad U = g \ \text{ nei punti del bordo} . $$ {#eq:plp-five-point}
Si tratta di $(N - 1)^2$ equazioni lineari in $(N - 1)^2$ incognite. Se $f = 0$ e $g = 0$, il lemma applicato a $U$ e a $-U$ dà $U = 0$. Un sistema lineare quadrato il cui sistema omogeneo ha solo la soluzione $0$ ha una e una sola soluzione per ogni dato. Sulla griglia, l'unicità dà subito l'esistenza.

::: proposition prop:plp-five-point (L'errore delle equazioni a cinque punti) {lean="none: needs the discrete maximum principle with a comparison function and Taylor bounds for the five-point stencil, a long computation not done here"}
Sia $u$ di classe $C^4$ su un aperto che contiene $\bar Q$, sia $-\Delta u = f$ su $Q$, e sia $U$ la soluzione dell'@eq:plp-five-point con $g = u$. Sia $|u_{xxxx}| \le M$ e $|u_{yyyy}| \le M$ su $\bar Q$. Allora in tutti i punti interni e di bordo
$$ |U - u| \le \frac{M h^2}{48} . $$ {#eq:plp-five-point-error}
:::

::: proof
Per la @prop:hder-five-point, $|\Delta_h u - \Delta u| \le \tau$ con $\tau = \frac{M h^2}{6}$ nei punti interni. Poiché $\Delta_h U = -f = \Delta u$ lì, l'errore $E = U - u$ soddisfa $|\Delta_h E| \le \tau$, ed $E = 0$ nei punti di bordo.

Sia $q(x) = \frac14 |x - c|^2$ con $c$ il centro del quadrato. Per i polinomi di grado $2$ l'operatore $\Delta_h$ è esatto, quindi $\Delta_h q = 1$. Allora $W = \pm E + \tau q$ ha $\Delta_h W \ge 0$. Per il @lem:plp-discrete-maximum, $W$ è al più il suo massimo sui punti di bordo, dove $E = 0$ e $q \le \frac14 \cdot \frac12 = \frac18$. Poiché $q \ge 0$, ottieni $\pm E \le W \le \frac{\tau}{8} = \frac{M h^2}{48}$.
:::

Questa è la forma discreta della @prop:plp-bound, con la stessa funzione quadratica. Per $u = \sin(\pi x) \sinh(\pi y) / \sinh \pi$ vale $M = \pi^4$. Il programma calcola questi errori:

| $N$ | Errore massimo | Limite $\pi^4 h^2/48$ | Fattore |
| --- | --- | --- | --- |
| $8$ | $4.32 \cdot 10^{-3}$ | $3.17 \cdot 10^{-2}$ | |
| $16$ | $1.11 \cdot 10^{-3}$ | $7.93 \cdot 10^{-3}$ | $3.90$ |
| $32$ | $2.78 \cdot 10^{-4}$ | $1.98 \cdot 10^{-3}$ | $3.99$ |
| $64$ | $6.96 \cdot 10^{-5}$ | $4.95 \cdot 10^{-4}$ | $3.99$ |

Quando $h$ viene dimezzato, l'errore diminuisce di un fattore vicino a $4$.

::: example ex:plp-grid-center (Un quarto sulla griglia)
Prendi il quadrato con il lato superiore a $1$ e gli altri lati a $0$, e sia $N$ pari, così che il centro sia un punto della griglia. La somma delle quattro soluzioni della griglia ruotate ha valori al bordo uguali a $1$, quindi è uguale a $1$ in tutti i punti interni. Quindi $U(c)$ è esattamente $\frac14$, per ogni $N$ pari. Per $N = 2$ c'è un'incognita, la media di $1, 0, 0, 0$.

Questa $u$ non è di classe $C^4$ fino ai vertici, quindi la @prop:plp-five-point non si applica. Vicino ai due vertici caldi l'errore è maggiore.
:::

## Rilassamento

Si possono risolvere le equazioni con medie ripetute. Scorri i punti interni e sostituisci $U(P)$ con il valore che rende vera l'equazione in $P$. Conviene andare volutamente troppo lontano, con un fattore $\omega$ maggiore di $1$.

::: algorithm alg:plp-relax (Rilassamento con un fattore)
In ingresso: $N$, le funzioni $f$ e $g$, un fattore $\omega$ e una tolleranza. In uscita: una soluzione approssimata $U$ dell'@eq:plp-five-point.

1. Poni $U = g$ nei punti di bordo e $U = 0$ nei punti interni.
2. Per ogni punto interno $P$, riga per riga, calcola $d$ come la media dei quattro vicini più $\frac{h^2}{4} f(P)$ meno $U(P)$. Sostituisci subito $U(P)$ con $U(P) + \omega d$.
3. Ripeti il passo 2 finché tutti i valori $|d|$ in una passata non sono maggiori della tolleranza.
:::

```go file=examples/N9/laplace/laplace.go region=sweep
// Sweep does one step of relaxation with the factor omega for
// -Laplace(u) = f, and returns the largest residual that it met.
func Sweep(u Grid, f func(x, y float64) float64, omega float64) float64 {
    n := len(u) - 1
    h := 1 / float64(n)
    worst := 0.0
    for i := 1; i < n; i++ {
        for j := 1; j < n; j++ {
            mean := (u[i+1][j] + u[i-1][j] + u[i][j+1] + u[i][j-1]) / 4
            d := mean + h*h/4*f(float64(i)*h, float64(j)*h) - u[i][j]
            u[i][j] += omega * d
            worst = math.Max(worst, math.Abs(d))
        }
    }
    return worst
}
```

::: proposition prop:plp-relax (Il rilassamento converge) {lean="none: Mathlib has no convergence of the Jacobi or Gauss-Seidel relaxation for the discrete Laplacian"}
Per ogni $\omega$ con $0 < \omega < 2$ e ogni valore iniziale, i valori prodotti dall'@alg:plp-relax senza la condizione di arresto convergono alla soluzione dell'@eq:plp-five-point.
:::

::: proof
Fissa i valori al bordo e sia
$$ J(U) = \frac12 \sum (U(P) - U(P'))^2 - h^2 \sum_P f(P) U(P) . $$ {#eq:plp-energy}
La prima somma è sulle coppie di vicini di cui almeno uno è interno, e la seconda sui punti interni. Come funzione di $U(P)$ con gli altri valori fissati, $J$ è $2U(P)^2$ più termini di grado inferiore, e la sua derivata è $4U(P) - \sum U(P') - h^2 f(P) = -4d$. Quindi la variazione di $U(P)$ di $\omega d$ modifica $J$ di
$$ -4d \cdot \omega d + 2 (\omega d)^2 = -2\omega(2 - \omega) d^2 \le 0 . $$ {#eq:plp-energy-step}
La parte quadratica di $J$ è positiva per $U \ne 0$. Infatti se fosse $0$ per una funzione sulla griglia con valori al bordo uguali a $0$, tutti i vicini avrebbero valori uguali e $U = 0$. Quindi $J$ è limitata inferiormente, e la somma di tutti i $d^2$ su tutti i passi è finita. Quindi $d \to 0$.

In una passata ogni valore varia al più di $\omega \max |d|$. Così dopo la passata i residui di tutte le equazioni sono anch'essi piccoli, e tendono a $0$ da una passata all'altra. La matrice del sistema è invertibile, quindi i valori convergono alla soluzione.
:::

Lo stato stazionario ha la minima energia $J$. Il Capitolo 8 lo dimostra per l'equazione di Laplace stessa. La velocità dipende fortemente da $\omega$. Per $N = 32$ e il quadrato con un lato caldo, il programma ha bisogno di $1820$ passate finché $|d| \le 10^{-10}$ con $\omega = 1$, ma di $626$ con $\omega = 1.5$ e di $137$ con $\omega = 1.82$. Con $\omega = 1.9$ ne servono $226$. La @fig:plp-relax mostra come diminuisce l'errore.

::: figure fig:plp-relax {fig=n9-plp-relax width=0.8}
Il quadrato con un lato caldo, $N = 32$, con tre fattori $\omega$: la massima differenza dalla soluzione delle equazioni a cinque punti, in funzione del numero di passate. La scala verticale è logaritmica.
:::

::: pitfall pit:plp-small-change (Una variazione piccola non è un errore piccolo)
Con $\omega = 1$ le variazioni $d$ diventano piccole molto prima dell'errore. Per $N = 32$ l'errore è circa $100$ volte $|d|$ dopo molte passate. Un controllo sicuro usa il valore massimo $\tau$ di $|\Delta_h U + f|$ dopo la passata. Per la dimostrazione della @prop:plp-five-point, l'errore è al più $\frac{\tau}{8}$.
:::

::: check chk:plp-discrete
1. Risolvi a mano @eq:plp-five-point per $N = 3$, con $f = 0$, il valore $1$ nei punti di bordo superiori e $0$ negli altri.
2. Per quali $N$ l'@eq:plp-five-point-error garantisce un errore al più $10^{-6}$ se $M = \pi^4$?
3. Che cosa fa il rilassamento con $\omega = 2$ a $J$? Può convergere da un punto di partenza che non è la soluzione?
:::
