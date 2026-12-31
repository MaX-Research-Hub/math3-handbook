---
title: Errori standard e distorsione
source: content/P2-statistics/09-bootstrap/03-boot-standard-error.md
source_hash: "980731d4"
translator: agent
reviewed_by: ""
---

L'[[standard-error|errore standard]] di una stima è la deviazione standard della sua distribuzione campionaria. È il primo numero che un lettore vuole accanto a una stima. Questa sezione lo calcola con il bootstrap per la mediana e per una correlazione, dove le formule del Capitolo 2 richiedono ipotesi o quantità sconosciute. Stima anche la distorsione e risponde alla domanda pratica di quanti ricampionamenti estrarre.

## L'errore standard bootstrap

::: definition def:boot-standard-error (Errore standard e distorsione bootstrap)
L'**errore standard bootstrap** ideale di $\hat\theta$ è $\operatorname{se}_{\mathrm{boot}} = \big(\operatorname{Var}^* \hat\theta^*\big)^{1/2}$, la deviazione standard della legge bootstrap. La sua stima Monte Carlo da $B$ repliche è
$$ \widehat{\operatorname{se}}_{\mathrm{boot}} = \Big( \frac{1}{B - 1} \sum_{b=1}^B \big(\hat\theta_b^* - \bar\theta^*\big)^2 \Big)^{1/2} , \qquad \bar\theta^* = \frac1B \sum_{b=1}^B \hat\theta_b^* . $$
La **stima bootstrap della distorsione** di $\hat\theta$ è $E^* \hat\theta^* - \hat\theta$, stimata da $\bar\theta^* - \hat\theta$.
:::

::: lean def:boot-standard-error
:::

La stima della distorsione è di nuovo il principio di sostituzione. La distorsione $E_F\, s(X) - T(F)$ è un funzionale di $F$, e il suo valore per sostituzione è $E^* s(X^*) - T(F_n)$, con $T(F_n) = \hat\theta$ quando $\hat\theta$ è la stima per sostituzione. Per la media, l'@ex:boot-three-points dà $\operatorname{se}_{\mathrm{boot}} = \frac{\hat\sigma}{\sqrt n}$ e la stima della distorsione 0. Per i dati sul sonno questo è $\frac{1.167}{\sqrt{10}} = 0.369$, un po' inferiore al solito $\frac{s}{\sqrt n} = 0.389$, poiché $\hat\sigma^2 = \frac{n-1}{n} s^2$.

## La mediana dei dati sul sonno

Per dieci valori si possono elencare tutti i 92378 ricampionamenti distinti, con le loro probabilità dall'@eq:boot-multinomial. Sommando le probabilità dei ricampionamenti con mediane uguali si ottiene la legge bootstrap esatta della mediana, nella @fig:boot-median. È concentrata su soli 35 valori, perché la mediana di un ricampionamento è un valore dei dati o la media di due valori dei dati.

::: figure fig:boot-median {fig=p2-boot-median width=0.68}
La legge bootstrap esatta della mediana dei dati sul sonno, da tutti i 92378 ricampionamenti distinti. Il valore 1.3 ha massa 0.308, e i valori 1.25 e 1.35 hanno massa 0.133 ognuno.
:::

::: example ex:boot-sleep-median (L'errore standard di una mediana)
La legge bootstrap della @fig:boot-median ha media 1.3288 e deviazione standard 0.2286. Quindi l'errore standard bootstrap ideale della mediana è $\operatorname{se}_{\mathrm{boot}} = 0.229$, e la stima della distorsione è $1.329 - 1.3 = 0.029$. Con $B = 200$ ricampionamenti, un'esecuzione con un seme fisso dà $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.220$, e con $B = 2000$ dà 0.239. Tutti e due sono vicini al valore esatto, e la differenza tra loro è errore Monte Carlo.
:::

Una stima della distorsione di 0.029 accanto a un errore standard di 0.229 dice che la distorsione qui non conta. La stima corretta per la distorsione $\hat\theta - (\bar\theta^* - \hat\theta) = 2\hat\theta - \bar\theta^*$ sarebbe $1.271$. Ma $\bar\theta^*$ porta con sé errore Monte Carlo, e la correzione aggiunge varianza. Per il @thm:pest-bias-variance una correzione riduce l'errore quadratico medio solo quando la distorsione è grande rispetto all'errore standard.

## La correlazione di 15 coppie

Il bootstrap di una statistica di coppie ricampiona coppie, così che ogni $x_i$ resta con il suo $y_i$. Ricampionare separatamente i valori $x$ e i valori $y$ distruggerebbe la dipendenza che la correlazione misura.

::: example ex:boot-correlation (L'errore standard di una correlazione)
Quindici coppie sono simulate da una legge normale su $\mathbb{R}^2$ con correlazione 0.6 (seme 15). La loro correlazione campionaria è $r = 0.569$. Con $B = 2000$ ricampionamenti di coppie, $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.202$. Per coppie normali, il metodo delta del Capitolo 2 (@prop:sdist-delta-method) dà l'approssimazione $\frac{1 - \rho^2}{\sqrt n}$, e il suo valore per sostituzione è $\frac{1 - 0.569^2}{\sqrt{15}} = 0.175$. Il bootstrap non suppone coppie normali. La @fig:boot-correlation mostra le coppie e le repliche.
:::

::: figure fig:boot-correlation {fig=p2-boot-correlation width=0.82}
(a) Quindici coppie simulate con correlazione campionaria $r = 0.569$. (b) L'istogramma di $r^*$ per 2000 campioni bootstrap di coppie. La legge è asimmetrica a sinistra: $r^*$ non può superare 1, e alcuni ricampionamenti danno valori sotto 0.
:::

L'istogramma della @fig:boot-correlation è lontano da quello di una legge normale. Una deviazione standard non descrive questa forma. La Sezione 4 usa tutta la legge bootstrap per costruire intervalli.

## Quanti ricampionamenti

Per la @prop:boot-mc-error l'errore Monte Carlo decresce come $\frac{1}{\sqrt B}$. Per l'errore standard c'è una semplice approssimazione. Se la legge bootstrap ha deviazione standard $\sigma$ e quarto momento centrale $\mu_4$, allora per $B$ grande il metodo delta dà
$$ \operatorname{sd}\big(\widehat{\operatorname{se}}_{\mathrm{boot}} \mid \text{dati}\big) \approx \frac{\sqrt{\mu_4 - \sigma^4}}{2\sigma\sqrt B} , $$ {#eq:boot-se-mc}
che è $\frac{\sigma}{\sqrt{2B}}$ per una legge normale (@exr:boot-mc-se). La @fig:boot-b mostra tre esecuzioni per la mediana dei dati sul sonno.

::: figure fig:boot-b {fig=p2-boot-b width=0.68}
L'errore standard bootstrap della mediana dei dati sul sonno in funzione del numero $B$ di ricampionamenti, per tre esecuzioni, su scala logaritmica. La linea tratteggiata è il valore esatto 0.229. Le curve grigie sono 0.229 più o meno due deviazioni standard Monte Carlo dall'@eq:boot-se-mc.
:::

La fascia della @fig:boot-b ha semiampiezza 0.072 a $B = 200$ e 0.023 a $B = 2000$. L'errore statistico è molto più grande: un errore standard da dieci osservazioni è a sua volta incerto, e non di poco. Efron e Hastie consigliano $B = 200$, che di solito basta per un errore standard, e 1000 o 2000 per gli intervalli della sezione successiva, che usano le code della legge [@efron2016, Sezione 10.2].

::: check chk:boot-standard-error
1. Le repliche 2, 4, 3, 5, 6 sono i valori di $\hat\theta^*$ da $B = 5$ ricampionamenti, e $\hat\theta = 3.5$. Calcola $\widehat{\operatorname{se}}_{\mathrm{boot}}$ e la stima della distorsione.
2. Perché un bootstrap di una correlazione deve ricampionare coppie e non singoli valori?
3. Per una legge bootstrap normale con $\sigma = 0.2$, quanto deve essere grande $B$ perché la deviazione standard Monte Carlo di $\widehat{\operatorname{se}}_{\mathrm{boot}}$ sia al massimo 0.005?
:::
