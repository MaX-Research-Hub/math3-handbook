---
title: Esercizi
source: content/N3-real-analysis/10-arzela-ascoli/exercises.md
source_hash: "909f211b"
translator: agent
reviewed_by: ""
---

::: exercise exr:asc-equicontinuous-or-not {level=1}
Decidi per quali punti ogni famiglia è equicontinua e se è uniformemente equicontinua.

1. Le funzioni $f_n(x) = x^n$ su $[0, \tfrac12]$ per $n \ge 1$.
2. Le funzioni $f_n(x) = \sin(nx)$ su $[0, \pi]$ per $n \ge 1$. Usa i valori di $f_n$ in $x$, $x \pm \frac{\pi}{2n}$ e $x \pm \frac{\pi}{n}$.
3. Le funzioni $f_n(x) = \arctan(nx)$ su $\mathbb{R}$ per $n \ge 1$.
:::

::: exercise exr:asc-lipschitz-bound {level=1}
1. Dimostra che le funzioni $f_c(x) = \sqrt{x + c}$ su $[0, \infty)$ per $c \ge 1$ hanno una costante di Lipschitz comune e trova la minore.
2. Dimostra che $|\sqrt{u} - \sqrt{v}| \le \sqrt{|u - v|}$ per $u, v \ge 0$. Deduci che le funzioni $\sqrt{x + c}$ su $[0, 1]$ per $c > 0$ formano una famiglia uniformemente equicontinua, benché non abbiano una costante di Lipschitz comune.
3. Trova una costante di Lipschitz per tutti i polinomi $p(x) = \sum_{k = 0}^{d} a_k x^k$ su $[0, 1]$ con $|a_k| \le 1$.
:::

::: exercise exr:asc-sin-nx {level=1}
1. Dimostra che $\int_0^{2\pi} (\sin nx - \sin mx)^2 \, dx = 2\pi$ per interi $n \ne m$ con $n, m \ge 1$.
2. Deduci che $\lVert \sin nx - \sin mx \rVert_\infty \ge 1$ su $[0, 2\pi]$ per $n \ne m$, e che nessuna sottosuccessione di $(\sin nx)$ converge uniformemente.
3. Dimostra che l'insieme $\{ \sin nx : n \ge 1 \}$ è chiuso e limitato in $C[0, 2\pi]$, ma non compatto.
:::

::: exercise exr:asc-convergent-equicontinuous {level=2}
1. Sia $K$ uno spazio metrico compatto e sia $f_n \to f$ uniformemente in $C(K)$. Dimostra direttamente che $\{ f_n : n \ge 1 \}$ è uniformemente equicontinua. Prendi $N$ tale che $\lVert f_n - f \rVert_\infty < \varepsilon/3$ per $n \ge N$, e tratta separatamente $f_1, \dots, f_{N-1}$ e $f$.
2. Dai una seconda dimostrazione con il @thm:asc-arzela-ascoli, usando l'insieme $\{ f \} \cup \{ f_n : n \ge 1 \}$.
3. Dimostra che le funzioni $f_n(x) = \max(0, 1 - n|x - \tfrac1n|)$ su $[0, 1]$ convergono a $0$ in ogni punto ma non uniformemente, e non sono equicontinue in $0$.
:::

::: exercise exr:asc-unit-ball {level=2}
Sia $B$ la palla unitaria chiusa di $C[0, 1]$.

1. Sia $f_n$ la tenda di altezza $1$ su $[\frac{1}{n+1}, \frac1n]$, nulla fuori da questo intervallo. Dimostra che $\lVert f_n - f_m \rVert_\infty = 1$ per $n \ne m$. Concludi che $B$ non è compatta.
2. Dimostra che $B$ non è equicontinua in $0$, e trova i punti in cui è equicontinua.
3. Dimostra che l'insieme delle $f \in B$ con $f(0) = 0$ e $|f(x) - f(y)| \le |x - y|$ è compatto.
:::

::: exercise exr:asc-sqrt-solutions {level=2}
Sia $y \colon \mathbb{R} \to \mathbb{R}$ una soluzione di $y' = \sqrt{|y|}$ con $y(0) = 0$.

1. Dimostra che $y(s) \le y(t)$ per $s \le t$, e che l'insieme $Z = \{ t : y(t) = 0 \}$ è un intervallo chiuso che contiene $0$.
2. Su un intervallo dove $y > 0$, dimostra che $(2\sqrt{y})' = 1$. Su un intervallo dove $y < 0$, dimostra che $(2\sqrt{-y})' = -1$.
3. Deduci che $y$ è una delle funzioni dell'@eq:asc-sqrt-solutions, dove sono ammessi anche $c_1 = -\infty$ e $c_2 = +\infty$.
:::

::: exercise exr:asc-euler-compute {level=2 compute=true}
Usa il pacchetto `examples/N3/peano` o un tuo programma.

1. Per $y' = \sqrt{|y|}$ su $[0, 2]$ con $y(0) = 10^{-k}$ e $k = 2, 4, 6, 8, 10, 12$, calcola i poligoni di Eulero con $m = 10 \cdot 2^l$ passi per $l = 0, 4, 11$. Confronta i valori finali con il valore finale $(1 + 10^{-k/2})^2$ della soluzione.
2. Per un $m$ fissato, i valori finali diminuiscono al crescere di $k$. Spiega questo fenomeno in base ai primi passi del poligono.
3. Quale soluzione di $y' = \sqrt{|y|}$, $y(0) = 0$ è il limite delle soluzioni con $y(0) = 10^{-k}$ per $k \to \infty$?
:::

::: exercise exr:asc-pointwise-uniform {level=2}
Sia $K$ uno spazio metrico compatto e sia $(f_n)$ una successione equicontinua in $C(K)$.

1. Supponi che $f_n \to f$ in ogni punto di $K$. Dimostra direttamente dalla definizione che $f$ è continua.
2. Dimostra che l'ipotesi di equicontinuità nel @lem:asc-dense-convergence non si può eliminare, con le tende dell'@exr:asc-convergent-equicontinuous.
3. Dimostra che le funzioni $f_n(x) = \arctan(x - n)$ su $\mathbb{R}$ formano una successione uniformemente equicontinua che converge in ogni punto, ma non uniformemente su $\mathbb{R}$.
4. Supponi che $(f_n)$ sia limitata in ogni punto e che ogni sottosuccessione uniformemente convergente abbia lo stesso limite $f$. Dimostra che $f_n \to f$ uniformemente su $K$.
:::

::: exercise exr:asc-lean {level=2 lean=true}
In Lean con Mathlib, la famiglia $F \colon \iota \to (\beta \to \alpha)$ è uniformemente equicontinua quando vale `UniformEquicontinuous F`.

1. Enuncia e dimostra che una famiglia di funzioni $\mathbb{R} \to \mathbb{R}$ con una costante di Lipschitz $K$ è uniformemente equicontinua. Usa `LipschitzWith.uniformEquicontinuous`.
2. Applicalo alla famiglia costante $n \mapsto \sin$, con `Real.lipschitzWith_sin`.
3. Trova l'enunciato di `BoundedContinuousFunction.arzela_ascoli` e confrontane le ipotesi con quelle del @thm:asc-arzela-ascoli.
:::

::: lean exr:asc-lean
:::

::: exercise exr:asc-total-boundedness {level=3}
Questo esercizio dà una seconda dimostrazione del fatto che un insieme limitato ed equicontinuo $A \subseteq C(K)$ è totalmente limitato. Sia $|f| \le C$ per $f \in A$, e sia $\varepsilon > 0$.

1. Prendi $\delta$ dal @thm:asc-uniform-equicontinuity per $\varepsilon$, e una $\delta$-rete finita $\{ d_1, \dots, d_p \}$ di $K$. Per ogni $f \in A$ assegna gli interi $j_i = \lfloor f(d_i)/\varepsilon \rfloor$. Dimostra che si presenta solo un numero finito di elenchi $(j_1, \dots, j_p)$.
2. Dimostra che due funzioni di $A$ con lo stesso elenco hanno distanza minore di $3\varepsilon$.
3. Concludi che $A$ è totalmente limitato e che è relativamente compatto.
:::

::: exercise exr:asc-tonelli {level=3}
Siano $f$, $R$, $M$ e $h$ come nel @thm:asc-peano. Per $m \ge 1$ poni $\tau = h/m$ e definisci $y_m$ su $J = [a, a + h]$ ponendo $y_m(t) = y_0$ per $t \le a + \tau$ e
$$ y_m(t) = y_0 + \int_a^{t - \tau} f(s, y_m(s)) \, ds \qquad (a + \tau \le t \le a + h) . $$

1. Dimostra che questo definisce $y_m$ passo per passo sugli intervalli $[a + j\tau, a + (j + 1)\tau]$, con $|y_m(t) - y_0| \le M (t - a)$ e pendenze al più $M$.
2. Dimostra che una sottosuccessione di $(y_m)$ converge uniformemente su $J$ a una soluzione di $y' = f(t, y)$, $y(a) = y_0$.
3. Dimostra che per $y' = \sqrt{|y|}$, $y(0) = 0$ ogni $y_m$ è $0$. Quale soluzione è il limite?
:::

::: exercise exr:asc-volterra-compact {level=3}
Sia $(Vf)(x) = \int_0^x f(t) \, dt$ su $C[0, 1]$.

1. Dimostra che $V$ manda la palla unitaria chiusa in un insieme di funzioni con costante di Lipschitz $1$ e valore $0$ in $0$. Concludi che $V$ è compatto.
2. Dimostra che $\lVert V^n \rVert = 1/n!$.
3. Dimostra che $V$ non ha rango finito e che $V$ è limite nella norma operatore di operatori di rango finito. Suggerimento: sia $L_m g$ la spezzata che coincide con $g$ nei punti $j/m$ e confronta $L_m V$ con $V$.
:::

::: exercise exr:asc-lp-compact {level=3}
Sia $1 \le p < \infty$.

1. Sia $A \subseteq \ell^p$ limitato e supponi che per ogni $\varepsilon > 0$ esista un $N$ tale che $\sum_{n > N} |x_n|^p < \varepsilon^p$ per ogni $x \in A$. Dimostra che $A$ è totalmente limitato. Concludi che $A$ è relativamente compatto.
2. Dimostra il viceversa: un insieme relativamente compatto $A \subseteq \ell^p$ ha questa proprietà.
3. Decidi se l'insieme delle $x \in \ell^2$ con $\sum_n n x_n^2 \le 1$ è compatto in $\ell^2$.
:::

::: exercise exr:asc-no-inverse {level=3}
Sia $T$ l'operatore integrale su $C[0, 1]$ con nucleo $k(x, y) = \min(x, y) - xy$, come nella @fig:asc-integral-operator.

1. Dimostra che $u = Tf$ è due volte derivabile con $-u'' = f$ e $u(0) = u(1) = 0$. Deduci che $T$ è iniettiva.
2. Calcola $T f_n$ per $f_n(x) = \sin(n \pi x)$.
3. Sia $g = Tf$. Trova funzioni $g_n = T(f + f_n)$ con $\lVert g_n - g \rVert_\infty \to 0$ mentre $\lVert (f + f_n) - f \rVert_\infty = 1$. Spiega perché nessuna applicazione limitata $g \mapsto f$ risolve $Tf = g$ sull'immagine di $T$.
:::

::: exercise exr:asc-peano-rn {level=4 source=teschl2012}
Sia $f \colon R \to \mathbb{R}^n$ continua su $R = [a, a + \alpha] \times \overline{B}(y_0, r)$, dove $\overline{B}(y_0, r)$ è la palla chiusa di $\mathbb{R}^n$, e sia $|f| \le M$ su $R$.

1. Definisci i poligoni di Eulero come nell'@eq:asc-euler-step con valori in $\mathbb{R}^n$, e dimostra che restano nella palla per $t \le a + h$ con $h = \min(\alpha, r/M)$.
2. Dimostra che il problema $y' = f(t, y)$, $y(a) = y_0$ ha una soluzione su $[a, a + h]$. Usa il @thm:asc-arzela-ascoli con valori in $\mathbb{R}^n$.
3. Supponi che $f$ sia continua e limitata su $[a, b] \times \mathbb{R}^n$. Dimostra che esiste una soluzione su tutto $[a, b]$.
:::

::: exercise exr:asc-compact-range {level=4 source=dieudonne1960}
Siano $X$ e $Y$ spazi metrici compatti e sia $C(X, Y)$ l'insieme delle applicazioni continue $X \to Y$ con la distanza $d(f, g) = \max_x d_Y(f(x), g(x))$.

1. Dimostra che $C(X, Y)$ è uno spazio metrico completo.
2. Dimostra che un insieme $A \subseteq C(X, Y)$ è relativamente compatto esattamente quando è equicontinuo. Adatta il ragionamento diagonale: una successione nello spazio compatto $Y$ ha una sottosuccessione convergente.
3. Dimostra che l'insieme delle applicazioni $f \colon [0, 1] \to [0, 1]$ con $|f(x) - f(y)| \le |x - y|$ è compatto e che una funzione continua su questo insieme ha un valore massimo.
:::
