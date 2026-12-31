---
title: Esercizi
source: content/P2-statistics/11-analysis-of-variance/exercises.md
source_hash: "6bee9963"
translator: agent
reviewed_by: ""
---

::: exercise exr:anova-table-from-summaries {level=1}
Tre classi fanno la stessa prova. Le dimensioni sono 8, 10 e 12, le medie sono 62, 70 e 66, e le varianze campionarie sono 50, 40 e 45. Completa la tabella ANOVA e trova la statistica $F$.
:::

::: exercise exr:anova-f-point {level=1}
Usa le tavole (@sec:p2-tables) per trovare $F_{3,16,0.05}$ e $F_{2,27,0.01}$. L'$F$ dell'@exr:anova-table-from-summaries rifiuta al livello 0.05?
:::

::: exercise exr:anova-two-way-df {level=1}
Un disegno $4 \times 3$ ha $n = 3$ unità in ogni cella. Dai i gradi di libertà di $A$, $B$, $AB$, errore e totale, e verifica che la somma torni.
:::

::: exercise exr:anova-decomposition-hand {level=2}
Due gruppi hanno i dati $1, 3$ e $4, 6, 8$. Calcola $\operatorname{SST}$, $\operatorname{SSB}$ e $\operatorname{SSW}$ dalle loro definizioni, e verifica il @thm:anova-decomposition.
:::

::: exercise exr:anova-f-equals-t2 {level=2}
Per i dati dell'@exr:anova-decomposition-hand, calcola la statistica $t$ per due campioni con varianza combinata e la statistica $F$, e verifica che $F = t^2$.
:::

::: exercise exr:anova-ems {level=2}
Quattro gruppi di $n = 6$ hanno gli effetti $\alpha = (-2, 0, 0, 2)$ e $\sigma = 3$. Trova $\mathbb{E}[\operatorname{MSB}]$, $\mathbb{E}[\operatorname{MSW}]$ e il loro rapporto.
:::

::: exercise exr:anova-contrast-interval {level=2}
Per i dati di Lan, dai un intervallo al 95% per il contrasto $\mu_D - \frac13(\mu_A + \mu_B + \mu_C)$ usando la @prop:anova-contrast-interval, e poi con il metodo di Scheffé.
:::

::: exercise exr:anova-paired-block {level=2}
Cinque studenti fanno un test prima e dopo un corso, con i punteggi $(12, 15)$, $(10, 14)$, $(14, 15)$, $(9, 13)$ e $(11, 12)$. Calcola la statistica $t$ per dati accoppiati, poi la tabella a blocchi, e verifica la @prop:anova-paired-as-block.
:::

::: exercise exr:anova-unbalanced {level=2}
Un disegno $2 \times 2$ ha dati nelle celle $(2, 2, 2)$, $(4)$ nella riga 1 e $(4)$, $(6, 6, 6)$ nella riga 2. Dimostra che $\operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$, con le formule della @sec:anova-two-way, non è $\operatorname{SST}$.
:::

::: exercise exr:anova-f-null-direct {level=3}
Dimostra il @thm:anova-f-null senza proiezioni. Dimostra che il vettore $\big(\frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}\big)_i$ è $\mathcal{N}(\mathbf{0}, I_k)$ sotto $H_0$, che $\frac{\operatorname{SSB}}{\sigma^2}$ è il quadrato della sua distanza da una retta, e usa il @thm:sdist-normal-sample in ogni gruppo per $\operatorname{SSW}$.
:::

::: exercise exr:anova-scheffe-f {level=3}
Dalla dimostrazione del @thm:anova-scheffe, mostra che il test $F$ al livello $\alpha$ rifiuta $H_0$ esattamente quando qualche contrasto ha un intervallo di Scheffé che non contiene 0. Quale contrasto è?
:::

::: exercise exr:anova-two-way-proof {level=3}
Completa la dimostrazione del @thm:anova-two-way-decomposition. Verifica tutte e sei le relazioni di ortogonalità delle quattro parti, e trova la dimensione di ognuno dei quattro sottospazi.
:::

::: exercise exr:anova-contrast-f {level=3}
Siano $c^{(1)}, \ldots, c^{(k-1)}$ contrasti a due a due ortogonali. Mostra che sotto $H_0$ i $\frac{\operatorname{SS}_l}{\sigma^2}$ sono $\chi^2(1)$ indipendenti, e che $\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$. Dai un insieme così per $k = 3$ gruppi di dimensione uguale.
:::

::: exercise exr:anova-fisher-z {level=4 source=fisher1925}
Nel suo libro del 1925 Fisher propose la statistica $z = \frac12\ln F$ al posto di $F$. Dimostra che il quantile superiore di livello $\alpha$ di $z$ è $\frac12\ln F_{m,n,\alpha}$. Calcola $z$ per i dati di Lan e il punto di $z$ per $(3, 16)$ con $\alpha = 0.05$. Perché Fisher avrebbe potuto preferire $z$ per una tabella stampata?
:::

::: exercise exr:anova-scheffe-tukey {level=4 source=scheffe1953}
Scheffé confrontò il suo metodo con quello di Tukey per le differenze a coppie. Per $k = 2$ dimostra che tutti e due danno l'intervallo del $t$ per due campioni. Per $k = 4$, $\nu = 16$ e $\alpha = 0.05$, confronta le semiampiezze $\frac{q}{\sqrt2}$ e $\sqrt{3F}$ per una differenza di due medie, con $q_{4,16,0.05} = 4.046$.
:::

::: exercise exr:anova-tukey-gaps {level=4 source=tukey1949}
Nel 1949 Tukey suddivise le medie ordinate in gruppi in base alle distanze tra valori vicini. Ordina le medie di Lan e trova le distanze. Qualche distanza è maggiore della semiampiezza di Tukey $3.13$ dell'@ex:anova-lan-pairs? Quali coppie differiscono per più di $3.13$ e quali insiemi di fertilizzanti non mostrano differenze al loro interno?
:::

::: exercise exr:anova-compute {level=2 compute=true}
Con `PowerSim` di `examples/P2/anova`, stima la potenza del test $F$ al 5% per $k = 4$ gruppi, con ampiezza dell'effetto $f = 0.25$ e $n = 10, 20, 30, 50$ per gruppo, con 4000 esecuzioni ognuna. Trova il più piccolo $n$ in questo elenco con potenza almeno 0.8, e confronta con la @fig:anova-power.
:::

## Approfondimento

- Un articolo riporta venti test $t$ tra coppie di diete e ne trova uno con $p = 0.03$. Cosa chiederesti agli autori?
- Il test dell'interazione nell'@ex:anova-minh ha $p = 0.098$. È corretto eliminare l'interazione e testare gli effetti principali nel modello additivo?
- Lan non ha potuto randomizzare: il vecchio fertilizzante va per forza sugli appezzamenti vicini alla strada. Che cosa può ancora dire l'analisi della varianza?
