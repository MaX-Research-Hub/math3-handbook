---
title: Calcolo delle serie di Laurent
source: content/N5-complex-analysis/05-laurent/02-laur-examples.md
source_hash: "ffc08498"
translator: agent
reviewed_by: ""
---

Gli integrali @eq:laur-coefficients sono raramente il modo migliore per trovare una serie di Laurent. Per la @prop:laur-uniqueness ogni serie che converge a $f$ sulla corona circolare è la serie di Laurent. Possiamo quindi costruirla a partire da serie geometriche, dalla serie esponenziale e da prodotti e quozienti di serie note.

## Una funzione su tre corone circolari

::: example ex:laur-three-annuli (Tre serie per una funzione)
La decomposizione in fratti semplici dà $f(z) = \frac{1}{z(z - 1)} = \frac{1}{z - 1} - \frac{1}{z}$. La funzione è olomorfa su $\mathbb{C} \setminus \{0, 1\}$.

1. Su $0 < |z| < 1$ si ha $\frac{1}{z - 1} = -\sum_{n \ge 0} z^n$, quindi
$$ f(z) = -\frac{1}{z} - 1 - z - z^2 - \cdots . $$
2. Su $|z| > 1$ si ha $\frac{1}{z - 1} = \frac{1}{z} \cdot \frac{1}{1 - 1/z} = \sum_{n \ge 1} z^{-n}$. Il termine $z^{-1}$ si annulla e
$$ f(z) = \frac{1}{z^2} + \frac{1}{z^3} + \frac{1}{z^4} + \cdots . $$
3. Su $0 < |z - 1| < 1$ poni $u = z - 1$. Allora $\frac{1}{z} = \frac{1}{1 + u} = \sum_{n \ge 0} (-1)^n u^n$ e
$$ f(z) = \frac{1}{z - 1} - 1 + (z - 1) - (z - 1)^2 + \cdots . $$
:::

Le tre serie sono le serie di Laurent di $f$ sulle tre corone circolari della @fig:laur-opening. La prima ha una sola potenza negativa, la seconda ha solo potenze negative e la terza ha di nuovo una sola potenza negativa. Le potenze negative registrano ciò che accade nei punti interni alla circonferenza: il punto $0$ nel primo caso, entrambi i punti $0$ e $1$ nel secondo e il punto $1$ nel terzo.

## Serie dall'esponenziale

::: example ex:laur-exp-inverse (La funzione $e^{1/z}$)
Poni $w = 1/z$ nella serie esponenziale. Per ogni $z \ne 0$,
$$ e^{1/z} = \sum_{n = 0}^{\infty} \frac{1}{n! \, z^n} = 1 + \frac{1}{z} + \frac{1}{2 z^2} + \frac{1}{6 z^3} + \cdots . $$
Questa è la serie di Laurent sulla corona circolare $A(0; 0, \infty)$. Ha infinite potenze negative. La @sec:laur-essential mostra come, di conseguenza, $e^{1/z}$ si comporti in modo strano vicino a $0$.
:::

::: example ex:laur-product (Un prodotto di serie)
Su $0 < |z| < \infty$, la serie di $e^z$ divisa per $z^3$ dà
$$ \frac{e^z}{z^3} = \frac{1}{z^3} + \frac{1}{z^2} + \frac{1}{2z} + \frac16 + \frac{z}{24} + \cdots . $$
Il coefficiente $c_{-1} = 1/2$ è anche $\frac{1}{2\pi i} \oint_{C(0, 1)} e^z z^{-3} \, dz$, per l'@eq:laur-coefficients con $n = -1$. Quindi la serie calcola questo integrale senza una parametrizzazione. Il Capitolo 6 costruisce un metodo su questa idea.
:::

## I numeri di Bernoulli

La funzione $g(z) = (e^z - 1)/z$ è la somma della serie $\sum_{n \ge 0} z^n/(n + 1)!$ per $z \ne 0$. Le assegniamo il valore $g(0) = 1$, il valore della serie in $0$, così $g$ è intera. I suoi zeri sono gli zeri di $e^z - 1$ diversi da $0$, i punti $2\pi i k$ con $k \ne 0$ (@thm:cps-exp-periodic). Quindi $1/g(z) = z/(e^z - 1)$ è olomorfa sul disco $D(0, 2\pi)$ e il @thm:cif-analytic dà la sua serie di Taylor su questo disco. I coefficienti sono i numeri di Bernoulli $B_n$:
$$ \frac{z}{e^z - 1} = \sum_{n = 0}^{\infty} \frac{B_n}{n!} \, z^n \quad (|z| < 2\pi) . $$ {#eq:laur-bernoulli}

::: proposition prop:laur-bernoulli (I numeri di Bernoulli)
1. La serie @eq:laur-bernoulli ha raggio di convergenza $2\pi$.
2. $B_0 = 1$ e $\sum_{k = 0}^{n} \binom{n + 1}{k} B_k = 0$ per ogni $n \ge 1$.
3. $B_1 = -\frac12$ e $B_n = 0$ per ogni $n$ dispari $\ge 3$.
4. Per $0 < |z| < \pi$, posto $\cot z = \cos z / \sin z$,
$$ \cot z = \sum_{k = 0}^{\infty} \frac{(-4)^k B_{2k}}{(2k)!} \, z^{2k - 1} = \frac{1}{z} - \frac{z}{3} - \frac{z^3}{45} - \cdots . $$ {#eq:laur-cot}
:::

::: proof
1. Il raggio è almeno $2\pi$. Se fosse maggiore, la somma sarebbe continua in $2\pi i$, quindi limitata in un suo intorno. Ma $|z/(e^z - 1)| \to \infty$ per $z \to 2\pi i$.

2. Moltiplica l'@eq:laur-bernoulli per $g(z)$. Il prodotto delle due serie è $1$, per il prodotto di Cauchy (@thm:cauchy-product). Il coefficiente di $z^n$ per $n \ge 1$ dà
$$ \sum_{k = 0}^{n} \frac{B_k}{k!} \cdot \frac{1}{(n + 1 - k)!} = 0 . $$
Moltiplica per $(n + 1)!$. Il termine costante dà $B_0 = 1$.

3. Il punto 2 con $n = 1$ dà $B_0 + 2B_1 = 0$, quindi $B_1 = -\frac12$. Allora
$$ \frac{z}{e^z - 1} + \frac{z}{2} = \frac{z}{2} \cdot \frac{e^z + 1}{e^z - 1} . $$
Sostituisci $z$ con $-z$ e moltiplica numeratore e denominatore della frazione per $-e^z$. Il secondo membro non cambia, quindi è una funzione pari. La sua serie non contiene potenze dispari e i suoi coefficienti sono quelli dell'@eq:laur-bernoulli tranne che per $n = 1$. Quindi $B_n = 0$ per $n \ge 3$ dispari.

4. Poni $z = 2iw$ nella funzione pari del punto 3. Poiché $e^{2iw} + 1 = 2 e^{iw} \cos w$ e $e^{2iw} - 1 = 2i e^{iw} \sin w$ (@eq:cps-sin-cos-exp), diventa $iw \cos w / (i \sin w) = w \cot w$. La sua serie è $\sum_k B_{2k} (2iw)^{2k}/(2k)!$, per $|2iw| < 2\pi$, cioè $|w| < \pi$. Dividi per $w$.
:::

::: lean prop:laur-bernoulli
:::

Il punto 2 calcola i numeri uno alla volta. Con $n = 2$ dà $1 - \frac32 + 3B_2 = 0$, quindi $B_2 = \frac16$. Con $n = 4$ dà $B_4 = -\frac{1}{30}$ e poi $B_6 = \frac{1}{42}$. Ne segue la serie di Laurent @eq:laur-cot di $\cot z$ sul disco privato del centro $0 < |z| < \pi$. In teoria dei numeri gli stessi numeri danno le somme $1^m + 2^m + \dots + N^m$ e il Capitolo 12 ne ricava le somme $\sum 1/n^{2k}$.

## Coefficienti da valori su una circonferenza

Anche gli integrali @eq:laur-coefficients possono essere calcolati. Poni $\zeta = a + \rho e^{it}$, così che
$$ c_n = \frac{1}{2\pi \rho^n} \int_0^{2\pi} f(a + \rho e^{it}) \, e^{-int} \, dt . $$
Questa è la formula del Capitolo 4 per i coefficienti di Taylor, ora per ogni $n \in \mathbb{Z}$. Il metodo dei trapezi con $N$ punti e $\omega = e^{2\pi i/N}$ la sostituisce con una somma finita.

::: algorithm alg:laur-coefficients (Coefficienti di Laurent da valori su una circonferenza)
Input: una funzione $f$ olomorfa su $A(a; r, R)$, un raggio $\rho$ con $r < \rho < R$, il numero $N$ di punti e un indice massimo $m$ con $2m < N$.

1. Per $k = 0, \dots, N - 1$, calcola $v_k = f(a + \rho \omega^k)$.
2. Per $n = -m, \dots, m$, calcola $\tilde c_n = \frac{1}{N \rho^n} \sum_k v_k \omega^{-kn}$.
3. restituisci $\tilde c_{-m}, \dots, \tilde c_m$.
:::

La funzione Go seguente esegue i passi 1 e 2. Riduce l'esponente $-jk$ modulo $N$ prima di calcolare la potenza di $\omega$.

```go file=examples/N5/laurent/laurent.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(a + cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n)))
}
c := make([]complex128, 2*m+1)
for j := -m; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        e := ((-j*k)%n + n) % n // the exponent -jk reduced modulo N
        s += vals[k] * cmplx.Rect(1, 2*math.Pi*float64(e)/float64(n))
    }
    c[j+m] = s / complex(float64(n)*math.Pow(rho, float64(j)), 0)
}
```

L'errore ha la stessa forma del Capitolo 4 (@prop:cif-trapezoid-error). Sostituisci la serie di Laurent nella somma. Le potenze $\omega^{kj}$ hanno somma $N$ quando $N$ divide $j$ e $0$ altrimenti. Quindi
$$ \tilde c_n = \sum_{l \in \mathbb{Z}} c_{n + lN} \, \rho^{lN} = c_n + c_{n + N} \rho^N + c_{n - N} \rho^{-N} + \cdots . $$ {#eq:laur-aliasing}
Scegli $\rho_1 < \rho < \rho_2$ nella corona circolare. Per l'@eq:laur-estimate, $|c_{n + lN} \rho^{lN}| \le M(\rho_2) \rho_2^{-n} (\rho/\rho_2)^{lN}$ per $l \ge 1$, e una stima analoga con $\rho_1/\rho$ vale per $l \le -1$. Quindi l'errore decresce geometricamente in $N$ e la circonferenza migliore sta vicino al centro della corona circolare, misurando con i rapporti tra i raggi.

::: example ex:laur-coefficients-numeric (Una verifica dell'algoritmo)
Per $f(z) = 1/(z(z - 1))$ il programma, con $N = 64$, dà sulla circonferenza $|z| = 0.5$ i coefficienti $\tilde c_{-1} = \tilde c_0 = \tilde c_1 = -1$ e $\tilde c_{-2} = 0$, con errori inferiori a $10^{-15}$. Sulla circonferenza $|z| = 2$ dà $\tilde c_{-2} = \tilde c_{-3} = 1$ e $\tilde c_{-1} = \tilde c_0 = 0$. Su $|z - 1| = 0.5$ dà $\tilde c_{-1} = 1$, $\tilde c_0 = -1$ e $\tilde c_1 = 1$. Questi sono i coefficienti dell'@ex:laur-three-annuli. Gli errori di aliasing dell'@eq:laur-aliasing sono dell'ordine di $2^{-64}$, quindi gli errori di arrotondamento sono maggiori.
:::

::: check chk:laur-examples
1. Trova la serie di Laurent di $1/(z(z - 1))$ su $|z - 1| > 1$.
2. Trova i primi tre termini della serie di Laurent di $1/\sin^2 z$ su $0 < |z| < \pi$, a partire dalla serie di $\sin z$.
3. Trova $\frac{1}{2\pi i} \oint_{C(0, 1)} z^2 e^{1/z} \, dz$ dall'@ex:laur-exp-inverse.
:::
