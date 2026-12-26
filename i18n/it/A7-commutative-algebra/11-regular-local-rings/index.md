---
title: Anelli locali regolari
source: content/A7-commutative-algebra/11-regular-local-rings/index.md
source_hash: "824dcd6d"
translator: agent
reviewed_by: ""
---

La curva $y^2 = x^3$ ha una cuspide nell'origine ed è liscia in $(1, 1)$, come mostra la @fig:rlr-opening su $\mathbb{R}$. Su un campo come $\mathbb{F}_5$ non ci sono disegni né limiti, ma l'equazione è la stessa. Ogni punto ha comunque il suo anello locale. Come fa questo anello a distinguere una cuspide da un punto liscio?

::: figure fig:rlr-opening {fig=a7-rlr-opening width=0.5}
I punti reali di $y^2 = x^3$. Nel punto liscio $(1, 1)$ la curva ha la retta tangente $2(y - 1) = 3(x - 1)$. Nell'origine c'è una cuspide, e nessun termine lineare la descrive.
:::

La risposta confronta due numeri. Uno è la dimensione di Krull dell'anello locale. L'altro è il numero minimo di generatori del suo ideale massimale, che può essere maggiore. Un anello locale è regolare quando i due coincidono. Gli anelli locali regolari sono domini, e i loro anelli graduati associati sono anelli di polinomi. Le matrici delle derivate li individuano.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare lo spazio cotangente e la dimensione di immersione di un anello locale a partire dalle parti lineari delle equazioni;
- stabilire se un anello locale è regolare, e dimostrare che le localizzazioni di $k[x_1, \dots, x_n]$ negli ideali massimali lo sono;
- dimostrare che un anello locale regolare è un dominio e che il suo anello graduato associato è un anello di polinomi;
- usare sistemi regolari di parametri per passare ai quozienti e al completamento;
- trovare i punti singolari di una varietà dal rango della matrice jacobiana, e indicare quali equazioni servono per il criterio;
- dire che cos'è un anello regolare, e quali fatti che lo riguardano si basano sul teorema di Serre.

## Prerequisiti

Da A6 serve il lemma di Nakayama con gli insiemi minimi di generatori su un anello locale (Capitolo 12). Da A5 servono la [[formal-derivative|derivata formale]] e i [[perfect-field|campi perfetti]] (Capitolo 4). Da questo volume servono le [[ring-localization|localizzazioni]] (Capitolo 2) e il Nullstellensatz con la dimensione dei domini affini (Capitolo 6). Servono inoltre il lemma di scansamento dei primi e i teoremi di Krull sulle altezze (Capitolo 7), e il [[adic-completion|completamento]] di un anello locale (Capitolo 8). Dal Capitolo 9 vengono il teorema della dimensione, i [[system-of-parameters|sistemi di parametri]] e l'[[associated-graded-ring|anello graduato associato]]. Gli [[discrete-valuation-ring|anelli di valutazione discreta]] sono nelle Sezioni da 10.1 a 10.3.
