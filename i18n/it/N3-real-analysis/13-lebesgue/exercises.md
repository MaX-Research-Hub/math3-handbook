---
title: Esercizi
source: content/N3-real-analysis/13-lebesgue/exercises.md
source_hash: "14a30553"
translator: agent
reviewed_by: ""
---

::: exercise exr:leb-covers {level=1}
1. Copri l'insieme $\{0, \frac12, 1\}$ con intervalli aperti di lunghezza totale minore di $0.01$.
2. Sia $A$ l'insieme dei numeri $k / 2^n$ in $[0, 1]$, per $n \ge 0$ e $0 \le k \le 2^n$. Elenca $A$ come successione e coprilo con intervalli aperti di lunghezza totale minore di $\varepsilon$.
3. Dimostra che l'insieme delle radici reali di tutti i polinomi a coefficienti interi ha misura nulla. Usa il fatto che questo insieme è numerabile.
:::

::: exercise exr:leb-oscillations-practice {level=1}
Trova l'oscillazione $\omega_f(x)$ in ogni punto $x$.

1. $f(x) = \lfloor x \rfloor$ su $[0, 3]$.
2. $f(x) = x \sin(1/x)$ su $[-1, 1]$, con $f(0) = 0$.
3. $f(x) = x$ per $x$ razionale e $f(x) = 0$ per $x$ irrazionale, su $[-1, 1]$.
4. $f(x) = x$ per $x$ razionale e $f(x) = 1 - x$ per $x$ irrazionale, su $[0, 1]$.
:::

::: exercise exr:leb-integrable-or-not {level=1}
Usa il @thm:leb-criterion per stabilire quali di queste funzioni sono integrabili secondo Riemann su $[0, 1]$.

1. La funzione del punto 3 dell'@exr:leb-oscillations-practice.
2. $f(x) = 1$ se $\sin(1/x) > 0$ e $f(x) = 0$ altrimenti, con $f(0) = 0$.
3. La funzione indicatrice dell'insieme di Cantor.
4. La funzione indicatrice dell'insieme di Cantor grasso.
5. $f(p/q) = 1/q$ per una frazione $p/q$ ridotta ai minimi termini, e $f(x) = 1$ per $x$ irrazionale.
:::

::: exercise exr:leb-interval-kinds {level=2}
1. Supponi che per ogni $\varepsilon > 0$ un insieme $A$ possa essere coperto da una quantità numerabile di intervalli chiusi di lunghezza totale minore di $\varepsilon$. Dimostra che $A$ ha misura nulla.
2. Dimostra lo stesso per gli intervalli semiaperti $[c, d)$.
3. Dimostra che nella @def:leb-measure-zero si possono richiedere intervalli della forma $(k 2^{-n}, (k + 1) 2^{-n})$ con $k$ e $n$ interi, se ogni punto di $A$ può appartenere alla chiusura dell'unione invece che all'unione.
:::

::: exercise exr:leb-digit-seven {level=2}
Sia $A$ l'insieme dei numeri in $[0, 1]$ che hanno uno sviluppo decimale senza la cifra $7$.

1. Dimostra che $A$ è contenuto nell'unione di $9^n$ intervalli chiusi di lunghezza $10^{-n}$, per ogni $n$.
2. Deduci che $A$ ha misura nulla.
3. Dimostra che $A$ non è numerabile. Suggerimento: usa un ragionamento diagonale, oppure confronta con l'insieme di Cantor.
:::

::: exercise exr:leb-monotone-jumps {level=2}
Sia $f$ crescente su $[a, b]$.

1. Dimostra che $f$ ha al più $n (f(b) - f(a))$ salti di ampiezza almeno $\frac1n$. Deduci che $f$ ha al più una quantità numerabile di punti di discontinuità e che $f$ è integrabile.
2. Sia $r_1, r_2, \dots$ un elenco dei razionali di $(0, 1]$ e sia $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$. Dimostra che $f$ è crescente e discontinua in ogni punto razionale di $(0, 1]$. Perché è comunque integrabile?
:::

::: exercise exr:leb-ae-examples {level=2}
Dimostra o confuta ogni enunciato sulle funzioni su $[0, 1]$.

1. Se $f = g$ quasi ovunque e $g = h$ quasi ovunque, allora $f = h$ quasi ovunque.
2. Se $f_n = g_n$ quasi ovunque per ogni $n$, e $f_n \to f$ e $g_n \to g$ in ogni punto, allora $f = g$ quasi ovunque.
3. Se $f$ è continua e $f = 0$ quasi ovunque, allora $f = 0$ in ogni punto.
4. Se $f$ è crescente e $f = 0$ quasi ovunque, allora $f = 0$ in ogni punto.
5. Se $f$ è continua quasi ovunque e $g$ è continua, allora $g \circ f$ è continua quasi ovunque.
:::

::: exercise exr:leb-compute {level=2 compute=true}
Usa il programma `oscillation` dell'@alg:leb-bad-intervals, oppure scrivine uno tuo.

1. Calcola la lunghezza cattiva $\beta_n(0.1)$ della funzione di Thomae per $n = 10^3, 10^4, 10^5$. Spiega perché $n \beta_n(0.1) = 48$. Suggerimento: ci sono $33$ frazioni in $[0, 1]$ con denominatore al più $10$, e alcune di esse sono estremi di celle.
2. Calcola $\beta_n(\frac12)$ per l'indicatrice dell'insieme di Cantor grasso con $n = 4^k$ celle, $k = 2, \dots, 8$. Mostra sperimentalmente che $\beta_n(\frac12) - \frac12$ è vicino a $2 / \sqrt n$.
3. Usa la funzione `Sampled` con $s = 4$ per stimare $\beta_n(0.5)$ per $\sin(1/x)$ su $[0, 1]$, con valore $0$ in $0$, per $n = 10^2, \dots, 10^5$. Mostra sperimentalmente che $\sqrt n \, \beta_n(0.5)$ resta vicino a $1.1$, e spiega il fattore $\sqrt n$. Perché la stima non può mai superare il valore esatto?
:::

::: exercise exr:leb-lean {level=2 lean=true}
In Mathlib la lunghezza dei sottoinsiemi di $\mathbb{R}$ è la misura `volume`. Un insieme di misura nulla nel senso della @def:leb-measure-zero è un insieme `s` con `volume s = 0`. Enuncia e dimostra in Lean:

1. l'insieme dei razionali, come immagine dell'applicazione `((↑) : ℚ → ℝ)`, ha misura nulla;
2. l'insieme degli irrazionali in $[0, 1]$ ha misura $1$.

Usa `Set.countable_range`, `Set.Countable.measure_zero`, `MeasureTheory.measure_sdiff_null` e `Real.volume_Icc`.
:::

::: lean exr:leb-lean
:::

::: exercise exr:leb-bad-length {level=3}
Sia $\beta_n(\varepsilon)$ la lunghezza cattiva della @prop:leb-bad-length per le celle di $[0, 1]$.

1. Per la funzione di Thomae, sia $N(\varepsilon)$ il numero delle frazioni $p/q \in [0, 1]$ con $1/q \ge \varepsilon$. Dimostra che $\beta_n(\varepsilon) \le 2 N(\varepsilon) / n$.
2. Per la funzione indicatrice dell'insieme di Cantor grasso, mostra che $\beta_n(\varepsilon) \ge \frac12$ per ogni $n$ e ogni $\varepsilon \le 1$.
3. Sia $f$ limitata con un numero finito di punti di discontinuità. Mostra direttamente dalla definizione che $\beta_n(\varepsilon) \to 0$ per ogni $\varepsilon > 0$, senza usare il @thm:leb-criterion.
:::

::: exercise exr:leb-fat-cantor-general {level=3}
Siano $r_1, r_2, \dots > 0$ con $c = \sum_k 2^{k-1} r_k < 1$. Costruisci $S$ come nella @sec:leb-consequences, con intervalli centrali rimossi di lunghezza $r_k$ al passo $k$.

1. Dimostra che ogni passo è possibile, che $S$ è chiuso e non contiene alcun intervallo, e che $S$ non ha misura nulla.
2. Dimostra che $\lambda(S) = 1 - c$ nel senso della @sec:leb-next.
3. Usa insiemi di questo tipo con $c = 1/m$ per $m = 2, 3, \dots$ per trovare insiemi chiusi $F_1, F_2, \dots$ privi di punti interni la cui unione ha complementare di misura nulla in $[0, 1]$. Confronta con il @thm:baire-category: un insieme può essere piccolo nel senso di Baire e grande nel senso della misura.
:::

::: exercise exr:leb-composition-fails {level=3}
1. Sia $f(0) = 0$ e $f(y) = 1$ per $y \ne 0$, e sia $T$ la funzione di Thomae. Dimostra che $f$ e $T$ sono integrabili su $[0, 1]$, ma $f \circ T$ no.
2. Sia $g(x)$ la distanza di $x$ dall'insieme di Cantor grasso $S$. Dimostra che $g$ è continua e che $f \circ g$ non è integrabile. Quindi $f \circ g$ può non essere integrabile anche con $g$ continua e $f$ con un solo punto di discontinuità.
:::

::: exercise exr:leb-zero-integral {level=3}
1. Sia $f \ge 0$ integrabile secondo Riemann su $[a, b]$ con $\int_a^b f = 0$. Dimostra che $f = 0$ in ogni punto di continuità di $f$, quindi $f = 0$ quasi ovunque.
2. Deduci che $d_1(f, g) = 0$ esattamente quando $f = g$ quasi ovunque, per $f$ e $g$ integrabili secondo Riemann.
3. Sia $f$ una funzione su $[a, b]$ con $f = 0$ tranne che su un insieme di misura nulla. Dimostra che $f$ è integrabile secondo Lebesgue con integrale $0$, anche quando $f$ non è limitata.
:::

::: exercise exr:leb-upper-not-symmetric {level=3}
Sia $G = [0, 1] \setminus S$ per l'insieme di Cantor grasso $S$. La @sec:leb-riesz-integral ha mostrato che $\mathbf 1_G$ è una funzione superiore.

1. Sia $\varphi$ una funzione a gradini con $\varphi \le -\mathbf 1_G$ quasi ovunque. Dimostra che $\varphi \le -1$ tranne che in una quantità numerabile di punti.
2. Deduci che $-\mathbf 1_G$ non è una funzione superiore.
3. $\mathbf 1_S$ è una funzione superiore?
:::

::: exercise exr:leb-improper {level=3}
Sia $0 < s$ e sia $f(x) = x^{-s}$ per $0 < x \le 1$, con $f(0) = 0$.

1. Per $s < 1$, mostra come nell'@ex:leb-unbounded che $f$ è una funzione superiore con $\int_0^1 f = 1/(1 - s)$.
2. Per $s \ge 1$, mostra che $f$ non è integrabile secondo Lebesgue. Suggerimento: confronta $f$ con $\min(f, N)$ e usa il fatto che $f \ge g$ quasi ovunque implica $\int f \ge \int g$.
3. Sia $f$ integrabile secondo Lebesgue su $[0, 1]$ e continua su $(0, 1]$. Mostra che $\int_\delta^1 f \to \int_0^1 f$ per $\delta \to 0$, usando il @thm:leb-dominated-convergence.
:::

::: exercise exr:leb-volterra {level=4 source=volterra1881}
Questo esercizio costruisce la funzione $V$ dell'@rem:leb-volterra. Sia $h(x) = x^2 \sin(1/x)$ per $x > 0$ e $h(0) = 0$.

1. Dimostra che $h$ è derivabile su $[0, \infty)$ con $h'(0) = 0$, che $|h'(x)| \le 3$ per $0 \le x \le 1$, e che $h'$ ha oscillazione $2$ in $0$.
2. Per un intervallo $[\alpha, \beta]$ di lunghezza $\ell \le 1$, sia $c$ il più grande punto di $(0, \ell/2]$ con $h'(c) = 0$. Sia $\psi(x) = h(x - \alpha)$ su $[\alpha, \alpha + c]$, $\psi(x) = h(c)$ su $[\alpha + c, \beta - c]$ e $\psi(x) = h(\beta - x)$ su $[\beta - c, \beta]$. Dimostra che $\psi$ è derivabile, che $|\psi'| \le 3$ e che $|\psi(x)| \le \min(x - \alpha, \beta - x)^2$.
3. Sia $V = \psi$ su ogni intervallo rimosso dell'insieme di Cantor grasso $S$, costruito per quell'intervallo, e $V = 0$ su $S$. Dimostra che $V$ è derivabile in ogni punto $x \in S$ con $V'(x) = 0$. Suggerimento: $|V(y)| \le |y - x|^2$.
4. Dimostra che $V'$ ha oscillazione almeno $2$ in ogni estremo di un intervallo rimosso. Usa la @prop:leb-oscillation-closed per mostrare che lo stesso vale in ogni punto di $S$. Deduci che $V'$ è limitata e non integrabile secondo Riemann.
:::

::: exercise exr:leb-l1-complete {level=4 source=riesznagy1955}
Questo esercizio dimostra il @thm:leb-l1-complete a partire dai teoremi di convergenza.

1. Sia $(f_n)$ una successione di Cauchy rispetto a $d_1$. Scegli $n_1 < n_2 < \dots$ con $d_1(f_{n_k}, f_{n_{k+1}}) < 2^{-k}$.
2. Sia $g_m = |f_{n_1}| + \sum_{k < m} |f_{n_{k+1}} - f_{n_k}|$. Usa il @thm:leb-monotone-convergence per mostrare che $g_m \to g$ quasi ovunque, per una funzione $g$ integrabile secondo Lebesgue.
3. Deduci che $f_{n_k}$ converge quasi ovunque a una funzione $f$ con $|f| \le g$. Usa il @thm:leb-dominated-convergence con la maggiorazione $|f_{n_k} - f| \le 2 g$ per mostrare che $f$ è integrabile e che $d_1(f_{n_k}, f) \to 0$.
4. Mostra che $d_1(f_n, f) \to 0$ per l'intera successione.
5. Sia $u$ una funzione superiore con funzioni a gradini $\varphi_n \uparrow u$. Mostra che $d_1(\varphi_n, u) \to 0$. Deduci che le funzioni a gradini sono dense in $L^1[a, b]$.
:::
