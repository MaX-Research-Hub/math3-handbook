---
title: Le funzioni continue sono integrabili
source: content/N2-multivariable-calculus/10-multiple-integrals/02-mult-continuous.md
source_hash: "e3146630"
translator: agent
reviewed_by: ""
---

La dimostrazione che una funzione continua su $[a, b]$ è integrabile (@thm:continuous-integrable) usa un fatto: una funzione continua su un insieme compatto è uniformemente continua. Tale fatto vale per ogni insieme compatto di $\mathbb{R}^n$ (@thm:uniform-continuity-rn), quindi la dimostrazione si estende alle scatole. Serve un'osservazione in più. Il diametro di una scatola $R$ con lati di lunghezza $h_1, \dots, h_n$ è $\operatorname{diam} R = \sqrt{h_1^2 + \dots + h_n^2}$, la lunghezza della sua diagonale più lunga. Due punti di $R$ differiscono al più di $h_i$ nella coordinata $i$, quindi la loro distanza è al più $\operatorname{diam} R$.

::: theorem thm:continuous-integrable-box (Le funzioni continue su una scatola sono integrabili)
Sia $Q$ una scatola in $\mathbb{R}^n$ e sia $f \colon Q \to \mathbb{R}$ continua. Allora $f$ è integrabile su $Q$. Più precisamente, per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $U(f, P) - L(f, P) \le \varepsilon \, v(Q)$ per ogni partizione $P$ di $Q$ le cui sottoscatole abbiano tutte diametro minore di $\delta$.
:::

::: proof
La scatola $Q$ è compatta, quindi $f$ è limitata su $Q$ per il @thm:extreme-value-rn e uniformemente continua per il @thm:uniform-continuity-rn. Sia $\varepsilon > 0$ e scegliamo $\delta > 0$ tale che $|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$ per ogni $\mathbf{x}, \mathbf{y}$ in $Q$ con $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$. Sia $P$ una partizione le cui sottoscatole abbiano diametro minore di $\delta$. Ogni sottoscatola $R$ è compatta, quindi per il @thm:extreme-value-rn esistono punti $\mathbf{x}$ e $\mathbf{y}$ in $R$ con $f(\mathbf{x}) = M_R(f)$ e $f(\mathbf{y}) = m_R(f)$. La loro distanza è minore di $\delta$, quindi $M_R(f) - m_R(f) < \varepsilon$. Dunque
$$ U(f, P) - L(f, P) = \sum_R \big( M_R(f) - m_R(f) \big) v(R) \le \varepsilon \sum_R v(R) = \varepsilon \, v(Q) , $$
per il @lem:mult-volume-sum. Esistono partizioni con sottoscatole piccole: dividiamo ogni lato in $k$ parti uguali, con $k$ abbastanza grande che $\operatorname{diam} Q / k < \delta$. Poiché $\varepsilon$ è arbitrario, $f$ è integrabile per la @prop:mult-riemann-criterion.
:::

::: lean thm:continuous-integrable-box
:::

La dimostrazione dà di più dell'integrabilità. Ogni somma di Riemann $S$ relativa a $P$ e l'integrale stanno entrambi tra $L(f, P)$ e $U(f, P)$, quindi
$$ \Big| S - \int_Q f \Big| \le \varepsilon \, v(Q) $$ {#eq:mult-riemann-sum-error}
purché tutte le sottoscatole abbiano diametro minore di $\delta$. In parole: per una funzione continua, le somme di Riemann convergono all'integrale al diminuire delle sottoscatole, qualunque siano i punti scelti al loro interno. La @sec:mult-cubature usa questo fatto per calcolare integrali.

## Regole dell'integrale

Le regole di N1 (@thm:integral-properties) valgono sulle scatole, con le stesse dimostrazioni.

::: theorem thm:mult-integral-properties (Proprietà dell'integrale su una scatola)
Siano $f$ e $g$ integrabili sulla scatola $Q$ e sia $c$ un numero reale.

1. Le funzioni $f + g$ e $cf$ sono integrabili, e $\int_Q (f + g) = \int_Q f + \int_Q g$ e $\int_Q cf = c \int_Q f$.
2. Se $f \le g$ su $Q$, allora $\int_Q f \le \int_Q g$.
3. La funzione $|f|$ è integrabile, e $\big| \int_Q f \big| \le \int_Q |f|$.
4. Se $m \le f \le M$ su $Q$, allora $m \, v(Q) \le \int_Q f \le M \, v(Q)$.
5. Se $P$ è una partizione di $Q$, allora $f$ è integrabile su ogni sottoscatola $R$ di $P$, e $\int_Q f = \sum_R \int_R f$.
:::

::: proof
Le dimostrazioni dei punti da 1 a 3 sono quelle del @thm:integral-properties, con le sottoscatole al posto degli intervalli. Il punto 4 segue dal punto 2 e dal punto 2 del @chk:mult-boxes. Per il punto 5, sia $\varepsilon > 0$ e scegliamo una partizione $P'$ con $U(f, P') - L(f, P') < \varepsilon$. Per il @lem:mult-refinement possiamo sostituire $P'$ con il suo raffinamento comune a $P$, quindi possiamo supporre che $P'$ sia un raffinamento di $P$. Le sottoscatole di $P'$ che stanno in una sottoscatola $R$ di $P$ formano una partizione $P'_R$ di $R$, e
$$ L(f, P') = \sum_R L(f, P'_R) , \qquad U(f, P') = \sum_R U(f, P'_R) . $$
Ogni termine $U(f, P'_R) - L(f, P'_R)$ è almeno 0 e la somma di questi termini è minore di $\varepsilon$, quindi ogni termine è minore di $\varepsilon$ e $f$ è integrabile su $R$. I numeri $\int_Q f$ e $\sum_R \int_R f$ stanno entrambi tra $L(f, P')$ e $U(f, P')$, quindi la loro differenza è minore di $\varepsilon$. Poiché $\varepsilon$ è arbitrario, sono uguali.
:::

::: lean thm:mult-integral-properties
:::

::: pitfall pit:mult-bounded-needed
Una funzione deve essere limitata perché le somme dell'@eq:mult-sums siano numeri, e la limitatezza non basta per l'integrabilità. Sia $f(x, y) = 1$ quando $x$ e $y$ sono entrambi razionali e $f(x, y) = 0$ altrimenti, su $Q = [0, 1]^2$. Ogni sottoscatola contiene punti di entrambi i tipi, quindi $L(f, P) = 0$ e $U(f, P) = 1$ per ogni partizione, e $f$ non è integrabile. Questa è la funzione della @prop:ri-dirichlet in due variabili.
:::

::: example ex:mult-midpoint-sum (Una somma di Riemann)
Sia $f(x, y) = e^{x + y}$ su $Q = [0, 1]^2$, diviso in quattro quadrati di lato $\frac12$, e scegliamo il centro di ogni quadrato. I centri hanno $x + y$ uguale a $\frac12$, 1, 1 e $\frac32$, quindi la somma di Riemann è
$$ \tfrac14 \big( e^{1/2} + 2e + e^{3/2} \big) \approx 2.892 . $$
L'integrale è $(e - 1)^2 \approx 2.952$, come si vedrà nella @sec:mult-fubini, quindi questa somma grossolana è già entro $0.07$ dal suo valore.
:::

::: check chk:mult-continuous
1. Sia $f$ continua su $Q$ con $f \ge 0$ e supponi che $f(\mathbf{a}) > 0$ in un punto $\mathbf{a}$ di $Q$. Dimostra che $\int_Q f > 0$.
2. Sia $f(x, y) = x^2 + y^2$ su $Q = [0, 1]^2$. Quanto piccole devono essere le sottoscatole perché $U(f, P) - L(f, P) \le 0.01$? Usa la disuguaglianza $|f(\mathbf{x}) - f(\mathbf{y})| \le 2\sqrt2 \lVert \mathbf{x} - \mathbf{y} \rVert$ su $Q$.
:::
