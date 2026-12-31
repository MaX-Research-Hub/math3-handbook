---
title: Gruppi CAT(0)
source: content/G17-geometric-group-theory/09-cat-zero-spaces/08-catz-groups.md
source_hash: "b04d6c2f"
translator: agent
reviewed_by: ""
---

::: definition def:catz-group (Gruppo CAT(0))
Un gruppo $G$ è un **gruppo CAT(0)** se agisce geometricamente su uno spazio CAT(0).
:::

Per il @lem:catz-proper e il @thm:qiso-svarc-milnor un gruppo così è finitamente generato. Ha solo un numero finito di classi di coniugio di sottogruppi finiti (@cor:catz-finite-subgroups) e per un sottogruppo $\mathbb{Z}^n$ lo spazio contiene uno spazio piatto $E^n$ (@cor:catz-flat-planes). Se $G$ agisce geometricamente su $X$ e $H$ su $Y$, allora $G \times H$ agisce geometricamente su $X \times Y$. Quindi anche $G \times H$ è un gruppo CAT(0), e lo è ogni sottogruppo di indice finito in $G$.

La proprietà non è un invariante di quasi-isometria. Il gruppo fondamentale del fibrato tangente unitario di una superficie chiusa di genere $g \geq 2$ è quasi-isometrico a $\pi_1(M_g) \times \mathbb{Z}$, che è un gruppo CAT(0). Ma non è un gruppo CAT(0) [@bridsonhaefliger1999, Sezione III.$\Gamma$.4]. Ogni gruppo iperbolico è un gruppo CAT(0)? Questa domanda è rimasta aperta a lungo. Un preprint di OpenAI di settembre 2026 afferma che la risposta è no [@openai2026f]. Non è ancora stato sottoposto a revisione, e noi non abbiamo controllato la dimostrazione.

## Ostacoli

::: corollary cor:catz-undistorted (Gli elementi di ordine infinito non sono distorti)
Sia $G$ un gruppo CAT(0) con un insieme finito di generatori $S$, e sia $g \in G$ di ordine infinito. Allora esiste $\epsilon > 0$ tale che
$$ |g^n|_S \geq \epsilon |n| \qquad \text{per ogni } n \in \mathbb{Z} . $$
:::

::: proof
$G$ agisca geometricamente sullo spazio CAT(0) $X$, sia $x \in X$ e sia $\lambda$ il massimo dei numeri $d(x, sx)$ per $s \in S$. Se $h = s_1 \cdots s_k$ con $s_i \in S^{\pm1}$, allora i punti $x, s_1x, s_1s_2x, \dots, hx$ hanno distanze consecutive al più $\lambda$, quindi $d(x, hx) \leq \lambda|h|_S$. Con la @prop:catz-axis ottieni $\lambda|g^n|_S \geq d(x, g^nx) \geq \ell(g^n) = |n|\,\ell(g)$. Qui $\ell(g) > 0$ per la @prop:catz-geometric, quindi anche $\lambda > 0$. Poni $\epsilon = \frac{\ell(g)}{\lambda}$.
:::

::: proposition prop:catz-not-groups (Due gruppi che non entrano)
Né il gruppo di Heisenberg $H$ né $BS(1, 2)$ sono isomorfi a un sottogruppo di un gruppo CAT(0).
:::

::: proof
Sia $G$ un gruppo CAT(0) con un insieme finito di generatori $S$.

*Il gruppo di Heisenberg.* Supponi che $H \subseteq G$. Sia $C$ la lunghezza massima delle parole in $G$ dei generatori $x, y$ di $H$. L'elemento centrale $z = [x, y]$ ha ordine infinito, e $z^{n^2}$ è un prodotto di al più $4n$ fattori $x^{\pm1}, y^{\pm1}$ (@prop:wmet-heisenberg-centre). Quindi $|z^{n^2}|_S \leq 4Cn$. Per il @cor:catz-undistorted è almeno $\epsilon n^2$. Questo è falso per $n > \frac{4C}{\epsilon}$.

*Il gruppo $BS(1, 2)$.* Supponi che $a, t \in G$ soddisfino $tat^{-1} = a^2$. Per l'@eq:catz-conjugate e la @prop:catz-axis si ha $\ell(a) = \ell(tat^{-1}) = \ell(a^2) = 2\ell(a)$. Quindi $\ell(a) = 0$ e $a$ ha ordine finito per la @prop:catz-geometric. Ma in $BS(1, 2)$ l'elemento $a$ ha ordine infinito (@prop:wmet-bs-normal).
:::

Il secondo ragionamento funziona per ogni relazione $ta^pt^{-1} = a^q$ con $|p| \neq |q|$. Per il @cor:catz-undistorted un gruppo CAT(0) non ha sottogruppi ciclici distorti (@def:wmet-distortion).

I piani piatti danno un altro ostacolo, che non ha bisogno della distorsione.

::: example ex:catz-gersten (Automorfismi di gruppi liberi)
Sia $F$ libero su $a, b, c$. Sia $\varphi$ l'automorfismo con $\varphi(a) = a$, $\varphi(b) = ba$ e $\varphi(c) = ca^2$ e sia $\Gamma = F \rtimes \mathbb{Z}$, dove il generatore $t$ di $\mathbb{Z}$ agisce con $\varphi$. Da $tbt^{-1} = ba$ e $tct^{-1} = ca^2$ si ottiene
$$ b^{-1}tb = at , \qquad c^{-1}tc = a^2t . $$
Supponi che $\Gamma$ sia un sottogruppo di un gruppo CAT(0). Allora il @thm:catz-flat-torus si applica a $\langle a, t \rangle \cong \mathbb{Z}^2$. Sia $u = \tau(t)$ e $v = \tau(a) \neq 0$ il vettore di traslazione in $\mathbb{R}^2$. Gli elementi $t, at, a^2t$ sono coniugati, quindi i tre vettori $u$, $u + v$, $u + 2v$ hanno la stessa lunghezza. Ma una retta e una circonferenza hanno al più due punti in comune. Quindi $\Gamma$ non è un sottogruppo di un gruppo CAT(0).

Le coniugazioni per elementi di $F$ e le potenze di $\varphi$ generano una copia di $\Gamma$ in $\operatorname{Aut}(F_3)$: nessuna potenza $\varphi^k$ con $k \neq 0$ è una coniugazione, poiché fissa $a$ e manda $b$ in $ba^k$. Per $n \geq 3$ il gruppo $\operatorname{Aut}(F_n)$ contiene $\operatorname{Aut}(F_3)$, quindi non è un gruppo CAT(0). Questo è un teorema di Gersten [@gersten1994].
:::

## Una tabella

| Gruppo | Gruppo CAT(0)? | Motivo |
|---|---|---|
| gruppi finiti | sì | un punto |
| $\mathbb{Z}^n$ | sì | $E^n$ |
| gruppi liberi $F_n$, $n \geq 1$ | sì | l'albero del grafo di Cayley |
| $\pi_1(M_g)$, $g \geq 2$ | sì | $\mathbb{H}^2$ (@thm:qiso-octagon) |
| $F_2 \times F_2$ | sì | un prodotto di due alberi (@exr:catz-two-trees) |
| gruppo delle trecce $B_3$ | sì | un albero per una retta (@exr:catz-braids) |
| gruppi delle trecce $B_n$, $n \leq 7$ | sì | [@haettelkielakschwer2016; @jeong2023] |
| $H$, $BS(1, 2)$ | no | per la @prop:catz-not-groups |
| $SL(n, \mathbb{Z})$, $n \geq 3$ | no | contiene $H$ |
| $\operatorname{Aut}(F_2)$ | sì | [@piggottruanewalsh2010] |
| $\operatorname{Aut}(F_n)$, $n \geq 3$ | no | l'@ex:catz-gersten |
| gruppo delle classi di applicazioni di una superficie chiusa di genere $g \geq 3$ | no | [@kapovichleeb1996; @bridsonhaefliger1999, Theorem II.7.26] |

::: check chk:catz-groups
1. Sia $G$ un gruppo CAT(0) e $g \in G$ di ordine infinito. L'elemento $g$ può essere coniugato a $g^{-1}$? E a $g^3$?
2. Perché il gruppo $\Gamma$ dell'@ex:catz-gersten non è iperbolico?
:::
