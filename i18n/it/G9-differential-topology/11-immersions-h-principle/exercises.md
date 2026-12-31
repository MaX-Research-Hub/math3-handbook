---
title: Esercizi
source: content/G9-differential-topology/11-immersions-h-principle/exercises.md
source_hash: "094640a3"
translator: agent
reviewed_by: ""
---

::: exercise exr:hpri-limacon {level=1}
Sia $c(t) = (\cos t + 2 \cos 2t, \ \sin t + 2 \sin 2t)$, una curva di periodo $2\pi$. Dimostra che $c$ è regolare, trova il suo numero di rotazione e trova il punto per cui passa due volte.
:::

::: exercise exr:hpri-one-double-point {level=1}
Una curva chiusa regolare nel piano passa due volte per un punto, con due rette tangenti diverse, e per ogni altro punto passa al più una volta. Dimostra che il suo numero di rotazione è $0$, $2$ oppure $-2$, e che tutti e tre i valori si realizzano. Usa il teorema di G3 sulle curve chiuse semplici: la tangente compie una rotazione totale di $2\pi$ o $-2\pi$, dove un angolo vivo conta con il suo angolo esterno tra $-\pi$ e $\pi$.
:::

::: exercise exr:hpri-det-ample {level=1}
Siano $M$ e $N$ superfici.

1. Descrivi in coordinate le fette della relazione $\det L \neq 0$. La relazione è ampia?
2. La relazione $L \neq 0$ è ampia?
3. Che cosa dice il @thm:hpri-ample sulla parte 2 per le applicazioni da una superficie chiusa a $\mathbb{R}^2$? Dai una soluzione per la sfera $S^2$.
:::

::: exercise exr:hpri-half-circle {level=1}
Sia $B = \{e^{i\theta} : |\theta| \leq \pi/2\}$ una semicirconferenza.

1. Un laccio percorre $B$ da $-i$ a $i$ e ritorno, con velocità costante. Trova la sua media.
2. Trova tutti i punti che sono medie di lacci in $B$.
:::

::: exercise exr:hpri-eight-disc {level=2}
Sia $\overline{D} \subset \mathbb{R}^2$ il disco unitario chiuso, e sia $f \colon \overline{D} \to \mathbb{R}^2$ la restrizione di un'immersione di un intorno di $\overline{D}$. Sia $c(s) = f(e^{2\pi i s})$.

1. Dimostra che $c$ è regolare e che $\operatorname{tn}(c) = 1$ oppure $\operatorname{tn}(c) = -1$. Quindi la figura a otto non è il bordo di un disco immerso.
2. Sia $p$ un punto che non sta su $c$. Dimostra che il numero di avvolgimento di $c$ attorno a $p$ è il numero dei punti di $f^{-1}(p)$, oppure il negativo di questo numero, con lo stesso segno per ogni $p$.
3. Dimostra che $c(\theta) = (\cos \theta, \sin 3\theta)$ ha numero di rotazione $1$, e che non è il bordo di un disco immerso.
:::

::: exercise exr:hpri-rank-ample {level=2}
1. Sia $S \subset \mathbb{R}^n$ un'unione di un numero finito di sottospazi affini di codimensione almeno $2$. Dimostra che $\mathbb{R}^n \setminus S$ è connesso e che il suo inviluppo convesso è $\mathbb{R}^n$.
2. Sia $1 \leq r \leq \min(m, n)$. Dimostra che la relazione $\operatorname{rank} L \geq r$ per le applicazioni da $M$ a $N$ è aperta, e che è ampia esattamente se $r < n$.
:::

::: exercise exr:hpri-genus-two {level=2}
1. Sia $\Sigma$ una superficie chiusa orientabile di genere $2$, e sia $q \in \Sigma$. Costruisci un'immersione di $\Sigma \setminus \{q\}$ nel piano a partire dall'immersione dell'@ex:hpri-torus-point.
2. Dimostra che il nastro di Möbius aperto non ha immersioni nel piano. Quale ipotesi sulla parte formale non è soddisfatta?
:::

::: exercise exr:hpri-loop-plane {level=2}
Sia $\Omega \subseteq \mathbb{R}^2$ aperto e connesso, $b \in \Omega$ e $g \in \operatorname{conv} \Omega$. Dimostra il @lem:hpri-loop in questo caso, per un solo laccio e senza cambiare velocità, nel modo seguente. Una poligonale chiusa in $\Omega$ con vertice $b$ passa per un numero finito di punti $q_1, \dots, q_r$. Il laccio percorre la poligonale in un tempo breve $\varepsilon$, e *aspetta* in ogni $q_i$ per un tempo $\tau_i$.

1. Scegli i $q_i$, e calcola la media in funzione dei $\tau_i$ e di $\varepsilon$.
2. Dimostra che $\varepsilon$ e i $\tau_i$ si possono scegliere in modo che la media sia $g$.
3. Rendi il laccio liscio senza cambiarne la media.
4. Dove nella dimostrazione si usa che $\Omega$ è connesso, e dove che è aperto?
:::

::: exercise exr:hpri-torus-curves {level=2}
Sia $T = \mathbb{R}^2 / \mathbb{Z}^2$. Il fibrato $TT$ è banale grazie alle coordinate di $\mathbb{R}^2$.

1. Dimostra che le classi di omotopia delle immersioni formali $S^1 \to T$ corrispondono agli elementi di $\mathbb{Z}^2 \times \mathbb{Z}$.
2. Deduci le classi di immersioni $S^1 \to T$ a meno di omotopia regolare.
3. Dai due immersioni che sono omotope come lacci in $T$ ma non regolarmente omotope. Trova un'immersione per la classe $(a, b, k)$ con $k \neq 0$ e $(a, b) = (0, 0)$, e per $k = 0$ e $(a, b) \neq (0, 0)$.
:::

::: exercise exr:hpri-diffeo-turning {level=2}
Sia $\psi \colon \mathbb{R}^2 \to \mathbb{R}^2$ un diffeomorfismo, e sia $c$ una curva chiusa regolare. Dimostra che $\operatorname{tn}(\psi \circ c) = \operatorname{tn}(c)$ se $\det d\psi > 0$, e che $\operatorname{tn}(\psi \circ c) = -\operatorname{tn}(c)$ se $\det d\psi < 0$.

*Suggerimento.* Dimostra prima che $\psi_t(x) = \bigl( \psi(tx) - \psi(\mathbf{0}) \bigr)/t$ si prolunga in modo liscio a $t = 0$.
:::

::: exercise exr:hpri-frames {level=2 compute=true}
Le applicazioni $F_{t,1}$ della @prop:hpri-explicit con $|t| \leq 3/2$ formano la parte centrale dell'eversione. Un *punto triplo* di $F_{t,1}$ è un punto dello spazio che è immagine di tre o più punti della sfera.

1. Sia $F_{t,1} = E \circ C \circ G_{t,1}$. Dimostra che i punti tripli di $F_{t,1}$, a parte le immagini dei poli, corrispondono ai punti tripli di $G_{t,1}$. Dimostra che $-t$ ha tanti punti tripli quanti $t$.
2. Dimostra che per $t = 0$ l'origine dello spazio $(w, z)$ è l'immagine di quattro punti del cilindro.
3. Scrivi un programma che trova i punti tripli di $G_{t,1}$ con il metodo di Newton a partire da molti punti iniziali. Esegui il programma per i $100$ valori $t = 0.015 \, i$ con $i = 1, \dots, 100$ e per $t = 0$. Quanti punti trovi? Che cosa dimostra il programma, e che cosa non dimostra?
:::

::: exercise exr:hpri-lean-loop {level=2 lean=true}
Sia $g \in \mathbb{R}^3$. Dimostra in Lean che esiste un laccio liscio con media $g$ nel complementare del terzo asse. (Questo è l'@ex:hpri-line-complement senza la condizione sul punto iniziale.)

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  sorry
```
:::

::: exercise exr:hpri-space-classes {level=3}
1. Usa il @thm:hpri-smale-hirsch per dimostrare che tutte le immersioni $S^1 \to \mathbb{R}^n$ sono regolarmente omotope per ogni $n \geq 3$.
2. Sia $N$ una varietà parallelizzabile di dimensione $n \geq 3$. Dimostra che due immersioni $S^1 \to N$ sono regolarmente omotope se e solo se sono omotope come lacci, con un punto base che può muoversi. Dimostra che ogni laccio in $N$ è omotopo a un'immersione.
3. Quante classi di immersioni di $S^1$ ci sono in $S^3$, in $SO(3)$ e in $S^1 \times \mathbb{R}^2$?
:::

::: exercise exr:hpri-sphere-two-classes {level=3}
Due curve chiuse regolari su $S^2$ sono regolarmente omotope se e solo se hanno lo stesso segno $\varepsilon$ dell'@ex:hpri-sphere-curves. Dimostra questo nei seguenti passi. Sia $\psi(z) = \bigl( 2z, |z|^2 - 1 \bigr) / (|z|^2 + 1)$ l'inversa della proiezione stereografica dal polo nord.

1. Dimostra che $\psi(1/z)$ è l'immagine di $\psi(z)$ per una rotazione della sfera. Concludi che per una curva chiusa regolare $c$ in $\mathbb{C} \setminus \{0\}$ le curve $\psi \circ c$ e $\psi \circ (1/c)$ sono regolarmente omotope sulla sfera.
2. Dimostra che $\operatorname{tn}(1/c) = \operatorname{tn}(c) - 2w$, dove $w$ è il numero di avvolgimento di $c$ attorno a $0$.
3. Sia $|k| \geq 2$. Trova una curva con numero di rotazione $k$ e numero di avvolgimento $1$ attorno a $0$, e una con numero di rotazione $k$ e numero di avvolgimento $-1$.
4. Concludi la dimostrazione. Che cosa fai con le curve che passano per il polo nord?
:::

::: exercise exr:hpri-twice-dimension {level=3}
Sia $M$ una varietà di dimensione $m \geq 1$ senza bordo, compatta oppure no. Sia $f \colon M \to \mathbb{R}^{2m}$ liscia e sia $\delta \colon M \to (0, \infty)$ continua.

1. Sia $M$ compatta. Quale risultato del Capitolo 2 dà immersioni vicine a $f$, e a quale distanza?
2. Dimostra che $M$ ammette un'immersione $g_0$ in $\mathbb{R}^{2m}$. Prendi $M \subseteq \mathbb{R}^K$ e considera le applicazioni lineari $\mathbb{R}^K \to \mathbb{R}^{2m}$ ristrette a $M$.
3. Deduci dal @thm:hpri-ample che esiste un'immersione $g$ con $|g - f| < \delta$.
4. Sia $f \colon S^1 \to \mathbb{C}$ liscia, sia $k$ un intero e sia $\varepsilon > 0$. Dimostra che esiste una curva chiusa regolare $c$ con $|c - f| < \varepsilon$ e $\operatorname{tn}(c) = k$. Perché questo non è in contraddizione con la parte 1, se $f$ è regolare con un numero di rotazione diverso?
:::

::: exercise exr:hpri-corrugation-constant {level=3}
Nella situazione della @prop:hpri-corrugation sia $\chi = 1$, e supponi che $|\gamma_q(s)| \leq \ell$ per ogni $q \in K$ e ogni $s$.

1. Dimostra che $|\Gamma(q, u)| \leq \frac{1}{2} \int_0^1 |\gamma_q(s) - \partial_jf(q)| \, ds$ per ogni $u$.
2. Deduci che $|f_N(q) - f(q)| \leq \frac{1}{2N} \sqrt{\ell^2 - |\partial_jf(q)|^2}$.
3. Dimostra con una successione di lacci lisci in $\mathbb{R}$ che il numero $\frac{1}{2}$ nella parte 2 non può essere sostituito con uno più piccolo.
4. Applica la parte 2 alla circonferenza con $\ell = 6\pi$ dell'@ex:hpri-long-curve e confronta con la tabella. Per quali $N$ la curva $c_N$ sta certamente a distanza $0.01$ dalla circonferenza?
:::

::: exercise exr:hpri-stable-range {level=3}
Sia $M$ una varietà di dimensione $m \geq 1$ senza bordo, e sia $n \geq 2m + 1$. Dimostra che due qualsiasi immersioni $f_0, f_1 \colon M \to \mathbb{R}^n$ sono regolarmente omotope, senza usare il teorema di Smale-Hirsch. In particolare, questo vale per $M = S^m$, e per $m = 1$, $n = 3$ dà una seconda dimostrazione della @prop:hpri-space-curves.

*Suggerimento.* Prendi $M \subseteq \mathbb{R}^K$ e considera $f_t(x) = (1 - t)f_0(x) + tf_1(x) + t(1 - t)Bx$ per le applicazioni lineari $B \colon \mathbb{R}^K \to \mathbb{R}^n$. Poi dimostra con $m = 1$ che $2m + 1$ non può essere sostituito con $2m$.
:::

::: exercise exr:hpri-boy {level=4 source=francismorin1980}
Boy trovò un'immersione del piano proiettivo $\mathbb{RP}^2 = S^2/\{\pm 1\}$ in $\mathbb{R}^3$ nel 1903 [@boy1903].

1. Per $x \in S^2$ e $v \in T_xS^2$ sia $A_x(v) = x \times v$. Dimostra che $A$ dà un'immersione formale di $\mathbb{RP}^2$ in $\mathbb{R}^3$. Concludi che $\mathbb{RP}^2$ ammette un'immersione $b$ in $\mathbb{R}^3$.
2. Sia $g \colon S^2 \to \mathbb{R}^3$ la composizione della proiezione $S^2 \to \mathbb{RP}^2$ con $b$. Sia $H_t$ un'omotopia regolare dall'inclusione $\iota$ a $g$. Costruisci a partire da $H_t$ un'eversione della sfera che ha $g$ al centro.
3. Sia $\nu$ il versore normale di $g$ dell'@eq:hpri-normal. Dimostra che $\nu(-x) = -\nu(x)$. Dimostra che per $|\varepsilon|$ piccolo l'applicazione $g_\varepsilon = g + \varepsilon \nu$ è un'immersione con $g_\varepsilon(-x) = g_{-\varepsilon}(x)$. Descrivi che cosa fanno i due fogli di $g_\varepsilon$ quando $\varepsilon$ passa da un numero positivo a uno negativo.
4. L'eversione della @prop:hpri-explicit ha anch'essa un centro simmetrico. Confronta la simmetria lì con quella della parte 2.
:::

## Approfondimenti

- Un amico dice: «La circonferenza nel piano non si può rivoltare al rovescio. Se tagli la sfera con un piano si vede una circonferenza, quindi nemmeno la sfera nello spazio si può.» Che cosa c'è di sbagliato in questo ragionamento? Che aspetto ha una sfera immersa quando un piano la taglia?
- Prendi una catenina sottile chiusa e distesa su un tavolo. Quali movimenti della catenina sono omotopie regolari, e che cosa aggiungono l'attrito o una piega acuta alle regole? Prova a trasformare la figura a otto in una circonferenza sul tavolo, e poi con una parte sollevata dal tavolo.
- Quali condizioni nella tua disciplina hanno soluzioni formali facili da vedere, ma soluzioni vere difficili da trovare? Una piccola onda aiuta in qualche caso?

*Progetto.* Realizza un film dell'eversione della @sec:hpri-computing: disegna i $100$ fotogrammi dell'@exr:hpri-frames, oppure stampa alcune fasi. Trova una regola di colori che renda visibili i punti tripli e il punto quadruplo. Poi confronta il tuo film con la prima metà di un'eversione tratta da un'altra fonte, ed elenca i fotogrammi in cui cambia il numero delle curve doppie.
