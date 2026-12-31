---
title: Geodetiche e applicazione esponenziale
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/index.md
source_hash: "fa21ff54"
translator: agent
reviewed_by: ""
---

Una biglia scorre su una superficie liscia. Niente la spinge lungo la superficie e non c'è attrito. La superficie trattiene la biglia, ma solo con una forza normale alla superficie. Così la biglia mantiene la sua velocità e non piega mai a sinistra né a destra. La @fig:rgeo-opening mostra un cammino così su un ellissoide, e accanto una curva che invece piega.

::: figure fig:rgeo-opening {fig=g8-rgeo-opening width=1.0}
Due curve a velocità costante sull'ellissoide con semiassi $2$, $1.5$ e $1$, con l'accelerazione $\gamma''$ in $\mathbb{R}^3$ in alcuni punti. (a) Il cammino di una biglia che nessuna forza spinge lungo la superficie. Ogni freccia è normale alla superficie. (b) Una curva sulla quale la terza coordinata è costante. Le frecce stanno nel piano orizzontale. Hanno una parte tangenziale, quindi serve una forza lungo la superficie.
:::

Il cammino è una geodetica. La sua equazione usa solo la metrica, quindi ha senso su ogni varietà riemanniana. In questo capitolo ci chiediamo che cosa le geodetiche ci dicono sulla metrica, e se sono le curve più brevi.

Le Sezioni 3.1 e 3.2 definiscono le geodetiche e le riuniscono tutte in un unico flusso sul fibrato tangente. Le geodetiche che partono da un punto $p$ danno l'applicazione esponenziale, e con essa le coordinate vicino a $p$ che si adattano meglio alla metrica (Sezione 3.3). Il lemma di Gauss mostra che le geodetiche brevi sono le curve più brevi (Sezione 3.4). La variazione prima dà un'altra ragione, e tratta anche le curve con estremi liberi (Sezione 3.5).

Le palle piccole sono convesse, e questo dà a ogni varietà un ricoprimento buono (Sezione 3.6). La simmetria trova geodetiche senza risolvere l'equazione: dai campi di Killing, dalle metriche biinvarianti e dalle submersioni (Sezioni 3.7 e 3.8). Quando non esiste una formula, un programma calcola le geodetiche (Sezione 3.9).

## Obiettivi

Dopo questo capitolo potrai:

- scrivere l'equazione geodetica in una carta, e dire quando una curva è una geodetica;
- descrivere le geodetiche di $\mathbb{R}^n$, $S^n$, $\mathbb{H}^n$, dei tori piatti, dei gruppi compatti e di $\mathbb{CP}^n$;
- usare l'applicazione esponenziale e le coordinate normali;
- dimostrare che due isometrie che coincidono al primo ordine in un punto sono uguali;
- dimostrare il lemma di Gauss, e concludere che le geodetiche brevi sono le curve più brevi;
- calcolare la variazione prima di energia e di lunghezza;
- dimostrare che le palle piccole sono fortemente convesse, e costruire un ricoprimento buono;
- trovare quantità conservate delle geodetiche a partire dai campi di Killing;
- calcolare una geodetica dal suo punto iniziale, oppure fra due punti con il metodo di tiro.

## Prerequisiti

Il Capitolo 2 di questo libro: la connessione di Levi-Civita, la derivata $D_t$ lungo una curva e i campi di Killing. Il Capitolo 1: gli spazi modello, i quozienti e le submersioni riemanniane. Da G4: il [[flow-of-vector-field|flusso]] di un campo vettoriale, il [[tangent-bundle|fibrato tangente]] come varietà e il teorema della funzione inversa. Da G3, come caso delle superfici: geodetiche, la relazione di Clairaut e la variazione prima.
