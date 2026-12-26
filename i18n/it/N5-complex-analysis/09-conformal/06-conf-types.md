---
title: Punti fissi e tipi
source: content/N5-complex-analysis/09-conformal/06-conf-types.md
source_hash: "63e49e5e"
translator: agent
reviewed_by: ""
---

Una trasformazione di Möbius è determinata da tre punti, e l'identità è l'unica con tre punti fissi. Quindi ogni altra trasformazione di Möbius ha uno o due punti fissi in $\hat{\mathbb{C}}$, e i punti fissi determinano il suo comportamento.

## Punti fissi

Sia $T(z) = \frac{az + b}{cz + d}$ con $ad - bc = 1$, e supponi che $T$ non sia l'identità. Un punto $z \in \mathbb{C}$ è fisso quando $cz^2 + (d - a) z - b = 0$. Se $c \ne 0$, questa equazione quadratica ha le soluzioni
$$ z = \frac{a - d \pm \sqrt{(a + d)^2 - 4}}{2c} , $$ {#eq:conf-fixed-points}
e $\infty$ non è fisso. Se $c = 0$, allora $\infty$ è fisso, e $T(z) = \frac{a}{d} z + \frac{b}{d}$ ha un altro punto fisso quando $a \ne d$. In entrambi i casi $T$ ha esattamente un punto fisso quando $(a + d)^2 = 4$, e due punti fissi altrimenti. La quantità $\tau = a + d$ è la [[trace|traccia]] della matrice. È determinata a meno del segno, quindi $\tau^2$ dipende solo da $T$.

## Forme normali

Se $T$ ha due punti fissi $p$ e $q$ in $\mathbb{C}$, poni $S(z) = \frac{z - p}{z - q}$, che manda $p$ in $0$ e $q$ in $\infty$. Allora $S \circ T \circ S^{-1}$ fissa $0$ e $\infty$, quindi è un'applicazione $w \mapsto k w$ con $k \ne 0$, $k \ne 1$. In termini di $T$,
$$ \frac{T(z) - p}{T(z) - q} = k \, \frac{z - p}{z - q} . $$ {#eq:conf-normal-two}
Il numero $k$ è il moltiplicatore di $T$ in $p$. Se $T$ ha un punto fisso $p \in \mathbb{C}$, poni $S(z) = \frac{1}{z - p}$. Allora $S \circ T \circ S^{-1}$ fissa solo $\infty$, quindi è una traslazione $w \mapsto w + \beta$ con $\beta \ne 0$, e
$$ \frac{1}{T(z) - p} = \frac{1}{z - p} + \beta . $$ {#eq:conf-normal-one}
Quando un punto fisso è $\infty$, usiamo $S(z) = z - p$ al posto di queste applicazioni.

La traccia dà il moltiplicatore senza bisogno dei punti fissi. L'applicazione $w \mapsto k w$ ha matrice $\operatorname{diag}(\sqrt k, 1/\sqrt k)$ di determinante $1$. La coniugazione non cambia la traccia di una matrice, quindi
$$ \tau^2 = \Big( \sqrt k + \frac{1}{\sqrt k} \Big)^2 = k + 2 + \frac1k . $$ {#eq:conf-trace-multiplier}
Le due soluzioni di questa equazione rispetto a $k$ sono $k$ e $\frac1k$, i moltiplicatori in $p$ e in $q$.

::: theorem thm:conf-types (Tipi di trasformazioni di Möbius) {lean="none: Mathlib has the types of matrices but not the normal forms up to conjugation"}
Sia $T$ una trasformazione di Möbius diversa dall'identità, con matrice di determinante $1$ e traccia $\tau$. Allora $T$ è esattamente di uno dei seguenti tipi.

1. Parabolica: $\tau^2 = 4$. Allora $T$ ha un punto fisso ed è coniugata a una traslazione.
2. Ellittica: $\tau^2$ è reale e $0 \le \tau^2 < 4$. Allora il moltiplicatore è $k = e^{i\alpha}$ con $0 < \alpha < 2\pi$ e $T$ è coniugata a una rotazione.
3. Iperbolica: $\tau^2$ è reale e $\tau^2 > 4$. Allora il moltiplicatore $k$ è reale e positivo, e $T$ è coniugata a una dilatazione.
4. Lossodromica: $\tau^2$ non appartiene a $[0, \infty)$. Allora $|k| \ne 1$ e $k$ non è un numero positivo, e $T$ è coniugata a una rotazione combinata con una dilatazione.
:::

::: proof
Il punto 1 segue dal conteggio dei punti fissi fatto sopra. Negli altri casi, per l'@eq:conf-trace-multiplier, $t = k + \frac{1}{k} = \tau^2 - 2$, e $k, \frac1k$ sono le radici di $k^2 - t k + 1 = 0$. Se $t = 2\cos\alpha$ con $0 < \alpha < 2\pi$, le radici sono $e^{\pm i\alpha}$. Questo copre i valori reali di $t$ in $[-2, 2)$, cioè $\tau^2 \in [0, 4)$. Se $t > 2$ è reale, le radici sono positive e diverse da $1$. Viceversa, se $|k| = 1$, allora $t = 2 \operatorname{Re} k$ appartiene a $[-2, 2]$, e se $k > 0$, allora $t \ge 2$. Quindi nel caso restante, con $t$ non reale o $t < -2$, il moltiplicatore ha $|k| \ne 1$ e non è positivo.
:::

Alcuni libri chiamano lossodromica ogni applicazione con $|k| \ne 1$, così che le applicazioni iperboliche sono applicazioni lossodromiche di un tipo speciale. Con una matrice reale, $\tau^2$ è reale e non negativo, quindi gli automorfismi di $\mathbb{H}$ non sono mai lossodromici.

## Iterazione

La forma normale calcola le iterate $T^n = T \circ \dots \circ T$. Per l'@eq:conf-normal-two, $S \circ T^n \circ S^{-1}$ è l'applicazione $w \mapsto k^n w$. Se $|k| < 1$, allora $k^n w \to 0$ per ogni $w \ne \infty$, quindi $T^n(z) \to p$ per ogni $z \ne q$. Il punto $p$ attira e $q$ respinge. Se $|k| = 1$, i punti si muovono lungo le circonferenze su cui $|S(z)|$ è costante, che sono le circonferenze di Apollonio di $p$ e $q$. Per l'@eq:conf-normal-one un'applicazione parabolica ha $T^n(z) \to p$ per ogni $z$, ma più lentamente, come $\frac{1}{n\beta}$.

La @fig:conf-types mostra le orbite di un'applicazione ellittica e di un'applicazione iperbolica con punti fissi $\pm 1$. Nel caso ellittico ogni orbita resta su una circonferenza intorno a un punto fisso. Nel caso iperbolico ogni orbita percorre un arco di circonferenza passante per entrambi i punti fissi, da $-1$ a $1$.

::: figure fig:conf-types {fig=n5-conf-types width=0.66 panels=2}
(a) L'applicazione ellittica con punti fissi $1$ e $-1$ e moltiplicatore $e^{i\pi/6}$. Le orbite di $0.4$, $1.8$ e $-1.8$ hanno periodo $12$ e stanno sulle circonferenze $|z - 1| = \lambda |z + 1|$ con $\lambda = \frac37, \frac27, \frac72$. (b) L'applicazione iperbolica con gli stessi punti fissi e moltiplicatore $k = \frac23$ in $1$. Le orbite di $-0.95 \pm 0.4i$ e $-0.9 \pm 1.2i$ si muovono lungo circonferenze passanti per $\pm 1$ verso $1$.
:::

::: check chk:conf-types
1. Trova i punti fissi e il tipo di $z \mapsto \frac{1}{z}$ e di $z \mapsto -\frac{1}{z}$.
2. Trova il tipo di $z \mapsto \frac{z}{z + 1}$ e calcola la sua $n$-esima iterata.
3. Trova il tipo di $z \mapsto 2iz + 1$.
:::
