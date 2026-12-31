---
title: Esercizi
source: content/G12-lie-groups/02-exponential-map/exercises.md
source_hash: "ae6807d1"
translator: agent
reviewed_by: ""
---

::: exercise exr:gexp-axb {level=1}
Sia $G$ il gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$. Calcola $\exp(x, y)$ dalla serie di potenze della matrice $\begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix}$. Dimostra che $\exp$ è un diffeomorfismo da $\mathfrak{g}$ su $G$, e trova una formula chiusa per $(x, y) * (x', y')$.
:::

::: exercise exr:gexp-right-angles {level=1}
Trova il vettore di rotazione di $\exp\hat{\mathbf{b}} \exp\hat{\mathbf{a}}$ per $\mathbf{a} = (\frac{\pi}{2}, 0, 0)$ e $\mathbf{b} = (0, \frac{\pi}{2}, 0)$. Qual è l'angolo tra questa rotazione e $\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$?
:::

::: exercise exr:gexp-degree-two {level=1}
Siano $X$ e $Y$ matrici. Moltiplica le serie di potenze di $e^X$ e $e^Y$ e inserisci il prodotto nella serie del logaritmo. Dimostra che i termini di grado $2$ di $\log(e^X e^Y)$ sono $\frac{1}{2}(XY - YX)$.
:::

::: exercise exr:gexp-heisenberg {level=1}
Siano $X$ e $Y$ matrici $3 \times 3$ strettamente triangolari superiori. Calcola $e^X e^Y$ e $e^{X + Y + \frac{1}{2}[X, Y]}$, e confrontale. Dimostra che $\exp$ è una biiezione da questa algebra di Lie sul gruppo $\mathrm{Heis}$ delle matrici triangolari superiori con tutti uno sulla diagonale.
:::

::: exercise exr:gexp-unitary {level=2}
Dimostra che $\exp$ manda $\mathfrak{u}(n)$ su $U(n)$, e $\mathfrak{su}(n)$ su $SU(n)$.
:::

::: exercise exr:gexp-sl2 {level=2}
Dimostra che l'immagine di $\exp \colon \mathfrak{sl}(2, \mathbb{R}) \to SL(2, \mathbb{R})$ è $\{ g : \operatorname{tr} g > -2 \} \cup \{-I\}$.
:::

::: exercise exr:gexp-so3-dexp {level=2}
Sia $\mathbf{a} \in \mathbb{R}^3$ con $\theta = |\mathbf{a}| > 0$. Dimostra che
$$ \beta(\operatorname{ad} \hat{\mathbf{a}}) = I - \frac{1 - \cos\theta}{\theta^2} \, \hat{\mathbf{a}} + \frac{\theta - \sin\theta}{\theta^3} \, \hat{\mathbf{a}}^2 , $$
se si identifica $\mathfrak{so}(3)$ con $\mathbb{R}^3$. Trova l'inversa nella stessa forma, e di' per quali $\theta$ esiste.
:::

::: exercise exr:gexp-su2-singular {level=2}
Dimostra che $\det \beta(\operatorname{ad} X) = \big( \frac{2}{\theta} \sin\frac{\theta}{2} \big)^2$ per $X \in \mathfrak{su}(2)$ con $\theta = |\mathbf{a}| > 0$ come nell'@ex:gexp-su2. Trova tutti i punti in cui $\exp \colon \mathfrak{su}(2) \to SU(2)$ non è un diffeomorfismo locale, e il nucleo e l'immagine di $d\exp_X$ in questi punti. L'applicazione $\exp$ è iniettiva vicino a un punto di questo tipo?
:::

::: exercise exr:gexp-closed-rn {level=2}
Sia $H$ un sottogruppo chiuso di $\mathbb{R}^n$. Trova vettori linearmente indipendenti $v_1, \dots, v_{p + q}$ tali che $H = \mathbb{R} v_1 + \dots + \mathbb{R} v_p + \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$.
:::

::: exercise exr:gexp-degree-four {level=2}
Trova $Z_3 = \frac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big)$ e $Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$ dalla @prop:gexp-recursion.
:::

::: exercise exr:gexp-symmetric {level=3}
Dimostra che $\log\big( \exp(\frac{1}{2} X) \exp(Y) \exp(\frac{1}{2} X) \big)$ non ha termini di grado pari. Calcola il termine di grado $3$.
:::

::: exercise exr:gexp-unipotent {level=3}
Sia $N$ il gruppo delle matrici reali $n \times n$ triangolari superiori con tutti uno sulla diagonale, e $\mathfrak{n}$ la sua algebra di Lie. Dimostra che $\exp \colon \mathfrak{n} \to N$ è un diffeomorfismo, e che $\exp$ e $\log$ sono applicazioni polinomiali. Deduci che $\exp \mathfrak{h}$ è un sottogruppo chiuso per ogni sottoalgebra $\mathfrak{h} \subseteq \mathfrak{n}$.
:::

::: exercise exr:gexp-borel {level=3}
Sia $F \colon G \to H$ un omomorfismo di gruppi di Lie misurabile rispetto ai boreliani e non supposto continuo. Dimostra che $F$ è continuo, e quindi liscio. Considera prima il caso $G = \mathbb{R}$, e usa il fatto che per un [[borel-set|insieme di Borel]] $E \subset \mathbb{R}$ di misura di Lebesgue positiva l'insieme delle differenze $s - t$ con $s, t \in E$ contiene un intorno di $0$ (@exr:omeas-steinhaus).
:::

::: exercise exr:gexp-sl2c {level=3}
Dimostra che $\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})$ non è suriettiva, e che $\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})/\{I, -I\}$ lo è.
:::

::: exercise exr:gexp-goldberg {level=4 source=goldberg1956}
Scrivi $\log(e^x e^y) = \sum_w c_w w$ come somma sulle parole in due lettere che non commutano. Sia $\gamma_1 = 1$ e $s \gamma_s(t) = \frac{d}{dt} \big( t(1 - t) \gamma_{s - 1}(t) \big)$ per $s \ge 2$. Sia $w$ composta da $m$ blocchi di lettere uguali con lunghezze $s_1, \dots, s_m$, e supponi che $w$ inizi con $x$. Dimostra che
$$ c_w = \int_0^1 a_m(t) \, \gamma_{s_1}(t) \cdots \gamma_{s_m}(t) \, dt , \qquad a_{2k + 1} = t^k (t - 1)^k , \quad a_{2k} = -t^{k - 1} (t - 1)^k . $$
Che cosa cambia se $w$ inizia con $y$? Trova $c_w$ per $xy$, $xxy$, $xyx$ e $xyxy$. Suggerimento: $\log(1 + u) = \int_0^1 \frac{u}{1 + tu} \, dt$.
:::

::: exercise exr:gexp-zassenhaus {level=4 source=zassenhaus1938}
Dimostra che ogni gruppo di Lie $G$ ha un intorno $U$ di $e$ con la seguente proprietà: se un sottogruppo discreto $\Gamma$ di $G$ è generato da elementi di $U$, allora $\Gamma$ è nilpotente. Suggerimento: vicino a $e$ il commutatore di due elementi è molto più corto di ognuno dei due.
:::

::: exercise exr:gexp-radius {level=2 compute=true}
Sia $X = \theta\hat{\mathbf{e}}_1$ e $Y = \theta\hat{\mathbf{e}}_2$ in $\mathfrak{so}(3)$, così che $e^X$ e $e^Y$ siano le rotazioni attorno all'asse $x$ e all'asse $y$ dello stesso angolo $\theta$. Siano $Z_n(\theta) = \theta^n Z_n(1)$ le parti di $X * Y$. Stima il più grande valore di $\theta$ per cui $\sum Z_n(\theta)$ converge a partire dai numeri $|Z_n(1)|^{-1/n}$ fino a $n = 60$. Poi usa l'@eq:gexp-quaternion per $\theta$ complesso per trovare esattamente questo raggio.
:::

::: exercise exr:gexp-lean {level=2 lean=true}
Dimostra che $e^{A + B} = e^A e^B$ per due matrici complesse $n \times n$ che commutano. Scrivi la dimostrazione in Lean con Mathlib.

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B := by
  sorry
```
:::

::: lean exr:gexp-lean
:::
