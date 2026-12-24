---
title: "La funzione $b^x$"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/01-expf-definition.md
source_hash: "02cb2994"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 una colonia di batteri raddoppiava ogni ora, e ne conoscevamo la dimensione solo a ore piene. Il Capitolo 3 ha dato un significato a $2^x$ per ogni numero reale $x$. Ora possiamo chiedere la dimensione in qualsiasi istante e tracciare una curva invece di punti separati.

## La definizione

::: definition def:expf-function (Funzione esponenziale)
Sia $b$ un numero positivo con $b \ne 1$. La funzione $f$ con $f(x) = b^x$ per ogni numero reale $x$ è la **funzione esponenziale** con base $b$.
:::

Per il Capitolo 3, la potenza $b^x$ ha un significato per ogni $x$ reale quando $b > 0$. Quindi il [[function-domain|dominio]] di una funzione esponenziale è l'insieme di tutti i numeri reali. La base 1 viene esclusa, perché $1^x = 1$ per ogni $x$, e la funzione sarebbe la costante 1. Le basi negative vengono escluse perché per loro $b^x$ non ha significato quando $x$ non è un numero intero (@prop:rexp-no-negative).

La variabile sta nell'esponente. Questa è la differenza tra la funzione esponenziale $2^x$ e il quadrato $x^2$, dove la variabile è la base.

::: pitfall pit:expf-power (Una potenza di $x$ non è esponenziale)
Ben chiama $y = x^3$ una funzione esponenziale «perché ha un esponente». Non lo è. In $x^3$ l'esponente è fisso e la base varia; in $3^x$ la base è fissa e l'esponente varia. Prova entrambe con $x = 2$ e $x = 4$: $x^3$ passa da 8 a 64, e $3^x$ passa da 9 a 81.
:::

## Da una tabella a una curva

::: example ex:expf-table
La tabella dà $2^x$ e $\left(\frac{1}{2}\right)^x = 2^{-x}$ per alcuni valori di $x$. I valori per i mezzi vengono da $2^{1/2} = \sqrt{2} \approx 1.414$.

| $x$ | $-3$ | $-2$ | $-1$ | $-\frac{1}{2}$ | $0$ | $\frac{1}{2}$ | $1$ | $\frac{3}{2}$ | $2$ | $3$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $2^x$ | $\frac{1}{8}$ | $\frac{1}{4}$ | $\frac{1}{2}$ | $0.707$ | $1$ | $1.414$ | $2$ | $2.828$ | $4$ | $8$ |
| $2^{-x}$ | $8$ | $4$ | $2$ | $1.414$ | $1$ | $0.707$ | $\frac{1}{2}$ | $0.354$ | $\frac{1}{4}$ | $\frac{1}{8}$ |

La @fig:expf-table rappresenta i punti della prima riga, e poi l'intero [[function-graph|grafico]].
:::

::: figure fig:expf-table {fig=s18-expf-table width=0.9}
(a) I punti $(x, 2^x)$ per gli interi e i mezzi da $-3$ a $3$. (b) Il Capitolo 3 riempie i vuoti, e i punti si uniscono in una curva liscia, il grafico di $y = 2^x$.
:::

Ogni passo di 1 verso destra raddoppia l'altezza, e ogni passo di 1 verso sinistra la dimezza. Un passo di $\frac{1}{2}$ moltiplica l'altezza per $\sqrt{2}$. In generale, un passo di $h$ verso destra moltiplica l'altezza per $2^h$, perché $2^{x + h} = 2^x \cdot 2^h$ per la proprietà del prodotto. Quindi la forma della curva è la stessa in ogni punto: ciò che cambia è solo la scala delle altezze.

## Crescita a ogni istante

::: example ex:expf-bacteria
Una colonia ha 500 batteri a mezzogiorno e raddoppia ogni ora. Dopo $t$ ore ha $Q(t) = 500 \cdot 2^t$ batteri. Il Capitolo 1 dava $Q(t)$ per valori interi di $t$. Ora $t$ può essere qualsiasi numero reale. Dopo un'ora e mezzo, $Q(1.5) = 500 \cdot 2^{1.5} = 500 \cdot 2\sqrt{2} \approx 1414$. Mezz'ora prima di mezzogiorno, $Q(-0.5) = \frac{500}{\sqrt{2}} \approx 354$. La @fig:expf-bacteria mostra la curva.

Il fattore per mezz'ora è $\sqrt{2} \approx 1.414$, quindi la colonia cresce di circa il 41% in ogni mezz'ora. Due mezze ore danno $\sqrt{2} \cdot \sqrt{2} = 2$, il fattore di un'ora.
:::

::: figure fig:expf-bacteria {fig=s18-expf-bacteria width=0.75}
La colonia dell'@ex:expf-bacteria. I punti sono i conteggi a ore piene del Capitolo 1. La curva $Q(t) = 500 \cdot 2^t$ dà il conteggio a ogni istante, qui $Q(1.5) \approx 1414$.
:::

## Molte basi

La @fig:expf-family mostra funzioni esponenziali con basi $1.5$, $2$, $3$ e $5$. Tutte passano per $(0, 1)$, poiché $b^0 = 1$. A destra dell'asse $y$ una base maggiore dà una curva più alta, e a sinistra una più bassa. Questa è la regola «base maggiore, potenza maggiore» della @prop:rexp-base-order. Una base vicina a 1 dà una curva piatta: $1.5^x$ richiede circa 1.7 passi per raddoppiare, mentre $5^x$ moltiplica per 5 a ogni passo.

::: figure fig:expf-family {fig=s18-expf-family width=0.7}
Le funzioni esponenziali con basi $1.5$, $2$, $3$ e $5$. Tutte passano per $(0, 1)$. Per $x > 0$ la base maggiore è più alta, e per $x < 0$ è più bassa.
:::

::: check chk:expf-definition
1. Quali di queste funzioni sono funzioni esponenziali? $y = 4^x$, $y = x^4$, $y = 1^x$, $y = 0.3^x$, $y = (-2)^x$.
2. Calcola $9^x$ per $x = -1$, $-\frac{1}{2}$, $0$, $\frac{1}{2}$ e $\frac{3}{2}$.
3. Nell'@ex:expf-bacteria, quanti batteri ci sono dopo un'ora e un quarto? Dai il valore esatto e un valore decimale.
4. Qual è maggiore, $1.5^{-2}$ o $5^{-2}$? Usa la @fig:expf-family, poi verifica con i numeri.
:::
