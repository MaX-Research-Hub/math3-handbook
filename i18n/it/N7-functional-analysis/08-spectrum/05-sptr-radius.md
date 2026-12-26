---
title: Il raggio spettrale
source: content/N7-functional-analysis/08-spectrum/05-sptr-radius.md
source_hash: "6af0268f"
translator: agent
reviewed_by: ""
---

In A2 il [[spectral-radius|raggio spettrale]] $\rho(A)$ di una matrice complessa è il massimo modulo dei suoi autovalori, e la formula di Gelfand lo calcola come limite di $\lVert A^k \rVert^{1/k}$ (@thm:man-gelfand). Questa sezione estende la formula a un operatore limitato $T$ su uno spazio di Banach complesso $X \ne \{0\}$. Per il @thm:sptr-closed-bounded e il @thm:sptr-nonempty, $\sigma(T)$ è compatto e non vuoto. Quindi il raggio spettrale di $T$,
$$ r(T) = \max \{ |z| : z \in \sigma(T) \} , $$
esiste, e $r(T) \le \lVert T \rVert$. Scriviamo $r(T)$, poiché nella dimostrazione che segue usiamo la lettera $\rho$ per un raggio.

## Polinomi di un operatore

Per un polinomio $p(z) = c_0 + c_1 z + \dots + c_d z^d$ a coefficienti complessi, poniamo $p(T) = c_0 I + c_1 T + \dots + c_d T^d$. Lo spettro di $p(T)$ si ricava da quello di $T$.

::: proposition prop:sptr-polynomial-mapping (Polinomi e spettro)
Per ogni polinomio $p$ a coefficienti complessi,
$$ \sigma(p(T)) = p(\sigma(T)) = \{ p(z) : z \in \sigma(T) \} . $$
:::

::: proof
Se $p$ è la costante $c$, allora $p(T) = c I$, ed entrambi i membri sono $\{c\}$, poiché $\sigma(T)$ non è vuoto. Sia $p$ di grado $d \ge 1$ e fissa $w \in \mathbb{C}$. Scomponi $p(z) - w = c (z - z_1) \cdots (z - z_d)$ con $c \ne 0$. Allora
$$ p(T) - w = c \, (T - z_1) \cdots (T - z_d) , $$
e i fattori commutano. Se nessun $z_j$ appartiene a $\sigma(T)$, ogni fattore ha un inverso limitato, e così anche il prodotto. Allora $w \notin \sigma(p(T))$.

Ora sia $z_j \in \sigma(T)$ per qualche $j$ e supponi che $p(T) - w$ abbia un inverso limitato $B$. Scrivi $p(T) - w = (T - z_j) C = C (T - z_j)$, dove $C$ è $c$ volte il prodotto degli altri fattori. Allora $(T - z_j)(C B) = I$ e $(B C)(T - z_j) = I$. Quindi $T - z_j$ ha un inverso sinistro e un inverso destro. I due coincidono, e $T - z_j$ ha l'inverso limitato $C B$, contro $z_j \in \sigma(T)$. Quindi $w \in \sigma(p(T))$ esattamente quando $p(z_j) = w$ per qualche $z_j \in \sigma(T)$.
:::

::: lean prop:sptr-polynomial-mapping
:::

Questo è il **teorema dell'applicazione spettrale** per i polinomi. Per esempio, $\sigma(T^n) = \{ z^n : z \in \sigma(T) \}$. Poiché $\sigma(T^n)$ è contenuto nel disco di raggio $\lVert T^n \rVert$, ogni $z \in \sigma(T)$ soddisfa $|z|^n \le \lVert T^n \rVert$.

## La formula di Gelfand

::: theorem thm:sptr-gelfand (Formula di Gelfand)
Sia $X \ne \{0\}$ uno spazio di Banach complesso e sia $T \in B(X)$. Allora
$$ r(T) = \lim_{n \to \infty} \lVert T^n \rVert^{1/n} = \inf_{n \ge 1} \lVert T^n \rVert^{1/n} . $$
:::

::: proof
Come appena visto, $r(T) \le \lVert T^n \rVert^{1/n}$ per ogni $n \ge 1$. Quindi $r(T) \le \inf_n \lVert T^n \rVert^{1/n} \le \liminf_n \lVert T^n \rVert^{1/n}$. Resta da mostrare che $\limsup_n \lVert T^n \rVert^{1/n} \le \rho$ per ogni $\rho > r(T)$.

Fissa $x \in X$, $f \in X^*$ e $n \ge 0$. L'insieme risolvente contiene l'insieme aperto $\Omega = \{ z : |z| > r(T) \}$. Su $\Omega$ poni $h(z) = z^{n+1} f(R(z) x)$. Per il @lem:sptr-cauchy-riemann e la regola del prodotto, $h$ soddisfa le equazioni di Cauchy-Riemann su $\Omega$. Sia $r > \lVert T \rVert$ e $r > \rho$. Per $|z| = r$, l'@eq:sptr-neumann dà la serie
$$ h(z) = \sum_{k=0}^{\infty} f(T^k x) \, z^{n-k} , $$
che converge uniformemente sulla circonferenza, poiché $|f(T^k x)| \le \lVert f \rVert \lVert T \rVert^k \lVert x \rVert$. La media di $z^{n-k}$ sulla circonferenza è $1$ per $k = n$ e $0$ per $k \ne n$. Quindi la media di $h$ sulla circonferenza di raggio $r$ è $f(T^n x)$.

Per la parte 2 del @lem:sptr-cauchy-riemann, la media di $h$ sulla circonferenza di raggio $\rho$ è anche $f(T^n x)$. La risolvente è continua su questa circonferenza, quindi $C_\rho = \max_{|z| = \rho} \lVert R(z) \rVert$ è finito. Così
$$ |f(T^n x)| \le \rho^{n+1} \max_{|z| = \rho} |f(R(z) x)| \le C_\rho \, \rho^{n+1} \lVert f \rVert \lVert x \rVert . $$
Prendi il valore massimo al variare di $f$ con $\lVert f \rVert \le 1$. Per la forma complessa del @cor:hahn-separates-points (@exr:hahn-complex-real) questo valore è $\lVert T^n x \rVert$, quindi $\lVert T^n \rVert \le C_\rho \rho^{n+1}$. Allora $\lVert T^n \rVert^{1/n} \le (C_\rho \rho)^{1/n} \rho \to \rho$.
:::

::: lean thm:sptr-gelfand
:::

Questa è la **formula del raggio spettrale** di Gelfand. Per una matrice è il @thm:man-gelfand, e così è mantenuta la promessa di A2, Sezione 14.6.

## L'operatore di shift e l'operatore di Volterra

Lo shift a destra conserva la norma, quindi $\lVert S^n \rVert = 1$ per ogni $n$, e $r(S) = 1$. Questo è coerente con $\sigma(S) = \overline{\mathbb{D}}$ (@prop:sptr-shift).

::: proposition prop:sptr-volterra (Lo spettro di $V$)
L'operatore di Volterra $V$ su $L^2[0, 1]$ non ha autovalori, e $\sigma(V) = \sigma_c(V) = \{0\}$. Quindi $r(V) = 0$.
:::

::: proof
Per la @prop:bop-volterra-powers, $\lVert V^n \rVert \le 1/n!$, e $(1/n!)^{1/n} \to 0$. Per il @thm:sptr-gelfand, $r(V) = 0$, quindi $\sigma(V) \subseteq \{0\}$. Per il @thm:sptr-nonempty, $\sigma(V) = \{0\}$. L'@ex:sptr-volterra-no-eigenvalue mostra che $V$ non ha autovalori. L'immagine è densa ma non coincide con tutto $L^2[0, 1]$, per la @prop:bop-volterra-range. Quindi $0 \in \sigma_c(V)$.
:::

::: lean prop:sptr-volterra
:::

Questo mantiene la promessa del Capitolo 3: il limite di $\lVert V^n \rVert^{1/n}$ è il raggio spettrale di $V$, e lo spettro di $V$ è $\{0\}$. La @fig:sptr-gelfand confronta le stime $\lVert V^n \rVert^{1/n}$ con $\lVert S^n \rVert^{1/n} = 1$. Ogni $z \ne 0$ appartiene all'insieme risolvente di $V$. Quindi l'equazione $(z - V) f = g$ ha una e una sola soluzione $f \in L^2[0, 1]$ per ogni $g$, come il @thm:bop-volterra-inverse ha trovato con $z = 1/\lambda$.

::: figure fig:sptr-gelfand {fig=n7-sptr-gelfand width=0.75}
Le stime $\lVert V^n \rVert^{1/n}$ per $n = 1, \dots, 20$ (punti), calcolate da una discretizzazione di $V$, con la stima $(1/n!)^{1/n}$ della @prop:bop-volterra-powers (linea), e le stime costanti $\lVert S^n \rVert^{1/n} = 1$ dello shift a destra (cerchi). Le stime per $V$ decrescono verso $r(V) = 0$, e la prima è $\lVert V \rVert = 2/\pi$.
:::

## Stime dalle potenze

La formula dà un metodo per stimare il raggio spettrale di una matrice dalle norme delle sue potenze.

::: algorithm alg:sptr-radius (Stime del raggio spettrale)
1. in ingresso una matrice $m \times m$ complessa $A$ e un numero $N$ di potenze
2. poni $P = A$
3. per $n = 1, \dots, N$: restituisci $e_n = \lVert P \rVert^{1/n}$, con la norma dell'@alg:sptr-resolvent, e sostituisci $P$ con $P A$
:::

```go file=examples/N7/spectrum/spectrum.go region=radius
e := make([]float64, nmax)
p := a
for n := 1; n <= nmax; n++ {
    e[n-1] = math.Pow(Norm(p), 1/float64(n))
    p = Mul(p, a)
}
```

Per $A = \begin{pmatrix} 1/2 & 1 \\ 0 & 1/2 \end{pmatrix}$ il raggio spettrale è $\frac12$. Le stime sono $e_{10} \approx 0.675$, $e_{100} \approx 0.527$ e $e_{400} \approx 0.508$. Decrescono lentamente, poiché $A^n$ ha l'elemento $n \, 2^{1-n}$ sopra la diagonale, e $n^{1/n} \to 1$ lentamente.

::: check chk:sptr-radius
1. Trova $\sigma(T^2 + T)$ per lo shift a destra $T = S$, e per $T = M$.
2. Sia $T$ nilpotente, $T^m = 0$ per qualche $m$. Trova $\sigma(T)$.
3. Trova $r(2 S^*)$ e $r(M)$ dalla formula, e confronta con gli spettri della Sezione 8.3.
:::
