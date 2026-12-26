---
title: Integrali lungo una curva
source: content/N5-complex-analysis/03-cauchy-theorem/02-cint-contour-integral.md
source_hash: "a13285d7"
translator: agent
reviewed_by: ""
---

L'integrale di una funzione lungo una curva moltiplica ogni valore $f(z)$ per un piccolo passo $dz$ lungo la curva e somma. Questa sezione lo definisce, lo mette in relazione con gli integrali di linea di N2 e dimostra la stima che viene usata nella maggior parte delle dimostrazioni del capitolo.

## La definizione

::: definition def:cint-contour-integral (Integrale lungo una curva)
Sia $\gamma \colon [a, b] \to \mathbb{C}$ una curva liscia a tratti e sia $f$ una funzione complessa continua sulla sua traccia $\gamma^*$. L'**integrale lungo una curva** $\gamma$ di una funzione $f$ è
$$ \int_\gamma f(z) \, dz = \int_a^b f(\gamma(t)) \, \gamma'(t) \, dt . $$ {#eq:cint-contour-integral}
L'integrale di una funzione complessa $g = g_1 + i g_2$ su $[a, b]$ è $\int_a^b g = \int_a^b g_1 + i \int_a^b g_2$. Se $\gamma$ è liscia solo sui tratti $[t_{j-1}, t_j]$, il secondo membro è la somma degli integrali sui tratti. Quando $\gamma$ è chiusa, scriviamo anche $\oint_\gamma f(z) \, dz$.
:::

::: lean def:cint-contour-integral
:::

La funzione integranda è continua su ogni tratto, quindi l'integrale esiste. Il teorema fondamentale del calcolo integrale vale per le funzioni complesse su un intervallo, applicato a entrambe le parti.

Scrivi $f = u + iv$ e $\gamma = x + iy$. Allora $f(\gamma) \gamma' = (u x' - v y') + i (v x' + u y')$ e quindi
$$ \int_\gamma f(z) \, dz = \int_\gamma (u \, dx - v \, dy) + i \int_\gamma (v \, dx + u \, dy) . $$ {#eq:cint-real-parts}
I due integrali a destra sono integrali di linea dei campi vettoriali $(u, -v)$ e $(v, u)$ (@def:line-integral-vector). La regola $dz = dx + i \, dy$ è un modo per ricordare questa formula.

::: proposition prop:cint-reparametrization (Regole dell'integrale lungo una curva)
Siano $\gamma$, $\gamma_1$ e $\gamma_2$ curve lisce a tratti e siano $f$ e $g$ continue sulle loro tracce.

1. L'integrale è lineare: $\int_\gamma (\alpha f + \beta g) \, dz = \alpha \int_\gamma f \, dz + \beta \int_\gamma g \, dz$ per $\alpha, \beta \in \mathbb{C}$.
2. Una riparametrizzazione non cambia l'integrale.
3. La curva inversa cambia il segno: $\int_{-\gamma} f \, dz = -\int_\gamma f \, dz$.
4. Se $\gamma_1$ finisce dove $\gamma_2$ comincia, allora $\int_{\gamma_1 + \gamma_2} f \, dz = \int_{\gamma_1} f \, dz + \int_{\gamma_2} f \, dz$.
:::

::: proof
Il punto 1 vale perché l'integrale su $[a, b]$ è lineare. I punti 2 e 3 seguono dall'@eq:cint-real-parts e dal @thm:line-integral-reparametrization, oppure direttamente dalla sostituzione $t = \varphi(s)$, con $\varphi(s) = a + b - s$ per il punto 3. Il punto 4 vale perché la curva incollata è $\gamma_1$ su un intervallo e una traslazione di $\gamma_2$ sul successivo.
:::

::: lean prop:cint-reparametrization
:::

## Potenze su circonferenze

::: proposition prop:cint-circle-powers (Integrali di potenze su circonferenze)
Sia $c \in \mathbb{C}$, $r > 0$ e $n \in \mathbb{Z}$. Allora
$$ \oint_{C(c, r)} (z - c)^n \, dz = \begin{cases} 2\pi i , & n = -1 , \\ 0 , & n \ne -1 . \end{cases} $$ {#eq:cint-circle-powers}
:::

::: proof
Sulla circonferenza $z = c + r e^{it}$, quindi $(z - c)^n = r^n e^{int}$ e $dz = i r e^{it} \, dt$. L'integrale è
$$ i r^{n+1} \int_0^{2\pi} e^{i(n+1)t} \, dt = i r^{n+1} \int_0^{2\pi} \big( \cos (n+1)t + i \sin (n+1)t \big) \, dt . $$
Per $n = -1$ la funzione integranda è $1$ e l'integrale è $2\pi i$. Per $n \ne -1$ il coseno e il seno di $(n+1)t$ compiono $|n+1|$ periodi completi ed entrambi gli integrali sono $0$.
:::

::: lean prop:cint-circle-powers
:::

Il valore non dipende dal raggio. La @fig:cint-circle-powers mostra il risultato, e anche l'integrale lungo l'arco da $c + r$ a $c + r e^{it}$ come punto che si muove al variare di $t$.

::: figure fig:cint-circle-powers {fig=n5-cint-circle-powers width=0.85}
(a) Gli integrali di $z^n$ sulla circonferenza unitaria per $n = -3, \dots, 3$. Ogni parte reale è $0$, e la parte immaginaria è $2\pi \approx 6.283$ per $n = -1$ e $0$ negli altri casi. (b) L'integrale di $z^n$ lungo l'arco della circonferenza unitaria da $1$ a $e^{it}$, al variare di $t$ da $0$ a $2\pi$. Per $n = 0, 1, 2$ è $(e^{i(n+1)t} - 1)/(n + 1)$, che compie $n + 1$ giri su una circonferenza di raggio $1/(n+1)$ e termina in $0$. Per $n = -1$ è $it$, che termina in $2\pi i$.
:::

::: example ex:cint-path-dependence (Una curva chiusa con integrale non nullo)
Sia $f(z) = \bar z$. Sulla circonferenza unitaria $\bar z = e^{-it}$, quindi $\oint_{C(0,1)} \bar z \, dz = \int_0^{2\pi} e^{-it} \, i e^{it} \, dt = 2\pi i$. Questa curva chiusa dà un integrale non nullo, benché $\bar z$ sia continua ovunque.
:::

La funzione $\bar z$ non ha derivata complessa (@prop:hol-conjugate-nowhere) e i teoremi di questo capitolo mostrano che questa è la ragione.

## La stima con la lunghezza

::: lemma lem:cint-modulus-integral (Il modulo di un integrale)
Sia $g \colon [a, b] \to \mathbb{C}$ continua a tratti. Allora $\big| \int_a^b g(t) \, dt \big| \le \int_a^b |g(t)| \, dt$.
:::

::: proof
Sia $I = \int_a^b g$. Se $I = 0$ non c'è nulla da dimostrare. Altrimenti sia $w = |I| / I$, un numero con $|w| = 1$. Allora
$$ |I| = w I = \int_a^b w g(t) \, dt = \int_a^b \operatorname{Re} \big( w g(t) \big) \, dt \le \int_a^b |w g(t)| \, dt = \int_a^b |g(t)| \, dt . $$
Il terzo passaggio vale perché $wI$ è reale, quindi la parte immaginaria dell'integrale è $0$.
:::

::: lean lem:cint-modulus-integral
:::

::: theorem thm:cint-estimate (La stima con la lunghezza)
Sia $\gamma$ una curva liscia a tratti e sia $f$ continua su $\gamma^*$ con $|f(z)| \le M$ per ogni $z \in \gamma^*$. Allora
$$ \Big| \int_\gamma f(z) \, dz \Big| \le M \, L(\gamma) . $$ {#eq:cint-estimate}
:::

::: proof
Per il @lem:cint-modulus-integral su ogni tratto,
$$ \Big| \int_\gamma f(z) \, dz \Big| \le \int_a^b |f(\gamma(t))| \, |\gamma'(t)| \, dt \le M \int_a^b |\gamma'(t)| \, dt = M \, L(\gamma) . $$
:::

::: lean thm:cint-estimate
:::

Chiamiamo @eq:cint-estimate la **stima con la lunghezza**. La scelta migliore di $M$ è il massimo di $|f|$ sull'insieme compatto $\gamma^*$, che esiste per il @thm:mcont-extreme-value.

::: example ex:cint-estimate (Una circonferenza grande)
Sia $R > 1$. Sulla circonferenza $|z| = R$ si ha $|z^2 + 1| \ge |z|^2 - 1 = R^2 - 1$. Quindi
$$ \Big| \oint_{C(0, R)} \frac{dz}{z^2 + 1} \Big| \le \frac{2\pi R}{R^2 - 1} \to 0 \qquad (R \to \infty) . $$
Il teorema di deformazione della @sec:cint-homotopy mostra che questo integrale è lo stesso per ogni $R > 1$. Una costante che tende a $0$ è $0$, quindi l'integrale è $0$ per ogni $R > 1$.
:::

## Limiti sotto il segno di integrale

::: proposition prop:cint-uniform-limit (Limiti uniformi)
Sia $\gamma$ una curva liscia a tratti e siano $f_n$ funzioni continue su $\gamma^*$ che convergono uniformemente su $\gamma^*$ a $f$. Allora $\int_\gamma f_n \, dz \to \int_\gamma f \, dz$. Se la serie $\sum_n g_n$ di funzioni continue converge uniformemente su $\gamma^*$, allora $\int_\gamma \sum_n g_n \, dz = \sum_n \int_\gamma g_n \, dz$.
:::

::: proof
Il limite $f$ è continuo per il @thm:nsp-uniform-limit. Sia $M_n = \max_{\gamma^*} |f_n - f|$, che tende a $0$. Per la stima con la lunghezza, $|\int_\gamma f_n \, dz - \int_\gamma f \, dz| \le M_n L(\gamma) \to 0$. Per la serie, applica questo alle somme parziali.
:::

::: lean prop:cint-uniform-limit
:::

::: example ex:cint-coefficients (Coefficienti di una serie di potenze)
Sia $f(z) = \sum_{n \ge 0} a_n z^n$ con raggio di convergenza $R$ e sia $0 < r < R$. La serie converge uniformemente sulla circonferenza $|z| = r$ (@thm:cps-cauchy-hadamard). Per $k \ge 0$ la serie di $f(z)/z^{k+1} = \sum_n a_n z^{n - k - 1}$ converge anch'essa uniformemente su questa circonferenza. Per la @prop:cint-uniform-limit e la @prop:cint-circle-powers, sopravvive solo il termine $n = k$:
$$ a_k = \frac{1}{2\pi i} \oint_{C(0, r)} \frac{f(z)}{z^{k+1}} \, dz . $$ {#eq:cint-coefficients}
:::

Quindi i valori di una serie di potenze su una circonferenza determinano tutti i suoi coefficienti. Il Capitolo 4 estende questa formula dalle serie di potenze a tutte le funzioni olomorfe.

## Calcolo degli integrali su circonferenze

Sulla circonferenza $C(c, r)$ prendi $N$ punti equidistanti $z_k = c + r \omega^k$ con $\omega = e^{2\pi i/N}$ e $k = 0, \dots, N - 1$. Il metodo dei trapezi per la funzione integranda periodica $f(c + re^{it}) \, i r e^{it}$ su $[0, 2\pi]$ dà
$$ T_N = \frac{2\pi i}{N} \sum_{k=0}^{N-1} f(z_k) (z_k - c) . $$ {#eq:cint-trapezoid}

::: algorithm alg:cint-trapezoid (Integrali su circonferenze con il metodo dei trapezi)
1. dato $f$, il centro $c$, il raggio $r$ e il numero $N$ di punti
2. poni $s = 0$
3. per $k = 0, 1, \dots, N - 1$
4. | poni $w = r e^{2\pi i k/N}$ e somma $f(c + w) \, w$ a $s$
5. restituisci $T_N = 2\pi i s / N$
:::

Il programma segue i passi riga per riga.

```go file=examples/N5/contour/contour.go region=circle
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    s += f(c+w) * w
}
return s * complex(0, 2*math.Pi/float64(n))
```

Per $f(z) = (z - c)^m$ la somma @eq:cint-trapezoid è $\frac{2\pi i}{N} r^{m+1} \sum_k \omega^{k(m+1)}$. La somma delle potenze di $\omega^{m+1}$ è $N$ quando $N$ divide $m + 1$ e $0$ altrimenti, come per le radici dell'unità del Capitolo 1. Sia $f(z) = \sum_{m \ge 0} a_m (z - c)^m$ su un disco di raggio $\rho > r$. L'integrale esatto è $0$ e il metodo dà
$$ T_N = 2\pi i \sum_{j \ge 1} a_{jN - 1} \, r^{jN} . $$ {#eq:cint-trapezoid-error}
Se $|a_m| \le K / \rho^m$ per ogni $m$, l'errore è al più $2\pi K \rho \, q^N / (1 - q^N)$ con $q = r/\rho < 1$. Decresce geometricamente con $N$.

Per $f(z) = 1/(z - 2)$ sulla circonferenza unitaria, $a_m = -2^{-m-1}$ e l'@eq:cint-trapezoid-error dà $T_N = -2\pi i / (2^N - 1)$. Gli errori per $N = 10$, $20$ e $40$ sono circa $6.1 \cdot 10^{-3}$, $6.0 \cdot 10^{-6}$ e $5.7 \cdot 10^{-12}$. L'@exr:cint-trapezoid-compute chiede esecuzioni di questo tipo.

::: check chk:cint-contour-integral
1. Calcola $\int_{[0, 1 + i]} z^2 \, dz$ dalla definizione.
2. Maggiora $\big| \int_{[0, 1 + i]} e^{z^2} \, dz \big|$ con la stima con la lunghezza, con $|e^{w}| = e^{\operatorname{Re} w}$.
3. Calcola $\oint_{C(1, 2)} \frac{dz}{(z - 1)^3}$ e $\oint_{C(1, 2)} \frac{3}{z - 1} \, dz$.
:::
