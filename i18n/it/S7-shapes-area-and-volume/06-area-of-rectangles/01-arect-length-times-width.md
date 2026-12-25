---
title: Lunghezza per larghezza
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/01-arect-length-times-width.md
source_hash: "f87ee3e8"
translator: agent
reviewed_by: ""
---

In S3 hai coperto i rettangoli con i quadratini e li hai contati. Hai anche trovato un modo veloce: conta le righe, conta i quadratini in una riga e moltiplica. In questa sezione i lati del rettangolo possono avere qualsiasi misura, per esempio 2.5 cm o $\frac{3}{4}$ m.

## Righe di quadratini

Guarda la @fig:arect-decimal (a). Il rettangolo è lungo 5 cm e largo 3 cm. Ha 3 righe, e ogni riga ha 5 quadratini di 1 cm per 1 cm. Quindi ha $3 \times 5 = 15$ quadratini, e la sua area è 15 centimetri quadrati, oppure $15\ \text{cm}^2$. Chiamiamo un lato lunghezza e l'altro lato larghezza. In genere la lunghezza è il lato più lungo, ma puoi scegliere come vuoi.

::: figure fig:arect-decimal {fig=s7-arect-decimal width=0.95}
(a) Un rettangolo di 5 cm per 3 cm: 15 quadratini. (b) Un rettangolo di 4 cm per 2.5 cm: 8 quadratini interi e 4 mezzi quadratini, colorati più scuri. (c) Un centimetro quadrato diviso in 100 millimetri quadrati.
:::

Ora guarda (b). Questo rettangolo è lungo 4 cm e largo 2.5 cm. Ci sono 2 righe complete di 4 quadratini, che formano 8 quadratini. In alto c'è una riga di 4 mezzi quadratini, che formano 2 quadratini. L'area è $8 + 2 = 10\ \text{cm}^2$. Ora moltiplica le due lunghezze: $4 \times 2.5 = 10$. Si ottiene lo stesso numero.

::: proposition prop:arect-area (Area di un rettangolo)
L'area di un rettangolo è la sua lunghezza per la sua larghezza:
$$\text{area} = \text{lunghezza} \times \text{larghezza}.$$
Le due misure devono essere nella stessa unità. Se sono in centimetri, l'area è in centimetri quadrati; se sono in metri, l'area è in metri quadrati. Per un quadrato, l'area è lato per lato.
:::

::: proof (Perché funziona)
Con un numero naturale di centimetri, il rettangolo ha tante righe quanti sono i centimetri di larghezza, e ogni riga ha tanti quadratini quanti sono i centimetri di lunghezza, come in S3. Ora supponi che i lati abbiano una cifra decimale, per esempio 4 cm e 2.5 cm. Misurali in millimetri: 40 mm e 25 mm. Sono numeri naturali, quindi il rettangolo ha 25 righe di 40 millimetri quadrati, e la sua area è $25 \times 40 = 1000\ \text{mm}^2$. La @fig:arect-decimal (c) mostra che $1\ \text{cm}^2$ è formato da 10 righe di 10 millimetri quadrati, cioè $100\ \text{mm}^2$. Quindi l'area è $1000 \div 100 = 10\ \text{cm}^2$. Abbiamo moltiplicato ogni misura per 10, quindi il numero di quadratini piccoli è $10 \times 10 = 100$ volte lunghezza per larghezza. Poi abbiamo diviso per 100. Il risultato è lunghezza per larghezza.
:::

Lo stesso ragionamento funziona con due cifre decimali: usa quadratini con il lato di un decimo di millimetro. Quindi la regola vale per tutte le misure che puoi prendere con un righello.

::: example ex:arect-card (Una cartolina)
Una cartolina è lunga 15 cm e larga 10.5 cm. La sua area è $15 \times 10.5 = 157.5\ \text{cm}^2$. Per moltiplicare, dividi 10.5 in 10 e 0.5: $15 \times 10 = 150$ e $15 \times 0.5 = 7.5$, quindi il prodotto è $150 + 7.5 = 157.5$.
:::

::: example ex:arect-square-tile (Una piastrella quadrata)
Una piastrella quadrata ha lati di 1.2 m. La sua area è $1.2 \times 1.2 = 1.44\ \text{m}^2$. È un po' meno di un metro quadrato e mezzo. Non sommare i lati: $1.2 + 1.2 = 2.4$ non è un'area.
:::

## Lati che sono frazioni

Un lato può anche essere una [[fraction|frazione]] di metro. Guarda la @fig:arect-fraction (a). Il quadrato grande ha lati di 1 m, quindi la sua area è $1\ \text{m}^2$. Lo dividiamo in 2 colonne uguali e 3 righe uguali. Questo dà 6 parti uguali, quindi ogni parte è $\frac{1}{6}\ \text{m}^2$. Il rettangolo colorato nell'angolo è lungo $\frac{1}{2}$ m e largo $\frac{1}{3}$ m, ed è una di queste parti. Quindi la sua area è $\frac{1}{6}\ \text{m}^2$, e $\frac{1}{2} \times \frac{1}{3} = \frac{1}{6}$.

::: figure fig:arect-fraction {fig=s7-arect-fraction width=0.8}
Rettangoli dentro un metro quadrato. (a) $\frac{1}{2}$ m per $\frac{1}{3}$ m è 1 parte su 6 parti uguali. (b) $\frac{3}{4}$ m per $\frac{2}{3}$ m occupa 6 parti su 12 parti uguali.
:::

In (b) il quadrato è diviso in 4 colonne e 3 righe, quindi in 12 parti uguali. Il rettangolo colorato è lungo $\frac{3}{4}$ m e largo $\frac{2}{3}$ m. Occupa 2 righe di 3 parti, quindi 6 delle 12 parti, e la sua area è $\frac{6}{12} = \frac{1}{2}\ \text{m}^2$. Lunghezza per larghezza dà $\frac{3}{4} \times \frac{2}{3} = \frac{6}{12} = \frac{1}{2}$, lo stesso risultato. È il disegno di «una parte di una parte» di S5, Capitolo 9.

::: pitfall pit:arect-units (Usa la stessa unità per entrambi i lati)
Una striscia di stoffa è lunga 2 m e larga 50 cm. Ben scrive $2 \times 50 = 100$. Ma 100 che cosa? Le due lunghezze sono in unità diverse. Converti 50 cm in 0.5 m: l'area è $2 \times 0.5 = 1\ \text{m}^2$. Oppure converti 2 m in 200 cm: l'area è $200 \times 50 = 10\,000\ \text{cm}^2$. Tutte e due le risposte sono giuste, e la Sezione 2 mostra perché si tratta della stessa area.
:::

::: check chk:arect-formula
1. Calcola l'area di un rettangolo lungo 7 cm e largo 4.5 cm.
2. Calcola l'area di un quadrato con lati di 0.5 m. Quale parte di un metro quadrato è?
3. Un rettangolo è lungo $\frac{1}{2}$ m e largo $\frac{1}{4}$ m. Disegnalo dentro un metro quadrato e calcola la sua area.
4. Una porta è alta 2 m e larga 80 cm. Calcola la sua area in metri quadrati.
:::
