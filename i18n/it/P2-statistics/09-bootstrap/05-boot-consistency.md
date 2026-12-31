---
title: Perché il bootstrap funziona
source: content/P2-statistics/09-bootstrap/05-boot-consistency.md
source_hash: "84d5f4fc"
translator: agent
reviewed_by: ""
---

Il bootstrap sostituisce $F$ con $F_n$ nella distribuzione campionaria di una statistica. Questo è sicuro quando la distribuzione campionaria dipende in modo continuo da $F$ in un senso opportuno, perché $F_n$ è vicina a $F$. Questa sezione dimostra che il bootstrap della media è consistente: la sua legge si avvicina alla vera distribuzione campionaria al crescere di $n$. Poi mostra una statistica per cui il bootstrap fallisce per ogni $n$.

## La media

Sia $H_n(x) = P\big( \sqrt n (\bar X_n - \mu) \le x \big)$ la funzione di ripartizione dell'errore scalato della media. La sua stima bootstrap è
$$ \hat H_n(x) = P^*\big( \sqrt n (\bar X_n^* - \bar X_n) \le x \big) , $$
una funzione aleatoria, poiché dipende dai dati $X_1, \dots, X_n$. Dimostriamo che la distanza massima tra le due funzioni tende a 0.

::: theorem thm:boot-mean-consistent (Il bootstrap della media è consistente) {lean="none: Mathlib has no theorem of Berry and Esseen"}
Siano $X_1, X_2, \dots$ i.i.d. con media $\mu$, varianza $\sigma^2 > 0$ e $\rho = E|X_1 - \mu|^3 < \infty$. Allora, quasi certamente,
$$ \sup_{x \in \mathbb{R}} \big| \hat H_n(x) - H_n(x) \big| \to 0 . $$
:::

La dimostrazione confronta tutte e due le funzioni con una funzione di ripartizione normale. Usa la maggiorazione di Berry-Esseen di P1 due volte: una volta per la legge vera e una volta per la legge $F_n$, dati i dati. Serve un fatto sulle leggi normali con scale diverse.

::: lemma lem:boot-normal-scale (Leggi normali con scale vicine)
Per $c > 0$, $\sup_u |\Phi(cu) - \Phi(u)| \le \dfrac{|c - 1|}{\min(1, c) \sqrt{2\pi e}}$.
:::

::: proof
Fissa $u \ne 0$. Per il teorema del valore medio, $\Phi(cu) - \Phi(u) = (c - 1) u \, \varphi(\xi)$ per un certo $\xi$ compreso tra $u$ e $cu$. Con $k = \min(1, c)$ si ha $|\xi| \ge k|u|$, quindi $\varphi(\xi) \le \varphi(ku)$. La funzione $y \mapsto |y| \varphi(y)$ raggiunge il suo valore massimo $\varphi(1) = \frac{1}{\sqrt{2\pi e}}$ in $y = \pm 1$. Quindi $|u| \varphi(ku) = \frac1k |ku| \varphi(ku) \le \frac{1}{k\sqrt{2\pi e}}$.
:::

::: lean lem:boot-normal-scale
:::

::: proof (Dimostrazione del teorema)
Fissa i dati. Sotto $P^*$ le $X_j^*$ sono i.i.d. da $F_n$, con media $\bar X_n$, varianza $\hat\sigma_n^2$ e terzo momento centrale assoluto $\hat\rho_n = \frac1n \sum_i |X_i - \bar X_n|^3$. Quando $\hat\sigma_n > 0$, la maggiorazione di Berry-Esseen (@prop:berry-esseen) per questa legge dà
$$ \sup_y \Big| P^*\Big( \frac{\sqrt n (\bar X_n^* - \bar X_n)}{\hat\sigma_n} \le y \Big) - \Phi(y) \Big| \le \frac{C \hat\rho_n}{\hat\sigma_n^3 \sqrt n} . $$
Poni $y = \frac{x}{\hat\sigma_n}$. Quando $x$ percorre $\mathbb{R}$, lo percorre anche $y$, e quindi $\sup_x |\hat H_n(x) - \Phi(\frac{x}{\hat\sigma_n})| \le \frac{C\hat\rho_n}{\hat\sigma_n^3 \sqrt n}$. Allo stesso modo, la maggiorazione per la legge vera dà $\sup_x |H_n(x) - \Phi(\frac{x}{\sigma})| \le \frac{C\rho}{\sigma^3 \sqrt n}$.

Ora lascia variare i dati. Per la legge forte dei grandi numeri (@thm:strong-law), $\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 \to \sigma^2$ quasi certamente. Per $\hat\rho_n$ usiamo la disuguaglianza triangolare per la norma $\|a\| = \big( \frac1n \sum_i |a_i|^3 \big)^{1/3}$ su $\mathbb{R}^n$, cioè la disuguaglianza di Minkowski. Con $a_i = X_i - \mu$ e il vettore costante con componenti $\bar X_n - \mu$, dà
$$ \hat\rho_n^{1/3} \le \Big( \frac1n \sum_{i=1}^n |X_i - \mu|^3 \Big)^{1/3} + |\bar X_n - \mu| \to \rho^{1/3} + 0 $$
quasi certamente, di nuovo per la legge forte dei grandi numeri. Quindi $\hat\rho_n$ resta limitata, $\hat\sigma_n$ resta lontana da 0, e $\frac{C\hat\rho_n}{\hat\sigma_n^3\sqrt n} \to 0$ quasi certamente.

Infine poni $u = \frac{x}{\sigma}$ e $c = \frac{\sigma}{\hat\sigma_n}$ nel @lem:boot-normal-scale. Poiché $c \to 1$ quasi certamente, $\sup_x |\Phi(\frac{x}{\hat\sigma_n}) - \Phi(\frac{x}{\sigma})| \to 0$. Per la disuguaglianza triangolare, $\sup_x |\hat H_n(x) - H_n(x)|$ è al più la somma delle tre distanze, e ognuna tende a 0 quasi certamente.
:::

La dimostrazione dà una distanza dell'ordine di $\frac{1}{\sqrt n}$, lo stesso ordine dell'errore dell'approssimazione normale. Uno studio più fine mostra che il bootstrap della media studentizzata funziona meglio dell'approssimazione normale per leggi asimmetriche, in accordo con la copertura dell'intervallo bootstrap-t nella @fig:boot-coverage. Non dimostriamo questo fatto. La @fig:boot-consistency confronta le due funzioni per campioni esponenziali.

::: figure fig:boot-consistency {fig=p2-boot-consistency width=0.82}
La vera funzione di ripartizione di $\sqrt n(\bar X_n - 1)$ per la legge esponenziale con media 1 (in nero) e la funzione di ripartizione bootstrap da un singolo campione, con $B = 4000$ (blu), per $n = 10$, 50 e 250. Le distanze verticali massime sono circa 0.065, 0.038 e 0.010.
:::

## Il massimo

Siano $X_1, \dots, X_n$ uniformi su $(0, \theta)$. Il massimo $X_{(n)}$ stima $\theta$, e il suo errore $\theta - X_{(n)}$ è dell'ordine di $\frac1n$ (Capitolo 3). La copia bootstrap dell'errore è $X_{(n)} - X_{(n)}^*$, dove $X_{(n)}^*$ è il valore massimo di un ricampionamento.

::: theorem thm:boot-max-fails (Il bootstrap del massimo non funziona)
Siano $X_1, \dots, X_n$ i.i.d. uniformi su $(0, \theta)$. Per ogni campione con valori distinti,
$$ P^*\big( X_{(n)}^* = X_{(n)} \big) = 1 - \Big( 1 - \frac1n \Big)^n \ge 1 - e^{-1} , $$
e questa probabilità tende a $1 - e^{-1} \approx 0.632$. La vera legge di $n(\theta - X_{(n)})$ non ha masse puntuali: per $0 \le t \le n\theta$,
$$ P\big( n(\theta - X_{(n)}) \le t \big) = 1 - \Big( 1 - \frac{t}{n\theta} \Big)^n \to 1 - e^{-t/\theta} . $$
Quindi la funzione di ripartizione bootstrap di $n(X_{(n)} - X_{(n)}^*)$ differisce dalla vera funzione di ripartizione di $n(\theta - X_{(n)})$ di almeno $1 - e^{-1}$ in 0, per ogni $n$.
:::

::: proof
Il ricampionamento manca il valore massimo dei dati esattamente quando nessuno degli $n$ indici indipendenti $J_j$ lo indica. Ogni indice lo manca con probabilità $1 - \frac1n$, quindi $P^*(X_{(n)}^* < X_{(n)}) = (1 - \frac1n)^n$. Poiché $\ln(1 - u) \le -u$, si ha $(1 - \frac1n)^n \le e^{-1}$, e il @lem:clt-exp-limit con $c_n = -1$ dà il limite $e^{-1}$.

Per la legge vera, $n(\theta - X_{(n)}) > t$ esattamente quando tutte le $X_i < \theta - \frac tn$. Questo ha probabilità $(1 - \frac{t}{n\theta})^n$, e il @lem:clt-exp-limit con $c_n = -\frac t\theta$ dà il limite. In $t = 0$ la vera funzione di ripartizione è 0, mentre quella bootstrap è $P^*(X_{(n)}^* = X_{(n)}) \ge 1 - e^{-1}$.
:::

::: lean thm:boot-max-fails
:::

La @fig:boot-max mostra il salto in 0 per un singolo campione.

::: figure fig:boot-max {fig=p2-boot-max width=0.68}
Per un campione uniforme con $n = 50$ e $\theta = 1$: la funzione di ripartizione bootstrap di $n(X_{(n)} - X_{(n)}^*)$, una funzione a gradini con un salto di 0.636 in 0, e la vera funzione di ripartizione $1 - (1 - \frac tn)^n$ di $n(1 - X_{(n)})$.
:::

Si capisce bene perché non funziona. Il funzionale $T(F)$, l'estremo destro del supporto di $F$, non dipende in modo continuo da $F$: una piccola massa molto a destra lo cambia di molto. La legge bootstrap resta attaccata al valore massimo dei dati. Ci sono due rimedi. La Sezione 6 ricampiona da una legge uniforme stimata invece che da $F_n$. L'altro rimedio, che non trattiamo, estrae ricampionamenti di dimensione $m$ molto minore di $n$. La stessa cosa succede per altre statistiche che dipendono da pochi valori estremi.

::: check chk:boot-consistency
1. Per $n = 20$, qual è la probabilità che un ricampionamento contenga il valore massimo dei dati?
2. Nella dimostrazione del @thm:boot-mean-consistent, perché $\hat\rho_n$ non è uguale a $\frac1n \sum_i |X_i - \mu|^3$?
3. Il @thm:boot-max-fails dipende dal fatto che la legge sia uniforme? Che cosa richiede la sua prima parte?
:::
