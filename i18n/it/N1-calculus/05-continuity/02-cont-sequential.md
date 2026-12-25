---
title: Il criterio sequenziale
source: content/N1-calculus/05-continuity/02-cont-sequential.md
source_hash: "f25bcd92"
translator: agent
reviewed_by: ""
---

Torna alla funzione $H$ dell'@ex:cont-no-limit, con $H(x) = 0$ per $x < 0$ e $H(x) = 1$ per $x \ge 0$. Avvicinati a 0 lungo la successione $x_n = -1/n$: i valori $H(x_n)$ sono $0, 0, 0, \dots$, con limite 0. Avvicinati a 0 lungo $y_n = 1/n$: i valori sono $1, 1, 1, \dots$, con limite 1. Due cammini verso lo stesso punto danno due limiti diversi, e questa è una breve dimostrazione che $H$ non ha limite in 0.

Questo ragionamento funziona in generale. Il limite di una funzione è un enunciato su tutti i punti vicini ad $a$ insieme. Il limite di una successione è un enunciato su un singolo cammino verso $a$. La funzione ha limite $L$ esattamente quando ogni cammino dà $L$.

::: theorem thm:sequential-criterion (Criterio sequenziale)
Sia $f : D \to \mathbb{R}$ e sia $a$ come nella @def:function-limit. Allora $\lim_{x \to a} f(x) = L$ se e solo se $f(x_n) \to L$ per ogni successione $(x_n)$ di punti di $D$ con $x_n \ne a$ per ogni $n$ e $x_n \to a$.
:::

::: proof
Supponiamo prima che $\lim_{x \to a} f(x) = L$ e sia $(x_n)$ una successione in $D$ con $x_n \ne a$ e $x_n \to a$. Sia $\varepsilon > 0$. Il limite di $f$ fornisce un $\delta > 0$ tale che $|f(x) - L| < \varepsilon$ quando $x \in D$ e $0 < |x - a| < \delta$. Poiché $x_n \to a$, esiste un $N$ tale che $|x_n - a| < \delta$ per $n \ge N$, e $x_n \ne a$ dà $0 < |x_n - a|$. Quindi $|f(x_n) - L| < \varepsilon$ per $n \ge N$, e $f(x_n) \to L$.

Per l'altra implicazione dimostriamo la contronominale. Supponiamo che $f(x)$ non tenda a $L$ per $x \to a$. Allora la definizione non è soddisfatta per un certo $\varepsilon > 0$: per questo $\varepsilon$ nessun $\delta$ funziona. In particolare $\delta = 1/n$ non funziona, per ogni $n \ge 1$. Quindi esiste un punto $x_n \in D$ con
$$ 0 < |x_n - a| < \frac1n \quad\text{e}\quad |f(x_n) - L| \ge \varepsilon . $$
La successione $(x_n)$ sta in $D$, ha $x_n \ne a$ e tende ad $a$, per il teorema del confronto (@thm:squeeze). Ma $f(x_n)$ resta ad almeno $\varepsilon$ da $L$, quindi $f(x_n)$ non tende a $L$.
:::

::: lean thm:sequential-criterion
:::

La prima metà della dimostrazione è una verifica diretta. La seconda metà richiede un $x_n$ per ogni $n$ e sceglie un elemento da ognuno degli insiemi non vuoti di una famiglia infinita; è la scelta numerabile del Capitolo 10 di F1. Il teorema si usa in due modi, uno per ciascuna implicazione.

::: corollary cor:cont-no-limit-test (Un criterio per dimostrare che il limite non esiste)
Se esistono due successioni $(x_n)$ e $(y_n)$ in $D$, con tutti i termini diversi da $a$ ed entrambe tendenti ad $a$, tali che $f(x_n)$ e $f(y_n)$ convergono a limiti diversi, allora $\lim_{x \to a} f(x)$ non esiste. Lo stesso vale se esiste una sola successione di questo tipo per cui $f(x_n)$ non converge.
:::

::: proof
Se $\lim_{x \to a} f(x) = L$, allora il @thm:sequential-criterion dà $f(x_n) \to L$ e $f(y_n) \to L$, e il limite di una successione è unico (@thm:limit-unique).
:::

::: example ex:cont-sequential-no-limit (Funzioni senza limite)
1. Sia $g(x) = 1/x$ per $x \ne 0$. La successione $x_n = 1/n$ tende a 0 e $g(x_n) = n$ non converge. Quindi $g$ non ha limite in 0.
2. La funzione di Dirichlet è $D(x) = 1$ per $x$ razionale e $D(x) = 0$ per $x$ irrazionale. Sia $a$ un numero qualsiasi. Per la densità dei razionali (@thm:reals-rationals-dense) esiste un razionale $x_n$ con $a < x_n < a + 1/n$. Allo stesso modo esiste un irrazionale $y_n$ con $a < y_n < a + 1/n$: prendi un razionale $q \ne 0$ con $a/\sqrt2 < q < (a + 1/n)/\sqrt2$ e poni $y_n = q\sqrt2$, che è irrazionale perché $\sqrt2$ lo è. Allora $D(x_n) = 1$ e $D(y_n) = 0$ per ogni $n$, quindi $D$ non ha limite in alcun punto.
3. (Usa $\sin$; il Capitolo 16 la definisce.) Sia $s(x) = \sin(1/x)$ per $x \ne 0$. Lungo $x_n = 1/(2\pi n + \pi/2)$ i valori sono $\sin(2\pi n + \pi/2) = 1$, e lungo $y_n = 1/(2\pi n)$ sono $0$. Quindi $s$ non ha limite in 0. La @fig:cont-failures (c) mostra il grafico.
:::

L'altra implicazione trasforma i teoremi sulle successioni in teoremi sulle funzioni. Ogni risultato del Capitolo 2 sui limiti di successioni ne dà uno sui limiti di funzioni, sempre con la stessa dimostrazione. Prendi una successione $x_n \to a$, applica a $f(x_n)$ il risultato sulle successioni e usa il @thm:sequential-criterion. La prossima sezione lo fa per somme, prodotti e quozienti.

::: remark rem:cont-sequential-variants (Altri tipi di limite)
La stessa dimostrazione fornisce un criterio sequenziale per gli altri limiti della @sec:cont-function-limits. Per un limite da destra, usa successioni con $x_n > a$. Per un limite all'infinito, usa successioni con $x_n \to \infty$; nella seconda metà della dimostrazione si sceglie $x_n > n$ al posto di $|x_n - a| < 1/n$. Per $\lim_{x \to a} f(x) = \infty$, la conclusione diventa $f(x_n) \to \infty$ (@def:tends-to-infinity).
:::

::: pitfall pit:cont-one-sequence
Una sola successione non basta per dimostrare l'esistenza di un limite. Lungo $x_n = 1/n$ la funzione di Dirichlet ha $D(x_n) = 1$ per ogni $n$, quindi $D(x_n) \to 1$, ma $D$ non ha limite in 0. Il criterio richiede ogni successione che tende ad $a$. Un computer che valuta $f$ in $a + 10^{-k}$ per $k = 1, 2, 3, \dots$ prova una sola successione: la sua tabella è un indizio a favore di un limite, mai una dimostrazione.
:::

::: check chk:cont-sequential
1. Usa due successioni per mostrare che $\lim_{x \to 0} \dfrac{|x|}{x}$ non esiste.
2. La funzione $f(x) = x^2$ ha limite 9 in 3. Che cosa afferma il @thm:sequential-criterion per $f(3 + (-1)^n/n)$?
3. Nel teorema, perché si chiede $x_n \ne a$? Quale parte della @def:function-limit viene usata?
:::
