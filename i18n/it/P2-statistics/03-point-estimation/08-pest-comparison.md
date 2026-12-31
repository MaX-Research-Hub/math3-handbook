---
title: Confronto tra stimatori
source: content/P2-statistics/03-point-estimation/08-pest-comparison.md
source_hash: "490440b7"
translator: agent
reviewed_by: ""
---

L'apertura del capitolo ha mostrato tre stimatori di $p$ di una moneta le cui curve d'errore si incontrano. Questa è la situazione normale, non un'eccezione. Ecco un secondo esempio. Sia $\bar X$ la media di un campione normale con $\operatorname{Var} \bar X = 1$, così che $\bar X \sim \mathcal{N}(\theta, 1)$, e sia $0 < c < 1$. Lo stimatore contratto $c\bar X$ spinge la media verso 0. Ha distorsione $(c - 1)\theta$ e varianza $c^2$, quindi
$$ \operatorname{MSE}_{c\bar X}(\theta) = c^2 + (1 - c)^2 \theta^2 . $$
Per $\theta = 0$ questo errore vale $c^2 < 1$, meglio di $\bar X$. Per $|\theta|$ grande cresce senza limite. La curva incontra la linea costante a 1 dove $(1 - c)^2\theta^2 = 1 - c^2$, cioè a $|\theta| = \sqrt{\frac{1 + c}{1 - c}}$: a $|\theta| = 3$ per $c = 0.8$, e a $|\theta| = \sqrt3 \approx 1.73$ per $c = 0.5$. La @fig:pest-mse-crossing mostra le tre curve.

::: figure fig:pest-mse-crossing (Errori quadratici medi di tre stimatori di una media normale) {fig=p2-pest-mse-crossing width=0.75}
Gli errori quadratici medi di $\bar X$, $0.8 \bar X$ e $0.5 \bar X$ come stimatori di una media normale $\theta$, con $\operatorname{Var} \bar X = 1$. Ogni stimatore contratto batte $\bar X$ vicino a $\theta = 0$ ed è peggiore per $|\theta|$ grande. La curva di $0.8\bar X$ incontra la linea a $\theta = \pm 3$.
:::

## Nessuno stimatore è il migliore ovunque

Potrebbe esistere uno stimatore $T^*$ con l'errore quadratico medio più piccolo per ogni $\theta$ contemporaneamente? Dovrebbe battere la costante $\theta_0$, il cui errore è 0 in $\theta_0$, quindi $T^* = \theta_0$ con probabilità 1 sotto $P_{\theta_0}$. Nel modello normale tutte le $P_\theta$ hanno gli stessi insiemi di probabilità nulla, quindi $T^* = \theta_0$ sotto ogni $P_\theta$, e anche $T^* = \theta_1$ per qualsiasi altro $\theta_1$. Quindi in questo modello nessuno stimatore è il migliore per ogni $\theta$.

Ci sono tre vie d'uscita, e ognuna porta a una parte della statistica.

1. Restringere la classe degli stimatori. Tra gli stimatori non distorti, spesso ce n'è uno migliore di tutti, come ha mostrato il @thm:pest-lehmann-scheffe. La costante $\theta_0$ è esclusa, perché ha distorsione.
2. Confrontare i casi peggiori. Uno stimatore è minimax quando il suo errore quadratico medio massimo su $\Theta$ è il più piccolo possibile. Il terzo stimatore dell'apertura, $\frac{X + \sqrt n / 2}{n + \sqrt n}$, ha errore costante $\frac{1}{4(\sqrt n + 1)^2} \approx 0.0144$ per $n = 10$, inferiore all'errore massimo $\frac{1}{4n} = 0.025$ di $\frac Xn$. È effettivamente minimax, e P7 dà gli strumenti per la dimostrazione.
3. Confrontare le medie. Assegna a ogni $\theta$ un peso e minimizza la media ponderata di $\operatorname{MSE}(\theta)$. Questo porta agli stimatori bayesiani, che il Capitolo 7 incontra con le leggi a priori coniugate, e che P7 tratta in generale.

C'è anche un confronto più debole che non richiede una scelta. Uno stimatore $T$ è inammissibile quando un altro stimatore $T'$ soddisfa $\operatorname{MSE}_{T'}(\theta) \le \operatorname{MSE}_T(\theta)$ per ogni $\theta$, con disuguaglianza stretta per qualche $\theta$. Non c'è nessun motivo per usare uno stimatore inammissibile. Per la @prop:pest-s2-mse, $S_n^2$ è inammissibile per una varianza normale rispetto all'errore quadratico medio, perché $\hat\sigma_n^2$ è migliore per ogni $\sigma^2$.

## Efficienza relativa

Quando due stimatori consistenti hanno tutti e due errori dell'ordine di $\frac{1}{\sqrt n}$, confrontiamo le loro varianze per $n$ grande. Supponi che $\operatorname{Var}_\theta T_{1,n} \approx \frac{v_1(\theta)}{n}$ e $\operatorname{Var}_\theta T_{2,n} \approx \frac{v_2(\theta)}{n}$, con distorsioni piccole. L'efficienza relativa di $T_2$ rispetto a $T_1$ è
$$ e(T_2, T_1) = \frac{v_1(\theta)}{v_2(\theta)} . $$
Ha un significato diretto. $T_1$ con $n$ osservazioni ha circa la stessa varianza di $T_2$ con $\frac{v_2}{v_1} n$ osservazioni. Se $e = 0.5$, allora $T_2$ ha bisogno del doppio dei dati di $T_1$ per la stessa precisione.

Il caso classico è la media contro la mediana per una legge simmetrica rispetto a $\theta$. Tutti e due stimano il centro $\theta$. La media ha varianza $\frac{\sigma^2}{n}$. La [[median|mediana]] richiede un teorema limite. Usiamo la convergenza in distribuzione di P1 (@def:convergence-in-distribution).

::: proposition prop:pest-median-efficiency (La mediana contro la media) {lean="none: rests on prop:sdist-quantile-asymptotic"}
Siano $X_1, X_2, \dots$ indipendenti con funzione di ripartizione $F(x - \theta)$, dove $F$ ha una densità $f$ continua e positiva in 0, e $F(0) = \frac12$. Sia $\operatorname{Med}_n$ la mediana campionaria per $n$ dispari. Allora
$$ \sqrt n (\operatorname{Med}_n - \theta) \to \mathcal{N}\Big( 0, \frac{1}{4 f(0)^2} \Big) \quad \text{in distribuzione.} $$
Se la legge ha anche varianza $\sigma^2$, l'efficienza relativa della mediana rispetto alla media è $4 f(0)^2 \sigma^2$. È $\frac2\pi \approx 0.64$ per la legge normale e 2 per la legge di Laplace con densità $\frac{1}{2b} e^{-|x|/b}$.
:::

::: proof
Possiamo prendere $\theta = 0$. Sia $n = 2m + 1$ e fissa $x$. La mediana è al più $\frac{x}{\sqrt n}$ esattamente quando almeno $m + 1$ osservazioni sono al più $\frac{x}{\sqrt n}$. Il numero $B_n$ di queste osservazioni ha legge $\operatorname{Bin}(n, p_n)$ con $p_n = F(\frac{x}{\sqrt n})$, quindi
$$ P\big( \sqrt n \operatorname{Med}_n \le x \big) = P(B_n \ge m + 1) = 1 - P(B_n \le m) . $$
Poiché $f$ è continua in 0, $p_n = \frac12 + \frac{x}{\sqrt n}\big( f(0) + \varepsilon_n \big)$ con $\varepsilon_n \to 0$. Standardizza $B_n$ con la sua media $np_n$ e la sua deviazione standard $s_n = \sqrt{n p_n (1 - p_n)}$, e poni
$$ z_n = \frac{m - np_n}{s_n} = \frac{-\frac12 - x\sqrt n \, (f(0) + \varepsilon_n)}{s_n} , $$
così che $P(B_n \le m)$ è la probabilità che la somma standardizzata sia al più $z_n$.

Poiché $\frac{s_n}{\sqrt n} \to \frac12$, si ha $z_n \to -2 f(0) x$. La stima di Berry-Esseen (@prop:berry-esseen) si applica agli $n$ addendi di Bernoulli di $B_n$ per ogni $n$. Il loro rapporto $\frac{\rho}{\sigma^3} = \frac{p_n^2 + (1 - p_n)^2}{\sqrt{p_n(1 - p_n)}}$ resta sotto 3 per $n$ grande, perché $p_n \to \frac12$. Quindi
$$ \big| P(B_n \le m) - \Phi(z_n) \big| \le \frac{0.4748 \cdot 3}{\sqrt n} \to 0 . $$
Quindi $P(\sqrt n \operatorname{Med}_n \le x) \to 1 - \Phi(-2f(0)x) = \Phi(2 f(0) x)$, la funzione di ripartizione di $\mathcal{N}(0, \frac{1}{4f(0)^2})$ in $x$.

Il rapporto tra le varianze $\frac{\sigma^2}{n}$ e $\frac{1}{4 f(0)^2 n}$ è $4 f(0)^2 \sigma^2$. Per $\mathcal{N}(0, \sigma^2)$, $f(0) = \frac{1}{\sqrt{2\pi}\sigma}$ e l'efficienza è $\frac{4\sigma^2}{2\pi\sigma^2} = \frac2\pi$. Per la legge di Laplace, $f(0) = \frac{1}{2b}$ e $\sigma^2 = 2b^2$, quindi l'efficienza è $4 \cdot \frac{1}{4b^2} \cdot 2b^2 = 2$.
:::

Per la legge normale, la mediana ha bisogno di circa $\frac{\pi}{2} \approx 1.57$ volte più osservazioni della media. Per la legge di Laplace, con code più pesanti, ne ha bisogno della metà. La @fig:pest-mean-median mostra l'efficienza per le leggi $t$ di Student con $\nu$ gradi di libertà, definite nel Capitolo 2. Per $\nu = 3$ la mediana è migliore, con efficienza circa 1.62. Per la legge di Cauchy, la legge $t$ con $\nu = 1$, la media non ha varianza: $\bar X_n$ ha la stessa legge di Cauchy di una singola osservazione e non è consistente, mentre la mediana lo è.

::: figure fig:pest-mean-median (Efficienza relativa della mediana rispetto alla media per le leggi t di Student) {fig=p2-pest-mean-median width=0.75}
L'efficienza relativa $4 f(0)^2 \sigma^2$ della mediana rispetto alla media per le leggi $t$ di Student con $\nu = 3, \dots, 30$ gradi di libertà. Sopra la linea a 1 la mediana è migliore. I punti scendono da circa 1.62 a $\nu = 3$ verso il valore normale $\frac2\pi \approx 0.64$ (tratteggiata).
:::

## Efficiente o resistente

La media è il miglior stimatore non distorto di un centro normale (@ex:pest-umvu-cases). La mediana perde circa un terzo dell'informazione per la legge normale, ma è resistente. Un valore anomalo può spostare la media di quanto si vuole, ma sposta la mediana al massimo fino a un'osservazione vicina. Quando le code sono pesanti, o alcuni valori possono essere errati, la mediana vince. La [[trimmed-mean|media troncata]] del Capitolo 1 (@def:desc-trimmed-mean) sta tra le due.

La scelta dipende da ciò che crediamo sui dati, il che riporta alla questione del modello (@pit:pest-model-assumption). P7 studia stimatori che restano efficienti su molti modelli insieme.

::: pitfall pit:pest-efficiency-asymptotic (L'efficienza relativa è una misura asintotica)
L'efficienza $\frac2\pi$ è un limite per $n \to \infty$. Per campioni piccoli il rapporto esatto delle varianze è diverso. Per campioni normali di dimensione 3, la mediana ha varianza $0.449\,\sigma^2$ e la media $0.333\,\sigma^2$, quindi il rapporto è $0.74$, non $0.64$. Per dimensione 11 il rapporto è $0.66$. Per campioni piccoli, simula con `MonteCarlo` e lo stimatore `Median` del pacchetto Go.
:::

::: check chk:pest-comparison
1. Per $\bar X \sim \mathcal{N}(\theta, 1)$, per quali $\theta$ lo stimatore $0.9\bar X$ ha errore quadratico medio minore di $\bar X$?
2. La mediana di un campione di 101 osservazioni normali ha circa la stessa varianza della media di quante osservazioni?
3. Trova l'efficienza relativa della mediana rispetto alla media per la legge logistica con $F(x) = \frac{1}{1 + e^{-x}}$, la cui varianza è $\frac{\pi^2}{3}$.
:::
