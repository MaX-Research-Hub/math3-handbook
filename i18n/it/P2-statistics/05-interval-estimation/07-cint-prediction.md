---
title: Previsione e dimensione del campione
source: content/P2-statistics/05-interval-estimation/07-cint-prediction.md
source_hash: "7f98d533"
translator: agent
reviewed_by: ""
---

Un intervallo di confidenza riguarda un parametro. Un paziente che pensa di prendere il secondo farmaco vuole sapere il guadagno per una persona, una nuova variabile aleatoria. Questa sezione dà intervalli per una nuova osservazione e poi trasforma l'ampiezza di un intervallo in una regola per la dimensione di uno studio.

::: definition def:cint-prediction-interval (Intervallo di previsione)
Siano $X_1, \ldots, X_n, X_{n+1}$ i.i.d. con legge $P_\theta$, dove $X_{n+1}$ è un valore futuro che non osserviamo. Un **intervallo di previsione** con livello $1 - \alpha$ è un intervallo aleatorio $[L, U]$, calcolato da $X_1, \ldots, X_n$, tale che
$$ P_\theta(L \le X_{n+1} \le U) \ge 1 - \alpha \quad \text{per ogni } \theta . $$
:::

::: lean def:cint-prediction-interval
:::

Sia $[L, U]$ sia $X_{n+1}$ sono aleatori. La probabilità tiene conto di due fonti di errore: l'errore nella stima della legge e la dispersione del nuovo valore attorno alla sua media.

::: proposition prop:cint-prediction (L'intervallo di previsione normale)
Per un campione i.i.d. da $\mathcal N(\mu, \sigma^2)$ con $n \ge 2$,
$$ \bar X_n \pm t_{n-1, \alpha/2} \, S_n \sqrt{1 + \frac1n} $$
è un intervallo di previsione per $X_{n+1}$ con livello esatto $1 - \alpha$.
:::

::: proof
Il nuovo valore $X_{n+1}$ è indipendente da $(\bar X_n, S_n^2)$ e $\bar X_n$ è indipendente da $S_n^2$ (@thm:sdist-normal-sample). Quindi $X_{n+1} - \bar X_n$ è normale con media 0 e varianza $\sigma^2 (1 + \frac1n)$, ed è indipendente da $\frac{(n-1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$. Per la @def:sdist-t,
$$ \frac{X_{n+1} - \bar X_n}{S_n \sqrt{1 + 1/n}} \sim t(n - 1) , $$
per ogni $\mu$ e $\sigma$. L'evento $|\,\cdot\,| \le t_{n-1,\alpha/2}$ è l'evento nell'enunciato, e la sua probabilità è $1 - \alpha$.
:::

::: lean prop:cint-prediction
:::

::: example ex:cint-sleep-prediction (Un nuovo paziente)
Per le differenze nel sonno, $\bar x = 1.58$, $s = 1.230$, e $t_{9,0.025} = 2.262$. L'intervallo di previsione al 95% per l'aumento di un nuovo paziente è
$$ 1.58 \pm 2.262 \cdot 1.230 \cdot \sqrt{1.1} = 1.58 \pm 2.918 = [-1.34, 4.50] \text{ ore} . $$
L'intervallo di confidenza per l'aumento medio è $[0.70, 2.46]$. L'aumento medio è quasi certamente positivo, ma un singolo paziente potrebbe dormire meno con il secondo farmaco.
:::

Al crescere di $n$, l'intervallo di confidenza per $\mu$ si restringe al punto $\mu$, mentre l'intervallo di previsione tende a $\mu \pm z_{\alpha/2} \sigma$, la parte centrale della legge di un'osservazione (@fig:cint-prediction). Più dati ci dicono di più sulla legge, ma non possono rendere meno casuale un singolo nuovo valore.

::: figure fig:cint-prediction {fig=p2-cint-prediction width=1}
Le semiampiezze dell'intervallo di confidenza al 95% $t_{n-1,0.025} \frac{\sigma}{\sqrt n}$ (in colore) e dell'intervallo di previsione $t_{n-1,0.025} \, \sigma \sqrt{1 + \frac1n}$ (scuro) in funzione di $n$, in unità di $\sigma$, con $S_n$ sostituito da $\sigma$. La prima tende a 0, la seconda a $z_{0.025} = 1.96$ (tratteggiata).
:::

::: pitfall pit:cint-prediction-normality (Un intervallo di previsione dipende dalla forma della legge)
Il teorema del limite centrale salva l'intervallo $t$ per campioni grandi da una legge non normale, ma non salva un intervallo di previsione. L'intervallo riguarda un singolo valore $X_{n+1}$, la cui legge non diventa normale al crescere di $n$. Per una legge asimmetrica, come i tempi di attesa, l'intervallo normale divide l'errore in parti uguali tra i due lati, mentre gli errori veri cadono quasi tutti da un solo lato. Usa i quantili di un modello adattato, oppure le statistiche d'ordine del campione, al posto di $\pm t S$.
:::

## La dimensione di un campione

Prima di uno studio, puoi scegliere $n$ in modo che l'intervallo abbia una semiampiezza prefissata $E$. S22 chiamava questa semiampiezza margine di errore.

::: proposition prop:cint-sample-size (Dimensione del campione per un'ampiezza prefissata)
1. Per una media normale con $\sigma$ noto, l'intervallo $\bar X_n \pm z_{\alpha/2} \frac{\sigma}{\sqrt n}$ ha semiampiezza al più $E$ se e solo se $n \ge \bigl( \frac{z_{\alpha/2} \sigma}{E} \bigr)^2$.
2. Per una proporzione, l'intervallo di Wald ha semiampiezza al più $E$ per ogni valore di $\hat p$ se $n \ge \bigl( \frac{z_{\alpha/2}}{2E} \bigr)^2$.
:::

::: proof
La parte 1 è la disuguaglianza $z_{\alpha/2} \frac{\sigma}{\sqrt n} \le E$, risolta rispetto a $n$. Per la parte 2, $\hat p(1 - \hat p) \le \frac14$ per ogni $\hat p \in [0, 1]$, con uguaglianza per $\frac12$, quindi la semiampiezza è al più $\frac{z_{\alpha/2}}{2\sqrt n}$, e si applica la parte 1 con $\sigma = \frac12$.
:::

::: lean prop:cint-sample-size
:::

::: example ex:cint-poll (Un sondaggio e una prova sulle batterie)
Un sondaggio vuole un margine di errore del 95% di 3 punti percentuali. La parte 2 dà $n \ge \bigl(\frac{1.96}{0.06}\bigr)^2 = 1067.1$, quindi 1068 persone. Ecco perché molti sondaggi intervistano circa mille persone. Per raddoppiare la precisione, riducendo il margine a 1.5 punti, servono quattro volte più persone, 4269.

Ana vuole la durata media della marca B entro mezz'ora. Il suo primo campione suggerisce $\sigma \approx 1.3$ ore, ma una stima da un campione piccolo può essere troppo bassa, quindi fa i conti con $\sigma = 2$. La parte 1 dà $n \ge \bigl(\frac{1.96 \cdot 2}{0.5}\bigr)^2 = 61.5$, quindi 62 batterie. Con $\sigma$ incognita userà l'intervallo $t$. Per $n$ vicino a 64, il suo valore $t_{n-1, 0.025}$ è circa 2.00, e $\bigl(\frac{2.00 \cdot 2}{0.5}\bigr)^2 = 64$, quindi prende 64 batterie.
:::

La regola $n \propto \frac{1}{E^2}$ è il fatto principale sulle dimensioni dei campioni: ogni cifra di precisione in più costa cento volte i dati. Il margine di errore di un sondaggio copre solo l'errore casuale del campionamento. Le persone che rifiutano di rispondere, o un elenco di nomi che esclude una parte della popolazione, causano errori che nessun campione, per quanto grande, elimina.

::: check chk:cint-prediction
1. Un campione normale di dimensione 25 ha $\bar x = 50$ e $s = 4$. Dai l'intervallo di confidenza al 95% per $\mu$ e l'intervallo di previsione al 95% per un nuovo valore, con $t_{24, 0.025} = 2.064$.
2. Quanti lanci di una moneta servono per un intervallo al 95% per $p$ con semiampiezza al più 0.01?
3. Nella parte 1 della @prop:cint-sample-size, come cambia $n$ se $\sigma$ raddoppia e $E$ raddoppia?
:::
