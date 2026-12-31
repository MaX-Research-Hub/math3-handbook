---
title: Orientamento, integrazione e teorema di Stokes
source: content/G4-manifolds/09-integration-stokes/index.md
source_hash: "c722303b"
translator: agent
reviewed_by: ""
---

Una forma di grado massimo su una varietà si può integrare se la varietà è orientata, cioè se ha un verso di rotazione coerente in tutti i suoi punti. La sfera ne ha uno, il nastro di Möbius no. Su una varietà orientata con bordo, l'integrale di $d\omega$ sulla varietà è l'integrale di $\omega$ sul bordo. È il teorema di Stokes. La @fig:stk-opening mostra le tre idee: una normale che torna invertita, una normale uscente e un bordo con la sua freccia.

::: figure fig:stk-opening {fig=g4-stk-opening width=1.0}
Orientamento e bordo. (a) Il nastro di Möbius, con una normale unitaria trasportata una volta attorno alla circonferenza centrale. Torna opposta a se stessa. (b) La sfera $S^2$ con la normale uscente in alcuni punti e una piccola circonferenza che ruota in senso antiorario vista dall'esterno. (c) Il disco chiuso con il suo bordo percorso in senso antiorario, prima la normale uscente e poi la tangente.
:::

La Sezione 9.1 orienta gli spazi vettoriali e le varietà, con carte le cui transizioni hanno determinante jacobiano positivo. Le sfere e i tori sono orientabili, il nastro di Möbius no, e $\mathbb{R}P^n$ è orientabile esattamente quando $n$ è dispari. La Sezione 9.2 mostra che un orientamento coincide con una forma di volume a meno di un fattore positivo. Costruisce il rivestimento doppio degli orientamenti e orienta il bordo di una varietà con la regola «normale uscente per prima». La Sezione 9.3 dimostra che ogni ipersuperficie compatta di $\mathbb{R}^n$ è orientabile e separa $\mathbb{R}^n$ in due parti, con il conteggio modulo $2$ del Capitolo 4.

La Sezione 9.4 integra le forme. In una carta l'integrale di una forma è l'integrale di N2 con un segno, e una partizione dell'unità incolla le carte. La sfera ha area $4\pi$, e il toro $4\pi^2 R r$. La Sezione 9.5 dimostra il teorema di Stokes in un semispazio con il teorema fondamentale del calcolo integrale, e in generale con le carte. Ne segue che la forma d'area di $S^2$ non è esatta. La Sezione 9.6 deduce i teoremi di Green, Gauss e Stokes di N2. La Sezione 9.7 costruisce la forma di volume di una metrica riemanniana, la divergenza e l'operatore di Laplace, con il teorema della divergenza su una varietà. La Sezione 9.8 legge la dimostrazione del teorema di Gauss-Bonnet di G3 come teorema di Stokes per una forma sulla superficie.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una varietà è orientabile, con le carte, con una forma di volume o con un gruppo che agisce su un rivestimento;
- determinare l'orientamento del bordo di un disco, di una corona circolare, di un cilindro e di una palla;
- dimostrare che le ipersuperfici compatte di $\mathbb{R}^n$ sono orientabili e separano $\mathbb{R}^n$;
- integrare forme su varietà e sottovarietà orientate, con le carte e con una partizione dell'unità;
- enunciare e dimostrare il teorema di Stokes, e usarlo per dimostrare che una forma chiusa non è esatta;
- dedurre da un unico teorema i teoremi di Green, Gauss e Stokes del calcolo vettoriale;
- calcolare volumi, divergenze e laplaciani su varietà riemanniane, e usare il teorema della divergenza e le identità di Green;
- verificare numericamente i due membri del teorema di Stokes, con formule di quadratura nelle carte.

## Prerequisiti

Capitolo 8: forme su varietà, pullback, derivata esterna e formula di Cartan. Capitolo 4: partizioni dell'unità e grado modulo $2$. Capitolo 7: metriche riemanniane e gradiente. Da N2, il teorema di cambio di variabili e i teoremi di Green, Gauss e Stokes. Da G3, i teoremi locale e globale di Gauss-Bonnet, per la @sec:stk-link-g3.
