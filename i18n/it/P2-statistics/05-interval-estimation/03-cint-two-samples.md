---
title: Due campioni
source: content/P2-statistics/05-interval-estimation/03-cint-two-samples.md
source_hash: "8bc849d5"
translator: agent
reviewed_by: ""
---

Molti studi confrontano due gruppi: una nuova terapia e una vecchia, due macchine, due marche. Il parametro di interesse è una differenza di medie, $\mu_1 - \mu_2$, oppure un rapporto di varianze. Il modo di raccogliere i dati conta. Due campioni indipendenti richiedono un intervallo, i dati accoppiati ne richiedono un altro.

::: example ex:cint-batteries (Due marche di batterie)
Ana usa batterie ricaricabili di due marche nella stessa fotocamera finché si scaricano, e registra le ore. I valori sono simulati da leggi normali con un seme fisso. Marca A, con $m = 8$ batterie:
$$ 18.4, \; 20.5, \; 16.2, \; 22.8, \; 21.3, \; 19.4, \; 19.4, \; 20.6 . $$
Marca B, con $n = 10$ batterie:
$$ 16.7, \; 16.8, \; 19.7, \; 19.0, \; 17.3, \; 17.2, \; 18.0, \; 15.7, \; 16.3, \; 19.1 . $$
Le medie sono $\bar x = 19.825$ e $\bar y = 17.580$, e le varianze campionarie sono $s_1^2 = 3.945$ e $s_2^2 = 1.753$. La @fig:cint-two-sample mostra i due campioni.
:::

::: figure fig:cint-two-sample {fig=p2-cint-two-sample width=1}
Le ore delle batterie di Ana come diagrammi a punti, marca A sopra e marca B sotto, con le due medie come brevi tratti verticali. Sotto, l'intervallo combinato al 95% $[0.59, 3.90]$ e l'intervallo di Welch $[0.46, 4.03]$ per $\mu_1 - \mu_2$, con la stima 2.245.
:::

## Varianze uguali

Siano $X_1, \ldots, X_m$ un campione da $\mathcal N(\mu_1, \sigma^2)$ e $Y_1, \ldots, Y_n$ un campione indipendente da $\mathcal N(\mu_2, \sigma^2)$, con la stessa $\sigma$. Ogni varianza campionaria stima $\sigma^2$, e la **varianza combinata** le unisce con pesi uguali ai rispettivi gradi di libertà:
$$ S_p^2 = \frac{(m - 1) S_1^2 + (n - 1) S_2^2}{m + n - 2} . $$

::: theorem thm:cint-two-sample-t (L'intervallo $t$ per due campioni)
Sotto queste ipotesi, con $m, n \ge 2$,
$$ \bar X - \bar Y \pm t_{m+n-2, \alpha/2} \, S_p \sqrt{\frac1m + \frac1n} $$
è un intervallo di confidenza per $\mu_1 - \mu_2$ con livello esatto $1 - \alpha$.
:::

::: proof
I due campioni sono indipendenti, quindi $\bar X - \bar Y$ è normale con media $\mu_1 - \mu_2$ e varianza $\sigma^2 (\frac1m + \frac1n)$. Sia $Z$ la sua forma standardizzata. Per il @thm:sdist-normal-sample, $\frac{(m-1)S_1^2}{\sigma^2} \sim \chi^2(m-1)$ è indipendente da $\bar X$, e $\frac{(n-1)S_2^2}{\sigma^2} \sim \chi^2(n-1)$ è indipendente da $\bar Y$. I due campioni sono indipendenti, quindi le quattro variabili $\bar X, S_1^2, \bar Y, S_2^2$ sono indipendenti. Per la @prop:sdist-chi-squared-additive, $V = \frac{(m+n-2)S_p^2}{\sigma^2} \sim \chi^2(m + n - 2)$, e $V$ è indipendente da $Z$. Per la @def:sdist-t,
$$ \frac{Z}{\sqrt{V/(m+n-2)}} = \frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{S_p \sqrt{\frac1m + \frac1n}} \sim t(m + n - 2) , $$
per ogni valore dei parametri. Questo è un pivot, decrescente in $\mu_1 - \mu_2$, e il @thm:cint-pivot-interval dà l'intervallo.
:::

::: lean thm:cint-two-sample-t
:::

Per i dati di Ana, $s_p^2 = \frac{7 \cdot 3.945 + 9 \cdot 1.753}{16} = 2.712$, quindi $s_p = 1.647$ e l'errore standard è $1.647 \sqrt{\frac18 + \frac1{10}} = 0.781$. Con $t_{16, 0.025} = 2.120$, l'intervallo è $2.245 \pm 1.656 = [0.59, 3.90]$ ore. La marca A dura più a lungo, di un tempo compreso tra mezz'ora e quattro ore.

## Varianze diverse

Se $\sigma_1 \ne \sigma_2$, la varianza combinata mescola due cose diverse e il pivot esatto si perde. Questo è il problema di Behrens e Fisher, e non esiste un intervallo esatto semplice. La risposta approssimata standard è quella di Welch.

::: proposition prop:cint-welch (L'intervallo di Welch) {lean="none: the statement says that a law is close to a t law and gives no bound of the error, so it has no exact form"}
Siano i due campioni normali con varianze $\sigma_1^2$ e $\sigma_2^2$. Poni $W^2 = \frac{S_1^2}{m} + \frac{S_2^2}{n}$ e
$$ \nu = \frac{W^4}{\frac{(S_1^2/m)^2}{m - 1} + \frac{(S_2^2/n)^2}{n - 1}} . $$
La legge di $\frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{W}$ è vicina a $t(\nu)$, e $\bar X - \bar Y \pm t_{\nu, \alpha/2} W$ ha un livello vicino a $1 - \alpha$.
:::

Enunciamo questo risultato senza dimostrazione. L'idea è di far coincidere la media e la varianza di $W^2$ con quelle di un multiplo di una variabile $\chi^2(\nu)$; le note indicano le fonti. Il numero $\nu$ può non essere intero, ed è compreso tra $\min(m, n) - 1$ e $m + n - 2$. Questo è l'**intervallo di Welch**. Per i dati di Ana si ha $w = 0.818$ e $\nu = 11.7$, quindi $t_{\nu, 0.025} = 2.185$ e l'intervallo è $[0.46, 4.03]$. È un po' più largo dell'intervallo combinato, perché la marca A ha la varianza maggiore e il campione più piccolo. Molti programmi usano di solito l'intervallo di Welch. Perde poco quando le varianze sono uguali, ed è più sicuro quando non lo sono.

## Il rapporto di due varianze

Per confrontare le dispersioni, usa il pivot $\frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2}$, che ha legge $F(m - 1, n - 1)$ per la @def:sdist-f. Dà l'intervallo
$$ \Bigl[ \frac{S_1^2}{S_2^2} \frac{1}{F_{m-1, n-1, \alpha/2}}, \; \frac{S_1^2}{S_2^2} F_{n-1, m-1, \alpha/2} \Bigr] $$
per $\frac{\sigma_1^2}{\sigma_2^2}$, dove l'estremo destro usa $\frac{1}{F_{m-1,n-1,1-\alpha/2}} = F_{n-1,m-1,\alpha/2}$ (@prop:sdist-t-squared-f). Per i dati di Ana, il rapporto $\frac{3.945}{1.753} = 2.25$ e $F_{7,9,0.025} = 4.197$, $F_{9,7,0.025} = 4.823$ danno $[0.54, 10.85]$. L'intervallo contiene 1, quindi questi campioni piccoli non permettono di stabilire se le dispersioni differiscano. Come l'intervallo per $\sigma^2$, questo intervallo dipende fortemente dalla normalità.

## Dati accoppiati

Nello studio sul sonno ogni paziente ha assunto tutti e due i farmaci. I due valori di un paziente non sono indipendenti: la loro correlazione è 0.795 (@ex:desc-sleep-pairs). Il modello giusto prende le differenze $D_i = Y_i - X_i$ come un singolo campione.

::: proposition prop:cint-paired (L'intervallo per dati accoppiati)
Siano $(X_1, Y_1), \ldots, (X_n, Y_n)$ coppie i.i.d. tali che le differenze $D_i = Y_i - X_i$ abbiano legge $\mathcal N(\delta, \sigma_D^2)$. Allora $\bar D \pm t_{n-1,\alpha/2} \frac{S_D}{\sqrt n}$ è un intervallo di confidenza per $\delta = \mathbb{E}(Y_1 - X_1)$ con livello esatto $1 - \alpha$, dove $S_D$ è la deviazione standard campionaria delle differenze.
:::

::: proof
Le $D_i$ formano un campione normale i.i.d., e il @thm:cint-t-interval si applica a esse.
:::

::: lean prop:cint-paired
:::

Per i dati sul sonno, $\bar d = 1.58$, $s_D = 1.230$, e l'errore standard è 0.389. L'intervallo al 95% è $1.58 \pm 2.262 \cdot 0.389 = [0.70, 2.46]$ ore, l'intervallo dell'introduzione. La @fig:cint-paired mostra perché l'accoppiamento aiuta.

::: figure fig:cint-paired {fig=p2-cint-paired width=1}
I dati sul sonno di Student: per ognuno dei dieci pazienti, un segmento dal sonno in più con il primo farmaco (sinistra) a quello con il secondo farmaco (destra). Nove segmenti salgono e uno è piatto. I livelli cambiano molto da un paziente all'altro, ma le variazioni sono simili.
:::

::: pitfall pit:cint-paired-as-independent (Dati accoppiati analizzati come due campioni)
Se si dimentica l'accoppiamento e si usa il @thm:cint-two-sample-t sulle due colonne dei dati sul sonno, allora $s_p^2 = \frac{3.201 + 4.009}{2} = 3.605$, l'errore standard è $\sqrt{3.605 \cdot \frac{2}{10}} = 0.849$, e con $t_{18, 0.025} = 2.101$ l'intervallo è $[-0.20, 3.36]$. Contiene 0 ed è largo il doppio dell'intervallo per dati accoppiati. L'intervallo combinato tratta le grandi differenze tra i pazienti come rumore. L'accoppiamento le elimina, poiché la varianza di una differenza è $3.201 + 4.009 - 2 \cdot 2.848 = 1.513$. L'ipotesi di indipendenza del @thm:cint-two-sample-t qui è falsa, quindi anche il suo livello è sbagliato.
:::

::: check chk:cint-two-samples
1. Due campioni normali indipendenti di dimensioni 5 e 7 hanno varianze 4 e 6. Calcola $s_p^2$ e il numero di gradi di libertà dell'intervallo combinato.
2. Con le stesse varianze, calcola il $\nu$ di Welch.
3. Perché l'intervallo per dati accoppiati può essere più corto dell'intervallo per due campioni, benché usi solo $n - 1$ gradi di libertà invece di $2n - 2$?
:::
