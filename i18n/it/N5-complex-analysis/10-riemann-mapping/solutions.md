---
title: Soluzioni
source: content/N5-complex-analysis/10-riemann-mapping/solutions.md
source_hash: "9467406e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rmt-space
Qui $\lVert z \rVert_{K_n} = \frac{n}{n + 1} < 1$, quindi $\rho(z, 0) = \sum_{n \ge 1} 2^{-n} \frac{n}{n + 1} = 1 - \sum_{n \ge 1} \frac{2^{-n}}{n + 1}$. Con $\sum_{n \ge 1} \frac{x^{n}}{n + 1} = \frac{-\log(1 - x) - x}{x}$ in $x = \frac12$ si ottiene $1 - (2 \log 2 - 1) = 2 - 2 \log 2 \approx 0.6137$. Per $m$ generale i termini sono $2^{-n} (\frac{n}{n + 1})^m$, che tendono a $0$ per $m \to \infty$ per ogni $n$. La coda dopo $N$ termini è inferiore a $2^{-N}$, quindi $\rho(z^m, 0) \to 0$, come dev'essere, poiché $z^m \to 0$ uniformemente sui compatti di $\mathbb{D}$.
:::

::: answer chk:rmt-montel
(a) Normale: $|z^n + 1/n| \le 2$ su $\mathbb{D}$. (b) Non normale: in $z = 1/2$ i valori $e^{n/2}$ non ammettono sottosuccessione convergente. (c) Normale: su $\bar D(0, r)$ la maggiorazione è $\frac{1}{1 - r}$, quindi la famiglia è localmente limitata e si applica il teorema di Montel.
:::

::: answer chk:rmt-roots
Prendi la radice principale $h(z) = \sqrt z$. Allora $h(U)$ è il semipiano destro $\{ \operatorname{Re} w > 0 \}$ e $-h(U)$ è il semipiano sinistro. Il disco più grande centrato in $-1$ che non incontra $h(U)$ è $D(-1, 1)$, poiché la distanza da $-1$ all'asse immaginario è $1$.
:::

::: answer chk:rmt-theorem
L'applicazione $f(z) = \frac{z - i}{z + i}$ manda $\mathbb{H}$ su $\mathbb{D}$ con $f(i) = 0$ e $f'(z) = \frac{2i}{(z + i)^2}$, quindi $f'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$. Moltiplicando per $i$: l'applicazione di Riemann è $i \frac{z - i}{z + i}$, con derivata $\frac12$ in $i$. Il raggio conforme è $2$.
:::

::: answer chk:rmt-proof
Il fattore è $\frac{1}{|Q'(0)|} = \frac{1 + |c|}{2 \sqrt{|c|}} = \frac{1.36}{1.2} \approx 1.133$.
:::

::: answer chk:rmt-simply-connected
(a) No: la circonferenza $|z| = 2$ gira una volta attorno a $0 \notin U$. (b) Sì, per l'@ex:rmt-complement con la semiretta $E = [0, \infty)$. (c) Sì: il complementare è l'unione di $[0, 1)$ e $\{ |z| \ge 1 \}$, un insieme chiuso, connesso e non limitato. (d) No: la circonferenza $|z| = \frac12$ gira una volta attorno a $0$.
:::

::: answer chk:rmt-boundary
L'applicazione $f/2$ è normalizzata, quindi la sua immagine contiene $D(0, \frac14)$. Dunque $f(\mathbb{D})$ contiene $D(0, \frac12)$.
:::

::: answer chk:rmt-computing
Per l'@eq:rmt-koebe-step il fattore è $\frac{1 + 0.64}{2 \cdot 0.8} = \frac{1.64}{1.6} = 1.025$.
:::

## Esercizi

::: solution exr:rmt-locally-bounded
(a) Sì: $|z^n| \le 1$ su $\mathbb{D}$. (b) Sì. Un compatto $K \subseteq \mathbb{D}$ è contenuto in un disco $|z| \le r$ con $r < 1$, e $n r^n \to 0$, quindi $\sup_n n r^n$ è finito. (c) No: per il compatto $\{ \frac12 \}$ si ha $\sup_n \frac{n}{2} = \infty$. (d) Sì: su $|z| \le r$ ogni applicazione è limitata da $\frac{1}{1 - r}$.
:::

::: solution exr:rmt-normal-which
Su $\mathbb{D}$ la famiglia è limitata da $1$, quindi è normale per il teorema di Montel; anzi $z^n \to 0$ uniformemente sui compatti. Su $\{ |z| > 1 \}$ si ha $|2^n| \to \infty$, quindi nessuna sottosuccessione converge nemmeno nel punto $2$. Su $D(1, \frac12)$ la famiglia non è normale. Supponiamo che qui una sottosuccessione converga a $g$ uniformemente sui compatti. Su $D(1, \frac12) \cap \mathbb{D}$ il limite è $0$, quindi $g = 0$ per il teorema d'identità (@thm:cif-identity). Ma in $z = 1.2$ la sottosuccessione tende a $\infty$.
:::

::: solution exr:rmt-half-planes
L'applicazione $f(z) = \frac{z - 1}{z + 1}$ manda il semipiano destro su $\mathbb{D}$, poiché $|z - 1| < |z + 1|$ esattamente quando $\operatorname{Re} z > 0$. È una trasformazione di Möbius, quindi è iniettiva, e $f(1) = 0$. La sua derivata $\frac{2}{(z + 1)^2}$ vale $\frac12$ in $1$. Dunque $f$ è l'applicazione di Riemann e il raggio conforme è $2$. La distanza da $1$ al bordo è $d = 1$, e infatti $1 \le 2 \le 4$.
:::

::: solution exr:rmt-bounded-compact
Chiamiamo $B$ l'insieme. È una famiglia localmente limitata, quindi è normale per il teorema di Montel, e la sua chiusura in $H(U)$ è compatta. L'insieme $B$ è chiuso: se $\rho(f_k, f) \to 0$ con $f_k \in B$, allora $f_k(z) \to f(z)$ per ogni $z$, quindi $|f(z)| \le 1$. Dunque $B$ coincide con la sua chiusura ed è compatto.
:::

::: solution exr:rmt-slit-plane
La radice quadrata principale manda $\mathbb{C} \setminus (-\infty, 0]$ biiettivamente sul semipiano destro e manda $1$ in $1$, dove ha derivata $\frac12$. L'applicazione $\frac{w - 1}{w + 1}$ dell'@exr:rmt-half-planes manda il semipiano destro su $\mathbb{D}$, con derivata $\frac12$ in $1$. Dunque $f$ è conforme su $\mathbb{D}$, $f(1) = 0$ e $f'(1) = \frac12 \cdot \frac12 = \frac14$. Il raggio conforme è $4$ e la distanza dal bordo è $1$, quindi la stima dell'@eq:rmt-conformal-radius è raggiunta.
:::

::: solution exr:rmt-plane-not-disc
1. Un'applicazione conforme $f \colon \mathbb{C} \to \mathbb{D}$ è una funzione intera limitata, quindi è costante per il @thm:cif-liouville. Un'applicazione costante non è iniettiva.
2. Sia $g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$ conforme. È limitata vicino a $0$, quindi si estende olomorficamente a $\mathbb{D}$ per il @thm:laur-riemann-removable, con $|g| \le 1$. L'estensione non è costante, quindi $g(\mathbb{D})$ è aperto (@thm:argp-open-mapping) e $w = g(0)$ appartiene a $\mathbb{D}$. Poiché $g$ manda $\mathbb{D} \setminus \{ 0 \}$ su $\mathbb{D}$, esiste $z_1 \ne 0$ con $g(z_1) = w$. Prendi dischi disgiunti $D_0$ centrato in $0$ e $D_1$ centrato in $z_1$ contenuti in $\mathbb{D}$. L'insieme $g(D_0) \cap g(D_1)$ è un intorno aperto di $w$, quindi contiene un punto $w' \ne w$. Allora $w' = g(p) = g(q)$ con $p \in D_0$, $q \in D_1$ e $p \ne 0$ poiché $g(0) = w$. Dunque $g$ assume il valore $w'$ in due punti di $\mathbb{D} \setminus \{ 0 \}$, una contraddizione.
:::

::: solution exr:rmt-positive-real
Sia $f \in \mathcal{P}$ e $g = \frac{f - 1}{f + 1}$. Poiché $|f - 1| < |f + 1|$ quando $\operatorname{Re} f > 0$, l'applicazione $g$ manda $\mathbb{D}$ in $\mathbb{D}$ e $g(0) = 0$. Per il lemma di Schwarz $|g(z)| \le |z|$. Ora $f = \frac{1 + g}{1 - g}$, quindi
$$ |f(z)| \le \frac{1 + |g(z)|}{1 - |g(z)|} \le \frac{1 + |z|}{1 - |z|}, $$
poiché $t \mapsto \frac{1 + t}{1 - t}$ cresce su $[0, 1)$. Su $|z| \le r$ ogni elemento di $\mathcal{P}$ è limitato da $\frac{1 + r}{1 - r}$. Dunque $\mathcal{P}$ è localmente limitata e normale per il teorema di Montel.
:::

::: solution exr:rmt-annulus
Supponiamo che $g^2 = z$ su $A$. Allora $g$ non ha zeri e $2 g g' = 1$, quindi $\frac{g'}{g} = \frac{1}{2z}$. Sia $\gamma$ la circonferenza $|z| = \frac32$. Allora $\oint_\gamma \frac{g'}{g} \, dz = \oint_{g \circ \gamma} \frac{dw}{w} = 2\pi i \, n(g \circ \gamma, 0)$, un multiplo intero di $2\pi i$ per il @thm:cint-index-integer. Ma $\oint_\gamma \frac{dz}{2z} = \pi i$. Questa è una contraddizione.
:::

::: solution exr:rmt-conformal-radius
(a) L'applicazione $e^z$ manda la striscia biiettivamente su $\mathbb{H}$ e $\frac{i\pi}{2}$ in $i$. L'applicazione $h(w) = i \frac{w - i}{w + i}$ è l'applicazione di Riemann di $\mathbb{H}$ con punto base $i$, con $h'(i) = \frac12$. La derivata di $h(e^z)$ in $\frac{i\pi}{2}$ è $\frac12 \cdot i$. Dunque l'applicazione di Riemann è $f(z) = -i \, h(e^z)$, con $f'(\frac{i\pi}{2}) = \frac12$, e il raggio conforme è $2$. La distanza dal bordo è $d = \frac{\pi}{2}$, e $\frac{\pi}{2} \le 2 \le 2\pi$.

(b) L'applicazione $z^2$ manda il quadrante biiettivamente su $\mathbb{H}$ e $1 + i$ in $2i$. L'applicazione $\frac{w - 2i}{w + 2i}$ manda $\mathbb{H}$ su $\mathbb{D}$ con derivata $\frac{4i}{(4i)^2} = -\frac{i}{4}$ in $2i$. La composta ha derivata $-\frac{i}{4} \cdot 2(1 + i) = \frac{1 - i}{2} = \frac{\sqrt{2}}{2} e^{-i\pi/4}$ in $1 + i$. Dunque l'applicazione di Riemann è $f(z) = e^{i\pi/4} \frac{z^2 - 2i}{z^2 + 2i}$ con $f'(1 + i) = \frac{\sqrt{2}}{2}$, e il raggio conforme è $\sqrt{2}$. Qui $d = 1$, e $1 \le \sqrt{2} \le 4$.
:::

::: solution exr:rmt-real-symmetric
Poni $g(z) = \overline{f(\bar z)}$. È olomorfa su $U$, poiché le sue serie di potenze hanno i coefficienti coniugati di quelle di $f$. È una biiezione di $U$ su $\mathbb{D}$, con $g(a) = \overline{f(a)} = 0$ e $g'(a) = \overline{f'(a)} = f'(a) > 0$. Per il @thm:rmt-uniqueness, $g = f$. Per $x \in U$ reale si ha $f(x) = \overline{f(x)}$, quindi $f(x)$ è reale.
:::

::: solution exr:rmt-montel-converse
Supponiamo che una famiglia normale $\mathcal{F}$ non sia localmente limitata. Allora esistono un compatto $K \subseteq U$ e $f_n \in \mathcal{F}$ con $\sup_K |f_n| \ge n$. Una sottosuccessione converge uniformemente su $K$ a una funzione continua $f$, che è limitata su $K$, diciamo da $C$. Allora $\sup_K |f_n| \le C + 1$ per $n$ sufficientemente grande nella sottosuccessione, una contraddizione.
:::

::: solution exr:rmt-vitali
Per il teorema di Montel ogni sottosuccessione di $(f_n)$ contiene un'altra sottosuccessione che converge uniformemente sui compatti. Siano $g$ e $h$ due limiti di questo tipo. Entrambe coincidono con $\lim f_n(z)$ per $z \in E$, quindi $g = h$ su $E$, e $g = h$ su $U$ per il teorema d'identità (@thm:cif-identity). Chiamiamo $f$ questo limite comune. Supponiamo che $f_n \not\to f$ uniformemente sui compatti. Allora esistono un compatto $K$, un $\varepsilon > 0$ e una sottosuccessione con $\sup_K |f_n - f| \ge \varepsilon$. Un'altra sottosuccessione converge uniformemente sui compatti e il suo limite è $f$, una contraddizione.
:::

::: solution exr:rmt-automorphisms
1. Se $T$ è un automorfismo di $\mathbb{D}$, allora $f^{-1} \circ T \circ f$ è una biiezione olomorfa di $U$ su se stessa. Viceversa, per un automorfismo $S$ di $U$ l'applicazione $T = f \circ S \circ f^{-1}$ è un automorfismo di $\mathbb{D}$, e $S = f^{-1} \circ T \circ f$.
2. Se $S(a) = a$, allora $T(0) = 0$, quindi $T(w) = e^{i\theta} w$ per il @thm:conf-disc-automorphisms. Per la regola della catena $S'(a) = (f^{-1})'(0) \, e^{i\theta} f'(a) = e^{i\theta}$. Se $S'(a) > 0$, allora $e^{i\theta} = 1$ e $S$ è l'identità.
3. Per $b \in U$ l'applicazione $S = f^{-1} \circ \varphi_{-f(b)} \circ f$ è un automorfismo di $U$ con $S(a) = b$, poiché $\varphi_{-f(b)}(0) = f(b)$. Chiamiamo questa applicazione $S_b$. Allora $S_c \circ S_b^{-1}$ è un automorfismo di $U$ che porta $b$ in $c$.
:::

::: solution exr:rmt-quarter
1. Scrivi $g(z) = \sum_{k \le 1} c_k z^k$ con $c_1 = 1$, $c_0 = b_0$ e $c_{-n} = b_n$. Per $z = r e^{i\theta}$ si ha $\bar g = \sum_k \bar c_k r^k e^{-ik\theta}$ e $dg = \sum_k k c_k r^k e^{ik\theta} \, i \, d\theta$. I prodotti di termini con $k$ diversi hanno integrale $0$ su $[0, 2\pi]$, quindi
$$ \frac{1}{2i} \oint \bar g \, dg = \pi \sum_k k |c_k|^2 r^{2k} = \pi \Big( r^2 - \sum_{n \ge 1} n |b_n|^2 r^{-2n} \Big). $$
Poiché $g$ è iniettiva, l'immagine della circonferenza è una curva di Jordan e l'integrale è l'area della regione limitata al suo interno, che non è negativa. Quindi $\sum_{n \le N} n |b_n|^2 r^{-2n} \le r^2$ per ogni $N$. Fai tendere $r$ a $1$ e poi $N$ a $\infty$.
2. La funzione $f(z)/z$ non ha zeri su $\mathbb{D}$, poiché $0$ è l'unico zero di $f$ ed è semplice. Quindi $f(z^2)/z^2$ ammette una radice quadrata olomorfa che vale $1$ in $0$ (@cor:cint-log-simply-connected), e $h$ è olomorfa. È dispari, poiché $h(-z) = -z \sqrt{f(z^2)/z^2} = -h(z)$. Se $h(z_1) = h(z_2)$, allora $f(z_1^2) = f(z_2^2)$, quindi $z_1^2 = z_2^2$ e $z_1 = \pm z_2$. Se $z_1 = -z_2$, allora $h(z_1) = -h(z_2) = -h(z_1)$, quindi $h(z_1) = 0$ e $z_1 = z_2 = 0$. Dunque $h$ è iniettiva. La sua serie è $h(z) = z + \frac{a_2}{2} z^3 + \dots$, quindi $g(z) = 1/h(1/z) = z - \frac{a_2}{2} z^{-1} + \dots$ per $|z| > 1$. L'applicazione $g$ è iniettiva, quindi il punto 1 dà $|b_1| = \frac{|a_2|}{2} \le 1$.
3. L'applicazione $F = \frac{w f}{w - f}$ è $f$ seguita da una trasformazione di Möbius, quindi è univalente e $F(0) = 0$. La sua serie è $F(z) = f(z) \big( 1 + \frac{f(z)}{w} + \dots \big) = z + \big( a_2 + \frac1w \big) z^2 + \dots$. Per il punto 2, $|a_2 + \frac1w| \le 2$, quindi $\frac{1}{|w|} \le 2 + |a_2| \le 4$.
:::

::: solution exr:rmt-caratheodory
1. Poni $z = z_0 + \rho e^{i\theta}$. L'arco $C_\rho$ corrisponde a un intervallo di $\theta$ di lunghezza inferiore a $\pi$. Per la disuguaglianza di Cauchy-Schwarz,
$$ L(\rho)^2 = \Big( \int |g'(z)| \, \rho \, d\theta \Big)^2 \le \pi \rho^2 \int |g'(z)|^2 \, d\theta. $$
Dividi per $\rho$ e integra rispetto a $\rho \in (\delta, \sqrt\delta)$. Il secondo membro diventa $\pi$ volte l'integrale di $|g'|^2$ su una parte di $\mathbb{D}$, che è l'area della sua immagine, al più $\operatorname{area}(U)$. Poiché $\int_\delta^{\sqrt\delta} \frac{d\rho}{\rho} = \frac12 \log \frac1\delta$, il valore minimo di $L(\rho)^2$ sull'intervallo è al più $\frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$.
2. Supponiamo che $g$ non sia uniformemente continua. Allora esistono $\varepsilon > 0$ e $z_n, z_n'$ con $|z_n - z_n'| \to 0$ e $|g(z_n) - g(z_n')| \ge \varepsilon$. Passando a una sottosuccessione, entrambi tendono a un punto $z_0$, con $|z_0| = 1$, poiché $g$ è uniformemente continua sui compatti di $\mathbb{D}$. Possiamo assumere $\varepsilon < \operatorname{dist}(g(0), J)$. Scegli $\eta < \frac{\varepsilon}{3}$ come nel suggerimento per $\frac{\varepsilon}{3}$, poi $\delta$ abbastanza piccolo affinché la stima del punto 1 sia inferiore a $\eta^2$ e $0 \notin D(z_0, \sqrt\delta)$. Prendi $\rho$ dal punto 1. La curva $g(C_\rho)$ ha lunghezza inferiore a $\eta$, quindi ha due estremi $p, q$, che appartengono a $J$, poiché $g(z)$ lascia ogni compatto di $U$ per $|z| \to 1$. Quindi $|p - q| < \eta$, e un arco $\beta$ di $J$ da $p$ a $q$ ha diametro inferiore a $\frac{\varepsilon}{3}$. La curva $g(C_\rho)$ divide $U$ in due parti, delimitate da $g(C_\rho) \cup \beta$ e da $g(C_\rho)$ con l'altro arco. Una parte è $g(D(z_0, \rho) \cap \mathbb{D})$ e l'altra contiene $g(0)$. La parte interna a $g(C_\rho) \cup \beta$ ha diametro inferiore a $\frac{2\varepsilon}{3}$ e il suo bordo incontra $J$, quindi non contiene $g(0)$, poiché $\varepsilon < \operatorname{dist}(g(0), J)$. Dunque $g(D(z_0, \rho) \cap \mathbb{D})$ è questa parte. Per $n$ sufficientemente grande sia $z_n$ sia $z_n'$ appartengono a $D(z_0, \rho)$, quindi $|g(z_n) - g(z_n')| < \varepsilon$, una contraddizione. Una funzione uniformemente continua su $\mathbb{D}$ si estende continuamente a $\bar{\mathbb{D}}$, poiché trasforma successioni di Cauchy in successioni di Cauchy e $\mathbb{C}$ è completo (@def:cmpl-complete).
:::

::: solution exr:rmt-square-compute
1. Il metodo di Simpson, con la sostituzione $t = 1 - s^2$ nel primo integrale per eliminare la singolarità in $1$, dà $K = 1.311029$ e $\int_0^1 (1 + t^4)^{-1/2} \, dt = 0.927037 = K/\sqrt{2}$. L'applicazione $G$ dell'@eq:rmt-square è reale su $(-1, 1)$ e manda $1$ nel punto medio $\frac12$ del lato destro di $Q$. Quindi $A \int_0^1 (1 + t^4)^{-1/2} \, dt = \frac12$, e l'integrale è $\frac{1}{2A} = \frac{K}{\sqrt{2}}$.
2. Il test `TestSquare` in `riemannmap_test.go` fa proprio questo: chiama `New` con una curva che percorre una volta il bordo di $Q$ e $400$ campioni, poi chiama `Step` ripetutamente, poi `Bounds`. Dopo $200$ passi l'intervallo è $[1.8094, 1.8666]$, e dopo $400$ passi è $[1.8312, 1.8602]$. Entrambi contengono $\sqrt{2} K = 1.854075$.
3. Dalla tabella, $n (1 - r_n)$ vale $5.4$, $5.8$, $6.1$ e $6.2$ per $n = 50, 100, 200, 400$, quindi $C \approx 6.2$. L'ampiezza dell'intervallo è $|F_n'(a)| (\frac{1}{r_n} - 1) \approx 1.85 \cdot \frac{6.2}{n}$. È inferiore a $10^{-3}$ per $n \approx 11\,500$ passi. I campioni devono quindi essere più fitti, poiché l'errore di campionamento deve restare inferiore a $10^{-3}$.
:::

::: solution exr:rmt-lean
Il primo enunciato è `BoundedContinuousFunction.arzela_ascoli` con il compatto $\bar D(0, R)$ come insieme dei valori. Il secondo è `TendstoLocallyUniformlyOn.differentiableOn`, il teorema di Weierstrass in Mathlib.

```lean
example {α : Type*} [TopologicalSpace α] [CompactSpace α]
    (A : Set (BoundedContinuousFunction α ℂ)) (R : ℝ)
    (hA : ∀ f ∈ A, ∀ x, ‖f x‖ ≤ R)
    (hE : Equicontinuous fun f : A => (f : α → ℂ)) :
    IsCompact (closure A) :=
  BoundedContinuousFunction.arzela_ascoli (Metric.closedBall 0 R)
    (isCompact_closedBall 0 R) A (fun f x hf => by simpa using hA f hf x) hE

example {U : Set ℂ} (hU : IsOpen U) {F : ℕ → ℂ → ℂ} {f : ℂ → ℂ}
    (hF : ∀ n, DifferentiableOn ℂ (F n) U)
    (hlim : TendstoLocallyUniformlyOn F f Filter.atTop U) :
    DifferentiableOn ℂ f U :=
  hlim.differentiableOn (Filter.Eventually.of_forall hF) hU
```
:::
