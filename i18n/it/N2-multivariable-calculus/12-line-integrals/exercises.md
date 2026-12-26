---
title: Esercizi
source: content/N2-multivariable-calculus/12-line-integrals/exercises.md
source_hash: "8242070a"
translator: agent
reviewed_by: ""
---

::: exercise exr:li-scalar-practice {level=1}
Calcola gli integrali di linea rispetto alla lunghezza d'arco.

1. $\int_{\boldsymbol{\gamma}} (x + y) \, ds$, dove $\boldsymbol{\gamma}$ è il segmento da $(1, 0)$ a $(0, 1)$.
2. $\int_{\boldsymbol{\gamma}} z \, ds$, dove $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$ per $0 \le t \le 2\pi$. Questa è la massa di un filo lungo l'elica con densità $z$.
3. $\int_{\boldsymbol{\gamma}} x \, ds$, dove $\boldsymbol{\gamma}$ è il grafico di $y = x^2$ da $(0, 0)$ a $(1, 1)$.
:::

::: exercise exr:li-vector-practice {level=1}
Calcola $\int_{\boldsymbol{\gamma}} x^2 \, dx + xy \, dy$ da $(0, 0)$ a $(1, 1)$ lungo le tre curve seguenti. Il campo $(x^2, xy)$ è conservativo?

1. Il segmento $(t, t)$, $0 \le t \le 1$.
2. La parabola $(t, t^2)$, $0 \le t \le 1$.
3. Il cammino lungo l'asse $x$ fino a $(1, 0)$, poi verso l'alto fino a $(1, 1)$.
:::

::: exercise exr:li-work-helix {level=1}
Calcola il lavoro della forza $\mathbf{F}(x, y, z) = (-y, x, z)$ lungo l'elica $(\cos t, \sin t, t)$ per $0 \le t \le 2\pi$. Poi calcola il lavoro lungo la stessa elica, percorsa all'indietro da $t = 2\pi$ a $t = 0$.
:::

::: exercise exr:li-closed-practice {level=1}
Stabilisci quali campi sono chiusi su $\mathbb{R}^2$. Per ogni campo chiuso, trova un potenziale.

1. $(2x + y, \, x + 2y)$.
2. $(y^2, \, 2xy + 1)$.
3. $(xy, \, xy)$.
4. $(e^x \cos y, \, -e^x \sin y)$.
:::

::: exercise exr:li-potential-space {level=2}
Sia $\mathbf{F}(x, y, z) = (2xz + y, \, x, \, x^2 + 1)$.

1. Dimostra che $\mathbf{F}$ è chiuso su $\mathbb{R}^3$ e trova un potenziale integrando una coordinata alla volta.
2. Trova di nuovo il potenziale con l'@eq:li-poincare e $\mathbf{c} = \mathbf{0}$.
3. Calcola il lavoro di $\mathbf{F}$ lungo la curva $(t, 2t^2, 3t^3)$, $0 \le t \le 1$.
:::

::: exercise exr:li-central-work {level=2}
Sia $\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$. È la forza di repulsione tra due cariche elettriche dello stesso segno, in unità opportune.

1. Trova un potenziale con la @prop:li-central.
2. Calcola il lavoro di $\mathbf{F}$ lungo una curva da $(1, 0, 0)$ a $(0, 3, 4)$ che non passi per l'origine.
3. Una carica si sposta dalla distanza 1 alla distanza $R$ dall'origine. Trova il lavoro e il suo limite per $R \to \infty$.
:::

::: exercise exr:li-ellipse-circulation {level=2}
Sia $\boldsymbol{\gamma}(t) = (a\cos t, b\sin t)$, $0 \le t \le 2\pi$, con $a, b > 0$, percorsa una volta attorno all'ellisse.

1. Calcola $\oint_{\boldsymbol{\gamma}} x \, dy$ e $\oint_{\boldsymbol{\gamma}} -y \, dx$.
2. Calcola $\frac12 \oint_{\boldsymbol{\gamma}} x \, dy - y \, dx$ e confrontalo con l'area dell'ellisse.
3. Quanto vale $\oint_{\boldsymbol{\gamma}} x \, dx$? Spiega la risposta con il @thm:gradient-theorem.
:::

::: exercise exr:li-estimate {level=2}
1. Sia $\mathbf{F}(x, y) = (\sin(xy), \, \cos(x + y))$ e sia $C$ la circonferenza unitaria. Dimostra che $\big| \oint_C \mathbf{F} \cdot d\mathbf{r} \big| \le 2\sqrt2\,\pi$ usando la @prop:li-rules.
2. Trova un campo e una curva per cui la stima $ML$ della @prop:li-rules sia un'uguaglianza.
3. Sia $\boldsymbol{\gamma}_n$ la circonferenza di raggio $1/n$ centrata in un punto $\mathbf{p}$ e sia $\mathbf{F}$ continua in un intorno di $\mathbf{p}$. Dimostra che $\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r} \to 0$ quando $n \to \infty$. Perché questo non vale per il campo angolare e $\mathbf{p} = \mathbf{0}$?
:::

::: exercise exr:li-wire-helix {level=2}
Sia $\mathbf{B}$ il campo dell'@rem:li-wire.

1. Calcola l'integrale di linea di $\mathbf{B}$ lungo l'elica $(\cos t, \sin t, t)$, $0 \le t \le 4\pi$.
2. Sia $V$ l'insieme $\mathbb{R}^3$ privato del semipiano $\{(x, 0, z) : x \le 0\}$. Dimostra che $\mathbf{B}$ è conservativo su $V$, con l'angolo $\theta(x, y)$ della @prop:li-angle-potential come potenziale.
3. L'elica del punto 1 parte da $(1, 0, 0)$ e arriva a $(1, 0, 4\pi)$, e $\theta$ vale 0 in entrambi i punti. Perché questo non contraddice il @thm:gradient-theorem?
:::

::: exercise exr:li-compute {level=2 compute=true}
Usa la funzione `Polyline` di `examples/N2/lineint`, che calcola l'@eq:li-polyline, e la funzione `Winding`, che l'applica al campo angolare $\mathbf{A}_{\mathbf{p}}$ e divide per $2\pi$.

1. Per il campo di rotazione $(-y, x)$ e il poligono chiuso per $m$ punti equidistanti sulla circonferenza unitaria, calcola la stima per $m = 10, 100, 1000$. Dimostra che il valore esatto della somma è $m \sin(2\pi/m)$ e che l'errore è vicino a $-(2\pi)^3 / (6m^2)$.
2. Prendi 2000 punti sulla limaçon della @fig:li-winding-number e calcola i numeri di avvolgimento attorno a $\mathbf{p}_1 = (0.25, 0)$, $\mathbf{p}_2 = (1, 0)$ e $\mathbf{p}_3 = (-0.6, 0)$.
3. La limaçon passa per l'origine. Che cosa restituisce il programma se il punto medio di una corda è esattamente il punto $\mathbf{p}$? Che cosa dice su questo il @pit:li-winding-on-curve?
:::

::: exercise exr:li-flow-no-cycle {level=3}
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^1$, e sia $\boldsymbol{\gamma} \colon I \to U$ una linea di flusso di $\nabla f$ su un intervallo aperto $I$.

1. Dimostra che $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2$. Quindi $f$ cresce lungo ogni linea di flusso del suo gradiente.
2. Supponi che $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ per due punti $a < b$ di $I$. Dimostra che $\boldsymbol{\gamma}$ è costante su $[a, b]$.
3. Il campo di rotazione ha linee di flusso chiuse, le circonferenze centrate nell'origine. Che cosa dice il punto 2 su questo campo?
:::

::: exercise exr:li-winding-constant {level=3}
Sia $\boldsymbol{\gamma}$ una curva chiusa liscia a tratti in $\mathbb{R}^2$ con immagine $K$ e lunghezza $L$.

1. Dimostra che $\lVert \mathbf{u} / \lVert \mathbf{u} \rVert^2 - \mathbf{v} / \lVert \mathbf{v} \rVert^2 \rVert = \lVert \mathbf{u} - \mathbf{v} \rVert / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$ per $\mathbf{u}, \mathbf{v} \in \mathbb{R}^2$ non nulli, e deduci la stessa stima per $\lVert \mathbf{A}(\mathbf{u}) - \mathbf{A}(\mathbf{v}) \rVert$.
2. Sia $\mathbf{p}_0 \notin K$ e sia $d > 0$ la distanza da $\mathbf{p}_0$ a $K$. Dimostra che $|w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / (\pi d^2)$ per $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$.
3. Deduci che $w(\boldsymbol{\gamma}, \mathbf{p})$ è lo stesso per tutti i punti $\mathbf{p}$ di un insieme connesso per cammini che non incontra $K$.
4. Sia $K$ contenuto nel disco $B(\mathbf{0}, \rho)$. Dimostra che $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$ per ogni punto $\mathbf{p}$ che un cammino esterno a $K$ collega a un punto esterno al disco.
:::

::: exercise exr:li-dog-leash {level=3}
Un uomo cammina attorno a un albero lungo la curva chiusa $\boldsymbol{\delta} \colon [a, b] \to \mathbb{R}^2$ e il suo cane cammina lungo la curva chiusa $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$. L'albero si trova nell'origine e il guinzaglio è più corto della distanza dall'uomo all'albero:
$$ \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert < \lVert \boldsymbol{\delta}(t) \rVert \quad \text{per ogni } t . $$
Entrambe le curve sono lisce a tratti con la stessa partizione. Dimostra che $w(\boldsymbol{\gamma}, \mathbf{0}) = w(\boldsymbol{\delta}, \mathbf{0})$: il cane gira attorno all'albero tante volte quante l'uomo.
:::

::: exercise exr:li-punctured-plane {level=3}
Sia $\mathbf{F}$ un campo chiuso su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, e sia $c = \frac{1}{2\pi} \oint_C \mathbf{F} \cdot d\mathbf{r}$, dove $C$ è la circonferenza unitaria percorsa in senso antiorario. Dimostra che $\mathbf{F} - c\mathbf{A}$ è conservativo su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. Quindi, a meno di un gradiente, ogni campo chiuso sul piano privato di un punto è un multiplo del campo angolare.
:::

::: exercise exr:li-gradient-lean {level=3 lean=true}
In Mathlib, `fderiv ℝ f x` è la derivata totale di $f$ in $x$ come applicazione lineare, `deriv γ t` è la velocità di una curva, e `integral_eq_sub_of_hasDerivAt` è il secondo teorema fondamentale. Dimostra il @thm:gradient-theorem in Lean per una curva di classe $C^1$ nel piano:
```lean
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a)
```
L'integrando `fderiv ℝ f (γ t) (deriv γ t)` è $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$.
:::

::: lean exr:li-gradient-lean
:::

::: exercise exr:li-fta {level=4 source=gauss1799}
Questo esercizio dimostra il teorema fondamentale dell'algebra con i numeri di avvolgimento. Gauss diede la prima dimostrazione di questo teorema accettata per lungo tempo, nella sua tesi di dottorato del 1799 [@gauss1799]. Seguì le due curve del piano su cui la parte reale e la parte immaginaria del polinomio sono nulle, e dimostrò che devono incontrarsi. La dimostrazione seguente usa la stessa idea di una curva che si avvolge attorno a un punto, nel linguaggio di questo capitolo.

Identifica $\mathbb{C}$ con $\mathbb{R}^2$. Sia $p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_1 z + a_0$ con coefficienti complessi e $n \ge 1$, e supponi che $p(z) \ne 0$ per ogni $z$. Per $\rho \ge 0$ sia $\boldsymbol{\gamma}_\rho(t) = p(\rho e^{it})$, $0 \le t \le 2\pi$, una curva chiusa di classe $C^1$ che non passa per $\mathbf{0}$.

1. Dimostra che $w(\boldsymbol{\gamma}_0, \mathbf{0}) = 0$.
2. Dimostra che $\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$ è continua su $[0, \infty)$, e quindi è costante.
3. Sia $\rho > 1 + |a_0| + \dots + |a_{n-1}|$ e sia $\boldsymbol{\delta}(t) = \rho^n e^{int}$. Dimostra che $|p(\rho e^{it}) - \rho^n e^{int}| < \rho^n$, e usa l'@exr:li-dog-leash per dimostrare che $w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$.
4. Concludi che $p$ ha una radice.
:::

## Riflessioni

- Nell'@ex:li-two-paths due cammini con gli stessi estremi danno integrali di linea diversi, ma per un campo gradiente tutti i cammini danno lo stesso valore. Rifletti su un esempio fisico per ciascun caso, come salire una collina o spingere una cassa su un pavimento ruvido.
- Un campo può essere chiuso su un insieme e non essere conservativo lì. Discuti con un amico quale proprietà dell'insieme ne è responsabile, e perché una corona circolare e un piano privato di un punto la possiedono mentre una stella no.
- Il numero di avvolgimento è un integrale, ma è sempre un intero. Trova una quantità della vita di tutti i giorni definita come una somma o un limite, ma che può assumere solo valori interi, e confronta.
- Insegna il teorema del gradiente a qualcuno che conosce il teorema fondamentale del calcolo, con l'immagine di un escursionista su una carta con le curve di livello, come nella @fig:li-gradient-contours.
- Un piccolo progetto: disegna a mano una curva chiusa su un tablet o con il mouse, salva i punti e calcola il numero di avvolgimento attorno a diversi punti con `Winding`. Segna i punti con i loro numeri di avvolgimento, come nella @fig:li-winding-number.
