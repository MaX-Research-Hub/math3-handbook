---
title: Integrali su insiemi e cambi di variabile
source: content/N6-measure/05-lebesgue-integral/06-lint-functional.md
source_hash: "c52f1124"
translator: agent
reviewed_by: ""
---

In questa sezione integriamo su una parte dello spazio e trasportiamo un integrale lungo un'applicazione. L'ultimo risultato mostra che una funzione integrabile ha integrale piccolo su ogni insieme di misura piccola.

## Integrali su un insieme

::: definition def:lint-set-integral (Integrale su un insieme)
Sia $A$ un insieme misurabile. Per una funzione misurabile $f \ge 0$, e per una funzione integrabile $f$,
$$ \int_A f \, d\mu = \int_X f \mathbf{1}_A \, d\mu . $$
:::

Per $f \ge 0$ l'applicazione $A \mapsto \int_A f \, d\mu$ è additiva sugli insiemi disgiunti per il @thm:lint-additive, poiché $f \mathbf{1}_{A \cup B} = f \mathbf{1}_A + f \mathbf{1}_B$. Il Capitolo 6 mostra che è una misura. Per una funzione semplice $f$ questa è la misura $\nu$ della @sec:lint-simple. Per una funzione $f$ su $[a, b]$ scriviamo $\int_a^b f(x) \, dx$, come nel @thm:lint-riemann.

## Misure immagine

La misura immagine $T_*\mu$ della @def:mfn-image trasporta la massa di $\mu$ lungo $T$. Per integrare $g$ rispetto a $T_*\mu$, possiamo integrare $g \circ T$ rispetto a $\mu$.

::: proposition prop:lint-translation (Cambio di variabile)
1. Sia $T : X \to Y$ misurabile e $g : Y \to [0, \infty]$ misurabile. Allora $\int_Y g \, d(T_*\mu) = \int_X g \circ T \, d\mu$. Lo stesso vale per ogni $g$ integrabile rispetto a $T_*\mu$, e allora $g \circ T$ è integrabile rispetto a $\mu$.
2. Per $f$ integrabile su $\mathbb{R}^n$ e $y \in \mathbb{R}^n$, $\int f(x + y) \, dx = \int f(x) \, dx$.
3. Per $f$ integrabile su $\mathbb{R}^n$ e $r \ne 0$, $\int f(rx) \, dx = |r|^{-n} \int f(x) \, dx$.
:::

::: proof
1. Per $g = \mathbf{1}_B$ entrambi i membri valgono $\mu(T^{-1}(B)) = T_*\mu(B)$, poiché $\mathbf{1}_B \circ T = \mathbf{1}_{T^{-1}(B)}$. Entrambi i membri sono lineari in $g$ per le funzioni semplici $g \ge 0$ (@prop:lint-well-defined), quindi coincidono per $g$ semplice. Per una funzione misurabile $g \ge 0$ prendi le scale $\varphi_n \uparrow g$ (@thm:mfn-simple-approx). Allora le $\varphi_n \circ T$ sono semplici e crescono verso $g \circ T$, e il @thm:lint-simple-increasing dà lo stesso limite su entrambi i membri. Per una $g$ integrabile si applica il risultato a $|g|$, $g^+$ e $g^-$, notando che $(g \circ T)^+ = g^+ \circ T$.
2. Sia $T(x) = x + y$. Allora $T_*m(E) = m(E - y) = m(E)$ per la @prop:omeas-dilation, quindi $T_*m = m$. Il punto 1 dà $\int f \circ T \, dm = \int f \, d(T_*m) = \int f \, dm$.
3. Sia $T(x) = rx$. Allora $T_*m(E) = m(r^{-1}E) = |r|^{-n} m(E)$, quindi $T_*m = |r|^{-n} m$. Per una costante $c > 0$ vale $\int f \, d(cm) = c \int f \, dm$, prima per le indicatrici, poi per le funzioni semplici, infine con le scale a gradini. Il punto 1 completa la dimostrazione.
:::

Per esempio, $\int_0^1 \sqrt{2x} \, dx = \frac12 \int_0^2 \sqrt{u} \, du$ per il punto 3 con $r = 2$ e $f = \sqrt{u} \, \mathbf{1}_{[0, 2]}(u)$. Entrambi i membri valgono $\frac{\sqrt{2}\cdot 2}{3}$. In probabilità, il punto 1 è la regola $\mathbb{E}[g(X)] = \int g \, d\mu_X$ per una variabile casuale $X$ con legge $\mu_X$.

## Continuità assoluta

Una funzione integrabile può essere grande, ma solo su un insieme di misura piccola. La @fig:lint-absolute-continuity lo mostra per $f(x) = x^{-1/2}$ su $(0, 1]$, che non è limitata. Il suo integrale su $(0, \delta)$ è
$$ \int_0^\delta x^{-1/2} \, dx = 2 \sqrt{\delta} , $$
che tende a $0$ con $\delta$. Lo stesso vale per ogni funzione integrabile.

::: figure fig:lint-absolute-continuity {fig=n6-lint-absolute-continuity width=0.8}
La funzione $x^{-1/2}$, disegnata su $(0, 0.2]$ e troncata all'altezza $8$, con l'area su $(0, \delta)$ in ombra per $\delta = 0.04$ e $\delta = 0.01$. La funzione non è limitata vicino a $0$, ma le aree valgono $0.4$ e $0.2$, e tendono a $0$ con $\delta$.
:::

::: theorem thm:lint-absolute-continuity (Continuità assoluta dell'integrale)
Sia $f$ integrabile. Per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $\int_A |f| \, d\mu < \varepsilon$ per ogni insieme misurabile $A$ con $\mu(A) < \delta$.
:::

::: proof
Per la @def:lint-nonnegative esiste una funzione semplice $\varphi$ con $0 \le \varphi \le |f|$ e $\int \varphi \, d\mu > \int |f| \, d\mu - \varepsilon/2$. Allora $\int (|f| - \varphi) \, d\mu < \varepsilon/2$, poiché $\int |f| = \int (|f| - \varphi) + \int \varphi$ per il @thm:lint-additive. Una funzione semplice assume un numero finito di valori, quindi $\varphi \le M$ per un opportuno $M > 0$. Sia $\delta = \varepsilon / (2M)$. Se $\mu(A) < \delta$, allora
$$ \int_A |f| \, d\mu = \int_A (|f| - \varphi) \, d\mu + \int_A \varphi \, d\mu < \frac{\varepsilon}{2} + M \mu(A) < \varepsilon . $$
:::

Questa proprietà è la **continuità assoluta dell'integrale**. La dimostrazione scompone $|f|$ in una parte limitata e una parte con integrale piccolo. Ne segue subito che $F(x) = \int_a^x f(t) \, dt$ è continua per $f$ integrabile, poiché $|F(y) - F(x)| \le \int_x^y |f| \, dt$ e $m([x, y]) = y - x$.

::: check chk:lint-functional
1. Calcola $\int_{\mathbb{R}} e^{-|x - 5|} \, dx$ a partire da $\int_{\mathbb{R}} e^{-|x|} \, dx = 2$.
2. Sia $T(x) = x^2$ su $[0, 1]$ con la misura di Lebesgue. Quanto vale $\int_{[0, 1]} y \, d(T_*m)(y)$?
3. Determina $\delta$ nel @thm:lint-absolute-continuity per $f = x^{-1/2}$ su $(0, 1]$ e $\varepsilon = 0.1$.
:::
