---
title: Morfismi e prodotti fibrati
source: content/G13-schemes/04-fibre-products/index.md
source_hash: "122a44ae"
translator: agent
reviewed_by: ""
---

Su $\mathbb{R}$ l'equazione $x^2 + y^2 = 1$ è una circonferenza. Su $\mathbb{F}_5$ ha $4$ soluzioni, su $\mathbb{F}_7$ ne ha $8$ e su $\mathbb{F}_{11}$ ne ha $12$ (@fig:fpr-opening). Su $\mathbb{F}_2$ ha $2$ soluzioni. Lì la circonferenza è una retta, e questa retta diventa più spessa. Abbiamo un'equazione a coefficienti interi e molte curve. C'è un unico oggetto dietro tutte?

::: figure fig:fpr-opening {fig=g13-fpr-opening width=0.95}
Le soluzioni di $x^2 + y^2 = 1$ in $\mathbb{R}$, $\mathbb{F}_5$, $\mathbb{F}_7$ e $\mathbb{F}_{11}$. I resti sono disegnati da $-(p - 1)/2$ a $(p - 1)/2$. Il programma trova $4$, $8$ e $12$ soluzioni nei campi finiti.
:::

L'oggetto è uno schema $C$ su $\operatorname{Spec}\mathbb{Z}$. Ognuna delle curve deriva da $C$ quando cambi la base da $\mathbb{Z}$ a un altro anello. La costruzione che lo fa è il prodotto fibrato. È un pullback nella categoria degli schemi e ha molti usi. La fibra di un morfismo sopra un punto, l'intersezione di due curve e il prodotto di due varietà sono tutti prodotti fibrati.

Un morfismo è una famiglia di schemi, uno per ogni punto della base. Questo è il punto di vista della Parte II del libro. Qui costruiamo i prodotti fibrati, determiniamo i loro punti e li usiamo per definire sottoschemi chiusi e le loro intersezioni. Poi chiediamo quali proprietà di uno schema restano quando il campo diventa più grande.

## Obiettivi

Dopo questo capitolo potrai:

- costruire il prodotto fibrato di due schemi e indicare i suoi punti con i loro campi residui;
- calcolare le fibre di un morfismo, con le loro funzioni nilpotenti;
- cambiare la base di uno schema e stabilire quali proprietà restano;
- descrivere i sottoschemi chiusi di uno schema affine mediante ideali e intersecarli;
- mettere la struttura ridotta su un chiuso e determinare l'immagine di un morfismo come schema;
- stabilire se uno schema su un campo è geometricamente ridotto, irriducibile o connesso;
- calcolare le fibre di un polinomio su $\mathbb{Z}$ per molti primi.

## Prerequisiti

Ti servono i Capitoli da 1 a 3 di questo libro: l'incollamento di schemi, morfismi verso uno schema affine, i punti con valori in un anello e il criterio per gli schemi affini. Da F6 ti servono [[pullback-square|quadrati di pullback]] e il lemma di Yoneda. Da A6 ti serve il [[tensor-product-algebras|prodotto tensoriale di algebre]], e da A5 [[perfect-field|campi perfetti]] e estensioni separabili. La @sec:g13-recall elenca questi fatti con le loro etichette.
