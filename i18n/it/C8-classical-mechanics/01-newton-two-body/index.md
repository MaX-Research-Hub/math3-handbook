---
title: Newton e il problema dei due corpi
source: content/C8-classical-mechanics/01-newton-two-body/index.md
source_hash: "0dac769f"
translator: agent
reviewed_by: ""
---

Perché i pianeti si muovono su ellissi con il Sole in un fuoco? Fai partire un corpo alla distanza $1$ da un centro che lo attira con la forza $1/r^2$ e spingilo lateralmente con velocità $1.2$. Un computer segue il moto passo per passo, e i passi cadono su un'ellisse, come nella @fig:nwtn-opening. Questo capitolo dimostra che deve essere così.

::: figure fig:nwtn-opening {fig=c8-nwtn-opening width=0.8}
L'orbita di esempio del capitolo. Una massa unitaria parte da $\mathbf{x}_0 = (1, 0)$ con velocità $\mathbf{v}_0 = (0, 1.2)$ nel campo $-\mathbf{x}/\lvert \mathbf{x} \rvert^3$. I punti sono i passi del metodo di Runge-Kutta. La curva è l'ellisse $r = 1.44/(1 + 0.44 \cos\theta)$ con fuoco $F$ nel centro. I punti vi stanno sopra a meno di $10^{-6}$.
:::

Le equazioni di Newton sono un sistema di equazioni differenziali del secondo ordine, e N4 garantisce un moto unico per ogni stato iniziale. In un campo centrale il momento angolare mantiene il moto in un piano, e l'energia lo riduce a un grado di libertà. Due corpi si muovono come un solo corpo attorno a un centro fisso. Per la forza $1/r^2$ il vettore di Runge-Lenz dà l'orbita senza integrazione.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere i sistemi di riferimento inerziali e il gruppo galileiano, e dire che cosa l'invarianza galileiana impone alla legge di forza;
- scrivere le equazioni di Newton per un sistema di punti materiali, e dimostrare la conservazione della quantità di moto, del momento angolare e dell'energia totale;
- trovare il periodo di un moto con un grado di libertà, come quello del pendolo;
- ridurre un moto in un campo centrale al piano e a un grado di libertà con il potenziale efficace;
- ridurre il problema dei due corpi a un problema centrale con la massa ridotta;
- risolvere il problema di Keplero con l'equazione di Binet e con il vettore di Runge-Lenz, e dimostrare le tre leggi di Keplero;
- calcolare gli elementi di un'orbita da una posizione e una velocità, e la posizione a un dato istante dall'equazione di Keplero.

## Prerequisiti

Da N4 ti servono il teorema di Picard-Lindelöf (@thm:exu-picard-lindelof), il flusso di un sistema autonomo (@def:exu-flow) e i [[first-integral|primi integrali]] (@def:exu-first-integral). Ti serve anche il metodo di Runge-Kutta (@alg:foe-rk4). Da N4, Capitolo 11, ti servono i sistemi conservativi nel piano (@def:phpl-conservative), l'integrale dell'energia (@thm:phpl-energy) e il periodo di un'orbita chiusa (@prop:phpl-period). Da N2 ti servono il [[centre-of-mass|centro di massa]] (@def:centre-of-mass) e i [[conservative-field|campi conservativi]] (@def:conservative-field, @thm:conservative-iff-path-independent). Da A1 ti serve il [[cross-product|prodotto vettoriale]] e le sue regole (@def:cross-product, @prop:cross-rules). Da S24 ti servono l'[[eccentricity|eccentricità]] e l'equazione polare di una conica (@thm:fdx-eccentricity, @thm:plr-conic).
