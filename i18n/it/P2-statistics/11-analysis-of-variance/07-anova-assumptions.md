---
title: "Controllare le ipotesi"
source: content/P2-statistics/11-analysis-of-variance/07-anova-assumptions.md
source_hash: "fadf4b4d"
translator: agent
reviewed_by: ""
---

Il test $F$ suppone che gli errori siano indipendenti, normali e con una sola varianza $\sigma^2$. I dati possono verificare le ultime due, non la prima. Questa sezione mostra come controllarle, quali violazioni contano e due test che richiedono meno ipotesi.

## Residui

I residui del modello a una via sono $e_{ij} = Y_{ij} - \overline{Y}_{i\cdot}$, cioè i dati meno le medie dei gruppi previste. Due grafici aiutano a controllarli (@fig:anova-residuals). Un grafico di $e_{ij}$ rispetto ai valori previsti $\overline{Y}_{i\cdot}$ mostra la dispersione di ogni gruppo: le dispersioni dovrebbero essere simili. Un [[quantile-quantile-plot|grafico quantile-quantile normale]] dei residui riuniti dovrebbe essere vicino a una retta. Per i dati di Lan i quattro gruppi hanno varianze 2.5, 2.5, 2.5 e 4.5, e i residui sembrano normali.

::: figure fig:anova-residuals {fig=p2-anova-residuals width=1}
Residui rispetto ai valori previsti per due disegni simulati con quattro gruppi di 15 (seme 5). Nel primo riquadro: una sola varianza, quattro fasce simili. Nel secondo riquadro: la deviazione standard cresce con la media e le fasce si aprono come un imbuto.
:::

Un test può confermare un grafico. Il **test di Levene** è l'analisi della varianza a una via applicata ai residui assoluti $|e_{ij}|$. Se un gruppo ha una dispersione maggiore, i suoi residui assoluti hanno una media maggiore e $F$ è grande. Il test non richiede teoria nuova, e la legge $F$ della sua statistica è solo approssimata, poiché gli $|e_{ij}|$ non sono normali.

::: example ex:anova-levene (Test di Levene sui due riquadri)
Nel primo riquadro della @fig:anova-residuals i residui assoluti medi dei quattro gruppi sono 0.80, 0.58, 0.74 e 0.86, e $F = 0.76$ con 3 e 56 gradi di libertà, con $p = 0.52$. Nel secondo riquadro sono 0.40, 0.58, 1.11 e 1.71, e $F = 8.08$, con $p = 0.0001$. Il test è d'accordo con l'occhio. Per i dati di Lan le medie sono 1.2, 1.2, 1.2 e 1.6, e $F = 0.24$ con $p = 0.87$: nessun segno di dispersioni diverse.
:::

Un imbuto, come nel secondo riquadro della @fig:anova-residuals, spesso si accompagna a dati positivi la cui dispersione cresce con il livello. Un logaritmo o una radice quadrata dei dati può rendere uguali le dispersioni. Vicino alla media $\mu_i$ di un gruppo, $\ln y \approx \ln\mu_i + \frac{y - \mu_i}{\mu_i}$, quindi $\ln Y$ ha deviazione standard circa $\frac{\sigma_i}{\mu_i}$, come nel metodo delta della @prop:sdist-delta-method. Se $\sigma_i$ è proporzionale a $\mu_i$, il logaritmo rende le dispersioni quasi uguali.

::: example ex:anova-log (Un logaritmo elimina l'imbuto)
Nel secondo riquadro della @fig:anova-residuals le deviazioni standard dei gruppi sono 0.49, 0.74, 1.32 e 2.25, con la più grande 4.6 volte la più piccola. Dopo il logaritmo sono 0.243, 0.221, 0.258 e 0.293, e il rapporto tra la più grande e la più piccola è 1.3. L'analisi della varianza di $\ln Y$ confronta i rapporti tra le medie dei gruppi, non le differenze.
:::

## Quali violazioni contano

*Normalità.* Le medie dei gruppi sono quasi normali per $n_i$ moderato per il teorema del limite centrale, e il test $F$ mantiene la sua ampiezza vicina ad $\alpha$ per la maggior parte delle leggi senza code pesanti.

*Varianze uguali.* Il test dipende di più da questa ipotesi, soprattutto quando le dimensioni dei gruppi sono diverse. La tabella dà l'ampiezza del test $F$ al 5% per tre gruppi con deviazioni standard 1, 2 e 4, per simulazione (seme 7, 20000 esecuzioni).

| dimensioni dei gruppi | 10, 10, 10 | 20, 10, 5 | 5, 10, 20 |
|---|---|---|---|
| ampiezza | 0.071 | 0.256 | 0.010 |

Con dimensioni uguali l'ampiezza è vicina a 0.05. Quando il gruppo piccolo ha la varianza grande, $\operatorname{MSW}$ è troppo piccola e il test rifiuta cinque volte più del dovuto. Quando il gruppo grande ha la varianza grande, il test è troppo cauto. Per due gruppi, l'intervallo di Welch della @prop:cint-welch non suppone varianze uguali, ed esistono versioni per $k$ gruppi.

*Indipendenza.* Niente nei grafici dei residui può mostrare una causa comune che sposti insieme le unità di un gruppo. La randomizzazione è la protezione, come nella @sec:anova-blocks.

## Test che richiedono meno

Il [[kruskal-wallis-test|test di Kruskal-Wallis]] della @def:perm-kruskal-wallis sostituisce i dati con i loro ranghi nel campione riunito. La sua legge sotto l'ipotesi nulla è la stessa per ogni legge continua. Un [[permutation-test|test di permutazione]] mantiene la statistica $F$ e ne ricava dai dati la legge sotto l'ipotesi nulla: sotto $H_0$ le unità sono [[exchangeable|scambiabili]], quindi le etichette dei gruppi si possono mescolare. Per il @thm:perm-exact-level il test ha livello esatto $\alpha$ sotto questa ipotesi.

::: example ex:anova-lan-ranks (Dati di Lan per ranghi)
I venti raccolti hanno ranghi medi da 1 a 20. I ranghi medi dei quattro gruppi sono 4.7, 14.3, 7.0 e 16.0 (@fig:anova-ranks). La statistica di Kruskal-Wallis è $H = 12.94$ e la legge $\chi^2(3)$ dà $p = 0.005$. Il test di permutazione di $F$ con $10\,000$ mescolamenti casuali (seme 1) dà $p = 0.0014$, vicino allo $0.0008$ del test $F$. Tutti e tre i test trovano una differenza.
:::

::: figure fig:anova-ranks {fig=p2-anova-ranks width=1}
I raccolti di Lan (primo riquadro) e i loro ranghi medi nel campione riunito (secondo riquadro), per fertilizzante. Le barre sono le medie dei gruppi e le medie dei ranghi, e le linee tratteggiate sono la media generale 23.5 e il rango medio 10.5.
:::

Per dati normali il test per ranghi perde poca potenza rispetto al test $F$. Con code pesanti può essere migliore. Il test di permutazione mantiene la statistica $F$, quindi ha la potenza del test $F$ per dati normali e il livello esatto per dati qualsiasi scambiabili.

::: check chk:anova-assumptions
1. Le deviazioni standard dei gruppi sono 2, 2, 2 e 8 con dimensioni 20, 20, 20 e 5. È probabile che il test $F$ sia troppo liberale o troppo cauto?
2. Perché un test di permutazione di $F$ non richiede errori normali?
3. Indica una violazione delle ipotesi che nessun grafico dei residui può mostrare.
:::
