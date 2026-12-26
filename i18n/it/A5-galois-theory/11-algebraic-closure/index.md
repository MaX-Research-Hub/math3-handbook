---
title: Chiusura algebrica e basi di trascendenza
source: content/A5-galois-theory/11-algebraic-closure/index.md
source_hash: "059a2870"
translator: agent
reviewed_by: ""
---

Ogni polinomio a coefficienti in $\mathbb{C}$ ha una radice in $\mathbb{C}$. In questo capitolo costruiamo, per un campo qualsiasi $K$, un campo $\overline{K}$ algebrico su $K$ in cui ogni polinomio ha una radice, e mostriamo che è unico a meno di isomorfismi su $K$. Per $\mathbb{Q}$ è il campo $\overline{\mathbb{Q}}$ dei numeri algebrici, e per $\mathbb{F}_p$ è l'unione dei campi finiti $\mathbb{F}_{p^{n!}}$.

Il campo $\overline{\mathbb{Q}}$ è numerabile, mentre $\mathbb{R}$ non lo è. Quindi la maggior parte dei numeri reali non è algebrica. La @fig:aclo-opening mostra 187 numeri reali algebrici. Il numero $\sum_k 10^{-k!} = 0.110001000\dots$ è più vicino a frazioni con denominatori piccoli di quanto un numero algebrico qualsiasi possa essere, e Liouville usò questo fatto nel 1844 per dare i primi numeri dimostrati trascendenti.

::: figure fig:aclo-opening {fig=a5-aclo-opening width=0.95}
Le 187 radici reali dei polinomi a coefficienti interi di grado al più 3 con ogni coefficiente in $\{-2, \dots, 2\}$. Tutte si trovano tra $-3$ e $3$. L'altezza di ogni segno è il grado della radice su $\mathbb{Q}$. Il numero di Liouville $\sum_k 10^{-k!}$, $e$ e $\pi$ sono segnalati; tutti e tre sono trascendenti.
:::

La seconda metà del capitolo misura quanto un'estensione si discosta dall'essere algebrica. Gli elementi $t_1, \dots, t_n$ sono algebricamente indipendenti quando non soddisfano alcuna equazione polinomiale. Un insieme massimale di tali elementi è una base di trascendenza, e tutte le basi di trascendenza hanno lo stesso numero di elementi, detto grado di trascendenza. Le dimostrazioni seguono l'algebra lineare di A1, con «algebrico su» al posto di «nel sottospazio generato da». Il capitolo si conclude con il teorema di Lüroth: ogni campo strettamente compreso tra $K$ e $K(t)$ è a sua volta della forma $K(u)$.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un campo è algebricamente chiuso, e dimostrare che $\overline{\mathbb{Q}}$ lo è;
- costruire una chiusura algebrica di un campo qualsiasi mediante la costruzione di Artin, ed estendere a essa un'immersione con il lemma di Zorn;
- descrivere la chiusura algebrica di $\mathbb{F}_p$ come unione di campi finiti;
- dimostrare che i numeri algebrici sono numerabili, e concludere che esistono numeri trascendenti;
- dimostrare il teorema di Liouville, e mostrare che $\sum_k 10^{-k!}$ è trascendente;
- verificare l'indipendenza algebrica di elementi, e determinare una base di trascendenza e il grado di trascendenza di un campo come $\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$;
- calcolare un grado di trascendenza dal rango di una matrice jacobiana;
- trovare un generatore di un sottocampo di $K(t)$, e parametrizzare la circonferenza con funzioni razionali.

## Prerequisiti

Dal Capitolo 1 servono gli elementi [[algebraic-element|algebrici]] e [[transcendental-element|trascendenti]] (@def:fext-algebraic), il campo $K(t)$ delle funzioni razionali (@prop:fext-transcendental), i numeri [[algebraic-number|algebrici]] (@ex:fext-algebraic-numbers) e i due teoremi sugli elementi algebrici (@thm:fext-algebraic-subfield, @thm:fext-algebraic-tower). Dal Capitolo 2 servono i [[splitting-field|campi di spezzamento]] e l'estensione di un isomorfismo a $K(\alpha)$ (@thm:splf-extension). Dal Capitolo 5 servono i sottocampi di un [[finite-field|campo finito]] (@thm:ffld-subfields). Dal Capitolo 6 serve il teorema fondamentale dell'algebra (@thm:ftgt-fta). Da A4 servono gli [[maximal-ideal|ideali massimali]] (@prop:rquo-maximal-exists), gli [[multivariate-polynomial-ring|anelli di polinomi in più variabili]] e il [[gauss-lemma|lemma di Gauss]] (@thm:pring-gauss-lemma). Da A2 serve il [[zorns-lemma|lemma di Zorn]] (@thm:fld-zorn), e da A1 servono l'[[linear-independence|indipendenza lineare]] e il lemma di scambio (@thm:exchange). Da F1 servono gli insiemi [[countable-set|numerabili]] e [[uncountable-set|non numerabili]] (@prop:card-countable-union, @thm:cantor-diagonal).
