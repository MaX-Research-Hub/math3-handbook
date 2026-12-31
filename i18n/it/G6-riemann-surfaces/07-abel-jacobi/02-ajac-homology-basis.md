---
title: Una base canonica di omologia
source: content/G6-riemann-surfaces/07-abel-jacobi/02-ajac-homology-basis.md
source_hash: "d21fdbd9"
translator: agent
reviewed_by: ""
---

Il gruppo $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$ non dice quali cicli si incontrano tra loro. Il prodotto cup di G5 contiene questa informazione. In questa sezione la trasferiamo ai cicli, scegliamo una base con la tabella di intersezione più semplice e troviamo una base di questo tipo su ogni superficie $y^2 = h(x)$.

## Numeri di intersezione

Sia $X$ una superficie di Riemann compatta di genere $g$ con l'orientamento della sua struttura complessa, e sia $[X] \in H_2(X, \mathbb{Z})$ la classe fondamentale (@def:pdual-fundamental-class). Per $1$-forme reali chiuse $\theta$ ed $\eta$ su $X$,
$$ \int_X \theta \wedge \eta = \langle [\theta] \smile [\eta] , [X] \rangle . $$ {#eq:ajac-wedge-cup}
È un fatto standard che i triangoli orientati positivamente di una triangolazione liscia di $X$ hanno come somma un ciclo che rappresenta $[X]$. Quindi l'accoppiamento della classe di una $2$-forma con $[X]$ è il suo integrale su $X$, e il teorema di de Rham (@thm:drc-de-rham) trasforma il prodotto esterno nel prodotto cup.

Per la dualità di Poincaré (@thm:pdual-closed) ogni classe $c \in H_1(X, \mathbb{Z})$ è $\xi_c \frown [X]$ per un unico $\xi_c \in H^1(X; \mathbb{Z})$. Definiamo il *numero di intersezione* di due classi $a, b \in H_1(X, \mathbb{Z})$ con la forma di intersezione della @def:pdual-intersection-form,
$$ a \cdot b = \langle \xi_a \smile \xi_b , [X] \rangle \in \mathbb{Z} . $$ {#eq:ajac-intersection-number}
Sia $\eta_c$ una forma reale chiusa nella classe di $\xi_c$ in $H^1(X; \mathbb{R})$. Per ogni forma chiusa $\theta$, la regola $\langle \theta, \xi_c \frown [X] \rangle = \langle \xi_c \smile \theta, [X] \rangle$ (@prop:pdual-cap-cup) e l'@eq:ajac-wedge-cup danno
$$ \int_c \theta = \int_X \eta_c \wedge \theta , \qquad \text{quindi} \qquad a \cdot b = \int_X \eta_a \wedge \eta_b = \int_a \eta_b . $$ {#eq:ajac-dual-form}
La prima formula determina $\eta_c$ a meno di una forma esatta, per la @prop:drc-poincare-duality. Vale anche per $\theta$ chiusa complessa, per linearità.

::: proposition prop:ajac-intersection (Numeri di intersezione) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 1$.

1. Il numero $a \cdot b$ è bilineare in $a, b \in H_1(X, \mathbb{Z})$, e $b \cdot a = - a \cdot b$.
2. Se $2g$ classi $c_1, \dots, c_{2g}$ hanno $\det(c_i \cdot c_j) = \pm 1$, formano una base di $H_1(X, \mathbb{Z})$.
3. Sia $\varphi \colon X \to M_g$ un omeomorfismo sulla superficie data dalla parola $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$, e siano $a_i, b_i \in H_1(X, \mathbb{Z})$ le classi che $\varphi$ manda sui lacci $a_i, b_i$. Se $\varphi_*[X] = [M_g]$, allora
$$ a_i \cdot b_j = \delta_{ij} , \qquad a_i \cdot a_j = b_i \cdot b_j = 0 \qquad (1 \leq i, j \leq g) . $$ {#eq:ajac-canonical-table}
Se $\varphi_*[X] = - [M_g]$, vale lo stesso dopo aver scambiato $a_i$ e $b_i$ per ogni $i$.
:::

::: proof
1. L'applicazione $c \mapsto \xi_c$ è lineare, e $\int_X \eta_a \wedge \eta_b = - \int_X \eta_b \wedge \eta_a$.

2. Il gruppo $H^1(X; \mathbb{Z}) \cong \operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{Z})$ non ha torsione. Per il @thm:pdual-pairing la matrice $J$ dei numeri $a \cdot b$ in una base di $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$ ha determinante $\pm 1$. Scrivi i $c_i$ in questa base come colonne di una matrice a interi $C$. Allora $\det(C^{\mathsf T} J C) = \pm 1$, quindi $(\det C)^2 = 1$ e $C$ è invertibile su $\mathbb{Z}$.

3. Siano $\alpha_i, \beta_i \in H^1(X; \mathbb{Z})$ duali alle classi $a_i, b_i$. Supponi prima che $\varphi_*[X] = [M_g]$. Per la @prop:cup-surfaces, $\langle \alpha_i \smile \beta_j, [X] \rangle = \delta_{ij} = - \langle \beta_j \smile \alpha_i, [X] \rangle$, e i prodotti di due $\alpha$ o di due $\beta$ sono $0$. Quindi $\langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$ e $\langle - \beta_i \smile \beta_j, [X] \rangle = 0$. Questo significa che $\alpha_j$ e $\beta_j$ assumono i valori $\delta_{ij}$ e $0$ su $- \beta_i \frown [X]$, quindi questa classe è $a_i$ e $\xi_{a_i} = - \beta_i$. Allo stesso modo $\xi_{b_i} = \alpha_i$. Ora $a_i \cdot b_j = \langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$, e gli altri prodotti sono $0$. Se $\varphi_*[X] = - [M_g]$, tutti i numeri cambiano segno, quindi $b_i \cdot a_j = \delta_{ij}$, e lo scambio dà la tabella.
:::

::: definition def:ajac-canonical-basis (Base canonica di omologia) {lean="none: the definition uses the intersection pairing and the genus of a surface, which Mathlib does not have"}
Una **base canonica di omologia** di una superficie di Riemann compatta $X$ di genere $g$ è una base $a_1, b_1, \dots, a_g, b_g$ di $H_1(X, \mathbb{Z})$ con i numeri di intersezione @eq:ajac-canonical-table.
:::

Una base di questo tipo esiste per ogni $X$. Per $g \geq 1$ lo dice la parte 3, poiché $X$ è omeomorfa a $M_g$ per la @def:rsurf-genus. Per $g = 0$ la base è vuota. Non è unica. Per $g = 1$ le classi $a' = p a + q b$ e $b' = r a + s b$ hanno $a' \cdot b' = ps - qr$, quindi formano una base canonica esattamente quando $ps - qr = 1$. La @fig:ajac-polygon mostra il poligono, e la @fig:ajac-cycles le quattro curve su una superficie di genere $2$.

::: figure fig:ajac-polygon {fig=g6-ajac-polygon width=0.5}
L'ottagono con la parola $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$, letta in senso antiorario dal vertice più basso a sinistra. I lati dello stesso colore sono incollati in modo che le frecce corrispondano. Tutti i vertici diventano un solo punto. I quattro lacci che passano da questo punto formano una base canonica della superficie di genere $2$, con l'orientamento del piano.
:::

::: figure fig:ajac-cycles {fig=g6-ajac-cycles width=0.85}
Curve per una base canonica su una superficie di genere $2$ nello spazio. La curva $a_i$ (linea piena) gira attorno al buco numero $i$ sul lato vicino, mentre $b_i$ (tratteggiata) lo attraversa. La parte tratteggiata di $b_i$ sta sul lato lontano, quindi $a_i$ e $b_i$ si incontrano in un punto e le curve di maniglie diverse non si incontrano.
:::

## Intersezioni tra curve

I numeri di intersezione contano gli incroci. Ci serve solo il caso più semplice. Sia $\psi \colon \{ 1/R < |w| < R \} \to N$ un diffeomorfismo che conserva l'orientamento, da una corona circolare su un insieme aperto $N \subset X$, e sia $c$ il cammino chiuso $\psi(e^{i \varphi})$ con $0 \leq \varphi \leq 2 \pi$. La parte $|w| < 1$ di $N$ sta a sinistra di $c$, e la parte $|w| > 1$ a destra.

::: lemma lem:ajac-crossing (Un incrocio) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
Sia $c'$ un cammino chiuso su $X$. Se $c'$ non incontra $c$, allora $c' \cdot c = 0$. Se $c'$ incontra $c$ esattamente una volta e lì passa dal lato sinistro di $c$ al lato destro, allora $c' \cdot c = 1$.
:::

::: proof
Sia $\rho$ una funzione liscia su $N$ che dipende solo da $|w|$, con $\rho = 1$ per $|w| \leq 1 - \varepsilon$ e $\rho = 0$ per $|w| \geq 1 + \varepsilon$. La forma $- d\rho$, estesa per $0$, è una forma chiusa $\eta$ su $X$. Per una forma chiusa $\theta$, il teorema di Stokes sulla corona circolare tra $|w| = 1 - \varepsilon$ e $|w| = 1 + \varepsilon$ dà
$$ \int_X \eta \wedge \theta = - \int_N d(\rho \theta) = \int_{|w| = 1 - \varepsilon} \theta = \int_c \theta . $$
La circonferenza interna ha segno meno nel bordo della corona, e i due segni meno si cancellano. L'ultimo passo è il teorema di Stokes @eq:sdf-stokes sulla corona $1 - \varepsilon \leq |w| \leq 1$, dove $d\theta = 0$. Quindi $\eta$ è una forma $\eta_c$ dell'@eq:ajac-dual-form, e $c' \cdot c = \int_{c'} \eta$. Se $c'$ non incontra $c$, scegli $\varepsilon$ abbastanza piccolo perché $c'$ non incontri la corona. L'integrale è $0$. Nell'altro caso, un pezzo breve di $c'$ attorno all'incrocio sta in $N$, e il resto di $c'$ ha distanza positiva da $c$. Per $\varepsilon$ piccolo solo il pezzo breve incontra la corona. Su questo pezzo $\rho$ passa da $1$ a $0$, quindi $\int_{c'} \eta = -(0 - 1) = 1$.
:::

Sul toro $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ sia $a$ il cammino $t \mapsto [t]$ e $b$ il cammino $t \mapsto [it]$. Il cammino $a$ passa dal lato sinistro di $b$ al lato destro, quindi $a \cdot b = 1$. In generale $a \cdot b = 1$ per un incrocio se le direzioni di $a$ e $b$ in quel punto, in quest'ordine, formano un riferimento positivo.

## Una base su $y^2 = h(x)$

Sia $h$ un polinomio monico con radici distinte e grado $N = 2g + 1$ oppure $N = 2g + 2$, dove $g \geq 1$. Sia $X$ la superficie compatta $y^2 = h(x)$ di genere $g$. Numera le radici $e_1, \dots, e_N$ in modo che i segmenti $[e_k, e_{k+1}]$ con $1 \leq k \leq 2g$ non contengano altre radici e si incontrino solo negli estremi comuni. Questo è possibile: ordina le radici per parte reale, e le radici con parte reale uguale per parte immaginaria.

Poni $m_k = \frac{1}{2}(e_k + e_{k+1})$, $r_k = \frac{1}{2}(e_{k+1} - e_k)$ e $h(x) = (x - e_k)(x - e_{k+1}) \, q_k(x)$. Il polinomio $q_k$ non ha zeri sul segmento, quindi lì ha una radice quadrata continua $s_k$, unica a meno del segno. Considera il cammino chiuso
$$ c_k \colon \quad x = m_k + r_k \cos \varphi , \qquad y = i \, r_k \sin \varphi \; s_k(x) , \qquad 0 \leq \varphi \leq 2 \pi . $$ {#eq:ajac-circle}
Sta su $X$, poiché $(x - e_k)(x - e_{k+1}) = r_k^2 (\cos^2 \varphi - 1)$. Percorre il segmento da $e_{k+1}$ a $e_k$ su un ramo e ritorna sull'altro.

::: proposition prop:ajac-hyperelliptic-basis (Una base canonica su $y^2 = h(x)$) {lean="none: the statement uses a canonical homology basis and the charts of y² = h(x), which Mathlib does not have"}
I segni delle radici $s_1, \dots, s_{2g}$ si possono scegliere in modo che $c_k \cdot c_{k+1} = 1$ per $1 \leq k < 2g$. Allora le classi $a_j = c_1 + c_3 + \dots + c_{2j - 1}$ e $b_j = c_{2j}$ con $1 \leq j \leq g$ formano una base canonica di omologia di $X$.
:::

::: proof
*Le curve.* Per $R > 1$ vicino a $1$, le formule $x = m_k + \frac{1}{2} r_k (w + w^{-1})$ e $y = \frac{1}{2} r_k (w - w^{-1}) \, s_k(x)$ definiscono un'applicazione olomorfa da $1/R < |w| < R$ a $X$, poiché l'immagine di $x$ è un'ellisse sottile attorno al segmento. L'applicazione è iniettiva: $w$ e $w^{-1}$ hanno la stessa $x$ e valori opposti di $y$. Quindi è biolomorfa su un insieme aperto, e $c_k$ è l'immagine di $w = e^{i \varphi}$. Con $- s_k$ al posto di $s_k$ si ottiene il punto dell'angolo $- \varphi$, quindi $c_k$ è percorsa all'indietro e la sua classe cambia segno.

*Gli incroci.* Se $|j - k| \geq 2$, i segmenti sono disgiunti e $c_j \cdot c_k = 0$. Le curve $c_k$ e $c_{k+1}$ si incontrano solo nel punto $(e_{k+1}, 0)$, dove $y$ è una carta. Lì $c_k$ passa per $\varphi = 0$ con $dy/d\varphi = u$, e $c_{k+1}$ passa per $\varphi = \pi$ con $dy/d\varphi = v$, dove
$$ u = i \, r_k \, s_k(e_{k+1}) , \qquad v = - i \, r_{k+1} \, s_{k+1}(e_{k+1}) . $$ {#eq:ajac-directions}
Vicino a questo punto $x - e_{k+1} = y^2/h'(e_{k+1}) + \cdots$. Se $u/v$ fosse reale, allora $u^2/v^2 > 0$, e tutti e due i segmenti partirebbero da $e_{k+1}$ nella stessa direzione. Questo è escluso. Quindi le curve si attraversano, e $c_k \cdot c_{k+1} = \pm 1$ per il @lem:ajac-crossing. Il segno è $+$ esattamente quando $\operatorname{Im}(\bar u v) > 0$. Scegli $s_1$ liberamente, e poi i segni di $s_2, \dots, s_{2g}$ uno dopo l'altro.

*La tabella.* Le classi $b_i$ e $b_j$ hanno $b_i \cdot b_j = 0$, e così anche $a_i$ e $a_j$, poiché tutti gli indici hanno la stessa parità. In $a_j \cdot b_i$ possono comparire solo i termini $c_{2i - 1} \cdot c_{2i} = 1$ e $c_{2i + 1} \cdot c_{2i} = -1$. Per $j < i$ nessuno dei due compare, per $j = i$ solo il primo, e per $j > i$ tutti e due. Quindi $a_j \cdot b_i = \delta_{ij}$. La matrice di queste $2g$ classi ha determinante $1$, e formano una base per la parte 2 della @prop:ajac-intersection.
:::

La @fig:ajac-hyperelliptic-basis mostra le curve per $y^2 = x^5 - 1$ con $e_k = \zeta^{k - 1}$, dove i quattro segmenti sono lati di un pentagono regolare. La base è $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$ e $b_2 = c_4$. Con $c_3$ al posto di $a_2$ non è canonica, poiché $c_3 \cdot c_2 = -1$.

::: figure fig:ajac-hyperelliptic-basis {fig=g6-ajac-hyperelliptic-basis width=0.95}
Le curve $c_1, \dots, c_4$ su $y^2 = x^5 - 1$. (a) Nel piano $x$ ogni $c_k$ sta sopra il segmento $[\zeta^{k-1}, \zeta^k]$. I lacci sono disegnati un po' distanti dai segmenti, con linea piena su un ramo e tratteggiata sull'altro. (b) Vicino al punto di ramificazione $(\zeta, 0)$, nella carta $y$, le curve $c_1$ e $c_2$ si incontrano una volta, e $c_1 \cdot c_2 = 1$.
:::

::: check chk:ajac-homology-basis
1. Siano $a, b$ la base canonica del toro quadrato qui sopra. Calcola $(2a + b) \cdot (a + b)$. Queste due classi formano una base?
2. Nel @lem:ajac-crossing, calcola $c' \cdot c$ se $c'$ incontra $c$ due volte, prima da sinistra a destra e poi da destra a sinistra.
3. Per $g = 3$, scrivi la base canonica della @prop:ajac-hyperelliptic-basis con $c_1, \dots, c_6$ e calcola $a_3 \cdot b_2$.
:::
