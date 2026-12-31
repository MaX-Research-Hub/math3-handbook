---
title: Soluzioni
source: content/G3-curves-and-surfaces/02-global-plane-curves/solutions.md
source_hash: "93e07edc"
translator: agent
reviewed_by: ""
---

## Verifica

::: answer chk:gpc-signed
1. Per $(t, t^2)$ vale $\boldsymbol{\gamma}' = (1, 2t)$ e $\boldsymbol{\gamma}'' = (0, 2)$, quindi il determinante è $2$ e in $t = 0$, dove la velocità è $1$, vale $\kappa_s = 2$. Per $(t, -t^2)$ è $-2$: la prima parabola gira a sinistra, la seconda a destra.
2. $\theta(s) = \arctan s$, quindi $\mathbf{e}(\theta) = (1, s)/\sqrt{1 + s^2}$. Allora $\int_0^s du/\sqrt{1 + u^2} = \operatorname{arsinh} s$ e $\int_0^s u\,du/\sqrt{1 + u^2} = \sqrt{1 + s^2} - 1$. Ponendo $x = \operatorname{arsinh} s$ si ottiene $s = \sinh x$ e $y = \cosh x - 1$.
3. I valori $0.3 + 2\pi k$ per $k$ interi, poiché due funzioni angolo differiscono di un multiplo intero di $2\pi$.
:::

::: answer chk:gpc-rotation-index
1. $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-3\sin t, -\cos t), (-3\cos t, \sin t)\big) = -3$, quindi $\kappa_s < 0$ ovunque e l'indice è negativo per l'@eq:gpc-index-integral. La curva è l'immagine speculare di $(3\cos t, \sin t)$ rispetto all'asse $x$, che ha indice $1$, quindi l'indice è $-1$.
2. $2\pi n = \int_0^{10} \kappa_s\,ds \le 5 < 2\pi$, quindi $n < 1$ e $n$ è un numero intero.
3. Per $u = 0$ la curva è il punto costante $\mathbf{0}$, con $\boldsymbol{\gamma}_0' = \mathbf{0}$, quindi non è regolare.
:::

::: answer chk:gpc-turning-tangents
1. La figura a otto passa per l'origine due volte, in $t = 0$ e $t = \pi$. Quindi $\boldsymbol{\beta}(s_2) = \boldsymbol{\beta}(s_1)$ in un punto di $\Delta$ fuori dalla diagonale, il terzo caso dell'@eq:gpc-secant divide per $0$, e il @lem:gpc-secant non vale.
2. Per il @thm:gpc-hopf l'indice è $\pm 1$, e per l'@eq:gpc-index-integral ha il segno di $\int \kappa_s\,ds > 0$.
3. Un quadrato percorso in senso orario ruota a destra di $\pi/2$ a ogni vertice, quindi ogni $\varepsilon_i = -\pi/2$. I lati non ruotano, e la somma è $4 \cdot (-\pi/2) = -2\pi$.
:::

::: answer chk:gpc-convex
1. La curva è semplice, e $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = \det\big((-\sin t, 2\cos t), (-\cos t, -2\sin t)\big) = 2 > 0$, quindi $\kappa_s > 0$ e la curva è convessa.
2. I segmenti hanno $\kappa_s = 0$. Ogni semicirconferenza ha $\kappa_s = 1$ su una lunghezza $\pi$. Il totale è $2\pi$, come prevede il @cor:gpc-plane-total per una curva convessa, benché la curva sia solo di classe $C^1$.
3. Per il @thm:gpc-fenchel, $2\pi \le \int_0^L \kappa\,ds \le L$.
:::

::: answer chk:gpc-isoperimetric
1. Il rettangolo ha $A = 2$, $L = 6$ e $Q = 8\pi/36 = 2\pi/9 \approx 0.698$. Il triangolo equilatero ha $Q_3 = \pi/(3\tan(\pi/3)) = \pi/(3\sqrt3) \approx 0.605$.
2. $A \le L^2/4\pi = 10\,000/4\pi \approx 795.8$ m², raggiunto da un cerchio di raggio $50/\pi \approx 15.9$ m.
3. I valori $x(0) = r$ e $x(s_1) = -r$ rendono $\bar y$ continua, poiché $\bar y = 0$ in tutti e due i punti in cui si cambia formula, e rendono i due integrali uguali a $F(r) - F(-r) = \pi r^2/2$.
:::

::: answer chk:gpc-four-vertex
1. Tra due vertici vicini $\kappa_s'$ è continua e non è $0$, quindi ha un solo segno. Una volta attorno alla curva il segno torna a quello iniziale, quindi il numero di cambi è pari.
2. Per $b > 1$ l'indice è $1$, poiché $\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$ e $b + e^{it}$ resta nel semipiano destro. Il numeratore dell'@eq:gpc-limacon-curvature ha il suo valore minimo $b^2 - 3b + 2 = (b - 1)(b - 2)$ in $t = \pi$. Quindi la limaçon è un ovale esattamente per $b > 2$.
3. Per $(t, t^4)$, $\kappa_s = 12t^2/(1 + 16t^6)^{3/2}$, con $d\kappa_s/dt = 24t(1 - 56t^6)/(1 + 16t^6)^{5/2}$. I vertici sono in $t = 0$ e $t = \pm 56^{-1/6}$. La curva non è chiusa, quindi il teorema non la riguarda.
:::

::: answer chk:gpc-numeric
1. In ogni vertice $\mathbf{a}$ e $\mathbf{b}$ sono ortogonali con $\det(\mathbf{a}, \mathbf{b}) = 1$, quindi ogni angolo di rotazione è $\pi/2$. La somma è $2\pi$, e il programma restituisce $1$ e $1$.
2. Con $n = 2$ il poligono è il segmento da $(1, 0)$ a $(-1, 0)$ e ritorno. In ogni vertice $\mathbf{b} = -\mathbf{a}$, quindi l'angolo di rotazione è $\pi$, una cuspide, e andrebbe bene anche $-\pi$. La vera tangente ruota di $\pi$ tra due campioni, e il campione non contiene informazioni sulla direzione della rotazione.
3. Il poligono inscritto ha area $\frac{n}{2}ab\sin(2\pi/n) = \pi ab\big(1 - \frac{2\pi^2}{3n^2} + \dots\big)$, quindi l'errore decresce come $1/n^2$. Con $4000$ punti è circa $2.6 \times 10^{-6}$.
:::

## Esercizi

::: solution exr:gpc-ellipse-vertices
Per l'@eq:gpc-ellipse-curvature il valore massimo è $a/b^2$, agli estremi $(\pm a, 0)$ dell'asse maggiore, e il valore minimo è $b/a^2$, in $(0, \pm b)$. Le circonferenze osculatrici in quei punti hanno raggi $b^2/a$ e $a^2/b$. Il rapporto tra i due valori è $a^3/b^3$, quindi vale $4$ quando $a/b = 4^{1/3} \approx 1.587$.
:::

::: solution exr:gpc-limacon-index
In notazione complessa $\boldsymbol{\gamma} = be^{it} + \frac12(e^{2it} + 1)$, quindi $\boldsymbol{\gamma}' = ie^{it}(b + e^{it})$. Per $b = 2$ il fattore $2 + e^{it}$ appartiene al disco di raggio $1$ centrato in $2$, e il suo argomento principale è continuo con valori uguali agli estremi. Il fattore $ie^{it}$ compie un giro, quindi l'indice è $1$. Per $b = \frac12$, $\boldsymbol{\gamma}' = ie^{2it}(1 + \frac12 e^{-it})$ dà $2$, come nell'@ex:gpc-index-examples.

La tangente è orizzontale dove $y' = 0$. Qui $y = b\sin t + \frac12\sin 2t$, quindi $y' = 2\cos^2 t + b\cos t - 1$ e $\cos t = (-b \pm \sqrt{b^2 + 8})/4$. Per $b = 2$ è possibile solo $\cos t = (\sqrt3 - 1)/2 \approx 0.366$, nei due punti $t \approx \pm 1.196$. Per $b = \frac12$ sono possibili tutte e due le radici $0.593$ e $-0.843$, nei quattro punti $t \approx \pm 0.936$ e $t \approx \pm 2.574$.
:::

::: solution exr:gpc-rounded-triangle
1. Su ogni lato di $P$ la curva $C_\rho$ è il lato traslato di $\rho$ lungo la normale esterna. Intorno a ogni vertice è un arco di raggio $\rho$ dalla normale di un lato alla normale del lato successivo. Quindi l'ampiezza dell'arco è l'angolo esterno $\varepsilon_i$ del vertice. Nei punti di giunzione tutti e due i pezzi hanno la tangente ortogonale alla stessa normale, quindi $C_\rho$ è di classe $C^1$. Gli archi hanno $\kappa_s = 1/\rho$ e lunghezza $\rho\varepsilon_i$, quindi la curvatura totale è $\sum \varepsilon_i = 2\pi$ per l'@ex:gpc-polygon-angles. Ogni retta tangente a $C_\rho$ è una retta $\mathbf{x} \cdot \mathbf{u} = c + \rho$, dove $P$ appartiene al semipiano $\mathbf{x} \cdot \mathbf{u} \le c$ e $\mathbf{u}$ è una normale unitaria di un lato o di un vertice. Quindi tutti i punti entro $\rho$ da $P$ soddisfano $\mathbf{x} \cdot \mathbf{u} \le c + \rho$, e $C_\rho$ è convessa.
2. I segmenti hanno lunghezza totale $p$ e gli archi $\rho\sum\varepsilon_i = 2\pi\rho$. La regione è composta da $P$, un rettangolo di larghezza $\rho$ su ogni lato, di area totale $p\rho$, e un settore di ampiezza $\varepsilon_i$ a ogni vertice, di area totale $\frac12\rho^2\sum\varepsilon_i = \pi\rho^2$.
3. Con $p = 4$ e $a = 1$, $L^2 - 4\pi A = (4 + 2\pi\rho)^2 - 4\pi(1 + 4\rho + \pi\rho^2) = 16 - 4\pi > 0$, per ogni $\rho$.
:::

::: solution exr:gpc-reflection-sign
1. La prima colonna di $Q$ è un versore $\mathbf{e}(\alpha)$, e la seconda è un versore ortogonale ad esso, quindi $\pm J\mathbf{e}(\alpha)$. Quindi $Q$ è la rotazione $R_\alpha$, con $\det Q = 1$, oppure $R_\alpha S$ con $S = \operatorname{diag}(1, -1)$ e $\det Q = -1$. Le rotazioni commutano con $J$, che è pure una rotazione, e $SJ = -JS$ per calcolo diretto. Quindi $QJ = (\det Q)\,JQ$.
2. $\tilde{\mathbf{T}} = Q\mathbf{T}$, e $\tilde{\mathbf{T}}' = Q\mathbf{T}' = \kappa_s QJ\mathbf{T} = (\det Q)\kappa_s\,JQ\mathbf{T} = (\det Q)\kappa_s\,J\tilde{\mathbf{T}}$.
3. Per $Q = R_\alpha S$, $Q\mathbf{e}(\theta) = \mathbf{e}(\alpha - \theta)$. Quindi se $\theta$ è una funzione angolo della curva, $\alpha - \theta$ è una funzione angolo della sua immagine speculare, e la sua variazione è $-(\theta(b) - \theta(a))$. Questo ragionamento richiede solo la classe $C^1$.
:::

::: solution exr:gpc-rectangle-ratio
1. $A = ab$ e $L = 2(a + b)$, quindi $Q = 4\pi ab/4(a + b)^2 = \pi ab/(a + b)^2$. Poiché $4ab \le (a + b)^2$, con uguaglianza solo per $a = b$, il quadrato ha il rapporto massimo, $\pi/4$.
2. Un disco è convesso, quindi se la curva è contenuta in un disco chiuso di raggio $R$, anche la regione che delimita è contenuta nel disco, e $A \le \pi R^2$. Ogni punto della curva è collegato a un punto fisso $\mathbf{p}$ della curva da un arco di lunghezza al più $L/2$, e la corda non è più lunga dell'arco. Quindi la curva è contenuta nel disco di raggio $L/2$ centrato in $\mathbf{p}$.
:::

::: solution exr:gpc-closed-condition
1. Se $\boldsymbol{\beta}$ è chiusa di periodo $L$, allora $\mathbf{e}(\theta(L)) = \mathbf{T}(L) = \mathbf{T}(0) = \mathbf{e}(\theta(0))$, quindi $\int_0^L \kappa = \theta(L) - \theta(0) \in 2\pi\mathbb{Z}$.
2. Per $\kappa = 0$ l'integrale è $0$, ma $\boldsymbol{\beta}(s) = \mathbf{p}_0 + s\,\mathbf{e}(\theta_0)$ è una retta.
3. Poiché $\kappa$ ha periodo $L$, $\theta(s + L) - \theta(s) = \int_0^L \kappa$ per ogni $s$. Se questo vale $2\pi n$, allora $\mathbf{e}(\theta)$ ha periodo $L$, e $\boldsymbol{\beta}(s + L) - \boldsymbol{\beta}(s) = \int_s^{s+L} \mathbf{e}(\theta) = \int_0^L \mathbf{e}(\theta)$. Quindi $\boldsymbol{\beta}$ ha periodo $L$ se e solo se questo integrale è $\mathbf{0}$. Allora anche $\boldsymbol{\beta}' = \mathbf{e}(\theta)$ ha periodo $L$. Il viceversa è la parte 1 insieme a $\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$.
4. Per $\lvert c \rvert < 1$, $\kappa > 0$ e $\int_0^{2\pi} \kappa = 2\pi$. Se $\boldsymbol{\beta}$ fosse chiusa, sarebbe un ovale. Per $c \ne 0$, $\kappa' = -c\sin s$ si annulla solo in $s = 0$ e $s = \pi$, quindi la curva avrebbe due vertici, contro il @thm:gpc-four-vertex.
:::

::: solution exr:gpc-parallel-curve
1. $\boldsymbol{\beta}_r' = \mathbf{T} - rJ\mathbf{T}' = \mathbf{T} - r\kappa_s J^2\mathbf{T} = (1 + r\kappa_s)\mathbf{T}$. Poiché $\kappa_s > 0$, la velocità $1 + r\kappa_s$ è positiva. La versore tangente è $\mathbf{T}$, quindi la funzione angolo è la stessa $\theta$, e per la @prop:gpc-angle-derivative nella lunghezza d'arco $\sigma$ di $\boldsymbol{\beta}_r$ la curvatura orientata è $d\theta/d\sigma = \kappa_s/(1 + r\kappa_s)$.
2. La lunghezza è $\int_0^L (1 + r\kappa_s)\,ds = L + 2\pi r$, poiché l'indice è $1$.
3. $(\boldsymbol{\beta} + rJ\mathbf{T})' = (1 - r\kappa_s)\mathbf{T}$, che è $\mathbf{0}$ dove $\kappa_s = 1/r$. Quindi la curva parallela interna è regolare se e solo se $1/r$ non è un valore di $\kappa_s$, cioè $r < 1/\max\kappa_s$ oppure $r > 1/\min\kappa_s$. Nel secondo caso è percorsa all'indietro.
:::

::: solution exr:gpc-curvature-bound
1. Per il @thm:gpc-fenchel, $2\pi \le \int_0^L \kappa \le L/R$.
2. Per l'@eq:gpc-index-integral, $2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s \rvert \le L/R$.
3. La circonferenza di raggio $R$ percorsa $\lvert n \rvert$ volte ha lunghezza $2\pi R\lvert n \rvert$ e $\lvert \kappa_s \rvert = 1/R$.
:::

::: solution exr:gpc-epicycle-proof
1. $\boldsymbol{\gamma}' = ie^{it} + iak\,e^{ikt}$, quindi $\lVert \boldsymbol{\gamma}' \rVert \ge \lvert 1 - a\lvert k \rvert \rvert > 0$.
2. Se $a\lvert k \rvert < 1$, scrivi $\boldsymbol{\gamma}' = ie^{it}\big(1 + ak\,e^{i(k-1)t}\big)$. Il secondo fattore appartiene al disco di raggio $a\lvert k \rvert < 1$ centrato in $1$, nel semipiano destro, quindi il suo argomento principale è continuo e ritorna al valore iniziale. L'angolo di un prodotto è la somma degli angoli, quindi l'indice è quello di $ie^{it}$, cioè $1$. Se $a\lvert k \rvert > 1$, scrivi $\boldsymbol{\gamma}' = iak\,e^{ikt}\big(1 + e^{i(1-k)t}/(ak)\big)$. Anche qui il secondo fattore resta nel disco di raggio $1/(a\lvert k \rvert) < 1$ centrato in $1$, e $iak\,e^{ikt}$ ha funzione angolo $kt + c$. Quindi l'indice è $k$.
3. Il suo complesso coniugato è $e^{it} + 0.4\,e^{-2it}$, con $k = -2$ e $a\lvert k \rvert = 0.8 < 1$, quindi di indice $1$. La coniugazione complessa è la riflessione rispetto all'asse reale, quindi per l'@exr:gpc-reflection-sign la curva ha indice $-1$.
:::

::: solution exr:gpc-hemisphere-sharp
1. L'equatore $(\cos t, \sin t, 0)$ ha lunghezza $2\pi$. Per $\mathbf{m} = \pm\mathbf{e}_3$ tutti i suoi punti soddisfano $\mathbf{x} \cdot \mathbf{m} = 0$. Altrimenti la proiezione $\mathbf{m}'$ di $\mathbf{m}$ sul piano $z = 0$ non è $\mathbf{0}$, e il punto $-\mathbf{m}'/\lVert \mathbf{m}' \rVert$ dell'equatore soddisfa $\mathbf{x} \cdot \mathbf{m} < 0$.
2. Se la curva non è contenuta in nessun emisfero aperto, allora per ogni $\mathbf{m}$ unitario ha un punto con $\mathbf{x} \cdot \mathbf{m} \le 0$ e, usando $-\mathbf{m}$, un punto con $\mathbf{x} \cdot \mathbf{m} \ge 0$. Per il teorema dei valori intermedi incontra la circonferenza massima $\mathbf{x} \cdot \mathbf{m} = 0$. Viceversa, una curva nell'emisfero $\mathbf{x} \cdot \mathbf{m} > 0$ non incontra questa circonferenza massima. Il limite sulla lunghezza è dato dal @lem:gpc-hemisphere.
3. Per l'@eq:scv-kappa-tau-any la curvatura con un parametro qualsiasi è $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/\lVert \boldsymbol{\gamma}' \rVert^3$, e la curvatura totale è $\int_0^{2\pi} \kappa\,\lVert \boldsymbol{\gamma}' \rVert\,dt$. Una quadratura con $4 \times 10^5$ punti dà $6.462$ per $c = 0.1$, $8.950$ per $c = 0.6$ (@fig:gpc-indicatrix) e $10.107$ per $c = 1$. Tutti superano $2\pi \approx 6.283$, e il valore tende a $2\pi$ per $c \to 0$, dove la curva diventa una circonferenza.
:::

::: solution exr:gpc-wirtinger
1. $\int_0^{2\pi} e^{i(l - k)s}\,ds$ vale $2\pi$ per $l = k$ e $0$ altrimenti. Moltiplica $\overline{f}\,g$ e integra termine per termine.
2. $f' = \sum ik\,c_k e^{iks}$, quindi per la parte 1, $\frac{1}{2\pi}\int \lvert f' \rvert^2 = \sum k^2\lvert c_k \rvert^2 \ge \sum \lvert c_k \rvert^2 = \frac{1}{2\pi}\int \lvert f \rvert^2$, poiché $c_0 = 0$ e $k^2 \ge 1$ per $k \ne 0$. L'uguaglianza vale se e solo se $c_k = 0$ per $\lvert k \rvert \ge 2$.
3. L'integrazione per parti con il periodo dà $\frac{1}{2\pi}\int z' e^{-iks} = ik\,\frac{1}{2\pi}\int z\,e^{-iks} = ikc_k$. Poiché $\lvert z' \rvert = 1$, Parseval dà $1 = \sum k^2\lvert c_k \rvert^2$. Ora $\overline{z}\,z' = (xx' + yy') + i(xy' - yx')$, quindi per l'@eq:gpc-area, $A = \frac12\int_0^{2\pi} \operatorname{Im}(\overline{z}\,z')\,ds$. Parseval per la coppia $z, z'$ dà $\frac{1}{2\pi}\int \overline{z}\,z' = \sum \overline{c_k}\,ikc_k = i\sum k\lvert c_k \rvert^2$, quindi $A = \pi\sum k\lvert c_k \rvert^2$.
4. Per ogni intero $k$, $k \le k^2$, con uguaglianza solo per $k = 0$ e $k = 1$. Quindi $A \le \pi\sum k^2\lvert c_k \rvert^2 = \pi$. L'uguaglianza impone $c_k = 0$ per tutti gli altri $k$, quindi $z = c_0 + c_1e^{is}$, una circonferenza.
:::

::: solution exr:gpc-limacon-vertices
1. Con $\mathbf{e} = \mathbf{e}(t)$ e $\mathbf{e}' = J\mathbf{e}$: $\boldsymbol{\gamma}' = r'\mathbf{e} + rJ\mathbf{e}$ e $\boldsymbol{\gamma}'' = (r'' - r)\mathbf{e} + 2r'J\mathbf{e}$. Poiché $\det(\mathbf{e}, J\mathbf{e}) = 1$, vale $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'') = 2r'^2 - r(r'' - r)$ e $\lVert \boldsymbol{\gamma}' \rVert^2 = r'^2 + r^2$. Usa l'@eq:gpc-signed-formula.
2. Con $r = b + \cos t$: $r^2 + r'^2 = b^2 + 1 + 2b\cos t = D$ e $r^2 + 2r'^2 - rr'' = b^2 + 2 + 3b\cos t = N$. Allora $d\kappa_s/dt = -\sin t\,\big(3bD^{-3/2} - 3bN D^{-5/2}\big) = 3b\sin t\,(N - D)D^{-5/2}$, e $N - D = 1 + b\cos t$.
3. Per $b > 2$ la curva è un ovale per il @chk:gpc-four-vertex. I suoi vertici stanno dove $\sin t = 0$, cioè in $t = 0$ e $t = \pi$, e dove $\cos t = -1/b$, in altri due punti. In ognuno dei quattro, $d\kappa_s/dt$ cambia segno. Per $1 < b < 2$ la limaçon è ancora semplice, poiché $r > 0$, ma $\kappa_s < 0$ vicino a $t = \pi$, quindi non è convessa. Ha comunque gli stessi quattro vertici, come prevede il teorema di Kneser.
:::

::: solution exr:gpc-rotation-compute
Con $2000$ punti il programma restituisce $1$, $1$ e $3$, e l'@exr:gpc-epicycle-proof con $k = 3$ prevede indice $1$ per $a < \frac13$ e $3$ per $a > \frac13$. Con $100$ punti e $a$ a passi di $0.001$, sbaglia solo per $a = 0.334$ e $a = 0.335$, dove restituisce $1$ invece di $3$. Per $a$ poco maggiore di $\frac13$ la curva ha tre lacci piccoli, vicino ai punti dove $\boldsymbol{\gamma}'$ è quasi $\mathbf{0}$. I lacci sono più piccoli della distanza tra due campioni, quindi il poligono non ha lacci e il suo vero indice è $1$.
:::

::: solution exr:gpc-lean
Gli integrali sono `integral_cos` e `integral_sin` di Mathlib, seguiti dai valori di $\sin$ e $\cos$ in $0$ e $2\pi$:

```lean
open Real in
example : (∫ s in (0:ℝ)..2 * π, cos s) = 0 ∧ (∫ s in (0:ℝ)..2 * π, sin s) = 0 ∧
    (∫ s in (0:ℝ)..2 * π, (1:ℝ)) = 2 * π := by
  refine ⟨?_, ?_, ?_⟩
  · rw [integral_cos]; simp
  · rw [integral_sin]; simp
  · simp
```

I primi due integrali sono $\boldsymbol{\beta}(2\pi) - \boldsymbol{\beta}(0)$ nell'@eq:gpc-rebuild con $\kappa = 1$ e $\theta_0 = 0$, quindi la curva si chiude. Il terzo è la curvatura totale $\int_0^{2\pi} \kappa\,ds$, che vale $2\pi$, quindi l'indice è $1$.
:::

::: solution exr:gpc-hopf-paper
Nel Nr. 1 Hopf solleva un'applicazione continua da un insieme stellato rispetto a un punto alla circonferenza. La solleva lungo ogni raggio dal centro e ricava la continuità dalla continuità uniforme, come nella nostra dimostrazione del @thm:gpc-lifting, che usa i segmenti da $\mathbf{p}_0$. Nel Nr. 2 prende il triangolo delle coppie di parametri, parte da un punto della curva con ordinata minima e fa percorrere alla direzione della corda i due altri lati. La direzione della corda ruota allora di $\pi$ attraverso la semicirconferenza superiore e di $\pi$ attraverso quella inferiore, e si ottiene $\pm 2\pi$. Attribuisce il teorema a Riemann, nella *Theorie der Abelschen Funktionen* del 1857, e cita G. N. Watson, nel 1916, per il primo enunciato esplicito con ipotesi opportune e una dimostrazione. Il Nr. 4 tratta vertici e cuspidi, come nel @thm:gpc-hopf-piecewise.
:::

::: solution exr:gpc-whitney-paper
Teorema 1: due curve chiuse regolari si possono deformare una nell'altra passando per curve chiuse regolari se e solo se hanno lo stesso indice di rotazione. Whitney dice che W. C. Graustein gli suggerì il teorema e la sua dimostrazione. Il Teorema 2 riguarda una curva normale, cioè una curva con un numero finito di punti di intersezione, ognuno un incrocio semplice, percorsa a partire da un punto esterno. Il suo angolo di rotazione è $2\pi(\mu + N^+ - N^-)$. Qui $\mu = \pm 1$ dipende dalla direzione della curva al punto di partenza, e $N^+$ e $N^-$ contano gli incroci di ognuno dei due tipi. Il tipo di un incrocio dipende dall'ordine in cui si percorrono i due rami. Una curva chiusa semplice non ha incroci, quindi il suo indice è $\mu = \pm 1$, che è il @thm:gpc-hopf. La figura a otto ha un incrocio, e il suo indice $0$ è $\mu \mp 1$. La limaçon ha un incrocio, e il suo indice $2$ è $1 + 1$.
:::

::: solution exr:gpc-hurwitz-paper
Il Nr. 2 riguarda le curve convesse. Hurwitz scrive $L^2/4\pi - F$ come somma di termini non negativi nei coefficienti di Fourier, e si ottiene la disuguaglianza, con uguaglianza solo quando tutti questi termini si annullano, cioè per la circonferenza. Il Nr. 6 elimina l'ipotesi di convessità. Per una qualsiasi curva chiusa rettificabile con un parametro proporzionale alla lunghezza d'arco, sviluppa $x$ e $y$ nei coefficienti $a_k, b_k$ e $a'_k, b'_k$, e ottiene $L^2 = 2\pi^2\sum k^2(a_k^2 + a_k'^2 + b_k^2 + b_k'^2)$ e $F = \pi\sum k(a_k b'_k - a'_k b_k)$. Poiché $2\lvert a_k b'_k - a'_k b_k \rvert \le a_k^2 + a_k'^2 + b_k^2 + b_k'^2$ e $k \le k^2$, questo dà $L^2 \ge 4\pi F$, come nell'@exr:gpc-wirtinger. L'uguaglianza vale solo se tutti i coefficienti con $k \ge 2$ sono zero, e resta una circonferenza. Il Nr. 1 dà il teorema di Parseval per le funzioni integrabili limitate di cui questa dimostrazione ha bisogno.
:::

::: solution exr:gpc-four-vertex-survey
Sia $C$ la circonferenza più piccola che contiene la curva, di raggio $R$. Se tutti i punti di contatto stessero in meno di metà di $C$, un piccolo spostamento di $C$ staccherebbe la circonferenza dalla curva, e allora una circonferenza più piccola la conterrebbe. Quindi l'insieme di contatto ha almeno due componenti, oppure è un arco di $C$. In un punto di contatto la curva tocca $C$ da dentro, quindi la sua curvatura lì è almeno $1/R$. Tra due componenti di contatto vicine la curva passa dentro $C$, e la sua curvatura è minore di $1/R$ in qualche punto. Quindi $\kappa_s$ ha un massimo locale vicino a ogni componente e un minimo locale tra due componenti vicine, e $n$ componenti danno $2n$ vertici. Un ulteriore argomento copre il caso di un arco. Tutte e due le dimostrazioni confrontano la curva con una figura semplice. La nostra dimostrazione usa una retta per due punti in cui $\kappa_s'$ cambia segno e gli integrali del @lem:gpc-moment. Osserman usa una circonferenza e il confronto delle curvature nei punti di contatto.
:::
