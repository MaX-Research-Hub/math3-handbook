---
title: Intrinseco ed estrinseco
source: content/G3-curves-and-surfaces/07-theorema-egregium/06-egr-intrinsic.md
source_hash: "1c9f638d"
translator: agent
reviewed_by: ""
---

Il Theorema Egregium divide le quantità di una superficie in due categorie. Alcune si possono misurare da un abitante della superficie, che conosce le lunghezze delle curve sulla superficie e nulla dello spazio attorno. Per altre serve lo spazio. Questa sezione rende precisa questa distinzione, la applica alle quantità dei Capitoli da 3 a 6, e poi elimina del tutto lo spazio: una superficie può essere data soltanto dalla sua prima forma fondamentale.

## Le due categorie

::: definition def:egr-intrinsic (Proprietà intrinseca)
Supponi che una quantità sia assegnata per ogni superficie regolare, come funzione sulla superficie o come numero per ogni regione. È una **proprietà intrinseca** quando ogni isometria locale la conserva. Cioè, se $\boldsymbol{\varphi} \colon V \to \bar S$ è un'isometria locale, la quantità di $\bar S$ in $\boldsymbol{\varphi}(\mathbf{p})$ è uguale alla quantità di $S$ in $\mathbf{p}$. Una quantità che non è intrinseca è [estrinseca]{.idx}.
:::

::: lean def:egr-intrinsic
:::

Per il @thm:ffm-isometry-criterion un'isometria locale è un'applicazione che conserva $E$, $F$, $G$ in carte corrispondenti. Quindi una quantità è intrinseca quando esiste una regola che la calcola in ogni carta a partire da $E$, $F$, $G$ e dalle loro derivate, e la regola è la stessa per tutte le superfici. Le lunghezze delle curve, gli angoli tra curve e le aree delle regioni sono intrinseche per il Capitolo 4. I simboli di Christoffel di una carta sono intrinseci per la @prop:egr-christoffel-formulas, e la curvatura gaussiana per il @thm:egr-theorema-egregium. Per dimostrare che una quantità è estrinseca, basta una coppia di superfici localmente isometriche su cui la quantità sia diversa. Il piano e il cilindro sono una coppia di questo tipo per la normale $\mathbf{N}$, le curvature principali e la curvatura media.

::: example ex:egr-sorting (Le quantità dei Capitoli da 3 a 6)
La tabella classifica le quantità dei capitoli precedenti, e la @fig:egr-intrinsic mostra come dipendono una dall'altra. Ogni voce della colonna destra differisce sul piano e sul cilindro, o sul catenoide e sull'elicoide della @fig:egr-helicoid-catenoid. Lì le curve asintotiche di una superficie diventano le linee di curvatura dell'altra.

| Intrinseco | Estrinseco |
| --- | --- |
| lunghezza di una curva, distanza lungo la superficie | la normale unitaria $\mathbf{N}$ e l'applicazione di Gauss |
| angolo tra due curve | la seconda forma fondamentale $e$, $f$, $g$ |
| area di una regione | le curvature principali $k_1$, $k_2$ e le direzioni |
| $E$, $F$, $G$ in carte corrispondenti | la curvatura media $H$ |
| i simboli di Christoffel $\Gamma^k_{ij}$ | la curvatura normale di una curva |
| la curvatura gaussiana $K$ e $\iint K\,dA$ | linee di curvatura e curve asintotiche |
| coordinate isoterme e ortogonali | ombelichi, e il tipo di un punto quando $K = 0$ |

Il tipo di un punto quando $K \ne 0$ è intrinseco, poiché è il segno di $K$. Quando $K = 0$, il piano ha punti piani e il cilindro ha punti parabolici, quindi quella parte è estrinseca.
:::

::: figure fig:egr-intrinsic {fig=g3-egr-intrinsic width=1.0}
Le quantità di una superficie e i dati da cui vengono. Quelle intrinseche (a sinistra) vengono da $E$, $F$, $G$; le frecce mostrano le formule che le calcolano. Quelle estrinseche (a destra) richiedono anche $e$, $f$, $g$. La curvatura gaussiana ha due frecce: una dall'operatore di forma, come nel Capitolo 6, e una dai simboli di Christoffel, l'equazione di Gauss di questo capitolo.
:::

## Superfici date da una metrica

Le quantità intrinseche richiedono soltanto $E$, $F$, $G$. Possiamo quindi definirle per tre funzioni che non vengono da nessuna applicazione nello spazio.

::: definition def:egr-abstract-metric (Superficie astratta)
Una **superficie astratta** data da una metrica è un insieme aperto $U \subseteq \mathbb{R}^2$ con tre funzioni lisce $E$, $F$, $G$ su $U$ tali che $E > 0$ e $EG - F^2 > 0$. Scriviamo la metrica come $ds^2 = E\,du^2 + 2F\,du\,dv + G\,dv^2$. La lunghezza di una curva $\mathbf{c}(t) = (u(t), v(t))$, l'angolo tra due curve e l'area di una regione sono date dalle formule del Capitolo 4. I simboli di Christoffel sono dati dall'@eq:egr-christoffel-systems, e la curvatura gaussiana dall'@eq:egr-brioschi.
:::

::: lean def:egr-abstract-metric
:::

Una superficie regolare con una carta $\mathbf{x} \colon U \to S$ determina una superficie astratta su $U$, e le due hanno le stesse quantità intrinseche. Una superficie astratta può non venire da una superficie nello spazio. Quando viene dallo spazio, la carta $\mathbf{x}$ con $\mathbf{x}_u \cdot \mathbf{x}_u = E$, $\mathbf{x}_u \cdot \mathbf{x}_v = F$, $\mathbf{x}_v \cdot \mathbf{x}_v = G$ è un'immersione isometrica della metrica in $\mathbb{R}^3$. Il teorema di Bonnet dice quando ce n'è una con una seconda forma assegnata. Ecco tre superfici astratte che il resto del libro usa.

::: example ex:egr-half-plane (Il semipiano con ds² = (du² + dv²)/v²)
Sia $U = \{ (u, v) : v > 0 \}$ con $E = G = 1/v^2$ e $F = 0$. Le coordinate sono isoterme con $\lambda = v^{-2}$, quindi $\log\lambda = -2\log v$ e $\Delta(\log\lambda) = 2/v^2$. Per l'@eq:egr-isothermal,
$$ K = -\frac{2/v^2}{2/v^2} = -1 $$
in tutti i punti. Il Capitolo 12 chiama questa superficie astratta il piano iperbolico, e lì il teorema di Hilbert dimostra che nessuna superficie regolare nello spazio è isometrica a tutto il piano iperbolico.
:::

::: example ex:egr-flat-torus (Il toro piatto)
Prendi $U = \mathbb{R}^2$ con $E = G = 1$ e $F = 0$, e considera come lo stesso punto due punti con coordinate che differiscono per un vettore a coordinate intere. La metrica non cambia sotto questi spostamenti, quindi lunghezze, angoli, aree e $K$ hanno senso sul quoziente, il quadrato unitario con lati opposti incollati. Poiché $E$, $F$, $G$ sono costanti, tutti i simboli di Christoffel sono $0$ e $K = 0$. Il quoziente è compatto. Per il @cor:gcv-no-compact-nonpositive, nessuna superficie regolare compatta ha $K \le 0$ in tutti i punti. Quindi nessuna superficie regolare nello spazio è isometrica al toro piatto, anche se la metrica è la più semplice possibile. Il toro di rotazione dell'@eq:gmap-torus è lo stesso spazio con un'altra metrica, con $K > 0$ all'esterno e $K < 0$ all'interno.
:::

::: example ex:egr-cone-metric (Una metrica piatta in due modi)
La metrica $ds^2 = du^2 + u^2\,dv^2$ con $u > 0$ ha $K = 0$ per l'@eq:egr-orthogonal, poiché $E_v = 0$ e $G_u/\sqrt{EG} = 2u/u = 2$ è costante. È la metrica del piano in coordinate polari. Con $v$ in un intervallo di lunghezza $2\pi\sin\alpha$, la stessa formula descrive un cono con semiapertura $\alpha$, tagliato lungo una retta per il vertice e srotolato. Il cono e il piano sono localmente isometrici, come mostra la @fig:egr-opening. Attorno al vertice differiscono: una piccola circonferenza attorno al vertice del cono ha lunghezza $2\pi\sin\alpha \cdot u$, non $2\pi u$. Il Capitolo 9 misura questo difetto con il teorema di Gauss-Bonnet.
:::

Il punto di vista intrinseco dà un modo di calcolare su una superficie che non usa affatto lo spazio, ed è quello che il Capitolo 8 adotta per le geodetiche. Gauss lo adottò nel 1827, e Riemann lo estese a un numero qualsiasi di dimensioni nel 1854. In G8 una varietà riemanniana è uno spazio formato incollando superfici astratte come queste, o i loro analoghi in dimensioni superiori, con cambi di coordinate isometrici.

::: check chk:egr-intrinsic
1. La lunghezza del bordo di una regione è intrinseca? La curvatura totale $\iint_R K\,dA$ di una regione $R$?
2. Calcola $K$ per la metrica $ds^2 = du^2 + \cosh^2 u\,dv^2$, e per $ds^2 = du^2 + \sin^2 u\,dv^2$ con $0 < u < \pi$.
:::
