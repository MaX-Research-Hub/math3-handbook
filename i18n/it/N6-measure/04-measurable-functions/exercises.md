---
title: Esercizi
source: content/N6-measure/04-measurable-functions/exercises.md
source_hash: "89740684"
translator: agent
reviewed_by: ""
---

::: exercise exr:mfn-three-values {level=1}
Sia $f = 2 \cdot \mathbf{1}_{[0, 1)} - \mathbf{1}_{[1, 2)}$ su $\mathbb{R}$, così che $f$ assume i tre valori $2$, $-1$ e $0$.

1. Trova $\{f > t\}$ per ogni $t$.
2. Trova tutti gli insiemi $f^{-1}(B)$ per $B$ di Borel. Quanti sono?
:::

::: exercise exr:mfn-cantor-indicator {level=1}
Sia $C$ l'insieme di Cantor. Dimostra che $\mathbf{1}_C$ è misurabile secondo Borel e che è $0$ quasi ovunque. Trova l'insieme dei punti in cui $\mathbf{1}_C$ è continua.
:::

::: exercise exr:mfn-standard-form {level=1}
Scrivi $\varphi = \mathbf{1}_{[0, 3]} - \mathbf{1}_{[1, 2]} + 2 \cdot \mathbf{1}_{[2, 4]}$ su $\mathbb{R}$ in forma standard.
:::

::: exercise exr:mfn-rational-test {level=2}
Sia $f : X \to \overline{\mathbb{R}}$ su uno spazio misurabile $(X, \mathcal{A})$.

1. Dimostra che $f$ è misurabile se $\{f > q\} \in \mathcal{A}$ per ogni razionale $q$.
2. Dimostra che $f$ è misurabile se $\{f \ge t\} \in \mathcal{A}$ per ogni $t$.
:::

::: exercise exr:mfn-abs-not-enough {level=2}
Sia $A \subseteq \mathbb{R}$ un insieme non misurabile secondo Lebesgue, per esempio un insieme di Vitali, e sia $f = \mathbf{1}_A - \mathbf{1}_{\mathbb{R} \setminus A}$. Dimostra che $|f|$ e $f^2$ sono misurabili secondo Borel, ma $f$ non è misurabile secondo Lebesgue.
:::

::: exercise exr:mfn-convergence-set {level=2}
Siano $f_1, f_2, \dots : X \to \mathbb{R}$ misurabili.

1. Dimostra che l'insieme $\{x : \lim_n f_n(x) \text{ esiste in } \mathbb{R}\}$ è misurabile. Scrivilo usando $\limsup_n f_n$ e $\liminf_n f_n$.
2. Dimostra che lo stesso insieme è $\bigcap_{k} \bigcup_{N} \bigcap_{m, n \ge N} \{|f_m - f_n| \le \frac1k\}$, con $k, N, m, n \ge 1$.
:::

::: exercise exr:mfn-exp-image {level=2}
Sia $T(x) = e^x$ su $[0, 1]$ con la misura di Lebesgue $m$. Trova $T_*m([1, t])$ per $1 \le t \le e$, e trova una densità $h$ tale che $T_*m([a, b]) = \int_a^b h(y) \, dy$ per $1 \le a < b \le e$.
:::

::: exercise exr:mfn-distribution-jumps {level=2}
Sia $\mu$ una misura finita e $f$ misurabile. Dimostra che $\lambda_f(t-) - \lambda_f(t) = \mu\{|f| = t\}$ per $t > 0$, dove $\lambda_f(t-)$ è il limite a sinistra. Dimostra che $\lambda_f$ ha un insieme di salti al più numerabile.
:::

::: exercise exr:mfn-egorov-sharp {level=2}
1. Sia $f_n(x) = x^n$ su $[0, 1]$. Dimostra che non esiste un insieme di misura nulla $Z$ tale che $f_n \to \mathbf{1}_{\{1\}}$ uniformemente su $[0, 1] \setminus Z$. Quindi l'insieme piccolo nel teorema di Egorov non può avere misura $0$.
2. Sia $f_n = \mathbf{1}_{[n, \infty)}$ su $\mathbb{R}$. Dimostra che $f_n \to 0$ in ogni punto, e che $f_n$ non tende a $0$ uniformemente su alcun insieme $E$ con $m(\mathbb{R} \setminus E) < \infty$.
:::

::: exercise exr:mfn-staircase-compute {level=2 compute=true}
Esegui il programma delle scale dell'@alg:mfn-staircase per $f(x) = 1/x$ su $(0, 1]$, su una griglia di $10^5$ punti medi.

1. Verifica che $\varphi_n \le \varphi_{n+1} \le f$ in ogni punto della griglia per $n \le 12$, e che $f - \varphi_n \le 2^{-n}$ dove $f < n$.
2. Stima $m\{f - \varphi_n > 2^{-n}\}$ per $n = 2, 4, 8$, e mostra che il valore esatto è $1/(n + 2^{-n})$.
:::

::: exercise exr:mfn-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che la funzione `fun x : ℝ => x ^ 2 + Real.sin x` è `Measurable` in due modi: con `Measurable.add`, `measurable_id.pow_const` e `Real.measurable_sin`, e con la tattica `fun_prop`.
:::

::: exercise exr:mfn-composition-lebesgue {level=3}
Siano $\varphi$, $W$ e $A = \varphi^{-1}(W)$ come nell'@exr:omeas-non-borel, e sia $\psi = \varphi^{-1} : [0, 2] \to [0, 1]$. Dimostra che $\mathbf{1}_A$ è misurabile secondo Lebesgue, che $\psi$ è continua, e che $\mathbf{1}_A \circ \psi = \mathbf{1}_W$ non è misurabile secondo Lebesgue.
:::

::: exercise exr:mfn-incomplete-limit {level=3}
Sia $m$ la misura di Lebesgue ristretta agli insiemi di Borel di $\mathbb{R}$. Trova funzioni $f_n$ misurabili secondo Borel e una funzione $f$ non misurabile secondo Borel tali che $f_n \to f$ $m$-quasi ovunque. Quindi la parte 2 della @prop:mfn-ae-change richiede una misura completa.
:::

::: exercise exr:mfn-lusin-converse {level=3}
Sia $f : \mathbb{R} \to \mathbb{R}$. Supponi che per ogni $\varepsilon > 0$ esista un insieme chiuso $F$ con $m(\mathbb{R} \setminus F) < \varepsilon$ tale che la restrizione di $f$ a $F$ sia continua. Dimostra che $f$ è misurabile secondo Lebesgue.
:::

::: exercise exr:mfn-egoroff-1911 {level=4 source=egoroff1911}
Egoroff dimostrò il suo teorema in una nota di tre pagine [@egoroff1911]. Dimostra questa forma del teorema per la misura di Lebesgue: se $f_n \to f$ quasi ovunque su $[a, b]$ con $f_n$ misurabili secondo Lebesgue e $\varepsilon > 0$, esiste un insieme chiuso $F \subseteq [a, b]$ con $m([a, b] \setminus F) < \varepsilon$ su cui $f_n \to f$ uniformemente. Confronta il tuo enunciato con quello della nota.
:::

::: exercise exr:mfn-lusin-1912 {level=4 source=lusin1912}
La nota di Lusin [@lusin1912] dimostra che una funzione misurabile è continua su un insieme chiuso di misura quasi piena. Dai una seconda dimostrazione del @thm:mfn-lusin per $f$ su $[0, 1]$ che usa il teorema di Egorov, nei seguenti passi.

1. Per un insieme $A \subseteq [0, 1]$ misurabile secondo Lebesgue, trova funzioni continue $g_n$ con $g_n \to \mathbf{1}_A$ quasi ovunque. Usa insiemi chiusi $F_n \subseteq A$ e aperti $U_n \supseteq A$ con $m(U_n \setminus F_n) < 2^{-n}$.
2. Deduci che ogni funzione $f$ misurabile secondo Lebesgue su $[0, 1]$ è limite quasi ovunque di funzioni continue.
3. Applica l'@exr:mfn-egoroff-1911 e completa la dimostrazione.
:::
