---
title: Dai punti omoclinici ai ferri di cavallo
source: content/N10-dynamical-systems/09-horseshoe/06-hors-smale-birkhoff.md
source_hash: "2f40206c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3 abbiamo trovato punti omoclinici trasversali nell'applicazione di Poincaré dell'equazione di Duffing forzata (@ex:stm-duffing), e abbiamo mostrato che l'orbita di un punto di questo tipo ripiega la varietà instabile in un intreccio (@prop:stm-homoclinic-accumulates). Questa sezione mostra che in ogni intreccio di questo tipo si nasconde un ferro di cavallo. Lo strumento è un lemma sulle curve che attraversano una varietà stabile.

## Il lemma lambda

La @fig:hors-lambda mostra che cosa accade a una curva $\Delta$ che attraversa la varietà stabile di un punto di sella. Le sue immagini si avvicinano alla sella lungo $W^s$ e si allungano lungo $W^u$. Il **lemma lambda** dice che si allineano con la varietà instabile, in posizione e in direzione.

::: figure fig:hors-lambda {fig=n10-hors-lambda panels=1 width=0.8}
Il lemma lambda per $f(x, y) = (2x, \frac12 y)$. Il segmento $\Delta$ attraversa la varietà stabile $W^s$, l'asse $y$, in $(0, 1)$. La sua immagine $f^n(\Delta)$ attraversa in $(0, 2^{-n})$ con pendenza $-4^{-n}$, quindi le immagini si avvicinano alla varietà instabile $W^u$, l'asse $x$, in posizione e in pendenza.
:::

::: theorem thm:hors-lambda-lemma (Il lemma lambda)
Sia $p$ una sella iperbolica di un diffeomorfismo $f$ del piano, di classe $C^1$, e sia $\Delta$ una curva di classe $C^1$ che attraversa $W^s(p)$ in modo trasversale in un punto. Sia $B$ un arco compatto di $W^u(p)$ che contiene $p$. Per ogni $\varepsilon > 0$ e per ogni $n$ abbastanza grande, la curva $f^n(\Delta)$ contiene un arco $\varepsilon$-vicino a $B$ nel senso $C^1$. Cioè esistono parametrizzazioni dei due archi che differiscono meno di $\varepsilon$, con derivate che differiscono meno di $\varepsilon$.
:::

Non lo dimostriamo; vedi [@palis1982, Capitolo 2] e [@katok1995, Capitolo 6]. Per l'applicazione lineare della @fig:hors-lambda è un calcolo. Il segmento $\Delta$ da $(-\frac12, \frac32)$ a $(\frac12, \frac12)$ ha pendenza $-1$. L'applicazione moltiplica le pendenze per $\frac14$ e le ordinate per $\frac12$, quindi $f^n(\Delta)$ è il segmento di pendenza $-4^{-n}$ che passa per $(0, 2^{-n})$, da $x = -2^{n-1}$ a $x = 2^{n-1}$. Su qualunque intervallo $\lvert x \rvert \le r$ converge all'asse $x$, insieme alla sua pendenza. In generale l'applicazione non è lineare, e la dimostrazione controlla le pendenze con coni invarianti, come nella @prop:hors-cones.

## Il teorema di Smale e Birkhoff

::: theorem thm:hors-smale-birkhoff (Teorema di Smale e Birkhoff)
Sia $q$ un punto omoclinico trasversale (@def:stm-homoclinic-point, @def:stm-transverse) di una sella iperbolica $p$ di un diffeomorfismo $f$ del piano, di classe $C^1$. Allora per ogni intorno $V$ dell'insieme $\{ p \} \cup \{ f^k(q) : k \in \mathbb{Z} \}$ esistono $M \ge 1$ e un insieme compatto $\Lambda \subset V$ con $f^M(\Lambda) = \Lambda$. L'insieme $\Lambda$ è un insieme iperbolico di $f^M$, e $f^M$ su $\Lambda$ è coniugato allo shift a due lati a due simboli.
:::

Birkhoff aveva trovato orbite periodiche che si accumulano su un punto omoclinico trasversale. Smale vide il ferro di cavallo dietro queste orbite e dimostrò il teorema [@smale1965]. Le lezioni di Moser danno una dimostrazione con le successioni [@moser1973], e un'altra è in [@katok1995, Capitolo 6]. Dimostriamo il teorema in un modello, dove $f$ è lineare vicino a $p$ e l'escursione di $q$ da $p$ è una traslazione. La dimostrazione generale segue lo stesso schema, con il lemma lambda e i coni al posto delle formule esatte.

*Il modello.* Siano $\kappa \ge 2$ e $0 < \delta < \frac13$, e sia $f$ un diffeomorfismo del piano con $f(x, y) = (\kappa x, y / \kappa)$ sulla striscia $\{ \lvert x \rvert \le (1 + \delta)/\kappa, \ \lvert y \rvert \le 1 + \delta \}$. Quindi $p = 0$ è un punto di sella, con gli assi come varietà locali. Supponi che per qualche $N \ge 1$
$$ f^N(x, y) = (x - 1, \ y + 1) \qquad \text{su } B_u = [1 - \delta, 1 + \delta] \times [-\delta, \delta] . $$ {#eq:hors-excursion}
Allora $f^N$ manda $q_u = (1, 0) \in W^u(p)$ in $q_s = (0, 1) \in W^s(p)$, quindi $q_s$ è un punto omoclinico. L'immagine dell'asse orizzontale vicino a $q_u$ è orizzontale vicino a $q_s$ e lì incontra in modo trasversale l'asse verticale $W^s$. La @fig:hors-homoclinic (a) mostra la figura per $\kappa = 3$, $\delta = 0.2$ e $N = 1$.

::: figure fig:hors-homoclinic {fig=n10-hors-homoclinic panels=2 width=1.0}
Il modello del teorema di Smale e Birkhoff, con $\kappa = 3$, $\delta = 0.2$, $n = 2$ e $N = 1$. (a) Il quadrato $U = [-\delta, 1 + \delta]^2$, il punto di sella $0$ con il suo asse instabile e il suo asse stabile, i punti omoclinici $q_u$ e $q_s$, il quadrato $B_u$ e la sua immagine $B_s = f^N(B_u)$, e la striscia $D$. (b) La striscia $D$ ingrandita, con le strisce sottili $D_0$ e $D_1$ e le loro immagini secondo $F = f^3$, che attraversano $D$ nell'altra direzione.
:::

Scegli $n \ge 1$ tale che $\kappa^{-n} (1 + \delta) \le \delta$, poni $M = n + N$ e sia $D = [-\delta, \delta] \times [-\delta, 1 + \delta]$, una striscia lungo l'asse stabile che contiene $q_s$. Sia
$$ D_0 = \{ (x, y) \in D : \lvert x \rvert \le \delta \kappa^{-M} \} , \qquad D_1 = \{ (x, y) \in D : x \in \kappa^{-n} [1 - \delta, 1 + \delta] \} . $$
Le due strisce sono disgiunte e $D_1$ è contenuta in $D$ perché $\kappa^{-n}(1 + \delta) \le \delta$. Un punto di $D_0$ resta nella zona lineare per $M$ passi, quindi $f^M(x, y) = (\kappa^M x, \kappa^{-M} y)$ su $D_0$. Un punto di $D_1$ resta nella zona lineare per $n$ passi e finisce in $B_u$, poiché $\kappa^{-n}(1 + \delta) \le \delta$; poi l'escursione riporta il punto vicino a $q_s$. Così
$$ F = f^M = \begin{cases} (\kappa^M x, \ \kappa^{-M} y) & \text{su } D_0 , \\ (\kappa^n x - 1, \ \kappa^{-n} y + 1) & \text{su } D_1 . \end{cases} $$ {#eq:hors-model-map}
Ogni ramo è affine, dilata $x$ e contrae $y$, e manda la sua striscia in una striscia orizzontale di $D$:
$$ F(D_0) = [-\delta, \delta] \times \kappa^{-M} [-\delta, 1 + \delta] , \qquad F(D_1) = [-\delta, \delta] \times \big( 1 + \kappa^{-n} [-\delta, 1 + \delta] \big) . $$
La @fig:hors-homoclinic (b) mostra i quattro rettangoli comuni a $D_0 \cup D_1$ e a $F(D_0) \cup F(D_1)$. Questo è il ferro di cavallo della Sezione 9.1 con altri rapporti.

*Dimostrazione del @thm:hors-smale-birkhoff nel modello.* Sulla prima coordinata $F$ agisce come l'applicazione $X$ con i due rami $x \mapsto \kappa^M x$ e $x \mapsto \kappa^n x - 1$. Sono definiti su due sottointervalli disgiunti di $I = [-\delta, \delta]$, e ogni ramo manda il suo intervallo su $I$ con un'applicazione affine espandente. Sulla seconda coordinata $F^{-1}$ agisce come l'applicazione $Y$ con i rami $y \mapsto \kappa^M y$ e $y \mapsto \kappa^n (y - 1)$ su due sottointervalli disgiunti di $J = [-\delta, 1 + \delta]$, ognuno mandato su $J$. La dimostrazione del @lem:hors-tent-itinerary usa solo queste proprietà di $T$. Quindi i punti di $I$ le cui orbite rispetto a $X$ restano nel dominio formano un insieme di Cantor $C_X$, e l'itinerario è un omeomorfismo da $C_X$ su $\Sigma_2$. Lo stesso vale per $Y$ e un insieme di Cantor $C_Y$. Come nella @prop:hors-product-cantor e nel @thm:hors-horseshoe-conjugacy, i punti le cui orbite rispetto a $F$ restano in $D_0 \cup D_1$ formano $\Lambda = C_X \times C_Y$, e il codice è una coniugazione da $F$ su $\Lambda$ allo shift a due lati. La derivata di $F$ è diagonale, con elementi $\kappa^M$ e $\kappa^{-M}$ su $D_0$ e $\kappa^n$ e $\kappa^{-n}$ su $D_1$, quindi $\Lambda$ è iperbolico per $F$. Resta da vedere che l'orbita di $\Lambda$ rispetto a $f$ resta vicina al cappio. Fuori dai quadrati $f^j(B_u)$ con $0 < j < N$, che si riducono ai punti $f^j(q_u)$ per $\delta \to 0$, un punto di questa orbita ha la forma $(\kappa^k x_0, \kappa^{-k} y_0)$ con $(x_0, y_0) \in \Lambda$ e $0 \le k \le M$. Qui $y_0$ dista al più $\delta$ da $0$ o da $1$. Un controllo dei casi mostra che un punto di questo tipo, nella norma del massimo, dista al più $\delta + 2\kappa^{-n/2}$ da $p$, da un punto $f^{k-n}(q_u) = (\kappa^{k-n}, 0)$ o da un punto $f^k(q_s) = (0, \kappa^{-k})$. Per $\delta$ piccolo e $n$ grande l'orbita è contenuta in $V$. $\square$

Per $\kappa = 3$, $\delta = 0.2$, $n = 2$ e $N = 1$, il punto fisso di $F$ in $D_1$ soddisfa $9x - 1 = x$ e $\frac19 y + 1 = y$, quindi è $(\frac18, \frac98)$. La sua orbita rispetto a $f$ è
$$ \big( \tfrac18, \tfrac98 \big) \mapsto \big( \tfrac38, \tfrac38 \big) \mapsto \big( \tfrac98, \tfrac18 \big) \mapsto \big( \tfrac18, \tfrac98 \big) , $$
un'orbita periodica di $f$ di periodo $3$ che percorre una volta il cappio omoclinico. Il codice $0^k 1$ dà orbite che aspettano $kM$ passi vicino alla sella prima di ogni giro del cappio. Queste sono le orbite periodiche che Birkhoff trovò vicino a un'orbita omoclinica.

## L'equazione di Duffing

Per l'equazione di Duffing forzata e smorzata dell'@ex:stm-duffing con $\omega = 1$, il teorema di Melnikov (@thm:stm-melnikov) dà punti omoclinici trasversali dell'applicazione di Poincaré per ogni $\varepsilon \ne 0$ piccolo quando $\gamma / \delta > 0.7530$, per l'@eq:stm-duffing-threshold. Per il @thm:hors-smale-birkhoff un'iterata dell'applicazione di Poincaré ha allora un ferro di cavallo. Quindi l'oscillatore ha soluzioni periodiche di infiniti periodi, tutti multipli del periodo della forza. Per ogni successione a due lati di zeri e uni ha una soluzione che aspetta vicino alla sella o compie un giro del cappio omoclinico, nell'ordine dato dalla successione. Il ferro di cavallo non è un attrattore, quindi una soluzione tipica può comunque assestarsi su un moto periodico dopo un lungo transiente irregolare.

Un comportamento di questo tipo comparve per la prima volta nell'equazione di van der Pol forzata. Cartwright e Littlewood trovarono soluzioni periodiche di due periodi molto diversi, presenti insieme [@cartwright1945]. Levinson semplificò l'equazione in una lineare a tratti e trovò infinite soluzioni periodiche codificate da successioni di simboli [@levinson1949], e il ferro di cavallo nacque quando Smale lesse il suo articolo.

::: check chk:hors-smale-birkhoff
1. Nel modello con $\kappa = 3$, $\delta = 0.2$, $n = 2$ e $N = 1$, calcola $D_0$, $D_1$, $F(D_0)$ e $F(D_1)$.
2. Trova il punto fisso di $F$ in $D_0$. Quale orbita di $f$ gli corrisponde?
3. Per $\kappa = 2$ e $\delta = 0.2$, qual è il più piccolo $n$ tale che $\kappa^{-n}(1 + \delta) \le \delta$?
:::
