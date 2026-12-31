---
title: Soluzioni
source: content/G17-geometric-group-theory/02-quasi-isometries/solutions.md
source_hash: "3707490c"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:qiso-opening
1. Di al più $1$, poiché ogni numero si muove di al più $\frac12$.
2. No. Sugli assi la distanza $n$ va in $|a|n$ e $|b|n$, quindi $|a| = |b| = 1$. Allora la distanza $2n$ da $(0, 0)$ a $(n, n)$ va in $\sqrt2 \, n$, e la differenza non è limitata.
:::

::: answer chk:qiso-definition
1. Arrotonda ogni coordinata all'intero più vicino. Questo sposta un punto di al più $\frac{\sqrt2}{2}$.
2. Qui $D = 1$, e $S_H$ è formato dagli $h \neq 0$ in $H$ con $|h| \leq 3$, quindi $S_H = \{ 2, -2 \}$. Le costanti sono $L = 3$ e $C = 1$. Per il generatore $2$ di $H$ vale $|h| = 2|h|_H$, quindi con $C = 0$ la costante migliore è $L = 2$.
3. Per i cammini in cui i lati $1$, $3$ e $5$ sono lati di accoppiamento. L'immagine ha lunghezza $2$.
:::

::: answer chk:qiso-svarc-milnor
1. L'insieme compatto $K = [-\frac12, \frac12]$ dà $D = \frac12$. Quindi $S = \{ \pm 1, \pm 2 \}$ e $L = 2D + 1 = 2$.
2. $\epsilon = \pi$. La palla aperta di raggio $\pi$ è la circonferenza privata di un punto, ed è uniformemente rivestita. Per un raggio maggiore la palla è tutta la circonferenza, che non è uniformemente rivestita dalla retta.
3. Sì. Il gruppo fondamentale dell'anello è $\mathbb{Z}$, quindi è il @cor:qiso-universal-cover. Il rivestimento è una striscia $\mathbb{R} \times [0, 1]$, ma la sua metrica non è quella del piano.
:::

::: answer chk:qiso-surface
1. Ora $\cosh c = \cosh a \cosh b$. Per $a$ grande si ha $\cosh a \approx \frac12 e^a$, quindi $c \approx a + b - \log 2$. Il percorso lungo i due cateti è quasi il più breve. Nel piano $c$ sarebbe $\frac{1}{\sqrt2}(a + b)$ per $a = b$.
2. I numeri sono $0, 3, 2, 1, 4, 7, 6, 5, 8, 11, 10, 9$, e poi di nuovo $0$.
3. Il triangolo rettangolo ha due angoli uguali $\frac{\pi}{4g}$, quindi i suoi due cateti sono uguali. Un cateto è il raggio della circonferenza inscritta e l'altro è metà di un lato.
:::

::: answer chk:qiso-invariants
1. No. $\mathbb{Z} \times \mathbb{Z}/2$ ha un elemento così, ed è quasi-isometrico al suo sottogruppo $\mathbb{Z}$ di indice $2$.
2. $K = 1$ e $M = \max(\rho, 4)$. Quindi $R$ è formato da tutte le parole di lunghezza al più $\max(\rho, 4)$ che valgono $1$ in $G$.
3. Ha $61$ vicini: $2$ per passi e $59$ per cambi della lampada.
:::

::: answer chk:qiso-quasigeodesics
1. La prima lo è. La distanza tra $\gamma(s)$ e $\gamma(t)$ è almeno $|s - t|$. È al più $|s - t| + \sqrt{|s - t|} \leq 2|s - t| + 1$. La seconda non lo è, poiché $\gamma(n)$ e $\gamma(n + 1)$ hanno distanza maggiore di $2n$.
2. L'angolo ha distanza $\frac{n}{\sqrt2}$ dalla diagonale.
:::

::: answer chk:qiso-cones
1. È $1$. L'insieme degli $n$ con $(-1)^n = 1$ sta in $\omega$.
2. Il punto $(0, 3) \in \mathbb{R}^2$, poiché $\frac{\sqrt n}{n} \to 0$.
3. È di nuovo $[0, \infty)$, con la distanza usuale. La dimostrazione è quella dell'@ex:qiso-cone-lattice.
:::

::: answer chk:qiso-rigidity
1. La prima riga con $n = 1$, e anche la seconda riga. $G$ ha un sottogruppo di indice finito isomorfo a $\mathbb{Z}$. Può non essere isomorfo a $\mathbb{Z}$, come mostrano $\mathbb{Z} \times \mathbb{Z}/2$ e il gruppo diedrale infinito.
2. $4$ e $8$ sono potenze di $2$, quindi $BS(1, 4)$ e $BS(1, 8)$ sono quasi-isometrici. $2$ e $3$ non sono potenze di un intero, quindi $BS(1, 2)$ e $BS(1, 3)$ non lo sono.
:::

## Esercizi

::: solution exr:qiso-sine
La derivata $2 + \cos x$ sta tra $1$ e $3$. Per il teorema del valore medio $|x - y| \leq |f(x) - f(y)| \leq 3|x - y|$. Questo dà $L = 3$ e $C = 0$. Inoltre $|\sin x - \sin y| \leq 2$, quindi $2|x - y| - 2 \leq |f(x) - f(y)| \leq 2|x - y| + 2$. Questo dà $L = 2$ e $C = 2$. L'applicazione $f$ è continua e non è limitata superiormente né inferiormente, quindi è suriettiva.
:::

::: solution exr:qiso-square
I punti $n$ e $n + 1$ hanno distanza $1$, e le loro immagini hanno distanza $2n + 1$. Per $n > L + C$ questa è maggiore di $L \cdot 1 + C$. Quindi nessuna costante funziona.
:::

::: solution exr:qiso-bounded
Se tutte le distanze in $X$ sono al più $D$, allora l'applicazione da $X$ a un punto soddisfa $d(x, x') - D \leq 0 \leq d(x, x') + D$ ed è suriettiva. Quindi è una quasi-isometria con costanti $(1, D)$. Nell'altro verso, supponi che $X$ sia quasi-isometrico a un punto. Allora esiste una quasi-isometria da $X$ a un punto, per la @prop:qiso-inverse. La sua minorazione è $\frac1L d(x, x') - C \leq 0$, quindi tutte le distanze sono al più $LC$.
:::

::: solution exr:qiso-translations
Per nessun $v$. Se $v = 0$, allora ogni $n$ fissa ogni punto, e la proprietà 2 della @def:qiso-geometric-action non vale. Se $v \neq 0$, sia $K$ un compatto. Allora tutti gli insiemi $K + nv$ stanno entro una distanza fissata dalla retta $\mathbb{R}v$. Non coprono il piano, e la proprietà 3 non vale.
:::

::: solution exr:qiso-composite
Sia $d = d(x, x')$. I due maggiorazioni danno
$$ d(f_2(f_1(x)), f_2(f_1(x'))) \leq L_2(L_1 d + C_1) + C_2 = L_1L_2 \, d + (L_2C_1 + C_2) . $$
I due minorazioni danno almeno $\frac{1}{L_2} \big( \frac{1}{L_1} d - C_1 \big) - C_2 = \frac{1}{L_1L_2} d - \frac{C_1}{L_2} - C_2$. Poiché $L_2 \geq 1$, si ha $\frac{C_1}{L_2} \leq L_2C_1$.

Ora supponi che tutte e due siano quasi-isometrie e sia $z \in Z$. Esiste $y \in Y$ con $d(f_2(y), z) \leq C_2$, e $x \in X$ con $d(f_1(x), y) \leq C_1$. Allora $d(f_2(f_1(x)), f_2(y)) \leq L_2C_1 + C_2$, quindi $f_2(f_1(x))$ ha distanza al più $L_2C_1 + 2C_2$ da $z$.
:::

::: solution exr:qiso-half-line
Sia $f \colon \mathbb{R} \to [0, \infty)$ un embedding quasi-isometrico con costanti $(L, C)$. Per interi $m \geq 0$ si ha $|f(\pm m) - f(0)| \geq \frac{m}{L} - C$. Quindi $f(m) \to \infty$ e $f(-m) \to \infty$ per $m \to \infty$, poiché i valori non sono negativi.

Sia $n \geq 0$ con $v = f(n) \geq f(0)$. Prendi il più piccolo $m \geq 0$ con $f(-m) \geq v$. Se $m = 0$, allora $f(0) = v$. Se $m > 0$, allora $f(-(m - 1)) < v$, e un passo cambia $f$ di al più $L + C$. In tutti e due i casi $|f(-m) - f(n)| \leq L + C$. La minorazione dà
$$ n \leq n + m = |n - (-m)| \leq L(L + C + C) . $$
Questo è falso per $n$ grande. Un'altra dimostrazione usa i coni. Per il @thm:qiso-cone-invariant si ottiene un'applicazione continua iniettiva $\hat f \colon \mathbb{R} \to [0, \infty)$ con $|\hat f(s) - \hat f(t)| \geq \frac1L |s - t|$. È monotona, quindi è limitata su una delle due semirette di $\mathbb{R}$, una contraddizione.
:::

::: solution exr:qiso-dihedral
La composizione delle due applicazioni è $x \mapsto x + 1$ o la sua inversa. Tutti gli elementi di $D_\infty$ hanno la forma $x \mapsto \pm x + n$ con $n \in \mathbb{Z}$.

Primo modo: le applicazioni $x \mapsto x + n$ formano un sottogruppo di indice $2$ isomorfo a $\mathbb{Z}$. Usa la parte 2 della @prop:qiso-first.

Secondo modo: $D_\infty$ agisce su $\mathbb{R}$ per isometrie, e i traslati di $[0, 1]$ coprono $\mathbb{R}$. Sia $B$ la palla di raggio $r$ intorno a $x$. Se $\gamma(y) = \pm y + n$ e $\gamma B$ incontra $B$, allora $|\pm x + n - x| \leq 2r$, e questo vale per un numero finito di $n$. Quindi l'azione è geometrica. Per il @thm:qiso-svarc-milnor, $D_\infty$ è quasi-isometrico a $\mathbb{R}$, e quindi a $\mathbb{Z}$.
:::

::: solution exr:qiso-polygon
Poiché $n \geq 5$, si ha $\cot \frac{\pi}{n} > 1$. Sia $\cosh r = \cot \frac{\pi}{n}$, e prendi un triangolo rettangolo con due cateti di lunghezza $r$. I suoi angoli acuti sono uguali, e per l'@eq:qiso-right-triangle soddisfano $\cot \alpha = \cosh r$, quindi $\alpha = \frac{\pi}{n}$. Disponi $2n$ copie intorno a un punto, ognuna l'immagine speculare della successiva. La somma degli angoli in questo punto è $2n \cdot \frac{\pi}{n} = 2\pi$. Ottieni un $n$-gono regolare con angolo $\frac{2\pi}{n}$ in ogni vertice, e la somma è $2\pi$. Metà di un lato è un cateto, quindi $\cosh \frac s2 = \cot \frac{\pi}{n}$. Il raggio della circonferenza circoscritta è l'ipotenusa, quindi $\cosh R = \cot^2 \frac{\pi}{n}$.

Per il genere $3$ si ha $n = 12$ e $\cot \frac{\pi}{12} = 2 + \sqrt3 = 3.7321$. Quindi $s = 2 \cdot 1.9917 = 3.9833$, e $\cosh R = 7 + 4\sqrt3 = 13.928$ dà $R = 3.3258$. Per $n$ grande il lato non è limitato: $\cot \frac{\pi}{n} \approx \frac{n}{\pi}$, quindi $s \approx 2 \log \frac{2n}{\pi}$.
:::

::: solution exr:qiso-heisenberg
Sia $f \colon H(\mathbb{Z}) \to \mathbb{Z}^3$ un embedding quasi-isometrico con costanti $(L, C)$. Per $m \geq 1$ considera gli elementi $z^r y^q x^p$ con $|p|, |q| \leq m$ e $|r| \leq m^2$. Sono distinti, e ce ne sono $(2m + 1)^2(2m^2 + 1) \geq 8m^4$. Per la @prop:wmet-heisenberg-centre le loro lunghezze sono al più $(4m + 4) + 2m = 6m + 4$. Quindi le loro immagini stanno nella palla di raggio $\varrho = L(6m + 4) + C$ intorno a $f(1)$. Questa palla ha al più $(2\varrho + 1)^3 \leq cm^3$ punti, con una costante $c$ che non dipende da $m$.

Due elementi con la stessa immagine hanno distanza al più $LC$. Quindi al più $M$ elementi hanno la stessa immagine, dove $M$ è il numero di elementi nella palla di raggio $LC$ in $H(\mathbb{Z})$. Quindi $8m^4 \leq M c m^3$ per ogni $m$. Questo è falso per $m$ grande.
:::

::: solution exr:qiso-tree-plane
Sia $f \colon \mathbb{H}^2 \to T_3$ un embedding quasi-isometrico con costanti $(L, C)$, dove $T_3$ ha lati di lunghezza $1$. Sia $\ell$ una retta per $p \in \mathbb{H}^2$, e siano $x, x'$ i due punti di $\ell$ alla distanza $\varrho$ da $p$. Sia $m$ il punto medio della geodetica in $T_3$ da $f(x)$ a $f(x')$.

*Tutti e due gli archi passano vicino a $m$.* Scegli punti sull'arco superiore da $x$ a $x'$ con passi di al più $1$. Le loro immagini hanno passi di al più $L + C$. In un albero $m$ separa $f(x)$ da $f(x')$. Quindi la geodetica tra due immagini vicine contiene $m$. Ottieni un punto $u$ sull'arco superiore con $d(f(u), m) \leq L + C$, e allo stesso modo un punto $w$ sull'arco inferiore. Quindi
$$ d(u, w) \leq L \big( 2(L + C) + C \big) = E , $$
e $E$ non dipende da $\varrho$.

*$u$ è lontano da $x$ e $x'$.* Si ha $d(m, f(x)) = \frac12 d(f(x), f(x')) \geq \frac{\varrho}{L} - \frac C2$. Quindi $d(f(u), f(x)) \geq \frac{\varrho}{L} - \frac{C}{2} - L - C$, e $d(u, x) \geq \frac1L \big( d(f(u), f(x)) - C \big)$. Questo tende all'infinito con $\varrho$, e lo stesso vale per $x'$. Scegli $\varrho$ abbastanza grande perché tutte e due le distanze siano maggiori di $2E$.

*La contraddizione.* La geodetica da $u$ a $w$ incontra $\ell$ in un punto $c$. Sia $x$ uno dei due estremi dallo stesso lato di $p$ rispetto a $c$. Allora
$$ d(c, x) = |\varrho - d(p, c)| = |d(p, u) - d(p, c)| \leq d(u, c) . $$
Quindi $d(u, x) \leq 2d(u, c) \leq 2d(u, w) \leq 2E$, una contraddizione. La stessa dimostrazione funziona per il piano euclideo.
:::

::: solution exr:qiso-tree-cone
Sia $T = T_k$ e $Q = \operatorname{Cone}_\omega(T)$. Siano $\xi = [x_n]$ e $\eta = [y_n]$ punti distinti di $Q$. Sia $c_n \colon [0, 1] \to T$ che percorre a velocità costante la geodetica da $x_n$ a $y_n$. Allora $c(t) = [c_n(t)]$ soddisfa $d_\omega(c(s), c(t)) = |s - t| \, d_\omega(\xi, \eta)$, quindi la sua immagine $I$ è un arco da $\xi$ a $\eta$.

*Un punto $m = c(t)$ con $0 < t < 1$ appartiene a ogni cammino da $\xi$ a $\eta$.* Supponi che un cammino non incontri $m$. È compatto, quindi tutti i suoi punti hanno distanza almeno $\epsilon > 0$ da $m$. Scegli punti $\xi = \zeta_0, \zeta_1, \dots, \zeta_q = \eta$ sul cammino con $d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$, e poni $\zeta_i = [z^i_n]$ con $z^0_n = x_n$ e $z^q_n = y_n$. Nell'albero la geodetica da $x_n$ a $y_n$ sta nell'unione delle geodetiche da $z^{i-1}_n$ a $z^i_n$. Quindi per ogni $n$ esiste un $i$ tale che $m_n = c_n(t)$ sta sulla geodetica da $z^{i-1}_n$ a $z^i_n$. Uno stesso $i$ va bene per tutti gli $n$ di un insieme in $\omega$, poiché gli $i$ sono finiti. Per questi $n$ si ha $d(m_n, z^i_n) \leq d(z^{i-1}_n, z^i_n)$. Quindi $d_\omega(m, \zeta_i) \leq d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$, una contraddizione.

*Un solo arco.* Sia $A$ un arco da $\xi$ a $\eta$. Allora $I \subseteq A$. Un arco privato di uno dei suoi punti interni non è connesso, con i suoi estremi in componenti diverse. $I$ è connesso e contiene tutti e due gli estremi, quindi $I = A$.

*Tre componenti.* Sia $\xi = [x_n]$ un punto qualsiasi di $Q$. Possiamo prendere i vertici $x_n$, poiché un cambio di al più $\frac12$ non conta. Il vertice $x_n$ ha tre vicini distinti. Prosegui da ognuno di essi, senza tornare indietro, fino ai vertici $y^1_n, y^2_n, y^3_n$ alla distanza $n$ da $x_n$. Allora $x_n$ è il punto medio della geodetica da $y^i_n$ a $y^j_n$ per $i \neq j$. Quindi $\xi$ è il punto medio dell'arco da $[y^i_n]$ a $[y^j_n]$, e ogni cammino tra questi punti incontra $\xi$. I tre punti stanno in tre componenti per archi distinte di $Q$ privato di $\xi$.
:::

::: solution exr:qiso-volume
Sia $G = \pi_1(M)$ che agisce su $X$ per trasformazioni di rivestimento, con un insieme finito di generatori $S$. Sia $q \colon X \to M$ l'applicazione di rivestimento. È un'isometria locale, quindi conserva le lunghezze dei cammini, e la distanza di $X$ è la metrica del @cor:qiso-universal-cover. Quindi l'azione è geometrica. Conserva i volumi, poiché le trasformazioni di rivestimento conservano la metrica riemanniana.

*Prima stima.* Sia $\mu$ il massimo di $d(x_0, sx_0)$ con $s \in S$. Per la proprietà 2 ci sono solo un numero finito di punti $gx_0$ vicini a $x_0$, quindi $r = \frac12 \min \{ d(x_0, gx_0) : g \neq 1 \}$ è positivo. (Prendi $r = 1$ se $G$ è banale.) Le palle aperte di raggio $r$ intorno ai punti $gx_0$ sono disgiunte, e tutte hanno lo stesso volume $v > 0$. Per $|g| \leq s$ stanno nella palla di raggio $\mu s + r$ intorno a $x_0$. Quindi $b(s) \, v \leq V(\mu s + r)$.

*Seconda stima.* Sia $D$ tale che ogni punto di $X$ abbia distanza al più $D$ dall'orbita di $x_0$, e siano $(L, C)$ costanti per l'applicazione orbita. Se $d(x, x_0) \leq s$, prendi $g$ con $d(x, gx_0) \leq D$. Allora $d(x_0, gx_0) \leq s + D$, quindi $|g| \leq L(s + D + C)$. Quindi la palla di raggio $s$ è coperta da $b(L(s + D + C))$ palle di volume $V(D)$, e $V(s) \leq V(D) \, b(L(s + D + C))$.

Sia $A$ il più grande tra $\mu$, $r$, $\frac1v$, $V(D)$ e $L(D + C + 1)$. Poiché $b$ e $V$ sono non decrescenti, tutte e due le affermazioni seguono. Milnor usa questo confronto per passare dalla curvatura di $M$ alla crescita di $\pi_1(M)$ [@milnor1968].
:::

::: solution exr:qiso-orbit-constants
Ci sono $3193$ elementi di lunghezza al più $4$, quindi l'elenco contiene anche $1807$ elementi di lunghezza $5$. Il programma dà

| $C$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| miglior $L$ | $3.0571$ | $2.8571$ | $2.6571$ | $2.4571$ |

Il quoziente minimo $\frac{d(0, \gamma 0)}{|\gamma|}$ nell'elenco è $1.2242$. Quindi la minorazione dell'@eq:qiso-embedding vale con $L = 1$ e $C = 0$, e decide la maggiorazione. La distanza massima per la lunghezza $5$ è $5 \cdot 2r = 15.2857$, quindi $L = 2r - \frac{C}{5}$ con $2r = 3.0571$.

Per tutto il gruppo una $C$ maggiore non aiuta. Se attraversi sempre lati opposti, i centri stanno su una retta, e un elemento di lunghezza al più $n$ sposta $0$ di $2rn$. La sua lunghezza è $n$, poiché $d(0, \gamma 0) \leq 2r|\gamma|$. Quindi $2rn \leq Ln + C$ per ogni $n$, e $L \geq 2r$. Con $C = 0$ e $L = 2r$ la maggiorazione vale per tutti gli elementi. Il programma ha controllato la minorazione solo per gli elementi dell'elenco.
:::

::: solution exr:qiso-lean-composite
La maggiorazione per $f_2$ è usato nei punti $f_1(x)$ e $f_1(x')$. Quella per $f_1$ è moltiplicata per $L_2 \geq 0$. Il resto è lineare.

```lean
example {X Y Z : Type*} [PseudoMetricSpace X]
    [PseudoMetricSpace Y] [PseudoMetricSpace Z]
    {f₁ : X → Y} {f₂ : Y → Z} {L₁ C₁ L₂ C₂ : ℝ} (hL₂ : 0 ≤ L₂)
    (h₁ : ∀ x x', dist (f₁ x) (f₁ x') ≤ L₁ * dist x x' + C₁)
    (h₂ : ∀ y y', dist (f₂ y) (f₂ y') ≤ L₂ * dist y y' + C₂)
    (x x' : X) :
    dist (f₂ (f₁ x)) (f₂ (f₁ x'))
      ≤ L₁ * L₂ * dist x x' + (L₂ * C₁ + C₂) := by
  have h := mul_le_mul_of_nonneg_left (h₁ x x') hL₂
  linarith [h₂ (f₁ x) (f₁ x')]
```
:::
