---
title: Esercizi
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/exercises.md
source_hash: "f6b0e24d"
translator: agent
reviewed_by: ""
---

::: exercise exr:hori-ball {level=1}
Sia $B$ la palla unitaria aperta di $\mathbb{R}^n$ con la metrica di $\mathbb{R}^n$. $B$ è completa? Mostra con un esempio per ognuno come falliscono le condizioni (b), (c) e (d) del @thm:hori-hopf-rinow.
:::

::: exercise exr:hori-closed-subset {level=1}
Sia $N \subset \mathbb{R}^2$ il grafico di $y = \sin(1/x)$, $x > 0$, con la metrica indotta. Dimostra che $N$ è completa e che non è chiusa in $\mathbb{R}^2$.
:::

::: exercise exr:hori-lattice {level=1}
Sia $\Lambda \subset \mathbb{R}^2$ il reticolo dei vettori $(1, 0)$ e $(\frac12, 1)$. Trova le lunghezze dei lacci minimi di $\mathbb{R}^2/\Lambda$ nelle classi di questi due vettori e della loro somma. Qual è la lunghezza minima di un laccio che non sta nella classe banale?
:::

::: exercise exr:hori-two-planes {level=1}
Trova infinite metriche complete su $\mathbb{R}^2$ a due a due non isometriche.
:::

::: exercise exr:hori-bounded-distance {level=2}
Dimostra che una varietà connessa completa è compatta esattamente quando la sua distanza è limitata.
:::

::: exercise exr:hori-divergent {level=2}
Dimostra la @prop:hori-divergent.
:::

::: exercise exr:hori-product {level=2}
Dimostra che il prodotto di due varietà riemanniane non vuote è completo esattamente quando tutti e due i fattori lo sono.
:::

::: exercise exr:hori-larger {level=2}
Siano $g$ e $g'$ due metriche su $M$ con $g(v, v) \ge g'(v, v)$ per ogni $v \in TM$. Dimostra: se $g'$ è completa, allora $g$ è completa.
:::

::: exercise exr:hori-killing {level=2}
Sia $X$ un campo di Killing su una varietà completa $M$. Dimostra che $|X|$ è costante lungo ogni curva integrale e che il flusso di $X$ è definito per tutti i tempi.
:::

::: exercise exr:hori-isotropic {level=3}
Sia $M$ una varietà riemanniana isotropa connessa (@def:rmet-homogeneous). Dimostra che $M$ è completa e poi che è omogenea. (Un'isometria può invertire una geodetica in un suo punto.)
:::

::: exercise exr:hori-no-conjugate {level=3}
Sia $M$ completa e semplicemente connessa. Sia $p \in M$ un punto che non ha punti coniugati lungo alcuna geodetica da $p$ (@def:jac-conjugate). Dimostra che $\exp_p \colon T_pM \to M$ è un diffeomorfismo e che ogni geodetica di velocità unitaria da $p$ è una semiretta. (Usa il @thm:jac-conjugate-critical e la metrica $\exp_p^* g$ su $T_pM$.)
:::

::: exercise exr:hori-line {level=3}
Sia $M$ completa e connessa, e sia $K \subset M$ compatta. Supponi che $M \setminus K$ abbia due componenti diverse $U$ e $V$ non limitate. Dimostra che $M$ contiene una retta.
:::

::: exercise exr:hori-deck {level=3}
Sia $M$ una varietà riemanniana compatta e connessa, $\pi \colon \tilde{M} \to M$ il suo rivestimento universale con la metrica che rende $\pi$ un'isometria locale, e $\tau \ne 1$ una trasformazione di rivestimento.

1. Dimostra che la funzione $z \mapsto d(z, \tau(z))$ su $\tilde{M}$ ha un valore minimo $\ell$, e che $\ell > 0$.
2. Sia $z$ un punto in cui il valore è $\ell$, e sia $\gamma$ una geodetica minima di velocità unitaria con $\gamma(0) = z$ e $\gamma(\ell) = \tau(z)$. Dimostra che $\tau(\gamma(t)) = \gamma(t + \ell)$ per ogni $t$.
:::

::: exercise exr:hori-unit-balls {level=3}
Esiste una varietà riemanniana connessa non completa in cui ogni palla chiusa di raggio $1$ sia compatta?
:::

::: exercise exr:hori-every-metric {level=4 source=nomizuozeki1961}
(Nomizu e Ozeki [@nomizuozeki1961].) Sia $M$ una varietà connessa. Dimostra che le seguenti condizioni sono equivalenti: (i) $M$ è compatta; (ii) ogni metrica riemanniana su $M$ è completa; (iii) ogni metrica riemanniana su $M$ ha distanza limitata.
:::

::: exercise exr:hori-ambrose {level=4 source=ambrose1956}
1. Sia $D \subset \mathbb{R}^2$ il disco aperto di raggio $1$ attorno a $0$, e sia $F \colon D \to \mathbb{R}^2/\mathbb{Z}^2$ la proiezione. Dimostra che $F$ è un'isometria locale e suriettiva. Quanti punti stanno sopra le immagini di $(0, 0)$ e $(\frac12, \frac12)$? $F$ è un rivestimento?
2. Sia $M$ completa e non vuota, $N$ connessa, e $\dim M = \dim N$. Sia $F \colon M \to N$ un'applicazione liscia con $|dF v| \ge |v|$ per ogni $v \in TM$. Dimostra che $N$ è completa e che $F$ è un rivestimento su $N$.
:::

::: exercise exr:hori-bump {level=2 compute=true}
Prendi il toro con una gobba dell'@ex:hori-bump. Il pacchetto ha la sua metrica come `Bump(0.5)`.

1. Calcola i lacci minimi delle classi $(1, 0)$, $(0, 1)$ e $(1, 1)$ con `Shortest`, con $m = 6$ punti di partenza e $n = 12$ punti.
2. Quali altre classi hanno la stessa lunghezza minima di $(1, 1)$, per le simmetrie di $g$?
3. Dimostra senza un programma che per una gobba di altezza $H$ qualsiasi la lunghezza minima della classe $(1, 1)$ è al più $2$.
:::

::: exercise exr:hori-lean {level=2 lean=true}
Sia $X$ uno spazio metrico in cui ogni palla chiusa è compatta. Dimostra in Lean che ogni insieme chiuso e limitato è compatto e che $X$ è completo.

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  sorry
```
:::
