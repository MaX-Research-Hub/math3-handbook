---
title: Le equazioni di Cauchy-Riemann
source: content/N5-complex-analysis/01-holomorphic/06-hol-cauchy-riemann.md
source_hash: "4fc943f9"
translator: agent
reviewed_by: ""
---

Una funzione $f \colon U \to \mathbb{C}$ su un insieme aperto $U \subseteq \mathbb{C}$ è anche un'applicazione da un sottoinsieme di $\mathbb{R}^2$ a $\mathbb{R}^2$. Scriviamo $f = u + iv$ con funzioni reali $u = \operatorname{Re} f$ e $v = \operatorname{Im} f$ di $(x, y)$, dove $z = x + iy$. N2 dà a questa applicazione una [[total-derivative|derivata totale]] (@def:total-derivative), un'applicazione lineare di $\mathbb{R}^2$ con la [[jacobian-matrix|matrice jacobiana]]
$$ J = \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} . $$
Questa sezione stabilisce quali derivate reali sono derivate complesse.

## Le equazioni

Per la @sec:hol-polar, la moltiplicazione per $c = p + iq$ è l'applicazione lineare di $\mathbb{R}^2$ con la matrice dell'@eq:hol-rotation-matrix, che ha elementi uguali sulla diagonale e opposti fuori da essa. Un'applicazione lineare $\mathbb{R}^2 \to \mathbb{R}^2$ è una moltiplicazione per un numero complesso esattamente quando la sua matrice ha questa forma.

::: theorem thm:hol-cauchy-riemann (Le equazioni di Cauchy-Riemann)
Sia $f = u + iv$ sull'aperto $U$, e sia $a \in U$. Allora $f$ è derivabile in senso complesso in $a$ esattamente quando $f$ ha una derivata totale in $a$ e le sue derivate parziali in $a$ soddisfano
$$ u_x = v_y, \qquad u_y = -v_x . $$ {#eq:hol-cauchy-riemann}
In tal caso $f'(a) = u_x + i v_x = v_y - i u_y$, e il determinante jacobiano in $a$ è $|f'(a)|^2$.
:::

::: proof
Identifica $h = s + it$ con il vettore $(s, t)$. Supponi che $f'(a) = c = p + iq$ esista. Per la @prop:hol-linear-approximation, $f(a + h) = f(a) + ch + o(|h|)$, e $h \mapsto ch$ è lineare. Quindi $f$ ha derivata totale $h \mapsto ch$ in $a$, con la matrice dell'@eq:hol-rotation-matrix. Per il @thm:jacobian-represents-derivative i suoi elementi sono le derivate parziali: $u_x = p = v_y$ e $v_x = q = -u_y$.

Viceversa, supponi che la derivata totale esista e che valga l'@eq:hol-cauchy-riemann. Poni $p = u_x(a)$ e $q = v_x(a)$. Allora la matrice jacobiana è $\begin{pmatrix} p & -q \\ q & p \end{pmatrix}$, quindi la derivata totale è $h \mapsto ch$ con $c = p + iq$. Per la definizione di derivata totale, $|f(a + h) - f(a) - ch| / |h| \to 0$, che è l'@eq:hol-linear-approximation. Il determinante è $p^2 + q^2 = |c|^2$.
:::

::: lean thm:hol-cauchy-riemann
:::

Le equazioni @eq:hol-cauchy-riemann sono le **equazioni di Cauchy-Riemann**. Dicono che la derivata reale è una rotazione e un ingrandimento. La @fig:hol-small-square mostra che cosa significa per un quadratino vicino a un punto $z_0$: la sua immagine tramite $z^2$ è vicina a un quadrato ruotato di un argomento pari a $f'(z_0)$ e dilatato di $|f'(z_0)|$.

::: figure fig:hol-small-square {fig=n5-hol-small-square width=0.8}
(a) Il quadrato con vertici $z_0 = 1 + 0.5i$, $z_0 + h$, $z_0 + h + ih$ e $z_0 + ih$, dove $h = 0.3$. (b) La sua immagine tramite $f(z) = z^2$, e tratteggiata l'immagine tramite $z \mapsto f(z_0) + f'(z_0)(z - z_0)$. Qui $f'(z_0) = 2 + i$, con modulo $\sqrt 5 = 2.236$ e argomento principale $\arctan \tfrac12 = 0.464$. Le due immagini differiscono di $(z - z_0)^2$, al più $2h^2 = 0.18$ nei vertici.
:::

Le equazioni in un punto non danno una derivata complessa: il @thm:hol-cauchy-riemann richiede inoltre una derivata totale. La funzione $f(z) = \sqrt{|xy|}$ soddisfa l'@eq:hol-cauchy-riemann in $0$, poiché tutte e quattro le derivate parziali vi si annullano, ma non è derivabile in senso complesso in $0$ (@exr:hol-where-differentiable). Con derivate parziali continue la derivata totale c'è sempre, per N2.

::: theorem thm:hol-cr-sufficient (Derivate parziali continue e le equazioni)
Sia $f = u + iv$ sull'aperto $U$. Supponi che $u_x$, $u_y$, $v_x$ e $v_y$ esistano e siano continue su $U$, e che valga l'@eq:hol-cauchy-riemann in ogni punto di $U$. Allora $f$ è derivabile in senso complesso in ogni punto di $U$, e $f' = u_x + i v_x$ è continua.
:::

::: proof
Un'applicazione con derivate parziali continue ha derivata totale in ogni punto (@thm:c1-implies-differentiable). Applica il @thm:hol-cauchy-riemann in ogni punto.
:::

::: lean thm:hol-cr-sufficient
:::

::: example ex:hol-exponential-cr (Una funzione che il Capitolo 2 chiama esponenziale)
Sia $f(x + iy) = e^x \cos y + i e^x \sin y$. Allora $u_x = e^x \cos y = v_y$ e $u_y = -e^x \sin y = -v_x$, e le derivate parziali sono continue. Per il @thm:hol-cr-sufficient, $f$ è derivabile in senso complesso su $\mathbb{C}$ con $f' = u_x + i v_x = f$. Le uniche funzioni reali con $g' = g$ sono i multipli di $e^x$, e questa $f$ è una funzione complessa con la stessa proprietà e $f(0) = 1$.
:::

## Le derivate di Wirtinger

Le equazioni assumono una forma breve nelle variabili $z = x + iy$ e $\bar z = x - iy$. Poiché $x = (z + \bar z)/2$ e $y = (z - \bar z)/2i$, la regola della catena suggerisce i seguenti operatori.

::: definition def:hol-wirtinger (Derivate di Wirtinger)
Per una funzione $f$ con derivate parziali $f_x$ e $f_y$, le **derivate di Wirtinger** sono
$$ \frac{\partial f}{\partial z} = \frac12 \Big( \frac{\partial f}{\partial x} - i \frac{\partial f}{\partial y} \Big), \qquad \frac{\partial f}{\partial \bar z} = \frac12 \Big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \Big) . $$ {#eq:hol-wirtinger}
:::

::: lean def:hol-wirtinger
:::

Per $f = u + iv$ la parte reale di $2\,\partial f / \partial \bar z$ è $u_x - v_y$ e la sua parte immaginaria è $u_y + v_x$. Quindi le equazioni di Cauchy-Riemann sono la singola equazione complessa
$$ \frac{\partial f}{\partial \bar z} = 0 , $$
e allora $\partial f / \partial z = u_x + i v_x = f'$. Gli operatori sono lineari e soddisfano la regola del prodotto. Danno $\partial z / \partial z = 1$, $\partial \bar z / \partial z = 0$, $\partial z / \partial \bar z = 0$ e $\partial \bar z / \partial \bar z = 1$. Quindi per un polinomio in $z$ e $\bar z$ possiamo derivare come se $z$ e $\bar z$ fossero variabili indipendenti. Per esempio $|z|^2 = z \bar z$ ha $\partial |z|^2 / \partial \bar z = z$, che si annulla solo in $0$. Per una funzione con derivate parziali seconde continue, $\frac{\partial}{\partial z} \frac{\partial}{\partial \bar z} = \frac14 \big( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \big)$, quindi il [[laplacian|laplaciano]] di N2 è $4 \partial^2 / \partial z \partial \bar z$.

::: check chk:hol-cauchy-riemann
1. Verifica le equazioni di Cauchy-Riemann per $z^3$ calcolando $u$ e $v$.
2. Trova tutti i numeri reali $a, b$ per cui $x^2 + a y^2 + i b xy$ soddisfa le equazioni su $\mathbb{C}$.
3. Calcola $\partial / \partial \bar z$ di $z^2 \bar z$, e trova dove questa funzione è derivabile in senso complesso.
:::
