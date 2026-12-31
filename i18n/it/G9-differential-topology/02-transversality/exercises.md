---
title: Esercizi
source: content/G9-differential-topology/02-transversality/exercises.md
source_hash: "2e085719"
translator: agent
reviewed_by: ""
---

::: exercise exr:trnv-line-plane {level=1}
Sia $\ell$ la retta dei punti $\mathbf{p} + t\mathbf{v}$ in $\mathbb{R}^3$, con $\mathbf{v} \neq \mathbf{0}$, e sia $E$ il piano $\mathbf{a} \cdot \mathbf{x} = c$, con $\mathbf{a} \neq \mathbf{0}$. Dimostra che $\ell$ e $E$ sono trasversali esattamente quando $\ell$ non sta in $E$. Quando due rette in $\mathbb{R}^3$ sono trasversali?
:::

::: exercise exr:trnv-diagonal {level=1}
Sia $f \colon \mathbb{R} \to \mathbb{R}$ liscia. Dimostra che il suo grafico è trasversale alla diagonale di $\mathbb{R} \times \mathbb{R}$ esattamente quando $f'(x) \neq 1$ in ogni punto fisso $x$ di $f$. Per quali valori di $c$ questo vale per $f(x) = x^2 + c$?
:::

::: exercise exr:trnv-subspaces {level=1}
Siano $V$ e $W$ sottospazi lineari di $\mathbb{R}^n$. Dimostra che sono trasversali esattamente quando $V + W = \mathbb{R}^n$. Quando $\mathbf{p} + V$ e $\mathbf{q} + W$ sono trasversali?
:::

::: exercise exr:trnv-sphere-hyperboloid {level=1}
Per quali $r > 0$ la sfera di raggio $r$ centrata in $\mathbf{0}$ è trasversale all'ipербoloide $x^2 + y^2 - z^2 = 1$? Descrivi l'intersezione per ogni $r$.
:::

::: exercise exr:trnv-lean-dimension {level=1 lean=true}
Siano $V$ e $W$ due sottospazi di $\mathbb{R}^n$ che generano $\mathbb{R}^n$. Dimostra in Lean che $\dim(V \cap W) + n = \dim V + \dim W$.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  sorry
```
:::

::: exercise exr:trnv-near-homotopic {level=2}
Sia $N \subset \mathbb{R}^K$ una sottovarietà compatta senza bordo.

1. Dimostra che esiste un $\varepsilon > 0$ tale che due applicazioni continue qualsiasi $f, g \colon X \to N$ con $|f(x) - g(x)| < \varepsilon$ per ogni $x$ sono omotope, con un'omotopia costante in $t$ in ogni punto $x$ con $f(x) = g(x)$. Dimostra che è liscia se $f$ e $g$ lo sono.
2. Dimostra che $\varepsilon = 2$ funziona per $N = S^n$, e che nessun numero maggiore funziona per $S^1$.
:::

::: exercise exr:trnv-composite {level=2}
Sia $g \colon N \to P$ liscia, sia $c$ un valore regolare di $g$ e sia $Z = g^{-1}(c)$. Dimostra che $f \colon M \to N$ è trasversale a $Z$ esattamente quando $c$ è un valore regolare di $g \circ f$.
:::

::: exercise exr:trnv-special-linear {level=2}
Dimostra che $SL(n, \mathbb{R})$ è trasversale a ogni sottospazio lineare $V$ dello spazio delle matrici $n \times n$. Trova la dimensione dell'intersezione per le matrici diagonali e per le matrici $A$ con $A^{\mathsf T} = -A$. Per quali $n$ la seconda intersezione è vuota?
:::

::: exercise exr:trnv-sphere-off {level=2}
Sia $Z \subseteq N$ una sottovarietà di codimensione $c$ che è un insieme chiuso, e sia $k < c$. Dimostra che ogni applicazione continua $S^k \to N$ è omotopa a un'applicazione che evita $Z$. Sia inoltre $k + 1 < c$. Dimostra che due applicazioni $S^k \to N \setminus Z$ omotope in $N$ sono omotope in $N \setminus Z$.
:::

::: exercise exr:trnv-sphere-null {level=2}
Sia $k < n$. Usa il teorema di Sard per dimostrare che ogni applicazione continua $S^k \to S^n$ è omotopa a un'applicazione costante.
:::

::: exercise exr:trnv-compute-cubic {level=2 compute=true}
L'equazione $y^3 + ay + b = 0$ ha tre radici reali oppure una, a seconda del segno di $4a^3 + 27b^2$.

1. Sia $0 < c \leq 27/4$. Calcola la parte del quadrato $|a| \leq c$, $|b| \leq c$ in cui ci sono tre radici.
2. Scrivi un programma che prenda $1000$ coppie casuali dal quadrato, per $c = 1/4$, $1$ e $4$. Conta le radici per ogni coppia dai valori di $y^3 + ay + b$ nei suoi punti critici. Confronta con il segno e con la parte 1.
3. Quale applicazione della @sec:trnv-generic descrivono queste cubiche, e perché le coppie con una radice doppia non compaiono?
:::

::: exercise exr:trnv-noncompact {level=3}
Sia $f \colon \mathbb{R} \to \mathbb{R}^2$, $f(x) = (x, 1/(1 + x^2))$, e sia $Z$ l'asse $x$. Costruisci applicazioni lisce $g_n$ non trasversali a $Z$, tali che $g_n \to f$ e $g_n' \to f'$ uniformemente su $\mathbb{R}$. Poi trova un $\delta > 0$ continuo su $\mathbb{R}$ tale che $|g - f| < \delta$ implichi $g \pitchfork Z$.
:::

::: exercise exr:trnv-embeddings-open {level=3}
1. Sia $\gamma(t) = (\cos t, \sin t)$, e sia $g \colon \mathbb{R} \to \mathbb{R}^2$ liscia con periodo $2\pi$ e $|g'(t) - \gamma'(t)| < 2/\pi$ per ogni $t$. Dimostra che $g$ definisce un embedding della circonferenza.
2. Dimostra che $2/\pi$ non può essere sostituito da un numero maggiore.
3. Sia $M \subset \mathbb{R}^q$ compatta e sia $f \colon M \to \mathbb{R}^K$ un embedding. Dimostra che esistono $a > 0$ con $|f(x) - f(y)| \geq a |x - y|$, e $C$ con $|u(x) - u(y)| \leq C \, d_1(f, g) \, |x - y|$ per $u = g - f$ e ogni $g$ liscio. Deduci un numero $\delta$ per il @thm:trnv-stability.
:::

::: exercise exr:trnv-symmetric-rank {level=3}
Dimostra che le matrici simmetriche $n \times n$ di rango $i$ formano una sottovarietà di codimensione $\tfrac12 (n - i)(n - i + 1)$ nello spazio di tutte le matrici simmetriche $n \times n$. Dimostra che il suo spazio tangente in $A$ è formato dalle matrici simmetriche $B$ con $\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$ per ogni $\mathbf{v}, \mathbf{w} \in \ker A$. Quanto è grande il nucleo di una matrice in una famiglia in posizione generale con uno o due parametri?
:::

::: exercise exr:trnv-distinct-values {level=3}
Sia $M$ compatta senza bordo. Dimostra che le funzioni $M \to \mathbb{R}$ con hessiana invertibile in tutti i punti critici e con valori diversi in punti critici diversi formano un insieme aperto e denso nella topologia $C^\infty$.
:::

::: exercise exr:trnv-circle-maps {level=3}
Dimostra che un'applicazione liscia $f \colon S^1 \to S^1$ è stabile esattamente quando $f''(x) \neq 0$ in ogni punto critico $x$ e punti critici distinti hanno valori diversi. Puoi usare il metodo dell'@exr:trnv-distinct-values per applicazioni a $S^1$, poiché modifica $f$ e i suoi valori solo localmente. Il suo primo passo è allora il @thm:trnv-jet per $L_0(S^1, S^1)$.
:::

::: exercise exr:trnv-triple-points {level=3}
Sia $S$ una superficie compatta senza bordo e sia $f \colon S \to \mathbb{R}^3$ un'immersione. Dimostra che vicino a $f$, in ogni distanza $d_q$, esiste un'immersione $g$ con queste proprietà. Dove due fogli di $g(S)$ si incontrano, si incontrano con un angolo. Le coppie $(x, y)$ con $x \neq y$ e $g(x) = g(y)$ formano una sottovarietà compatta di $S \times S$ di dimensione $1$. C'è solo un numero finito di punti in $\mathbb{R}^3$ con tre controimmagini, e nessuno con quattro.
:::

::: exercise exr:trnv-cusp-form {level=4 source=whitney1955}
Sia $\mathbf{0}$ un punto di cuspide di $f(x, y) = (x, g(x, y))$ con $g(\mathbf{0}) = 0$. Un caso particolare del teorema di divisione di Malgrange [@golubitsky1973, Capitolo IV] dice questo. Poiché $g(0, y)$ ha uno zero di ordine $3$ in $0$, ogni funzione liscia $u$ vicina a $\mathbf{0}$ ha la forma
$$ u = \alpha(f) \, y^2 + \beta(f) \, y + \gamma(f) $$
con funzioni lisce $\alpha$, $\beta$, $\gamma$ vicino a $\mathbf{0} \in \mathbb{R}^2$. Usalo con $u = y^3$ per trovare coordinate in cui $f$ è l'applicazione $(x, y^3 - xy)$.
:::

## Approfondimento

- Un tuo amico dice: «Una retta tangente è così rara che ci si può dimenticare.» Mostra un esperimento in cui una retta si muove e deve diventare tangente nel suo percorso. Quale teorema di questo capitolo riguarda una retta fissa, e quale una retta mobile?
- Un disegno di un nodo su carta ha intersezioni, mentre il nodo nello spazio non ne ha. Spiega le due cose con un unico conteggio di dimensioni. Perché il disegno può evitare i punti triplici?
- Tieni una tazza di caffè al sole e guarda la curva luminosa sul fondo. Dove vedi una piega, e dove una cuspide? Muovi la tazza. La cuspide scompare?

*Progetto.* Scegli due curve chiuse che dipendono da un parametro, per esempio una circonferenza e un'ellisse mobile, e usa il programma della @sec:trnv-computing per molti valori del parametro. Traccia il numero di intersezioni, e segna le posizioni in cui la risposta è «indeterminata». Descrivi come cambia il numero in una tale posizione.
