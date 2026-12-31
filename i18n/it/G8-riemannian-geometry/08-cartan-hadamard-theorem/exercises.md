---
title: Esercizi
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/exercises.md
source_hash: "440544b4"
translator: agent
reviewed_by: ""
---

::: exercise exr:chad-which {level=1}
Quali tra le varietà $S^3$, $T^3$ e $\mathbb{R}P^3$ hanno una metrica con $K \le 0$? Quali hanno una metrica con $K < 0$?
:::

::: exercise exr:chad-hinge {level=1}
Due lati di lunghezza $2$ in $\mathbb{H}^2$ formano un angolo retto. Trova il terzo lato con quattro cifre decimali e confrontalo con il caso euclideo.
:::

::: exercise exr:chad-mobius {level=1}
La matrice con righe $(2, 1)$ e $(1, 1)$ agisce sul semipiano superiore con $\varphi(z) = \frac{2z + 1}{z + 1}$. Trova il suo asse e il suo spostamento minimo. Verifica lo spostamento del punto $i$.
:::

::: exercise exr:chad-plane-rays {level=1}
1. Dimostra che le semirette $t \mapsto x + tu$ e $t \mapsto x' + tu'$ di $\mathbb{R}^n$ sono asintotiche esattamente quando $u = u'$.
2. Nel semipiano superiore siano $c_0(t) = ie^t$ e $c_1(t) = 1 + ie^t$. Calcola $d(c_0(t), c_1(t))$. È limitata per $t \ge 0$? E per $t \le 0$?
:::

::: exercise exr:chad-sphere-square {level=2}
Sia $p \in S^2$, $r = d(p, \cdot)$ e $f = \frac{1}{2} r^2$. Trova gli autovalori di $\operatorname{Hess} f$ per $0 < r < \pi$. Su quali palle attorno a $p$ si ha $\operatorname{Hess} f \ge 0$? Per quali valori di $r$ è almeno la metrica?
:::

::: exercise exr:chad-product {level=2}
Dimostra che il prodotto di due varietà di Hadamard è una varietà di Hadamard. Dimostra che una metrica prodotto con fattori di dimensione positiva non ha mai $K < 0$.
:::

::: exercise exr:chad-ideal {level=2}
Sia $\alpha(a)$ l'angolo del triangolo in $\mathbb{H}^2$ con tre lati uguali a $a$. Dimostra che $\tan^2 \frac{\alpha(a)}{2} = \frac{1}{1 + 2\cosh a}$. Trova i limiti della somma degli angoli per $a \to 0$ e $a \to \infty$, e il limite dell'area per $a \to \infty$.
:::

::: exercise exr:chad-no-closed {level=2}
1. Dimostra che una varietà di Hadamard non ha geodetiche chiuse.
2. Sia $f \colon \mathbb{R} \to (0, \infty)$ una funzione liscia. Dimostra che $dr^2 + f(r)^2 d\theta^2$ su $\mathbb{R} \times S^1$ non ha geodetiche chiuse se $f' > 0$. Dimostra che per $f = \cosh$ la circonferenza $r = 0$ è l'unica, a meno di parametrizzazione.
:::

::: exercise exr:chad-finite-motions {level=2}
1. Dimostra che un gruppo finito di isometrie di $\mathbb{R}^n$ ha un punto fisso. Dai una dimostrazione usando il centro di un'orbita e una usando la sua media.
2. Trova il centro e la media dell'insieme $\{0, \frac{1}{4}, 1\}$ in $\mathbb{R}$.
:::

::: exercise exr:chad-projection {level=3}
Sia $C \subseteq H$ chiuso, convesso e non vuoto. Dimostra che $d(\pi_C(x), \pi_C(y)) \le d(x, y)$ per ogni $x, y \in H$.
:::

::: exercise exr:chad-quadrilateral {level=3}
Siano $x_1, x_2, x_3, x_4 \in H$, con nessuna terna su una geodetica. L'angolo in $x_i$ è l'angolo tra le geodetiche verso i suoi due vicini nell'ordine ciclico. Dimostra che la somma dei quattro angoli è al massimo $2\pi$. Dimostra che nel caso di uguaglianza esiste un quadrilatero convesso $Q$ nel piano e un'applicazione $\Phi \colon Q \to H$ con $d(\Phi(u), \Phi(v)) = |u - v|$ che manda i vertici nei punti $x_i$.
:::

::: exercise exr:chad-centre-trivial {level=3}
Sia $M$ compatta e connessa di dimensione $n \ge 2$ con $K < 0$. Dimostra che solo l'identità commuta con tutti gli elementi di $\pi_1(M)$.
:::

::: exercise exr:chad-normal {level=3}
Sia $M$ come nell'@exr:chad-centre-trivial. Dimostra che ogni sottogruppo abeliano normale di $\pi_1(M)$ è banale.
:::

::: exercise exr:chad-join {level=3}
Sia $H$ una varietà di Hadamard con $K \le -1$.

1. Dimostra che $\cosh c \ge \cosh a \cosh b - \sinh a \sinh b \cos \gamma$ per un triangolo come nel @thm:chad-cosine.
2. Siano $\sigma$ e $\rho$ semirette da $p$ con angolo $\theta > 0$. Dimostra che per ogni $s > 0$ la distanza $h$ da $p$ alla geodetica tra $\sigma(s)$ e $\rho(s)$ soddisfa $\tanh h \le \cos \frac{\theta}{2}$.
3. Siano $\xi, \eta \in H(\infty)$ distinti. Dimostra che esiste una geodetica $c \colon \mathbb{R} \to H$ di velocità unitaria con $c(t) \to \xi$ per $t \to \infty$ e $c(t) \to \eta$ per $t \to -\infty$. Questo significa che le sue due semirette sono semirette in queste classi. Dimostra che $c$ è unica a meno di traslazione del parametro.
:::

::: exercise exr:chad-byers {level=4 source=byers1970}
Sia $M$ compatta e connessa con $K < 0$. Dimostra che ogni sottogruppo risolubile di $\pi_1(M)$ con più di un elemento è ciclico infinito.
:::

::: exercise exr:chad-milnor {level=4 source=milnor1968}
Sia $M$ compatta e connessa di dimensione $n \ge 2$ con $K < 0$. Sia $p$ un punto del rivestimento universale $H$ e sia $N(r)$ il numero delle trasformazioni di rivestimento $\gamma$ con $d(p, \gamma p) \le r$.

1. Dimostra che esistono $C, \lambda > 0$ con $N(r) \ge Ce^{\lambda r}$ per ogni $r \ge 0$.
2. Sia $S$ un insieme finito di generatori di $\pi_1(M)$. Dimostra che il numero degli elementi che sono prodotti di al più $k$ fattori in $S \cup S^{-1}$ cresce almeno esponenzialmente in $k$.
:::

::: exercise exr:chad-hundred-centres {level=2 compute=true}
Prendi $100$ insiemi di dieci punti casuali di $\mathbb{H}^2$ a distanza al massimo $2$ da un punto fisso. Calcola il centro di ogni insieme con la funzione `Ball` del pacchetto.

1. Quante delle palle sono fissate da due punti? Quanti giri richiede `Ball`?
2. Quanti passi servono con l'@alg:chad-centre perché da lì in poi la distanza dal centro resti al massimo $0.01$? Confronta con il numero di passi dato dalla @prop:chad-rate.
:::

::: exercise exr:chad-lean {level=2 lean=true}
Sia $m$ il punto medio di $x$ e $y$ in uno spazio con prodotto scalare. Dimostra in Lean il caso di uguaglianza dell'@eq:chad-cat0 per $t = \frac{1}{2}$.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  sorry
```
:::
