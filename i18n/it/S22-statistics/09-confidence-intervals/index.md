---
title: "Quanto siamo sicuri? Intervalli di confidenza"
source: content/S22-statistics/09-confidence-intervals/index.md
source_hash: "f90f8f93"
translator: agent
reviewed_by: ""
---

Una città progetta un nuovo parco, e cinque società chiedono ai suoi elettori se sostengono il progetto. I sondaggi danno cinque risposte diverse: 55%, 49%, 50%, 52% e 51%. Ogni sondaggio riporta anche un margine d'errore, da 2.5 a 4.9 punti percentuali. La @fig:cfi-opening mostra i cinque sondaggi con i loro margini.

::: figure fig:cfi-opening {fig=s22-cfi-opening width=1}
Cinque sondaggi inventati sulla stessa città. Ogni punto è la stima di un sondaggio, e ogni barra si estende di un margine d'errore da ciascuna parte. La striscia grigia è la parte comune a tutte e cinque le barre.
:::

Le cinque stime non coincidono, ma le barre si sovrappongono, e tutte e cinque contengono valori da circa 0.50 a 0.53. Quale sondaggio ha ragione? Che cosa promette un margine d'errore di 3 punti? Il Capitolo 8 ha mostrato quanto dista di solito una proporzione campionaria dal valore vero. In questo capitolo ribaltiamo quel risultato e otteniamo un intervallo che contiene il valore vero nel 95% di tutti i campioni.

::: note {for=teachers}
La Sezione 1 definisce il margine d'errore. La Sezione 2 ribalta la regola del 95% del Capitolo 8 e costruisce l'intervallo $\hat{p} \pm 1.96\sqrt{\hat{p}(1 - \hat{p})/n}$. La Sezione 3 spiega che cosa significa «95%» con 50 intervalli simulati e dà altri livelli. La Sezione 4 dimostra la formula per la dimensione di un campione. La Sezione 5 dà l'intervallo per una media, con la tabella $t$ di Gosset per campioni piccoli. La Sezione 6 confronta due proporzioni. L'errore più comune è dire «c'è il 95% di probabilità che $p$ rientri in questo intervallo» dopo che l'intervallo è stato calcolato. Fai fare agli studenti, in prima persona, la simulazione della Sezione 3.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare il margine d'errore e l'intervallo di confidenza al 95% per una proporzione e per una media;
2. dimostrare che l'intervallo $\hat{p} \pm 1.96\operatorname{SE}$ contiene $p$ esattamente quando $\hat{p}$ è entro $1.96\operatorname{SE}$ da $p$;
3. spiegare con parole tue che cosa significa «confidenza al 95%» e che cosa non significa;
4. usare i valori critici 1.645, 1.960 e 2.576 per i livelli 90%, 95% e 99%;
5. determinare la dimensione del campione per un dato margine d'errore, e usare la tabella $t$ per campioni piccoli;
6. calcolare un intervallo per la differenza di due proporzioni, e spiegare perché la sovrapposizione di due intervalli non è un test.

## Che cosa ti serve

Dal Capitolo 8 ti servono la [[sample-proportion|proporzione campionaria]] $\hat{p}$, la [[sampling-distribution-school|distribuzione campionaria]], l'[[standard-error-school|errore standard]] e il [[central-limit-theorem-school|teorema del limite centrale]]. In particolare, ti serve la @prop:sdi-95: una statistica con distribuzione campionaria normale è entro $1.96\operatorname{SE}$ dal suo centro nel 95% di tutti i campioni. Dal Capitolo 4 ti servono la [[normal-curve|curva normale]] e l'area $\Phi(z)$. Dal Capitolo 3 ti serve la deviazione standard campionaria $s$, con il divisore $n - 1$.
