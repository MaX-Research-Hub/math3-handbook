---
title: Area e segnatura
source: content/G6-riemann-surfaces/10-fuchsian-groups/05-fuch-area.md
source_hash: "695da11c"
translator: agent
reviewed_by: ""
---

Gli angoli di un poligono fondamentale sono determinati dai punti ellittici, e gli angoli determinano l'area. Quindi l'area di $H/\Gamma$ dipende solo da pochi interi. Questo dà un'area minima, e con essa la maggiorazione di Hurwitz.

## Cuspidi e segnatura

::: definition def:fuch-cusp (Cuspide)
Una **cuspide di un gruppo fuchsiano** $\Gamma$ è un punto di $\mathbb{R} \cup \{ \infty \}$ che è il punto fisso di un elemento parabolico di $\Gamma$.
:::

::: lean def:fuch-cusp
:::

Un *poligono fondamentale* di $\Gamma$ è un poligono geodetico $P$, che può avere vertici all'infinito, che è un dominio fondamentale e ha un accoppiamento dei lati con elementi di $\Gamma$. Per esempio, un dominio di Dirichlet compatto lo è, per il @thm:fuch-dirichlet. Il dominio modulare $F$ lo è, con un vertice all'infinito, la cuspide $\infty$.

Aggiungi a $P$ i suoi vertici all'infinito e incolla i lati. Il risultato è una superficie chiusa per la @prop:cw-word-surface. Ogni $g_s$ inverte la direzione in cui ci si muove attorno a $P$, quindi nella parola di $P$ ogni lettera compare una volta con ogni esponente. Quindi per il @thm:cw-classification la superficie è $S^2$ o qualche $M_g$, e ha genere $g$. Sia $v \in H$ un vertice di $P$ con il ciclo $v_1, \dots, v_n$, e sia $m = |\Gamma_v|$. Se giri attorno a $v$ attraversando i lati come nella Sezione 10.4, incontri solo poligoni $hP$ con $h v_k = v$ per qualche $k$. Riempiono un disco attorno a $v$ una volta sola, quindi nessun altro $hP$ contiene $v$. Per ogni $k$ ci sono $m$ elementi $h$ di questo tipo. Quindi la somma degli angoli del ciclo è $\frac{2 \pi}{m}$.

::: definition def:fuch-signature (Segnatura) {lean="none: the definition uses the genus of the quotient surface, which Mathlib does not have"}
Sia $\Gamma$ un gruppo che ammette un poligono fondamentale $P$. La **segnatura del gruppo fuchsiano** $\Gamma$ è $(g; m_1, \dots, m_r; s)$, dove $g$ è il genere della superficie chiusa qui sopra. Gli $m_i$ sono i numeri $|\Gamma_v| \geq 2$ per i cicli di vertici in $H$, e $s$ è il numero di cicli di vertici all'infinito. Se $s = 0$, si scrive $(g; m_1, \dots, m_r)$.
:::

Gli $m_i$ sono gli ordini dei punti ellittici in $H/\Gamma$. Se $P$ è compatto, la superficie chiusa è $H/\Gamma$, come nella dimostrazione del @thm:fuch-poincare-polygon. In generale è $H/\Gamma$ insieme a $s$ punti, uno per ogni orbita di cuspidi. Enunciamo questo fatto senza dimostrazione e non lo usiamo. Quindi la segnatura dipende da $\Gamma$, non da $P$.

## L'area

::: theorem thm:fuch-area (L'area di un gruppo fuchsiano) {lean="none: Mathlib has no hyperbolic area of a fundamental domain"}
Sia $\Gamma$ un gruppo fuchsiano.
1. Due domini fondamentali di $\Gamma$ con bordo di area $0$ hanno la stessa area. Per un sottogruppo di indice finito $n$ in $\Gamma$ quest'area è $n$ volte più grande.
2. Se $\Gamma$ ammette un poligono fondamentale e ha segnatura $(g; m_1, \dots, m_r; s)$, quest'area è
$$ 2 \pi \Big( 2g - 2 + s + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:fuch-area}
3. Una superficie di Riemann compatta di genere $g \geq 2$ ha area iperbolica $2 \pi (2g - 2)$.
:::

::: proof
1. Siano $A$ e $B$ i domini. Per il @thm:fuch-discrete $\Gamma$ è numerabile. Gli insiemi $A \cap gB$ coprono $A$ e si sovrappongono in insiemi di area $0$, e lo stesso vale per $B \cap g^{-1} A = g^{-1}(A \cap gB)$. Gli automorfismi conservano le aree (@prop:unfm-area). Quindi tutte e due le aree sono uguali a $\sum_g \operatorname{area}(A \cap gB)$. Se $h_1, \dots, h_n$ rappresentano le classi laterali $\Gamma' h_i$ del sottogruppo $\Gamma'$, allora $h_1 A \cup \dots \cup h_n A$ è un dominio fondamentale di $\Gamma'$.
2. Supponi che $P$ abbia $2k$ lati e che ci siano $V$ cicli di vertici in $H$. La superficie chiusa ha $V + s$ vertici, $k$ lati e una faccia, quindi $V + s - k + 1 = 2 - 2g$. Le somme degli angoli sono $\frac{2 \pi}{m}$, dove $m = 1$ per i cicli che non compaiono nella segnatura, e $0$ per i vertici all'infinito. Per il @cor:fuch-polygon-area l'area è
$$ (2k - 2) \pi - \sum \frac{2 \pi}{m} = 2 \pi \Big( k - 1 - V + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) , $$
e $k - 1 - V = 2g - 2 + s$.
3. La superficie è $H/\Gamma$, dove $\Gamma$ è fuchsiano e non ha elementi ellittici. Per il @thm:fuch-dirichlet un dominio di Dirichlet è compatto. Il suo interno va isometricamente su un insieme il cui complementare ha area $0$. La superficie chiusa della segnatura è $H/\Gamma$ stessa, quindi il suo genere è $g$, e $s = r = 0$.
:::

Questo dimostra la formula annunciata nella Sezione 9.7. Per il gruppo modulare, $F$ ha gli angoli $0$, $\frac{\pi}{3}$, $\frac{\pi}{3}$ e $\pi$ in $i$. La sua area è $2 \pi - \frac{5 \pi}{3} = \frac{\pi}{3}$. I cicli sono $\{ \infty \}$, $\{ i \}$ e $\{ \rho, \rho + 1 \}$, quindi $k = 2$, $g = 0$, e la segnatura è $(0; 2, 3; 1)$. Un gruppo fuchsiano può non avere un poligono fondamentale, per esempio il gruppo banale. Siegel dimostrò che un dominio di Dirichlet di area finita ha un numero finito di lati [@siegel1945]. Non usiamo questo fatto.

::: proposition prop:fuch-least-area (L'area minima) {lean="none: the proof uses the area formula for a Fuchsian group, which needs hyperbolic area that Mathlib does not have"}
Sia $\Gamma$ un gruppo che ammette un poligono fondamentale di area $A$. Allora $A \geq \frac{\pi}{21}$, con uguaglianza esattamente per la segnatura $(0; 2, 3, 7)$, e $\Delta(2, 3, 7)$ ha questa segnatura. Se $s \geq 1$, allora $A \geq \frac{\pi}{3}$, con uguaglianza esattamente per la segnatura $(0; 2, 3; 1)$ del gruppo modulare.
:::

::: proof
Se $s = 0$, allora $\frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$. La dimostrazione del @thm:brc-hurwitz-bound mostra che un numero positivo di questa forma, con interi $g \geq 0$ e $m_i \geq 2$, è almeno $\frac{1}{42}$, con uguaglianza esattamente per $(0; 2, 3, 7)$. Per la @prop:fuch-triangle-groups il gruppo $\Delta(2, 3, 7)$ ammette un poligono fondamentale con $k = 2$ e $V = 3$, quindi $g = 0$, e le sue somme angolari danno $m_i = 2, 3, 7$.

Sia $s \geq 1$. Se $g \geq 1$ oppure $s \geq 3$, allora $\frac{A}{2 \pi} \geq 1$. Se $g = 0$ e $s = 2$, allora $\frac{A}{2 \pi} = \sum (1 - \frac{1}{m_i}) \geq \frac{1}{2}$, poiché la somma è positiva. Sia $g = 0$ e $s = 1$, quindi $\frac{A}{2 \pi} = - 1 + \sum (1 - \frac{1}{m_i})$. Poiché questa quantità è positiva, $r \geq 2$. Per $r \geq 3$ è almeno $\frac{1}{2}$. Per $r = 2$ vale $1 - \frac{1}{m_1} - \frac{1}{m_2}$, e $m_1 = m_2 = 2$ è escluso. Quindi è almeno $1 - \frac{1}{2} - \frac{1}{3} = \frac{1}{6}$, con uguaglianza solo per $2$ e $3$.
:::

## Ancora la maggiorazione di Hurwitz

La Sezione 2.7 dimostrò che un gruppo finito di automorfismi di una superficie di Riemann compatta di genere $g \geq 2$ ha al più $84(g - 1)$ elementi. Ora mostriamo che l'intero gruppo degli automorfismi è sempre finito, quindi la maggiorazione vale per tutto il gruppo.

::: proposition prop:fuch-hurwitz-area (Automorfismi di una superficie compatta iperbolica) {lean="none: the proof uses the Hurwitz bound and the area of a Fuchsian group, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 2$. Allora $\operatorname{Aut}(X)$ è finito, con al più $84(g - 1)$ elementi.
:::

::: proof
Sia $X = H/\Gamma$ come nel @thm:unfm-quotients. Per la parte 3 della sua dimostrazione ogni automorfismo di $X$ si solleva a un automorfismo $h$ di $H$ con $h \Gamma h^{-1} = \Gamma$, e ogni $h$ di questo tipo dà un automorfismo di $X$. È l'identità esattamente per $h \in \Gamma$. Quindi $\operatorname{Aut}(X) \cong N/\Gamma$ con $N = \{ h : h \Gamma h^{-1} = \Gamma \}$.

*$N$ è discreto.* Altrimenti esisterebbero $h_n \in N$, $h_n \neq 1$, con $h_n \to 1$. Il gruppo $\Gamma \cong \pi_1(X)$ non è abeliano (@exr:svk-genus-onto-free), quindi esistono $\gamma_1, \gamma_2 \in \Gamma$ con $\gamma_1 \gamma_2 \neq \gamma_2 \gamma_1$. Gli elementi $h_n \gamma_j h_n^{-1}$ del gruppo discreto $\Gamma$ convergono a $\gamma_j$. Quindi sono uguali a $\gamma_j$ per $n$ abbastanza grande, e $\gamma_1$, $\gamma_2$ commutano con un certo $h = h_n \neq 1$. Mostriamo che tutti gli elementi che commutano con $h$ commutano tra loro, il che è una contraddizione. Usiamo le forme normali della @prop:fuch-trace-types. Se $h$ è ellittico, un elemento di questo tipo fissa lo stesso punto $p$, quindi è una rotazione attorno a $p$. Se $h(z) = z \pm 1$, l'elemento fissa $\infty$ ed è una traslazione. Se $h(z) = \lambda z$, l'elemento manda $\{ 0, \infty \}$ in sé, e un'applicazione $- \mu/z$ non commuta con $h$, quindi è $\mu z$.

*Le aree.* Sia $E$ un dominio di Dirichlet di $N$ con centro $p$. È contenuto nel dominio di Dirichlet $D_p$ di $\Gamma$, che è compatto. Quindi $E$ è un poligono fondamentale di $N$, con area $A \geq \frac{\pi}{21}$. Se $h_1, \dots, h_n$ stanno in classi laterali distinte $\Gamma h_i$, gli interni degli insiemi $h_i E$ vanno su insiemi disgiunti in $X$. Quindi $n A \leq 2 \pi (2g - 2)$, e
$$ |\operatorname{Aut}(X)| = |N/\Gamma| \leq \frac{4 \pi (g - 1)}{\pi/21} = 84 (g - 1) . $$
:::

::: example ex:fuch-genus-three (Una superficie con 168 automorfismi)
Siano $\bar{S}$ e $\bar{T}$ le immagini di $S$ e $T$ in $\operatorname{PSL}(2, \mathbb{F}_7)$. Allora $\bar{S}^2 = 1$, $(\bar{S} \bar{T})^3 = 1$ e $\bar{T}^7 = 1$. Il prodotto di $\bar{S}$ e $\bar{S} \bar{T}$ è $\bar{T}$. Quindi dalle relazioni nella @prop:fuch-triangle-groups esiste un omomorfismo da $\Delta(2, 3, 7)$ su $\operatorname{PSL}(2, \mathbb{F}_7)$ con $x \mapsto \bar{S}$ e $y \mapsto \bar{S} \bar{T}$. Sia $\Gamma$ il suo nucleo. Per la parte 2 del @thm:fuch-poincare-polygon un elemento ellittico di $\Delta(2, 3, 7)$ è coniugato a una potenza di $x$, $y$ o $xy$, e questi hanno gli stessi ordini $2$, $3$, $7$ delle loro immagini. Quindi $\Gamma$ non ha elementi ellittici. Ha indice $168$, quindi $X = H/\Gamma$ è compatta con area $168 \cdot \frac{\pi}{21} = 8 \pi$. Quindi $X$ ha genere $3$ e raggiunge il valore massimo $84 \cdot 2 = 168$. È formata da $336$ triangoli, cioè di $24$ ettagoni (@fig:fuch-klein). È noto che $X$ è la quartica di Klein [@klein1879; @elkies1999]. Non ne diamo la dimostrazione.
:::

::: check chk:fuch-area
1. Trova l'area per la segnatura $(1; 2)$, e dimostra che nessuna segnatura $(0; m_1, m_2)$ è possibile.
2. Supponi che una superficie compatta $X$ di genere $2$ abbia un automorfismo di ordine primo $p$ senza punti fissi. Dimostra che questo non può accadere.
3. Il dominio modulare ha area $\frac{\pi}{3}$. Trova l'area di un dominio fondamentale di $\Gamma(7)$.
:::
