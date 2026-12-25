---
title: Disegni in scala
source: content/S9-ratio-and-rate/10-scale-drawings/03-drawing-to-scale.md
source_hash: "784988f1"
translator: agent
reviewed_by: ""
---

Un disegno in scala può essere più piccolo dell'oggetto, come una mappa, oppure più grande, come il disegno di un insetto in un libro. Nei due casi ogni lunghezza si moltiplica per lo stesso numero. Questo numero ha un nome.

## Il fattore di scala

::: definition def:scl-factor (Fattore di scala) {lean="none: school name for the factor of a similarity; the propositions state the facts about lengths"}
Il **fattore di scala** da una figura a una sua copia è il numero $k$ per cui si moltiplica ogni lunghezza della figura per avere la lunghezza nella copia. La copia è un ingrandimento quando $k$ è maggiore di 1, e una riduzione quando $k$ è minore di 1.
:::

Con una scala $1 : n$ si passa dall'oggetto reale al disegno con il fattore di scala $\tfrac{1}{n}$. La pianta di Mai in scala $1 : 50$ è una riduzione con fattore di scala $\tfrac{1}{50} = 0.02$. Il disegno di una formica in scala $5 : 1$ è un ingrandimento con fattore di scala 5. La @fig:scl-factor mostra una figura su una griglia, con un ingrandimento e una riduzione.

::: figure fig:scl-factor {fig=s9-scl-factor width=1}
Una figura a L (al centro), il suo ingrandimento con fattore di scala 2 (a sinistra) e la sua riduzione con fattore di scala $\tfrac{1}{2}$ (a destra). Ogni lunghezza della copia è la lunghezza della figura moltiplicata per il fattore di scala. Gli angoli restano gli stessi, quindi le copie hanno la stessa forma.
:::

Le copie hanno la stessa forma della figura originale. Gli angoli restano uguali e ogni lunghezza si moltiplica per lo stesso fattore. Se in una copia si raddoppiasse una lunghezza e un'altra no, la figura sembrerebbe stirata e non sarebbe un disegno in scala.

::: proposition prop:scl-factor-back (Tornare indietro)
Di una figura si fa una copia con il fattore di scala $k$, maggiore di 0. Allora la figura è una copia della copia, con fattore di scala $\tfrac{1}{k}$.
:::

::: proof
Ogni lunghezza $\ell$ della figura ha lunghezza $k \times \ell$ nella copia. Quindi ogni lunghezza della figura è una lunghezza della copia moltiplicata per $\tfrac{1}{k}$: $\tfrac{1}{k} \times (k \times \ell) = \ell$.
:::

## Fare un disegno

Per disegnare un oggetto in scala, misura le lunghezze reali, scegli una scala, calcola le lunghezze sul disegno e poi disegna. La @fig:scl-plan mostra la pianta di un'aula.

::: figure fig:scl-plan {fig=s9-scl-plan width=1}
La pianta di un'aula di 9 m per 6 m, con una porta larga 1 m e una lavagna lunga 3 m, in scala $1 : 100$. Una lunghezza reale in metri diventa lo stesso numero di centimetri: 9 cm per 6 cm, una porta di 1 cm e una lavagna di 3 cm.
:::

::: example ex:scl-classroom (La pianta di un'aula)
Un'aula è lunga 9 m e larga 6 m. Disegna una pianta in scala $1 : 100$.

1 cm sulla pianta vale 100 cm, cioè 1 m. Quindi sulla pianta l'aula è di 9 cm per 6 cm. La porta di 1 m è lunga 1 cm e la lavagna di 3 m è lunga 3 cm. Con la scala $1 : 100$, una lunghezza in metri diventa lo stesso numero in centimetri.
:::

## Scegliere una scala

Una buona scala rende il disegno il più grande possibile per il foglio e i calcoli facili. Le scale $1 : 10$, $1 : 20$, $1 : 50$, $1 : 100$ e $1 : 200$ sono comuni, perché è facile moltiplicare e dividere per questi numeri.

::: example ex:scl-fit (Un giardino su una pagina)
Un giardino è lungo 12 m e largo 8 m. Sulla pagina Leo ha uno spazio di 20 cm per 15 cm per la pianta. Con quali scale, tra $1 : 50$, $1 : 100$ e $1 : 200$ ci sta, e qual è la migliore?

In scala $1 : 50$, il giardino è $1200 \div 50 = 24$ cm per $800 \div 50 = 16$ cm. È troppo lungo per 20 cm. In scala $1 : 100$, è 12 cm per 8 cm. Ci sta. In scala $1 : 200$, è 6 cm per 4 cm. Ci sta anche, ma è piccolo. La scala $1 : 100$ è la migliore. La @fig:scl-fit mostra le tre dimensioni.
:::

::: figure fig:scl-fit {fig=s9-scl-fit width=1}
Un giardino di 12 m per 8 m in tre scale, in uno spazio di 20 cm per 15 cm. In scala $1 : 50$ è 24 cm per 16 cm e non ci sta. In scala $1 : 100$ è 12 cm per 8 cm. In scala $1 : 200$ è 6 cm per 4 cm.
:::

::: example ex:scl-model (Un modellino di automobile)
Un modellino di automobile è in scala $1 : 43$ ed è lungo 10 cm. Quanto è lunga l'automobile vera? L'automobile vera è larga 1.72 m. Quanto è largo il modellino?

L'automobile vera è lunga $43 \times 10 = 430$ cm, cioè 4.3 m. Il modellino è largo $172 \div 43 = 4$ cm.
:::

::: pitfall pit:scl-add-not-multiply (Moltiplicare, non sommare)
Leo ingrandisce un rettangolo di 2 cm per 5 cm. Aggiunge 3 cm a ogni lato e ottiene un rettangolo di 5 cm per 8 cm. Ma il nuovo rettangolo ha una forma diversa: $2 : 5$ non è $5 : 8$. In un ingrandimento ogni lunghezza si moltiplica per lo stesso numero. Con il fattore di scala 2.5, la copia è di 5 cm per 12.5 cm.
:::

::: check chk:scl-draw
1. Un campo è di 80 m per 50 m. Trova le sue dimensioni su una pianta in scala $1 : 1000$.
2. Un rettangolo di 4 cm per 6 cm viene ingrandito con fattore di scala 1.5. Trova le nuove lunghezze. Quale fattore di scala riporta la copia al rettangolo originale?
3. Un ponte lungo 240 m deve stare in 15 cm su un disegno. Con quali scale, tra $1 : 1000$, $1 : 2000$ e $1 : 5000$, ci sta? Qual è la migliore?
:::
