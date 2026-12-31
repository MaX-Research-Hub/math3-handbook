---
title: Esercizi
source: content/P1-probability/03-random-variables/exercises.md
source_hash: "600de234"
translator: agent
reviewed_by: ""
---

::: exercise exr:rv-cdf-die {level=1}
Sia $X$ il numero mostrato da un dado equilibrato.

1. Trova $F_X(x)$ per ogni reale $x$ e disegna il suo grafico.
2. Usa $F_X$ per trovare $\mathbb{P}(2 < X \le 4)$, $\mathbb{P}(X < 3.5)$ e $\mathbb{P}(X \ge 5)$.
3. Trova la funzione di massa e la funzione di ripartizione di $Y = \lvert X - 3 \rvert$.
:::

::: exercise exr:rv-density-constant {level=1}
Sia $f(x) = c x^2$ per $0 \le x \le 2$ e $f(x) = 0$ altrove.

1. Trova la costante $c$ per cui $f$ è una densità.
2. Trova la funzione di ripartizione $F$ di una variabile aleatoria $X$ con questa densità.
3. Trova $\mathbb{P}(X > 1)$, $\mathbb{P}(X = 1)$ e la mediana di $X$.
:::

::: exercise exr:rv-events-preimage {level=1}
Lancia un dado equilibrato, quindi $\Omega = \{1, 2, \ldots, 6\}$ con probabilità uniforme, e sia $X(\omega) = (\omega - 3)^2$.

1. Elenca i valori di $X$ e trova la sua funzione di massa.
2. Scrivi gli eventi $\{X \le 1\}$, $\{X = 4\}$ e $\{X \in (0.5, 5)\}$ come sottoinsiemi di $\Omega$, e trova le loro probabilità.
3. Trova un boreliano $B$ tale che $\{X \in B\} = \{1, 5\}$. Esiste un boreliano $B$ tale che $\{X \in B\} = \{1\}$?
:::

::: exercise exr:rv-cdf-check {level=1}
Quali delle seguenti funzioni sono funzioni di ripartizione? Per quelle che lo sono, trova i salti e stabilisci se hanno una densità.

1. $F(x) = \frac{1}{1 + e^{-x}}$.
2. $F(x) = 0$ per $x \le 0$ e $F(x) = 1$ per $x > 0$.
3. $F(x) = \frac12 + \frac{1}{\pi} \arctan x$.
4. $F(x) = 0$ per $x < 0$, $F(x) = \frac{1 + x}{4}$ per $0 \le x < 1$, e $F(x) = 1$ per $x \ge 1$.
5. $F(x) = e^{-e^{-x}}$.
:::

::: exercise exr:rv-pmf-constant {level=1}
Sia $p(k) = \frac{c}{k(k + 1)}$ per $k = 1, 2, 3, \ldots$.

1. Trova $c$ in modo che $p$ sia una funzione di massa. Usa $\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$.
2. Per una variabile aleatoria $X$ con funzione di massa $p$, trova $\mathbb{P}(X \ge n)$ per ogni $n \ge 1$.
3. Trova il più piccolo $n$ tale che $\mathbb{P}(X \le n) \ge 0.99$.
:::

::: exercise exr:rv-linear-density {level=2}
Sia $X$ una variabile con funzione di ripartizione $F_X$, e sia $Y = aX + b$ con $a < 0$.

1. Dimostra che $F_Y(y) = 1 - \mathbb{P}\big(X < \frac{y - b}{a}\big)$, e riscrivi questa espressione con $F_X$ e un limite da sinistra.
2. Sia $X$ una variabile con densità continua $f_X$. Dimostra che $f_Y(y) = \frac{1}{\lvert a \rvert} f_X\big(\frac{y - b}{a}\big)$ è una densità di $Y$, per ogni $a \ne 0$.
3. Una densità $f$ è simmetrica quando $f(-x) = f(x)$ per ogni $x$. Dimostra che allora $X$ e $-X$ hanno la stessa distribuzione.
:::

::: exercise exr:rv-square-density {level=2}
Sia $X$ una variabile con densità $f_X$ continua su $\mathbb{R}$, e sia $Y = X^2$.

1. Dimostra che $F_Y(y) = F_X(\sqrt y) - F_X(-\sqrt y)$ per $y \ge 0$.
2. Dimostra che $Y$ ha densità
$$ f_Y(y) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2 \sqrt y} \quad \text{per } y > 0 , $$
e che $f_Y(y) = 0$ per $y \le 0$. Verifica che si ritrova l'@ex:rv-square.
3. Trova la densità di $T^2$, dove $T$ è esponenziale di parametro 1. Qui $f_T$ presenta un salto in 0; spiega perché la formula della parte 2 vale ancora per $y > 0$.
:::

::: exercise exr:rv-max-uniforms {level=2}
Siano $U_1, \ldots, U_n$ variabili aleatorie indipendenti, ognuna uniforme su $[0, 1]$, e siano $M = \max(U_1, \ldots, U_n)$ e $L = \min(U_1, \ldots, U_n)$.

1. Dimostra che $\{M \le x\} = \{U_1 \le x\} \cap \cdots \cap \{U_n \le x\}$, e trova $F_M$ e una densità di $M$.
2. Trova $F_L$ e una densità di $L$. Usa $\{L > x\}$.
3. Per $n = 10$, trova $\mathbb{P}(M > 0.9)$ e $\mathbb{P}(L > 0.1)$.
4. Disegna le densità di $M$ per $n = 1, 2, 5$. Dove si sposta la probabilità al crescere di $n$?
:::

::: exercise exr:rv-products {level=2}
Siano $X$ e $Y$ variabili aleatorie sullo stesso spazio di probabilità.

1. Dimostra che $X^2$ è una variabile aleatoria, scrivendo $\{X^2 \le y\}$ con eventi della forma $\{X \le x\}$ e $\{X < x\}$.
2. Dimostra che $XY$ è una variabile aleatoria. Usa $XY = \frac14 \big( (X + Y)^2 - (X - Y)^2 \big)$ e la @prop:rv-sums.
3. Sia $Y(\omega) \ne 0$ per ogni $\omega$. Dimostra che $X / Y$ è una variabile aleatoria.
:::

::: exercise exr:rv-broken-stick {level=2}
Un bastoncino di lunghezza 1 si spezza in un punto $U$ uniforme su $[0, 1]$. Sia $S$ la lunghezza del pezzo più corto e $L = 1 - S$ la lunghezza del pezzo più lungo.

1. Dimostra che $S$ è uniforme su $[0, \frac12]$ e che $L$ è uniforme su $[\frac12, 1]$.
2. Trova la funzione di ripartizione e una densità del rapporto $R = S / L$.
3. Trova la mediana di $R$. È il rapporto delle mediane di $S$ e $L$?
:::

::: exercise exr:rv-lean-cdf-limits {level=2 lean=true}
In Mathlib, una probabilità su $\mathbb{R}$ è una misura `μ : Measure ℝ` con l'istanza `IsProbabilityMeasure μ`, e `ProbabilityTheory.cdf μ` è la sua funzione di ripartizione. Dimostra le due affermazioni seguenti. La prima è la parte 3 del @thm:cdf-properties; consulta `ProbabilityTheory.tendsto_cdf_atTop` e `ProbabilityTheory.tendsto_cdf_atBot`. Per la seconda, usa il primo limite con un intorno di 1.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) := by
  sorry

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x := by
  sorry
```

Quale teorema di questo capitolo afferma che il punto $x$ della seconda affermazione dà un limite superiore alla mediana $F^{-1}(\frac12)$?
:::

::: lean exr:rv-lean-cdf-limits
:::

::: exercise exr:rv-ecdf-compute {level=2 compute=true}
Scrivi un programma che generi $n$ tempi di attesa con funzione di ripartizione $F(x) = 1 - e^{-x}$ con la trasformazione quantile, e calcoli la distanza $D_n = \sup_x \lvert F_n(x) - F(x) \rvert$ della loro funzione di ripartizione empirica da $F$.

1. Calcola $D_n$ e $\sqrt{n} \, D_n$ per $n = 10, 100, \ldots, 10^5$. Confronta con la tabella della @sec:rv-quantiles.
2. Introduci apposta un errore: usa $-\frac12 \ln(1 - u)$ al posto di $-\ln(1 - u)$. Che cosa succede a $D_n$ al crescere di $n$? Trovane il limite a mano.
3. Spiega perché basta valutare $F_n - F$ nei punti del campione e subito alla loro sinistra.
:::

::: exercise exr:rv-cdf-determines {level=3}
Siano $X$ e $Y$ variabili con la stessa funzione di ripartizione $F$.

1. Dimostra che $\mu_X(I) = \mu_Y(I)$ per ogni intervallo $I$, limitato o no, aperto, chiuso o semiaperto. Usa le formule per gli intervalli della @sec:rv-distribution-functions.
2. Dimostra che $\mu_X(A) = \mu_Y(A)$ per ogni unione finita $A$ di intervalli.
3. Usa la continuità della probabilità per dimostrare che $\mu_X(O) = \mu_Y(O)$ per ogni insieme aperto $O \subseteq \mathbb{R}$.
:::

::: exercise exr:rv-probability-integral {level=3}
Sia $X$ una variabile con funzione di ripartizione continua $F$.

1. Dimostra che $\mathbb{P}(F(X) \le u) = u$ per ogni $u \in (0, 1)$. Suggerimento: sia $x$ il più grande punto tale che $F(x) = u$.
2. Concludi che $F(X)$ è uniforme su $[0, 1]$.
3. Sia $X$ il numero di teste in un lancio di una moneta equilibrata, con $X = 1$ per testa e $X = 0$ per croce. Trova la distribuzione di $F(X)$ e dimostra che non è uniforme.
:::

::: exercise exr:rv-jumps-countable {level=3}
Sia $F$ una funzione di ripartizione.

1. Dimostra che per ogni $n \ge 1$, $F$ ha al più $n$ salti di altezza maggiore di $\frac1n$.
2. Concludi che l'insieme dei punti in cui $F$ non è continua è finito o numerabile.
3. Dai un esempio di funzione di ripartizione che ha un salto in ogni numero razionale.
:::

::: exercise exr:rv-halflines-other {level=3}
Sia $(\Omega, \mathcal{F})$ uno spazio misurabile e $X : \Omega \to \mathbb{R}$ una funzione.

1. Dimostra che $X$ è misurabile se e solo se $\{X < x\} \in \mathcal{F}$ per ogni $x \in \mathbb{R}$.
2. Dimostra la stessa cosa con $\{X > x\}$ al posto di $\{X < x\}$.
3. Dimostra che basta sapere che $\{X \le q\} \in \mathcal{F}$ per ogni numero razionale $q$.
:::

::: exercise exr:rv-quantile-properties {level=3}
Sia $F$ una funzione di ripartizione con funzione quantile $F^{-1}$.

1. Dimostra che $F^{-1}$ è non decrescente e continua a sinistra.
2. Dimostra che $F^{-1}(F(x)) \le x$ per ogni $x$ con $0 < F(x) < 1$, e trova un esempio in cui la disuguaglianza è stretta.
3. Dimostra che $F(F^{-1}(u)) = u$ per ogni $u \in (0, 1)$ se e solo se $F$ è continua.
4. Sia $X$ una variabile con funzione di ripartizione $F$. Dimostra che $\mathbb{P}(F^{-1}(F(X)) = X) = 1$.
:::

::: exercise exr:rv-cantor {level=4 source=cantor1884}
Lancia una moneta equilibrata all'infinito, come nel @thm:cp-coin-tossing. Sia $B_k = 1$ se il lancio $k$ dà testa e $B_k = 0$ altrimenti, e sia
$$ X = \sum_{k=1}^{\infty} \frac{2 B_k}{3^k} . $$
In base 3 le cifre di $X$ sono 0 e 2, scelte dalla moneta.

1. Dimostra che $X$ è una variabile aleatoria a valori in $[0, 1]$.
2. Sia $C_n$ l'unione dei $2^n$ intervalli chiusi di lunghezza $3^{-n}$ che restano dopo $n$ passi di rimozione del terzo centrale da $[0, 1]$. Dimostra che $\mathbb{P}(X \in C_n) = 1$ per ogni $n$.
3. Dimostra che $\mathbb{P}(X = x) = 0$ per ogni $x$, quindi $F_X$ è continua.
4. Dimostra che $X$ non ha densità. Suggerimento: se $f$ fosse una densità, confronta $\int_{C_n} f$ con la lunghezza totale $(\frac23)^n$ di $C_n$.
5. Dimostra che $F_X$ è la funzione della @fig:rv-cantor: per $x = \sum_k 2 b_k 3^{-k}$ con $b_k \in \{0, 1\}$, $F_X(x) = \sum_k b_k 2^{-k}$.
:::

## Parliamone

- Una variabile aleatoria non è né casuale né una variabile. Spiega il nome a qualcuno che conosce le funzioni, e di' che cosa c'è di casuale.
- Due studenti rispondono alla domanda «qual è la distribuzione della somma di due dadi?». Uno disegna una tabella di 11 probabilità, l'altro una funzione a gradini. Sono tutte e due risposte complete? Quale useresti per trovare $\mathbb{P}(S \le 7)$ e quale per trovare $\mathbb{P}(S = 7)$?
- La distribuzione di Cantor è continua ma non ha densità. Ha importanza per le applicazioni che esistano distribuzioni di questo tipo? Pensa a una misura che un computer memorizza con un numero finito di cifre.
- La trasformazione quantile converte un numero uniforme in un numero con qualsiasi distribuzione. Perché i programmi usano anche altri metodi per alcune distribuzioni? Pensa alle distribuzioni la cui funzione quantile non ha una formula chiusa.
