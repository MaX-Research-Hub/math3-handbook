---
title: Linee di curvatura e curve asintotiche
source: content/G3-curves-and-surfaces/05-gauss-map/05-gmap-lines.md
source_hash: "ad19ab96"
translator: agent
reviewed_by: ""
---

In ogni punto l'operatore di forma individua le sue direzioni principali e, dove la curvatura normale cambia segno, le direzioni con $k_n = 0$. Le curve che seguono queste direzioni da punto a punto formano reti sulla superficie. Il determinante di $W_{\mathbf{p}}$ suddivide i punti in quattro tipi, e la conica di Dupin mostra ogni tipo come una figura nel piano tangente.

## Linee di curvatura

::: definition def:gmap-line-of-curvature (Linea di curvatura)
Una curva regolare connessa su $S$ è una **linea di curvatura** quando la sua tangente in ogni punto è una direzione principale.
:::

::: lean def:gmap-line-of-curvature
:::

Ogni curva su un piano o su una sfera è una linea di curvatura, poiché lì tutte le direzioni sono principali. Sul cilindro le linee di curvatura sono le generatrici e le circonferenze orizzontali, e l'@exr:gmap-revolution-lines mostra che i meridiani e i paralleli di ogni superficie di rotazione sono linee di curvatura. Rodrigues trovò un criterio che non nomina le direzioni principali.

::: theorem thm:gmap-rodrigues (Rodrigues)
Una curva regolare $\boldsymbol{\alpha}$ su $S$ è una linea di curvatura se e solo se
$$ (\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \lambda(t)\, \boldsymbol{\alpha}'(t) $$
per una funzione $\lambda$. Allora $-\lambda(t)$ è la curvatura principale nella direzione $\boldsymbol{\alpha}'(t)$.
:::

::: lean thm:gmap-rodrigues
:::

La dimostrazione è nell'@exr:gmap-rodrigues-proof. Lungo una linea di curvatura le normali della superficie in punti vicini si incontrano al primo ordine (@exr:gmap-rodrigues-proof). Intorno a un punto che non è un ombelico, le due direzioni principali sono campi lisci di rette ortogonali. Così sulla superficie ci sono due famiglie di linee di curvatura che si incontrano ad angolo retto, come sull'ellissoide della @fig:gmap-lines-curvature. In un ombelico le famiglie si incontrano in una configurazione particolare.

::: figure fig:gmap-lines-curvature {fig=g3-gmap-lines-curvature width=0.62}
Le linee di curvatura dell'ellissoide con semiassi $1.5$, $1.1$ e $0.7$. Sono le curve su cui una coordinata ellissoidale è costante. Le due famiglie si incrociano ad angolo retto e girano attorno ai quattro ombelichi, segnati con dei punti, nel piano dell'asse più lungo e dell'asse più corto.
:::

## Direzioni e curve asintotiche

::: definition def:gmap-asymptotic (Direzioni e curve asintotiche)
Un versore $\mathbf{T} \in T_{\mathbf{p}}S$ è una **direzione asintotica** di $S$ in $\mathbf{p}$ quando $II_{\mathbf{p}}(\mathbf{T}) = 0$. Una curva regolare connessa su $S$ è una **curva asintotica** quando la sua tangente in ogni punto è una direzione asintotica.
:::

::: lean def:gmap-asymptotic
:::

::: proposition prop:gmap-asymptotic (Direzioni asintotiche)
Siano $k_1 \ge k_2$ le curvature principali in $\mathbf{p}$ con le direzioni principali $\mathbf{e}_1$, $\mathbf{e}_2$.

1. Se $k_1 k_2 > 0$ non ci sono direzioni asintotiche in $\mathbf{p}$. Se $k_1 k_2 < 0$ ce ne sono due, agli angoli $\pm\theta_0$ da $\mathbf{e}_1$ con $\tan^2\theta_0 = -k_1/k_2$, e le direzioni principali dividono a metà gli angoli tra loro. Se esattamente uno tra $k_1$ e $k_2$ è $0$, la sua direzione principale è l'unica direzione asintotica, e se $k_1 = k_2 = 0$ tutte le direzioni sono asintotiche.
2. Una curva regolare su $S$ è una curva asintotica se e solo se $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = 0$ in ogni punto. Dove la sua curvatura non è $0$, questo significa che il suo piano osculatore è il piano tangente a $S$. Ogni segmento di retta contenuto in $S$ è una curva asintotica.
:::

::: proof
La parte 1 è l'@eq:gmap-euler: $k_1\cos^2\theta + k_2\sin^2\theta = 0$ non ha soluzione quando $k_1$ e $k_2$ hanno lo stesso segno, e altrimenti significa $\tan^2\theta = -k_1/k_2$. Per la parte 2, la curvatura normale della curva è $II(\mathbf{T})$ per l'@eq:gmap-kn-second, e in un parametro di lunghezza d'arco è $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = \kappa\cos\theta$. Dove $\kappa \ne 0$ si annulla esattamente quando la normale principale $\mathbf{n}$ appartiene a $T_{\mathbf{p}}S$, cioè quando il piano generato da $\mathbf{T}$ e $\mathbf{n}$ è $T_{\mathbf{p}}S$. Un segmento di retta ha $\boldsymbol{\alpha}'' = \mathbf{0}$.
:::

::: lean prop:gmap-asymptotic
:::

Quindi le generatrici della sella $z = xy$, del paraboloide iperbolico e dell'iperboloide a una falda (@prop:rsf-hyperboloid-ruled) sono curve asintotiche. Su $z = xy$ la carta $(x, y, xy)$ ha $\mathbf{x}_{xx} = \mathbf{x}_{yy} = \mathbf{0}$, quindi $e = g = 0$ in ogni punto, e le curve asintotiche sono esattamente le due famiglie di generatrici. La @fig:gmap-asymptotic le mostra, e accanto a queste le curve asintotiche della metà interna di un toro, che non sono rette.

::: figure fig:gmap-asymptotic {fig=g3-gmap-asymptotic width=1.0}
A sinistra: la sella $z = xy$ e le sue curve asintotiche, le rette $x = \text{cost}$ e $y = \text{cost}$. A destra: il toro con $A = 2$ e $R = 0.8$ e le curve asintotiche della sua metà interna, che soddisfano $du/dv = \pm\sqrt{R/(-\cos v\,(A + R\cos v))}$. Vanno dalla circonferenza superiore a quella inferiore e sono tangenti a tutte e due. La metà esterna non ha direzioni asintotiche.
:::

## Quattro tipi di punti

Il determinante di $W_{\mathbf{p}}$ è $k_1 k_2$. Quando cambia l'orientazione, $W_{\mathbf{p}}$ cambia segno, mentre il determinante di una matrice $2 \times 2$ no. Quindi il segno di $k_1 k_2$ appartiene alla superficie.

::: definition def:gmap-point-types (Punti ellittici, iperbolici, parabolici e piani)
Un punto $\mathbf{p}$ di $S$ è un **punto ellittico** quando $\det W_{\mathbf{p}} > 0$, un **punto iperbolico** quando $\det W_{\mathbf{p}} < 0$, un **punto parabolico** quando $\det W_{\mathbf{p}} = 0$ e $W_{\mathbf{p}} \ne 0$, e un **punto piano** quando $W_{\mathbf{p}} = 0$.
:::

::: lean def:gmap-point-types
:::

Tutti i punti di una sfera sono ellittici, così come il vertice del paraboloide. L'origine della sella $z = xy$ è un punto iperbolico. Tutti i punti di un cilindro sono parabolici e tutti i punti di un piano sono punti piani. Per la @prop:gmap-height un punto piano è un punto in cui la superficie coincide con il suo piano tangente al secondo ordine. La superficie vicino a un punto piano può non essere un piano: la sella della scimmia $z = x^3 - 3xy^2$ della @fig:gmap-monkey ha tutte le derivate seconde uguali a $0$ nell'origine. La sua hessiana in $(r\cos\phi, r\sin\phi)$ ha determinante $-36 r^2$, quindi tutti gli altri suoi punti sono iperbolici.

::: figure fig:gmap-monkey {fig=g3-gmap-monkey width=0.9}
La sella della scimmia $z = x^3 - 3xy^2 = r^3\cos 3\phi$, con un punto piano nell'origine. A sinistra: la superficie con le tre rette per l'origine su cui $z = 0$. A destra: le sue curve di livello $z = \pm 0.1, \pm 0.3, \pm 0.6$ (linea continua per $z > 0$, tratteggiata per $z < 0$), in sei settori di segno alternato.
:::

I quattro tipi di punti corrispondono a quattro figure della seconda forma fondamentale.

## L'indicatrice di Dupin

::: definition def:gmap-dupin (Indicatrice di Dupin)
L'**indicatrice di Dupin** di $S$ in $\mathbf{p}$ è l'insieme dei vettori $\mathbf{w} \in T_{\mathbf{p}}S$ tali che $II_{\mathbf{p}}(\mathbf{w}) = \pm 1$.
:::

::: lean def:gmap-dupin
:::

::: proposition prop:gmap-dupin (La forma dell'indicatrice)
Scrivi $\mathbf{w} = \xi\,\mathbf{e}_1 + \eta\,\mathbf{e}_2$ nelle direzioni principali. Allora l'indicatrice è l'insieme $k_1\xi^2 + k_2\eta^2 = \pm 1$, e:

1. in un punto ellittico è un'ellisse con semiassi $1/\sqrt{\lvert k_1 \rvert}$ e $1/\sqrt{\lvert k_2 \rvert}$ lungo le direzioni principali;
2. in un punto iperbolico è una coppia di iperboli coniugate, i cui asintoti comuni sono le direzioni asintotiche;
3. in un punto parabolico è una coppia di rette parallele, parallele alla direzione asintotica;
4. in un punto piano è vuota.

Per un versore $\mathbf{T}$ con $k_n(\mathbf{T}) \ne 0$, l'indicatrice incontra la semiretta di $\mathbf{T}$ alla distanza $1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$ da $\mathbf{0}$, e la semiretta non la incontra quando $k_n(\mathbf{T}) = 0$.
:::

::: proof
Per il @thm:gmap-euler, $II(\xi\mathbf{e}_1 + \eta\mathbf{e}_2) = k_1\xi^2 + k_2\eta^2$. In un punto ellittico $k_1$ e $k_2$ hanno lo stesso segno, quindi una delle due equazioni non ha soluzione e l'altra è un'ellisse. In un punto iperbolico le due equazioni danno iperboli con asintoti $k_1\xi^2 + k_2\eta^2 = 0$, le direzioni asintotiche della @prop:gmap-asymptotic. In un punto parabolico, diciamo $k_2 = 0 \ne k_1$, l'insieme è $\xi = \pm 1/\sqrt{\lvert k_1 \rvert}$. In un punto piano $II = 0$. Infine $II(r\mathbf{T}) = r^2 k_n(\mathbf{T})$, che vale $\pm 1$ per $r = 1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$.
:::

::: lean prop:gmap-dupin
:::

L'indicatrice ha un significato diretto. Per l'@eq:gmap-height, un piano parallelo a $T_{\mathbf{p}}S$ alla piccola altezza $\varepsilon$ incontra $S$ vicino a $\mathbf{p}$ in una curva vicina all'insieme $\frac12 II_{\mathbf{p}}(\mathbf{w}) = \varepsilon$. Questa è l'indicatrice dilatata di $\sqrt{2\lvert\varepsilon\rvert}$, la parte con $+1$ quando $\varepsilon > 0$ e la parte con $-1$ quando $\varepsilon < 0$. Quindi l'indicatrice è la forma delle sezioni sottili della superficie parallele al suo piano tangente, come nella @fig:gmap-dupin.

::: figure fig:gmap-dupin {fig=g3-gmap-dupin width=1.0}
L'indicatrice di Dupin $k_1\xi^2 + k_2\eta^2 = \pm 1$ in coordinate principali. (a) Un punto ellittico con $k_1 = 2$, $k_2 = 1$. (b) Un punto iperbolico con $k_1 = 1$, $k_2 = -2$, con le direzioni asintotiche tratteggiate. (c) Un punto parabolico con $k_1 = 1$, $k_2 = 0$. (d) Il punto piano della sella della scimmia, dove l'indicatrice è vuota e le cubiche $x^3 - 3xy^2 = \pm 1$ descrivono al suo posto le sezioni.
:::

::: check chk:gmap-lines
1. Trova le direzioni asintotiche in un punto con $k_1 = 3$ e $k_2 = -1$.
2. Classifica i punti del grafico $z = x^2 + y^3$.
:::
