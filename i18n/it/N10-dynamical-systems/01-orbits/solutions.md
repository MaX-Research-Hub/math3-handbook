---
title: Soluzioni
source: content/N10-dynamical-systems/01-orbits/solutions.md
source_hash: "a5dfacf9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:orb-systems
1. $D(\frac15) = \frac25$, $D^2(\frac15) = \frac45$ e $D^3(\frac15) = \frac35$. Per l'applicazione a tenda, $T(\frac15) = \frac25$, $T^2(\frac15) = \frac45$ e $T^3(\frac15) = 2 - \frac85 = \frac25$.
2. $0$ e $1 - 1/3.9 = \frac{29}{39} = 0.7436$.
3. Le applicazioni $\varphi_t(x) = \operatorname{sign}(x) |x|^{3^t}$ soddisfano $\varphi_0 = \mathrm{id}$ e $\varphi_{t+s} = \varphi_t \circ \varphi_s$, poiché $(|x|^{3^s})^{3^t} = |x|^{3^{t+s}}$, e $\varphi_1(x) = x^3$. La derivata in $t = 0$ dà il campo $f(x) = (\ln 3) \, x \ln |x|$, con $f(0) = 0$.
:::

::: answer chk:orb-orbits
1. Con $D$ l'orbita è $\frac15, \frac25, \frac45, \frac35, \frac15, \ldots$, con preperiodo $0$ e periodo $4$. Con $T$ è $\frac15, \frac25, \frac45, \frac25, \ldots$, con preperiodo $1$ e periodo $2$.
2. Per $x \mapsto x/2$, $\omega(x) = \{ 0 \}$ per ogni $x$. Per $x \mapsto -x$ l'orbita è $x, -x, x, \ldots$, quindi $\omega(x) = \{ x, -x \}$.
3. No: $T([0, \frac12]) = [0, 1]$. Sì: entrambi i punti sono fissi.
:::

::: answer chk:orb-periodic
1. I punti sono $\frac{k}{7}$ per $k = 1, \ldots, 6$. I cicli sono $\{ \frac17, \frac27, \frac47 \}$ e $\{ \frac37, \frac67, \frac57 \}$.
2. Poiché $7$ è primo, $P_7 = 2^7 - 2 = 126$ e ci sono $126 / 7 = 18$ cicli.
3. $T(\frac25) = \frac45$ e $T(\frac45) = 2 - \frac85 = \frac25$, e nessuno dei due punti è fisso.
:::

::: answer chk:orb-cobweb
1. Per $\mu = 0.5$ l'unico punto fisso in $[0, 1]$ è $0$, con $f'(0) = 0.5$: attrattivo. Per $\mu = 2$, $f'(0) = 2$ e $0$ respinge, mentre $p = \frac12$ ha $f'(p) = 0$ e attira. Per $\mu = 3.5$, $0$ respinge e $p = \frac57$ ha $f'(p) = -1.5$, quindi respinge anch'esso.
2. I punti fissi sono $0$ e $1$. La derivata $2 - 2x$ vale $2$ in $0$, che respinge, e $0$ in $1$, che attira.
3. Con $f'(x) = 2x$ il moltiplicatore è $f'(0) f'(-1) = 0$, quindi il ciclo è superattrattivo.
:::

::: answer chk:orb-conjugacy
1. $h(0) = 0$ e $h(\frac23) = \sin^2(\pi/3) = \frac34$. Questi sono i punti fissi di $L$, le soluzioni di $4x(1 - x) = x$.
2. No. Il punto fisso $0$ respinge per $x \mapsto 2x$ e attira per $x \mapsto x/2$, e una coniugazione lo manda in un punto fisso dello stesso tipo per il @thm:orb-conjugacy-keeps.
3. No. La semiconiugazione $k$ dell'@ex:orb-tent-factor va da $D$, con l'unico punto fisso $0$ sulla circonferenza, a $T$, con i due punti fissi $0$ e $\frac23$. Una semiconiugazione manda i punti fissi in punti fissi, ma non sempre li raggiunge tutti.
:::

::: answer chk:orb-circle
1. $F(x) = 3x$ è un sollevamento, quindi il grado è $3$. I punti fissi soddisfano $3x - x \in \mathbb{Z}$, quindi sono $0$ e $\frac12$.
2. Ogni punto è periodico con periodo minimo $8$, poiché $\frac38$ è ridotta ai minimi termini.
3. $n = 5$: $5\sqrt2 = 7.0711$, quindi $d(R_\alpha^5(0), 0) = 0.0711$.
:::

::: answer chk:orb-flows-maps
1. Il ciclo $r = 1$ ha periodo $\pi$, poiché $\theta$ cresce di $2\pi$ nel tempo $\pi$. Ogni punto ritorna sul semipiano dopo il tempo $\pi$.
2. $P(0.5, 0.5) = (0.680, 0.267)$.
3. La sospensione dell'identità di un punto è una circonferenza, percorsa nel tempo $1$. Per $x \mapsto -x$ i due segmenti $\{ -1 \} \times [0, 1]$ e $\{ 1 \} \times [0, 1]$ si incollano uno di seguito all'altro in una sola circonferenza, che è un'orbita periodica di periodo $2$.
:::

## Esercizi

::: solution exr:orb-squaring-orbits
Vale $f^n(x) = x^{2^n}$. I punti $0$ e $1$ sono fissi, e $-1$ è definitivamente fisso, poiché $f(-1) = 1$. Per $0 < |x| < 1$ l'orbita decresce verso $0$ dal primo passo in poi e non lo raggiunge mai, quindi $x$ non è definitivamente periodico e $\omega(x) = \{ 0 \}$. Per $|x| > 1$ l'orbita cresce verso $\infty$ e $\omega(x)$ è vuoto. I numeri negativi non hanno controimmagine, $0$ ha l'unica controimmagine $0$, e ogni $y > 0$ ha le due controimmagini $\pm \sqrt y$.
:::

::: solution exr:orb-quadratic-minus-one
1. $x^2 - 1 = x$ dà $x = (1 \pm \sqrt5)/2$, cioè $1.618$ e $-0.618$. Poiché $f'(x) = 2x$, le derivate sono $3.236$ e $-1.236$ e i due punti fissi respingono.
2. $f(0) = -1$ e $f(-1) = 0$. Il moltiplicatore è $f'(0) f'(-1) = 0 \cdot (-2) = 0$.
3. $f^2(x) - x = (x^2 - 1)^2 - 1 - x = x^4 - 2x^2 - x = x (x + 1)(x^2 - x - 1)$. Le radici sono $0$, $-1$ e i due punti fissi, quindi $\{ 0, -1 \}$ è l'unico $2$-ciclo.
:::

::: solution exr:orb-classify
1. La funzione $\cos x - x$ ha derivata $-\sin x - 1 \le 0$, con zeri isolati, quindi decresce strettamente e ha uno zero, $p = 0.739085$. Allora $\cos'(p) = -0.6736$ e $p$ è attrattivo; la ragnatela si avvolge a spirale verso l'interno.
2. $x^3 = x$ dà $-1$, $0$ e $1$. La derivata $3x^2$ vale $3$ in $\pm 1$, che respingono, e $0$ in $0$, che attira.
3. $\frac12 x + \frac1x = x$ dà $x = \sqrt2$. La derivata $\frac12 - 1/x^2$ vale $0$ lì, quindi $\sqrt2$ attira. Questa è l'applicazione di Newton per $x^2 - 2$.
:::

::: solution exr:orb-doubling-prime
1. Con $|\operatorname{Per}_n(D)| = 2^n - 1$ ottieni $P_1 = 1$, $P_2 = 2$, $P_3 = 6$, $P_4 = 12$, $P_5 = 30$, $P_6 = 54$, $P_7 = 126$ e $P_8 = 255 - 1 - 2 - 12 = 240$.
2. I divisori di $p$ sono $1$ e $p$, quindi $P_p = (2^p - 1) - P_1 = 2^p - 2$. Per il @lem:orb-prime-period ogni ciclo di periodo minimo $p$ ha esattamente $p$ punti e cicli distinti sono disgiunti.
3. Il numero $P_p / p$ di cicli è un intero, quindi $p$ divide $2^p - 2$.
:::

::: solution exr:orb-floyd
1. L'orbita di $\frac1{10}$ è $\frac1{10}, \frac15, \frac25, \frac45, \frac35, \frac15, \ldots$. Al passo 3 le coppie $(s, r)$ sono $(\frac15, \frac25)$, $(\frac25, \frac35)$, $(\frac45, \frac25)$ e $(\frac35, \frac35)$, quindi il passo 3 finisce con $k = 4$. Il passo 4 porta $s$ da $\frac1{10}$ a $\frac15$ e $r$ da $\frac35$ a $\frac15$, quindi $\mu = 1$. Il passo 5 conta $\lambda = 4$.
2. Se $e \ge 1$, allora $p$ è dispari e $2p/q = p / (2^{e-1} q')$ è ridotta ai minimi termini; sottrarre un intero non cambia il denominatore. Se $q$ è dispari, $2p \bmod q$ è primo con $q$, quindi il denominatore resta $q$. Così $D^j(x)$ ha denominatore $2^{e - j} q'$ per $j \le e$ e $q'$ dopo. Per la @prop:orb-doubling-periodic i punti periodici sono le frazioni con denominatore dispari, quindi il preperiodo è $e$.
3. Sia $y = D^e(x) = r/q'$ con $r$ primo con $q'$. Allora $D^\lambda(y) = y$ significa $2^\lambda r \equiv r \pmod{q'}$, e questo vale se e solo se $2^\lambda \equiv 1 \pmod{q'}$, poiché $r$ è invertibile modulo $q'$.
:::

::: solution exr:orb-power-conjugacy
1. $h(2x) = 2^\gamma x^\gamma$ è uguale a $3 h(x)$ quando $2^\gamma = 3$, quindi $\gamma = \log 3 / \log 2 = 1.585$.
2. Su $(0, \infty)$ sia $h$ sia $h^{-1}(y) = y^{1/\gamma}$ sono lisce con derivate positive. Poiché $1/\gamma < 1$, il rapporto incrementale $y^{1/\gamma}/y$ di $h^{-1}$ in $0$ tende a $\infty$.
3. Una coniugazione manda l'unico punto fisso $0$ di $f$ nell'unico punto fisso $0$ di $g$. Se fosse derivabile in $0$, la derivata in $0$ della relazione $h(2x) = 3h(x)$ darebbe $2h'(0) = 3h'(0)$, quindi $h'(0) = 0$. Allora $h^{-1}$ non è derivabile in $0$, per la regola della catena applicata a $h^{-1} \circ h = \mathrm{id}$.
:::

::: solution exr:orb-two-cycle-born
1. Per $\mu \to 3$ la radice quadrata $\sqrt{(\mu + 1)(\mu - 3)}$ tende a $0$ e $q_{1,2} \to 4/6 = \frac23$.
2. Il moltiplicatore $m(\mu) = 4 + 2\mu - \mu^2$ decresce per $\mu > 1$, con $m(3) = 1$ e $m(1 + \sqrt6) = 4 + 2 + 2\sqrt6 - (7 + 2\sqrt6) = -1$. Quindi $m(\mu) < -1$ per $\mu > 1 + \sqrt6$ e il ciclo respinge per la @prop:orb-repelling applicata a $f^2$.
3. Per $\mu = 4$ il ciclo è $(5 \mp \sqrt5)/8$, cioè $0.3455$ e $0.9045$, con moltiplicatore $4 + 8 - 16 = -4$. Poiché $\cos(2\pi/5) = (\sqrt5 - 1)/4$, vale $h(\frac25) = \sin^2(\pi/5) = \frac12 (1 - \cos(2\pi/5)) = (5 - \sqrt5)/8$ e, nello stesso modo, $h(\frac45) = (5 + \sqrt5)/8$. Anche il moltiplicatore del ciclo della tenda è $2 \cdot (-2) = -4$. Questo è coerente con l'osservazione dopo il @thm:orb-conjugacy-keeps, poiché $h$ è un diffeomorfismo di $(0, 1)$.
:::

::: solution exr:orb-degree-power
1. $z = e^{2\pi i x}$ dà $z^d = e^{2\pi i d x}$, quindi l'applicazione è $x \mapsto dx \bmod 1$, con sollevamento $dx$ e grado $d$.
2. $\bar z = e^{-2\pi i x}$ dà grado $-1$, e $z^2 \bar z^5 = e^{2\pi i (2 - 5) x}$ dà grado $-3$.
3. Supponi che $f$ non raggiunga il punto $\pi(c)$ e sia $F$ un sollevamento. Allora $F(\mathbb{R})$ è un intervallo che non contiene nessun punto di $c + \mathbb{Z}$, quindi sta in qualche $(c + k, c + k + 1)$. Allora $|F(x + n) - F(x)| = |n \deg f| < 1$ per ogni $n$, quindi $\deg f = 0$.
:::

::: solution exr:orb-degree-minus-one
1. Sia $F$ un sollevamento e $G(x) = F(x) - x$. Allora $G(x + 1) = G(x) - 2$, quindi su $[0, 1)$ la funzione $G$ raggiunge ogni valore in $(G(0) - 2, G(0)]$. Questo intervallo contiene due interi, raggiunti in due punti distinti, e ciascuno di questi punti è fisso. Per $x \mapsto -x$ la condizione è $2x \in \mathbb{Z}$, che dà $0$ e $\frac12$.
2. Una rotazione $R_\alpha$ con $\alpha \notin \mathbb{Z}$ ha grado $1$ e nessun punto fisso. L'identità ha grado $1$, e ogni punto è fisso.
3. $\deg f^2 = (-1)^2 = 1$, e i due punti fissi di $f$ della parte 1 sono fissi per $f^2$.
:::

::: solution exr:orb-suspension
1. Il flusso è $\varphi_t(x, y) = (x + t, y + \alpha t)$ modulo $\mathbb{Z}^2$. Un punto $(0, y)$ torna per la prima volta sulla circonferenza $x = 0$ al tempo $t = 1$, nel punto $(1, y + \alpha) \equiv (0, y + \alpha)$.
2. L'applicazione $(y, s) \mapsto (s, y + \alpha s)$ da $\mathbb{S} \times [0, 1]$ al toro manda $(y, 1)$ e $(R_\alpha(y), 0)$ nello stesso punto $(0, y + \alpha)$. Quindi è ben definita sullo spazio incollato ed è un omeomorfismo sul toro. Manda $\psi_t$ in $\varphi_t$ per $t$ piccolo, e quindi per ogni $t$.
3. Sia $(a, b)$ un punto del toro e $\varepsilon > 0$. L'orbita di un punto incontra la circonferenza $x = 0$ secondo un'orbita in avanti di $R_\alpha$, che arriva a distanza minore di $\varepsilon$ da $(0, b - \alpha a)$ per il @thm:orb-irrational-rotation. Il flusso al tempo $a$ sposta i due punti della stessa traslazione, quindi l'orbita arriva a distanza minore di $\varepsilon$ da $(a, b)$.
:::

::: solution exr:orb-count-periodic
1. Il pacchetto `iterate` dà $|\operatorname{Per}_n(T)| = 2^n$, come dimostra la @sec:orb-periodic.
2. Un programma in doppia precisione trova questi conteggi di cambi di segno per $n = 1, \ldots, 14$:

| $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $2^n$ | $128$ | $256$ | $512$ | $1024$ | $2048$ | $4096$ | $8192$ | $16384$ |
| $N = 10^5$ | $128$ | $254$ | $502$ | $982$ | $1928$ | $3760$ | $7218$ | $13560$ |
| $N = 10^6$ | $128$ | $254$ | $508$ | $1006$ | $2004$ | $3982$ | $7874$ | $15468$ |

Per $n \le 6$ le due griglie danno $2^n$.

3. Per la @prop:orb-tent-logistic i tratti di $L^n$ sono le immagini con $h$ dei tratti $[j/2^n, (j + 1)/2^n]$ di $T^n$. Vicino al centro $h' \approx \pi/2$, e i tratti hanno larghezza di circa $1.6 \cdot 2^{-n}$. Vicino agli estremi $h(x) \approx (\pi x/2)^2$ e $1 - h(1 - x) \approx (\pi x/2)^2$, quindi i tratti sono molto più stretti, e due attraversamenti situati ai due lati di un angolo si avvicinano. Gli ultimi due attraversamenti, le immagini di $1 - 1/(2^n - 1)$ e $1 - 1/(2^n + 1)$, distano circa $\pi^2 \, 8^{-n}$. Per $n = 8$ valgono $0.9999621$ e $0.9999626$, che cadono tra gli stessi due punti contigui delle due griglie, quindi i loro cambi di segno si cancellano. Una griglia può non vedere due punti che distano meno del suo passo, e la distanza minima tra due dei punti si riduce come $8^{-n}$.
:::

::: solution exr:orb-lean
L'applicazione manda $0$ in $-1$ e $-1$ in $0$, e `norm_num` calcola $f^{[2]}(0)$ dopo aver riscritto l'obiettivo come `f^[2] 0 = 0`. Il punto $0$ non è fisso, poiché $f(0) = -1$. Il lemma `Function.minimalPeriod_eq_prime` di Mathlib dice che se $p$ è un numero primo e $x$ è un punto periodico di periodo $p$ che non è fisso, allora il periodo minimo di $x$ è $p$. Il file è stato verificato con Mathlib.

```lean
import Mathlib

open Function

/-- The map x ↦ x² - 1 sends 0 to -1 and -1 back to 0. -/
theorem zero_isPeriodicPt_two :
    IsPeriodicPt (fun x : ℝ => x ^ 2 - 1) 2 0 := by
  show (fun x : ℝ => x ^ 2 - 1)^[2] 0 = 0
  norm_num

theorem zero_not_fixed : ¬ IsFixedPt (fun x : ℝ => x ^ 2 - 1) 0 := by
  unfold IsFixedPt
  norm_num

theorem zero_minimalPeriod :
    minimalPeriod (fun x : ℝ => x ^ 2 - 1) 0 = 2 :=
  minimalPeriod_eq_prime zero_isPeriodicPt_two zero_not_fixed
```
:::

::: solution exr:orb-neutral-cases
1. Per $0 < |x| < 1$ vale $|x - x^3| = |x| (1 - x^2) < |x|$, e $x - x^3$ ha il segno di $x$. Quindi $|x_n|$ decresce verso un limite $c$ con $c = c(1 - c^2)$, cioè $c = 0$, e $0$ attira con $U = (-1, 1)$. Come nella @sec:orb-cobweb, $1/(x - x^3)^2 = 1/x^2 + 2 + O(x^2)$, quindi $x_n \sim 1/\sqrt{2n}$. Per $x + x^3$, $|f(x)| = |x| (1 + x^2) > |x|$. Un'orbita che restasse in $(-r, r)$ aumenterebbe in modulo verso un punto fisso diverso da $0$, e non ce ne è nessuno, quindi $0$ respinge.
2. Per $f(x) = -x + x^3$ la seconda iterata è $f^2(x) = x - 2x^3 + O(x^5)$, e il ragionamento della parte 1 mostra che $0$ attira per $f^2$, quindi per $f$. Direttamente, $|f(x)| = |x| (1 - x^2) < |x|$. Per $-x - x^3$ ottieni $f^2(x) = x + 2x^3 + O(x^5)$ e $|f(x)| > |x|$, quindi $0$ respinge.
3. Sia $p$ un punto attrattivo con $|f'(p)| > 1$. Possiamo sostituire $f$ con $f^2$, che ha lo stesso $U$ e la derivata $f'(p)^2$ in $p$, quindi supponiamo $f'(p) > 1$. Possiamo anche sostituire $U$ con la sua componente $I$ che contiene $p$, poiché $f(I)$ è connesso, contiene $p$ e sta in $U$. Esiste un $r > 0$ tale che $f(x) > x$ per $p < x \le p + r$, e con $p + r \in I$. Se $f(z) > z$ per ogni $z \in I$ con $z > p$, l'orbita di $p + r$ cresce e non tende a $p$. Altrimenti esiste $z \in I$, $z > p + r$, con $f(z) \le z$, e $f(x) - x$ ha uno zero $q$ in $(p + r, z]$. L'orbita del punto fisso $q \in I$ non tende a $p$. I due casi sono impossibili. Se $p$ è repulsivo e $|f'(p)| < 1$, allora per il @thm:orb-attracting le orbite di tutti i punti vicini a $p$ restano vicine a $p$, e questo contraddice la definizione.
:::

::: solution exr:orb-conjugacy-keeps
1. Se $f^{n_k}(x) \to q$, allora $g^{n_k}(h(x)) = h(f^{n_k}(x)) \to h(q)$. Quindi $h(\omega(x)) \subseteq \omega(h(x))$. L'inversa $h^{-1}$ è una coniugazione da $g$ a $f$ e lo stesso ragionamento dà $h^{-1}(\omega(h(x))) \subseteq \omega(x)$.
2. Sia $U$ un intorno di $p$ come nella @def:orb-attracting-point, e $V = h(U)$, un intorno di $h(p)$. Allora $g(V) = h(f(U)) \subseteq V$, e $g^n(h(x)) = h(f^n(x)) \to h(p)$ per $x \in U$. Per un $p$ repulsivo, sia $y = h(x) \in V$ con $y \ne h(p)$. Allora $x \in U$, $x \ne p$, quindi $f^n(x) \notin U$ per qualche $n$, e $g^n(y) = h(f^n(x)) \notin h(U) = V$, poiché $h$ è iniettiva. I viceversa seguono con $h^{-1}$.
3. La dimostrazione dell'inclusione nella parte 1 usa solo la continuità di $h$. Sia $X$ compatto e $g^{n_k}(h(x)) \to r$. Una sottosuccessione di $f^{n_k}(x)$ converge a un $q \in \omega(x)$, e $h(q) = r$ per continuità.
:::

::: solution exr:orb-subgroup-rotation
1. Sia $a > 0$. Se $a \notin G$, esistono $g_1 > g_2$ in $G \cap (a, 2a)$, e $g_1 - g_2 \in G \cap (0, a)$, e questo è impossibile. Quindi $a \in G$. Per $g \in G$, l'elemento $g - \lfloor g/a \rfloor a$ di $G$ appartiene a $[0, a)$, quindi è $0$, e $G = a\mathbb{Z}$. Se $a = 0$, allora per ogni $\varepsilon > 0$ esiste $g \in G$ con $0 < g < \varepsilon$, e i multipli di $g$ incontrano ogni intervallo di lunghezza $\varepsilon$.
2. Se $\mathbb{Z} + \alpha\mathbb{Z} = a\mathbb{Z}$, allora $1 = ka$ e $\alpha = ja$ per interi $j$ e $k$, e $\alpha = j/k$ è razionale.
3. Per le parti 1 e 2, per ogni $\varepsilon > 0$ esistono interi $n \ne 0$ e $m$ con $|n\alpha + m| < \varepsilon$. Poni $k = |n| \ge 1$. Allora $R_\alpha^k$ sposta ogni punto di meno di $\varepsilon$, ma non di $0$. La fine della dimostrazione del @thm:orb-irrational-rotation mostra che l'orbita in avanti di $0$ incontra ogni arco di lunghezza $\varepsilon$. L'orbita in avanti di $x$ è quella di $0$ spostata di $x$, quindi è densa anche questa.
:::

::: solution exr:orb-chebyshev
1. $C(\cos \theta) = 2\cos^2 \theta - 1 = \cos 2\theta$. Per $x \le \frac12$, $k(T(x)) = \cos 2\pi x$. Per $x \ge \frac12$, $k(T(x)) = \cos(2\pi - 2\pi x) = \cos 2\pi x$. E anche $C(k(x)) = \cos 2\pi x$. L'applicazione $k$ decresce da $1$ a $-1$, quindi è un omeomorfismo di $[0, 1]$ su $[-1, 1]$.
2. Va bene $a(x) = (1 - x)/2$: $L(a(x)) = 4 \cdot \frac{1 - x}{2} \cdot \frac{1 + x}{2} = 1 - x^2$ e $a(C(x)) = (2 - 2x^2)/2 = 1 - x^2$. Allora $a \circ k$ è una coniugazione da $T$ a $L$, e $a(k(x)) = \frac12 (1 - \cos \pi x) = \sin^2(\pi x/2) = h(x)$.
3. $C^3(\cos \theta) = \cos 8\theta$, che è uguale a $\cos \theta$ quando $8\theta = \pm \theta + 2\pi j$. Quindi i punti di periodo $3$ sono $\cos(2\pi j/7)$ per $j = 0, \ldots, 3$ e $\cos(2\pi j/9)$ per $j = 0, \ldots, 4$, in tutto otto punti, se conti $j = 0$ una volta sola. I punti fissi sono $1$ e $\cos(2\pi/3) = -\frac12$. I due cicli di periodo $3$ sono $\{ \cos \frac{2\pi}{7}, \cos \frac{4\pi}{7}, \cos \frac{6\pi}{7} \}$ e $\{ \cos \frac{2\pi}{9}, \cos \frac{4\pi}{9}, \cos \frac{8\pi}{9} \}$.
:::

::: solution exr:orb-newton-doubling
1. La funzione $\cot(\pi\theta)$ decresce da $+\infty$ a $-\infty$ su $(0, 1)$, quindi $h$ è un omeomorfismo su $\mathbb{R}$. La formula di duplicazione $\cot 2\phi = (\cot^2 \phi - 1)/(2\cot \phi)$ dà $N(\cot \phi) = \cot 2\phi$, e $\cot$ ha periodo $\pi$.
2. Manda $\theta = 0$ a $\infty$. Allora $h$ è un omeomorfismo dalla circonferenza su $\mathbb{R} \cup \{ \infty \}$, che è di nuovo una circonferenza. L'equazione $N \circ h = h \circ D$ vale in $\theta = \frac12$, dove i due membri sono $\infty$ poiché $h(\frac12) = 0$, e in $\theta = 0$, dove sono $\infty$ tutti e due.
3. I punti periodici di $D$ sono densi e $D$ ha un'orbita densa, per la @prop:orb-doubling-periodic e la @sec:orb-circle. Un omeomorfismo conserva queste due proprietà. Il $2$-ciclo $\{ \frac13, \frac23 \}$ di $D$ dà il $2$-ciclo $\{ 1/\sqrt3, -1/\sqrt3 \}$ di $N$; infatti $N(1/\sqrt3) = \frac12 (1/\sqrt3 - \sqrt3) = -1/\sqrt3$.
4. Il ragionamento si basa su due passaggi: la formula di duplicazione per la cotangente, e il punto all'infinito, che rende $h$ un omeomorfismo fra due circonferenze. Confronta l'ordine con cui il tuo ragionamento e quello di Devaney fanno questi passaggi.
:::

::: solution exr:orb-poincare-torus
1. Poincaré taglia il toro lungo una curva chiusa che le curve integrali attraversano senza toccarla, un ciclo senza contatto nelle sue parole. L'immagine di un punto della curva, dove la sua curva integrale incontra di nuovo la curva, è il suo *conseguente*.
2. Prendi tre punti della sezione in ordine ciclico. Le loro curve integrali, fino al ritorno, non possono incrociarsi, poiché due soluzioni non si incontrano. Quindi i ritorni seguono lo stesso ordine ciclico, e l'applicazione di ritorno è un omeomorfismo della circonferenza di grado $1$.
3. Per $R_\alpha$ la rotazione media per ritorno è $\alpha$, modulo $1$. Poincaré trova curve integrali chiuse quando questo numero è razionale e nessuna quando è irrazionale. Questo si accorda con il @thm:orb-irrational-rotation: per $\alpha$ razionale ogni orbita dell'applicazione di ritorno è periodica, e per $\alpha$ irrazionale nessuna lo è. Il Capitolo 6 definisce il numero per ogni omeomorfismo della circonferenza.
:::
