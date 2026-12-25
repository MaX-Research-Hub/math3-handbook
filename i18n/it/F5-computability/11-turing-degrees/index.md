---
title: "I gradi e il metodo delle priorità di Friedberg e Muchnik"
source: content/F5-computability/11-turing-degrees/index.md
source_hash: "61885d65"
translator: agent
reviewed_by: ""
---

Il Capitolo 10 ha confrontato insiemi tramite riduzioni con un oracolo. Questo capitolo raggruppa gli insiemi che si riducono reciprocamente in gradi e ne studia l'ordine. Nel 1944 Post chiese se ogni insieme r.e. indecidibile sia difficile quanto $K$. Friedberg e Muchnik risposero di no, con un nuovo metodo di dimostrazione.

::: figure fig:tdeg-opening {fig=f5-tdeg-opening width=0.9}
I gradi di Turing r.e. In basso c'è $\mathbf{0}$, il grado degli insiemi decidibili, e in alto $\mathbf{0}'$, il grado di $K$. I gradi $\mathbf{a}$ e $\mathbf{b}$ degli insiemi $A$ e $B$ di Friedberg e Muchnik si trovano strettamente in mezzo, e nessuno dei due è sotto l'altro.
:::

Le prime quattro sezioni usano riduzioni molti-uno. Gli insiemi creativi sono gli insiemi r.e. difficili quanto $K$ per queste riduzioni, e gli insiemi semplici di Post non sono creativi. Le ultime tre sezioni usano riduzioni di Turing e costruiscono insiemi per fasi. Il pacchetto Go è `examples/F5/priority`.

## Obiettivi

Dopo questo capitolo saprai:

- definire gli m-gradi e i gradi di Turing, con il loro ordine, join e salto;
- dimostrare che $K$ e i teoremi di una teoria coerente che contiene $\mathsf{Q}$ sono creativi;
- dimostrare i teoremi di Myhill: gli insiemi creativi sono $1$-completi, e gli insiemi $1$-equivalenti sono isomorfi in modo calcolabile;
- costruire un insieme semplice e dimostrare che non è creativo;
- costruire due gradi incomparabili sotto $\mathbf{0}'$ tramite estensioni finite;
- seguire una costruzione con priorità a danneggiamento finito, e dimostrare il teorema di Friedberg e Muchnik.

## Prerequisiti

Da F1: il teorema di Cantor (@thm:cantor-power-set). Da F2: il metodo «avanti e indietro» (@thm:dfn-cantor). Dai Capitoli da 6 a 8: il teorema s-m-n (@thm:halt-smn), le riduzioni (@def:rice-many-one), gli insiemi r.e. (@def:cenum-ce) e il teorema di ricorsione con parametri (@prop:cenum-parameters). Dai Capitoli 9 e 10: il confronto di Rosser (@prop:ginc-rosser), gli oracoli (@def:ahier-oracle), il principio dell'uso (@prop:ahier-use) e il salto (@thm:ahier-jump).
