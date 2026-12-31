---
title: Consistenza
source: content/P2-statistics/03-point-estimation/03-pest-consistency.md
source_hash: "50615a56"
translator: agent
reviewed_by: ""
---

Uno stimatore calcolato da un campione piccolo può essere lontano dal valore vero, per quanto sia buono. Ma più dati dovrebbero aiutare. Se Lan continua ad aggiungere osservazioni, la stima dovrebbe assestarsi vicino al valore vero, e dovrebbe farlo qualunque sia il valore vero. La @fig:pest-consistency mostra tre esecuzioni dello stimatore della varianza $\hat\sigma_n^2$ per dati esponenziali con varianza 1. Al crescere di $n$ si avvicinano a 1 dentro un imbuto di larghezza proporzionale a $\frac{1}{\sqrt n}$.

::: figure fig:pest-consistency {fig=p2-pest-consistency width=0.75}
Tre andamenti di $\hat\sigma_n^2$, la varianza con divisore $n$, per $n = 2, \dots, 1000$, da osservazioni esponenziali indipendenti con tasso 1, così che $\sigma^2 = 1$. Le curve grigie $1 \pm 2\sqrt{8/n}$, disegnate da $n = 50$, indicano circa due errori standard, perché $\operatorname{Var} \hat\sigma_n^2 \approx \frac{8}{n}$ per questa legge.
:::

## Stimatori consistenti

Uno stimatore è ora una successione $T_n = t_n(X_1, \dots, X_n)$, una per ogni dimensione del campione. Usiamo la [[convergence-in-probability|convergenza in probabilità]] di P1 (@def:convergence-in-probability), sotto ogni legge del modello.

::: definition def:pest-consistent (Stimatore consistente)
Una successione di stimatori $T_n$ di $g(\theta)$ è uno **stimatore consistente** di $g(\theta)$, o è consistente, quando, per ogni $\theta \in \Theta$ e ogni $\varepsilon > 0$,
$$ \lim_{n \to \infty} P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) = 0 . $$
È **fortemente consistente** quando $T_n \to g(\theta)$ quasi certamente sotto $P_\theta$, per ogni $\theta$ (@def:almost-sure-convergence).
:::

::: lean def:pest-consistent
:::

La consistenza forte implica la consistenza (@prop:as-implies-probability). In questo libro «consistente» senza specificazione significa il primo tipo. La condizione deve valere per ogni $\theta$, come per la non distorsione, perché non sappiamo quale $\theta$ sia quello vero. La consistenza è una richiesta debole: non dice niente sulla grandezza dell'errore per un dato $n$.

## Consistenza dall'errore quadratico medio

Il primo metodo usa l'idea di Chebyshev: un errore quadratico medio piccolo lascia poco spazio a errori grandi.

::: proposition prop:pest-mse-consistent (Errore quadratico medio e consistenza)
Se $\operatorname{MSE}_{T_n}(\theta) \to 0$ per $n \to \infty$ per ogni $\theta \in \Theta$, allora $T_n$ è consistente per $g(\theta)$. La condizione vale esattamente quando la distorsione e la varianza di $T_n$ tendono tutte e due a 0, per ogni $\theta$.
:::

::: proof
Fissa $\theta$ e $\varepsilon > 0$. La disuguaglianza di Markov (@thm:markov-inequality) applicata a $(T_n - g(\theta))^2$ dà
$$ P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) \le P_\theta \big( (T_n - g(\theta))^2 \ge \varepsilon^2 \big) \le \frac{\operatorname{MSE}_{T_n}(\theta)}{\varepsilon^2} \to 0 . $$
Per il @thm:pest-bias-variance l'errore quadratico medio è la somma dei due termini $\operatorname{Var}_\theta T_n \ge 0$ e $b_{T_n}(\theta)^2 \ge 0$, e una somma di due termini non negativi tende a 0 esattamente quando lo fanno tutti e due.
:::

::: lean prop:pest-mse-consistent
:::

::: example ex:pest-mse-consistent-cases
1. Se le $X_i$ hanno varianza $\sigma^2 < \infty$, allora $\bar X_n$ è non distorto con varianza $\frac{\sigma^2}{n} \to 0$, quindi è consistente per la media. Questa è la legge debole dei grandi numeri (@thm:weak-law) per leggi con varianza finita.
2. Per un campione normale, $S_n^2$ ha errore quadratico medio $\frac{2\sigma^4}{n-1}$, e $\hat\sigma_n^2$ ha $\frac{2n-1}{n^2}\sigma^4$ (@prop:pest-s2-mse). Tutti e due tendono a 0, quindi tutti e due gli stimatori sono consistenti.
3. Nel modello uniforme, $M_n$ ha distorsione $-\frac{\theta}{n+1}$ e varianza $\frac{n\theta^2}{(n+1)^2(n+2)}$, quindi è consistente per $\theta$, benché sia distorto per ogni $n$.
:::

Il terzo caso mostra che uno stimatore distorto può essere consistente. Basta che la distorsione tenda a zero. Uno stimatore così si dice asintoticamente non distorto.

## Consistenza dalla legge dei grandi numeri

Il secondo metodo non ha bisogno di alcuna varianza. Per la legge forte dei grandi numeri (@thm:strong-law), se $E_\theta |X_1|^k < \infty$, allora il $k$-esimo momento campionario converge:
$$ \hat m_k = \frac1n \sum_{i=1}^n X_i^k \to E_\theta X_1^k \quad \text{quasi certamente.} $$
Quindi ogni [[moment|momento]] campionario è uno stimatore fortemente consistente del momento corrispondente della legge. La maggior parte degli stimatori è funzione di diversi momenti campionari, e il lemma seguente dice che queste funzioni conservano la consistenza.

::: lemma lem:pest-continuous-map (Le funzioni continue conservano la consistenza)
Siano $U_n$ e $V_n$ variabili aleatorie con $U_n \to a$ e $V_n \to b$ in probabilità, per numeri $a$ e $b$. Se $h$ è una funzione su $\mathbb{R}^2$ continua in $(a, b)$, allora $h(U_n, V_n) \to h(a, b)$ in probabilità. Lo stesso vale per la convergenza quasi certa, e per un numero qualsiasi di successioni.
:::

::: proof
Sia $\varepsilon > 0$. Per continuità esiste un $\delta > 0$ tale che $|h(u, v) - h(a, b)| \le \varepsilon$ ogni volta che $|u - a| < \delta$ e $|v - b| < \delta$. Quindi l'evento $\{|h(U_n, V_n) - h(a, b)| > \varepsilon\}$ è contenuto in $\{|U_n - a| \ge \delta\} \cup \{|V_n - b| \ge \delta\}$, e
$$ \mathbb{P} \big( |h(U_n, V_n) - h(a, b)| > \varepsilon \big) \le \mathbb{P}(|U_n - a| \ge \delta) + \mathbb{P}(|V_n - b| \ge \delta) \to 0 . $$
Per la convergenza quasi certa, fissa un esito $\omega$ con $U_n(\omega) \to a$ e $V_n(\omega) \to b$. Allora $h(U_n(\omega), V_n(\omega)) \to h(a, b)$ per continuità, e questi esiti hanno probabilità 1. Con più successioni servono solo più termini nell'unione.
:::

::: lean lem:pest-continuous-map
:::

::: example ex:pest-variance-consistent
Siano $X_1, X_2, \dots$ un campione da una qualsiasi legge con varianza finita $\sigma^2$. Allora $\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 = \hat m_2 - \hat m_1^2$. Qui $\hat m_2 \to \sigma^2 + \mu^2$ e $\hat m_1 \to \mu$ quasi certamente, e $h(u, v) = u - v^2$ è continua, quindi $\hat\sigma_n^2 \to \sigma^2$ quasi certamente. Allora anche $S_n^2 = \frac{n}{n-1} \hat\sigma_n^2 \to \sigma^2$, e $S_n = \sqrt{S_n^2} \to \sigma$ perché la radice quadrata è continua. Questa dimostrazione richiede solo $E X_1^2 < \infty$. Per la legge esponenziale con tasso 1, il quarto momento centrale è 9, e $\operatorname{Var} \hat\sigma_n^2$ è circa $\frac{9 - 1}{n} = \frac{8}{n}$, la larghezza dell'imbuto nella @fig:pest-consistency.
:::

## La consistenza richiede identificabilità

Supponi che $\theta \ne \theta'$ abbiano la stessa legge, $P_\theta = P_{\theta'}$, e che $g(\theta) \ne g(\theta')$. Allora nessuno stimatore di $g$ è consistente. Infatti poni $\varepsilon = \frac13 |g(\theta) - g(\theta')|$. I due eventi $A_n = \{|T_n - g(\theta)| \le \varepsilon\}$ e $B_n = \{|T_n - g(\theta')| \le \varepsilon\}$ sono disgiunti, e ognuno ha la stessa probabilità sotto $P_\theta$ che sotto $P_{\theta'}$. La consistenza darebbe $P_\theta(A_n) \to 1$ e $P_{\theta'}(B_n) = P_\theta(B_n) \to 1$, quindi $P_\theta(A_n \cup B_n) \to 2$, il che è impossibile. Nel modello dei pesci della miscela di Tom (@ex:pest-mixture-labels), nessuno stimatore può stimare in modo consistente $\lambda$ su tutto $(0, 1) \times \mathbb{R}^2$.

::: pitfall pit:pest-fisher-consistency (Due significati di consistenza)
R. A. Fisher introdusse la parola nel 1922 con un significato diverso. Chiedeva che la statistica, calcolata su tutta la popolazione, fosse uguale al parametro [@fisher1922, p. 309]. Questa è una condizione sulla regola applicata alla legge stessa, ora chiamata consistenza di Fisher. P2 usa la definizione di questa sezione. Per funzioni di momenti campionari i due significati coincidono, per il @lem:pest-continuous-map. In generale sono condizioni diverse, quindi controlla quale delle due intende il testo che leggi.
:::

::: check chk:pest-consistency
1. La prima osservazione $X_1$ è uno stimatore consistente della media $\mu$? Perché sì o perché no?
2. Siano $X_1, X_2, \dots$ variabili di Bernoulli indipendenti con parametro $p$. Dimostra che $\bar X_n (1 - \bar X_n)$ è consistente per $p(1 - p)$.
3. Dimostra che $\frac{n}{n+3}\bar X_n + \frac{5}{n}$ è consistente per $\mu$ quando la varianza è finita.
:::
