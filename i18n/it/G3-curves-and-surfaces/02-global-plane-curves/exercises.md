---
title: Esercizi
source: content/G3-curves-and-surfaces/02-global-plane-curves/exercises.md
source_hash: "bce84591"
translator: agent
reviewed_by: ""
---

::: exercise exr:gpc-ellipse-vertices {level=1}
Sia $a > b > 0$. Trova il valore massimo e il valore minimo della curvatura orientata dell'ellisse $x^2/a^2 + y^2/b^2 = 1$, percorsa in senso antiorario, e i raggi delle circonferenze osculatrici nei suoi quattro vertici. Per quale ellisse il valore massimo è $4$ volte il minimo?
:::

::: exercise exr:gpc-limacon-index {level=1}
Trova l'indice di rotazione della limaçon $(b + \cos t)(\cos t, \sin t)$, $0 \le t \le 2\pi$, per $b = 2$, con il metodo dell'@ex:gpc-index-examples. Disegna la curva per $b = \frac12$ e per $b = 2$, e segna i punti in cui la tangente è orizzontale.
:::

::: exercise exr:gpc-rounded-triangle {level=1}
Sia $P$ un poligono convesso di perimetro $p$ e area $a$, e sia $C_\rho$ il bordo dell'insieme dei punti a distanza al più $\rho > 0$ da $P$. È formato da segmenti paralleli ai lati di $P$ e di archi di circonferenza di raggio $\rho$ nei vertici.

1. Dimostra che $C_\rho$ è una curva convessa di classe $C^1$ con curvatura totale $2\pi$, sommando gli angoli degli archi.
2. Dimostra che $C_\rho$ ha lunghezza $p + 2\pi\rho$ e delimita l'area $a + p\rho + \pi\rho^2$.
3. Verifica la disuguaglianza isoperimetrica per $C_\rho$ quando $P$ è il quadrato di lato $1$.
:::

::: exercise exr:gpc-reflection-sign {level=2}
Sia $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ un moto rigido del piano, con $Q$ una matrice ortogonale $2 \times 2$.

1. Dimostra che $QJ = (\det Q)\,JQ$.
2. Dimostra che la curva $M \circ \boldsymbol{\beta}$ ha curvatura orientata $(\det Q)\,\kappa_s$.
3. Dimostra che una curva chiusa e la sua immagine speculare hanno indici di rotazione opposti.
:::

::: exercise exr:gpc-rectangle-ratio {level=2}
1. Dimostra che un rettangolo di lati $a$ e $b$ ha rapporto isoperimetrico $\pi ab/(a + b)^2$, e che questo rapporto è massimo per il quadrato.
2. Dimostra che una curva chiusa di lunghezza $L$ che delimita l'area $A$ non è contenuta in nessun disco di raggio minore di $\sqrt{A/\pi}$, ed è contenuta in un disco di raggio $L/2$.
:::

::: exercise exr:gpc-closed-condition {level=2}
Sia $\kappa$ una funzione continua di periodo $L$, e sia $\boldsymbol{\beta}$ la curva dell'@eq:gpc-rebuild con $s_0 = 0$.

1. Dimostra che se $\boldsymbol{\beta}$ è chiusa di periodo $L$, allora $\int_0^L \kappa\,ds$ è un multiplo di $2\pi$.
2. Mostra con $\kappa = 0$ che la condizione della parte 1 non rende $\boldsymbol{\beta}$ chiusa.
3. Dimostra che $\boldsymbol{\beta}$ è chiusa di periodo $L$ se e solo se $\int_0^L \kappa\,ds = 2\pi n$ per un intero $n$ e $\int_0^L \mathbf{e}(\theta(s))\,ds = \mathbf{0}$.
4. Sia $\kappa(s) = 1 + c\cos s$ con $\lvert c \rvert < 1$ e $L = 2\pi$. Dimostra che $\boldsymbol{\beta}$ è chiusa solo per $c = 0$. Usa il @lem:gpc-moment e il @thm:gpc-four-vertex.
:::

::: exercise exr:gpc-parallel-curve {level=2}
Sia $\boldsymbol{\beta}$ un ovale di lunghezza $L$ con curvatura orientata $\kappa_s$, e sia $r > 0$. La curva [parallela]{.idx} a distanza $r$ è $\boldsymbol{\beta}_r = \boldsymbol{\beta} - r\,J\mathbf{T}$, all'esterno dell'ovale.

1. Dimostra che $\boldsymbol{\beta}_r$ è regolare con velocità $1 + r\kappa_s$ e curvatura orientata $\kappa_s/(1 + r\kappa_s)$.
2. Dimostra che $\boldsymbol{\beta}_r$ ha lunghezza $L + 2\pi r$.
3. Per quali valori di $r$ la curva parallela interna $\boldsymbol{\beta} + r\,J\mathbf{T}$ è regolare?
:::

::: exercise exr:gpc-curvature-bound {level=2}
1. Una curva chiusa nello spazio ha $\kappa \le 1/R$ ovunque. Dimostra che la sua lunghezza è almeno $2\pi R$.
2. Una curva chiusa piana di classe $C^2$ ha indice di rotazione $n \ne 0$ e $\lvert \kappa_s \rvert \le 1/R$. Dimostra che la sua lunghezza è almeno $2\pi R\lvert n \rvert$.
3. Dimostra che in tutti e due i casi l'uguaglianza è possibile.
:::

::: exercise exr:gpc-epicycle-proof {level=3}
Sia $k \ne 1$ un intero con $k \ne 0$, sia $a > 0$ con $a\lvert k \rvert \ne 1$, e sia $\boldsymbol{\gamma}(t) = e^{it} + a\,e^{ikt}$ in notazione complessa, per $0 \le t \le 2\pi$.

1. Dimostra che $\boldsymbol{\gamma}$ è regolare.
2. Dimostra che il suo indice di rotazione è $1$ se $a\lvert k \rvert < 1$ e $k$ se $a\lvert k \rvert > 1$.
3. Quale indice ha $e^{-it} + 0.4\,e^{2it}$, la quarta curva della @fig:gpc-rotation?
:::

::: exercise exr:gpc-hemisphere-sharp {level=3}
1. Trova una curva chiusa di classe $C^1$ su $S^2$ di lunghezza $2\pi$ che non è contenuta in nessun emisfero aperto.
2. Dimostra che una curva chiusa su $S^2$ non è contenuta in nessun emisfero aperto se e solo se incontra ogni circonferenza massima. Concludi che una curva chiusa su $S^2$ che incontra ogni circonferenza massima ha lunghezza almeno $2\pi$.
3. Calcola numericamente la curvatura totale della curva chiusa nello spazio $(\cos t, \sin t, c\sin 2t)$ per $c = 0.1$ e $c = 1$, e confrontala con $2\pi$.
:::

::: exercise exr:gpc-wirtinger {level=3}
Siano $f(s) = \sum_{k=-N}^{N} c_k e^{iks}$ e $g(s) = \sum_{k=-N}^{N} d_k e^{iks}$ polinomi trigonometrici a coefficienti complessi.

1. Dimostra la formula di Parseval $\frac{1}{2\pi}\int_0^{2\pi} \overline{f}\,g\,ds = \sum \overline{c_k}\,d_k$.
2. Dimostra la disuguaglianza di Wirtinger: se $c_0 = 0$, allora $\int_0^{2\pi} \lvert f' \rvert^2\,ds \ge \int_0^{2\pi} \lvert f \rvert^2\,ds$, con uguaglianza se e solo se $f = c_1 e^{is} + c_{-1}e^{-is}$.
3. Hurwitz dimostrò che la formula della parte 1 vale per tutte le funzioni limitate e integrabili di periodo $2\pi$, con le somme sostituite da serie di coefficienti di Fourier [@hurwitz1902, Nr. 1]. Usa questo risultato. Sia $z(s) = x(s) + iy(s)$ una curva chiusa semplice positivamente orientata di classe $C^1$ con velocità unitaria e lunghezza $2\pi$, con coefficienti di Fourier $c_k$. Dimostra che $z'$ ha coefficienti $ikc_k$, che $\sum k^2\lvert c_k \rvert^2 = 1$, e che l'area è $A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds = \pi\sum k\lvert c_k \rvert^2$.
4. Concludi che $A \le \pi$, che è l'@eq:gpc-isoperimetric per $L = 2\pi$, con uguaglianza solo per una circonferenza. Questa è la dimostrazione di Hurwitz.
:::

::: exercise exr:gpc-limacon-vertices {level=3}
1. Sia $\boldsymbol{\gamma}(t) = r(t)(\cos t, \sin t)$ con $r > 0$ di classe $C^2$. Dimostra che la sua curvatura orientata è $(r^2 + 2r'^2 - rr'')/(r^2 + r'^2)^{3/2}$.
2. Ricava @eq:gpc-limacon-curvature e la formula per $d\kappa_s/dt$ nella @sec:gpc-four-vertex.
3. Dimostra che per $b > 2$ la limaçon è un ovale con esattamente quattro vertici, e trovale. Che cosa accade per $1 < b < 2$?
:::

::: exercise exr:gpc-rotation-compute {level=2 compute=true}
Usa il programma dell'@alg:gpc-rotation-index sulle curve $e^{it} + a\,e^{3it}$ per $a = 0.2$, $0.3$ e $0.5$, campionate con $2000$ punti. Confronta gli indici con quelli dell'@exr:gpc-epicycle-proof. Poi trova, con due cifre decimali, il valore di $a$ vicino al quale il programma sbaglia con $100$ punti, e spiega perché.
:::

::: exercise exr:gpc-lean {level=2 lean=true}
La circonferenza con $\kappa_s = 1$ si chiude dopo l'arco di lunghezza $2\pi$, e la sua curvatura totale è $2\pi$. In Mathlib, `∫ s in a..b, f s` è l'integrale di `f` su $[a, b]$, e `Real.pi` è $\pi$. Completa la dimostrazione dei tre integrali alla base di questo enunciato.

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  sorry
```

Come sono correlati i primi due integrali all'@eq:gpc-rebuild?
:::

::: lean exr:gpc-lean
:::

::: exercise exr:gpc-hopf-paper {level=4 source=hopf1935}
Leggi il Nr. 1 e il Nr. 2 dell'articolo di Hopf sull'Umlaufsatz [@hopf1935]. Hopf dimostra il sollevamento per un'applicazione su un insieme stellato rispetto a un punto. Confronta la sua dimostrazione con quella del @thm:gpc-lifting, e spiega come il suo triangolo e la partenza da un punto più basso corrispondono alla dimostrazione del @thm:gpc-hopf. A chi attribuisce Hopf il teorema, e chi menziona come autore del primo enunciato esplicito con dimostrazione?
:::

::: exercise exr:gpc-whitney-paper {level=4 source=whitney1937}
Leggi l'articolo di Whitney [@whitney1937]. Enuncia il suo Teorema 1 e il suo Teorema 2 sulle curve che incontrano se stesse solo in incroci semplici, e spiega perché dal Teorema 2 segue il @thm:gpc-hopf. Verifica il Teorema 2 sulla figura a otto e sulla limaçon dell'@ex:gpc-index-examples.
:::

::: exercise exr:gpc-hurwitz-paper {level=4 source=hurwitz1902}
Leggi il Nr. 2 e il Nr. 6 dell'articolo di Hurwitz [@hurwitz1902]. Scrivi le sue formule per $L^2$ e per l'area $F$ in termini di coefficienti di Fourier nella notazione dell'@exr:gpc-wirtinger. Per quali curve funziona la sua dimostrazione nel Nr. 2, e che cosa aggiunge il Nr. 6?
:::

::: exercise exr:gpc-four-vertex-survey {level=4 source=deturck2006}
Leggi le Sezioni da 1 a 3 della rassegna [@deturck2006] di DeTurck, Gluck, Pomerleano e Vick. Spiega la dimostrazione di Osserman del teorema dei quattro vertici: perché la curva incontra la circonferenza più piccola che la contiene in almeno due punti o in un arco, e perché ogni pezzo dà due vertici? Confronta l'uso di una circonferenza con l'uso di una retta nella dimostrazione del @thm:gpc-four-vertex.
:::
