---
title: Forme di grado 1
source: content/N2-multivariable-calculus/16-differential-forms/02-df-one-forms.md
source_hash: "164bfaa9"
translator: agent
reviewed_by: ""
---

In questo capitolo $U$ è un aperto in $\mathbb{R}^n$, con coordinate $x_1, \dots, x_n$. Nel piano e nello spazio scriviamo anche $x, y, z$. Un campo vettoriale su $U$ assegna un vettore a ogni punto. Una forma di grado 1 assegna a ogni punto una funzione lineare che manda un vettore in un numero.

## La definizione

::: definition def:differential-1-form (Forma differenziale di grado 1)
Una **1-forma** su $U$ è un'espressione
$$ \omega = a_1 \, dx_1 + a_2 \, dx_2 + \dots + a_n \, dx_n , $$
dove i coefficienti $a_1, \dots, a_n$ sono funzioni su $U$. La forma è di classe $C^k$ se lo sono i suoi coefficienti. In un punto $\mathbf{x} \in U$ la forma manda un vettore $\mathbf{v} \in \mathbb{R}^n$ nel numero
$$ \omega(\mathbf{x})(\mathbf{v}) = a_1(\mathbf{x}) \, v_1 + a_2(\mathbf{x}) \, v_2 + \dots + a_n(\mathbf{x}) \, v_n . $$ {#eq:df-one-form-value}
:::

::: lean def:differential-1-form
:::

In particolare $dx_i(\mathbf{v}) = v_i$: la forma $dx_i$ manda un vettore nella sua $i$-esima coordinata. In ogni punto, $\omega(\mathbf{x})$ è una funzione lineare su $\mathbb{R}^n$, un vettore riga, mentre un campo vettoriale dà un vettore colonna.

Il primo esempio è il differenziale di una funzione. Sia $f$ di classe $C^1$ su $U$. Il suo [differenziale]{.idx} è la 1-forma
$$ df = \frac{\partial f}{\partial x_1} \, dx_1 + \dots + \frac{\partial f}{\partial x_n} \, dx_n . $$ {#eq:df-differential}
Per la @def:total-derivative, $df(\mathbf{x})(\mathbf{v}) = Df(\mathbf{x}) \, \mathbf{v}$, il tasso di variazione di $f$ in $\mathbf{x}$ nella direzione $\mathbf{v}$. Per la funzione coordinata $f(\mathbf{x}) = x_i$ la formula dà $d(x_i) = dx_i$. Quindi il simbolo $dx_i$ è il differenziale della $i$-esima coordinata, e la notazione è coerente.

## Un'immagine

Una funzione lineare $\mathbf{v} \mapsto \omega(\mathbf{x})(\mathbf{v})$ nel piano ha linee di livello parallele. Disegniamo le linee su cui assume i valori $0, \pm 1, \pm 2, \dots$, nel punto $\mathbf{x}$. Allora il valore su un vettore $\mathbf{v}$ è più o meno il numero di linee che $\mathbf{v}$ attraversa, contato con un segno. La @fig:df-one-form-levels mostra questo per la forma $2 \, dx + dy$ e per il differenziale di $f(x, y) = x^2 + y^2$. Per $df$ i piccoli fasci di linee nei vari punti si dispongono lungo le curve di livello di $f$, e l'integrale di $df$ lungo una curva conta le curve di livello che la curva attraversa.

::: figure fig:df-one-form-levels {fig=n2-one-form-levels width=0.95}
(a) La 1-forma $2 \, dx + dy$ in un punto, disegnata come le linee di livello di $\mathbf{v} \mapsto 2 v_1 + v_2$ nei valori $-2, \dots, 3$. Il vettore $\mathbf{v} = (1, 1)$ attraversa tre linee, e $(2 \, dx + dy)(\mathbf{v}) = 3$. (b) Il differenziale di $f(x, y) = x^2 + y^2$, disegnato come le circonferenze di livello $f = 1, 2, \dots, 8$. La curva da $f = 1$ a $f = 8$ attraversa sette circonferenze, e l'integrale di $df$ lungo la curva è $8 - 1 = 7$.
:::

## Integrali di linea di 1-forme

Una 1-forma è l'oggetto che integriamo lungo una curva.

::: definition def:df-line-integral-form (Integrale di una 1-forma lungo una curva)
Sia $\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$ una 1-forma continua su $U$, e sia $\boldsymbol{\gamma} \colon [a, b] \to U$ una curva liscia a tratti. L'integrale di $\omega$ lungo $\boldsymbol{\gamma}$ è
$$ \int_{\boldsymbol{\gamma}} \omega = \int_a^b \omega(\boldsymbol{\gamma}(t))\big( \boldsymbol{\gamma}'(t) \big) \, dt = \int_a^b \sum_{i=1}^{n} a_i(\boldsymbol{\gamma}(t)) \, \gamma_i'(t) \, dt , $$ {#eq:df-line-integral}
con la somma sui tratti lisci come nella @def:line-integral-vector.
:::

::: lean def:df-line-integral-form
:::

Confrontiamo l'@eq:df-line-integral con l'@eq:li-vector. Se $\mathbf{F} = (a_1, \dots, a_n)$, allora $\int_{\boldsymbol{\gamma}} \omega = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$. Quindi la notazione $\int P \, dx + Q \, dy$ del Capitolo 12 era l'integrale di una 1-forma, e ogni campo vettoriale $\mathbf{F}$ dà la 1-forma $F_1 \, dx_1 + \dots + F_n \, dx_n$, la forma di lavoro di $\mathbf{F}$. Il teorema del gradiente ora si scrive
$$ \int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:df-gradient-theorem}
Se campi e 1-forme contengono gli stessi numeri, perché avere entrambi? Un campo è ciò che disegniamo come frecce, e una forma è ciò che integriamo. I due si comportano in modo diverso quando cambiamo le coordinate: i coefficienti di una forma cambiano secondo le righe della matrice jacobiana, come fa $dx_i$ nella @sec:df-pullback. Il prodotto scalare di $\mathbb{R}^n$ trasforma l'uno nell'altra, ma una forma non ha bisogno di un prodotto scalare.

::: example ex:df-one-form (Una 1-forma e il suo integrale)
Sia $\omega = y \, dx + x \, dy$ su $\mathbb{R}^2$. Nel punto $(1, 2)$ e sul vettore $\mathbf{v} = (3, -1)$ dà $2 \cdot 3 + 1 \cdot (-1) = 5$. Lungo $\boldsymbol{\gamma}(t) = (t, t^2)$ con $0 \le t \le 1$ si ha $\boldsymbol{\gamma}'(t) = (1, 2t)$, e
$$ \int_{\boldsymbol{\gamma}} \omega = \int_0^1 \big( t^2 \cdot 1 + t \cdot 2t \big) \, dt = 1 . $$
Qui $\omega = d(xy)$, e il teorema del gradiente dà lo stesso numero: $xy$ vale 1 in $(1, 1)$ e 0 in $(0, 0)$. La forma $\eta = -y \, dx + x \, dy$ non è il differenziale di una funzione: il suo integrale lungo la circonferenza unitaria $(\cos t, \sin t)$, $0 \le t \le 2\pi$, è $\int_0^{2\pi} (\sin^2 t + \cos^2 t) \, dt = 2\pi$, e non 0.
:::

::: check chk:df-one-forms
1. Calcola il valore di $\omega = x \, dy - y \, dx$ nel punto $(1, 1)$ sul vettore $(2, 3)$.
2. Calcola $df$ per $f(x, y, z) = x e^{yz}$.
3. Calcola $\int_{\boldsymbol{\gamma}} z \, dx + x \, dy + y \, dz$ lungo l'elica $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$, $0 \le t \le 2\pi$.
:::
