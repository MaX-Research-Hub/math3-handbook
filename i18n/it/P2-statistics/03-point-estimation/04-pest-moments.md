---
title: Il metodo dei momenti
source: content/P2-statistics/03-point-estimation/04-pest-moments.md
source_hash: "6a0646da"
translator: agent
reviewed_by: ""
---

Finora gli stimatori sono nati da buone intuizioni. Ora vogliamo una ricetta che funzioni in qualsiasi modello con pochi parametri. La ricetta generale più antica consiste nel far coincidere i momenti. Un modello con $k$ parametri prevede i primi $k$ momenti dei dati come funzioni dei parametri. Il campione dà i primi $k$ momenti campionari. Si uguagliano i due elenchi e si risolve rispetto ai parametri.

Karl Pearson introdusse questo metodo nel 1894 [@pearson1894]. Adattò una miscela di due distribuzioni normali a misure di granchi, come nell'@ex:pest-mixture-labels ma con due varianze incognite, facendo coincidere cinque momenti [@amendola2016]. Oggi la stessa idea dà stime rapide in molti modelli, oltre a valori iniziali per metodi migliori.

## Il metodo

Siano $X_1, \dots, X_n$ un campione da un modello con $\theta \in \Theta \subseteq \mathbb{R}^k$, e supponi che $E_\theta |X_1|^k < \infty$. Scrivi
$$ \mu_j(\theta) = E_\theta X_1^j \quad \text{e} \quad \hat m_j = \frac1n \sum_{i=1}^n X_i^j , \qquad j = 1, \dots, k , $$
per i momenti del modello e i momenti campionari. L'applicazione $\mu(\theta) = (\mu_1(\theta), \dots, \mu_k(\theta))$ è l'applicazione dei momenti del modello.

::: definition def:pest-method-of-moments (Metodo dei momenti)
Supponi che l'applicazione dei momenti $\mu$ sia iniettiva su $\Theta$, con immagine $U \subseteq \mathbb{R}^k$. Quando il vettore $\hat m = (\hat m_1, \dots, \hat m_k)$ appartiene a $U$, lo **stimatore per il metodo dei momenti** è l'unico $\hat\theta \in \Theta$ tale che $\mu(\hat\theta) = \hat m$, cioè $\hat\theta = \mu^{-1}(\hat m)$. Quando $\hat m$ sta fuori da $U$, lo stimatore prende un valore fisso in $\Theta$.
:::

::: lean def:pest-method-of-moments
:::

Possiamo anche far coincidere la media e i momenti centrali, come la varianza, al posto di $\mu_2, \dots, \mu_k$. Questi contengono la stessa informazione, perché $E X^2 = \operatorname{Var} X + (E X)^2$ e così via, e le risposte coincidono. La varianza campionaria che fa coincidere $\operatorname{Var}_\theta X$ è allora $\hat\sigma_n^2 = \hat m_2 - \hat m_1^2$, con divisore $n$.

::: example ex:pest-moments-simple
1. Modello esponenziale. $E_\lambda X = \frac1\lambda$ (@prop:cl-exponential-moments), quindi $\frac{1}{\hat\lambda} = \bar X_n$ e $\hat\lambda = \frac{1}{\bar X_n}$.
2. Modello normale. Far coincidere la media e la varianza dà $\hat\mu = \bar X_n$ e $\hat\sigma^2 = \hat\sigma_n^2$. Il metodo dà il divisore distorto $n$, che comunque la @prop:pest-s2-mse preferisce.
3. Modello uniforme su $(0, \theta)$. $E_\theta X = \frac\theta2$, quindi $\hat\theta = 2\bar X_n$. Il suo errore quadratico medio è $\frac{\theta^2}{3n}$ (@prop:pest-uniform-max), molto maggiore dell'errore $\frac{\theta^2}{n(n+2)}$ di $\frac{n+1}{n} M_n$.
4. Modello dei numeri di serie. La media di un numero è $\frac{N+1}{2}$, quindi $\hat N = 2\bar X - 1$, il secondo stimatore della @sec:pest-estimators.
:::

::: example ex:pest-gamma-moments
Kenji modella la pioggia giornaliera nei giorni piovosi della sua città, in millimetri, con la legge gamma di parametro di forma $\alpha$ e tasso $\beta$ (@def:gamma-law). Per il @thm:gamma-mean-variance,
$$ E X = \frac{\alpha}{\beta} , \qquad \operatorname{Var} X = \frac{\alpha}{\beta^2} . $$
Dividi la prima equazione per la seconda e ottieni $\beta = \frac{E X}{\operatorname{Var} X}$, e poi $\alpha = \beta \, E X = \frac{(E X)^2}{\operatorname{Var} X}$. Così il metodo dei momenti dà
$$ \hat\alpha = \frac{\bar X_n^2}{\hat\sigma_n^2} , \qquad \hat\beta = \frac{\bar X_n}{\hat\sigma_n^2} . $$
Se 60 giorni piovosi hanno media 2.4 mm e $\hat\sigma_n^2 = 1.8$, allora $\hat\alpha = \frac{5.76}{1.8} = 3.2$ e $\hat\beta = \frac{2.4}{1.8} \approx 1.33$ per millimetro. La @fig:pest-moments mostra l'applicazione che manda $(\alpha, \beta)$ alla media e alla varianza, e la sua inversa, che è quella che usa il metodo.
:::

::: figure fig:pest-moments {fig=p2-pest-moments width=1}
L'applicazione dei momenti del modello gamma. (a) Una griglia di linee di forma $\alpha$ costante e tasso $\beta$ costante nel piano dei parametri. (b) La sua immagine nel piano della media $m = \alpha/\beta$ e della varianza $v = \alpha/\beta^2$: una linea di $\alpha$ costante va alla parabola $v = m^2/\alpha$, e una linea di $\beta$ costante va alla retta $v = m/\beta$. Il punto segnato $(2, 1)$ va in $(2, 2)$. Il metodo dei momenti legge la griglia al contrario, da $(m, v)$ a $(\alpha, \beta) = (m^2/v, m/v)$.
:::

## Consistenza del metodo

Il metodo dei momenti è consistente in condizioni miti. I momenti campionari convergono per la legge dei grandi numeri, e l'inversa dell'applicazione dei momenti conserva la convergenza.

::: theorem thm:pest-moments-consistent (Il metodo dei momenti è consistente)
Supponi che $E_\theta |X_1|^k < \infty$ per ogni $\theta$, che l'applicazione dei momenti $\mu$ sia iniettiva da $\Theta$ su un insieme aperto $U \subseteq \mathbb{R}^k$, e che la sua inversa $\mu^{-1} : U \to \Theta$ sia continua. Allora lo stimatore per il metodo dei momenti $\hat\theta_n$ è fortemente consistente per $\theta$.
:::

::: proof
Fissa $\theta \in \Theta$, e sia $\hat m^{(n)}$ il vettore dei primi $k$ momenti campionari di $X_1, \dots, X_n$. Poiché $E_\theta |X_1|^j < \infty$ per $j \le k$, la legge forte (@thm:strong-law) dà $\hat m_j^{(n)} \to \mu_j(\theta)$ quasi certamente per ogni $j$. Esiste quindi un evento $A$ con $P_\theta(A) = 1$ su cui $\hat m^{(n)} \to \mu(\theta)$.

Fissa un esito in $A$. Il punto $\mu(\theta)$ appartiene all'insieme aperto $U$, quindi una palla attorno ad esso sta in $U$, e $\hat m^{(n)}$ è in questa palla per ogni $n$ abbastanza grande. Per questi $n$ lo stimatore è $\hat\theta_n = \mu^{-1}(\hat m^{(n)})$, per la @def:pest-method-of-moments. Poiché $\mu^{-1}$ è continua in $\mu(\theta)$, ottieni $\hat\theta_n \to \mu^{-1}(\mu(\theta)) = \theta$, come nella dimostrazione del @lem:pest-continuous-map. Questo vale su $A$, quindi $\hat\theta_n \to \theta$ quasi certamente.
:::

::: lean thm:pest-moments-consistent
:::

Per il modello gamma, l'applicazione dei momenti in termini della media e della varianza è $(\alpha, \beta) \mapsto (\frac\alpha\beta, \frac{\alpha}{\beta^2})$, da $(0, \infty)^2$ su $(0, \infty)^2$, con inversa continua $(m, v) \mapsto (\frac{m^2}{v}, \frac mv)$. In termini di momenti non centrali, l'immagine è l'insieme aperto $U = \{(m_1, m_2) : m_1 > 0, \ m_2 > m_1^2\}$. Quindi $\hat\alpha$ e $\hat\beta$ sono fortemente consistenti. Un campione da una distribuzione continua cade fuori da $U$ solo quando tutti gli $X_i$ sono uguali, cosa che ha probabilità 0.

Il teorema non dice niente sulla grandezza dell'errore. Nel modello uniforme, sia $2\bar X_n$ sia $\frac{n+1}{n} M_n$ sono consistenti, ma il primo ha un errore dell'ordine di $\frac{1}{\sqrt n}$ e il secondo dell'ordine di $\frac1n$.

::: pitfall pit:pest-moments-outside (Una stima dei momenti può contraddire i dati)
Nel modello uniforme su $(0, \theta)$, Ana osserva 0.2, 0.3 e 2.0. Il metodo dei momenti dà $\hat\theta = 2\bar X_3 = 2 \cdot \frac{2.5}{3} \approx 1.67$. Ma un'osservazione è 2.0, quindi con certezza $\theta \ge 2$. La stima è impossibile sotto il modello. Il metodo fa coincidere le medie e ignora il supporto della legge. Controlla sempre che una stima sia un valore possibile del parametro e che sia coerente con i dati.
:::

Il metodo richiede inoltre che l'applicazione dei momenti sia iniettiva. Per la miscela di Tom con $\Theta = (0, 1) \times \mathbb{R}^2$, l'applicazione non è iniettiva, perché le etichette possono essere scambiate.

::: check chk:pest-moments
1. Trova lo stimatore di $p$ con il metodo dei momenti nel modello geometrico $P_p(X = k) = (1 - p)^{k-1} p$, $k = 1, 2, \dots$, dove $E_p X = \frac1p$.
2. Nel modello beta con $\beta = 1$, la densità è $\alpha x^{\alpha - 1}$ su $(0, 1)$ e $E X = \frac{\alpha}{\alpha + 1}$. Trova $\hat\alpha$.
3. I dati sulla pioggia hanno media 3 mm e $\hat\sigma_n^2 = 4.5$. Trova gli stimatori gamma $\hat\alpha$ e $\hat\beta$.
:::
