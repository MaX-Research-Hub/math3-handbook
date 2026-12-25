---
title: Figure simili
source: content/S12-geometry-and-transformations/06-similar-shapes/02-simf-similar.md
source_hash: "891ed922"
translator: agent
reviewed_by: ""
---

Una fotografia e il suo ingrandimento hanno la stessa forma. Una mappa e la città hanno la stessa forma. Nel Capitolo 5 due figure erano congruenti quando una catena di movimenti portava l'una sull'altra. Ora ammettiamo anche un'omotetia.

## Stessa forma

::: definition def:simf-similar (Figure simili)
Due figure sono simili quando un'omotetia, seguita da una catena di traslazioni, simmetrie assiali e rotazioni, porta una figura sull'altra. Le chiamiamo **figure simili**. Il fattore di scala dell'omotetia è il fattore di scala dalla prima figura alla seconda.
:::

Scriviamo $ABC \sim DEF$ quando il triangolo $ABC$ è simile al triangolo $DEF$, e le trasformazioni portano $A$ in $D$, $B$ in $E$ e $C$ in $F$. Come per $\cong$ nel Capitolo 5, l'ordine delle lettere indica quali vertici corrispondono. La @fig:simf-chain mostra i due passi.

::: figure fig:simf-chain {fig=s12-simf-chain width=0.85}
Due triangoli simili. L'omotetia con centro $O$ e fattore di scala 1.5 porta $ABC$ nel triangolo tratteggiato. Un quarto di giro e una traslazione portano il triangolo tratteggiato su $DEF$. Quindi $ABC \sim DEF$.
:::

Le figure congruenti sono simili, con fattore di scala 1. L'omotetia con $k = 1$ lascia ogni punto dov'è, e restano solo i movimenti. Quindi la @def:cng-congruent è un caso particolare della nuova definizione.

## Che cosa hanno in comune i triangoli simili

::: proposition prop:simf-parts (Triangoli simili: angoli uguali e lati in un unico rapporto)
Se $ABC \sim DEF$ con fattore di scala $k$, allora
$$
\angle A = \angle D, \qquad \angle B = \angle E, \qquad \angle C = \angle F,
$$
e
$$
DE = k \times AB, \qquad EF = k \times BC, \qquad FD = k \times CA.
$$
:::

::: proof
L'omotetia conserva ogni angolo e moltiplica ogni lato per $k$, per la @prop:simf-basic. Le traslazioni, le simmetrie assiali e le rotazioni conservano ogni angolo e ogni lunghezza, per la @prop:mov-basic. Quindi ogni angolo di $DEF$ è uguale all'angolo corrispondente di $ABC$, e ogni lato di $DEF$ è $k$ volte il lato corrispondente di $ABC$.
:::

Possiamo scrivere la seconda riga come un'unica catena di rapporti uguali:
$$
\frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} = k.
$$
Diciamo che i lati sono in [[proportion|proporzione]]. Per trovare un lato che manca, calcola $k$ da una coppia di lati corrispondenti, poi moltiplica.

::: example ex:simf-three-four-five (Un triangolo con lati 3, 4 e 5)
Un triangolo ha lati di 3 cm, 4 cm e 5 cm. Un triangolo simile ha il lato minore di 6 cm. Trova gli altri lati.

Passo 1. Il fattore di scala moltiplica ogni lato per lo stesso numero positivo, quindi il lato minore va nel lato minore. Il fattore è $k = 6 \div 3 = 2$.

Passo 2. Gli altri lati sono $2 \times 4 = 8$ cm e $2 \times 5 = 10$ cm.
:::

::: example ex:simf-letters (Leggi le lettere)
Sappiamo che $ABC \sim PQR$, con $AB = 6$ cm, $BC = 8$ cm, $PQ = 9$ cm e $RP = 12$ cm. Trova $QR$ e $CA$.

Passo 1. Le lettere fanno corrispondere $A$ a $P$, $B$ a $Q$ e $C$ a $R$. Quindi $PQ$ corrisponde ad $AB$, e $k = 9 \div 6 = 1.5$.

Passo 2. $QR$ corrisponde a $BC$, quindi $QR = 1.5 \times 8 = 12$ cm.

Passo 3. $RP$ corrisponde a $CA$, quindi $12 = 1.5 \times CA$ e $CA = 12 \div 1.5 = 8$ cm.
:::

Un errore comune è sommare invece di moltiplicare. I lati 3, 4 e 5 con 3 in più su ogni lato danno 6, 7 e 8. Quel triangolo ha una forma diversa: i suoi lati non stanno nella stessa proporzione, perché $6 \div 3 = 2$ ma $7 \div 4 = 1.75$.

## Per i quadrilateri gli angoli uguali non bastano

Per i triangoli, la @sec:simf-two-angles dimostra che gli angoli uguali bastano perché i triangoli siano simili. Per i quadrilateri questo è falso, e lo è anche un criterio con i soli lati. La @fig:simf-quads mostra perché.

::: figure fig:simf-quads {fig=s12-simf-quads width=0.85}
(a) Un quadrato e un rettangolo. Tutti i loro angoli sono retti, ma i lati del rettangolo non stanno nello stesso rapporto rispetto ai lati del quadrato. (b) Un quadrato e un rombo. I quattro lati di ciascuna figura sono uguali, quindi i lati stanno nello stesso rapporto, ma gli angoli sono diversi.
:::

In (a), un quadrato e un rettangolo hanno gli stessi quattro angoli. Se fossero simili, ogni lato del rettangolo sarebbe $k$ volte un lato del quadrato. Allora tutti e quattro i lati del rettangolo sarebbero uguali, e sarebbe un quadrato. In (b), i lati del rombo sono tutti $k$ volte il lato del quadrato. Ma un rombo con un angolo di $60^\circ$ non può essere simile a un quadrato, perché figure simili hanno angoli uguali. Quindi per un quadrilatero dobbiamo controllare gli angoli e il rapporto dei lati.

::: check chk:simf-similar
1. Sappiamo che $ABC \sim XYZ$. Quale angolo di $XYZ$ è uguale a $\angle B$? Quale lato corrisponde a $CA$?
2. Due triangoli sono simili con fattore di scala 3. Un lato del primo è lungo 7 cm e un angolo è di $40^\circ$. Quali sono il lato e l'angolo corrispondenti nel secondo?
3. Due quadrati sono sempre simili? Due rettangoli sono sempre simili?
:::
