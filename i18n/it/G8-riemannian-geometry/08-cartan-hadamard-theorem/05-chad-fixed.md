---
title: Punti fissi
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/05-chad-fixed.md
source_hash: "2c5221c1"
translator: agent
reviewed_by: ""
---

Un gruppo finito di isometrie del piano ha un punto fisso, per esempio la media di un'orbita. In una varietà non c'è somma di punti, ma esiste una palla minima.

::: proposition prop:chad-ball (La palla minima)
Sia $A \subseteq H$ limitato e non vuoto. Per $z \in H$ sia $F(z) = \sup_{a \in A} d(z, a)^2$, e sia $r \ge 0$ con $r^2 = \inf F$. Esiste esattamente un punto $c \in H$ tale che $F(c) = r^2$. Per ogni $z \in H$
$$ F(z) \ge r^2 + d(z, c)^2 . $$ {#eq:chad-centre}
:::

Quindi la palla chiusa di centro $c$ e raggio $r$ contiene $A$, e nessun'altra palla di raggio al più $r$ lo fa. Chiamiamo $c$ il *centro* di $A$. Questo capitolo usa solo questo centro. Il Capitolo 11 ne studia un altro, il punto di media minima delle distanze quadrate. In generale i due punti sono diversi (@exr:chad-finite-motions).

::: proof
La funzione $\sqrt{F}$ è finita, e $|\sqrt{F(z)} - \sqrt{F(w)}| \le d(z, w)$. Quindi $F$ è continua. Siano $z, w \in H$ e sia $m$ il loro punto medio. Per ogni $a \in A$ usiamo l'@eq:chad-cat0 con $t = \frac{1}{2}$, e poi prendiamo l'estremo superiore:
$$ r^2 \le F(m) \le \tfrac{1}{2} F(z) + \tfrac{1}{2} F(w) - \tfrac{1}{4} d(z, w)^2 . $$
Sia $F(z_i) \to r^2$. Allora $d(z_i, z_j)^2 \le 2(F(z_i) - r^2) + 2(F(z_j) - r^2)$, quindi $(z_i)$ è una successione di Cauchy. Il suo limite $c$ soddisfa $F(c) = r^2$. La stessa disuguaglianza mostra che $c$ è unico. Ora sia $c_z$ la geodetica da $c$ a $z$. Allo stesso modo, per $0 < t < 1$,
$$ r^2 \le F(c_z(t)) \le (1 - t) r^2 + t F(z) - t(1 - t) \, d(c, z)^2 . $$
Sottrai $(1 - t)r^2$, dividi per $t$ e fai tendere $t$ a $0$.
:::

Nella @fig:chad-centre tre punti di $A$ fissano la palla.

::: figure fig:chad-centre {fig=g8-chad-centre width=1.0}
(a) Cinque punti di $\mathbb{H}^2$, la palla minima che li contiene e il suo centro $c$. Tre dei punti sono sul bordo. Il cammino mostra i primi $40$ passi della regola del punto più lontano della Sezione 8.9. (b) La distanza $d(c_i, c)$ per questa regola e il limite $r/\sqrt{i}$, con $r = 1.797$. Tutte e due le scale sono logaritmiche.
:::

::: theorem thm:chad-cartan-fixed-point (Teorema del punto fisso di Cartan)
Sia $G$ un gruppo che agisce per isometrie su una varietà di Hadamard $H$, e supponi che un'orbita di $G$ sia limitata. Allora esiste un punto $c \in H$ tale che $gc = c$ per ogni $g \in G$. In particolare questo vale se $G$ è compatto e agisce in modo continuo.
:::

::: proof
Sia $A = Gx$ un'orbita limitata, di centro $c$. Per $g \in G$ si ha $gA = A$. L'isometria $g$ trasforma la palla minima di $A$ nella palla minima di $gA = A$. Questa palla è unica, quindi $gc = c$. Se $G$ è compatto e agisce in modo continuo, l'orbita $Gx$ è l'immagine di $G$ con l'applicazione $g \mapsto gx$. Quindi è compatta, e quindi limitata.
:::

Questo è il **teorema del punto fisso di Cartan**.

::: corollary cor:chad-torsion-free (Nessun ordine finito)
Sia $M$ completa e connessa con $K \le 0$. Ogni elemento di $\pi_1(M)$ diverso da $1$ ha ordine infinito.
:::

::: proof
Il gruppo $\pi_1(M)$ agisce sul rivestimento universale, una varietà di Hadamard, con le trasformazioni di rivestimento, che sono isometrie. Un elemento di ordine finito genera un gruppo finito. Questo gruppo ha un punto fisso per il @thm:chad-cartan-fixed-point. Ma una trasformazione di rivestimento con un punto fisso è l'identità.
:::

::: example ex:chad-compact-subgroups (Gruppi compatti di matrici)
Sia $G \subset \mathrm{SL}(2, \mathbb{R})$ un sottogruppo compatto. Agisce sul semipiano superiore $\mathbb{H}^2$ con $z \mapsto \frac{az + b}{cz + d}$, per isometrie. Quindi esiste un punto $z_0$ fissato da $G$. Scegli $h \in \mathrm{SL}(2, \mathbb{R})$ con $h z_0 = i$. Allora $hGh^{-1}$ fissa $i$, e le matrici che fissano $i$ sono quelle di $\mathrm{SO}(2)$. Quindi ogni sottogruppo compatto di $\mathrm{SL}(2, \mathbb{R})$ è coniugato a un sottogruppo di $\mathrm{SO}(2)$. Il Capitolo 11 fa lo stesso per $\mathrm{SL}(n, \mathbb{R})$.
:::

::: pitfall pit:chad-sphere-fixed (Curvatura positiva)
Su $S^n$ il gruppo con i due elementi $\mathrm{id}$ e $-\mathrm{id}$ non ha punti fissi. Nella dimostrazione non funziona la palla minima. Un insieme di due punti antipodali ha raggio $\frac{\pi}{2}$, e ogni punto della sfera $S^{n-1}$ a metà tra i due è un centro.
:::

::: check chk:chad-fixed
1. Quali sono il centro e il raggio di un insieme di due punti $x, y \in H$?
2. Il gruppo $\mathbb{Z}$ agisce su $\mathbb{R}$ per traslazioni. Quale ipotesi del @thm:chad-cartan-fixed-point non è soddisfatta?
3. $\mathbb{R}P^3$ privato di un punto può avere una metrica completa con $K \le 0$?
:::
