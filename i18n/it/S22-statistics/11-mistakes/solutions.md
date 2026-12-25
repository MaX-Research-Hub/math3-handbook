---
title: Soluzioni
source: content/S22-statistics/11-mistakes/solutions.md
source_hash: "a5ecbd46"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mis-graphs
1. Le lunghezze disegnate sono $80 - 70 = 10$ e $90 - 70 = 20$, con rapporto 2. Il rapporto vero è $\frac{90}{80} = 1.125$.
2. L'altezza mostra il rapporto 3. Per la @prop:mis-area l'area mostra $3^2 = 9$.
3. No, se l'asse ha etichette chiare. Un grafico a linee mostra i valori come punti rispetto all'asse, quindi non è necessario che parta da 0. I prezzi aumentano del $\frac{0.40}{2.00} = 20\%$, e il lettore può leggerlo dalle etichette.
:::

::: answer chk:mis-simpson
1. $0.8 \cdot 90\% + 0.2 \cdot 75\% = 72\% + 15\% = 87\%$, più dell'82% della clinica Q.
2. No. Per entrambe le materie il tasso dei ragazzi è una media ponderata di 70% e 70%, cioè 70%, e il tasso delle ragazze è una media ponderata di 60% e 60%, cioè 60%. I pesi non possono cambiare una media di numeri uguali.
3. $\frac{512 + 89}{825 + 108} = \frac{601}{933} \approx 64.4\%$.
:::

::: answer chk:mis-cause
1. Il mal di schiena spesso migliora da solo in pochi giorni. La donna è andata dal guaritore nel giorno peggiore, quindi per l'effetto di regressione i giorni successivi sarebbero stati probabilmente migliori in ogni caso.
2. Per la @prop:mis-regression, $\frac{5 + 3}{2} = 4$.
3. Con $t = 3$, ogni abilità da 1 a 5 è possibile, con $\ell_1 = 3 - s$ da $-2$ a 2. Quindi il gruppo ha tutte le abilità con la stessa frequenza, con media 3, e la media di $\ell_2$ è 0.
:::

::: answer chk:mis-pvalue
1. Gli effetti reali danno $0.8 \cdot 500 = 400$ risultati significativi, e le ipotesi nulle vere danno $0.05 \cdot 500 = 25$. La frazione è $\frac{25}{425} \approx 0.059$.
2. $\frac{0.05}{50} = 0.001$.
3. Il valore p 0.01 è la probabilità di ottenere risultati estremi almeno quanto questi, se il farmaco non ha effetto. Non è la probabilità che il farmaco non abbia effetto. Questa probabilità dipende anche da quanto spesso i farmaci di questo tipo funzionano (@prop:mis-false-share).
:::

::: answer chk:mis-percent
1. Un calo di 6 punti percentuali, e una variazione percentuale di $\frac{24 - 30}{30} = -20\%$.
2. $40 \cdot 1.25 = 50$ euro, poi $50 \cdot 0.75 = 37.50$ euro.
3. Deve crescere del $\frac{0.2}{0.8} = 25\%$, perché $0.8 \cdot 1.25 = 1$.
:::

## Esercizi

::: solution exr:mis-bars
Le lunghezze disegnate sono 2 e 6, con rapporto 3. Il rapporto vero è $\frac{44}{40} = 1.1$.
:::

::: solution exr:mis-circle
Le aree hanno rapporto $3^2 = 9$. Per un rapporto onesto di 3 tra le aree, i raggi devono avere rapporto $\sqrt{3} \approx 1.73$.
:::

::: solution exr:mis-points
L'aumento è di 1 punto percentuale, e la variazione percentuale è $\frac{1}{5} = 20\%$. Titoli: «La disoccupazione aumenta di 1 punto percentuale e arriva al 6%» e «La disoccupazione aumenta di un quinto, dal 5% al 6%».
:::

::: solution exr:mis-updown
$100 \cdot 1.3 \cdot 0.7 = 91$ euro. La variazione totale è $-9\%$, come indica il @cor:mis-up-down: $1 - 0.3^2 = 0.91$.
:::

::: solution exr:mis-library
È la fallacia post hoc (@def:mis-post-hoc): il calo è avvenuto dopo l'apertura, ma questo non dimostra una causa. Altri motivi: più pattuglie di polizia, un cambiamento nell'economia, un calo generale del crimine in tutto il Paese, oppure un ritorno alla normalità dopo un anno con molti furti.
:::

::: solution exr:mis-grid
Effetti reali: $0.5 \cdot 400 = 200$. Ipotesi nulle vere: $0.05 \cdot 1600 = 80$. La frazione è $\frac{80}{280} = \frac{2}{7} \approx 0.29$.
:::

::: solution exr:mis-cut
Serve $\frac{60 - c}{50 - c} = 3$, quindi $60 - c = 150 - 3c$ e $c = 45$. Per il rapporto 6, $60 - c = 300 - 6c$ dà $c = 48$.
:::

::: solution exr:mis-berkeley
(a) $\frac{22 + 24}{373 + 341} = \frac{46}{714} \approx 6.4\%$.

(b) Uomini: $\frac{825 + 560}{2691} \approx 51.5\%$. Donne: $\frac{108 + 25}{1835} \approx 7.2\%$.

(c) Il tasso totale degli uomini è una media ponderata con circa metà del peso su A e B, che hanno ammesso più del 60% dei loro candidati. Il tasso totale delle donne concentra quasi tutto il peso su dipartimenti che hanno ammesso al massimo il 35%.
:::

::: solution exr:mis-make
Una tabella: il trattamento S guarisce 9 pazienti su 10 nel gruppo 1 (90%) e 30 su 90 nel gruppo 2 (33.3%), quindi 39 su 100 in totale. Il trattamento T guarisce 80 su 90 nel gruppo 1 (88.9%) e 3 su 10 nel gruppo 2 (30%), quindi 83 su 100 in totale. S è migliore in ogni gruppo, e T è migliore in totale. Per la @prop:mis-rate-weights, S ha pesi 0.1 e 0.9, e $0.1 \cdot 0.9 + 0.9 \cdot 0.333 = 0.39$. T ha pesi 0.9 e 0.1, e $0.9 \cdot 0.889 + 0.1 \cdot 0.3 = 0.83$.
:::

::: solution exr:mis-top
I primi punteggi 5, 6 e 7 hanno rispettivamente 15, 10 e 5 studenti, quindi 30 studenti in tutto. Il loro punteggio medio della prima prova è $\frac{15 \cdot 5 + 10 \cdot 6 + 5 \cdot 7}{30} = \frac{170}{30} = \frac{17}{3} \approx 5.67$. Per la @prop:mis-regression il loro punteggio medio della seconda prova è $\frac{15 \cdot 4 + 10 \cdot 4.5 + 5 \cdot 5}{30} = \frac{130}{30} = \frac{13}{3} \approx 4.33$.
:::

::: solution exr:mis-back
(a) $0.8 \cdot (1 + b) = 1$ dà $1 + b = 1.25$, un aumento del 25%.

(b) Serve $(1 - a)(1 + b) = 1$, quindi $1 + b = \frac{1}{1 - a}$ e $b = \frac{1}{1 - a} - 1 = \frac{a}{1 - a}$.
:::

::: solution exr:mis-fifty
(a) $1 - 0.95^{50} \approx 0.92$. (b) Ogni test usa $\frac{0.05}{50} = 0.001$, e $1 - 0.999^{50} \approx 0.049$, inferiore a 0.05 come afferma la @prop:mis-bonferroni.
:::

::: hint exr:mis-mix
Confronta entrambi i tassi totali con $a q_m + (1 - a) q_s$.
:::

::: solution exr:mis-mix
Per la @prop:mis-rate-weights, P ha il totale $a p_m + (1 - a) p_s$. Poiché $p_m > q_m$ e $p_s > q_s$, questo è maggiore di $a q_m + (1 - a) q_s$. Il totale di Q è $b q_m + (1 - b) q_s = q_s + b(q_m - q_s)$. Poiché $q_m - q_s \geq 0$ e $a \geq b$, si ha $q_s + a(q_m - q_s) \geq q_s + b(q_m - q_s)$, cioè $a q_m + (1 - a) q_s \geq b q_m + (1 - b) q_s$. Quindi il totale di P è maggiore del totale di Q. Nell'@ex:mis-clinics i casi lievi guariscono più spesso, quindi un'inversione richiede $a < b$: la clinica che è migliore in ogni gruppo deve trattare una quota minore di casi lievi.
:::

::: hint exr:mis-small-luck
Come nella dimostrazione della @prop:mis-regression, gli studenti con $t_1 = t$ hanno tutte le abilità da $\max(1, t - 1)$ a $\min(5, t + 1)$, con la stessa frequenza.
:::

::: solution exr:mis-small-luck
Le abilità del gruppo con $t_1 = t$ sono i numeri interi da $u = \max(1, t - 1)$ a $v = \min(5, t + 1)$, ciascuno con 3 studenti, e la media di $\ell_2$ è 0. Quindi il punteggio medio della seconda prova è $\frac{u + v}{2}$. Questo dà 1, 1.5, 2, 3, 4, 4.5 e 5 per $t = 0, 1, \ldots, 6$. Per $t = 2$, 3 e 4 il punteggio medio della seconda prova è uguale a $t$, quindi non c'è regressione. Nella @prop:mis-regression solo $t = 3$ non ne ha. La finestra di abilità attorno a $t$ ora ha ampiezza 3, e gli estremi 1 e 5 la tagliano solo per $t \leq 1$ e $t \geq 5$. Più piccola è la fortuna rispetto all'abilità, più debole è la regressione.
:::

::: hint exr:mis-falls
Dividi il numeratore e il denominatore per $(1 - f)\alpha$.
:::

::: solution exr:mis-falls
La frazione è uguale a $\dfrac{1}{1 + \frac{w}{\alpha} \cdot \frac{f}{1 - f}}$. Sia $0 < f < g < 1$. Allora $f(1 - g) = f - fg < g - fg = g(1 - f)$, quindi $\frac{f}{1 - f} < \frac{g}{1 - g}$. Poiché $\frac{w}{\alpha} > 0$, il denominatore è maggiore per $g$ che per $f$, e la frazione è minore.
:::

::: hint exr:mis-bonferroni-lower
Usa l'induzione su $k$. Con $B = A_1 \cup \cdots \cup A_{k-1}$, scrivi $P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k)$ e osserva che $B \cap A_k$ è l'unione degli eventi $A_i \cap A_k$ per $i < k$.
:::

::: solution exr:mis-bonferroni-lower
Per $k = 1$ non c'è alcuna coppia, ed entrambi i membri sono $P(A_1)$. Per $k = 2$ la disuguaglianza è un'uguaglianza, per il @thm:eql-union.

Supponiamo che la disuguaglianza valga per $k - 1$ eventi, e sia $B = A_1 \cup \cdots \cup A_{k-1}$. Per il @thm:eql-union,
$$ P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k) . $$
Un esito appartiene a $B \cap A_k$ quando appartiene ad $A_k$ e a qualche $A_i$ con $i < k$. Quindi $B \cap A_k$ è l'unione degli eventi $A_i \cap A_k$ per $i = 1, \ldots, k - 1$, e per la @prop:mis-union
$$ P(B \cap A_k) \leq \sum_{i=1}^{k-1} P(A_i \cap A_k) . $$
Per l'ipotesi induttiva su $k - 1$ eventi, $P(B) \geq \sum_{i=1}^{k-1} P(A_i) - \sum_{1 \leq i < j \leq k-1} P(A_i \cap A_j)$. Sostituiamo le due limitazioni nell'uguaglianza. La somma delle coppie con $j \leq k - 1$ e la somma delle coppie con $j = k$ danno insieme tutte le coppie $i < j \leq k$. Quindi
$$ P(A_1 \cup \cdots \cup A_k) \geq \sum_{i=1}^{k} P(A_i) - \sum_{1 \leq i < j \leq k} P(A_i \cap A_j) . $$
Per $k = 3$, il principio di inclusione-esclusione per tre insiemi mostra che la differenza tra i due membri è $P(A_1 \cap A_2 \cap A_3) \geq 0$.
:::
