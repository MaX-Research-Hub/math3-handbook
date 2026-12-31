---
title: Test per dati normali
source: content/P2-statistics/06-hypothesis-tests/05-hyt-t-tests.md
source_hash: "6a70b839"
translator: agent
reviewed_by: ""
---

Il test z richiede la deviazione standard $\sigma$, che di rado è nota. La statistica di Student sostituisce $\sigma$ con $S_n$ e paga con una legge $t$ al posto della legge normale. Ogni pivot del Capitolo 5 dà un test nello stesso modo: fissa il parametro al suo valore sotto $H_0$ e il pivot diventa una statistica con legge nota.

## Un campione

::: proposition prop:hyt-t-test (Il test t per un campione)
Siano $X_1, \ldots, X_n$ un [[iid-sample|campione i.i.d.]] da $\mathcal N(\mu, \sigma^2)$ con $n \ge 2$, e sia
$$ T = \frac{\sqrt n (\bar X_n - \mu_0)}{S_n} . $$
Il test che rifiuta $H_0 : \mu = \mu_0$ quando $|T| > t_{n-1, \alpha/2}$ ha ampiezza $\alpha$, per ogni $\sigma$. Lo stesso vale per il test di $H_0 : \mu \le \mu_0$ che rifiuta quando $T > t_{n-1, \alpha}$.
:::

::: proof
Sotto $\mu = \mu_0$, $T$ ha legge $t(n-1)$ per ogni $\sigma$ (@cor:sdist-t-normal-sample), quindi $P(|T| > t_{n-1, \alpha/2}) = \alpha$. Per il test unilaterale e $\mu < \mu_0$, scrivi $T = T_0 + \frac{\sqrt n (\mu - \mu_0)}{S_n}$, dove $T_0 = \frac{\sqrt n (\bar X_n - \mu)}{S_n}$ ha legge $t(n-1)$. Il secondo termine è negativo, quindi $P_\mu(T > t_{n-1,\alpha}) \le P(T_0 > t_{n-1,\alpha}) = \alpha$, con uguaglianza per $\mu = \mu_0$.
:::

::: lean prop:hyt-t-test
:::

Questo è il **test t**. Il suo valore p per il test bilaterale è $2 P(t(n-1) \ge |t|)$, per il valore osservato $t$. La funzione `OneSampleT` di `examples/P2/hypothesis` restituisce $t$, i gradi di libertà e questo valore p.

::: example ex:hyt-sleep-t (I dati sul sonno)
Le dieci differenze dei dati sul sonno (@ex:desc-sleep-pairs) sono
$$ 1.2, \; 2.4, \; 1.3, \; 1.3, \; 0.0, \; 1.0, \; 1.8, \; 0.8, \; 4.6, \; 1.4 , $$
con $\bar d = 1.58$ e $s = 1.230$. I dati accoppiati danno un campione di differenze, e il test t su $\mu = 0$ si applica ad esso (@prop:cint-paired):
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.230} = 4.062 , $$
con 9 gradi di libertà. Il valore p bilaterale è $2 P(t(9) \ge 4.062) = 0.0028$, e il valore p unilaterale è 0.0014. Il test rifiuta sia al livello 0.05 sia al livello 0.01: il secondo farmaco aumenta il sonno.
:::

La funzione `PairedT` prende le due colonne, forma le differenze e chiama `OneSampleT`. Restituisce $t = 4.0621$ e $p = 0.0028$ sui dati sul sonno.

## Due campioni

::: proposition prop:hyt-two-sample (Il test t per due campioni)
Siano $X_1, \ldots, X_m$ e $Y_1, \ldots, Y_n$ campioni indipendenti da $\mathcal N(\mu_1, \sigma^2)$ e $\mathcal N(\mu_2, \sigma^2)$, con $m, n \ge 2$, e sia $S_p^2$ la [[pooled-variance|varianza combinata]]. Sotto $H_0 : \mu_1 = \mu_2$, la statistica
$$ T = \frac{\bar X - \bar Y}{S_p \sqrt{\frac1m + \frac1n}} $$
ha legge $t(m+n-2)$. Il test che rifiuta quando $|T| > t_{m+n-2, \alpha/2}$ ha ampiezza $\alpha$.
:::

::: proof
La dimostrazione del @thm:cint-two-sample-t mostra che $\frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{S_p \sqrt{1/m + 1/n}}$ ha legge $t(m+n-2)$ per tutti i valori di $\mu_1$, $\mu_2$ e $\sigma$. Sotto $H_0$ il termine $\mu_1 - \mu_2$ vale 0.
:::

::: lean prop:hyt-two-sample
:::

Questo è il **test t per due campioni**. Per le batterie di Ana (@ex:cint-batteries), le medie sono 19.825 e 17.580 ore, e $s_p^2 = \frac{7 \cdot 3.945 + 9 \cdot 1.753}{16} = 2.712$. Quindi
$$ t = \frac{2.245}{\sqrt{2.712 \cdot (\frac18 + \frac1{10})}} = 2.874 , $$
con 16 gradi di libertà e valore p 0.0110. La marca A dura più a lungo, al livello 0.05.

Il test combinato suppone varianze uguali. Il **test di Welch** elimina l'ipotesi e usa la statistica
$$ T_W = \frac{\bar X - \bar Y}{\sqrt{\frac{S_1^2}{m} + \frac{S_2^2}{n}}} , $$
con legge approssimata $t_\nu$ della @prop:cint-welch sotto $H_0$. Per le batterie, $t_W = 2.746$ e $\nu = 11.71$, quindi il valore p è 0.0181. È maggiore del valore p del test combinato, perché il test di Welch usa meno gradi di libertà e, in questo caso, un errore standard più grande. Le funzioni `TwoSampleT` e `Welch` calcolano tutti e due i test.

## Due varianze

Per confrontare $\sigma_1^2$ e $\sigma_2^2$, usa $F = \frac{S_1^2}{S_2^2}$. Sotto $H_0 : \sigma_1 = \sigma_2$, ha legge $F_{m-1, n-1}$ (@def:sdist-f), poiché $\frac{(m-1) S_1^2}{\sigma^2}$ e $\frac{(n-1) S_2^2}{\sigma^2}$ sono variabili chi-quadrato indipendenti (@thm:sdist-normal-sample). Il test F bilaterale rifiuta quando $F > F_{m-1,n-1,\alpha/2}$ oppure $F < F_{m-1,n-1,1-\alpha/2}$. Per le batterie, $F = \frac{3.945}{1.753} = 2.251$ con $(7, 9)$ gradi di libertà. I limiti sono 0.207 e 4.197, e il valore p bilaterale è 0.256: i dati non mostrano una differenza di varianze.

Questo non dimostra che le varianze siano uguali (@pit:hyt-accept), e il test F è sensibile alla normalità dei dati. Molti statistici usano il test di Welch fin dall'inizio.

## La potenza del test t

Sotto $\mu \ne \mu_0$, la statistica $T$ non ha più legge $t$. Scrivi $d = \frac{\mu - \mu_0}{\sigma}$, $\delta = \sqrt n\, d$ e $k = n - 1$. Allora
$$ T = \frac{\sqrt n (\bar X_n - \mu_0) / \sigma}{S_n / \sigma} = \frac{Z + \delta}{\sqrt{V / k}} , $$
con $Z \sim \mathcal N(0, 1)$ e $V = \frac{k S_n^2}{\sigma^2} \sim \chi^2(k)$ indipendenti. La legge di $T$ è la legge $t$ non centrale con $k$ gradi di libertà e parametro di non centralità $\delta$. La potenza del test bilaterale dipende da $\mu$, $\sigma$ e $n$ solo attraverso $d$ e $n$. Dato $V = v$, è $P(|Z + \delta| > c \sqrt{v / k})$ con $c = t_{k, \alpha/2}$, e la potenza è la media di questa rispetto alla legge di $V$. La funzione `TPower` di `examples/P2/hypothesis` calcola l'integrale con la regola di Simpson.

La funzione `TPowerSim` lo verifica per simulazione, e con 20 000 prove e un seme fisso i due valori differiscono meno di 0.01. La tabella e la @fig:hyt-t-power danno la potenza a $\alpha = 0.05$.

| $n$ | $d = 0.5$ | $d = 1$ |
|---|---|---|
| 5 | 0.141 | 0.401 |
| 10 | 0.293 | 0.803 |
| 20 | 0.565 | 0.989 |
| 40 | 0.869 | 1.000 |

::: figure fig:hyt-t-power {fig=p2-hyt-t-power width=1}
La potenza del test t bilaterale di ampiezza 0.05 in funzione dell'effetto $d$, per $n = 5$, 10, 20 e 40, dalla legge $t$ non centrale. La linea tratteggiata indica la potenza 0.8, che $n = 10$ raggiunge vicino a $d = 1$ e $n = 40$ vicino a $d = 0.45$.
:::

Per $n = 10$ e $d = 1$, il test z bilaterale con $\sigma$ nota ha potenza $\Phi(\sqrt{10} - 1.96) = 0.885$, contro 0.803 del test t. La differenza è il prezzo della stima di $\sigma$ da dieci valori; con quaranta valori è piccola. Per pianificare uno studio, scegli l'effetto minimo che ti interessa e trova l'$n$ per la potenza 0.8 o 0.9 (@exr:hyt-t-power-compute).

::: pitfall pit:hyt-one-sided-after (Scegliere il lato dopo aver visto i dati)
Un test unilaterale al livello 0.05 rifiuta per $t > t_{k, 0.05}$, una soglia più bassa di quella bilaterale $t_{k, 0.025}$. Se si guarda prima il segno di $\bar x - \mu_0$ e poi si testa in quella direzione, si rifiuta quando $|T| > t_{k, 0.05}$. L'ampiezza reale è 0.10, il doppio del livello dichiarato. Scegli il lato prima di vedere i dati, sulla base della domanda, e spiega perché.
:::

::: check chk:hyt-t-tests
1. Nove sacchi di riso hanno massa media 996 g e $s = 6$ g. Testa $\mu = 1000$ contro $\mu \ne 1000$ al livello 0.05, con $t_{8, 0.025} = 2.306$.
2. Perché il test t per dati accoppiati sui dati sul sonno usa 9 gradi di libertà, mentre il test combinato sulle due colonne ne usa 18?
3. Dimostra che la potenza del test t bilaterale a $d$ è uguale alla sua potenza a $-d$.
:::
