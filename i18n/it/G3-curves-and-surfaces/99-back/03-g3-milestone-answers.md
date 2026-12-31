---
title: Soluzioni della verifica intermedia
source: content/G3-curves-and-surfaces/99-back/03-g3-milestone-answers.md
source_hash: "e78a3d60"
translator: agent
reviewed_by: ""
---

Queste sono le soluzioni della @sec:g3-milestone-check. Dopo ogni soluzione, tra parentesi trovi le sezioni da rileggere. Va bene anche una dimostrazione diversa, se è corretta. I segni della curvatura normale e delle curvature principali dipendono dalla scelta della normale unitaria, quindi una soluzione con il segno opposto è giusta lo stesso se dice quale normale usa.

## Curve

1. Qui $\boldsymbol{\gamma}'(1) = (1, 2, 3)$, $\boldsymbol{\gamma}''(1) = (0, 2, 6)$ e $\boldsymbol{\gamma}'''(1) = (0, 0, 6)$. Allora $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$, di lunghezza $\sqrt{76} = 2\sqrt{19}$, e $\lVert\boldsymbol{\gamma}'\rVert = \sqrt{14}$. Quindi $\kappa = 2\sqrt{19}/14^{3/2} \approx 0.166$. Il determinante delle tre derivate è $(6, -6, 2) \cdot (0, 0, 6) = 12$, quindi $\tau = 12/76 = 3/19$. (@sec:scv-any-parameter.)
2. Con $x = 3\cos t$ e $y = \sin t$ otteniamo $x'y'' - y'x'' = 3$ e $x'^2 + y'^2 = 9\sin^2 t + \cos^2 t$. Quindi $\kappa_s = 3/(9\sin^2 t + \cos^2 t)^{3/2}$. Il valore massimo è $3$, in $(\pm 3, 0)$, e il minimo è $1/9$, in $(0, \pm 1)$. Questi quattro punti sono i vertici, come vuole il teorema dei quattro vertici. L'integrale vale $2\pi$, per il teorema della rotazione delle tangenti, perché l'ellisse è semplice e percorsa in senso antiorario. (@sec:gpc-signed, @sec:gpc-turning-tangents, @sec:gpc-four-vertex.)
3. No. La disuguaglianza isoperimetrica $L^2 \ge 4\pi A$ darebbe $36 \ge 12\pi \approx 37.7$, che è falso. (@sec:gpc-isoperimetric.)

## Superfici e loro forme

4. Qui $\mathbf{x}_u = (-v\sin u, v\cos u, 1)$ e $\mathbf{x}_v = (\cos u, \sin u, 0)$. Quindi $E = 1 + v^2$, $F = 0$ e $G = 1$. L'area è $\int_0^{2\pi}\int_0^1 \sqrt{1 + v^2}\,dv\,du = \pi\bigl(\sqrt2 + \ln(1 + \sqrt2)\bigr) \approx 7.21$. (@sec:ffm-definition, @sec:ffm-area.)
5. Nell'origine il gradiente di $xy$ è $0$, quindi $E = G = 1$, $F = 0$, e la seconda forma fondamentale è l'hessiana: $e = 0$, $f = 1$, $g = 0$ per la normale verso l'alto. L'operatore di forma ha matrice $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. I suoi autovalori sono le curvature principali $1$ e $-1$, nelle direzioni $(1, 1)/\sqrt2$ e $(1, -1)/\sqrt2$. Quindi $K = -1$ e $H = 0$. La curvatura normale $\cos^2\theta\,\kappa_1 + \sin^2\theta\,\kappa_2$ è $0$ nelle direzioni $(1, 0)$ e $(0, 1)$, lungo le due rette che stanno nella superficie. (@sec:gmap-shape-operator, @sec:gmap-principal, @sec:gcv-graphs.)
6. Con $A = 2$ e $R = 1$ nell'@eq:gcv-torus, $K = \cos v/(2 + \cos v)$. È positiva nella metà esterna $\cos v > 0$, negativa nella metà interna $\cos v < 0$, e $0$ sulle circonferenze superiore e inferiore $v = \pm\pi/2$. La funzione $c \mapsto c/(2 + c)$ è crescente, quindi il valore massimo è $1/3$, sull'equatore esterno, e il valore minimo è $-1$, sull'equatore interno. Sull'equatore esterno le curvature principali sono $1$, lungo il meridiano di raggio $1$, e $1/3$, lungo il parallelo di raggio $3$. Il loro prodotto è $K = 1/3$. (@sec:gcv-definitions, @sec:gcv-revolution.)

## Geometria intrinseca

7. Poiché $E = 1$ e $F = 0$, il @thm:egr-orthogonal dà $K = -(\sqrt G)_{uu}/\sqrt G = -\cosh u/\cosh u = -1$. Un pezzo del piano ha $K = 0$ e un'isometria conserva $K$ per il Theorema Egregium, quindi nessun pezzo di questa superficie è isometrico a un pezzo del piano. Per il teorema di Minding, è localmente isometrica alla pseudosfera e a $\mathbb{H}$. (@sec:egr-theorem, @sec:ccs-minding.)
8. Sulla sfera unitaria un parallelo alla latitudine $\phi$ ha raggio $r = \cos\phi$. La relazione di Clairaut dice che $r\cos\theta$ è costante lungo la geodetica, dove $\theta$ è l'angolo con il parallelo. All'inizio $r = 1$ e $\theta = 30^\circ$, quindi la costante è $\cos 30^\circ$. Nel punto più alto la geodetica è tangente a un parallelo, quindi $\theta = 0$ e $\cos\phi = \cos 30^\circ$. La latitudine massima è $30^\circ$. La geodetica è una circonferenza massima il cui piano forma un angolo di $30^\circ$ con il piano dell'equatore, e anche questa circonferenza raggiunge la latitudine $30^\circ$. (@sec:geo-clairaut.)
9. La circonferenza geodetica di raggio $\rho$ centrata nel polo è il parallelo con angolo polare $\rho$. Quindi $C(\rho) = 2\pi\sin\rho$ e $A(\rho) = 2\pi(1 - \cos\rho)$. Poiché $\sin\rho = \rho - \rho^3/6 + O(\rho^5)$, otteniamo $2\pi\rho - C(\rho) = \pi\rho^3/3 + O(\rho^5)$. Quindi $3(2\pi\rho - C)/(\pi\rho^3) \to 1 = K$. Nello stesso modo $12(\pi\rho^2 - A)/(\pi\rho^4) \to 1$. (@sec:geo-polar-curvature.)
10. La sfera di raggio $2$ ha $K = 1/4$. L'eccesso angolare è $\pi/2 + 2\pi/3 - \pi = \pi/6$. Per il teorema di Gauss-Bonnet locale, l'eccesso è uguale a $\iint K\,dA = A/4$, quindi l'area è $2\pi/3$. (@sec:lgb-triangles.)

## Superfici speciali

11. Qui $\mathbf{x}_u = (-\cosh v\sin u, \cosh v\cos u, 0)$ e $\mathbf{x}_v = (\sinh v\cos u, \sinh v\sin u, 1)$. Quindi $E = G = \cosh^2 v$ e $F = 0$. Il prodotto vettoriale è $\cosh v\,(\cos u, \sin u, -\sinh v)$, quindi $N = (\cos u, \sin u, -\sinh v)/\cosh v$. Allora $e = -1$, $f = 0$ e $g = 1$. Quindi $H = (eG + gE)/(2EG) = 0$ e $K = -1/\cosh^4 v$. La curvatura totale è $\int_0^{2\pi}\int_{-\infty}^{\infty} -\cosh^{-2} v\,dv\,du = -4\pi$. La terza componente di $N$ è $-\tanh v$, che assume ogni valore in $(-1, 1)$ una sola volta. Quindi l'applicazione di Gauss ricopre una sola volta la sfera senza i due poli, e la sua area $4\pi$ è il valore assoluto della curvatura totale. (@sec:msf-examples, @sec:msf-gauss-map.)
12. Sull'asse $v$ la lunghezza d'arco è $dv/v$, quindi la lunghezza è $\int_1^2 dv/v = \ln 2$. Un triangolo geodetico in $\mathbb{H}$ ha area $\pi$ meno la somma dei suoi angoli, perché $K = -1$. L'area è $\pi - (\pi/2 + \pi/4 + \pi/6) = \pi/12$. (@sec:ccs-hyperbolic-plane, @sec:lgb-triangles.)

## Il traguardo

13. L'ellissoide è diffeomorfo alla sfera, quindi $\chi = 2$, e il teorema di Gauss-Bonnet dà $\iint K\,dA = 4\pi$. Una superficie diffeomorfa al toro ha $\chi = 0$, quindi $\iint_S K\,dA = 0$. Nel punto di $S$ più lontano dall'origine vale $K > 0$, per il @thm:gcv-compact-elliptic. Se fosse $K \ge 0$ in tutti i punti, l'integrale sarebbe positivo, poiché $K$ è continua e positiva in un intorno di quel punto. Quindi $K < 0$ in qualche punto. (@sec:ggb-theorem, @sec:gcv-compact.)
14. Contiamo le coppie formate da un vertice e da un triangolo che lo contiene: $3F = 6V$, quindi $F = 2V$. Ogni spigolo appartiene a due triangoli, quindi $2E = 3F$ e $E = 3V$. Quindi $\chi = V - E + F = 0$. La superficie è un toro, di genere $1$, e $\iint_S K\,dA = 0$. Un esempio è il toro a sette vertici della @sec:ggb-triangulations. Con cinque triangoli in ogni vertice abbiamo $F = 5V/3$ e $E = 5V/2$, quindi $\chi = V/6 > 0$. Una superficie compatta, connessa e orientabile con $\chi > 0$ è una sfera, quindi $\chi = 2$, $V = 12$ e $\iint_S K\,dA = 4\pi$. Un esempio è l'icosaedro. (@sec:ggb-euler-characteristic, @sec:ggb-genus.)
15. Il genere $2$ dà $\chi = 2 - 2g = -2$, quindi $\iint_S K\,dA = -4\pi$. Per il teorema di Poincaré-Hopf gli indici degli zeri di un campo vettoriale hanno somma $\chi = -2$. Un campo senza zeri darebbe somma $0$, quindi ogni campo vettoriale su $S$ ha uno zero. Se ogni zero ha indice $-1$, gli zeri sono esattamente $2$. Per il teorema di Gauss-Bonnet discreto, i difetti angolari della maglia hanno somma $2\pi\chi = -4\pi$. (@sec:ggb-genus, @sec:ggb-poincare-hopf, @sec:ggb-discrete.)
