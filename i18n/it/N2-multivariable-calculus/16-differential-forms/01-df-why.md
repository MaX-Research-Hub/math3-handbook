---
title: Perché le forme
source: content/N2-multivariable-calculus/16-differential-forms/01-df-why.md
source_hash: "13439e2c"
translator: agent
reviewed_by: ""
---

Quattro teoremi di questo volume hanno la stessa forma. Eccoli, dalla dimensione 1 alla dimensione 3:
$$ \begin{aligned} \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} &= f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) , \\ \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA &= \oint_{\partial D} P \, dx + Q \, dy , \\ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} &= \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} , \\ \iiint_E \operatorname{div} \mathbf{F} \, dV &= \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} . \end{aligned} $$ {#eq:df-four-theorems}
Sono il teorema del gradiente (@thm:gradient-theorem), il teorema di Green (@thm:green-general), il teorema di Stokes (@thm:stokes-surface) e il teorema di Gauss (@thm:gauss-general). Il teorema fondamentale del calcolo, $\int_a^b G' = G(b) - G(a)$, è il teorema del gradiente sulla retta reale.

## Uno schema

In ogni riga il primo membro integra una derivata su un insieme $M$ di dimensione $k$: una curva, una regione piana, una superficie o un solido. Il secondo membro integra l'oggetto che precede la derivata sul bordo $\partial M$, un insieme di dimensione $k - 1$. Il bordo di una curva è la coppia dei suoi estremi, e un integrale su una coppia di punti è una differenza di due valori. L'estremo finale conta con il segno $+$ e quello iniziale con il segno $-$.

| $k$ | l'insieme $M$ | il bordo $\partial M$ | l'oggetto | la sua derivata |
| --- | --- | --- | --- | --- |
| 1 | una curva | due punti | una funzione $f$ | $\nabla f$ |
| 2 | una regione piana | curve chiuse | un campo $(P, Q)$ | $Q_x - P_y$ |
| 2 | una superficie nello spazio | curve chiuse | un campo $\mathbf{F}$ | $\operatorname{curl} \mathbf{F}$ |
| 3 | un solido | superfici chiuse | un campo $\mathbf{F}$ | $\operatorname{div} \mathbf{F}$ |

La tabella nasconde un problema. Lo stesso campo $\mathbf{F}$ ha la derivata $\operatorname{curl} \mathbf{F}$ nella terza riga e $\operatorname{div} \mathbf{F}$ nella quarta riga. La differenza viene dall'integrale: nella terza riga integriamo $\mathbf{F}$ lungo curve, mentre nella quarta lo integriamo attraverso superfici. Quindi l'oggetto giusto da derivare non è il campo, ma l'espressione sotto il segno di integrale: $\mathbf{F} \cdot d\mathbf{r}$ nel primo caso e $\mathbf{F} \cdot d\mathbf{S}$ nell'altro.

Queste espressioni sono le forme differenziali di questo capitolo. Il Capitolo 12 ha scritto gli integrali di linea come $\int P \, dx + Q \, dy + R \, dz$, e l'espressione $P \, dx + Q \, dy + R \, dz$ è una forma di grado 1. Il flusso di $\mathbf{F} = (P, Q, R)$ sarà l'integrale di una forma di grado 2, scritta $P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy$, e un integrale triplo è l'integrale di una forma di grado 3, $f \, dx \wedge dy \wedge dz$. Un unico operatore $d$, la derivata esterna, sostituisce il gradiente, il rotore e la divergenza. Allora i quattro teoremi ne diventano uno solo:
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:df-stokes-general}
In questo capitolo dimostriamo l'@eq:df-stokes-general quando $M$ è l'immagine di un cubo $[0, 1]^k$ mediante un'applicazione liscia (@thm:stokes-cube).

## Segni e dimensioni

Le forme hanno altri due vantaggi. Il primo è il segno. In un integrale doppio, $dx \, dy$ e $dy \, dx$ danno lo stesso numero per il teorema di Fubini, e la formula di cambio di variabili dell'@eq:cov-formula contiene il valore assoluto $|\det J_{\boldsymbol{\Phi}}|$. Ma l'integrale di linea nel teorema di Green dipende dal verso della curva, e il flusso dipende dal lato della superficie. Le forme tengono conto del verso: il prodotto di forme soddisfa $dy \wedge dx = -dx \wedge dy$, e il cambio di variabili per le forme contiene $\det J_{\boldsymbol{\Phi}}$ senza il valore assoluto (@sec:df-pullback).

Il secondo vantaggio è la dimensione. Il rotore di un campo è un campo vettoriale solo in $\mathbb{R}^3$. In $\mathbb{R}^4$ l'analogo del rotore ha sei componenti, una per ogni coppia di assi coordinati, e sei non è quattro. Le forme di grado $k$ su $\mathbb{R}^n$ hanno $\binom{n}{k}$ componenti, e $d$ funziona in ogni dimensione. In $\mathbb{R}^3$ i numeri sono 1, 3, 3 e 1. Ecco perché le funzioni e i campi vettoriali compaiono ciascuno due volte nella tabella qui sopra.

::: check chk:df-why
1. Scrivi il teorema fondamentale del calcolo per $G$ su $[a, b]$ nella forma dell'@eq:df-stokes-general. Che cosa sono $M$, $\partial M$ con i suoi segni, $\omega$ e $d\omega$?
2. Quante componenti ha una forma di grado 2 su $\mathbb{R}^5$? Per quali $n$ il numero di componenti di una forma di grado 2 su $\mathbb{R}^n$ è uguale a $n$?
:::
