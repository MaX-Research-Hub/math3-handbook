---
title: "La forma normale"
source: content/S22-statistics/08-sampling-distributions/05-sdi-clt.md
source_hash: "81776c7e"
translator: agent
reviewed_by: ""
---

Le Sezioni 3 e 4 hanno dato il centro e la dispersione di $\hat{p}$ e $\bar{x}$. Per calcolare probabilità, ci serve anche la forma. In tutte le nostre figure la forma era vicina alla curva normale del Capitolo 4, anche per un dado. Non è un caso.

## Da una popolazione asimmetrica a una campana

La popolazione di un dado è uniforme. Molte popolazioni reali sono asimmetriche. Ecco un esempio inventato.

::: example ex:sdi-sport (Ore di sport)
In una scuola inventata, gli studenti fanno da 0 a 6 ore di sport a settimana, in ore intere, con le proporzioni $0.30, 0.25, 0.15, 0.10, 0.08, 0.07, 0.05$ per 0, 1, ..., 6 ore. La media è $\mu = 0.25 + 0.30 + 0.30 + 0.32 + 0.35 + 0.30 = 1.82$ ore, e la deviazione standard è $\sigma \approx 1.81$ ore. La distribuzione ha il suo picco in 0 e una coda lunga a destra.
:::

La @fig:sdi-skewed mostra la distribuzione campionaria esatta di $\bar{x}$ per $n = 1$, 4 e 16. Per $n = 4$ la coda a destra è più corta. Per $n = 16$ le barre seguono quasi la curva normale con centro $\mu$ e deviazione standard $\frac{\sigma}{\sqrt{16}} \approx 0.45$. Questo vale in generale, ed è uno dei risultati principali della probabilità.

::: figure fig:sdi-skewed {fig=s22-sdi-skewed width=1}
La distribuzione campionaria esatta del numero medio di ore di sport nella scuola inventata dell'@ex:sdi-sport. (a) $n = 1$, la popolazione stessa. (b) $n = 4$. (c) $n = 16$, con la curva normale di media 1.82 e deviazione standard $\frac{1.81}{4} \approx 0.45$. La retta tratteggiata indica $\mu = 1.82$.
:::

::: remark rem:sdi-clt (Il teorema del limite centrale)
Estraiamo campioni casuali di dimensione $n$ con reinserimento da una popolazione con media $\mu$ e deviazione standard $\sigma > 0$. Quando $n$ è grande, la distribuzione campionaria di $\bar{x}$ è vicina alla distribuzione normale con media $\mu$ e deviazione standard $\frac{\sigma}{\sqrt{n}}$. In particolare, per ogni $z$, la probabilità $P\left(\frac{\bar{x} - \mu}{\sigma/\sqrt{n}} \le z\right)$ è vicina a $\Phi(z)$, e la differenza tende a 0 al crescere di $n$. Questo è il **teorema del limite centrale**. Lo usiamo senza dimostrazione, perché la dimostrazione richiede strumenti che questo libro non ha.
:::

Il teorema non dice nulla sulla forma della popolazione. Altezze, redditi, ore di sport e zeri e uni danno tutti medie campionarie con forma a campana, se il campione è abbastanza grande. Per una proporzione campionaria, la popolazione è una lista di zeri e uni, quindi il teorema si applica a $\hat{p}$ con centro $p$ e deviazione standard $\sqrt{\frac{p(1 - p)}{n}}$.

## Probabilità dalla curva normale

Con il teorema del limite centrale, una probabilità riguardante $\hat{p}$ o $\bar{x}$ diventa un'area sotto la curva normale. Trasformiamo la statistica in un punteggio z sottraendo il suo centro e dividendo per il suo errore standard.

::: example ex:sdi-poll-tail (Un sondaggio con 1000 persone)
In una città, esattamente metà degli elettori sostiene un nuovo parco. Un sondaggio interroga 1000 elettori scelti a caso. Qual è la probabilità che $\hat{p} \ge 0.52$? Qui $\operatorname{SE}(\hat{p}) \approx 0.0158$, quindi 0.52 ha punteggio z $\frac{0.52 - 0.5}{0.0158} \approx 1.265$. La curva normale dà $1 - \Phi(1.265) \approx 0.103$. La probabilità binomiale esatta di 520 o più è circa 0.109.
:::

Quindi un sondaggio può mostrare il 52% di consenso quando il valore vero è il 50%: succede circa una volta su dieci. La @fig:sdi-poll mostra le barre della distribuzione esatta e la curva normale. È difficile distinguerle.

::: figure fig:sdi-poll {fig=s22-sdi-poll width=1}
La distribuzione campionaria di $\hat{p}$ per un sondaggio di 1000 elettori con $p = 0.5$, con la curva normale. Le barre più scure sono i campioni con $\hat{p} \ge 0.52$. La loro probabilità totale è circa 0.109, e l'area sotto la curva normale a destra di 0.52 è circa 0.103.
:::

::: proposition prop:sdi-95 (La regola del 95% per una statistica)
Se una statistica ha una distribuzione campionaria normale con centro $c$ ed errore standard $\operatorname{SE}$, allora la probabilità che cada tra $c - 1.96\operatorname{SE}$ e $c + 1.96\operatorname{SE}$ è 0.95.
:::

::: proof
La statistica $T$ cade in quell'intervallo esattamente quando il suo punteggio z $\frac{T - c}{\operatorname{SE}}$ è compreso tra $-1.96$ e 1.96. Per la distribuzione normale, questa probabilità è $\Phi(1.96) - \Phi(-1.96) = 0.95$, come nel Capitolo 4.
:::

Per il sondaggio di 1000 elettori, $1.96 \operatorname{SE} \approx 0.031$. Quindi in circa il 95% di tutti i sondaggi di questo tipo, $\hat{p}$ è entro 3.1 punti percentuali da $p$. La probabilità binomiale esatta è circa 0.946. Questo fatto è alla base degli intervalli di confidenza del Capitolo 9.

## Quando $n$ è abbastanza grande?

Per la proporzione campionaria, una regola comune è che la curva normale è una buona approssimazione quando $np \ge 10$ e $n(1 - p) \ge 10$ [@diez2019]. Cioè ci aspettiamo almeno 10 successi e almeno 10 insuccessi. Per una media campionaria, più la popolazione è asimmetrica, più $n$ deve essere grande. Per una popolazione simmetrica come un dado, $n = 5$ è spesso sufficiente, come mostra la @fig:sdi-dice.

::: pitfall
Un evento raro richiede un campione grande. Per $p = 0.05$ e $n = 20$, il numero $X$ di successi assume i valori $0, 1, 2, 3, 4$ con probabilità circa $0.358, 0.377, 0.189, 0.060, 0.013$. Questo è lontano da una campana. La curva normale con media 1 e deviazione standard $\sqrt{20 \cdot 0.05 \cdot 0.95} \approx 0.97$ dà una probabilità di circa 0.15 a valori sotto 0, che sono impossibili. Qui $np = 1$, ben lontano da 10.
:::

::: check chk:sdi-clt
1. Una popolazione ha $\mu = 60$ e $\sigma = 12$. Per campioni di $n = 36$, trova la probabilità che $\bar{x}$ sia superiore a 63, usando la curva normale. Usa $\Phi(1.5) \approx 0.933$.
2. La curva normale è una buona approssimazione per $\hat{p}$ con $n = 50$ e $p = 0.1$? Usa la regola pratica.
3. Per un sondaggio di 1000 elettori con $p = 0.5$, tra quali due valori cade $\hat{p}$ in circa il 95% di tutti i campioni?
:::
