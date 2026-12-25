---
title: "Confronto di due proporzioni"
source: content/S22-statistics/09-confidence-intervals/06-cfi-difference.md
source_hash: "e16633af"
translator: agent
reviewed_by: ""
---

Molte domande confrontano due gruppi. Quest'anno più persone hanno usato l'autobus rispetto all'anno scorso? Le ragazze che suonano uno strumento sono più dei ragazzi? Ogni gruppo fornisce una proporzione campionaria, e ogni proporzione campionaria ha il suo errore casuale. In questa sezione troviamo l'errore standard della differenza e costruiamo un intervallo per la differenza di due proporzioni.

## La dispersione di una differenza

Prendiamo due popolazioni con le proporzioni $p_1$ e $p_2$. Estraiamo un campione casuale di dimensione $n_1$ dalla prima e un campione casuale indipendente di dimensione $n_2$ dalla seconda. Siano $\hat{p}_1$ e $\hat{p}_2$ le due proporzioni campionarie. Il parametro che vogliamo è $p_1 - p_2$, e la stima naturale è $\hat{p}_1 - \hat{p}_2$.

::: theorem thm:cfi-difference (La dispersione di una differenza)
Per campioni casuali indipendenti, estratti con reinserimento,
$$ E(\hat{p}_1 - \hat{p}_2) = p_1 - p_2 \quad \text{e} \quad \operatorname{SE}(\hat{p}_1 - \hat{p}_2) = \sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}} . $$
:::

::: proof
Per la linearità del valore atteso e per il @thm:sdi-proportion, $E(\hat{p}_1 - \hat{p}_2) = E(\hat{p}_1) - E(\hat{p}_2) = p_1 - p_2$. Quindi $\hat{p}_1 - \hat{p}_2$ è una stima non distorta di $p_1 - p_2$.

Per la dispersione, poniamo $Y = -\hat{p}_2$. Allora $E(Y) = -p_2$ e $Y - E(Y) = -(\hat{p}_2 - p_2)$. Il quadrato di questa espressione è $(\hat{p}_2 - p_2)^2$, quindi $\operatorname{Var}(Y) = \operatorname{Var}(\hat{p}_2)$. I campioni sono indipendenti, quindi $\hat{p}_1$ e $Y$ sono indipendenti. Il @thm:sdi-variance-sum con due termini dà
$$ \operatorname{Var}(\hat{p}_1 - \hat{p}_2) = \operatorname{Var}(\hat{p}_1) + \operatorname{Var}(\hat{p}_2) = \frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2} , $$
per il @thm:sdi-proportion. L'errore standard è la radice quadrata della varianza.
:::

Le varianze si sommano, anche per una differenza. Gli errori standard non si sommano: l'errore standard della differenza è minore di $\operatorname{SE}(\hat{p}_1) + \operatorname{SE}(\hat{p}_2)$. È il teorema di Pitagora degli errori casuali. I due errori sono come i due cateti di un triangolo rettangolo, e l'errore della differenza è come l'ipotenusa.

La differenza è vicina a una normale? Quando i due campioni hanno la stessa dimensione $n$, accoppiamo la prima estrazione del campione 1 con la prima estrazione del campione 2, e così via. Ogni coppia dà il valore $D_i = X_i - Y_i$, che è $1$, $0$ oppure $-1$. Allora
$$ \hat{p}_1 - \hat{p}_2 = \frac{D_1 + D_2 + \cdots + D_n}{n} $$
è la media di $n$ estrazioni indipendenti dello stesso tipo. La popolazione è la lista di tutte le coppie, un elemento della popolazione 1 con un elemento della popolazione 2. Quindi il teorema del limite centrale del Capitolo 8 si applica, e $\hat{p}_1 - \hat{p}_2$ è vicina a una normale quando $n$ è grande. Quando le dimensioni sono diverse, la differenza è comunque vicina a una normale per campioni grandi, ma questo libro non dimostra quel caso.

## L'intervallo per una differenza

Come nella Sezione 2, mettiamo $\hat{p}_1$ e $\hat{p}_2$ al posto di $p_1$ e $p_2$ nell'errore standard.

::: definition def:cfi-difference-interval (L'intervallo per una differenza di proporzioni)
Per campioni casuali indipendenti di dimensioni $n_1$ e $n_2$, l'intervallo di confidenza al 95% per $p_1 - p_2$ è
$$ (\hat{p}_1 - \hat{p}_2) \pm 1.96\sqrt{\frac{\hat{p}_1(1 - \hat{p}_1)}{n_1} + \frac{\hat{p}_2(1 - \hat{p}_2)}{n_2}} . $$
:::

Usa l'intervallo quando ciascuno dei due campioni ha almeno 10 successi e 10 insuccessi. Per altri livelli, sostituisci 1.96 con il valore critico $z^{*}$ della Sezione 3.

::: example ex:cfi-bus (L'autobus)
Una città interroga un campione casuale di 500 adulti per sapere se usano l'autobus ogni settimana. Nell'anno 1, il 52% risponde di sì. Nell'anno 2 un campione casuale indipendente di 500 adulti dà il 60%. I due errori standard sono
$$ \sqrt{\frac{0.52 \cdot 0.48}{500}} \approx 0.0223 \quad \text{e} \quad \sqrt{\frac{0.60 \cdot 0.40}{500}} \approx 0.0219 . $$
L'errore standard della differenza è $\sqrt{0.0223^2 + 0.0219^2} \approx 0.0313$, e il margine d'errore è $1.96 \cdot 0.0313 \approx 0.061$. L'intervallo al 95% per $p_2 - p_1$ va da $0.08 - 0.061 = 0.019$ a $0.08 + 0.061 = 0.141$. Tutto l'intervallo è sopra 0, quindi i dati mostrano che l'uso dell'autobus è cresciuto. La crescita è compresa tra circa 2 e 14 punti percentuali.
:::

La @fig:cfi-two mostra gli stessi dati in due modi. A sinistra ci sono gli intervalli al 95% per i due anni. A destra c'è l'intervallo al 95% per la differenza.

::: figure fig:cfi-two {fig=s22-cfi-two width=1}
I sondaggi sull'autobus dell'@ex:cfi-bus. (a) L'intervallo al 95% per l'anno 1 va da 0.476 a 0.564, e per l'anno 2 da 0.557 a 0.643; si sovrappongono nella striscia grigia. (b) L'intervallo al 95% per la differenza va da 0.019 a 0.141 e non contiene 0.
:::

::: pitfall
Non confrontare due proporzioni verificando se i loro intervalli si sovrappongono. Nella @fig:cfi-two i due intervalli si sovrappongono, ma l'intervallo per la differenza non contiene 0. Il margine della differenza è circa 0.061, mentre la somma dei due margini è circa 0.087. La sovrapposizione dei due intervalli non dimostra che le proporzioni possano essere uguali.
:::

Il metodo richiede due campioni indipendenti. Se gli stessi 500 adulti rispondono in entrambi gli anni, le due proporzioni non sono indipendenti e il @thm:cfi-difference non si applica.

::: check chk:cfi-difference
1. In un campione casuale di 400 ragazze il 30% suona uno strumento, e in un campione casuale indipendente di 400 ragazzi il 20%. Trova l'intervallo al 95% per la differenza.
2. L'intervallo della domanda 1 contiene 0? Che cosa ti dice?
3. Perché l'errore standard della differenza non è la somma dei due errori standard?
:::
