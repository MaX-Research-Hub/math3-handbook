---
title: I teoremi di Sylow
source: content/A3-groups/05-sylow/index.md
source_hash: "5f60cf9d"
translator: agent
reviewed_by: ""
---

Le rotazioni di un tetraedro regolare formano un gruppo di ordine 12. Afferra il tetraedro per un vertice e per il centro della faccia opposta. Le rotazioni di un terzo di giro attorno a questo asse, insieme all'identità, formano un sottogruppo di ordine 3. Ci sono quattro vertici, quindi ci sono quattro sottogruppi di questo tipo (@fig:syl-opening). Sono coniugati: una rotazione che porta un vertice in un altro porta un asse nell'altro.

::: figure fig:syl-opening {fig=a3-syl-opening width=0.95}
I quattro sottogruppi di ordine 3 nel gruppo delle rotazioni di un tetraedro, uno per ogni asse passante per un vertice e il centro della faccia opposta. Ognuno è generato da un 3-ciclo degli altri tre vertici. Il numero 4 divide $12/3$ e lascia resto 1 nella divisione per 3.
:::

Il numero 4 non è un caso. In un gruppo di ordine $12 = 4 \cdot 3$, il numero di sottogruppi di ordine 3 deve dividere 4 e lasciare resto 1 dividendo per 3, quindi è 1 oppure 4. I teoremi di Sylow dicono la stessa cosa per ogni gruppo finito e per ogni primo. Sia $p^k$ la più grande potenza di un primo $p$ che divide $|G|$. Allora $G$ ha un sottogruppo di ordine $p^k$, e tutti questi sottogruppi sono coniugati. Il loro numero divide $|G|/p^k$ ed è congruo a 1 modulo $p$.

Il capitolo dimostra i tre teoremi con le azioni del Capitolo 4. Il primo teorema deriva dall'azione di $G$ sui suoi sottoinsiemi e da un coefficiente binomiale modulo $p$. Il secondo e il terzo derivano dai punti fissi di un $p$-gruppo, contati modulo $p$. Troviamo i sottogruppi di Sylow dei gruppi simmetrici, diedrali e di matrici, e usiamo i conteggi per dimostrare che nessun gruppo di ordine minore di 60 è semplice, a meno che il suo ordine sia un primo. Due brevi programmi elencano i conteggi ammissibili e gli ordini che lasciano aperti.

## Obiettivi

Dopo questo capitolo saprai:

- trovare i sottogruppi di Sylow di gruppi piccoli, ed elencare i numeri di sottogruppi di Sylow che il terzo teorema ammette;
- dimostrare i tre teoremi di Sylow dalle azioni di gruppo;
- trovare l'ordine di $\mathrm{GL}_n(\mathbb{F}_p)$ e un suo $p$-sottogruppo di Sylow;
- dimostrare che alcuni gruppi di ordine $pq$ sono ciclici;
- mostrare che nessun gruppo di un dato ordine è semplice, contando i sottogruppi di Sylow e i loro elementi;
- usare l'argomento di Frattini.

## Prerequisiti

Da F1 ti servono i [[binomial-coefficient|coefficienti binomiali]] (Capitolo 7), le [[congruence|congruenze]] e il lemma di Euclide (Capitolo 9). Da A1 ti servono le [[basis|basi]] e le matrici invertibili. Dai Capitoli 1-4 ti servono i [[subgroup|sottogruppi]], l'[[group-index|indice]], il teorema di Lagrange, i [[general-linear-group|gruppi lineari generali]], i [[normal-subgroup|sottogruppi normali]], il [[conjugate-element|coniugio]], le [[group-action|azioni]], le [[orbit|orbite]] e gli [[stabilizer|stabilizzatori]], i [[normalizer|normalizzatori]], i [[p-group|p-gruppi]] e il teorema di Cauchy.
