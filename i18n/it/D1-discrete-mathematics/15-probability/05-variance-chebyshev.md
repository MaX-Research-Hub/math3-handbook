---
title: Varianza e disuguaglianza di Chebyshev
source: content/D1-discrete-mathematics/15-probability/05-variance-chebyshev.md
source_hash: "65635faf"
translator: agent
reviewed_by: ""
---

Il valore atteso dà il centro di una variabile aleatoria. Non dice quanto i valori si disperdono attorno al centro. Un dado equilibrato e una moneta che paga 1 o 6 con uguale probabilità hanno entrambi media $7/2$, ma la seconda si disperde di più. La varianza misura questa dispersione, e la disuguaglianza di Chebyshev la trasforma in una stima di probabilità.

## Varianza

::: definition def:variance-finite (Varianza)
Sia $X$ una variabile aleatoria su uno spazio finito, con $\mu = \mathbb{E}[X]$. La **varianza** di $X$ è
$$ \operatorname{Var}(X) = \mathbb{E}\bigl[(X - \mu)^2\bigr] = \sum_{\omega \in \Omega} p(\omega) \bigl(X(\omega) - \mu\bigr)^2 . $$
La sua radice quadrata è la deviazione standard di $X$.
:::

::: lean def:variance-finite
:::

La varianza è una somma di termini non negativi, quindi $\operatorname{Var}(X) \ge 0$. Vale 0 esattamente quando $X$ coincide con $\mu$ in ogni esito di peso positivo. La deviazione standard ha la stessa unità di misura di $X$; la varianza è più facile da calcolare.

::: proposition prop:dp-variance-rules (Regole per la varianza)
Siano $X$ e $Y$ variabili aleatorie su uno spazio finito, e siano $a$ e $b$ numeri reali.

1. $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$.
2. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$.
3. Se $X$ e $Y$ sono indipendenti, allora $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$.
:::

::: proof
Parte 1: sviluppa il quadrato, $(X - \mu)^2 = X^2 - 2\mu X + \mu^2$, e usa la linearità: $\mathbb{E}[X^2] - 2\mu \cdot \mu + \mu^2 = \mathbb{E}[X^2] - \mu^2$. Parte 2: $aX + b$ ha media $a\mu + b$, quindi $(aX + b) - (a\mu + b) = a(X - \mu)$, e il suo quadrato è $a^2 (X - \mu)^2$.

Parte 3: sia $\nu = \mathbb{E}[Y]$. Allora $X + Y$ meno la sua media è $(X - \mu) + (Y - \nu)$, e
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2 \, \mathbb{E}\bigl[(X - \mu)(Y - \nu)\bigr] . $$
Le variabili aleatorie $X - \mu$ e $Y - \nu$ sono indipendenti, poiché ogni evento $\{X - \mu = s\}$ è un evento $\{X = s + \mu\}$. Per la @prop:dp-product-mean l'ultimo valore atteso è $\mathbb{E}[X - \mu] \, \mathbb{E}[Y - \nu] = 0 \cdot 0$.
:::

::: lean prop:dp-variance-rules
:::

La dimostrazione della parte 3 usa solo che $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ per ogni coppia. Quindi la varianza di una somma di variabili aleatorie a due a due indipendenti è la somma delle loro varianze.

::: example ex:dp-variance-trials (La varianza di un conteggio di successi)
Una variabile indicatrice $\chi_A$ con $\mathbb{P}(A) = q$ soddisfa $\chi_A^2 = \chi_A$, quindi $\operatorname{Var}(\chi_A) = q - q^2 = q(1 - q)$. Il numero di successi in $n$ prove indipendenti con probabilità di successo $q$ è una somma di $n$ indicatrici indipendenti. Quindi ha media $nq$ e varianza $nq(1 - q)$. Per un dado equilibrato, $\mathbb{E}[X^2] = 91/6$ e la varianza è $91/6 - 49/4 = 35/12$.
:::

## Markov e Chebyshev

Una variabile aleatoria che non è mai negativa non può essere spesso molto maggiore della sua media: i valori grandi alzerebbero la media.

::: proposition prop:dp-markov (Disuguaglianza di Markov)
Sia $X$ una variabile aleatoria con $X(\omega) \ge 0$ per ogni $\omega$, e sia $a > 0$. Allora
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
Sia $A = \{X \ge a\}$. Per ogni esito $X \ge a \chi_A$: su $A$ il secondo membro è $a \le X$, e fuori da $A$ è $0 \le X$. Ogni termine della somma per $\mathbb{E}[X]$ è almeno il termine corrispondente per $a \chi_A$, quindi $\mathbb{E}[X] \ge a \, \mathbb{E}[\chi_A] = a \, \mathbb{P}(A)$.
:::

::: lean prop:dp-markov
:::

::: theorem thm:chebyshev-finite (Disuguaglianza di Chebyshev)
Sia $X$ una variabile aleatoria su uno spazio finito con media $\mu$, e sia $t > 0$. Allora
$$ \mathbb{P}\bigl(\lvert X - \mu \rvert \ge t\bigr) \le \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: proof
Gli eventi $\{\lvert X - \mu \rvert \ge t\}$ e $\{(X - \mu)^2 \ge t^2\}$ coincidono. Si applica la @prop:dp-markov alla variabile aleatoria $(X - \mu)^2 \ge 0$ con $a = t^2$; la sua media è $\operatorname{Var}(X)$.
:::

::: lean thm:chebyshev-finite
:::

La disuguaglianza di Chebyshev dice che una variabile aleatoria raramente dista molte deviazioni standard dalla sua media: con $t = k \sqrt{\operatorname{Var}(X)}$ la stima è $1/k^2$. La stima è spesso lontana dal valore vero, ma vale per ogni variabile aleatoria e richiede solo la varianza.

## Quanto è buona una simulazione?

Sia $\hat p$ la stima dell'@alg:simulate-finite: la media di $T$ indicatrici indipendenti con media $p = \mathbb{P}(A)$. Per la @prop:dp-variance-rules, $T \hat p$ ha varianza $T p (1 - p)$, quindi $\hat p$ ha varianza $p(1 - p)/T \le 1/(4T)$, poiché $p(1 - p) \le 1/4$. La disuguaglianza di Chebyshev dà
$$ \mathbb{P}\bigl(\lvert \hat p - p \rvert \ge \varepsilon\bigr) \le \frac{1}{4 T \varepsilon^2} . $$ {#eq:dp-simulation-error}
Con $T = 100\,000$ esecuzioni e $\varepsilon = 0.01$ il secondo membro è $0.025$: ripetendo tutta la simulazione, la stima dista da $p$ almeno $0.01$ al massimo una volta su quaranta. Per dimezzare $\varepsilon$ servono quattro volte più esecuzioni. L'errore di una simulazione decresce come $1/\sqrt{T}$, il che è lento.

Lo stesso ragionamento mostra che la frazione di teste in $n$ lanci di una moneta equilibrata tende a $1/2$: la probabilità di una frazione fuori da $(1/2 - \varepsilon, 1/2 + \varepsilon)$ è al più $1/(4n\varepsilon^2)$, che tende a 0. Questa è la legge debole dei grandi numeri per le monete; P1 la dimostra per tutte le variabili aleatorie con varianza.

::: check chk:dp-variance
1. Calcola la varianza del numero di teste in 100 lanci di una moneta equilibrata.
2. Una variabile aleatoria $X \ge 0$ ha media 2. Che cosa dice la disuguaglianza di Markov su $\mathbb{P}(X \ge 10)$?
3. Quante esecuzioni richiede l'@eq:dp-simulation-error per $\varepsilon = 0.005$ e secondo membro $0.05$?
:::
