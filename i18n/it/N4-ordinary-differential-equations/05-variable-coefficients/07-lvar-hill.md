---
title: L'equazione di Hill
source: content/N4-ordinary-differential-equations/05-variable-coefficients/07-lvar-hill.md
source_hash: "39558bf9"
translator: agent
reviewed_by: ""
---

Per un oscillatore la cui rigidità varia periodicamente, la teoria generale della @sec:lvar-floquet si riduce a un singolo numero. Questa sezione mostra che la traccia della matrice di monodromia determina la stabilità, e la calcola per l'equazione di Mathieu su una griglia di parametri.

## Decide la traccia

Un'equazione
$$ y'' + Q(t) y = 0 $$ {#eq:lvar-hill}
con una funzione continua $Q$ di periodo $T$ è un'**equazione di Hill**. Come sistema per $(y, y')$ ha la matrice $A(t) = \begin{bmatrix} 0 & 1 \\ -Q(t) & 0 \end{bmatrix}$, con traccia $0$. Siano $y_1$, $y_2$ le soluzioni con $(y_1, y_1')(0) = (1, 0)$ e $(y_2, y_2')(0) = (0, 1)$. Allora
$$ M = \begin{bmatrix} y_1(T) & y_2(T) \\ y_1'(T) & y_2'(T) \end{bmatrix} , \qquad \det M = 1 $$
per l'@eq:lvar-det-m, e i moltiplicatori sono le radici di $\rho^2 - \Delta \rho + 1 = 0$, dove
$$ \Delta = \operatorname{tr} M = y_1(T) + y_2'(T) . $$ {#eq:lvar-discriminant}

::: theorem thm:lvar-hill (Stabilità dell'equazione di Hill)
Sia $\Delta$ la traccia @eq:lvar-discriminant per l'@eq:lvar-hill.

1. Se $|\Delta| < 2$, allora tutte le soluzioni sono limitate su $\mathbb{R}$.
2. Se $|\Delta| > 2$, allora esiste una soluzione con $|y(t)| + |y'(t)| \to \infty$ per $t \to \infty$.
3. Se $\Delta = 2$, esiste una soluzione non nulla di periodo $T$. Se $\Delta = -2$, esiste una soluzione non nulla di periodo $2T$.
:::

::: proof
Per $|\Delta| < 2$ le radici di $\rho^2 - \Delta\rho + 1$ sono due numeri complessi coniugati $\rho$, $\bar\rho$ con $\rho \ne \bar\rho$ e $|\rho|^2 = \rho\bar\rho = 1$. Sono distinte, quindi $M$ è diagonalizzabile su $\mathbb{C}$, $M = S \operatorname{diag}(\rho, \bar\rho) S^{-1}$, e $M^k = S \operatorname{diag}(\rho^k, \bar\rho^k) S^{-1}$ è limitata per tutti gli interi $k$, positivi e negativi. Poiché $\mathbf{x}(kT + \tau) = \Phi(\tau) M^k \mathbf{x}(0)$ per $0 \le \tau < T$, ogni soluzione è limitata su $\mathbb{R}$.

Per $|\Delta| > 2$ le radici sono reali, con prodotto $1$, quindi una di esse ha $|\rho| > 1$. Il punto 3 della @prop:lvar-multiplier-stability fornisce la soluzione.

Per $\Delta = \pm 2$ il polinomio è $(\rho \mp 1)^2$, quindi $\pm 1$ è un moltiplicatore, e la @prop:lvar-floquet-solution fornisce la soluzione periodica.
:::

Nel caso 2 l'altro moltiplicatore è $1/\rho$, quindi esiste anche una soluzione che tende a $0$, e ogni soluzione che non è un multiplo di questa è illimitata. Nel caso 3 tutte le soluzioni sono limitate quando $M = \pm I$, mentre altrimenti $M$ è un blocco di Jordan e alcune soluzioni crescono linearmente. La stabilità cambia quindi solo dove $\Delta = \pm 2$, e lì l'equazione ha una soluzione di periodo $T$ o $2T$.

::: example ex:lvar-hill-constant (Un coefficiente costante)
Per $Q = \omega^2$ con $\omega > 0$ si ha $y_1 = \cos \omega t$, $y_2 = \frac1\omega \sin \omega t$ e $\Delta = 2\cos \omega T$. Quindi $|\Delta| < 2$ tranne quando $\omega T$ è un multiplo di $\pi$. Lì $M = \pm I$, e tutte le soluzioni hanno periodo $T$ o $2T$. Per $Q = -\omega^2 < 0$, $\Delta = 2 \cosh \omega T > 2$, e $e^{\omega t}$ cresce.
:::

## L'equazione di Mathieu

L'equazione
$$ y'' + (a - 2q \cos 2t) \, y = 0 $$ {#eq:lvar-mathieu}
con parametri reali $a$ e $q$ è l'**equazione di Mathieu**. È un'equazione di Hill con periodo $\pi$. Per $q = 0$ si riduce al caso dell'@ex:lvar-hill-constant con $\omega = \sqrt{a}$ e $T = \pi$, quindi $\Delta = 2\cos(\pi\sqrt{a})$ per $a > 0$. Si ha $|\Delta| < 2$ tranne nei punti $a = k^2$, $k = 0, 1, 2, \dots$, e $\Delta > 2$ per $a < 0$.

Per $q \ne 0$ non esiste una formula per $\Delta$, quindi lo calcoliamo. La funzione `HillTrace` del pacchetto `floquet` calcola $\Delta$ con l'@alg:lvar-monodromy per il sistema dell'@eq:lvar-hill, e `MathieuChart` lo valuta su una griglia.

::: algorithm alg:lvar-mathieu-chart (Il diagramma di stabilità dell'equazione di Mathieu)
1. ingressi: una griglia di punti $(a_i, q_j)$ e il numero $N$ di passi
2. per ogni punto: calcola $\Delta(a_i, q_j)$ con l'@alg:lvar-monodromy con $T = \pi$ e $N$ passi
3. segna il punto come stabile se $|\Delta| < 2$ e come instabile altrimenti
4. restituisci i segni
:::

```go file=examples/N4/floquet/floquet.go region=chart
chart := make([][]bool, nq)
for j := range chart {
    chart[j] = make([]bool, na)
    q := float64(j) * dq
    for i := range chart[j] {
        a := a0 + float64(i)*da
        tr := HillTrace(func(t float64) float64 { return a - 2*q*math.Cos(2*t) }, math.Pi, steps)
        chart[j][i] = math.Abs(tr) < 2
    }
}
return chart
```

La @fig:lvar-mathieu-chart mostra il risultato. L'insieme instabile è formato da lingue che partono dai punti $a = k^2$ dell'asse $q = 0$ e si allargano quando $q$ cresce. I test del pacchetto verificano il diagramma in sei punti con le tracce ottenute da un calcolo separato.

::: figure fig:lvar-mathieu-chart {fig=n4-lvar-mathieu-chart width=0.85}
Il diagramma di stabilità dell'equazione di Mathieu $y'' + (a - 2q\cos 2t)y = 0$ per $-1 \le a \le 10$ e $0 \le q \le 4$, ottenuto dal segno di $|\Delta| - 2$ su una griglia di $441 \times 161$ punti. Le regioni colorate sono instabili: $|\Delta| > 2$. Le lingue partono da $a = 0, 1, 4, 9$, dove la frequenza naturale $\sqrt{a}$ è $0, 1, 2, 3$. I punti segnano i parametri della @fig:lvar-opening e della @fig:lvar-pumped.
:::

## Risonanza parametrica

La lingua in $a = 1$ è la più larga. Lì la frequenza naturale dell'oscillatore è $1$, e il coefficiente oscilla con frequenza $2$, il doppio della frequenza naturale. Un'altalena funziona così: chi ci sta sopra alza e abbassa il proprio centro di massa due volte per ogni oscillazione completa, e così cambia la rigidità dell'oscillatore con frequenza doppia. Per $a = 1$ e $q = 0.1$ la traccia calcolata è $\Delta = -2.0247$, quindi i moltiplicatori sono $-1.170$ e $-0.855$. La soluzione crescente ha esponente $\operatorname{Re} \mu = \frac1\pi \ln 1.170 = 0.050$, vicino a $q/2$. La sua ampiezza cresce come $e^{0.05t}$, come nella @fig:lvar-opening. La crescita dovuta alla variazione periodica di un parametro, e non a una forza esterna, si chiama *risonanza parametrica*.

Il diagramma mostra anche l'effetto opposto. Per $a < 0$ e $q = 0$ l'equazione è $y'' = |a| y$, un equilibrio instabile. Ma per $|a|$ piccolo esiste una regione stabile con $q > 0$: il punto $(a, q) = (-0.1, 0.5)$ ha $\Delta = 1.762$. Un pendolo tenuto capovolto è un sistema di questo tipo. Supponiamo che il perno si muova su e giù come $d \cos \nu t$. Nel sistema di riferimento del perno, la gravità diventa $g - d\nu^2 \cos \nu t$, e l'angolo $\varphi$ dalla verticale verso l'alto soddisfa, al primo ordine,
$$ \varphi'' = \frac{g - d\nu^2 \cos \nu t}{\ell} \, \varphi . $$
Con il nuovo tempo $s = \nu t/2$ questa è l'equazione di Mathieu con $a = -4g/(\ell\nu^2)$ e $q = -2d/\ell$. Il segno di $q$ non conta, poiché la traslazione $s \mapsto s + \pi/2$ lo cambia. Quindi $a = -0.1$, $|q| = 0.5$ significa $d = \ell/4$ e $\nu^2 = 40 g/\ell$. Una vibrazione abbastanza rapida del perno rende stabile la posizione verticale, come mostra la @fig:lvar-pumped.

::: figure fig:lvar-pumped {fig=n4-lvar-pumped width=0.8}
Due soluzioni dell'equazione di Mathieu con $y(0) = 1$ e $y'(0) = 0$ su $[0, 6\pi]$. Linea continua: $a = -0.1$, $q = 0.5$, con $\Delta = 1.762$, una soluzione limitata che oscilla con due scale di tempo. Linea tratteggiata: $a = -0.1$, $q = 0.4$, con $\Delta = 2.232$ e moltiplicatore $1.611$, una soluzione che raggiunge $10.3$ vicino a $t = 5.5\pi$. Una vibrazione più debole del perno non stabilizza il pendolo invertito.
:::

::: check chk:lvar-hill
1. Trova $\Delta$ per $y'' + 4y = 0$ con periodo $T = \pi$, e descrivi le soluzioni.
2. Un'equazione di Hill ha $\Delta = 3$. Trova i moltiplicatori e le parti reali degli esponenti.
3. Perché i moltiplicatori di un'equazione di Hill non sono mai $2$ e $3$?
:::
