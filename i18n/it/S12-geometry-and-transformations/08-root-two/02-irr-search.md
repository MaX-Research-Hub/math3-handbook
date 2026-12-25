---
title: Alla ricerca della frazione
source: content/S12-geometry-and-transformations/08-root-two/02-irr-search.md
source_hash: "a6ce0970"
translator: agent
reviewed_by: ""
---

Supponiamo che $\sqrt{2}$ sia una frazione $\frac{p}{q}$, con $p$ e $q \ge 1$ numeri interi. Allora $\left(\frac{p}{q}\right)^2 = 2$, quindi $\frac{p^2}{q^2} = 2$. Moltiplichiamo entrambi i membri per $q^2$:
$$
p^2 = 2q^2 .
$$
Cerchiamo quindi due numeri interi: il quadrato del primo è il doppio del quadrato del secondo. Per ogni $q$, prendi il numero intero $p$ per cui $\frac{p}{q}$ è più vicino a $1.414$, e confronta $p^2$ con $2q^2$.

| $q$ | $p$ | $\frac{p}{q}$ | $p^2$ | $2q^2$ | $p^2 - 2q^2$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | 2 | $-1$ |
| 2 | 3 | 1.5 | 9 | 8 | $1$ |
| 5 | 7 | 1.4 | 49 | 50 | $-1$ |
| 7 | 10 | 1.4286 | 100 | 98 | $2$ |
| 12 | 17 | 1.4167 | 289 | 288 | $1$ |
| 29 | 41 | 1.4138 | 1681 | 1682 | $-1$ |

Le frazioni $\frac{3}{2}$, $\frac{7}{5}$, $\frac{17}{12}$ e $\frac{41}{29}$ si avvicinano sempre di più a $\sqrt{2}$. Ma ogni volta, $p^2$ e $2q^2$ differiscono di 1 o più. L'ultima colonna non è mai 0.

## Un'immagine della ricerca

La @fig:irr-lattice mostra la ricerca come un'immagine. Ogni punto è un punto $(q, p)$ con $q$ e $p$ numeri interi. La retta passa per l'origine con pendenza $\sqrt{2}$, quindi contiene i punti $(q, \sqrt{2}\,q)$. Una frazione $\frac{p}{q}$ è uguale a $\sqrt{2}$ esattamente quando il punto $(q, p)$ sta sulla retta.

::: figure fig:irr-lattice {fig=s12-irr-lattice width=0.7}
I punti sono i punti con coordinate intere. La retta $p = \sqrt{2}\,q$ passa vicino ai punti $(5, 7)$ e $(12, 17)$, ma non passa per nessun punto tranne l'origine.
:::

La retta passa vicino ad alcuni punti, ma nell'immagine non ne colpisce nessuno. Un computer può provare ogni $q$ fino a un milione, e non trova nessun punto sulla retta. Ma una prova con un milione di numeri non dice nulla sul numero successivo. Forse un $q$ più grande funziona.

::: pitfall pit:irr-search (Una ricerca lunga non è una dimostrazione)
Nessuna frazione con denominatore fino a un milione è uguale a $\sqrt{2}$. Questo non dimostra che nessuna frazione sia uguale a $\sqrt{2}$. Ci sono sempre più denominatori di quanti una ricerca ne possa provare. Per dimostrare che qualcosa non succede mai, serve un motivo che valga per ogni numero intero in una volta sola.
:::

## I decimali della radice

Una calcolatrice dà le prime cifre $\sqrt{2} = 1.41421356\ldots$ Le cifre non sembrano ripetersi. Ma una frazione può avere un ciclo lungo: $\frac{1}{97}$ si ripete con un ciclo di 96 cifre, e una calcolatrice mostra solo le prime 8 o 10. Quindi le cifre su una calcolatrice non possono dirci nemmeno se $\sqrt{2}$ è una frazione.

::: example ex:irr-near (Vicino non è uguale)
La frazione $\frac{17}{12}$ dà $17^2 = 289$ e $2 \cdot 12^2 = 288$. Quindi $\left(\frac{17}{12}\right)^2 = \frac{289}{144} = 2 + \frac{1}{144}$, un po' più di 2. La frazione $\frac{41}{29}$ dà $\left(\frac{41}{29}\right)^2 = \frac{1681}{841} = 2 - \frac{1}{841}$, un po' meno di 2. Entrambi i quadrati mancano il 2, ma per meno di $0.01$.
:::

::: check chk:irr-search
1. Per $q = 3$, quale numero intero $p$ rende $\frac{p}{q}$ più vicino a $\sqrt{2}$? Calcola $p^2 - 2q^2$.
2. Calcola $\left(\frac{7}{5}\right)^2$. È più o meno di 2?
3. Uno studente dice: «Ho provato tutte le frazioni con denominatore fino a 1000, quindi $\sqrt{2}$ non è una frazione.» Che cosa c'è di sbagliato?
:::
