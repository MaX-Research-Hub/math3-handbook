---
title: Esercizi
source: content/G3-curves-and-surfaces/04-first-fundamental-form/exercises.md
source_hash: "238de2b9"
translator: agent
reviewed_by: ""
---

::: exercise exr:ffm-ellipsoid {level=1}
Siano $a, b, c > 0$ e sia $\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$ la carta dell'ellissoide dell'@exr:rsf-ellipsoid. Trova $E$, $F$ e $G$. Per quali valori di $a$, $b$, $c$ vale $F = 0$ su tutta la carta?
:::

::: exercise exr:ffm-loxodrome-length {level=1}
Sia $\beta \in (0, \pi/2)$. Dimostra che la lossodromia dell'@eq:ffm-loxodrome tra le latitudini $\varphi_0 < \varphi_1$ ha lunghezza $(\varphi_1 - \varphi_0)/\cos\beta$. Quanto è lunga una lossodromia con $\beta = 75^\circ$ dal polo sud al polo nord sulla sfera unitaria, e quante volte gira attorno ai poli?
:::

::: exercise exr:ffm-band {level=1}
Dimostra che la fascia della sfera unitaria tra le latitudini $\varphi_0 < \varphi_1$ ha area $2\pi(\sin\varphi_1 - \sin\varphi_0)$. Quale frazione della Terra sta tra i due tropici, alle latitudini $\pm 23.44^\circ$?
:::

::: exercise exr:ffm-cone {level=2}
Sia $0 < \alpha < \pi/2$ e sia $C$ il cono $\mathbf{x}(r, \theta) = (r\sin\alpha\cos\theta, \ r\sin\alpha\sin\theta, \ r\cos\alpha)$, $r > 0$, con semiapertura $\alpha$ al vertice.

1. Trova $E$, $F$, $G$.
2. Sia $\bar{\mathbf{x}}(r, \theta) = (r\cos(\theta\sin\alpha), \ r\sin(\theta\sin\alpha), \ 0)$. Dimostra che $\bar{\mathbf{x}}$ ha gli stessi coefficienti e concludi che $C$ è localmente isometrica al piano.
3. Descrivi l'immagine, secondo l'isometria, di $C$ privato di una generatrice. Che cosa si ottiene quando si taglia un cono di carta lungo una generatrice e lo si stende?
:::

::: exercise exr:ffm-meridians {level=2}
1. Due meridiani $\theta = \theta_1$ e $\theta = \theta_2$ della sfera unitaria, con $0 < \theta_2 - \theta_1 \le \pi$, si incontrano al polo nord. Calcola le loro velocità come curve in $\mathbb{R}^3$ in quel punto e dimostra che si incontrano con angolo $\theta_2 - \theta_1$.
2. Perché non puoi trovare questo angolo con l'@eq:ffm-angle nella carta dell'@eq:rsf-spherical?
3. Con quale angolo la lossodromia dell'@eq:ffm-loxodrome attraversa i paralleli?
:::

::: exercise exr:ffm-revolution-area {level=2}
Sia $S$ la superficie di rotazione di una curva profilo $(f(s), g(s))$, $c \le s \le d$, con velocità unitaria e $f > 0$.

1. Dimostra che la sua area è $2\pi \int_c^d f(s)\,ds$, cioè $2\pi \bar f L$, dove $L$ è la lunghezza del profilo e $\bar f$ è la distanza media del profilo dall'asse.
2. Usa la parte 1 per trovare l'area del toro e della sfera.
:::

::: exercise exr:ffm-mercator-formulas {level=2}
Sia $Y = \psi(\varphi)$ l'altezza sulla carta di Mercatore.

1. Dimostra che $\varphi = 2\arctan e^{Y} - \pi/2$ e trova $Y$ per le latitudini $30^\circ$, $60^\circ$ e $80^\circ$.
2. La Groenlandia sta vicino alla latitudine $72^\circ$. Di quale fattore la carta ne ingrandisce l'area, rispetto a un paese delle stesse dimensioni sull'equatore?
3. Una nave segue una rotta fissa dal punto con $\theta = 0$, $\varphi = 0$ al punto con $\theta = 90^\circ$, $\varphi = 60^\circ$. Trova l'angolo $\beta$ della rotta con i meridiani e la lunghezza del percorso su una sfera di raggio $6371$ km.
:::

::: exercise exr:ffm-isometry-revolution {level=3}
Sia $(f(s), g(s))$, $s \in I$, una curva profilo con velocità unitaria e $f > 0$, e sia $c > 0$ con $c\,\lvert f'(s) \rvert < 1$ su $I$.

1. Sia $\bar f = cf$ e $\bar g(s) = \int_{s_0}^{s} \sqrt{1 - c^2 f'(t)^2}\,dt$. Dimostra che $(\bar f, \bar g)$ ha velocità unitaria.
2. Dimostra che l'applicazione $\mathbf{x}(u, s) \mapsto \bar{\mathbf{x}}(u/c, s)$ tra le due superfici di rotazione è un'isometria locale.
3. Applica il risultato alla sfera unitaria con $c = \frac12$ e con $c = 2$. Quale parte della sfera riguarda ogni caso e come appaiono le nuove superfici?
:::

::: exercise exr:ffm-angle-linear {level=3}
Sia $L$ un'applicazione lineare tra due piani con prodotto scalare, con $L\mathbf{w} \ne \mathbf{0}$ per $\mathbf{w} \ne \mathbf{0}$. Supponi che $L\mathbf{w}_1 \perp L\mathbf{w}_2$ ogni volta che $\mathbf{w}_1 \perp \mathbf{w}_2$. Dimostra che esiste un $\lambda > 0$ tale che $\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2 \langle \mathbf{w}_1, \mathbf{w}_2 \rangle$ per tutti i $\mathbf{w}_1$, $\mathbf{w}_2$. Usa una base ortonormale $\mathbf{e}_1$, $\mathbf{e}_2$ e i vettori $\mathbf{e}_1 \pm \mathbf{e}_2$. Concludi che un diffeomorfismo locale che conserva gli angoli di tutte le curve è conforme.
:::

::: exercise exr:ffm-stereo-circles {level=3}
Una circonferenza su $S^2$ è l'intersezione di $S^2$ con un piano $ax + by + cz = d$ con $a^2 + b^2 + c^2 > d^2$.

1. Usa l'@eq:rsf-stereo-inverse per dimostrare che la sua immagine secondo $\pi_{\mathbf{n}}$ è l'insieme $(c - d)(u^2 + v^2) + 2au + 2bv - (c + d) = 0$.
2. Dimostra che questa è una retta quando la circonferenza passa per $\mathbf{n}$, e una circonferenza di raggio $\sqrt{a^2 + b^2 + c^2 - d^2}/\lvert c - d \rvert$ altrimenti.
3. Quali circonferenze di $S^2$ hanno un'immagine che passa per l'origine?
:::

::: exercise exr:ffm-sphere-plane {level=3}
1. Dimostra che una composizione di applicazioni conformi è conforme e che i fattori di scala si moltiplicano.
2. Dimostra che l'applicazione $\boldsymbol{\epsilon}(X, Y) = e^{Y}(\cos X, \sin X)$ del piano meno l'origine in sé è conforme con fattore di scala $e^{Y}$.
3. Dimostra che $\boldsymbol{\epsilon}$ composta con la proiezione di Mercatore dà la proiezione stereografica $\pi_{\mathbf{n}}$ sulla sfera meno il semimeridiano $C$. Concludi che $\pi_{\mathbf{n}}$ è un'applicazione conforme della sfera meno un punto sul piano e che trasforma la sfera meno tutti e due i poli sul piano meno un punto.
:::

::: exercise exr:ffm-mercator-1569 {level=4}
Gerardus Mercator pubblicò la sua carta nautica del mondo nel 1569. Mise i paralleli in modo che le lossodromie fossero rette, senza calcolo e senza la formula per $\psi$. Nel 1599 Edward Wright calcolò la distanza tra i paralleli sommando le secanti delle latitudini a passi piccoli.

1. Spiega perché la somma $\Delta \sum_{k=1}^{n} \sec(k\Delta)$ approssima $\psi(n\Delta)$ e perché la condizione che le lossodromie siano rette impone $\psi' = \sec\varphi$.
2. Calcola la somma con $\Delta = 1^\circ$ fino a $60^\circ$, e con i punti medi $(k - \frac12)\Delta$ al posto di $k\Delta$. Confronta tutti e due con $\psi(60^\circ)$.
:::

::: exercise exr:ffm-lambert {level=4 source=lambert1772}
Nel 1772 Lambert pubblicò le sue note sulla costruzione di carte della Terra e del cielo [@lambert1772]. Nella sezione 101 proietta la sfera su un cilindro in modo che le grandezze di tutti i paesi conservino i rapporti veri. Nella sezione 103 cerca una carta sulla quale i meridiani siano rette per il polo con gli angoli veri e le aree siano conservate. Scrive $x\,dx = \sin\varepsilon\,d\varepsilon$ per il raggio $x$ dell'immagine del parallelo alla distanza $\varepsilon$ dal polo.

1. Dimostra che l'applicazione $(\theta, \varphi) \mapsto (\theta, \sin\varphi)$ della sfera nel piano è equiareale e collegala al @thm:ffm-archimedes.
2. Il punto con longitudine $\theta$ e distanza $\varepsilon$ dal polo nord abbia come immagine il punto di coordinate polari $(\rho(\varepsilon), \theta)$. Dimostra che l'applicazione è equiareale esattamente quando $\rho\rho' = \sin\varepsilon$, che è l'equazione di Lambert, e che $\rho = 2\sin(\varepsilon/2)$.
3. Dimostra che la sfera meno il polo sud va sul disco aperto di raggio $2$ e verifica l'area.
:::

::: exercise exr:ffm-gauss1825 {level=4 source=gauss1825}
Nel suo saggio premiato del 1822 [@gauss1825], Gauss cerca applicazioni di una superficie su un'altra in cui l'immagine sia simile all'originale nelle parti più piccole. Nell'Articolo 3 trova che le tre quantità $E$, $F$, $G$ dell'immagine devono essere proporzionali a quelle della superficie. Nell'Articolo 5 scompone in fattori il quadrato dell'elemento lineare con l'unità immaginaria $i$.

1. Dimostra che sulla sfera $\cos^2\varphi\,d\theta^2 + d\varphi^2 = \cos^2\varphi\,(d\theta + i\,d\psi)(d\theta - i\,d\psi)$, dove $\psi = \psi(\varphi)$. Concludi che $(\theta, \psi)$ sono coordinate isoterme.
2. Sia $f = X + iY$ un polinomio in $w = \theta + i\psi$ a coefficienti complessi, tale che $X_\theta = Y_\psi$ e $X_\psi = -Y_\theta$. Dimostra che l'applicazione $(\theta, \psi) \mapsto (X, Y)$ è conforme dove $X_\theta^2 + Y_\theta^2 \ne 0$. Questo è un caso della soluzione generale di Gauss $X + iY = f(\theta + i\psi)$.
3. Quale $f$ dà la proiezione di Mercatore? Dimostra che $e^{\psi}(\cos\theta + i\sin\theta) = e^{i(\theta - i\psi)}$, quindi la proiezione stereografica ha la forma $f(\theta - i\psi)$, che c'è anche in Gauss.
:::

::: exercise exr:ffm-mesh-area {level=2 compute=true}
Usa `Area` e `Grid(...).Area()` del pacchetto `examples/G3/surface` sulla sfera unitaria con $2n \times n$ celle, per $n = 25, 50, 100, 200$.

1. Dimostra che l'errore della regola del punto medio è vicino a $\pi^3/(6n^2)$ e che l'errore della maglia è vicino a $-5$ volte questo valore.
2. Calcola $(5A_{\text{mid}} + A_{\text{mesh}})/6$ e il suo errore. Con quale velocità diminuisce questo errore?
3. Perché per il toro la regola del punto medio è esatta, a parte gli arrotondamenti, su una griglia grossolana?
:::

::: exercise exr:ffm-lean {level=2 lean=true}
L'@eq:ffm-gram dice che il determinante della matrice di $E$, $F$, $G$ è il quadrato della lunghezza di $\mathbf{x}_u \times \mathbf{x}_v$. Il coefficiente $E$ del catenoide è uguale a quello dell'elicoide (@ex:ffm-catenoid). Completa la dimostrazione di tutti e due i fatti. I lemmi `Matrix.det_fin_two_of`, `Fin.sum_univ_three` e `Real.cosh_sq` sono utili.

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  sorry
```
:::

::: lean exr:ffm-lean
:::
