---
title: Test UMP
source: content/P2-statistics/06-hypothesis-tests/04-hyt-ump.md
source_hash: "1b99d774"
translator: agent
reviewed_by: ""
---

Il lemma di Neyman-Pearson confronta due leggi semplici. Le alternative reali sono composte: il secondo farmaco aumenta il sonno, ma non si sa quanto. Nell'@ex:hyt-np-normal il test migliore contro $\mu = \mu_1$ non dipendeva da $\mu_1$, quindi un solo test era il migliore contro ogni $\mu_1 > 0$ contemporaneamente. In questa sezione diamo un nome a questa proprietà e stabiliamo quando vale.

::: definition def:hyt-ump (Test UMP)
Sia $\phi$ un test di livello $\alpha$ per $H_0 : \theta \in \Theta_0$. Il test $\phi$ è un **test uniformemente più potente** di livello $\alpha$ quando $E_\theta \phi(X) \ge E_\theta \psi(X)$ per ogni $\theta \in \Theta_1$ e per ogni test $\psi$ di livello $\alpha$.
:::

::: lean def:hyt-ump
:::

In breve si scrive UMP, dall'inglese *uniformly most powerful*. Un test UMP ha la potenza massima tra tutti i test di livello $\alpha$ in ogni punto dell'alternativa. Un test così può non esistere; quando esiste, la scelta del test è risolta.

## Rapporto di verosimiglianza monotono

::: definition def:hyt-mlr (Rapporto di verosimiglianza monotono)
Sia $\Theta \subseteq \mathbb R$. La famiglia $\{f_\theta : \theta \in \Theta\}$ ha un **rapporto di verosimiglianza monotono** nella statistica $T$ quando, per ogni $\theta < \theta'$, esiste una funzione non decrescente $g$ a valori in $[0, \infty]$ tale che
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = g\bigl(T(x)\bigr) $$
per ogni $x$ in cui $f_\theta(x)$ e $f_{\theta'}(x)$ non sono tutte e due nulle.
:::

::: lean def:hyt-mlr
:::

Il rapporto indica di quanto $\theta'$ spiega meglio i dati rispetto a $\theta$. In una famiglia con rapporto di verosimiglianza monotono, un valore più grande di $T$ favorisce sempre il parametro più grande.

Ogni famiglia esponenziale a un parametro del Capitolo 3 ha questa proprietà. Sia $f_\theta(x) = h(x) \exp\bigl(\eta(\theta) T(x) - A(\theta)\bigr)$ con $\eta$ crescente (@def:pest-exponential-family). Allora
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = \exp\Bigl(\bigl(\eta(\theta') - \eta(\theta)\bigr) T(x) - A(\theta') + A(\theta)\Bigr) , $$
che cresce in $T(x)$, poiché $\eta(\theta') > \eta(\theta)$. Per $n$ estrazioni indipendenti, la statistica è $\sum_i T(x_i)$, la statistica sufficiente della famiglia. Quindi il $p$ binomiale, il $\lambda$ di Poisson e la media normale hanno tutti un rapporto di verosimiglianza monotono nella somma dei dati (@fig:hyt-mlr). Per il tasso esponenziale, $\eta(\lambda) = -\lambda$ è decrescente, e la statistica è $-\sum_i x_i$.

::: figure fig:hyt-mlr {fig=p2-hyt-mlr width=1}
I rapporti di verosimiglianza $\frac{f_\theta(x)}{f_{1/2}(x)}$ della legge binomiale con $n = 10$, su scala logaritmica, per $\theta = 0.6$, 0.7 e 0.8. Ogni rapporto cresce in $x$; un $\theta$ più grande dà una retta più ripida, che raggiunge 110 in $x = 10$ per $\theta = 0.8$.
:::

La famiglia può anche non essere esponenziale. Per un campione dalla legge uniforme su $(0, \theta)$, $f_\theta(x) = \theta^{-n} \mathbf 1\{\max_i x_i \le \theta\}$ per $x_i$ positivi. Per $\theta < \theta'$, il rapporto è $(\frac{\theta}{\theta'})^n$ quando $\max_i x_i \le \theta$ e $\infty$ quando $\theta < \max_i x_i \le \theta'$. È non decrescente in $T = \max_i x_i$.

::: theorem thm:hyt-karlin-rubin (Karlin-Rubin)
Supponi che la famiglia abbia un rapporto di verosimiglianza monotono in $T$, e testa $H_0 : \theta \le \theta_0$ contro $H_1 : \theta > \theta_0$ al livello $\alpha \in (0, 1)$. Sia
$$ \phi^*(x) = \begin{cases} 1 & \text{se } T(x) > c , \\ \gamma & \text{se } T(x) = c , \\ 0 & \text{se } T(x) < c , \end{cases} $$
con $c$ e $\gamma$ scelti in modo che $E_{\theta_0} \phi^*(X) = \alpha$. Supponi che le funzioni $g$ della @def:hyt-mlr siano finite in $c$. Allora la funzione di potenza di $\phi^*$ è non decrescente e $\phi^*$ è un test UMP di livello $\alpha$.
:::

::: proof
I valori $c$ e $\gamma$ esistono per il ragionamento della parte 1 del @thm:hyt-neyman-pearson, applicata alla legge di $T$ sotto $\theta_0$.

Fissa $\theta' < \theta''$ e sia $g$ la funzione non decrescente tale che $\frac{f_{\theta''}}{f_{\theta'}} = g(T)$. Estendi $g$ a una funzione non decrescente su tutto $\mathbb R$ e sia $k = g(c)$. Se $g(T(x)) > k$, allora $T(x) > c$, poiché $T(x) \le c$ darebbe $g(T(x)) \le g(c)$; quindi $\phi^*(x) = 1$. Allo stesso modo, $g(T(x)) < k$ implica $T(x) < c$ e $\phi^*(x) = 0$. Quindi $\phi^*$ ha la forma della parte 2 del @thm:hyt-neyman-pearson per la coppia $\theta'$, $\theta''$, con ampiezza $\alpha' = E_{\theta'} \phi^*$.

Prima, la funzione di potenza. Il test costante $\phi \equiv \alpha'$ ha ampiezza $\alpha'$ sotto $\theta'$ e potenza $\alpha'$ sotto $\theta''$. La parte 2 del lemma dà $E_{\theta''} \phi^* \ge \alpha' = E_{\theta'} \phi^*$. Quindi la funzione di potenza $\beta$ è non decrescente, e l'ampiezza di $\phi^*$ per $H_0$ è $\sup_{\theta \le \theta_0} \beta(\theta) = \beta(\theta_0) = \alpha$.

Poi, la proprietà UMP. Sia $\psi$ un test di livello $\alpha$ per $H_0$ e sia $\theta_1 > \theta_0$. Allora $E_{\theta_0} \psi \le \alpha$, e la parte 2 del lemma per la coppia $\theta_0$, $\theta_1$ dà $E_{\theta_1} \phi^* \ge E_{\theta_1} \psi$.
:::

::: lean thm:hyt-karlin-rubin
:::

Samuel Karlin e Herman Rubin studiarono le famiglie con rapporto di verosimiglianza monotono nel 1956, e il teorema porta i loro nomi [@karlin1956]. L'ipotesi che $g$ sia finita in $c$ esclude solo casi limite, come la famiglia uniforme, che l'@exr:hyt-uniform-ump tratta direttamente.

In una famiglia esponenziale, il teorema dà il test UMP per un'ipotesi unilaterale: si rifiuta quando la statistica sufficiente è grande. Per la media normale con $\sigma$ noto, è il test z della @prop:hyt-power-normal, ora riconosciuto come il migliore.

::: example ex:hyt-kenji-ump (Le auto di Kenji)
Kenji contò 12 auto in dieci periodi di un minuto (@ex:cint-poisson-likelihood). Il comune dice che il tasso è al massimo 0.8 auto al minuto; Kenji pensa che sia più alto. Nel modello di Poisson, il totale $T$ ha legge $\text{Poisson}(10\lambda)$ e la famiglia ha un rapporto di verosimiglianza monotono in $T$. Quindi il test UMP di $H_0 : \lambda \le 0.8$ rifiuta per $T$ grandi, e il valore p è
$$ P_{0.8}(T \ge 12) = \sum_{t \ge 12} e^{-8} \frac{8^t}{t!} = 0.112 . $$
I dati non rifiutano al 5% l'affermazione del comune. Il test non randomizzato di livello 0.05 rifiuta quando $T \ge 14$, con ampiezza $P_{0.8}(T \ge 14) = 0.034$, poiché $P_{0.8}(T \ge 13) = 0.064$ è troppo grande. La sua potenza a $\lambda = 1.2$ è solo $P_{1.2}(T \ge 14) = 0.318$: dieci minuti di conteggio non bastano per decidere.
:::

## Alternative bilatere

Per $H_0 : \mu = 0$ contro $H_1 : \mu \ne 0$, nessun singolo test è il migliore.

::: proposition prop:hyt-no-two-sided-ump (Nessun test UMP contro un'alternativa bilatera)
Siano $X_1, \ldots, X_n$ indipendenti con legge $\mathcal N(\mu, 1)$ e sia $0 < \alpha < 1$. Non esiste un test UMP di livello $\alpha$ per $H_0 : \mu = 0$ contro $H_1 : \mu \ne 0$.
:::

::: proof
Sia $\phi^+$ il test che rifiuta quando $\sqrt n \bar X_n > z_\alpha$. Per l'@ex:hyt-np-normal, è un test migliore per $\mu = 0$ contro $\mu = 1$, di ampiezza $\alpha$. Supponi che $\phi$ sia un test UMP. Allora $E_1 \phi \ge E_1 \phi^+$, e $\phi$ è anch'esso un test migliore.

Mostriamo che $\phi = \phi^+$ quasi ovunque. Con $f_0$, $f_1$ le densità per $\mu = 0$ e $\mu = 1$, e $k$ come nel lemma, la funzione $D = (\phi^+ - \phi)(f_1 - k f_0)$ è almeno 0. Il suo integrale è
$$ E_1 \phi^+ - E_1 \phi - k\,(\alpha - E_0 \phi) \le 0 , $$
poiché $E_1 \phi \ge E_1 \phi^+$ ed $E_0 \phi \le \alpha$. Quindi $D = 0$ quasi ovunque. L'insieme $\{f_1 = k f_0\}$ è un iperpiano $\{\bar x = c\}$, di misura 0, quindi $\phi = \phi^+$ quasi ovunque.

Ora confrontiamo in $\mu = -1$. In quel punto la potenza di $\phi^+$ è $\Phi(-\sqrt n - z_\alpha) < \alpha$. Il test $\phi^-$ che rifiuta quando $\sqrt n \bar X_n < -z_\alpha$ ha ampiezza $\alpha$ e potenza $\Phi(\sqrt n - z_\alpha) > \alpha$ a $\mu = -1$. Quindi $\phi = \phi^+$ non è il migliore a $\mu = -1$, e $\phi$ non è un test UMP.
:::

::: lean prop:hyt-no-two-sided-ump
:::

L'usuale test z bilaterale rifiuta quando $\sqrt n |\bar X_n| > z_{\alpha/2}$. La @fig:hyt-two-sided lo confronta con i due test unilaterali. A $\delta = \sqrt n \mu = 2.5$ il test superiore ha potenza $\Phi(2.5 - 1.645) = 0.804$, mentre il test bilaterale ha $\Phi(2.5 - 1.960) + \Phi(-2.5 - 1.960) = 0.705$. Il test bilaterale paga, su ogni alternativa, la protezione dall'altro lato.

::: figure fig:hyt-two-sided {fig=p2-hyt-two-sided width=1}
La potenza di tre test z di ampiezza 0.05 per $\mu = 0$, in funzione di $\delta = \sqrt n \mu$: il test superiore, il test inferiore e il test bilaterale. Su ogni lato, un test unilaterale batte il test bilaterale, e l'altro ha una potenza inferiore a 0.05. Il test bilaterale non è mai il migliore, ma non è mai cattivo.
:::

Il test bilaterale è non distorto: la sua potenza è almeno $\alpha$ per ogni alternativa. P7 dimostra che è il migliore tra i test non distorti.

::: check chk:hyt-ump
1. Dimostra che la famiglia delle leggi esponenziali con tasso $\lambda$ ha un rapporto di verosimiglianza monotono in $T = -\sum_i x_i$. Qual è il test UMP di $H_0 : \lambda \le 1$ contro $H_1 : \lambda > 1$?
2. La famiglia delle leggi di Cauchy con parametro di posizione $\theta$, $f_\theta(x) = \frac{1}{\pi(1 + (x - \theta)^2)}$, ha un rapporto di verosimiglianza monotono in $x$? Calcola il rapporto per $\theta = 0$ e $\theta' = 1$ in $x = 1$ e per $x \to \infty$.
3. Nell'@ex:hyt-kenji-ump, qual è il valore p se Kenji ha contato 15 automobili?
:::
