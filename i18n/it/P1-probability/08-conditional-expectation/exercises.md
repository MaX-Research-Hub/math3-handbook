---
title: Esercizi
source: content/P1-probability/08-conditional-expectation/exercises.md
source_hash: "c0c7dd22"
translator: agent
reviewed_by: ""
---

::: exercise exr:ce-table {level=1}
La coppia $(X, Y)$ ha la seguente funzione di massa congiunta.

| | $y = 0$ | $y = 1$ | $y = 2$ |
| --- | --- | --- | --- |
| $x = 0$ | 0.1 | 0.2 | 0.1 |
| $x = 1$ | 0.2 | 0.1 | 0.3 |

1. Trova $p_{Y \mid X}(\cdot \mid 0)$ e $p_{Y \mid X}(\cdot \mid 1)$.
2. Trova $\mathbb{E}[Y \mid X = x]$ per $x = 0, 1$, scrivi $\mathbb{E}[Y \mid X]$ come funzione di $X$ e verifica la regola della torre.
3. Trova $p_{X \mid Y}(\cdot \mid 2)$.
4. Sono $X$ e $Y$ indipendenti?
:::

::: exercise exr:ce-density {level=1}
Sia $(X, Y)$ con densità $x + y$ sul quadrato $[0, 1]^2$.

1. Trova $f_X$ e $f_{Y \mid X}(\cdot \mid x)$.
2. Trova $\mathbb{E}[Y \mid X = x]$ e verifica la regola della torre.
3. Trova $\mathbb{P}(Y > \frac12 \mid X = 0)$ e $\mathbb{P}(Y > \frac12 \mid X = 1)$.
:::

::: exercise exr:ce-dice {level=1}
Lancia due dadi equilibrati $X_1$ e $X_2$ e poni $S = X_1 + X_2$.

1. Trova $\mathbb{E}[S \mid X_1]$ e $\operatorname{Var}(S \mid X_1)$.
2. Trova la legge condizionata di $X_1$ dato $S = 9$.
3. Spiega perché $\mathbb{E}[X_1 \mid S] = \mathbb{E}[X_2 \mid S]$ e deduci che $\mathbb{E}[X_1 \mid S] = \frac{S}{2}$.
:::

::: exercise exr:ce-two-heads {level=2}
Lancia una moneta equilibrata finché non escono due teste di fila e sia $T$ il numero di lanci.

1. Condiziona al primo lancio e, quando il primo è testa, al secondo, per mostrare che $m = \mathbb{E}[T]$ soddisfa $m = \frac12 (1 + m) + \frac14 \cdot 2 + \frac14 (2 + m)$. Trova $m$.
2. Dimostra che $\mathbb{P}(T > 2k) \le (\frac34)^k$, da cui $m < \infty$.
3. Trova il numero medio di lanci finché escono testa e poi croce, di seguito. Perché è minore?
4. Trova $\mathbb{E}[T]$ per una moneta con probabilità di testa $p$.
:::

::: exercise exr:ce-normal-regression {level=2}
Le altezze $X$ dei padri e $Y$ dei loro figli adulti hanno una legge normale bivariata con medie 175 cm, deviazioni standard 7 cm e correlazione $\rho = 0.5$.

1. Un padre è alto 189 cm. Trova l'altezza media del figlio e la sua deviazione standard condizionata.
2. Trova la probabilità che il figlio sia più alto del padre, dato $X = 189$. Usa $\Phi(1.15) \approx 0.875$.
3. Un figlio è alto 189 cm. Trova l'altezza media del padre.
4. Spiega perché le parti 1 e 3 non sono in contraddizione tra loro.
:::

::: exercise exr:ce-binning-sim {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/condmean` della @sec:ce-densities.

1. Il punto $(X, Y)$ con $Y \ge 0$ ha densità $\frac2\pi$ sulla metà superiore del disco unitario. Dimostra che per $-1 \le a < b \le 1$,
$$ \mathbb{E}[Y \mid a \le X < b] = \frac{\int_a^b (1 - x^2) \, dx}{2 \int_a^b \sqrt{1 - x^2} \, dx} . $$
2. Esegui la stima con $10^3$ e con $10^5$ punti e 10 intervalli. Come cambia l'errore massimo sugli intervalli e perché?
3. Usa 50 intervalli con $10^5$ punti. Quali intervalli sono peggiori e perché?
4. Modifica il programma per stimare $\mathbb{E}[\,|X| \mid Y = y]$ per intervalli di $Y$ e trova la funzione esatta.
:::

::: exercise exr:ce-lean-tower {level=2 lean=true}
In Mathlib, il valore atteso condizionato di `Y` rispetto a una σ-algebra `m` è `P[Y | m]`, in `MeasureTheory.condExp`, come nella @def:ce-general con la σ-algebra `m` al posto di $\sigma(X)$. La condizione `hm : m ≤ m₀` dice che `m` è una parte della σ-algebra degli eventi. La regola della torre è il teorema `MeasureTheory.integral_condExp`. Completa la dimostrazione.

```lean
open MeasureTheory

example {Ω : Type*} [m₀ : MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (m : MeasurableSpace Ω) (hm : m ≤ m₀) (Y : Ω → ℝ) :
    ∫ ω, (P[Y | m]) ω ∂P = ∫ ω, Y ω ∂P := by
  sorry
```
:::

::: lean exr:ce-lean-tower
:::

::: exercise exr:ce-prediction {level=2}
Siano $\mathbb{E}[X^2]$ e $\mathbb{E}[Y^2]$ finiti, con $\operatorname{Var}(X) > 0$.

1. Dimostra che $\mathbb{E}[(Y - a - bX)^2]$ è minimo per $b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$ e $a = \mathbb{E}[Y] - b \, \mathbb{E}[X]$, e che il valore minimo è $\operatorname{Var}(Y)(1 - \rho^2)$, dove $\rho$ è la correlazione.
2. Dimostra che se $\mathbb{E}[Y \mid X] = \alpha + \beta X$ per certe costanti $\alpha$ e $\beta$, allora $\alpha = a$ e $\beta = b$.
3. Trova il miglior predittore lineare di $Y$ da $X$ per i quattro lanci della @sec:ce-discrete.
:::

::: exercise exr:ce-poisson-split {level=2}
Un negozio ha $N$ clienti in una giornata, con $N$ di legge di Poisson con media $\lambda$ (@def:poisson). Ogni cliente acquista qualcosa con probabilità $p$, indipendentemente dagli altri e da $N$. Siano $K$ il numero di chi compra e $L = N - K$, e sia $q = 1 - p$.

1. Dimostra che $\mathbb{P}(K = k, L = l) = e^{-p\lambda} \frac{(p\lambda)^k}{k!} \cdot e^{-q\lambda} \frac{(q\lambda)^l}{l!}$. Che cosa ci dice questo su $K$ e $L$?
2. Trova $\mathbb{E}[K \mid N]$ e $\mathbb{E}[N \mid K]$.
:::

::: exercise exr:ce-general-check {level=2}
Sia $U$ uniforme su $(0, 1)$ e $W = \max(U, \frac12)$, come nell'@ex:ce-general-examples.

1. Verifica la proprietà 2 della @def:ce-general per la versione $g(W)$ di $\mathbb{E}[U \mid W]$ data lì.
2. Poni $\tilde g = g$ tranne nel punto $0.7$, dove $\tilde g(0.7) = 5$. Anche $\tilde g(W)$ è una versione?
3. Puoi modificare $g$ nel punto $\frac12$ ottenendo comunque una versione?
:::

::: exercise exr:ce-variance-zero {level=2}
Sia $\mathbb{E}[Y^2] < \infty$ e sia $X$ discreta oppure sia $(X, Y)$ con densità congiunta.

1. Dimostra che $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2]$.
2. Deduci che $\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$ esattamente quando $Y = \mathbb{E}[Y \mid X]$ con probabilità 1.
:::

::: exercise exr:ce-slice-limit {level=3}
Sia $(X, Y)$ con densità congiunta $f$, sia $y$ un numero e sia $x$ un punto con $f_X(x) > 0$. Supponi che $f_X$ e la funzione $F(s) = \int_{-\infty}^{y} f(s, t) \, dt$ siano continue in $x$. Dimostra che
$$ \lim_{h \to 0^+} \mathbb{P}(Y \le y \mid x \le X \le x + h) = \int_{-\infty}^{y} f_{Y \mid X}(t \mid x) \, dt . $$
:::

::: exercise exr:ce-random-sum-variance {level=3}
1. Sia $N$ di legge di Poisson con media $\lambda$, indipendente dai termini indipendenti $X_1, X_2, \dots$, che hanno tutti la stessa legge con $\mathbb{E}[X_1^2] < \infty$. Dimostra che $\operatorname{Var}(S) = \lambda \, \mathbb{E}[X_1^2]$ per $S = X_1 + \cdots + X_N$.
2. Lancia una moneta equilibrata, sia $X_i$ l'indicatrice di testa al lancio $i$ e sia $N$ il lancio della prima testa. Dimostra che $N$ è un tempo d'arresto e che $S = 1$. Confronta $\operatorname{Var}(S)$ con $\mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$.
3. Spiega quale passaggio della dimostrazione del @thm:wald-identity non vale nella parte 2.
:::

::: exercise exr:ce-wald-proof {level=3}
Siano $X_1, X_2, \dots$ indipendenti con la stessa legge e media $\mu$, e sia $N$ un tempo d'arresto: per ogni $n$, l'evento $\{N = n\}$ è determinato da $X_1, \dots, X_n$.

1. Dimostra che $\{N \ge i\}$ è indipendente da $X_i$.
2. Sia $N \le m$ per un numero $m$. Dimostra $\mathbb{E}[S] = \mathbb{E}[N] \mu$ da $S = \sum_{i=1}^{m} X_i \mathbf{1}_{\{N \ge i\}}$.
3. Siano le $X_i$ non negative e $\mathbb{E}[N] < \infty$, senza vincoli su $N$. Applica la parte 2 a $\min(N, m)$ e fai tendere $m \to \infty$.
:::

::: exercise exr:ce-mean-independence {level=3}
Diciamo che $Y$ è indipendente in media da $X$ quando $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$. Sia $X$ discreta e siano $X$ e $Y$ con momenti secondi finiti.

1. Dimostra che l'indipendenza implica l'indipendenza in media.
2. Dimostra che l'indipendenza in media implica $\operatorname{Cov}(X, Y) = 0$.
3. Sia $X$ uniforme su $\{-1, 0, 1\}$ e $Y = X^2$. Dimostra che $\operatorname{Cov}(X, Y) = 0$, ma che $Y$ non è indipendente in media da $X$. $X$ è indipendente in media da $Y$?
4. Usa l'esempio dopo la @prop:independent-conditioning per mostrare che la prima implicazione non è invertibile.
:::

::: exercise exr:ce-conditional-jensen {level=3}
Sia $X$ discreta, sia $\varphi$ convessa su $\mathbb{R}$ e siano definite le medie di $Y$ e $\varphi(Y)$.

1. Dimostra la disuguaglianza di Jensen condizionata $\varphi(\mathbb{E}[Y \mid X]) \le \mathbb{E}[\varphi(Y) \mid X]$.
2. Deduci $\mathbb{E}\big[\mathbb{E}[Y \mid X]^2\big] \le \mathbb{E}[Y^2]$ e $\mathbb{E}\big[|\mathbb{E}[Y \mid X]|\big] \le \mathbb{E}[|Y|]$.
3. Confronta la parte 2 con la @fig:ce-projection.
:::

::: exercise exr:ce-borel-kolmogorov {level=4 source=kolmogorov1933}
Questo esercizio sviluppa il paradosso dell'@rem:ce-borel-kolmogorov, che Kolmogorov spiegò nel 1933 [@kolmogorov1933, Capitolo V]. Un punto è uniforme sulla sfera unitaria, con longitudine $\Lambda \in [-\pi, \pi)$ e latitudine $\Phi \in [-\frac\pi2, \frac\pi2]$.

1. Il punto $(\cos\varphi \cos\lambda, \cos\varphi \sin\lambda, \sin\varphi)$ si sposta di $\cos \varphi \, d\lambda$ e $d\varphi$ quando gli angoli variano di $d\lambda$ e $d\varphi$. Spiega perché la coppia $(\Lambda, \Phi)$ ha densità $\frac{1}{4\pi} \cos \varphi$.
2. Trova la legge condizionata di $\Lambda$ dato $|\Phi| < \varepsilon$ e il suo limite per $\varepsilon \to 0$.
3. Trova la legge condizionata di $\Phi$ dato $|\Lambda| < \varepsilon$ e il suo limite.
4. Ruota la sfera in modo che la circonferenza massima della parte 3 diventi l'equatore. Descrivi le due famiglie di eventi delle parti 2 e 3 nella nuova configurazione e spiega le risposte diverse.
5. Un dispositivo misura la latitudine del punto con un piccolo errore e riporta «sull'equatore». Quale risposta si applica? E se il dispositivo misurasse la longitudine e riportasse «sul meridiano»?
:::

## Parliamone

- Spiega a qualcuno, con il dado e le monete, perché la media delle medie di gruppo è la media generale. Quando una media semplice delle medie di gruppo dà la risposta sbagliata?
- Discuti con un compagno: una scuola riporta che i suoi studenti migliorano meno nel secondo anno che nel primo e un giornale dà la colpa ai docenti. Come potrebbe spiegare il fenomeno la regressione verso la media? Quali dati servirebbero per chiarire la questione?
- Discuti in gruppo il paradosso di Borel e Kolmogorov. «Un punto uniforme su una circonferenza massima» è una descrizione ben posta? Ogni componente del gruppo difenda una risposta.
