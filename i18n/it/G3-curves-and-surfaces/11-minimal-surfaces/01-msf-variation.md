---
title: La prima variazione dell'area
source: content/G3-curves-and-surfaces/11-minimal-surfaces/01-msf-variation.md
source_hash: "d6d1b8f2"
translator: agent
reviewed_by: ""
---

Una lamina di sapone su un telaio di filo si contrae finché la sua area non può più diminuire. Questa sezione calcola come varia l'area di un pezzo di superficie quando il pezzo si muove lungo la normale. La risposta contiene la curvatura media e mostra che una superficie è critica per l'area esattamente quando $H = 0$.

## Variazioni normali

Sia $\mathbf{x} \colon U \to S$ una parametrizzazione di una superficie regolare con normale unitaria $N = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$. Spostiamo i punti di una regione $\mathbf{x}(D)$ lungo $N$ di una quantità che dipende dal punto.

::: definition def:msf-normal-variation (Variazione normale)
Sia $D \subseteq U$ un insieme aperto limitato la cui chiusura $\overline D$ sta in $U$, e sia $\varphi \colon U \to \mathbb{R}$ una funzione liscia. La **variazione normale** di $\mathbf{x}(\overline D)$ per $\varphi$ è la famiglia di applicazioni
$$ \mathbf{x}^t(u, v) = \mathbf{x}(u, v) + t \, \varphi(u, v) \, N(u, v) , \qquad (u, v) \in \overline D , \quad t \in (-\varepsilon, \varepsilon) . $$ {#eq:msf-variation}
La sua funzione area è
$$ A(t) = \iint_D \lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert \, du \, dv . $$
:::

::: lean def:msf-normal-variation
:::

Per $t = 0$ l'applicazione $\mathbf{x}^0$ è $\mathbf{x}$, e $A(0)$ è l'area di $\mathbf{x}(D)$ secondo la @def:ffm-area. Se $\varphi = 0$ vicino al bordo di $D$, allora tutte le applicazioni $\mathbf{x}^t$ hanno la stessa curva di bordo, come per una lamina di sapone su un telaio fisso. Una variazione di questo tipo è nella @fig:msf-variation.

::: figure fig:msf-variation {fig=g3-msf-variation width=0.75}
Un pezzo di superficie (grigio) e la superficie $\mathbf{x}^t$ di una variazione normale, disegnata come una griglia di curve, per una funzione $\varphi$ che vale $0$ sul bordo di $D$. Ogni punto si muove lungo la normale $N$ della quantità $t\varphi$. Le frecce mostrano $t\varphi N$ in alcuni punti.
:::

## La derivata dell'area

La superficie è una [[regular-surface|superficie regolare]], e la sua curvatura media $H$ si ricava dai coefficienti della prima e della seconda forma fondamentale per il @thm:gcv-formulas:
$$ H = \frac{eG - 2fF + gE}{2(EG - F^2)} , \qquad e = -\langle \mathbf{x}_u, N_u \rangle , \quad f = -\langle \mathbf{x}_u, N_v \rangle = -\langle \mathbf{x}_v, N_u \rangle , \quad g = -\langle \mathbf{x}_v, N_v \rangle . $$ {#eq:msf-mean}
Le formule per $e$, $f$, $g$ sono quelle del @lem:gmap-second-form-coefficients.

::: theorem thm:msf-first-variation (La prima variazione dell'area)
Sia $\mathbf{x}^t$ la variazione normale di $\mathbf{x}(\overline D)$ per $\varphi$. Allora $A(t)$ è definita per $\lvert t \rvert$ piccolo, e
$$ A'(0) = -2 \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv . $$ {#eq:msf-first-variation}
:::

::: proof
**Passo 1: i coefficienti di $\mathbf{x}^t$.** Le derivate parziali sono
$$ \mathbf{x}^t_u = \mathbf{x}_u + t\varphi N_u + t\varphi_u N , \qquad \mathbf{x}^t_v = \mathbf{x}_v + t\varphi N_v + t\varphi_v N . $$
Poiché $\langle \mathbf{x}_u, N \rangle = \langle \mathbf{x}_v, N \rangle = 0$, i termini del primo ordine in $t$ dei prodotti scalari sono $2t\varphi\langle \mathbf{x}_u, N_u \rangle$ e simili. Con l'@eq:msf-mean otteniamo
$$ E^t = E - 2t\varphi e + t^2 R_1 , \qquad F^t = F - 2t\varphi f + t^2 R_2 , \qquad G^t = G - 2t\varphi g + t^2 R_3 , $$
dove $R_1$, $R_2$, $R_3$ sono polinomi in $t$ i cui coefficienti sono funzioni continue su $\overline D$.

**Passo 2: l'elemento d'area.** Moltiplichiamo e usiamo la formula per $H$:
$$ E^t G^t - (F^t)^2 = EG - F^2 - 2t\varphi(eG - 2fF + gE) + t^2 R = (EG - F^2)(1 - 4t\varphi H) + t^2 R . $$
Qui $R$ è di nuovo un polinomio in $t$ a coefficienti continui. L'insieme $\overline D$ è compatto, quindi su di esso $EG - F^2 \ge m > 0$, e $\lvert \varphi H \rvert$ e i coefficienti di $R$ sono limitati. Quindi esistono $\varepsilon > 0$ e $C$ tali che
$$ \frac{E^t G^t - (F^t)^2}{EG - F^2} = 1 + s , \qquad s = -4t\varphi H + t^2 \frac{R}{EG - F^2} , \qquad \lvert s \rvert \le C\lvert t \rvert \le \tfrac12 $$
per $\lvert t \rvert < \varepsilon$. In particolare $\mathbf{x}^t$ è regolare su $\overline D$ per questi valori di $t$.

**Passo 3: la derivata.** Per $\lvert s \rvert \le \frac12$ vale $\lvert \sqrt{1 + s} - 1 - s/2 \rvert \le s^2/2$, per il @thm:taylor-lagrange. Con $\lVert \mathbf{x}^t_u \times \mathbf{x}^t_v \rVert = \sqrt{E^t G^t - (F^t)^2}$ dell'@eq:ffm-gram otteniamo
$$ \Big\lvert A(t) - A(0) + 2t \iint_D H \varphi \sqrt{EG - F^2} \, du \, dv \Big\rvert \le C' t^2 $$
con una costante $C'$. Dividiamo per $t$ e facciamo tendere $t$ a $0$.
:::

::: lean thm:msf-first-variation
:::

::: example ex:msf-sphere-variation (Una sfera che cresce)
Sulla sfera di raggio $r$ centrata nell'origine, prendiamo la normale esterna $N = \mathbf{x}/r$ e $\varphi = 1$. Allora $N_u = \mathbf{x}_u / r$, quindi $e = -E/r$, $f = -F/r$, $g = -G/r$, e $H = -1/r$. La variazione $\mathbf{x}^t = (1 + t/r)\mathbf{x}$ è la sfera di raggio $r + t$. La formula dà $A'(0) = -2 \cdot (-1/r) \cdot 4\pi r^2 = 8\pi r$, che è la derivata di $4\pi(r + t)^2$ in $t = 0$.
:::

Il segno nell'@eq:msf-first-variation ha un significato. Il vettore $HN$ non dipende dalla scelta di $N$, poiché $H$ cambia segno con $N$. Uno spostamento nella direzione di $HN$ rende l'area più piccola. Sulla sfera dell'@ex:msf-sphere-variation, $HN = -\mathbf{x}/r^2$ punta verso il centro.

## Superfici minime

::: definition def:msf-minimal-surface (Superficie minima)
Una superficie regolare è una **superficie minima** se la sua curvatura media è $0$ in ogni punto. Una parametrizzazione $\mathbf{x}$ è minima se $H = 0$ sul suo dominio.
:::

::: lean def:msf-minimal-surface
:::

La condizione $H = 0$ non dipende dalla scelta della normale unitaria, quindi è definita su tutte le superfici regolari, anche su quelle non orientabili. Il nome viene dal prossimo risultato: le superfici minime sono i punti critici dell'area. Molte di esse non hanno l'area minore fra quelle con lo stesso bordo (@sec:msf-plateau), quindi qui «minima» significa «critica».

::: corollary cor:msf-critical (Superfici critiche per l'area)
Una parametrizzazione $\mathbf{x} \colon U \to S$ è minima se e solo se $A'(0) = 0$ per ogni variazione normale di ogni regione $\mathbf{x}(\overline D)$ per una funzione $\varphi$ che vale $0$ sul bordo di $D$.
:::

::: proof
Se $H = 0$, allora l'@eq:msf-first-variation dà $A'(0) = 0$. Supponiamo che $H(u_0, v_0) \ne 0$. Scegliamo un disco $D$ di centro $(u_0, v_0)$ e raggio $\rho$ con $\overline D \subseteq U$, e poniamo $\varphi = H \cdot (\rho^2 - (u - u_0)^2 - (v - v_0)^2)$. Allora $\varphi = 0$ sulla circonferenza di bordo, e
$$ A'(0) = -2 \iint_D H^2 \big( \rho^2 - (u - u_0)^2 - (v - v_0)^2 \big) \sqrt{EG - F^2} \, du \, dv < 0 , $$
poiché la funzione integranda è continua, vale almeno $0$ su $D$, ed è positiva vicino al centro.
:::

## I grafici e l'equazione di Lagrange

Lagrange cercò il grafico di area minima sopra una regione del piano, con valori assegnati sul bordo. L'area del grafico di $h$ sopra $D$ è $\iint_D \sqrt{1 + h_x^2 + h_y^2} \, dx \, dy$. Per la carta del grafico la condizione $H = 0$ diventa un'equazione alle derivate parziali per $h$.

::: proposition prop:msf-minimal-equation (L'equazione delle superfici minime)
Sia $h$ liscia su un insieme aperto $V \subseteq \mathbb{R}^2$, e sia $W = \sqrt{1 + h_x^2 + h_y^2}$. Il grafico di $h$ ha curvatura media
$$ H = \frac{(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy}}{2W^3} $$
per la normale $N = (-h_x, -h_y, 1)/W$. Quindi il grafico è minimo se e solo se
$$ (1 + h_y^2) \, h_{xx} - 2 h_x h_y \, h_{xy} + (1 + h_x^2) \, h_{yy} = 0 . $$ {#eq:msf-minimal-equation}
:::

::: proof
La carta $\mathbf{x}(x, y) = (x, y, h)$ ha $\mathbf{x}_x = (1, 0, h_x)$ e $\mathbf{x}_y = (0, 1, h_y)$. Quindi $E = 1 + h_x^2$, $F = h_x h_y$, $G = 1 + h_y^2$ e $EG - F^2 = W^2$, e $\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$ dà $N$. Le derivate seconde sono $(0, 0, h_{xx})$, $(0, 0, h_{xy})$ e $(0, 0, h_{yy})$, quindi per il @lem:gmap-second-form-coefficients vale $e = h_{xx}/W$, $f = h_{xy}/W$ e $g = h_{yy}/W$. Sostituiamo questi valori nell'@eq:msf-mean.
:::

::: lean prop:msf-minimal-equation
:::

L'@eq:msf-minimal-equation è l'**equazione delle superfici minime**. Il suo primo membro $M$ è anche $W^3 \operatorname{div}(\nabla h / W)$, la forma che Lagrange trovò come condizione per un'area critica (@exr:msf-graph-equation). Le funzioni affini $h = a + bx + cy$ la soddisfano, e i loro grafici sono piani. Lagrange non trovò altre soluzioni, e Meusnier trovò le prime che non sono piani: il catenoide e l'elicoide della @sec:msf-examples.

::: check chk:msf-variation
1. Per il piano $z = 0$ con $N = (0, 0, 1)$ e $\varphi = 1$, quanto vale $\mathbf{x}^t$, e perché $A'(0) = 0$?
2. Su un cilindro di raggio $r$ con la normale esterna, quanto vale $H$? Quale segno di $t$ in una variazione con $\varphi = 1$ rende l'area più piccola?
3. Verifica l'@eq:msf-minimal-equation per $h = x^2 - y^2$ nell'origine e in $(1, 0)$. Il grafico è minimo?
:::
