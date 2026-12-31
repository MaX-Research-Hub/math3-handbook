---
title: La disuguaglianza di Jensen
source: content/P1-probability/04-expectation/07-exp-jensen.md
source_hash: "9973f4da"
translator: agent
reviewed_by: ""
---

La varianza è almeno 0, quindi $\mathbb{E}[X^2] \ge \mathbb{E}[X]^2$ (@prop:variance-formula). Poni $\varphi(x) = x^2$. Allora la disuguaglianza dice $\mathbb{E}[\varphi(X)] \ge \varphi(\mathbb{E}[X])$: la media dei quadrati è almeno il quadrato della media. Lo stesso vale per $|x|$, per $e^x$ e per ogni altra funzione convessa. Per una variabile con due valori, è la definizione di convessità: la corda sta sopra il grafico. Questa sezione lo dimostra per tutte le variabili aleatorie.

## Rette di supporto

Una funzione convessa su un intervallo aperto ha una retta sotto il proprio grafico passante per ogni punto del grafico. Per una funzione derivabile, basta la retta tangente (@prop:convex-second-derivative). La funzione $|x|$ non ha tangente in 0, ma ogni retta $cx$ con $-1 \le c \le 1$ sta sotto il suo grafico e lo tocca in 0. Usiamo le pendenze $s(x, y) = \frac{\varphi(y) - \varphi(x)}{y - x}$ delle corde, come nel @lem:mvt-three-chords.

::: lemma lem:exp-supporting-line (Retta di supporto)
Sia $\varphi$ convessa su un intervallo aperto $I$ (@def:convex-function) e sia $m \in I$. Esiste un numero $c$ tale che
$$ \varphi(x) \ge \varphi(m) + c (x - m) \quad \text{per ogni } x \in I . $$
:::

::: proof
Siano $x < m < y$ punti di $I$; esistono perché $I$ è aperto. Per il @lem:mvt-three-chords, $s(x, m) \le s(x, y) \le s(m, y)$. Quindi ogni pendenza $s(x, m)$ con $x < m$ è al più ogni pendenza $s(m, y)$ con $y > m$. L'insieme delle pendenze $s(x, m)$ con $x < m$ non è vuoto ed è limitato superiormente, quindi ha estremo superiore $c$, e $c \le s(m, y)$ per ogni $y > m$.

Per $x < m$: $s(x, m) \le c$ significa $\varphi(m) - \varphi(x) \le c (m - x)$, cioè $\varphi(x) \ge \varphi(m) + c(x - m)$. Per $y > m$: $s(m, y) \ge c$ significa $\varphi(y) - \varphi(m) \ge c (y - m)$, la stessa disuguaglianza in $y$. In $x = m$ vale un'uguaglianza.
:::

::: lean lem:exp-supporting-line
:::

## La disuguaglianza

::: theorem thm:jensen (Disuguaglianza di Jensen)
Sia $\varphi$ convessa su un intervallo aperto $I$. Sia $X$ una variabile aleatoria integrabile a valori in $I$, tale che $\varphi(X)$ sia integrabile. Allora $\mathbb{E}[X] \in I$, e
$$ \varphi\big(\mathbb{E}[X]\big) \le \mathbb{E}\big[\varphi(X)\big] . $$
Per $\varphi$ concava la disuguaglianza si inverte: $\varphi(\mathbb{E}[X]) \ge \mathbb{E}[\varphi(X)]$.
:::

::: proof
 Prima di tutto, $m = \mathbb{E}[X]$ appartiene a $I = (\alpha, \beta)$. Supponi che $\beta$ sia finito. Allora $X < \beta$, quindi $m \le \beta$ per monotonia. Se $m = \beta$, allora $Y = \beta - X > 0$ ha $\mathbb{E}[Y] = 0$. Per la disuguaglianza di Markov, $\mathbb{P}(Y \ge \frac1n) \le n \, \mathbb{E}[Y] = 0$ per ogni $n$, e per la continuità della probabilità, $\mathbb{P}(Y > 0) = 0$. Questo contraddice $Y > 0$. Quindi $m < \beta$, e nello stesso modo $m > \alpha$ quando $\alpha$ è finito.

Ora prendi il numero $c$ del @lem:exp-supporting-line per il punto $m$. Per ogni esito, $\varphi(X) \ge \varphi(m) + c(X - m)$. Tutti e due i membri sono integrabili, quindi la monotonia e la linearità (@thm:linearity-expectation) danno
$$ \mathbb{E}[\varphi(X)] \ge \varphi(m) + c \, (\mathbb{E}[X] - m) = \varphi(m) . $$
Per $\varphi$ concava, applica questo alla funzione convessa $-\varphi$.
:::

::: lean thm:jensen
:::

La @fig:exp-jensen mostra la dimostrazione. La retta di supporto nella media sta sotto il grafico. La media di $\varphi(X)$ è almeno la media della retta, e la media della retta è il valore della retta in $\mathbb{E}[X]$, che è $\varphi(\mathbb{E}[X])$.

::: figure fig:exp-jensen {fig=p1-jensen width=0.85}
La disuguaglianza di Jensen per $\varphi(x) = e^x$ e $X$ uniforme su $\{0, 1, 2\}$. I tre punti $(x, e^x)$ hanno la loro media (il punto vuoto) sopra il grafico, all'altezza $\mathbb{E}[e^X] \approx 3.70$. Il grafico nella media $\mathbb{E}[X] = 1$ ha altezza $e \approx 2.72$. La retta di supporto in 1 è la tangente, e sta sotto il grafico.
:::

## Esempi

::: example ex:exp-jensen-examples (Conseguenze della disuguaglianza di Jensen)
1. $\varphi(x) = x^2$: $\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$, la varianza è almeno 0.
2. $\varphi(x) = |x|$: $|\mathbb{E}[X]| \le \mathbb{E}[|X|]$, come nella @sec:exp-linearity.
3. $\varphi(x) = e^{tx}$: $e^{t \, \mathbb{E}[X]} \le \mathbb{E}[e^{tX}]$. Il Capitolo 10 usa questa forma per maggiorazioni esponenziali delle code.
4. $\varphi(x) = \frac1x$ su $(0, \infty)$: per $X > 0$, $\frac{1}{\mathbb{E}[X]} \le \mathbb{E}\big[\frac1X\big]$. Questo spiega l'automobile del @pit:exp-g-of-mean: il tempo medio per chilometro è almeno il tempo alla velocità media.
:::

::: example ex:exp-am-gm (Un esempio svolto: le medie di numeri positivi)
Siano $a_1, \ldots, a_n > 0$ e sia $X$ che assume ogni valore $a_k$ con probabilità $\frac1n$. La funzione $\ln$ è concava su $(0, \infty)$, quindi la disuguaglianza di Jensen per funzioni concave dà
$$ \ln\Big(\frac{a_1 + \cdots + a_n}{n}\Big) = \ln \mathbb{E}[X] \ge \mathbb{E}[\ln X] = \frac{\ln a_1 + \cdots + \ln a_n}{n} = \ln \sqrt[n]{a_1 \cdots a_n} . $$
Poiché $\exp$ è crescente, la media aritmetica è almeno la media geometrica. Per una $X$ finita questo è anche la @prop:jensen-finite, con pesi $t_k = \frac1n$.
:::

Un controesempio: senza convessità la disuguaglianza può valere oppure no. Sia $\varphi(x) = x^3$ su $\mathbb{R}$, che non è convessa su $(-\infty, 0)$. Per $X = \pm 1$ con probabilità uguali, $\varphi(\mathbb{E}[X]) = 0 = \mathbb{E}[X^3]$. Per $X$ uguale a $-1$ o $-3$ con probabilità uguali, $\varphi(\mathbb{E}[X]) = -8$ e $\mathbb{E}[X^3] = -14$, quindi la disuguaglianza non vale. Per $X$ uguale a $1$ o $3$, vale.

::: pitfall pit:exp-jensen-direction (Quale membro è maggiore?)
È facile scrivere la disuguaglianza di Jensen nel verso sbagliato. Un controllo rapido: prendi $\varphi(x) = x^2$ e $X = \pm 1$. Allora $\varphi(\mathbb{E}[X]) = 0$ e $\mathbb{E}[\varphi(X)] = 1$. Quindi per $\varphi$ convessa la funzione della media è il membro minore. Controlla inoltre che $\varphi$ sia convessa su un intervallo che contiene tutti i valori di $X$, non solo vicino alla media.
:::

::: check chk:exp-jensen
1. Usa la disuguaglianza di Jensen per confrontare $\mathbb{E}[\sqrt X]$ con $\sqrt{\mathbb{E}[X]}$ per $X \ge 0$.
2. Per $X$ uniforme su $\{1, 2, 3, 4\}$, calcola tutti e due i membri della disuguaglianza di Jensen per $\varphi(x) = x^2$.
3. Trova il numero $c$ del @lem:exp-supporting-line per $\varphi(x) = |x|$ nei punti $m = 2$ e $m = -1$. Per $m = 0$, quali numeri $c$ funzionano?
:::
