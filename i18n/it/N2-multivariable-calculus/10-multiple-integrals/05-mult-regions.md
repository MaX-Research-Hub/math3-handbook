---
title: Regioni tra grafici
source: content/N2-multivariable-calculus/10-multiple-integrals/05-mult-regions.md
source_hash: "ee0fa6ed"
translator: agent
reviewed_by: ""
---

La maggior parte delle regioni del piano che incontriamo nella pratica è compresa tra due grafici. La @fig:mult-region-type-1 mostra una regione $D$ limitata inferiormente dal grafico di $g$ e superiormente dal grafico di $h$, su un intervallo $[a, b]$. Sopra un punto $x$, i punti di $D$ formano il segmento da $(x, g(x))$ a $(x, h(x))$.

::: figure fig:mult-region-type-1 {fig=n2-region-type-1 width=0.45}
Una regione del primo tipo, $D = \{(x, y) : a \le x \le b, \ g(x) \le y \le h(x)\}$. Per un $x$ fissato, l'integrale interno è esteso al segmento da $g(x)$ a $h(x)$.
:::

::: definition def:mult-region-types (Regioni dei due tipi)
Siano $g, h \colon [a, b] \to \mathbb{R}$ continue con $g \le h$. L'insieme
$$ D = \{ (x, y) : a \le x \le b, \ g(x) \le y \le h(x) \} $$
è una regione del primo tipo. Siano $p, q \colon [c, d] \to \mathbb{R}$ continue con $p \le q$. L'insieme
$$ D = \{ (x, y) : c \le y \le d, \ p(y) \le x \le q(y) \} $$
è una regione del secondo tipo.
:::

::: lean def:mult-region-types
:::

Il bordo di una regione del primo tipo è formato dai due grafici e al più da due segmenti verticali. Questi hanno contenuto nullo per la @prop:content-zero-graph, quindi la regione è di Jordan misurabile e ogni funzione continua su di essa è integrabile per la @prop:mult-continuous-region. Lo stesso vale per il secondo tipo, mostrato nella @fig:mult-region-type-2.

::: figure fig:mult-region-type-2 {fig=n2-region-type-2 width=0.45}
Una regione del secondo tipo, $D = \{(x, y) : c \le y \le d, \ p(y) \le x \le q(y)\}$. Per un $y$ fissato, l'integrale interno è esteso al segmento da $p(y)$ a $q(y)$.
:::

::: theorem thm:fubini-region (Teorema di Fubini per regioni tra grafici)
Sia $f$ continua su una regione $D$ del primo tipo. Allora
$$ \iint_D f \, dA = \int_a^b \Big( \int_{g(x)}^{h(x)} f(x, y) \, dy \Big) dx . $$ {#eq:mult-fubini-type-1}
Se $D$ è del secondo tipo, allora $\iint_D f \, dA = \int_c^d \int_{p(y)}^{q(y)} f(x, y) \, dx \, dy$.
:::

::: proof
Scegliamo $c$ e $d$ con $c \le g$ e $h \le d$ su $[a, b]$; esistono perché $g$ e $h$ sono limitate. Allora $D$ è contenuta nella scatola $Q = [a, b] \times [c, d]$. La funzione $f_D$ della @def:integral-over-region è integrabile su $Q$. Fissiamo un $x$ in $[a, b]$. La funzione $y \mapsto f_D(x, y)$ coincide con $f(x, y)$ su $[g(x), h(x)]$ e vale 0 altrove su $[c, d]$. È limitata e continua tranne forse nei due punti $g(x)$ e $h(x)$, quindi è integrabile per il @thm:mult-integrable-content-zero, con
$$ \int_c^d f_D(x, y) \, dy = \int_{g(x)}^{h(x)} f(x, y) \, dy . $$
Quindi le ipotesi del @thm:fubini-box valgono per $f_D$ con $A = [a, b]$ e $B = [c, d]$, e l'@eq:mult-fubini-type-1 segue. Il secondo tipo è identico con $x$ e $y$ scambiati.
:::

::: lean thm:fubini-region
:::

Per $f = 1$ il teorema dà l'area $v(D) = \int_a^b \big( h(x) - g(x) \big) dx$, la formula di N1 per l'area tra due grafici.

::: example ex:mult-region (Una regione di entrambi i tipi)
Sia $D$ la regione compresa tra la retta $y = x$ e la parabola $y = x^2$ per $0 \le x \le 1$. È del primo tipo con $g(x) = x^2$ e $h(x) = x$, e
$$ \iint_D xy \, dA = \int_0^1 x \Big( \int_{x^2}^{x} y \, dy \Big) dx = \int_0^1 x \, \frac{x^2 - x^4}{2} \, dx = \frac12 \Big( \frac14 - \frac16 \Big) = \frac{1}{24} . $$
È anche del secondo tipo: per $0 \le y \le 1$ i punti di $D$ soddisfano $y \le x \le \sqrt{y}$. In questo ordine
$$ \iint_D xy \, dA = \int_0^1 y \Big( \int_y^{\sqrt y} x \, dx \Big) dy = \int_0^1 y \, \frac{y - y^2}{2} \, dy = \frac12 \Big( \frac13 - \frac14 \Big) = \frac{1}{24} . $$
:::

## L'ordine di integrazione

Una regione di entrambi i tipi può essere descritta in due ordini, e il @thm:fubini-region dà due integrali iterati con lo stesso valore. Quando un ordine porta a un integrale che non sappiamo calcolare, l'altro ordine può essere d'aiuto. Per cambiare ordine, si disegna prima la regione e poi si leggono gli estremi nell'altro verso, come nella @fig:mult-order-swap.

::: figure fig:mult-order-swap {fig=n2-order-swap width=0.8}
Il triangolo $T = \{(x, y) : 0 \le x \le y \le 1\}$ letto in due ordini. (a) Per un $x$ fissato in $[0, 1]$, $y$ varia da $x$ a 1. (b) Per un $y$ fissato in $[0, 1]$, $x$ varia da 0 a $y$.
:::

::: example ex:mult-order-swap (Un integrale che richiede l'altro ordine)
Calcoliamo $I = \int_0^1 \int_x^1 e^{y^2} \, dy \, dx$. L'integrale interno non ha primitiva in termini di funzioni elementari, quindi questo ordine è inutilizzabile. Gli estremi dicono $0 \le x \le 1$ e $x \le y \le 1$, quindi la regione è il triangolo $T$ della @fig:mult-order-swap. Letto nell'altro ordine, $T$ è dato da $0 \le y \le 1$ e $0 \le x \le y$. Dunque
$$ I = \int_0^1 \Big( \int_0^y e^{y^2} \, dx \Big) dy = \int_0^1 y e^{y^2} \, dy = \Big[ \tfrac12 e^{y^2} \Big]_0^1 = \frac{e - 1}{2} \approx 0.859 . $$
:::

::: pitfall pit:mult-order-bounds
Quando cambi l'ordine, i nuovi estremi non si ottengono dai vecchi con una formula. Gli estremi esterni devono essere costanti e quelli interni possono dipendere solo dalla variabile esterna. Nell'@ex:mult-order-swap, la scrittura sbagliata $\int_x^1 \int_0^1 e^{y^2} \, dx \, dy$ ha la variabile esterna $x$ in un estremo dell'integrale esterno, il che non ha senso.
:::

## Integrali tripli

In $\mathbb{R}^3$ la stessa dimostrazione porta a un teorema per solidi compresi tra due grafici su una regione del piano. Sia $D$ una regione del piano del primo o del secondo tipo e siano $\varphi \le \psi$ continue su $D$. Sia
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} . $$
Allora per ogni $f$ continua su $E$,
$$ \iiint_E f \, dV = \iint_D \Big( \int_{\varphi(x, y)}^{\psi(x, y)} f(x, y, z) \, dz \Big) dA . $$ {#eq:mult-fubini-solid}
La dimostrazione è quella del @thm:fubini-region, con $\mathbf{x} = (x, y)$. Serve un punto nuovo: i grafici di $\varphi$ e $\psi$ su $D$ hanno contenuto nullo. Per vederlo, copriamo $D$ con un rettangolo suddiviso in quadratini $S$. La funzione $\varphi$ è uniformemente continua sul compatto $D$. Quindi quando i quadratini sono piccoli, $\varphi$ varia di meno di $\varepsilon$ su ogni $S \cap D$, e la parte del suo grafico sopra $S$ è contenuta in una scatola di volume $\varepsilon \, v(S)$. Per $f = 1$ ciò dà $v(E) = \iint_D (\psi - \varphi) \, dA$. Quindi il volume del solido sotto il grafico di $f \ge 0$ su $D$ è $\iint_D f \, dA$, come diceva la figura della prima sezione.

Possiamo anche tagliare un solido in fette orizzontali. Sia $E$ compresa tra le quote $c$ e $d$ e sia $E_z$ la sua fetta alla quota $z$, una regione del piano. Applichiamo il @thm:fubini-box a $1_E$ con la variabile esterna $z$ e le variabili interne $(x, y)$: se ogni fetta $E_z$ è di Jordan misurabile con area $a(z)$, e $E$ è di Jordan misurabile, allora
$$ v(E) = \int_c^d a(z) \, dz . $$ {#eq:mult-slices}
Questo è il principio di Cavalieri: due solidi le cui fette a ogni quota hanno la stessa area hanno lo stesso volume.

::: example ex:mult-tetrahedron (Il volume di un tetraedro)
Siano $a, b, c > 0$ e sia $E$ il tetraedro dei punti con $x, y, z \ge 0$ e $x/a + y/b + z/c \le 1$, mostrato nella @fig:mult-tetrahedron-volume. La sua fetta alla quota $z$, per $0 \le z \le c$, è il triangolo $x, y \ge 0$, $x/a + y/b \le 1 - z/c$, con cateti $a(1 - z/c)$ e $b(1 - z/c)$. La sua area è $a(z) = \frac{ab}{2} (1 - z/c)^2$ e per l'@eq:mult-slices
$$ v(E) = \frac{ab}{2} \int_0^c \Big( 1 - \frac{z}{c} \Big)^2 dz = \frac{ab}{2} \cdot \frac{c}{3} = \frac{abc}{6} . $$
Si ottiene lo stesso dall'@eq:mult-fubini-solid con $D$ il triangolo $x, y \ge 0$, $x/a + y/b \le 1$, $\varphi = 0$ e $\psi = c(1 - x/a - y/b)$. Il volume è un sesto del volume della scatola di lati $a$, $b$ e $c$.
:::

::: figure fig:mult-tetrahedron-volume {fig=n2-tetrahedron-volume width=0.5}
Il tetraedro $x/a + y/b + z/c \le 1$ nel primo ottante, con $a = 2$, $b = 1.5$, $c = 1.2$, e la sua fetta alla quota $z = 0.5$. La fetta è una copia della faccia inferiore ridotta del fattore $1 - z/c$, quindi la sua area è $\frac{ab}{2}(1 - z/c)^2$. Il volume è $abc/6 = 0.6$.
:::

::: check chk:mult-regions
1. Calcola l'area della regione compresa tra $y = x$ e $y = x^2$ con il @thm:fubini-region, in entrambi gli ordini.
2. Cambia l'ordine di integrazione in $\int_0^1 \int_y^1 \sin(x^2) \, dx \, dy$ e calcolalo.
:::
