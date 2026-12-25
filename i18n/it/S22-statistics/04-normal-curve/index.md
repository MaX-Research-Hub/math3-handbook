---
title: "La curva normale"
source: content/S22-statistics/04-normal-curve/index.md
source_hash: "b0532097"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata 100 volte e conta le teste. Con quale probabilità il conteggio è compreso tra 45 e 55? In S21 hai incontrato la distribuzione binomiale, quindi puoi scrivere la risposta come una somma di 11 termini:
$$ P(45 \le X \le 55) = \sum_{k=45}^{55} \binom{100}{k} \left(\frac12\right)^{100} . $$
Ogni termine contiene un coefficiente binomiale di 29 o 30 cifre. Un computer dà per la somma 0.7287. La @fig:nor-opening mostra le probabilità di ottenere da 30 a 70 teste come barre di larghezza 1, in modo che l'area di ogni barra sia la sua probabilità.

::: figure fig:nor-opening {fig=s22-nor-opening width=0.95}
Le probabilità di ottenere $k$ teste in 100 lanci di una moneta equilibrata, da $k = 30$ a 70. Le barre più scure sono i conteggi da 45 a 55, con area totale 0.7287. La curva liscia è la curva normale con media 50 e deviazione standard 5.
:::

Le sommità delle barre si trovano vicino a una curva liscia a forma di campana. Anche l'area sotto questa curva da 44.5 a 55.5 vale 0.7287, con quattro cifre decimali. Possiamo trovare quest'area con un solo numero tratto da una breve tabella, e i grandi coefficienti binomiali non servono. La curva è la curva normale, argomento di questo capitolo. Descrive i conteggi dei lanci di moneta, molte misure in scienze e, nel Capitolo 8, il modo in cui una media campionaria varia da campione a campione.

::: note {for=teachers}
La Sezione 1 trasforma l'istogramma su scala di densità del Capitolo 2 in una curva di densità, dove l'area è una proporzione. La Sezione 2 dà la formula della curva normale standard e ne dimostra la forma a partire dalle regole per $e^x$ di S18. La formula e l'area totale 1 sono usate senza dimostrazione, in un'osservazione. La Sezione 3 definisce $\Phi$, fornisce una tabella e dimostra le regole per le aree dalla simmetria della curva. La Sezione 4 ottiene ogni curva normale da quella standard con le trasformazioni di S17, e dimostra la regola 68-95-99.7. La Sezione 5 confronta dati con la curva normale. L'errore comune è leggere un'altezza della curva come una probabilità. Insisti sul fatto che solo le aree sono proporzioni, e che ogni problema sulle aree comincia da uno schizzo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare che cos'è una curva di densità e perché un'area sotto la curva è una proporzione;
2. enunciare la forma della curva normale standard e dimostrare che è simmetrica, ha il massimo in 0 e decresce da entrambe le parti;
3. trovare aree sotto la curva normale standard con la tabella di $\Phi$ e le regole $\Phi(-z) = 1 - \Phi(z)$ e $\Phi(b) - \Phi(a)$;
4. trovare aree sotto una curva normale con media e deviazione standard qualsiasi, e usare la regola 68-95-99.7;
5. giudicare se una lista di dati è vicina alla normale, e dire perché alcune liste non lo sono.

## Che cosa ti serve

Dal Capitolo 2 ti servono gli istogrammi su scala di densità, dove larea di una barra è la proporzione dei dati nell'intervallo. Dal Capitolo 3 ti servono la media $\bar{x}$ e la deviazione standard $\sigma$ di una lista. Da S18 ti servono il numero $e$ e la forma del grafico di $b^x$ per $b > 1$ (@thm:expf-shape). Da S17 ti servono le trasformazioni dei grafici (@thm:tr-horizontal, @thm:tr-vertical-stretch, @thm:tr-horizontal-stretch, @thm:tr-combined). Da S21 ti serve la distribuzione binomiale, con media $np$ e deviazione standard $\sqrt{np(1 - p)}$.
