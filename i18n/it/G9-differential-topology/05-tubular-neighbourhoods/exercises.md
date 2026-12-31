---
title: Esercizi
source: content/G9-differential-topology/05-tubular-neighbourhoods/exercises.md
source_hash: "e1715940"
translator: agent
reviewed_by: ""
---

::: exercise exr:tubn-circle-tube {level=1}
Sia $S$ una circonferenza di raggio $r > 0$ in un piano $P \subset \mathbb{R}^3$, e sia $E(z, v) = z + v$ per i vettori normali $v$ a $S$.

1. Considera $S$ come sottovarietà di $P$. Per quali $c > 0$ è $E$ iniettiva sui vettori normali di lunghezza minore di $c$? Descrivi l'immagine per il più grande $c$.
2. Fai lo stesso per $S$ come sottovarietà di $\mathbb{R}^3$.
3. Quali punti di $P$ e di $\mathbb{R}^3$ non stanno in nessun tubo di $S$?
:::

::: exercise exr:tubn-pullback-normal {level=1}
Sia $f \colon M \to N$ un'applicazione liscia tra varietà senza bordo, sia $Z \subseteq N$ una sottovarietà, sia $f \pitchfork Z$, e sia $S = f^{-1}(Z)$ non vuota.

1. Dimostra che il fibrato normale $\nu_S$ è isomorfo al pullback di $\nu_Z$ con $f|_S \colon S \to Z$.
2. Deduci che l'insieme di livello di un valore regolare ha fibrato normale banale.
3. Sia $C \subset S^2$ una curva chiusa data su $S^2$ da un'equazione $g = 0$, con $\operatorname{grad} g$ non normale a $S^2$ lungo $C$. Dimostra che $\nu_C$ è banale. Perché questo vale per ogni curva chiusa in $S^2$?
:::

::: exercise exr:tubn-klein-annulus {level=1}
Sia $K$ la bottiglia di Klein dell'@ex:tubn-klein-curves, e sia $A \subset K$ l'immagine della retta $x = 0$. Sia $C \subset K$ una curva chiusa trasversale ad $A$. Dimostra che il nastro di $C$ è un anello esattamente quando $C$ e $A$ hanno un numero pari di punti comuni. Verifica per le quattro curve dell'esempio.
:::

::: exercise exr:tubn-move-point {level=1}
Siano $p, q \in \mathbb{R}^n$ punti distinti, e sia $B$ una palla aperta che li contiene tutti e due.

1. Scrivi un campo vettoriale il cui flusso sia un'isotopia ambiente $\Phi$ con supporto in $B$ e $\Phi_1(p) = q$.
2. Sia $\lambda \colon \mathbb{R}^n \to [0, 1]$ liscia con supporto compatto, $\lambda(p) = 1$ e $|\operatorname{grad} \lambda| \cdot |q - p| \leq c$ con una costante $c < 1$. Dimostra che $\Phi_t(y) = y + h(t)\lambda(y)(q - p)$ è un'isotopia ambiente da $p$ a $q$. Qui $h$ è un gradino.
3. Dimostra che esiste una funzione $\lambda$ come nella parte 2 con supporto nella palla $B$ di raggio $R$ centrata in $p$ se $|q - p| < R$.
:::

::: exercise exr:tubn-double-mobius {level=2}
Sia $X$ il nastro di Möbius chiuso, il quoziente di $\mathbb{R} \times [-1, 1]$ con $(x, v) \mapsto (x + 1, -v)$.

1. Dimostra che il doppio di $X$ è diffeomorfo alla bottiglia di Klein $K$ dell'@ex:tubn-klein-curves. Quali curve di $K$ sono i due assi, e quale curva è la cucitura?
2. Quale superficie è il doppio del nastro di Möbius privta di un disco aperto?
:::

::: exercise exr:tubn-double-bounds {level=2}
Sia $X$ una varietà compatta con bordo.

1. Sia $\kappa$ un collare di $\partial X$. Dimostra che esiste una funzione liscia $b \colon X \to [0, \infty)$ che è $0$ esattamente su $\partial X$ e tale che $b(\kappa(y, s)) = s$ per $s$ piccolo.
2. Sia $X' = \{ (x, s) \in X \times \mathbb{R} : s^2 \leq b(x) \}$. Dimostra che $X'$ è una varietà compatta il cui bordo è l'insieme $s^2 = b(x)$. Non ci sono spigoli.
3. Dimostra che il bordo di $X'$ è diffeomorfo al doppio $D(X)$. Quindi ogni doppio di una varietà compatta è il bordo di una varietà compatta.
4. Deduci che $S^n$, il toro e la bottiglia di Klein sono bordi.
:::

::: exercise exr:tubn-hopf-boundary {level=3}
Sia $X$ una varietà compatta con bordo, di dimensione $n \geq 1$, e sia $V$ un campo vettoriale continuo su $X$ che punta all'esterno in ogni punto di $\partial X$ e ha un numero finito di zeri. Il teorema di Poincaré e Hopf dice
$$ \sum_{V(p) = \mathbf{0}} \operatorname{ind}_p(V) = \chi(X) . $$ {#eq:tubn-hopf-boundary}

1. Dimostra che $\chi(D(X)) = 2\chi(X) - \chi(\partial X)$ per il doppio.
2. Dimostra l'@eq:tubn-hopf-boundary per $n$ pari. Usa $V$ su una copia di $X$ e $-V$ sull'altra, e il @thm:oint-poincare-hopf.
3. Dimostra per $n$ dispari con la varietà $X'$ dell'@exr:tubn-double-bounds e il campo $(V(x), cs)$ per $c$ grande.
4. Verifica il teorema per $D^n$. Qual è la somma se $V$ punta all'interno?
:::

::: exercise exr:tubn-euler-sum {level=2}
Siano $M$ e $N$ varietà compatte, connesse, senza bordo, di dimensione $n \geq 2$, orientabili o meno.

1. Dimostra che $\chi(M \# N) = \chi(M) + \chi(N) - \chi(S^n)$.
2. Calcola $\chi$ per la somma connessa di $k$ copie di $\mathbb{R}P^2$, e per la somma di $k$ copie di $\mathbb{C}P^2$.
3. Dimostra che per ogni intero $m$ esiste una 4-varietà compatta, connessa, senza bordo, con $\chi = m$.
:::

::: exercise exr:tubn-collar-field {level=2}
Dimostra la parte 1 del @thm:tubn-collar per una varietà $X$ con bordo compatto in un secondo modo.

1. Costruisci con una partizione dell'unità un campo liscio $V$ su $X$ che punta all'interno in ogni punto di $\partial X$.
2. Dimostra che esiste un $\varepsilon > 0$ tale che per ogni $y \in \partial X$ esiste una curva integrale $\theta_s(y)$, $0 \leq s < \varepsilon$, di $V$ in $X$ che parte da $y$, e che $\theta$ è liscio.
3. Dimostra che $\kappa(y, s) = \theta_{\varepsilon' s}(y)$ è un collare per $\varepsilon'$ abbastanza piccolo.
:::

::: exercise exr:tubn-proper-diffeo {level=2}
1. Dimostra che una submersione propria $p \colon \mathbb{R}^n \to \mathbb{R}^n$ è un diffeomorfismo.
2. Dimostra che non esiste una submersione propria $\mathbb{R}^n \to \mathbb{R}^m$ con $n > m \geq 1$. Suggerimento: una fibra $F$ è contraibile in $\mathbb{R}^n$. Porta questa contrazione in un insieme $p^{-1}(Q) \cong F \times Q$.
3. Trova una submersione $\mathbb{R}^2 \to \mathbb{R}^2$ che non è iniettiva.
:::

::: exercise exr:tubn-two-discs {level=2}
1. Dimostra che ogni diffeomorfismo $\varphi$ di $S^1$ è isotopo all'identità o alla riflessione $w \mapsto \bar{w}$, con diffeomorfismi.
2. Sia $\Sigma$ il risultato dell'incollaggio di due copie di $D^2$ con un diffeomorfismo di $S^1$. Dimostra che $\Sigma$ è diffeomorfa a $S^2$.
3. Dimostra che ogni diffeomorfismo di $S^1$ si prolunga a un diffeomorfismo di $D^2$.
:::

::: exercise exr:tubn-one-form {level=3}
Sia $M$ una varietà compatta connessa senza bordo e sia $\alpha$ una $1$-forma chiusa su $M$ priva di zeri. Supponi che $\int_\gamma \alpha$ sia un numero intero per ogni curva chiusa $\gamma$ in $M$.

1. Dimostra che esiste una fibrazione $f \colon M \to \mathbb{R}/\mathbb{Z}$ con $f^*(dt) = \alpha$.
2. Gli integrali formano un gruppo $d\mathbb{Z}$ con $d \geq 1$. Dimostra che le fibre di $f$ hanno esattamente $d$ componenti.
3. Trova $f$, $d$ e le fibre per $\alpha = 2\,dx + 4\,dy$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$.
:::

::: exercise exr:tubn-homology-spheres {level=3}
Una *sfera di omologia* qui è una $n$-varietà compatta, connessa, orientata, senza bordo, che ha i gruppi di omologia di $S^n$. Siano $M$ e $N$ $n$-varietà compatte, connesse, orientate, senza bordo, con $n \geq 3$.

1. Dimostra che $M \# N$ è una sfera di omologia esattamente quando $M$ e $N$ sono sfere di omologia.
2. Dimostra che $\pi_1(M \# N)$ è il prodotto libero di $\pi_1(M)$ e $\pi_1(N)$.
3. Supponi che esista una 3-sfera di omologia $P$ il cui gruppo $G$ sia finito e non banale. (Poincaré ne trovò una con $120$ elementi.) Dimostra che esistono infinite 3-sfere di omologia, nessuna due delle quali omeomorfe. Suggerimento: conta gli omomorfismi in $G$.
:::

::: exercise exr:tubn-mapping-tori {level=3}
Sia $f$ un diffeomorfismo di una varietà $M$ senza bordo. Il suo *toro di applicazione* $T_f$ è il quoziente di $M \times \mathbb{R}$ con le applicazioni $(x, s) \mapsto (f^{k}(x), s - k)$, $k \in \mathbb{Z}$.

1. Dimostra che $T_f$ è una varietà, e che $(x, s) \mapsto s$ dà un fibrato $T_f \to \mathbb{R}/\mathbb{Z}$ con fibre diffeomorfe a $M$.
2. Siano $f$ e $g$ isotopi con diffeomorfismi di $M$. Dimostra che $T_f$ e $T_g$ sono diffeomorfi.
3. Quali superfici sono i tori di applicazione dei diffeomorfismi di $S^1$?
4. Sia $M$ compatta, e sia $p \colon E \to \mathbb{R}/\mathbb{Z}$ una submersione propria con fibra diffeomorfa a $M$. Dimostra che $E$ è un toro di applicazione di $M$.
:::

::: exercise exr:tubn-rn-isotopic {level=3}
1. Dimostra che ogni diffeomorfismo $f$ di $\mathbb{R}^n$, $n \geq 1$, che conserva l'orientazione è isotopo all'identità con diffeomorfismi.
2. Dimostra che per la traslazione $f(x) = x + \mathbf{e}_1$ nessuna isotopia di questo tipo ha supporto compatto, ma che per ogni palla $B$ esiste un'isotopia ambiente con supporto compatto che coincide con $f$ su $B$.
3. Dimostra la parte 2 per ogni $f$ come nella parte 1: per ogni palla $B$ esiste un'isotopia ambiente $\Phi$ con supporto compatto e $\Phi_1 = f$ su $B$.
:::

::: exercise exr:tubn-tischler {level=4 source=tischler1970}
Sia $M$ una varietà compatta, connessa, senza bordo. Dimostra che le seguenti affermazioni sono equivalenti.

1. Esiste una submersione da $M$ alla circonferenza, quindi $M$ è un fibrato su tale circonferenza.
2. Esiste una $1$-forma chiusa senza zeri su $M$.

Suggerimento: una forma chiusa senza zeri resta senza zeri dopo una piccola perturbazione. Modificala in modo che i suoi integrali lungo curve chiuse siano razionali, e usa l'@exr:tubn-one-form.
:::

::: exercise exr:tubn-reach-curves {level=2 compute=true}
Prendi $2000$ punti a passi uguali del parametro $t \in [0, 2\pi]$ su ognuna di dieci curve. Sono le ellissi con semiassi $(1, 1)$, $(2, 1)$, $(3, 1)$ e $(3, 2)$, le curve piane $r = 1 + a \cos(kt)$ in coordinate polari con $(a, k) = (0.1, 3), (0.3, 2), (0.2, 5)$, e i nodi del toro
$$ \bigl( (2 + \cos qt) \cos pt, \ (2 + \cos qt) \sin pt, \ \sin qt \bigr) , \qquad (p, q) = (2, 3), (2, 5), (3, 5) . $$ {#eq:tubn-knots}

1. Calcola l'output dell'@alg:tubn-reach e il numero $1/\kappa$ per ogni curva. Per quali curve un collo di bottiglia decide?
2. Calcola a mano la curvatura di $r = 1 + a \cos(kt)$ in $t = 0$ e in $t = \pi/k$. Perché questi parametri sono punti critici della curvatura? Confronta il valore maggiore con il programma per le tre coppie $(a, k)$.
3. Ripeti per l'ellisse $(2, 1)$ con $20$ e $200$ punti. Come dipende l'errore dal numero di punti?
:::

::: exercise exr:tubn-lean-flow {level=3 lean=true}
Sia $E$ uno spazio normato su $\mathbb{R}$, e sia $V_t$ un campo dipendente dal tempo su $E$ che è lipschitziano con una costante $K$ per ogni $t$. Supponi che per ogni istante $a$ e ogni punto $x$ sia data una soluzione $t \mapsto \Phi(a, t, x)$ di $y' = V_t(y)$ con $\Phi(a, a, x) = x$ per tutti gli istanti. Dimostra in Lean che $x \mapsto \Phi(0, t, x)$ è biiettiva per ogni $t$. Il teorema di unicità in Mathlib è `ODE_solution_unique_univ`.

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  sorry
```
:::

## Approfondimenti

- Prendi una striscia di carta e avvolgila attorno a una curva chiusa che disegni su una tazza, una volta attorno al corpo e una volta attraverso il manico. Quali strisce ottieni, e esiste una curva chiusa sulla tazza con un nastro di Möbius? Dove puoi trovarne una nella tua stanza?
- Un nodo in una corda può essere stretto fino a sembrare un punto. Perché questo non è un'isotopia a una corda diritta? Che cosa mostra il microscopio della @fig:tubn-microscope?
- Due persone tagliano un disco da un mappamondo, una vicino al polo nord e una attraverso l'equatore, e un disco ha la forma di una stella. Come spiegheresti loro che i resti sono «uguali»? Che cosa esattamente è uguale, e che cosa no?
- Un quadrato può essere reso rotondo. Significa che gli angoli non contano? Indica una proprietà del quadrato che la struttura liscia dimentica, e una che conserva.

*Progetto.* Scrivi un programma che muova una curva chiusa nel piano con @alg:tubn-flow e disegni come viene trasportata una griglia quadrata, per una curva e un movimento a tua scelta. Poi fai passare la curva attraverso se stessa a metà del movimento. Che cosa succede al campo, e che cosa succede alla griglia? Confronta con le ipotesi del @thm:tubn-isotopy-extension.
