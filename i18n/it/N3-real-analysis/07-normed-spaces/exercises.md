---
title: Esercizi
source: content/N3-real-analysis/07-normed-spaces/exercises.md
source_hash: "eb7e18d4"
translator: agent
reviewed_by: ""
---

::: exercise exr:nsp-norms-practice {level=1}
1. Su $[0, 1]$ trova $\lVert f \rVert_\infty$, $\lVert f \rVert_1$ e $\lVert f \rVert_{C^1}$ per $f(x) = x^3 - x$ e per $f(x) = \sin(\pi x)$.
2. Trova $\lVert x \rVert_1$, $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$ per la successione $x_k = 2^{-k}$, $k \ge 1$.
3. Per quali valori reali di $p$ la successione $x_k = k^{-p}$ appartiene a $\ell^1$, a $\ell^2$, a $\ell^\infty$ e a $c_0$?
:::

::: exercise exr:nsp-uniform-or-not {level=1}
Decidi se $f_n$ converge uniformemente sull'insieme dato e trova il limite puntuale.

1. $f_n(x) = x/n$ su $[0, 1]$ e su $\mathbb{R}$.
2. $f_n(x) = nx/(1 + n^2 x^2)$ su $[0, 1]$ e su $[1, 2]$.
3. $f_n(x) = \sqrt{x^2 + 1/n^2}$ su $\mathbb{R}$.
4. $\gamma_n(t) = (\cos t, \sin t) + \tfrac1n (\cos nt, \sin nt)$ su $[0, 2\pi]$, come applicazioni in $\mathbb{R}^2$ con $d_2$.
:::

::: exercise exr:nsp-matrix-norms {level=1}
Sia $A$ la matrice con righe $(2, -1)$ e $(1, 3)$.

1. Trova $\lVert A \rVert$ per la norma $\lVert \cdot \rVert_\infty$ su $\mathbb{R}^2$, con l'@ex:nsp-operators.
2. Dimostra che per la norma $\lVert \cdot \rVert_1$ da entrambe le parti, la norma di una matrice è la sua massima somma di colonna $\max_j \sum_i |a_{ij}|$. Trova $\lVert A \rVert$ per questa norma.
3. Dimostra che $\lVert A^2 \rVert \le \lVert A \rVert^2$ per entrambe le norme, e confronta i due membri.
:::

::: exercise exr:nsp-integral-operator-norm {level=2}
Sia $k$ continua su $[a, b]^2$ e sia $T$ l'operatore integrale della @sec:nsp-operators su $C[a, b]$.

1. Se $k \ge 0$, dimostra che $\lVert T \rVert = \max_x \int_a^b k(x, y) \, dy$. Usa $f = 1$.
2. Trova $\lVert T \rVert$ per $k(x, y) = x - y$ su $[0, 1]^2$.
3. In generale, sia $x_0$ un punto in cui $\int_a^b |k(x, y)| \, dy$ è massimo e sia $f_\varepsilon(y) = k(x_0, y)/(|k(x_0, y)| + \varepsilon)$. Dimostra che $Tf_\varepsilon(x_0) \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a)$ e deduci che $\lVert T \rVert = \max_x \int_a^b |k(x, y)| \, dy$.
:::

::: exercise exr:nsp-c0-closed {level=2}
1. Dimostra che $c_0$ è un sottospazio chiuso di $\ell^\infty$. Deduci che $c_0$ è uno spazio di Banach.
2. Dimostra che $c_{00}$ è denso in $c_0$: ogni $x \in c_0$ è limite di successioni di $c_{00}$.
3. Dimostra che la chiusura di $c_{00}$ in $\ell^\infty$ è $c_0$. Calcola la distanza di $(1, 1, 1, \dots)$ da $c_0$.
:::

::: exercise exr:nsp-dini-fails {level=2}
Il teorema di Dini (@prop:nsp-dini) ha quattro ipotesi: $K$ è compatto, le $f_n$ sono continue, la successione è monotona e il limite è continuo. Per ciascuna ipotesi, fai un esempio in cui non vale, le altre tre valgono e la convergenza non è uniforme.
:::

::: exercise exr:nsp-polynomials-incomplete {level=2}
Sia $P$ lo spazio dei polinomi su $[0, 1]$ con la norma del sup.

1. Dimostra che i polinomi di Taylor $p_n(x) = \sum_{k \le n} x^k/k!$ formano una successione di Cauchy in $P$ senza limite in $P$.
2. Dimostra che per ogni $n$, i polinomi di grado al più $n$ formano un sottospazio chiuso di $C[0, 1]$.
3. Dimostra che l'applicazione $p \mapsto p(2)$ è lineare su $P$ e non limitata.
:::

::: exercise exr:nsp-power-series-uniform {level=2}
1. Dimostra che $\sum_{n \ge 1} x^n/n^2$ converge uniformemente su $[-1, 1]$ e che lì la sua somma è continua.
2. Dimostra che la serie delle derivate $\sum_{n \ge 1} x^{n-1}/n$ converge uniformemente su $[-r, r]$ per ogni $r < 1$.
3. Deduci che la somma $f$ del punto 1 è derivabile su $(-1, 1)$, con $f'(x) = \sum_{n \ge 1} x^{n-1}/n$.
:::

::: exercise exr:nsp-volterra {level=2}
Sia $V$ l'applicazione lineare su $C[0, 1]$ definita da $(Vf)(x) = \int_0^x f(t) \, dt$.

1. Dimostra che $|V^k f(x)| \le \lVert f \rVert_\infty \, x^k/k!$ e deduci $\lVert V^k \rVert \le 1/k!$.
2. Dimostra che la serie $S = \sum_k \lambda^k V^k$ converge in $L(C[0, 1])$ per ogni $\lambda$ reale, benché $\lVert \lambda V \rVert \ge 1$ per $|\lambda| \ge 1$.
3. Dimostra che $(I - \lambda V) S = S (I - \lambda V) = I$, dove $I$ è l'applicazione identità. Dunque l'equazione $f - \lambda V f = g$ ha esattamente una soluzione $f = Sg$ in $C[0, 1]$.
4. Trova $f$ per $g = 1$.
:::

::: exercise exr:nsp-lean {level=2 lean=true}
Enuncia questi fatti in Lean 4 con Mathlib e dimostra ciascuno con un lemma della libreria. Mathlib scrive `E →L[ℝ] F` per le applicazioni lineari limitate, che chiama applicazioni lineari continue, e `‖T‖` per la norma operatore.

1. La disuguaglianza $\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$.
2. Se $\lVert Tx \rVert \le M \lVert x \rVert$ per ogni $x$, con $M \ge 0$, allora $\lVert T \rVert \le M$.
3. La disuguaglianza $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ del @thm:nsp-bounded-continuous.
4. In uno spazio di Banach, una serie assolutamente convergente converge (@thm:nsp-absolute-series).
:::

::: lean exr:nsp-lean
:::

::: exercise exr:nsp-certified-sup-compute {level=2 compute=true}
1. Scrivi un programma per l'@alg:nsp-certified-sup. Verificalo su $x^n (1 - x)$ su $[0, 1]$, il cui massimo è $n^n/(n + 1)^{n+1}$, con costante di Lipschitz $2n + 1$.
2. Scrivi una versione adattiva, che divide una cella solo quando la sua stima dall'alto supera il miglior valore trovato finora di più di una tolleranza $\tau$. Confronta il numero di valori di $f$ che le due versioni richiedono per $n = 20$ e $\tau = 10^{-6}$.
3. Usa il programma per trovare $\lVert s_n - f \rVert_\infty$ per la serie dell'@ex:nsp-cosine-series e $n = 2, 5, 10$. Confronta con la coda $t_n$.
:::

::: exercise exr:nsp-absolute-series {level=3}
Dimostra il viceversa del @thm:nsp-absolute-series. Sia $V$ uno spazio normato in cui ogni serie assolutamente convergente converge e sia $(x_n)$ una successione di Cauchy in $V$.

1. Scegli $n_1 < n_2 < \dots$ con $\lVert x_m - x_{n_j} \rVert < 2^{-j}$ per ogni $m \ge n_j$.
2. Dimostra che la serie $\sum_j (x_{n_{j+1}} - x_{n_j})$ converge assolutamente e deduci che la sottosuccessione $(x_{n_j})$ converge.
3. Concludi con la @prop:cmpl-cauchy-bounded che $(x_n)$ converge.
4. Usa il risultato per dare una seconda dimostrazione che $\ell^1$ è completo.
:::

::: exercise exr:nsp-norms-induction {level=3}
Questo esercizio dimostra la @prop:nsp-norms-equivalent per induzione sulla dimensione, senza compattezza. Sia $\lVert \cdot \rVert$ una norma su uno spazio $V$ con base $e_1, \dots, e_n$ e supponi che l'enunciato valga in dimensione $n - 1$.

1. Sia $Y$ il sottospazio delle combinazioni lineari di $e_1, \dots, e_{n-1}$. Dimostra che $Y$ con la norma $\lVert \cdot \rVert$ è completo e dunque chiuso in $V$.
2. Sia $\delta$ la distanza da $e_n$ a $Y$. Dimostra che $\delta > 0$ e che $\lVert y + c e_n \rVert \ge |c| \delta$ per $y \in Y$ e $c \in \mathbb{R}$.
3. Deduci che $\lVert y \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert y + c e_n \rVert$ e completa la dimostrazione di $\lVert x \rVert \ge a \lVert x \rVert_1$.
:::

::: exercise exr:nsp-dual-c0 {level=3}
Un'applicazione lineare limitata $V \to \mathbb{R}$ è un funzionale lineare limitato. Sia $e_k$ la successione che vale $1$ in posizione $k$ e $0$ altrove.

1. Per $a \in \ell^1$, sia $\varphi_a(x) = \sum_k a_k x_k$ per $x \in c_0$. Dimostra che $\varphi_a$ è un funzionale lineare limitato su $c_0$ con $\lVert \varphi_a \rVert = \lVert a \rVert_1$.
2. Sia $\varphi$ un funzionale lineare limitato su $c_0$ e sia $a_k = \varphi(e_k)$. Valuta $\varphi$ sulla successione $(\pm 1, \dots, \pm 1, 0, 0, \dots)$ con i segni di $a_1, \dots, a_n$ e dimostra che $\sum_k |a_k| \le \lVert \varphi \rVert$.
3. Dimostra che $\varphi = \varphi_a$. Usa l'@exr:nsp-c0-closed e la continuità di $\varphi$.
:::

::: exercise exr:nsp-riesz-best {level=3}
1. Sia $Y$ un sottospazio di dimensione finita di uno spazio normato $V$ e sia $v \in V$. Dimostra che esiste $y_0 \in Y$ tale che $\lVert v - y_0 \rVert = \inf_{y \in Y} \lVert v - y \rVert$. Deduci che il lemma di Riesz vale con $\theta = 1$ quando $Y$ è di dimensione finita e $Y \ne V$.
2. Sia $\varphi$ un funzionale lineare limitato su $V$ con $\varphi \ne 0$ e sia $Y = \{ x : \varphi(x) = 0 \}$. Dimostra che $Y$ è chiuso e che la distanza da $x$ a $Y$ è $|\varphi(x)|/\lVert \varphi \rVert$.
3. Su $c_0$, sia $\varphi(x) = \sum_k 2^{-k} x_k$. Usa l'@exr:nsp-dual-c0 e il punto 2 per dimostrare che nessun $x \in c_0$ con $\lVert x \rVert_\infty = 1$ ha distanza $1$ da $Y$. Dunque il lemma di Riesz non vale con $\theta = 1$.
:::

::: exercise exr:nsp-power-series-trace {level=3}
1. Sia $f_n$ continua su $[a, b]$ e sia $(f_n)$ uniformemente di Cauchy su $(a, b)$. Dimostra che $(f_n)$ è uniformemente di Cauchy su $[a, b]$.
2. Supponi che $\sum a_n x^n$ converga uniformemente su $(-1, 1)$. Dimostra che $\sum a_n$ e $\sum (-1)^n a_n$ convergono e che la serie converge uniformemente su $[-1, 1]$.
3. Dimostra che $\sum x^n/n$ non converge uniformemente su $[0, 1)$ e che $\sum (-1)^n x^n/n$ converge invece uniformemente su $[0, 1]$.
:::

::: exercise exr:nsp-parallelogram {level=4 source=jordanvonneumann1935}
Una norma deriva da un prodotto scalare quando $\lVert x \rVert^2 = \langle x, x \rangle$ per una forma bilineare simmetrica $\langle \cdot, \cdot \rangle$ con $\langle x, x \rangle > 0$ per $x \ne 0$. Jordan e von Neumann dimostrarono nel 1935 che ciò vale esattamente quando la norma soddisfa la legge del parallelogramma
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$

1. Dimostra che una norma che deriva da un prodotto scalare soddisfa la legge.
2. Dimostra che le norme di $\ell^1$, $\ell^\infty$ e $C[0, 1]$ non la soddisfano. Prova con $e_1$ e $e_2$ e con due funzioni che non sono mai diverse da $0$ nello stesso punto.
3. Supponi che la legge valga e poni $\langle x, y \rangle = \tfrac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$. Dimostra che $\langle x, x \rangle = \lVert x \rVert^2$ e che la forma è simmetrica.
4. Applica la legge alle coppie $(x + y, z)$ e $(x - y, z)$, sottrai e dimostra che $\langle x + z, y \rangle + \langle x - z, y \rangle = 2 \langle x, y \rangle$. Deduci $\langle x + x', y \rangle = \langle x, y \rangle + \langle x', y \rangle$.
5. Deduci $\langle c x, y \rangle = c \langle x, y \rangle$ prima per $c$ interi, poi per $c$ razionali e infine per $c$ reali per continuità.
:::

::: exercise exr:nsp-riesz-compact {level=4 source=riesz1918}
Riesz dimostrò il suo lemma nel 1918 per studiare le equazioni $x - Tx = y$ in $C[a, b]$, dove $T$ manda la palla unitaria in un insieme compatto. Sia $V$ uno spazio normato e $T \in L(V)$ e supponi che la chiusura di $T(\{ x : \lVert x \rVert \le 1 \})$ sia compatta.

1. Dimostra che $N = \{ x : Tx = x \}$ è un sottospazio chiuso di $V$.
2. Dimostra che la palla unitaria chiusa di $N$ è contenuta nella chiusura dell'immagine della palla unitaria tramite $T$ e che è compatta.
3. Deduci che $N$ è di dimensione finita.
4. Dimostra che su uno spazio normato di dimensione infinita, l'applicazione identità non manda la palla unitaria in un insieme compatto.
:::
