---
title: Forme di tipo (1, 0) e (0, 1)
source: content/G6-riemann-surfaces/03-forms-on-surfaces/02-sdf-forms.md
source_hash: "1b2299e7"
translator: agent
reviewed_by: ""
---

Una superficie di Riemann è una superficie liscia, quindi possiede le forme differenziali di G4. La struttura complessa scompone ogni forma complessa di grado $1$ in due parti, una che si comporta come $dz$ e una che si comporta come $d\bar{z}$. La derivata esterna si scompone nello stesso modo.

## Forme complesse

Sia $X$ una superficie di Riemann. Per la @prop:rsurf-orientable è una superficie liscia orientabile, su cui ogni carta complessa $z = x + i y$ è positiva. Una forma complessa di grado $k$ su $X$ è una somma $\omega = \alpha + i \beta$ di due forme $\alpha$ e $\beta$ di grado $k$ nel senso della @def:dfm-k-form. Per $k = 1$ il suo valore $\omega_p$ in un punto è un'applicazione $\mathbb{R}$-lineare $T_p X \to \mathbb{C}$, una combinazione di [[cotangent-space|covettori]] a coefficienti complessi (@def:tgt-cotangent-space). Il prodotto esterno, la derivata esterna (@def:dfm-exterior-derivative), i pullback e gli integrali si estendono per $\mathbb{C}$-linearità, e $\bar{\omega} = \alpha - i \beta$. In questo capitolo le forme sono lisce e complesse, salvo diversa indicazione.

In una carta $z = x + i y$ poni $dz = dx + i \, dy$ e $d\bar{z} = dx - i \, dy$. Allora $dx = \frac{1}{2} (dz + d\bar{z})$ e $dy = \frac{1}{2i} (dz - d\bar{z})$. Quindi ogni forma di grado $1$ è, sul dominio della carta,
$$ P \, dx + Q \, dy = \tfrac{1}{2} (P - i Q) \, dz + \tfrac{1}{2} (P + i Q) \, d\bar{z} . $$ {#eq:sdf-type-split}
Per le forme di grado $2$, $dx \wedge dx = 0 = dy \wedge dy$ dà
$$ dz \wedge d\bar{z} = -2 i \, dx \wedge dy , \qquad dx \wedge dy = \tfrac{i}{2} \, dz \wedge d\bar{z} . $$ {#eq:sdf-area}

Sia $w$ un'altra carta. Sull'intersezione $w$ è una funzione olomorfa di $z$, con derivata $w' = dw/dz$, e le equazioni di Cauchy-Riemann danno
$$ dw = w' \, dz , \qquad d\bar{w} = \overline{w'} \, d\bar{z} , \qquad dw \wedge d\bar{w} = |w'|^2 \, dz \wedge d\bar{z} . $$ {#eq:sdf-chart-change}
Quindi un multiplo di $dz$ è un multiplo di $dw$, e un multiplo di $d\bar{z}$ è un multiplo di $d\bar{w}$.

::: definition def:sdf-type (Tipo di una forma di grado 1) {lean="none: Mathlib has no differential forms on a manifold, so it has no forms of type (1, 0) and (0, 1)"}
Una forma $\omega$ di grado $1$ su $X$ è una **forma di tipo (1, 0)** se in ogni carta è $f \, dz$ con una funzione liscia $f$. È una **forma di tipo (0, 1)** se in ogni carta è $f \, d\bar{z}$. Diciamo anche che $\omega$ ha tipo $(1, 0)$ oppure $(0, 1)$. Per l'@eq:sdf-chart-change basta controllare le carte di un solo atlante.
:::

Per l'@eq:sdf-type-split ogni forma di grado $1$ è $\omega = \omega^{1,0} + \omega^{0,1}$ con parti dei due tipi. Le parti sono uniche, poiché $dz$ e $d\bar{z}$ sono linearmente indipendenti su $\mathbb{C}$ in ogni punto. Quindi non dipendono dalla carta. Se $\omega$ ha tipo $(1, 0)$, allora $\bar{\omega}$ ha tipo $(0, 1)$. Se $\omega$ e $\eta$ hanno lo stesso tipo, allora $\omega \wedge \eta = 0$, poiché $dz \wedge dz = 0$.

I tipi si possono leggere senza carta. In una carta, il vettore tangente $a \, \partial_x + b \, \partial_y$ corrisponde al numero complesso $a + i b$, e per l'@eq:sdf-chart-change la moltiplicazione per $i$ non dipende dalla carta. Indicala con $J \colon T_p X \to T_p X$, quindi $J \partial_x = \partial_y$ e $J \partial_y = -\partial_x$. Allora $dz(J v) = i \, dz(v)$ e $d\bar{z}(J v) = - i \, d\bar{z}(v)$. Quindi $\omega$ ha tipo $(1, 0)$ quando ogni $\omega_p$ è $\mathbb{C}$-lineare, e tipo $(0, 1)$ quando ogni $\omega_p$ è antilineare (@fig:sdf-type).

::: figure fig:sdf-type {fig=g6-sdf-type width=0.95}
Il covettore reale $\alpha = 1.2 \, dx + 0.8 \, dy$ e le sue due parti, come applicazioni dalla circonferenza unitaria dei vettori tangenti $v = e^{it}$ a $\mathbb{C}$. (a) $\alpha^{1,0}(v) = a e^{it}$ con $a = 0.6 - 0.4 i$ ruota con $v$. (b) $\alpha^{0,1}(v) = \bar{a} e^{-it}$ ruota in senso opposto a $v$. (c) La loro somma $\alpha(v) = 2 \operatorname{Re}(a e^{it})$ resta sull'asse reale, tra $-2|a|$ e $2|a|$. I punti sono i valori in $t = 0$, $\pi/4$ e $\pi/2$.
:::

## Gli operatori ∂ e ∂̄

Sia $f$ una funzione liscia su $X$. Le due parti di $df$ sono, in una carta, date dalle [[wirtinger-derivatives|derivate di Wirtinger]] (@def:hol-wirtinger): con $P = f_x$ e $Q = f_y$, l'@eq:sdf-type-split diventa
$$ df = \frac{\partial f}{\partial z} \, dz + \frac{\partial f}{\partial \bar{z}} \, d\bar{z} . $$ {#eq:sdf-df-split}

::: definition def:sdf-dolbeault (Gli operatori $\partial$ e $\bar{\partial}$) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
Per una funzione $f$ su $X$, $\partial f$ è la parte di tipo $(1, 0)$ di $df$, e $\bar{\partial} f$ è la parte di tipo $(0, 1)$. Per una forma $\omega$ di grado $1$, poni
$$ \partial \omega = d(\omega^{0,1}) , \qquad \bar{\partial} \omega = d(\omega^{1,0}) . $$ {#eq:sdf-dolbeault}
L'operatore $\bar{\partial}$ è l'**operatore di Dolbeault** di $X$.
:::

Quindi $d = \partial + \bar{\partial}$ sulle funzioni e sulle forme di grado $1$. In una carta, sia $\omega = f \, dz + g \, d\bar{z}$ e scrivi $f_{\bar{z}} = \partial f/\partial \bar{z}$, $g_z = \partial g/\partial z$. Allora $\bar{\partial} \omega = df \wedge dz = f_{\bar{z}} \, d\bar{z} \wedge dz$ e $\partial \omega = dg \wedge d\bar{z} = g_z \, dz \wedge d\bar{z}$. Per definizione $\partial \partial f = d((\partial f)^{0,1}) = 0$, e nello stesso modo $\bar{\partial} \bar{\partial} f = 0$. Poiché $d(df) = 0$ (@thm:dfm-dd-zero), segue che $\partial \bar{\partial} f = - \bar{\partial} \partial f$. In una carta
$$ \partial \bar{\partial} f = \frac{\partial^2 f}{\partial z \, \partial \bar{z}} \, dz \wedge d\bar{z} = - \frac{i}{2} \Big( \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2} \Big) \, dx \wedge dy , $$ {#eq:sdf-laplace}
perché $4 \, \partial^2 f/\partial z \, \partial \bar{z}$ è il laplaciano $\Delta f = f_{xx} + f_{yy}$. La funzione $\Delta f$ dipende dalla carta, ma la forma $\partial \bar{\partial} f$ no. Quindi si può parlare di funzioni armoniche su una superficie di Riemann.

::: proposition prop:sdf-holomorphic-dbar (Funzioni olomorfe) {lean="none: the statement uses the Dolbeault operators on forms on a surface, which Mathlib does not have"}
Sia $f$ una funzione liscia su una superficie di Riemann $X$. Allora $f$ è olomorfa se e solo se $\bar{\partial} f = 0$, e in tal caso $df = \partial f$.
:::

::: proof
Per l'@eq:sdf-df-split, $\bar{\partial} f = 0$ se e solo se $\partial f/\partial \bar{z} = 0$ in ogni carta. Per una $f$ liscia, questa è la coppia di equazioni di Cauchy-Riemann, quindi dice che $f$ è olomorfa in ogni carta (@thm:hol-cauchy-riemann). Allora $df = \partial f + \bar{\partial} f = \partial f$.
:::

Un'applicazione olomorfa $F \colon X \to Y$ rispetta tutto questo. In carte $w = F(z)$, quindi $F^* dw = F'(z) \, dz$ e $F^* d\bar{w} = \overline{F'(z)} \, d\bar{z}$. Quindi $F^*$ conserva i tipi, e poiché $F^* d = d F^*$ (@thm:dfm-pullback-d), anche $F^* \partial = \partial F^*$ e $F^* \bar{\partial} = \bar{\partial} F^*$.

::: check chk:sdf-forms
1. Scomponi $dx$ e $x \, dx + y \, dy$ nelle loro parti di tipo $(1, 0)$ e $(0, 1)$ su $\mathbb{C}$.
2. Calcola $\bar{\partial} f$ e $\partial \bar{\partial} f$ per $f = |z|^2$.
3. Sia $f$ liscia con $\partial f = 0$. Dimostra che $\bar{f}$ è olomorfa.
:::
