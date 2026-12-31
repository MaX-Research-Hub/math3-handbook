---
title: Il bootstrap parametrico
source: content/P2-statistics/09-bootstrap/06-boot-parametric.md
source_hash: "4acf8eb5"
translator: agent
reviewed_by: ""
---

Il bootstrap delle sezioni precedenti non suppone niente su $F$. Quando ci fidiamo di un modello $\{P_\theta : \theta \in \Theta\}$, possiamo stimare $F$ meglio che con $F_n$: con la legge adattata $P_{\hat\theta}$. Ricampionare dalla legge adattata dà il bootstrap parametrico. Produce leggi bootstrap regolari, corregge il massimo e dà valori p per test sul modello.

## Ricampionamento da un modello adattato

::: definition def:boot-parametric (Bootstrap parametrico)
Sia $\hat\theta$ una stima di $\theta$ nel modello $\{P_\theta\}$, per esempio lo [[maximum-likelihood-estimator|stimatore di massima verosimiglianza]] (@def:mle-mle). Il **bootstrap parametrico** estrae campioni $X_1^*, \dots, X_n^*$ i.i.d. da $P_{\hat\theta}$ e calcola la statistica su ognuno di essi. L'errore standard, la distorsione e gli intervalli vengono poi calcolati dalle repliche come nelle Sezioni 3 e 4.
:::

::: lean def:boot-parametric
:::

Cambia solo la legge da cui si campiona. Nel pacchetto Go, `Resample` campiona da $F_n$. Una versione parametrica la sostituisce con una funzione che campiona da $P_{\hat\theta}$, per esempio con la trasformazione dei quantili di P1 (@thm:quantile-transform), e mantiene il resto del codice.

::: example ex:boot-parametric-median (La mediana di un campione esponenziale)
Venti tempi di attesa sono simulati dalla legge esponenziale di media 1 (seme 32). La loro media è $\bar x = 1.018$ e la loro mediana è 0.730. Nel modello esponenziale la stima di massima verosimiglianza della media è $\bar x$. Il bootstrap parametrico estrae 2000 campioni di dimensione 20 dalla legge esponenziale di media 1.018 e dà l'errore standard 0.225 per la mediana. Il bootstrap non parametrico, con 2000 ricampionamenti dei dati, dà 0.190. La @fig:boot-parametric mostra le due leggi bootstrap.
:::

::: figure fig:boot-parametric {fig=p2-boot-parametric width=0.82}
Leggi bootstrap della mediana di 20 tempi di attesa esponenziali, ognuna da 2000 repliche. (a) Il bootstrap parametrico, dalla legge esponenziale adattata, è regolare. (b) Il bootstrap non parametrico si concentra su pochi valori vicino alla metà dei dati. Le linee tratteggiate indicano la mediana campionaria 0.730.
:::

Quale risposta è più vicina alla verità? La formula per campioni grandi della @prop:sdist-quantile-asymptotic dà l'errore standard $\frac{1}{2 f(m)\sqrt n}$ per una mediana $m$. Per la legge esponenziale di media $\mu$, la mediana è $\mu \ln 2$ e la densità in quel punto è $\frac{1}{2\mu}$, quindi la formula dà $\frac{\mu}{\sqrt n}$. Il suo valore per sostituzione è $\frac{1.018}{\sqrt{20}} = 0.228$. Il bootstrap parametrico è in accordo con questo valore, perché tutti e due usano il modello.

## Di nuovo il massimo

Per un campione uniforme su $(0, \theta)$, il bootstrap parametrico campiona dalla legge uniforme su $(0, X_{(n)})$. La legge di $X_{(n)}^*$ è allora continua, senza massa puntuale in $X_{(n)}$. C'è di più: una variabile uniforme su $(0, a)$ è $a$ volte una variabile uniforme su $(0, 1)$, quindi $\frac{X_{(n)}^*}{X_{(n)}}$ ha, dati i dati, la legge del massimo di $n$ variabili uniformi su $(0, 1)$. Questa è anche la legge di $\frac{X_{(n)}}{\theta}$. Quindi
$$ \frac{n(X_{(n)} - X_{(n)}^*)}{X_{(n)}} \quad \text{e} \quad \frac{n(\theta - X_{(n)})}{\theta} $$
hanno esattamente la stessa legge, per ogni $n$. Il bootstrap parametrico riproduce la legge dell'errore relativo senza nessun errore, e il problema del @thm:boot-max-fails scompare.

## Verificare un modello

Il Capitolo 6 tratta i test e i valori p in modo completo. Qui serve un'idea. Una [[test-statistic|statistica del test]] $T$ è grande quando i dati contraddicono un'[[null-hypothesis|ipotesi]] $H_0$. Il [[p-value|valore p]] del valore osservato $t$ è $P(T \ge t)$ (@def:hyt-p-value), calcolato sotto $H_0$. Un valore p piccolo è evidenza contro $H_0$. Quando la legge di $T$ sotto $H_0$ non ha una formula chiusa, il bootstrap parametrico la stima: si estraggono campioni dalla legge adattata sotto $H_0$ e si conta quante volte $T^* \ge t$.

::: example ex:boot-exponential-test (La legge è esponenziale?)
Per la legge esponenziale la deviazione standard è uguale alla media, quindi il coefficiente di variazione $T = \frac{S}{\bar X}$ dovrebbe essere vicino a 1. Per i 20 tempi di attesa dell'@ex:boot-parametric-median è $t = 0.921$. Estraiamo $B = 999$ campioni di dimensione 20 dalla legge esponenziale di media 1.018 (seme 41) e calcoliamo $T^*$ per ognuno. Di essi, 517 hanno $T^* \ge 0.921$, quindi il valore p bootstrap è $\frac{1 + 517}{1 + 999} = 0.518$. I dati non danno evidenza contro il modello esponenziale.
:::

Il rapporto $\frac{S}{\bar X}$ non cambia quando tutti i valori sono moltiplicati per lo stesso numero. Quindi la sua legge sotto il modello esponenziale è la stessa per ogni media, e la media adattata non conta. In questo caso il test bootstrap ha il livello esatto, come mostra la Sezione 8.

::: pitfall pit:boot-parametric-model (Il bootstrap parametrico si fida del modello)
Il bootstrap parametrico eredita ogni ipotesi del modello. Se i dati non sono esponenziali, un errore standard calcolato da campioni esponenziali può essere lontano dalla verità, e niente nelle repliche ci avverte. Controlla prima il modello, con un grafico o un test come l'@ex:boot-exponential-test, oppure riporta il bootstrap non parametrico accanto a quello parametrico.
:::

::: check chk:boot-parametric
1. Nel modello di Poisson, descrivi il bootstrap parametrico della statistica $\bar X^2$.
2. Per un modello normale adattato per massima verosimiglianza, qual è la legge bootstrap parametrico di $\bar X^*$ dati i dati?
3. Perché la legge di $\frac{S}{\bar X}$ è la stessa per ogni legge esponenziale?
:::
