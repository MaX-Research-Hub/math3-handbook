---
title: Coefficienti periodici
source: content/N4-ordinary-differential-equations/05-variable-coefficients/06-lvar-floquet.md
source_hash: "5846ea27"
translator: agent
reviewed_by: ""
---

Molti sistemi sono soggetti a un'azione periodica: un'altalena spinta ritmicamente, un pendolo su un supporto che vibra, la Luna soggetta all'attrazione periodica del Sole. Nell'approssimazione lineare portano a $\mathbf{x}' = A(t)\mathbf{x}$ con una matrice periodica. Il teorema di Floquet afferma che un sistema di questo tipo è un sistema a coefficienti costanti visto attraverso un cambio di coordinate periodico.

In questa sezione $A \colon \mathbb{R} \to \mathbb{R}^{n \times n}$ è continua e ha periodo $T > 0$: $A(t + T) = A(t)$ per ogni $t$. Scriviamo $\Phi(t) = \Phi(t, 0)$ per la matrice principale con $\Phi(0) = I$.

## La matrice di monodromia

Se $X(t)$ è una matrice fondamentale, lo è anche $Y(t) = X(t + T)$, poiché $Y'(t) = A(t + T) X(t + T) = A(t) Y(t)$. Per $X = \Phi$ questo dà una regola per lo spostamento di un periodo. Le matrici fondamentali $\Phi(t + T)$ e $\Phi(t)\Phi(T)$ soddisfano la stessa equazione matriciale e coincidono in $t = 0$, quindi
$$ \Phi(t + T) = \Phi(t) M , \qquad M = \Phi(T) . $$ {#eq:lvar-shift}

::: definition def:lvar-monodromy (Matrice di monodromia)
La matrice $M = \Phi(T, 0)$ è la **matrice di monodromia** del sistema $T$-periodico @eq:lvar-homogeneous.
:::

::: lean def:lvar-monodromy
:::

La soluzione con $\mathbf{x}(0) = \boldsymbol{\xi}$ ha $\mathbf{x}(T) = M\boldsymbol{\xi}$, e per l'@eq:lvar-shift si ha $\mathbf{x}(kT) = M^k \boldsymbol{\xi}$ per ogni intero $k$. Quindi l'applicazione che registra lo stato una volta per periodo, ai tempi $0, T, 2T, \dots$, è l'applicazione lineare $M$. Per $t = kT + \tau$ con $0 \le \tau < T$ si ha $\mathbf{x}(t) = \Phi(\tau) M^k \boldsymbol{\xi}$, e le matrici $\Phi(\tau)$ e $\Phi(\tau)^{-1}$ sono limitate su $[0, T]$. Quindi il comportamento di tutte le soluzioni per $t$ grande è il comportamento delle potenze $M^k$.

La matrice $M$ dipende dal tempo iniziale. Con $\Phi(t + s, s)$ al posto di $\Phi(t, 0)$ si ottiene $M_s = \Phi(s, 0) M \Phi(s, 0)^{-1}$, una matrice simile a $M$. Quindi i suoi autovalori, la sua traccia e il suo determinante non dipendono da $s$. Per la formula di Abel
$$ \det M = \exp \int_0^T \operatorname{tr} A(t) \, dt . $$ {#eq:lvar-det-m}

La @fig:lvar-monodromy mostra $M$ per un'equazione di Mathieu, che la @sec:lvar-hill studia. Trasforma la circonferenza dei valori iniziali in un'ellisse della stessa area, poiché $\operatorname{tr} A = 0$ e quindi $\det M = 1$.

::: figure fig:lvar-monodromy {fig=n4-lvar-monodromy width=0.6}
La matrice di monodromia di $y'' + (1 - 0.6 \cos 2t) y = 0$, di periodo $\pi$, che agisce nel piano $(y, y')$. La circonferenza goniometrica dei valori iniziali (tratteggiata) viene trasformata nell'ellisse (continua). Le due rette sono le rette degli autovettori di $M$, vicine alle diagonali. I loro moltiplicatori sono $-1.594$ e $-0.627$: una direzione viene dilatata e invertita, l'altra viene contratta e invertita. Il prodotto dei moltiplicatori è $1$.
:::

## Il logaritmo di una matrice

Per una matrice costante, $M = e^{TA}$. Per scrivere una $M$ generica in questa forma serve un logaritmo. A2 non tratta il logaritmo di una matrice, ma la forma di Jordan lo fornisce.

::: lemma lem:lvar-log (Il logaritmo di una matrice invertibile)
Per ogni matrice complessa invertibile $M$ di dimensione $n \times n$ esiste una matrice complessa $C$ tale che $e^C = M$.
:::

::: proof
Per il @cor:jor-complex, $M = S J S^{-1}$ con una matrice di Jordan $J$. Se $e^{L} = J$, allora $e^{S L S^{-1}} = S e^{L} S^{-1} = M$. L'esponenziale di una matrice a blocchi diagonali è a blocchi diagonali con gli esponenziali dei blocchi, quindi basta trovare un logaritmo di un singolo blocco di Jordan $J_k(\lambda) = \lambda I + N$, con $N^k = 0$. Poiché $M$ è invertibile, $\lambda \ne 0$.

Scriviamo $J_k(\lambda) = \lambda (I + K)$ con $K = N/\lambda$, quindi $K^k = 0$. Sia $\ln \lambda$ un qualsiasi numero complesso tale che $e^{\ln \lambda} = \lambda$, e sia
$$ L = (\ln \lambda) I + \sum_{j=1}^{k-1} \frac{(-1)^{j+1}}{j} K^j , $$
la serie di $\ln(1 + x)$ con $K$ al posto di $x$, che si interrompe poiché $K^k = 0$. Le due parti di $L$ commutano, quindi $e^L = \lambda \, e^{P(K)}$, dove $P(x) = \sum_{j=1}^{k-1} (-1)^{j+1} x^j / j$. La serie di potenze $\exp(\ln(1 + x)) = 1 + x$ vale per $|x| < 1$, quindi la serie di potenze di $e^{P(x)}$ coincide con $1 + x$ fino al termine $x^{k-1}$. Poiché $P(K)$ non ha termine costante, $e^{P(K)} = \sum_{m < k} P(K)^m / m!$ è una somma finita, ed è il polinomio di $e^{P(x)}$ fino al grado $k - 1$ con $K$ al posto di $x$. Tutte le potenze superiori di $K$ sono nulle. Quindi $e^{P(K)} = I + K$ ed $e^L = \lambda(I + K) = J_k(\lambda)$.
:::

Una matrice reale può non avere un logaritmo reale. Per $M = \operatorname{diag}(-1, 2)$ l'equazione $e^C = M$ non ha soluzione reale $C$, poiché $\det e^C = e^{\operatorname{tr} C} > 0$. Per questo ammettiamo matrici complesse. Si può dimostrare che $M^2$ ha sempre un logaritmo reale quando $M$ è reale e invertibile [@teschl2012, sezione 3.6], quindi con il periodo $2T$ al posto di $T$ tutto quello che segue si può fare su $\mathbb{R}$.

## Il teorema di Floquet

::: theorem thm:lvar-floquet (Teorema di Floquet)
Esiste una matrice $B \in \mathbb{C}^{n \times n}$ con $e^{TB} = M$ e una funzione $P \colon \mathbb{R} \to \mathbb{C}^{n \times n}$ di classe $C^1$, invertibile in ogni $t$ e di periodo $T$, tali che
$$ \Phi(t) = P(t) \, e^{tB} \qquad \text{for all } t \in \mathbb{R} . $$ {#eq:lvar-floquet}
:::

::: proof
Per il @lem:lvar-log esiste una matrice $C$ con $e^C = M$. Siano $B = C/T$ e $P(t) = \Phi(t) e^{-tB}$. Allora $P$ è di classe $C^1$ e invertibile, e l'@eq:lvar-floquet è verificata. Poiché $e^{-(t + T)B} = e^{-TB} e^{-tB} = M^{-1} e^{-tB}$, l'@eq:lvar-shift dà
$$ P(t + T) = \Phi(t) M M^{-1} e^{-tB} = P(t) . $$
:::

Il fattore $P(t)$ è limitato, con inversa limitata, quindi la crescita delle soluzioni è quella di $e^{tB}$. Nelle nuove coordinate $\mathbf{y} = P(t)^{-1}\mathbf{x}$ il sistema diventa $\mathbf{y}' = B\mathbf{y}$ (@exr:lvar-lyapunov-change). La dimostrazione non fornisce $B$ né $P$ in forma chiusa: serve $M$, e $M$ si ottiene risolvendo il sistema su un periodo.

## Moltiplicatori ed esponenti

::: definition def:lvar-floquet-multiplier (Moltiplicatori ed esponenti di Floquet)
Gli autovalori $\rho$ della matrice di monodromia sono i **moltiplicatori di Floquet** del sistema periodico. Un numero complesso $\mu$ con $e^{\mu T} = \rho$ è un **esponente di Floquet** relativo a $\rho$.
:::

::: lean def:lvar-floquet-multiplier
:::

Gli esponenti sono determinati solo a meno di multipli di $2\pi i/T$, ma le loro parti reali $\frac1T \ln |\rho|$ sono determinate. Gli autovalori della matrice $B$ del @thm:lvar-floquet sono esponenti, poiché $e^{TB} = M$. Per l'@eq:lvar-det-m il prodotto dei moltiplicatori è $\exp \int_0^T \operatorname{tr} A$, e la somma degli esponenti è $\frac1T \int_0^T \operatorname{tr} A$ a meno di un multiplo di $2\pi i/T$.

::: proposition prop:lvar-floquet-solution (Soluzioni di Floquet)
Sia $\rho = e^{\mu T}$ un moltiplicatore con autovettore $\mathbf{v}$. La soluzione $\mathbf{x}(t) = \Phi(t)\mathbf{v}$ soddisfa $\mathbf{x}(t + T) = \rho \, \mathbf{x}(t)$, e
$$ \mathbf{x}(t) = e^{\mu t} \mathbf{p}(t) $$
con una funzione $\mathbf{p}$ di periodo $T$. In particolare, un moltiplicatore $1$ dà una soluzione di periodo $T$, e un moltiplicatore $-1$ dà una soluzione di periodo $2T$.
:::

::: proof
Per l'@eq:lvar-shift, $\mathbf{x}(t + T) = \Phi(t) M \mathbf{v} = \rho \Phi(t)\mathbf{v} = \rho \, \mathbf{x}(t)$. Sia $\mathbf{p}(t) = e^{-\mu t}\mathbf{x}(t)$. Allora $\mathbf{p}(t + T) = e^{-\mu t} e^{-\mu T} \rho \, \mathbf{x}(t) = \mathbf{p}(t)$. Per $\rho = -1$, $\mathbf{x}(t + 2T) = \mathbf{x}(t)$.
:::

::: lean prop:lvar-floquet-solution
:::

La @fig:lvar-floquet mostra una soluzione di Floquet con moltiplicatore reale $\rho > 1$: una funzione periodica moltiplicata per un esponenziale crescente.

::: figure fig:lvar-floquet {fig=n4-lvar-floquet width=0.75}
La soluzione di Floquet di $y'' + (-0.2 - \cos 2t) y = 0$ con $y(0) = 1$ e $y'(0) = 0.447$, un autovettore della matrice di monodromia con moltiplicatore $\rho = 2.531$. La curva continua è $y(t)$ su $[0, 3\pi]$. La curva tratteggiata è $p(t) = e^{-\mu t} y(t)$ con $\mu = \frac1\pi \ln 2.531 = 0.296$, che ha periodo $\pi$. Le linee punteggiate indicano i periodi.
:::

## Stabilità dai moltiplicatori

::: proposition prop:lvar-multiplier-stability (Stabilità dai moltiplicatori)
Per il sistema $T$-periodico @eq:lvar-homogeneous:

1. Tutte le soluzioni tendono a $\mathbf{0}$ per $t \to \infty$ esattamente quando tutti i moltiplicatori soddisfano $|\rho| < 1$.
2. Tutte le soluzioni sono limitate su $[0, \infty)$ esattamente quando tutti i moltiplicatori soddisfano $|\rho| \le 1$, e ogni moltiplicatore con $|\rho| = 1$ ha solo blocchi di Jordan di dimensione $1$.
3. Se un moltiplicatore ha $|\rho| > 1$, allora esiste una soluzione con $\lVert \mathbf{x}(kT) \rVert = |\rho|^k \lVert \mathbf{x}(0) \rVert \to \infty$.
:::

::: proof
Per l'osservazione dopo la @def:lvar-monodromy, una soluzione è limitata su $[0, \infty)$ o tende a $\mathbf{0}$ esattamente quando lo fa la successione $M^k \boldsymbol{\xi}$. Quindi tutte le soluzioni sono limitate, oppure tutte tendono a $\mathbf{0}$, esattamente quando le potenze $M^k$ sono limitate o tendono a $0$. Scriviamo $M = S J S^{-1}$ (@cor:jor-complex). Per la @prop:jor-power gli elementi di $J_m(\rho)^k$ sono $\binom{k}{j} \rho^{k-j}$ per $0 \le j < m$. Tendono a $0$ per ogni $j$ quando $|\rho| < 1$, il che dà il punto 1 con il punto 2 del @cor:jor-stability. Quando $|\rho| = 1$ restano limitati per $m = 1$, e l'elemento $k \rho^{k-1}$ è illimitato per $m \ge 2$. Quando $|\rho| > 1$ gli elementi diagonali $\rho^k$ sono illimitati. Ciò dà il punto 2. Per il punto 3 prendiamo la soluzione della @prop:lvar-floquet-solution, che ha $\mathbf{x}(kT) = \rho^k \mathbf{x}(0)$.
:::

::: lean prop:lvar-multiplier-stability
:::

Per una matrice costante $A$ i moltiplicatori sono $e^{T\lambda}$ per gli autovalori $\lambda$ di $A$, e $|e^{T\lambda}| < 1$ esattamente quando $\operatorname{Re} \lambda < 0$. Si è tentati di concludere che un sistema periodico è stabile quando ogni matrice congelata $A(t)$ ha autovalori con parte reale negativa. L'esempio seguente mostra che è falso.

::: example ex:lvar-frozen (Matrici congelate stabili, sistema instabile)
Sia $c = \cos t$, $s = \sin t$ e
$$ A(t) = \begin{bmatrix} -1 + \frac32 c^2 & 1 - \frac32 cs \\ -1 - \frac32 cs & -1 + \frac32 s^2 \end{bmatrix} , $$
che ha periodo $\pi$. Per ogni $t$, $\operatorname{tr} A(t) = -\frac12$ e $\det A(t) = \frac12$, quindi gli autovalori di $A(t)$ sono $\frac14(-1 \pm i\sqrt7)$, con parte reale $-\frac14$. Tuttavia un calcolo diretto mostra che
$$ \mathbf{x}_1(t) = e^{t/2} \begin{bmatrix} -\cos t \\ \sin t \end{bmatrix} , \qquad \mathbf{x}_2(t) = e^{-t} \begin{bmatrix} \sin t \\ \cos t \end{bmatrix} $$
sono soluzioni. La prima cresce. Poiché $\mathbf{x}_1(\pi) = -e^{\pi/2}\mathbf{x}_1(0)$ e $\mathbf{x}_2(\pi) = -e^{-\pi}\mathbf{x}_2(0)$, i moltiplicatori sono $-e^{\pi/2} = -4.810$ e $-e^{-\pi} = -0.043$. Il loro prodotto è $e^{-\pi/2} = \exp \int_0^\pi \operatorname{tr} A$, come afferma l'@eq:lvar-det-m.
:::

Quindi i moltiplicatori vanno calcolati sull'intero periodo. In generale serve una soluzione numerica.

::: algorithm alg:lvar-monodromy (La matrice di monodromia)
1. ingressi: la funzione a valori matrici $A$ di periodo $T$, la dimensione $n$, il numero di passi $N$
2. poni $X = I$ e $h = T/N$
3. per $k = 0, 1, \dots, N - 1$: esegui un passo del metodo classico di Runge-Kutta per $X' = A(t)X$ da $t = kh$
4. restituisci $X$, un'approssimazione di $M = \Phi(T, 0)$
:::

La funzione `Monodromy` del pacchetto `floquet`, in `examples/N4/floquet/floquet.go`, applica il passo dell'@alg:foe-rk4 alla matrice $X$:

```go file=examples/N4/floquet/floquet.go region=monodromy
x := make([][]float64, n)
for i := range x {
    x[i] = make([]float64, n)
    x[i][i] = 1
}
h := period / float64(steps)
for k := 0; k < steps; k++ {
    t := float64(k) * h
    k1 := mul(a(t), x)
    k2 := mul(a(t+h/2), add(x, h/2, k1))
    k3 := mul(a(t+h/2), add(x, h/2, k2))
    k4 := mul(a(t+h), add(x, h, k3))
    for i := range x {
        for j := range x[i] {
            x[i][j] += h / 6 * (k1[i][j] + 2*k2[i][j] + 2*k3[i][j] + k4[i][j])
        }
    }
}
return x
```

L'errore del risultato è dell'ordine $h^4$ per il @thm:dep-global-error. I test del pacchetto verificano l'esempio precedente: con $2000$ passi la traccia della $M$ calcolata coincide con $-e^{\pi/2} - e^{-\pi}$ a meno di $10^{-8}$, e il suo determinante con $e^{-\pi/2}$ a meno di $10^{-10}$.

::: check chk:lvar-floquet
1. Quali sono la matrice di monodromia e i moltiplicatori di $x' = (1 + \cos t) x$, di periodo $2\pi$?
2. Un sistema di periodo $T$ in $\mathbb{R}^2$ ha moltiplicatori $\frac12$ e $3$. La soluzione nulla è stabile? Esiste una soluzione che tende a $\mathbf{0}$?
3. Perché la traccia della matrice di monodromia non dipende dal tempo iniziale?
:::
