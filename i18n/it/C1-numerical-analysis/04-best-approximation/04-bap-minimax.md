---
title: Approssimazione minimax
source: content/C1-numerical-analysis/04-best-approximation/04-bap-minimax.md
source_hash: "923898d7"
translator: agent
reviewed_by: ""
---

La curva d'errore della @fig:bap-opening ha sei punti estremi con lo stesso valore assoluto e segni alterni. Ecco un caso più piccolo che possiamo verificare a mano. La costante migliore per $f(x) = x^2$ su $[-1, 1]$ è $\frac{1}{2}$: l'errore $x^2 - \frac{1}{2}$ è $\frac{1}{2}$ in $\pm 1$ e $-\frac{1}{2}$ in $0$, e qualsiasi altra costante rende uno di questi valori maggiore. Lo stesso errore cambia segno tre volte di fila con la stessa ampiezza, e vedremo che questo rende $\frac{1}{2}$ anche la retta migliore. Questa sezione dimostra che questa alternanza caratterizza la migliore approssimazione nella norma del massimo.

## Definizione e condizione di alternanza

::: definition def:bap-minimax (Approssimazione minimax)
Siano $f \in C[a, b]$ e $n \ge 0$. Un polinomio $p^* \in \mathcal{P}_n$ con $\lVert f - p^* \rVert_\infty = E_n(f)$ è un'**approssimazione minimax** di grado $n$ di $f$. Il nome deriva da $E_n(f) = \min_{p} \max_{x} \lvert f(x) - p(x) \rvert$.
:::

::: lean def:bap-minimax
:::

Per il @thm:bap-existence esiste un'approssimazione minimax. Diciamo che $e = f - p$ equioscilla in $m$ punti se esistono punti $a \le x_1 < x_2 < \dots < x_m \le b$ e un segno $\sigma = \pm 1$ tali che
$$ e(x_i) = \sigma \, (-1)^{i} \, \lVert e \rVert_\infty \qquad (i = 1, \dots, m) . $$ {#eq:bap-alternation}

::: theorem thm:bap-equioscillation (Teorema di equioscillazione) {lean="none: Mathlib has no theory of best uniform approximation by polynomials, and the proof is long"}
Siano $f \in C[a, b]$ e $p \in \mathcal{P}_n$. Allora $p$ è un'approssimazione minimax di grado $n$ di $f$ se e solo se $f - p$ equioscilla in $n + 2$ punti di $[a, b]$. L'approssimazione minimax è unica.
:::

Questo è il **teorema di equioscillazione**, chiamato anche teorema dell'alternanza di Chebyshev.

::: proof
Poni $e = f - p$ ed $E = \lVert e \rVert_\infty$. Se $E = 0$, allora $f = p \in \mathcal{P}_n$ e tutte e tre le affermazioni valgono, quindi supponi $E > 0$.

*Sufficienza.* Supponi che $e$ equioscilli in $x_1 < \dots < x_{n + 2}$ e che esista un $q \in \mathcal{P}_n$ tale che $\lVert f - q \rVert_\infty < E$. In ogni $x_i$,
$$ (q - p)(x_i) = e(x_i) - (f - q)(x_i) , $$
e poiché $\lvert (f - q)(x_i) \rvert < E = \lvert e(x_i) \rvert$, il segno di $(q - p)(x_i)$ è il segno di $e(x_i)$. Questi segni alternano in $n + 2$ punti, quindi $q - p \in \mathcal{P}_n$ ha $n + 1$ zeri e $q = p$, il che è falso.

*Necessità.* Sia $p$ un'approssimazione minimax. Poiché $e$ è uniformemente continua, possiamo dividere $[a, b]$ in intervalli chiusi $I_1, \dots, I_N$, in ordine, su ciascuno dei quali $e$ varia di meno di $E/2$. Diciamo che $I_j$ è marcato se $\lvert e \rvert$ vi raggiunge $E$. Su un intervallo marcato $\lvert e \rvert > E/2$, quindi $e$ ha un solo segno lì, e due intervalli marcati con segni opposti non possono toccarsi. Raggruppiamo gli intervalli marcati in sequenze massimali in cui il segno non cambia, e sia $k$ il numero di sequenze. Se $k \ge n + 2$, un punto con $\lvert e \rvert = E$ da ciascuna sequenza dà l'alternanza, quindi supponi $k \le n + 1$. Tra due sequenze consecutive c'è un intervallo non marcato: scegli lì un punto $z_i$, $i = 1, \dots, k - 1$. Il polinomio
$$ q(x) = \pm (z_1 - x)(z_2 - x) \cdots (z_{k - 1} - x) $$
ha grado $k - 1 \le n$ e, con il segno giusto, ha il segno di $e$ su ogni intervallo marcato. Sull'unione degli intervalli marcati $\lvert q \rvert \ge \mu > 0$, e sugli intervalli non marcati $\lvert e \rvert \le E' < E$, entrambi per il teorema di Weierstrass. Per $0 < \varepsilon < E/(2 \lVert q \rVert_\infty)$ consideriamo $p + \varepsilon q$. Su un intervallo marcato $\varepsilon \lvert q \rvert < E/2 < \lvert e \rvert$ con lo stesso segno, quindi $\lvert e - \varepsilon q \rvert = \lvert e \rvert - \varepsilon \lvert q \rvert \le E - \varepsilon \mu$. Su uno non marcato $\lvert e - \varepsilon q \rvert \le E' + \varepsilon \lVert q \rVert_\infty$, che è minore di $E$ per $\varepsilon$ abbastanza piccolo. Quindi $\lVert f - (p + \varepsilon q) \rVert_\infty < E$, il che contraddice la scelta di $p$.

*Unicità.* Siano $p$ e $q$ approssimazioni minimax. Allora $r = (p + q)/2$ è anch'essa un'approssimazione minimax, poiché $\lVert f - r \rVert_\infty \le \frac{1}{2} \lVert f - p \rVert_\infty + \frac{1}{2} \lVert f - q \rVert_\infty = E$. Per la necessità, $f - r$ equioscilla in $n + 2$ punti $x_i$. In ciascuno, $\frac{1}{2} \bigl( (f - p)(x_i) + (f - q)(x_i) \bigr) = \pm E$ con entrambi i termini di modulo al più $E$, quindi entrambi sono uguali a $\pm E$ e $p(x_i) = q(x_i)$. Così $p - q \in \mathcal{P}_n$ ha $n + 2$ zeri, e $p = q$.
:::

Un caso contrario: equioscillare in un numero minore di punti non basta. Per $f = x^2$ su $[0, 1]$ l'errore della retta $p = x$ è $x^2 - x$, che assume il suo valore estremo $-\frac{1}{4}$ in un solo punto. La retta $x - \frac{1}{8}$ dà l'errore $x^2 - x + \frac{1}{8}$, uguale a $\frac{1}{8}, -\frac{1}{8}, \frac{1}{8}$ in $0, \frac{1}{2}, 1$, quindi è la retta minimax e $E_1(x^2) = \frac{1}{8}$ su $[0, 1]$.

## Un limite inferiore

La dimostrazione della sufficienza dice di più: anche un'alternanza di segni con valori diversi tra loro dà un limite inferiore per $E_n(f)$.

::: proposition prop:bap-de-la-vallee-poussin (Limite inferiore di de la Vallée Poussin) {lean="none: the proof needs the best uniform approximation E_n of f, which Mathlib does not have"}
Sia $p \in \mathcal{P}_n$ e siano $a \le x_1 < \dots < x_{n + 2} \le b$ punti in cui $f - p$ è non nullo con segni alterni. Allora
$$ \min_{i} \lvert f(x_i) - p(x_i) \rvert \le E_n(f) \le \lVert f - p \rVert_\infty . $$
:::

::: proof
La disuguaglianza a destra è la definizione di $E_n(f)$. Se $q \in \mathcal{P}_n$ avesse $\lVert f - q \rVert_\infty < \min_i \lvert (f - p)(x_i) \rvert$, il ragionamento della sufficienza darebbe di nuovo $q - p$ con segni alterni in $n + 2$ punti, quindi $q = p$, il che è falso.
:::

Per $e^{x}$ su $[-1, 1]$ e $n = 1$, scegli la retta tale che $e^{x_i} - (a + b x_i) = (-1)^{i} h$ in $x_0, x_1, x_2 = -1, 0, 1$. Allora $b = \sinh 1$ e $h = (e + e^{-1} - 2)/4 = 0.2715$, e l'errore massimo di questa retta è $0.2861$, in $x = \log \sinh 1$. Quindi $0.2715 \le E_1(e^{x}) \le 0.2861$. Il valore esatto è $0.2788$, con i punti di alternanza $-1$, $0.1614$ e $1$ della @fig:bap-norms.

## Esempi

*Potenze.* L'errore $x^{n + 1} - p$ per $p \in \mathcal{P}_n$ è un polinomio monico di grado $n + 1$, quindi per il @thm:bap-chebyshev-minimal il miglior $p$ è $x^{n + 1} - 2^{-n} T_{n + 1}$, con $E_n(x^{n + 1}) = 2^{-n}$ su $[-1, 1]$. L'errore $2^{-n} T_{n + 1}$ equioscilla negli $n + 2$ punti estremi di $T_{n + 1}$, e l'unicità nel @thm:bap-equioscillation mostra che $2^{-n} T_{n + 1}$ è l'unico polinomio monico di norma minima.

*Funzioni pari.* Se $f$ è pari su $[-1, 1]$ e $p$ è la sua approssimazione minimax, allora lo è anche $p(-x)$, poiché $\lvert f(x) - p(-x) \rvert = \lvert f(-x) - p(-x) \rvert$. Per l'unicità $p$ è pari.

*Il valore assoluto.* Per $f = \lvert x \rvert$ e $n = 2$ la candidata $x^2 + \frac{1}{8}$ ha l'errore $\lvert x \rvert - x^2 - \frac{1}{8}$, che vale $-\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}, \frac{1}{8}, -\frac{1}{8}$ in $-1, -\frac{1}{2}, 0, \frac{1}{2}, 1$ e resta tra questi valori. Sono cinque punti, quindi $x^2 + \frac{1}{8}$ è l'approssimazione minimax di grado 2 e anche di grado 3, con $E_2 = E_3 = \frac{1}{8}$. Per il grado 6, la @fig:bap-equioscillation mostra l'errore dell'approssimazione minimax, calcolato dall'algoritmo seguente.

::: figure fig:bap-equioscillation {fig=c1-bap-equioscillation width=0.9}
L'errore $\lvert x \rvert - p^*(x)$ dell'approssimazione minimax di grado 6 di $\lvert x \rvert$ su $[-1, 1]$. Equioscilla in nove punti (segnati con pallini), $0$, $\pm 0.1954$, $\pm 0.5726$, $\pm 0.8831$ e $\pm 1$, più dei $n + 2 = 8$ richiesti dal @thm:bap-equioscillation, con $E_6 = 0.045929$.
:::

I prodotti $n E_n(\lvert x \rvert)$ per $n = 2, 4, 6, 8, 10$ sono $0.250$, $0.270$, $0.276$, $0.278$ e $0.278$. Quindi $E_n(\lvert x \rvert)$ decresce solo come $1/n$, cioè lentamente, a causa dell'angolo in $0$.

## L'algoritmo di Remez

Il teorema di equioscillazione trasforma la ricerca di $p^*$ in una ricerca su $n + 2$ punti. L'**algoritmo di Remez** [@remez1934] aggiorna a turno i punti e il polinomio.

1. Scegli un riferimento $a \le x_0 < x_1 < \dots < x_{n + 1} \le b$, per esempio gli $n + 2$ punti estremi di $T_{n + 1}$ trasportati a $[a, b]$.
2. Risolvi il sistema lineare $p(x_i) + (-1)^{i} E = f(x_i)$, $i = 0, \dots, n + 1$, negli $n + 1$ coefficienti di $p$ e nell'errore livellato $E$.
3. Trova gli zeri di $f - p$ tra i punti di riferimento consecutivi e, in ciascuno degli $n + 2$ intervalli che definiscono, un punto dove $\lvert f - p \rvert$ è massimo. Questi punti formano il nuovo riferimento.
4. Fermati quando $\lVert f - p \rVert_\infty - \lvert E \rvert$ è piccolo rispetto a $\lVert f - p \rVert_\infty$; altrimenti torna al passo 2.

Il sistema del passo 2 è non singolare: se $p(x_i) + (-1)^{i} E = 0$ per ogni $i$ con $E \ne 0$, allora $p$ ha segni alterni in $n + 2$ punti e quindi $n + 1$ zeri, quindi $p = 0$ e allora $E = 0$. Dopo il passo 2, $f - p$ assume i valori alterni $(-1)^{i} E$ sul riferimento, quindi la @prop:bap-de-la-vallee-poussin dà
$$ \lvert E \rvert \le E_n(f) \le \lVert f - p \rVert_\infty $$ {#eq:bap-remez-bracket}
a ogni passo. Così l'algoritmo controlla da solo la propria accuratezza. Per $f$ due volte derivabile converge quadraticamente quando il riferimento è vicino a quello ottimo [@trefethen2019, Capitolo 10].

La funzione Go segue questi passi. Usa la base di Chebyshev su $[a, b]$ per $p$, trova gli zeri per bisezione e i punti estremi per campionamento e ricerca con la sezione aurea:

```go file=examples/C1/approx/remez.go region=remez
for it := 0; it < steps; it++ {
    // solve p(x_i) + (-1)^i E = f(x_i), i = 0, ..., n+1, for p and E
    A := make([][]float64, m)
    r := make([]float64, m)
    for i, x := range ref {
        A[i] = append(ChebyshevT(n, s(x)), float64(1-2*(i%2)))
        r[i] = f(x)
    }
    sol := solve(A, r)
    c, lev = sol[:n+1], sol[n+1]
    e := func(x float64) float64 { return f(x) - Clenshaw(c, s(x)) }
    // e changes sign between neighbouring points of the reference: one zero in each gap
    z := []float64{a}
    for i := 0; i+1 < m; i++ {
        z = append(z, bisect(e, ref[i], ref[i+1]))
    }
    z = append(z, b)
    // the new reference: the point of largest |e| between neighbouring zeros
    maxErr = 0
    for i := range ref {
        ref[i] = argmaxAbs(e, z[i], z[i+1])
        maxErr = math.Max(maxErr, math.Abs(e(ref[i])))
    }
    if maxErr-math.Abs(lev) <= rel*maxErr {
        break
    }
}
```

La @fig:bap-remez mostra tre passi per $f(x) = \sqrt{x + 1}$ su $[-1, 1]$ con $n = 4$. La radice quadrata ha pendenza infinita in $-1$, quindi all'inizio l'errore lì è lontano dall'essere livellato. Gli intervalli dell'@eq:bap-remez-bracket sono $[0.0224, 0.0798]$, $[0.04808, 0.05407]$ e $[0.04904, 0.04907]$, e l'esecuzione termina con $E_4 = 0.049059$.

::: figure fig:bap-remez {fig=c1-bap-remez width=0.95}
Tre passi dell'algoritmo di Remez per $\sqrt{x + 1}$ di grado 4 su $[-1, 1]$, a partire dai punti estremi di $T_5$. Ogni riquadro mostra l'errore $f - p$ (in colore), l'errore livellato $\pm \lvert E \rvert$ (linee tratteggiate) e il riferimento (punti). (a) $\lvert E \rvert = 0.0224$, errore massimo $0.0798$. (b) $0.04808$ contro $0.05407$. (c) $0.04904$ contro $0.04907$.
:::

::: pitfall pit:bap-levelled
L'errore livellato $E$ di un passo è un limite inferiore per $E_n(f)$, non l'errore del polinomio di quel passo. Riporta l'intervallo dell'@eq:bap-remez-bracket e ricorda che l'estremo superiore è buono quanto la ricerca dell'errore massimo nel passo 3. Una ricerca grossolana che perde un picco dà un intervallo sbagliato.
:::

::: check chk:bap-minimax
1. Dimostra che la migliore approssimazione costante a $f \in C[a, b]$ è $(\max f + \min f)/2$.
2. L'errore di una certa retta per $f$ su $[0, 1]$ assume i valori $0.1$, $-0.12$, $0.09$ in $0$, $0.5$, $1$. Che cosa ci dice questo su $E_1(f)$?
3. Perché l'algoritmo di Remez ha bisogno di $n + 2$ punti di riferimento e non di $n + 1$?
:::
