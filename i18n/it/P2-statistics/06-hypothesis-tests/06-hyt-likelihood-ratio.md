---
title: Test del rapporto di verosimiglianza
source: content/P2-statistics/06-hypothesis-tests/06-hyt-likelihood-ratio.md
source_hash: "c8fe691a"
translator: agent
reviewed_by: ""
---

Il lemma di Neyman-Pearson rifiuta quando il rapporto di due verosimiglianze è grande. Quando tutte e due le ipotesi sono composte, ogni verosimiglianza è una funzione di $\theta$, non un numero. Il passo naturale è confrontare il miglior adattamento sotto $H_0$ con il miglior adattamento su tutto $\Theta$.

::: definition def:hyt-lrt (Test del rapporto di verosimiglianza)
Sia $L_n$ la [[likelihood-function|verosimiglianza]] dei dati (@def:mle-likelihood). La statistica del rapporto di verosimiglianza per $H_0 : \theta \in \Theta_0$ è
$$ \Lambda_n = \frac{\sup_{\theta \in \Theta_0} L_n(\theta)}{\sup_{\theta \in \Theta} L_n(\theta)} . $$
Il **test del rapporto di verosimiglianza** rifiuta $H_0$ quando $\Lambda_n$ è piccolo, cioè quando $-2 \ln \Lambda_n$ supera un valore critico.
:::

::: lean def:hyt-lrt
:::

Si ha sempre $0 \le \Lambda_n \le 1$, perché l'estremo superiore sull'insieme più grande è almeno altrettanto grande. Se $\hat\theta_n$ massimizza $L_n$ su $\Theta$ e $\hat\theta_{0}$ la massimizza su $\Theta_0$, allora
$$ -2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\hat\theta_0)\bigr) , $$
il doppio della diminuzione della [[log-likelihood|log-verosimiglianza]] che l'ipotesi nulla impone. Per un'ipotesi nulla semplice e un'alternativa semplice, il test è quello del lemma di Neyman-Pearson. In generale non è sempre il migliore, ma è definito in ogni modello con una verosimiglianza e il suo livello è noto per campioni grandi.

## Il test t è un test del rapporto di verosimiglianza

::: proposition prop:hyt-t-test-lrt (Il test t come test del rapporto di verosimiglianza)
Siano $X_1, \ldots, X_n$ indipendenti con legge $\mathcal N(\mu, \sigma^2)$, tutti e due i parametri ignoti, e sia $H_0 : \mu = \mu_0$. Allora
$$ \Lambda_n^{2/n} = \Bigl(1 + \frac{T^2}{n - 1}\Bigr)^{-1} , $$
dove $T$ è la statistica del test t. Quindi il test del rapporto di verosimiglianza è il test t bilaterale.
:::

::: proof
Per $\mu$ fisso, la log-verosimiglianza $-\frac n2 \ln(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2$ è massima in $\sigma^2 = \frac1n \sum_i (x_i - \mu)^2$, e il suo valore massimo è $-\frac n2 \ln\bigl(\frac{2\pi}{n}\sum_i (x_i - \mu)^2\bigr) - \frac n2$. Su $\Theta$ il miglior $\mu$ è $\bar x$; sotto $H_0$ è $\mu_0$. Quindi
$$ \Lambda_n = \Bigl(\frac{\sum_i (x_i - \bar x)^2}{\sum_i (x_i - \mu_0)^2}\Bigr)^{n/2} . $$
Ora $\sum_i (x_i - \mu_0)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu_0)^2$, e $\sum_i (x_i - \bar x)^2 = (n - 1) s^2$. Perciò
$$ \Lambda_n^{-2/n} = 1 + \frac{n (\bar x - \mu_0)^2}{(n - 1) s^2} = 1 + \frac{T^2}{n - 1} . $$
Poiché $\Lambda_n$ decresce in $|T|$, rifiutare per $\Lambda_n$ piccolo equivale a rifiutare per $|T|$ grande.
:::

::: lean prop:hyt-t-test-lrt
:::

Quindi il test t, che Student trovò dalla legge della sua statistica, si ottiene anche da una regola generale. Il test t a due campioni e il test F della @sec:hyt-t-tests sono test del rapporto di verosimiglianza nello stesso modo (@exr:hyt-t-lrt).

## Teorema di Wilks

Nel test t la legge di $\Lambda_n$ è esatta. Nella maggior parte dei modelli non lo è, ma per $n$ grande la legge di $-2 \ln \Lambda_n$ sotto $H_0$ non dipende dal modello.

::: theorem thm:hyt-wilks (Wilks) {lean="none: rests on thm:mle-asymptotic-normal"}
1. Sia $\Theta \subseteq \mathbb R$ un intervallo aperto, supponi che il modello soddisfi le condizioni del @thm:mle-asymptotic-normal, e sia $H_0 : \theta = \theta_0$. Sotto $\theta_0$, $-2 \ln \Lambda_n$ converge in legge a $\chi^2(1)$.
2. Sia $\Theta \subseteq \mathbb R^k$ aperto, e sia $\Theta_0$ l'insieme dove $r$ funzioni lisce di $\theta$ si annullano, con gradienti indipendenti. Sotto condizioni di regolarità e per $\theta_0 \in \Theta_0$, $-2 \ln \Lambda_n$ converge in legge a $\chi^2(r)$ sotto $\theta_0$.
:::

::: proof
Dimostriamo la parte 1. Qui $\Theta_0 = \{\theta_0\}$, quindi $-2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr)$, la statistica della @prop:cint-likelihood-asymptotic. La sua dimostrazione dà eventi $B_n$ con $P(B_n) \to 1$ e variabili $W_n$ con $W_n \to \mathcal N(0, 1)$ in legge, tali che $-2 \ln \Lambda_n = W_n^2$ su $B_n$. L'applicazione $w \mapsto w^2$ è continua, quindi $W_n^2 \to \chi^2(1)$ in legge. La differenza $-2 \ln \Lambda_n - W_n^2$ è 0 su $B_n$, quindi tende a 0 in probabilità, e il teorema di Slutsky (@thm:sdist-slutsky) dà il limite.
:::

Questo è il **teorema di Wilks**. S. S. Wilks pubblicò il caso generale nel 1938, per ipotesi composte [@wilks1938]; Neyman e Pearson avevano usato il rapporto di verosimiglianza nella loro teoria dei test dal 1928 [@miller2026l]. La parte 2 è dimostrata in P7 mediante uno sviluppo di Taylor in $k$ variabili. I gradi di libertà contano i parametri che $H_0$ fissa: $r = \dim \Theta - \dim \Theta_0$. Il test che rifiuta quando $-2 \ln \Lambda_n > \chi^2_{r, \alpha}$ ha ampiezza vicina ad $\alpha$ per $n$ grande.

L'intervallo di verosimiglianza del Capitolo 5 è l'insieme dei $\theta_0$ che questo test accetta, con $\chi^2_{1, 0.05} = 3.841$. La @sec:hyt-duality generalizza il legame tra test e intervalli.

::: example ex:hyt-kenji-lrt (Ancora le automobili di Kenji)
Testa $H_0 : \lambda = 0.8$ contro $\lambda \ne 0.8$, con 12 automobili in dieci minuti. Con $\ell(\lambda) = 12 \ln \lambda - 10 \lambda$ e $\hat\lambda = 1.2$,
$$ -2 \ln \Lambda = 2\Bigl(12 \ln \frac{1.2}{0.8} - 10\,(1.2 - 0.8)\Bigr) = 1.731 . $$
Il valore p da $\chi^2(1)$ è $P(\chi^2(1) > 1.731) = 0.188$. Il valore p esatto unilaterale dell'@ex:hyt-kenji-ump era 0.112, quindi raddoppiarlo dà 0.224 per una domanda bilaterale. Con un totale di dodici l'approssimazione è grossolana, ma le due risposte concordano: i dati non rifiutano 0.8.
:::

Quanto deve essere grande $n$? La @fig:hyt-wilks lo verifica per il tasso di un campione esponenziale. Per $H_0 : \lambda = 1$, la log-verosimiglianza $n \ln \lambda - \lambda n \bar x$ ha massimo in $\hat\lambda = \frac{1}{\bar x}$, e
$$ -2 \ln \Lambda_n = 2n\,(\bar x - 1 - \ln \bar x) . $$
Con $n = 10$, la legge simulata è già vicina a $\chi^2(1)$.

::: figure fig:hyt-wilks {fig=p2-hyt-wilks width=1}
L'istogramma di $-2 \ln \Lambda_n = 2n(\bar x - 1 - \ln \bar x)$ da 20 000 campioni esponenziali simulati di dimensione $n = 10$ con tasso 1, seme fisso, confrontato con la densità $\chi^2(1)$. La frazione sopra $\chi^2_{1, 0.05} = 3.841$ è 0.053, vicina a 0.05.
:::

::: pitfall pit:hyt-wilks-boundary (Il teorema di Wilks non vale sul bordo)
Il teorema richiede che $\theta_0$ sia interno a $\Theta$. Siano $X_1, \ldots, X_n$ con legge $\mathcal N(\mu, 1)$ dove si sa che $\mu \ge 0$, e testa $\mu = 0$. La stima è $\hat\mu = \max(\bar x, 0)$, e $-2 \ln \Lambda_n = n \max(\bar x, 0)^2$. Sotto $H_0$ questa vale 0 con probabilità $\frac12$, e ha legge $\chi^2(1)$ dato $\bar x > 0$. Il limite è metà massa puntuale in 0 e metà $\chi^2(1)$. Il test con $\chi^2_{1, 0.05}$ ha ampiezza 0.025, non 0.05. Lo stesso accade quando $H_0$ dice che una varianza è 0.
:::

::: check chk:hyt-likelihood-ratio
1. Per un conteggio binomiale $x$ in $n$ prove e $H_0 : p = p_0$, scrivi $-2 \ln \Lambda$ come funzione di $x$, $n$ e $p_0$.
2. Un modello ha 5 parametri, e $H_0$ ne fissa due e ne uguaglia un terzo a un quarto. Quanti gradi di libertà ha la legge limite di $-2 \ln \Lambda_n$?
3. Nel test t con $n = 10$, trova il valore di $\Lambda_n$ che corrisponde a $|T| = t_{9, 0.025} = 2.262$.
:::
