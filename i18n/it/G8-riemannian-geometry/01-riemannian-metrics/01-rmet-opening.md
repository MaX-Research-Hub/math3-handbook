---
title: Un toro piatto
source: content/G8-riemannian-geometry/01-riemannian-metrics/01-rmet-opening.md
source_hash: "2aa1622d"
translator: agent
reviewed_by: ""
---

Sia $F(u, v) = (\cos u, \sin u, \cos v, \sin v)$. L'immagine di $F \colon \mathbb{R}^2 \to \mathbb{R}^4$ è il prodotto di due circonferenze unitarie, quindi è un toro $T$. Le derivate parziali $(-\sin u, \cos u, 0, 0)$ e $(0, 0, -\sin v, \cos v)$ sono vettori ortogonali unitari. Quindi la metrica che $\mathbb{R}^4$ induce su $T$ è $du^2 + dv^2$ e $F$ è un'isometria locale dal piano su $T$ (@eq:tlie-flat-torus). Un pezzetto di $T$ è un pezzetto del piano, piegato ma non stirato. Una metrica si dice piatta se ogni punto ha un intorno isometrico a un insieme aperto di $\mathbb{R}^n$. Quindi $T$ è un toro piatto, il quadrato incollato della @fig:rmet-opening.

Il toro di rotazione in $\mathbb{R}^3$ con raggi $a > b$ ha metrica $(a + b\cos v)^2 du^2 + b^2 dv^2$ (@eq:tlie-torus-metric). La sua curvatura $K = \frac{\cos v}{b(a + b\cos v)}$ è positiva nella metà esterna e negativa nella metà interna.

Nessuna superficie compatta in $\mathbb{R}^3$ è piatta. Il suo punto più lontano dall'origine ha $K > 0$ (@thm:gcv-compact-elliptic). Il piano ha $K = 0$ e un'isometria locale conserva $K$ (@thm:egr-theorema-egregium).

Quindi questo volume non parte dalle superfici nello spazio. L'oggetto è una varietà $M$ munita di un prodotto scalare su ogni spazio tangente, e una superficie in $\mathbb{R}^3$ è un caso particolare. Per un teorema di Nash ogni varietà riemanniana è isometrica a una sottovarietà di un opportuno $\mathbb{R}^N$ (vedi le note), ma noi non lo usiamo.

::: example ex:rmet-flat-lengths (La stessa curva su due tori)
Sia $\gamma(t) = (t, 2t + 1)$ per $0 \le t \le 2\pi$, nelle coordinate $(u, v)$. È una curva chiusa su tutti e due i tori, la retta obliqua della @fig:rmet-opening. Sul toro piatto la sua velocità è $\sqrt5$, quindi la sua lunghezza è $2\pi\sqrt5 = 14.0496$. Sul toro di rotazione con $a = 2$ e $b = 0.8$ la sua velocità è $\sqrt{(2 + 0.8\cos v)^2 + 2.56}$ con $v = 2t + 1$. Una somma numerica dà lunghezza $16.2517$.
:::

La @prop:rmet-flat-tori stabilisce quando due tori piatti sono isometrici. Il Capitolo 4 dimostra che la sfera $S^2$ non ha metrica piatta.

::: check chk:rmet-opening
1. Quale lunghezza ha la curva $t \mapsto F(t, 0)$, $0 \le t \le 2\pi$, sul toro piatto?
2. Il cilindro $x^2 + y^2 = 1$ in $\mathbb{R}^3$ è piatto? Perché questo non contraddice il ragionamento sul punto più lontano?
:::
