---
title: "Collegamento: il valore atteso come integrale"
source: content/N6-measure/05-lebesgue-integral/07-lint-link-p1.md
source_hash: "0b23c176"
translator: agent
reviewed_by: ""
---

P1 ha definito il valore atteso di una variabile casuale con le scale a gradini e ha lasciato un passo a questo volume. Con l'integrale di questo capitolo, quel passo diventa una breve dimostrazione.

## Il valore atteso nel linguaggio della misura {#sec:lint-probability link=P1}

### Il valore atteso è un integrale

Una [[random-variable|variabile casuale]] $X$ su uno spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$ è una funzione misurabile, e $\mathbb{P}$ è una misura con $\mathbb{P}(\Omega) = 1$. P1 definisce l'[[expectation|valore atteso]] di $X \ge 0$ nella @def:expectation-general come $\lim_n \mathbb{E}[\psi_n(X)]$, con $\psi_n(x) = \min(n, 2^{-n} \lfloor 2^n x \rfloor)$. La funzione $\psi_n(X)$ è la funzione a gradini $\varphi_n$ del @thm:mfn-simple-approx, e il suo valore atteso $\sum_v v \, \mathbb{P}(\psi_n(X) = v)$ è l'integrale di una funzione semplice della @def:lint-simple-integral. Le funzioni a gradini crescono verso $X$, quindi il @thm:lint-simple-increasing dà
$$ \mathbb{E}[X] = \lim_{n \to \infty} \int \varphi_n \, d\mathbb{P} = \int_\Omega X \, d\mathbb{P} . $$
P1 dice che $X$ è una [[integrable-random-variable|variabile casuale integrabile]] quando $\mathbb{E}[|X|] < \infty$, e pone $\mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-]$. Sono proprio la @def:lint-integrable e la @def:lint-integral per la misura $\mathbb{P}$.

### Il passo lasciato aperto in P1

La parte 1 del @thm:exp-general-agrees dice che $\mathbb{E}[Y_n] \to \mathbb{E}[X]$ quando le $Y_n \ge 0$ assumono un numero finito di valori e crescono verso $X$. Ciascuna $Y_n$ è una funzione semplice, e $\mathbb{E}[Y_n] = \int Y_n \, d\mathbb{P}$. Quindi la parte 1 è il @thm:lint-simple-increasing con $\mu = \mathbb{P}$, e il valore atteso non dipende dalla scelta delle scale. La dimostrazione del @thm:linearity-expectation in P1 usava questa parte, quindi la linearità del valore atteso per tutte le variabili casuali integrabili è ora dimostrata. È anche il @thm:lint-linear.

### Leggi e disuguaglianze

La [[distribution|legge]] $\mu_X$ di $X$ è la misura immagine $X_*\mathbb{P}$ della @def:mfn-image. La parte 1 della @prop:lint-translation dà
$$ \mathbb{E}[g(X)] = \int_\Omega g(X) \, d\mathbb{P} = \int_{\mathbb{R}} g \, d\mu_X $$
per ogni $g$ misurabile con $g \ge 0$, e per ogni $g$ con $\mathbb{E}[|g(X)|] < \infty$. Quindi il valore atteso di $g(X)$ dipende solo dalla legge di $X$, come aveva notato P1. La disuguaglianza di Markov di P1 (@thm:markov-inequality) è la @prop:lint-markov con $\mu = \mathbb{P}$. Una variabile casuale a valori in $[-\infty, \infty]$ con $\mathbb{E}[|X|] < \infty$ è finita quasi certamente per la @prop:lint-finite-ae.

::: check chk:lint-link-p1
1. Sia $X$ una variabile casuale che assume i valori $1, 2, 3$ con probabilità $\frac12, \frac13, \frac16$. Scrivi $\mathbb{E}[X]$ come integrale di una funzione semplice.
2. Sia $X$ uniforme su $[0, 1]$, così che $\mu_X$ è la misura di Lebesgue su $[0, 1]$. Calcola $\mathbb{E}[X^2]$ con la @prop:lint-translation.
3. Se $\mathbb{E}[X^2] = 0$, che cosa puoi dire di $X$?
:::
