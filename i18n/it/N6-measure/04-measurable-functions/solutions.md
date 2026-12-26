---
title: Soluzioni
source: content/N6-measure/04-measurable-functions/solutions.md
source_hash: "702631ef"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mfn-measurable
1. L'insieme $\{f > \frac12\} = \{1\}$ non appartiene alla σ-algebra, quindi $f$ non è misurabile. Gli insiemi $\{g > t\}$ sono $X$, $\{3, 4\}$ oppure $\emptyset$, quindi $g$ è misurabile. L'insieme $\{h > 1.5\} = \{2, 3, 4\}$ non appartiene alla σ-algebra, quindi $h$ non è misurabile.
2. $\{x^2 > t\}$ è $\mathbb{R}$ per $t < 0$, $\mathbb{R} \setminus \{0\}$ per $t = 0$ e $(-\infty, -\sqrt t) \cup (\sqrt t, \infty)$ per $t > 0$. Ciascuno è aperto, quindi è un insieme di Borel.
3. No, poiché $\{\mathbf{1}_E > \frac12\} = E$. Ma $\mathbf{1}_E - \mathbf{1}_E = 0$ è misurabile secondo Borel. Una somma può essere misurabile anche quando i suoi addendi non lo sono.
:::

::: answer chk:mfn-operations
1. Per $x > 0$, $\sup_n n x = \infty$ e $\inf_n n x = x$. Per $x = 0$ entrambi valgono $0$. Per $x < 0$, $\sup_n n x = x$ e $\inf_n n x = -\infty$.
2. Se $f(x) \ge 0$ allora $\frac12(|f(x)| + f(x)) = f(x)$, e se $f(x) < 0$ vale $0$. Quindi $f^+ = \frac12(|f| + f)$, che è misurabile per il @thm:mfn-operations.
3. Sì. La funzione parte intera è crescente, quindi è misurabile secondo Borel per la @prop:mfn-continuous-borel, e si applica la @prop:mfn-composition.
:::

::: answer chk:mfn-simple
1. $\varphi = 3 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{[1, 2]} - \mathbf{1}_{(2, 4]} + 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (4, \infty)}$.
2. $\varphi_1$ vale $0$ su $[0, \frac12)$, $\frac12$ su $[\frac12, 1)$ e $1$ su $[1, 3]$. $\varphi_2$ vale $\frac{k}{4}$ su $[\frac{k}{4}, \frac{k + 1}{4})$ per $k = 0, \dots, 7$ e $2$ su $[2, 3]$.
3. Il Capitolo 5 definisce l'integrale di $f$ come il limite degli integrali delle $\varphi_n$. Poiché $\varphi_n$ cresce e resta sotto $f$, questo limite non può essere troppo grande. La convergenza puntuale da sola non basta: $n \mathbf{1}_{(0, 1/n)} \to 0$ in ogni punto, ma ciascuna di queste funzioni ha area $1$.
:::

::: answer chk:mfn-ae
1. $f \ne g$ esattamente su $(\mathbb{Q} \setminus [0, 1]) \cup \{\sqrt 2\}$, un insieme numerabile. Quindi $f = g$ quasi ovunque rispetto alla misura di Lebesgue. Ma $f(\sqrt 2) = 0 \ne 2 = g(\sqrt 2)$, e $\delta_{\sqrt 2}(\{\sqrt 2\}) = 1$, quindi non sono uguali quasi ovunque rispetto a $\delta_{\sqrt 2}$.
2. La costante $0$. Abbiamo $x^n \to 0$ per $x < 1$, e l'eccezione $\{1\}$ è un insieme di misura nulla.
:::

::: answer chk:mfn-egorov
1. Serve $0.95^N < 0.01$, cioè $N > \ln 100 / \ln(1/0.95) \approx 89.8$. Quindi $N = 90$: $0.95^{90} \approx 0.0099$, mentre $0.95^{89} \approx 0.0104$.
2. $f_n(0) = 0$, e per $x > 0$ si ha $f_n(x) = 0$ appena $n \ge 1/x$. Fuori da $E = [0, \delta)$ si ha $f_n = 0$ per ogni $n \ge 1/\delta$, quindi lì la convergenza è uniforme, e $m(E) = \delta$.
:::

::: answer chk:mfn-lusin
1. Sia $F = \mathbb{R} \setminus \big((-0.002, 0.002) \cup (0.998, 1.002)\big)$, con $m(\mathbb{R} \setminus F) = 0.008$. Su $F$, $f$ vale $1$ su $[0.002, 0.998]$ e $0$ sul resto, e questi due pezzi chiusi sono distanti tra loro, quindi $f$ è continua su $F$. Sia $g$ uguale a $0$ fuori da $(-0.002, 1.002)$, $1$ su $[0.002, 0.998]$ e lineare sui due intervalli di transizione.
2. No. Un insieme chiuso $F$ con $m(\mathbb{R} \setminus F) = 0$ ha un complementare aperto di misura nulla, e l'unico insieme aperto di misura nulla è $\emptyset$. Quindi $F = \mathbb{R}$ e $f$ sarebbe continua. Ma $\mathbf{1}_{[0, \infty)}$ ha un salto in $0$.
:::

::: answer chk:mfn-image
1. $T_*m([0, 1]) = m([0, \frac12]) = \frac12$ e $T_*m([1, 2]) = m([\frac12, 1]) = \frac12$.
2. $T(0) = T(1) = 0$, quindi $T_*\mu = 2 \delta_0$.
3. $\lambda_f(t) = 4$ per $0 \le t < 1$, $\lambda_f(t) = 3$ per $1 \le t < 2$ e $\lambda_f(t) = 0$ per $t \ge 2$. Il valore $f(1) = 3$ è assunto in un solo punto.
:::

::: answer chk:mfn-link-p1
1. $\mu_X = T_*m$ con $T(x) = 2x$ su $[0, 1]$, e $\mu_X([0, 1]) = m([0, \frac12]) = \frac12$.
2. $\mu_X = \frac12 \delta_{-1} + \frac12 \delta_1$, e la legge di $X^2$ è la sua immagine tramite $x \mapsto x^2$, cioè $\delta_1$.
:::

## Esercizi

::: solution exr:mfn-three-values
1. $\{f > t\}$ è $\mathbb{R}$ per $t < -1$, $\mathbb{R} \setminus [1, 2)$ per $-1 \le t < 0$, $[0, 1)$ per $0 \le t < 2$ e $\emptyset$ per $t \ge 2$.
2. Sia $A = [0, 1)$, $B = [1, 2)$ e $C = \mathbb{R} \setminus [0, 2)$. Ciascun $f^{-1}(B')$ è l'unione di quelli di $A$, $B$, $C$ il cui valore appartiene a $B'$. Quindi ci sono $8$ insiemi: $\emptyset$, $A$, $B$, $C$, $A \cup B$, $A \cup C$, $B \cup C$ e $\mathbb{R}$.
:::

::: solution exr:mfn-cantor-indicator
$C$ è chiuso, quindi è un insieme di Borel, e $\{\mathbf{1}_C > t\}$ è $\mathbb{R}$, $C$ oppure $\emptyset$. Poiché $m(C) = 0$, $\mathbf{1}_C = 0$ quasi ovunque. La funzione vale $0$ in un intorno di ogni punto dell'aperto $\mathbb{R} \setminus C$, quindi è continua lì. Un insieme di misura $0$ non contiene alcun intervallo, quindi ogni intorno di un punto di $C$ interseca $\mathbb{R} \setminus C$, e $\mathbf{1}_C$ non è continua nei punti di $C$. L'insieme dei punti di continuità è $\mathbb{R} \setminus C$.
:::

::: solution exr:mfn-standard-form
La funzione vale $1$ su $[0, 1)$, $0$ su $[1, 2)$, $2$ in $2$, $3$ su $(2, 3]$, $2$ su $(3, 4]$ e $0$ altrove. Quindi
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup [1, 2) \cup (4, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{\{2\} \cup (3, 4]} + 3 \cdot \mathbf{1}_{(2, 3]} . $$
:::

::: solution exr:mfn-rational-test
1. $f(x) > t$ esattamente quando $f(x) > q$ per qualche razionale $q > t$. Quindi $\{f > t\} = \bigcup_{q > t} \{f > q\}$, un'unione numerabile, e si applica la @prop:mfn-test-sets.
2. $\{f > t\} = \bigcup_{n \ge 1} \{f \ge t + \frac1n\}$.
:::

::: solution exr:mfn-abs-not-enough
$|f| = f^2 = 1$ è costante, quindi è misurabile secondo Borel. Ma $\{f > 0\} = A$ non è misurabile secondo Lebesgue, quindi $f$ non lo è.
:::

::: solution exr:mfn-convergence-set
1. Sia $g = \limsup_n f_n$ e $h = \liminf_n f_n$, misurabili per il @thm:mfn-limits. Il limite esiste in $\mathbb{R}$ esattamente quando $g = h$ e il valore comune è finito. Quindi l'insieme è $\{h > -\infty\} \cap \{g < \infty\} \cap \{g \le h\}$. Qui $\{g \le h\}$ è il complementare di $\{h < g\} = \bigcup_{q \in \mathbb{Q}} (\{h < q\} \cap \{q < g\})$, quindi tutti e tre gli insiemi sono misurabili.
2. Una successione reale converge esattamente quando è una successione di Cauchy: per ogni $k$ esiste un $N$ tale che $|f_m(x) - f_n(x)| \le \frac1k$ per ogni $m, n \ge N$. È proprio la formula. Ciascun insieme $\{|f_m - f_n| \le \frac1k\}$ è misurabile per il @thm:mfn-operations, e la formula usa solo unioni e intersezioni numerabili.
:::

::: solution exr:mfn-exp-image
$T^{-1}([1, t]) = [0, \ln t]$, quindi $T_*m([1, t]) = \ln t$. Allora $T_*m([a, b]) = \ln b - \ln a = \int_a^b \frac{dy}{y}$, e $h(y) = 1/y$ su $[1, e]$.
:::

::: solution exr:mfn-distribution-jumps
Per $n > 1/t$ gli insiemi $\{|f| > t - \frac1n\}$ decrescono a $\{|f| \ge t\}$. La misura è finita, quindi la continuità dall'alto (@thm:salg-continuity) dà $\lambda_f(t - \frac1n) \to \mu\{|f| \ge t\}$. Poiché $\lambda_f$ è decrescente, questo limite è $\lambda_f(t-)$. Quindi $\lambda_f(t-) - \lambda_f(t) = \mu\{|f| \ge t\} - \mu\{|f| > t\} = \mu\{|f| = t\}$. Gli insiemi $\{|f| = t\}$ sono a due a due disgiunti, quindi per ogni $k$ al più $k \mu(X)$ di essi hanno misura maggiore di $\frac1k$. I salti formano un'unione numerabile di insiemi finiti.
:::

::: solution exr:mfn-egorov-sharp
1. Sia $Z$ un insieme di misura nulla. Per ogni $\delta > 0$ l'intervallo $(1 - \delta, 1)$ ha misura positiva, quindi contiene un punto fuori da $Z$. Esistono quindi punti $x_j \notin Z$ con $x_j < 1$ e $x_j \to 1$. In questi punti il limite è $0$ e $\sup_j x_j^n = 1$ per ogni $n$. Quindi $\sup_{[0, 1] \setminus Z} |x^n - \mathbf{1}_{\{1\}}(x)| = 1$ per ogni $n$, e la convergenza non è uniforme.
2. Per ogni $x$, $f_n(x) = 0$ appena $n > x$. Se $f_n \to 0$ uniformemente su $E$, allora $f_n = 0$ su $E$ per qualche $n$, quindi $E \cap [n, \infty) = \emptyset$ e $m(\mathbb{R} \setminus E) \ge m([n, \infty)) = \infty$.
:::

::: solution exr:mfn-staircase-compute
1. `CheckStaircase` in `examples/N6/simple` esegue entrambe le verifiche nei punti della griglia e non segnala alcun fallimento per $n \le 12$.
2. Dove $f < n$ si ha $f - \varphi_n < 2^{-n}$, per la scelta di $\varphi_n$. Dove $f \ge n$ si ha $\varphi_n = n$, e $f - n > 2^{-n}$ esattamente quando $1/x > n + 2^{-n}$. Quindi l'insieme è $(0, 1/(n + 2^{-n}))$, di misura $1/(n + 2^{-n})$. Questo vale $0.44444$ per $n = 2$, $0.24615$ per $n = 4$ e $0.12494$ per $n = 8$. Il test `TestStaircaseUniform` trova questi valori su $10^5$ punti medi con un errore entro $10^{-3}$.
:::

::: solution exr:mfn-lean
Il quadrato dell'identità è misurabile, il seno è continuo e quindi misurabile, e una somma di funzioni misurabili è misurabile. La tattica `fun_prop` trova la stessa dimostrazione.

```lean
import Mathlib

open MeasureTheory

theorem measurable_sq_add_sin : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) :=
  (measurable_id.pow_const 2).add Real.measurable_sin

theorem measurable_sq_add_sin' : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) := by
  fun_prop
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:mfn-composition-lebesgue
$A \subseteq C$ ha misura esterna $0$, quindi $A$ è misurabile secondo Lebesgue e così pure $\mathbf{1}_A$. La funzione $\varphi$ è continua e strettamente crescente da $[0, 1]$ su $[0, 2]$, quindi la sua inversa $\psi$ è continua. Ora $\mathbf{1}_A(\psi(y)) = 1$ esattamente quando $\psi(y) \in A$, cioè $y \in \varphi(A) = W$. Quindi $\mathbf{1}_A \circ \psi = \mathbf{1}_W$, e $\{\mathbf{1}_W > \frac12\} = W$ non è misurabile.
:::

::: solution exr:mfn-incomplete-limit
Sia $A$ l'insieme dell'@exr:omeas-non-borel: un sottoinsieme dell'insieme di Cantor $C$ che non è un insieme di Borel. Sia $f_n = 0$ e $f = \mathbf{1}_A$. Allora $f_n \to f$ fuori dall'insieme di Borel di misura nulla $C$, quindi quasi ovunque, e $f$ non è misurabile secondo Borel poiché $\{f > \frac12\} = A$.
:::

::: solution exr:mfn-lusin-converse
Per ogni $k$ si prende un chiuso $F_k$ con $m(\mathbb{R} \setminus F_k) < \frac1k$ su cui $f$ è continua. Fissato $t$, l'insieme $\{f > t\} \cap F_k$ è aperto in $F_k$, quindi è $U_k \cap F_k$ per un aperto $U_k$, ed è un insieme di Borel. Sia $Z = \bigcap_k (\mathbb{R} \setminus F_k)$, un insieme di misura nulla. Allora
$$ \{f > t\} = \bigcup_k (U_k \cap F_k) \cup (\{f > t\} \cap Z) . $$
L'ultimo insieme è contenuto nell'insieme di misura nulla $Z$, quindi è misurabile secondo Lebesgue, poiché la misura di Lebesgue è completa.
:::

::: solution exr:mfn-egoroff-1911
La misura di Lebesgue su $[a, b]$ è finita, quindi il @thm:mfn-egorov fornisce un insieme misurabile $E \subseteq [a, b]$ con $m([a, b] \setminus E) < \frac{\varepsilon}{2}$ su cui $f_n \to f$ uniformemente. Per l'enunciato 4 del @thm:omeas-regularity esiste un chiuso $F \subseteq E$ con $m(E \setminus F) < \frac{\varepsilon}{2}$. La convergenza uniforme su $E$ è uniforme anche su $F$, e $m([a, b] \setminus F) < \varepsilon$.
:::

::: solution exr:mfn-lusin-1912
1. Sia $g_n(x) = d(x, \mathbb{R} \setminus U_n) / \big(d(x, \mathbb{R} \setminus U_n) + d(x, F_n)\big)$. È continua, vale $1$ su $F_n$ e $0$ fuori da $U_n$, quindi $g_n \ne \mathbf{1}_A$ solo su $E_n = U_n \setminus F_n$. Un punto che appartiene a infiniti $E_n$ appartiene a $\bigcup_{n \ge K} E_n$ per ogni $K$, un insieme di misura minore di $2^{1 - K}$. Quindi quasi ogni punto appartiene solo a un numero finito di $E_n$, e lì $g_n = \mathbf{1}_A$ per ogni $n$ abbastanza grande.
2. Per la parte 1 e la linearità, ogni funzione semplice $\psi$ è un limite quasi ovunque di funzioni continue. Per il @thm:mfn-egorov esiste quindi una funzione continua $h$ con $m\{|h - \psi| \ge \eta\} < \eta$ per ogni $\eta > 0$. Prendi funzioni semplici $\psi_k \to f$ in ogni punto (@thm:mfn-simple-approx per $f^+$ e $f^-$) e funzioni continue $h_k$ con $m\{|h_k - \psi_k| \ge 2^{-k}\} < 2^{-k}$. Come nella parte 1, quasi ogni punto appartiene solo a un numero finito di questi insiemi, quindi $h_k - \psi_k \to 0$ e $h_k \to f$ quasi ovunque.
3. Per l'@exr:mfn-egoroff-1911 esiste un chiuso $F \subseteq [0, 1]$ con $m([0, 1] \setminus F) < \varepsilon$ su cui $h_k \to f$ uniformemente. Un limite uniforme di funzioni continue è continuo, quindi $f$ è continua su $F$.
:::
