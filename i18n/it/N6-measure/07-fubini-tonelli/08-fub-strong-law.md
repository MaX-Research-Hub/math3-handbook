---
title: "Collegamento: la legge forte dei grandi numeri"
source: content/N6-measure/07-fubini-tonelli/08-fub-strong-law.md
source_hash: "1fec3a9e"
translator: agent
reviewed_by: ""
---

P1 ha enunciato la legge forte dei grandi numeri (@thm:strong-law) e l'ha dimostrata solo con momento quarto limitato. Ora abbiamo gli strumenti per la dimostrazione completa. La @fig:fub-strong-law mostra che cosa afferma la legge per le cifre del @thm:fub-binary-digits: per quasi ogni $x$, la frazione di uni tra le prime $n$ cifre tende a $\frac12$.

::: figure fig:fub-strong-law {fig=n6-fub-strong-law width=0.95}
Le medie parziali $(d_1 + \cdots + d_n)/n$ delle cifre binarie di tre numeri casuali $x$, per $n$ da $1$ a $4000$ su scala logaritmica. Si stabilizzano su $\frac12$. Le curve tratteggiate sono $\frac12 \pm \frac{1}{\sqrt n}$, due deviazioni standard della media.
:::

## La dimostrazione di Etemadi {#sec:fub-strong-law-proof link=P1}

### Il teorema

Etemadi trovò una dimostrazione che richiede solo l'indipendenza a due a due [@etemadi1981]. Usa il troncamento, la disuguaglianza di Chebyshev lungo una successione diradata, il lemma di Borel-Cantelli e un trucco con somme monotone.

::: theorem thm:fub-strong-law (Legge forte dei grandi numeri)
Siano $X_1, X_2, \dots$ variabili casuali a due a due indipendenti con la stessa legge e $\mathbb{E}[|X_1|] < \infty$, e sia $\mu = \mathbb{E}[X_1]$. Allora $\frac1n (X_1 + \cdots + X_n) \to \mu$ quasi certamente.
:::

Le variabili indipendenti sono a due a due indipendenti, quindi questo dimostra il @thm:strong-law.

### La dimostrazione

::: proof
Passo 0: possiamo supporre $X_i \ge 0$. Le variabili $X_i^+$ sono di nuovo a due a due indipendenti con la stessa legge, e così le $X_i^-$. Se il teorema vale per entrambe, allora vale per $X_i = X_i^+ - X_i^-$.

Passo 1: troncamento. Sia $Y_i = X_i \mathbf{1}_{\{X_i \le i\}}$ e $T_n = Y_1 + \cdots + Y_n$. Per $t \in (i - 1, i]$ si ha $\mathbb{P}(X_1 > i) \le \mathbb{P}(X_1 > t)$, quindi per la @prop:fub-tail-formula
$$ \sum_{i \ge 1} \mathbb{P}(X_i \ne Y_i) = \sum_{i \ge 1} \mathbb{P}(X_1 > i) \le \int_0^\infty \mathbb{P}(X_1 > t) \, dt = \mathbb{E}[X_1] < \infty . $$
Per la @prop:mct-borel-cantelli, quasi certamente $X_i = Y_i$ per ogni $i$ abbastanza grande. Dunque basta mostrare che $T_n / n \to \mu$ quasi certamente.

Passo 2: le medie. $\mathbb{E}[Y_i] = \mathbb{E}[X_1 \mathbf{1}_{\{X_1 \le i\}}]$ cresce verso $\mu$ per il @thm:mct-monotone. Quindi anche le medie $\mathbb{E}[T_n] / n$ tendono a $\mu$.

Passo 3: una successione diradata. Fissa $\alpha > 1$ e poni $k_n = \lfloor \alpha^n \rfloor$. Le $Y_i$ sono a due a due indipendenti, quindi le loro covarianze sono nulle (@thm:expectation-product-independent), e il @thm:variance-of-sum dà $\operatorname{Var}(T_k) = \sum_{i \le k} \operatorname{Var}(Y_i) \le \sum_{i \le k} \mathbb{E}[Y_i^2]$. Sia $\varepsilon > 0$. Per la disuguaglianza di Chebyshev (@thm:chebyshev-inequality) e scambiando le somme come permette il teorema di Tonelli per termini $\ge 0$,
$$ \sum_{n \ge 1} \mathbb{P}\big(|T_{k_n} - \mathbb{E}[T_{k_n}]| > \varepsilon k_n\big) \le \frac{1}{\varepsilon^2} \sum_{n \ge 1} \frac{1}{k_n^2} \sum_{i \le k_n} \mathbb{E}[Y_i^2] = \frac{1}{\varepsilon^2} \sum_{i \ge 1} \mathbb{E}[Y_i^2] \sum_{n : k_n \ge i} \frac{1}{k_n^2} . $$
Poiché $\alpha^n \ge k_n \ge \frac{\alpha^n}{2}$, la somma interna è al più $\sum_{n : \alpha^n \ge i} 4 \alpha^{-2n} \le \frac{c}{i^2}$ con $c = \frac{4}{1 - \alpha^{-2}}$. Inoltre il teorema di Tonelli per la somma e il valore atteso dà
$$ \sum_{i \ge 1} \frac{\mathbb{E}[Y_i^2]}{i^2} = \mathbb{E}\Big[ X_1^2 \sum_{i \ge \max(X_1, 1)} \frac{1}{i^2} \Big] \le \mathbb{E}\Big[ X_1^2 \cdot \frac{2}{\max(X_1, 1)} \Big] \le 2 \, \mathbb{E}[X_1] < \infty , $$
dove abbiamo usato $\sum_{i \ge j} \frac{1}{i^2} \le \frac{2}{j}$ dove $j$ è il più piccolo intero $\ge \max(X_1, 1)$. Quindi la serie delle probabilità converge e, per la @prop:mct-borel-cantelli, quasi certamente $|T_{k_n} - \mathbb{E}[T_{k_n}]| \le \varepsilon k_n$ per ogni $n$ abbastanza grande. Prendi $\varepsilon = \frac1r$ per $r = 1, 2, \dots$: un'unione numerabile di insiemi di misura nulla ha misura nulla. Con il passo 2, $T_{k_n} / k_n \to \mu$ quasi certamente.

Passo 4: tra i termini della successione. Poiché $Y_i \ge 0$, $T_m$ cresce con $m$. Per $k_n \le m \le k_{n+1}$,
$$ \frac{T_{k_n}}{k_{n+1}} \le \frac{T_m}{m} \le \frac{T_{k_{n+1}}}{k_n} . $$
Per $n \to \infty$, $\frac{k_{n+1}}{k_n} \to \alpha$, quindi quasi certamente $\frac{\mu}{\alpha} \le \liminf_m \frac{T_m}{m} \le \limsup_m \frac{T_m}{m} \le \alpha \mu$. Prendi $\alpha = 1 + \frac1r$ per $r = 1, 2, \dots$. Allora $T_m / m \to \mu$ quasi certamente.
:::

### Numeri normali

Per le cifre di $x \in [0, 1)$, il teorema afferma che $\frac1n (d_1(x) + \cdots + d_n(x)) \to \frac12$ per quasi ogni $x$. Borel lo dimostrò nel 1909 [@borel1909]. I test Go lo verificano per una successione di $2^{20}$ cifre casuali, la cui media dista da $\frac12$ meno di $0.005$. Lo stesso ragionamento per blocchi di cifre, e per ogni base, mostra che quasi ogni numero è normale: ogni blocco di $j$ cifre in base $b$ appare con frequenza $b^{-j}$ (@exr:fub-normal).

::: check chk:fub-strong-law
1. Nel passo 1, perché possiamo sostituire $\mathbb{P}(X_i > i)$ con $\mathbb{P}(X_1 > i)$?
2. Trova $k_1, \dots, k_5$ per $\alpha = 1.5$. Perché la successione $k_n$ è detta diradata?
3. In quali punti la dimostrazione usa che $X_i \ge 0$, dopo il passo 0?
:::
