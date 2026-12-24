---
title: Tempi di dimezzamento e tempi di raddoppio
source: content/S18-exponentials-and-logarithms/10-half-lives/index.md
source_hash: "e3617ac4"
translator: agent
reviewed_by: ""
---

Una tazza di caffè contiene circa 100 mg di caffeina. Il corpo elimina la caffeina lentamente. In molti adulti dopo 5 ore ne è sparita metà, e dopo altre 5 ore metà del resto. Bevi la tazza alle 8:00. Alle 13:00 nel tuo corpo restano circa 50 mg, alle 18:00 circa 25 mg, e alle 23:00 circa 12.5 mg (@fig:hlf-opening).

::: figure fig:hlf-opening {fig=s18-hlf-opening width=0.8}
La caffeina di una tazza di caffè nel corpo, con tempo di dimezzamento di 5 ore. Ogni 5 ore la quantità si dimezza: 100, 50, 25, 12.5 e 6.25 mg. Nelle prime 5 ore il corpo elimina 50 mg, e dalle 23:00 alle 4:00 elimina solo 6.25 mg.
:::

Quando resta solo 10 mg, un decimo della tazza? Il grafico dice: tra 15 e 20 ore dopo. Ma quando esattamente? E perché i passi di 5 ore sono uguali all'inizio e alla fine, quando l'organismo elimina 50 mg nel primo passo e circa 6 mg nel quarto? In questo capitolo rispondiamo a entrambe le domande. La risposta alla prima domanda è $5 \log_2 10 \approx 16.6$ ore, cioè circa alle 0:36 della notte seguente.

::: note {for=teachers}
La @sec:hlf-doubling-time e la @sec:hlf-half-life sono il cuore del capitolo. Entrambe le dimostrazioni derivano da $b^{t + s} = b^t b^s$, e gli studenti dovrebbero vedere che il punto di partenza $t$ si elimina. La @sec:hlf-rule-of-70 dimostra la regola del 70 con due stime per $\ln(1 + r)$, e usa $e^x > 1 + x$ da N1, *Analisi*. La @sec:hlf-dating applica il tempo di dimezzamento alla datazione con il carbonio-14. La @sec:hlf-semi-log richiede una lezione con carta semilogaritmica o un foglio di calcolo. I dadi dell'@ex:hlf-dice offrono un buon esperimento per la classe.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare che un modello esponenziale raddoppia, o si dimezza, nello stesso tempo a partire da qualsiasi valore iniziale, e calcolare questo tempo con i logaritmi;
2. scrivere un modello nella forma $a \cdot 2^{t/T}$ o $a \left(\frac12\right)^{t/H}$, e determinare $T$ o $H$ da due misurazioni;
3. usare la regola del 70, spiegare perché funziona, e stimare il suo errore;
4. determinare l'età di un campione dalla frazione di carbonio-14;
5. rappresentare dati su un grafico semilogaritmico, decidere se un modello esponenziale è appropriato, e ricavare il modello da una retta.

## Che cosa ti serve

Dal Capitolo 1 ti servono la crescita e il decadimento con un fattore fisso, e dal Capitolo 4 il modello esponenziale $Q(t) = a \cdot b^t$ con il suo grafico. Dal Capitolo 6 ti servono il numero $e$ e la capitalizzazione continua. Dal Capitolo 7 ti serve il logaritmo (@def:logd-log): $\log_b x$ è l'esponente $y$ tale che $b^y = x$, $\log$ è il logaritmo decimale e $\ln$ il logaritmo naturale. Dal Capitolo 8 ti servono le proprietà dei logaritmi e il cambiamento di base (@thm:logl-change), e dal Capitolo 9 la soluzione di $a \cdot b^x = c$ (@thm:xeq-solve).
