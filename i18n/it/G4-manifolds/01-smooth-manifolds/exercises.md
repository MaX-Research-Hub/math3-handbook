---
title: Esercizi
source: content/G4-manifolds/01-smooth-manifolds/exercises.md
source_hash: "9145773a"
translator: agent
reviewed_by: ""
---

::: exercise exr:smf-circle-graph {level=1}
La circonferenza $S^1$ ha le quattro carte grafico $\gamma_2^+(x, y) = x$ su $y > 0$, $\gamma_2^-(x, y) = x$ su $y < 0$, $\gamma_1^+(x, y) = y$ su $x > 0$ e $\gamma_1^-(x, y) = y$ su $x < 0$. Trova l'applicazione di transizione $\gamma_1^+ \circ (\gamma_2^+)^{-1}$, il suo dominio e la sua derivata, e verifica che sia un diffeomorfismo sulla sua immagine.
:::

::: exercise exr:smf-circle-one-chart {level=1}
Dimostra che $S^1$ non ha carta di dominio $S^1$. Dai due dimostrazioni: una con la compattezza e una con la connessione dopo aver tolto un punto.
:::

::: exercise exr:smf-gr-small {level=1}
Trova le dimensioni di $\mathrm{Gr}(2, \mathbb{R}^4)$, $\mathrm{Gr}(3, \mathbb{R}^5)$ e $\mathrm{Gr}(k, \mathbb{R}^n)$ per $k = n - 1$. Quante carte coordinate ha ognuna di esse?
:::

::: exercise exr:smf-odd-powers {level=2}
Per un numero dispari $k \ge 1$ sia $\psi_k(t) = t^k$, una carta di $\mathbb{R}$ di dominio $\mathbb{R}$. Per quali valori dispari di $k$ e $m$ le applicazioni $\psi_k$ e $\psi_m$ sono compatibili in modo liscio? Quante strutture lisce diverse su $\mathbb{R}$ danno queste carte?
:::

::: exercise exr:smf-stereo-sn {level=2}
Dimostra che l'applicazione di transizione delle due carte stereografiche @eq:smf-stereo-n di $S^n$ è $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ su $\mathbb{R}^n \setminus \{ \mathbf{0} \}$. Dimostra che la sua matrice jacobiana è $\lVert \mathbf{u} \rVert^{-2} \big( I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/\lVert \mathbf{u} \rVert^2 \big)$ e che il suo determinante jacobiano è $-\lVert \mathbf{u} \rVert^{-2n}$.
:::

::: exercise exr:smf-circle-charts {level=2}
Dimostra che la carta angolare $\alpha_\pi$ di $S^1$ (l'inversa di $\theta \mapsto (\cos\theta, \sin\theta)$ su $(-\pi, \pi)$) e la carta stereografica $\varphi_N(x, y) = x/(1 - y)$ sono compatibili in modo liscio. Usa $\varphi_N(\cos\theta, \sin\theta) = \cos\theta/(1 - \sin\theta)$ e l'identità $\cos\theta/(1 - \sin\theta) = \tan(\pi/4 + \theta/2)$.
:::

::: exercise exr:smf-rp1 {level=2}
Sia $Q[x : y] = \big( (x^2 - y^2), \ 2xy \big)/(x^2 + y^2)$.

1. Dimostra che $Q$ è una biiezione ben definita da $\mathbb{R}P^1$ su $S^1$. Scrivi $x + iy = re^{i\theta}$ e descrivi $Q$ come $\theta \mapsto 2\theta$.
2. Siano $\varphi_1[x : y] = y/x$ e $\varphi_2[x : y] = x/y$ le carte affini, e siano $\sigma_-(x, y) = y/(1 + x)$ e $\sigma_+(x, y) = y/(1 - x)$ le carte stereografiche di $S^1$ dai punti $(-1, 0)$ e $(1, 0)$. Dimostra che $\sigma_- \circ Q \circ \varphi_1^{-1}(s) = s$ e $\sigma_+ \circ Q \circ \varphi_2^{-1}(s) = s$.
3. Concludi che $Q$ trasporta la struttura liscia di $\mathbb{R}P^1$ in quella di $S^1$.
:::

::: exercise exr:smf-torus-quotient {level=2}
Sia $T = \mathbb{R}^2/\mathbb{Z}^2$, con applicazione quoziente $q$. Per un punto $\mathbf{a} \in \mathbb{R}^2$ sia $W_{\mathbf{a}}$ il quadrato aperto di lato $1$ centrato in $\mathbf{a}$, e sia $\chi_{\mathbf{a}}$ l'inversa di $q|_{W_{\mathbf{a}}}$, un'applicazione da $q(W_{\mathbf{a}})$ a $W_{\mathbf{a}}$.

1. Dimostra che le carte $\chi_{\mathbf{a}}$ formano un atlante liscio di $T$, le cui applicazioni di transizione sono traslazioni di vettori di $\mathbb{Z}^2$ su ogni pezzo dei loro domini.
2. Dimostra che $E(q(s, t)) = (e^{2\pi i s}, e^{2\pi i t})$ è una biiezione di $T$ su $S^1 \times S^1$ che trasporta queste carte in carte compatibili con i prodotti delle carte angolari. Quindi $T$ e $S^1 \times S^1$ sono la stessa varietà liscia.
:::

::: exercise exr:smf-hemisphere {level=2}
Sia $H = \{ (x, y, z) \in S^2 : z \ge 0 \}$. Trova carte di $H$ in $\mathbb{H}^2$ nei punti dell'equatore, dimostra che queste carte e la carta grafico $\gamma_3^+$ formano un atlante liscio, e dimostra che $\partial H$ è l'equatore.
:::

::: exercise exr:smf-two-subspaces {level=2}
Sia $V$ uno spazio vettoriale reale e $A, B$ sottospazi propri. Dimostra che $A \cup B \ne V$. Prendi $\mathbf{a} \in V \setminus A$; se $\mathbf{a} \notin B$ hai finito, altrimenti considera $\mathbf{a} + \mathbf{b}$ per un $\mathbf{b}$ adatto.
:::

::: exercise exr:smf-gr-dual {level=2}
Sia $D(S) = S^\perp$ per un piano $S$ passante per $0$ in $\mathbb{R}^3$. Dimostra che $D$ è una biiezione di $\mathrm{Gr}(2, \mathbb{R}^3)$ su $\mathbb{R}P^2$. Usa la carta dei piani $z = ax + by$, dalla decomposizione con $P$ il piano $xy$ e $Q$ l'asse $z$. Esprimi $D$ nella carta affine $\varphi_3$, e dimostra che è liscia con inversa liscia.
:::

::: exercise exr:smf-chart-lemma-conditions {level=3}
Dimostra che le condizioni 4 e 5 del @thm:smf-chart-lemma non si possono omettere.

1. Incolla due copie di $\mathbb{R}$ lungo $\mathbb{R} \setminus \{ 0 \}$ mediante l'identità, come nella retta con due origini. Verifica le condizioni da 1 a 4, e dimostra che la 5 non vale.
2. Incolla le due copie lungo $\mathbb{R} \setminus \{ 0 \}$ mediante l'applicazione $t \mapsto 1/t$ invece. Dimostra che la condizione 5 non vale ancora per la famiglia delle due carte, e che vale quando aggiungi le restrizioni delle due carte alle controimmagini di $(-1, 1)$. Dimostra che il risultato è $S^1$ con le sue carte stereografiche.
3. Trova un insieme con carte che soddisfano le condizioni 1, 2, 3 e 5 ma non la 4.
:::

::: exercise exr:smf-gr-atlas {level=3}
In $\mathrm{Gr}(2, \mathbb{R}^4)$ prendi le carte coordinate con $I = \{ 1, 2 \}$ e $J = \{ 1, 3 \}$. La carta $I$ manda il piano generato dalle colonne di $X = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix}$ in $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$. Trova il dominio dell'applicazione di transizione dalla carta $I$ alla carta $J$ in queste coordinate, e calcola l'applicazione di transizione.
:::

::: exercise exr:smf-gr-compact {level=3}
Sia $\mathcal{V}$ l'insieme delle matrici $n \times k$ $X$ con $X^{\mathsf T} X = I$, e sia $\pi(X)$ lo spazio delle colonne di $X$. Dimostra che $\mathcal{V}$ è compatto, che $\pi$ lo manda su $\mathrm{Gr}(k, \mathbb{R}^n)$, e che $\pi$ è continua nelle carte di coordinate. Concludi che $\mathrm{Gr}(k, \mathbb{R}^n)$ è compatta.
:::

::: exercise exr:smf-log-chart {level=3}
Sia $B$ la palla aperta di raggio $\pi$ e $F$ l'applicazione della @prop:smf-so3-ball. Dimostra che $F$ è un omeomorfismo di $B$ sull'insieme $V$ delle rotazioni di angolo minore di $\pi$, e che $c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert$. Dimostra che questa applicazione è un diffeomorfismo di $B$ su $\mathbb{R}^3$. Concludi che $(V, F^{-1})$ è una carta liscia di $SO(3)$.
:::

::: exercise exr:smf-product-boundary {level=3}
Sia $M$ una varietà liscia $n$-dimensionale senza bordo. Dimostra che $M \times [0, 1]$ è una varietà liscia con bordo, con $\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$. Poi spiega perché le stesse carte prodotto non rendono $[0, 1] \times [0, 1]$ una varietà liscia con bordo.
:::

::: exercise exr:smf-riemann {level=4 source=riemann1868}
Leggi la Parte I della lezione di Riemann del 1854 sulle ipotesi della geometria [@riemann1868]. Come costruisce una varietà «$n$ volte estesa» a partire da una di minore dimensione, e come riduce la determinazione di una posizione a $n$ numeri? Quali parti della @def:smf-smooth-manifold sono assenti? Riemann nomina anche varietà in cui una posizione richiede infiniti numeri. Da' i suoi esempi.
:::

::: exercise exr:smf-whitney {level=4 source=whitney1936}
Leggi l'introduzione e la Sezione 1 dell'articolo di Whitney del 1936 [@whitney1936]. Whitney definisce una varietà di classe $C^r$ mediante un insieme $M$ e applicazioni $\phi_i$ della palla unitaria aperta in $M$, con quattro ipotesi da $(\alpha)$ a $(\delta)$. Metti in corrispondenza le sue ipotesi con le condizioni del @thm:smf-chart-lemma e spiega il ruolo della sua ipotesi $(\gamma)$. Come chiama il «primo teorema fondamentale» e quale esempio di questo capitolo cita in una nota a piè di pagina?
:::

::: exercise exr:smf-compute {level=2 compute=true}
Il pacchetto `examples/G4/atlas` contiene le otto carte di $S^2$ del @thm:smf-sphere.

1. Dimostra che l'applicazione di transizione dalla carta stereografica nord $\varphi_N$ alla carta grafico superiore $\gamma_3^+$ è $\mathbf{u} \mapsto 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$ sull'insieme $\lVert \mathbf{u} \rVert > 1$, e che il suo determinante jacobiano è $4(1 - \lVert \mathbf{u} \rVert^2)/(1 + \lVert \mathbf{u} \rVert^2)^3$.
2. Confronta queste forme chiuse con `Transition` e `Jacobian` in $1000$ punti casuali di $[-3, 3]^2$, e verifica che `Transition` segnali l'intersezione esattamente quando $\lVert \mathbf{u} \rVert > 1$. Qual è il determinante in $\mathbf{u} = (2, 0)$?
3. Esegui `Check` su tutte le coppie ordinate delle otto carte. Quali coppie non si incontrano?
:::

::: exercise exr:smf-lean {level=2 lean=true}
Mathlib fa della sfera unitaria di `EuclideanSpace ℝ (Fin 3)` una varietà liscia modellata su $\mathbb{R}^2$, con le carte stereografiche. Completa le due dimostrazioni: la sfera è una varietà liscia, e ogni punto appartiene al dominio della sua carta `chartAt`.

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  sorry

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  sorry
```
:::

::: lean exr:smf-lean
:::
