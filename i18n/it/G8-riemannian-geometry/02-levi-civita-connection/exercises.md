---
title: Esercizi
source: content/G8-riemannian-geometry/02-levi-civita-connection/exercises.md
source_hash: "716b0852"
translator: agent
reviewed_by: ""
---

::: exercise exr:lcc-half-space {level=1}
Calcola i simboli di Christoffel di $g = (dx^2 + dy^2 + dz^2)/z^2$ per $z > 0$ usando l'@eq:lcc-christoffel.
:::

::: exercise exr:lcc-meridian {level=1}
Sulla sfera unitaria, porta un vettore dal polo nord lungo un meridiano fino all'equatore. Poi portalo lungo l'equatore di un angolo $\alpha$, e su un altro meridiano fino al polo. Di quanto angolo si è ruotato?
:::

::: exercise exr:lcc-radial-divergence {level=1}
Calcola $\operatorname{div}(r \, \partial_r)$ per le metriche $dr^2 + f(r)^2 d\theta^2$ con $f = r$, $f = \sin r$ e $f = \sinh r$. Valuta i risultati in $r = 0.8$.
:::

::: exercise exr:lcc-three-operators {level=1}
Sia $D$ la connessione banale su $T\mathbb{R}^2$. Quali tra gli operatori $D_X Y + \langle X, Y \rangle \partial_x$, $D_X Y + X$ e $D_X Y + |X| Y$ sono connessioni?
:::

::: exercise exr:lcc-prove-metric {level=2}
Dimostra la @prop:lcc-metric.
:::

::: exercise exr:lcc-stereographic-frame {level=2}
Nelle coordinate stereografiche la metrica rotonda è $4(dx^2 + dy^2)/(1 + x^2 + y^2)^2$.

1. Trova $\omega^2_1$ per il riferimento con $\theta^1 = 2 \, dx/(1 + x^2 + y^2)$ e $\theta^2 = 2 \, dy/(1 + x^2 + y^2)$, e calcola $d\omega^2_1$.
2. Dimostra che $d\omega^2_1 = -\theta^1 \wedge \theta^2$ per ogni riferimento ortonormale della sfera. Concludi che $S^2$ non ha un riferimento ortonormale su tutta la sfera.
:::

::: exercise exr:lcc-critical-hessian {level=2}
Sia $p$ un punto critico di $f$.

1. Dimostra che $\operatorname{Hess} f$ in $p$ è la stessa forma bilineare per tutte le metriche riemanniane su $M$.
2. Dai una funzione su $\mathbb{R}$ e due metriche le cui hessiane in un punto non critico hanno segni diversi.
:::

::: exercise exr:lcc-product {level=2}
Sia $M \times N$ munito della metrica prodotto. Esprimi la sua connessione di Levi-Civita per i campi sollevati da $M$ o da $N$. Dimostra che $R(X, Y) = 0$ se $X$ è sollevato da $M$ e $Y$ da $N$.
:::

::: exercise exr:lcc-conformal {level=2}
1. Dimostra l'@eq:lcc-conformal.
2. Per quali funzioni $u$ le metriche $g$ ed $e^{2u} g$ hanno la stessa connessione, se $M$ è connessa?
:::

::: exercise exr:lcc-same-curves {level=3}
Siano $\nabla$ e $\nabla'$ due connessioni su $TM$ con la stessa torsione. Supponi che una curva $c$ soddisfi $D_t c' = 0$ rispetto a $\nabla$ esattamente quando lo soddisfa rispetto a $\nabla'$. Dimostra che $\nabla = \nabla'$.
:::

::: exercise exr:lcc-parallel-sections {level=3}
Sia $\nabla$ una connessione su un fibrato $E$ di rango $r$ su una varietà $M$ connessa, e sia $\mathcal{P}$ lo spazio delle sezioni parallele su $M$.

1. Dimostra che $\dim \mathcal{P} \le r$.
2. Sia $M$ semplicemente connessa. Dimostra che $\dim \mathcal{P} = r$ esattamente quando $\nabla$ è piatta.
3. Dai un esempio di fibrato piatto con $r = 1$ e $\mathcal{P} = 0$.
:::

::: exercise exr:lcc-line-bundle {level=3}
Sia $L$ un fibrato in rette complesso con una metrica su una varietà $M$ semplicemente connessa.

1. Dimostra che $L$ è banale se ha una connessione metrica piatta.
2. Sia $\nabla$ una connessione metrica su $L$ la cui curvatura è $d\alpha$ per una $1$-forma $\alpha$ su $M$. Dimostra che $L$ è banale.
:::

::: exercise exr:lcc-small-square {level=3}
Siano $X = \partial_1$ e $Y = \partial_2$ i campi coordinati. Parti da $p$ e muoviti lungo $X$ per il tempo $s$, lungo $Y$ per il tempo $t$, e ritorna lungo gli altri due lati del quadrato. Dimostra che il trasporto parallelo lungo il quadrato è $1 - st \, R(X, Y)$ a meno di termini del terzo ordine. E nel verso opposto?

Suggerimento: prendi un riferimento che sia parallelo lungo il primo lato e lungo tutte le rette nella direzione $Y$.
:::

::: exercise exr:lcc-lie-group {level=3}
Sia $G$ un gruppo di Lie con una metrica biinvariante. Per una costante $c$, sia $\nabla^c$ la connessione definita da $\nabla^c_X Y = c[X, Y]$ per i campi invarianti a sinistra.

1. Dimostra che $\nabla^c$ è una connessione metrica, e calcola la sua torsione.
2. Calcola la curvatura. Per quali valori di $c$ la connessione $\nabla^c$ è piatta per ogni $G$?
3. Trova un riferimento parallelo su $G$ per ognuno di questi valori di $c$.
:::

::: exercise exr:lcc-ambrose-singer {level=4 source=kobayashinomizu1963}
Il teorema di Ambrose e Singer [@kobayashinomizu1963, Capitolo 2, Sezione 8]. Sia $M$ semplicemente connessa e sia $\mathfrak{h}_p$ lo spazio generato da tutte le applicazioni $P_c^{-1} R(u, v) P_c$ per le curve $c$ uscenti da $p$. Per una curva chiusa liscia $c$ in $p$ si può usare un'applicazione liscia $F \colon [0, 1]^2 \to M$ che è $c$ sul lato superiore e vale $p$ sugli altri tre lati.

1. Sia $E$ un fibrato in rette complesso. Dimostra che $P_c$ o il suo inverso è $\exp \int F^* \Omega$.
2. Dimostra che $P_c \mathfrak{h}_p P_c^{-1} = \mathfrak{h}_q$ per ogni curva $c$ da $p$ a $q$, e che $\mathfrak{h}_p$ è chiuso rispetto a $[A, B] = AB - BA$.
3. Sia $H$ il gruppo di Lie connesso delle applicazioni lineari di $E_p$ con algebra di Lie $\mathfrak{h}_p$. Dimostra che $P_c \in H$ per ogni curva chiusa liscia $c$ in $p$.
4. La fonte dimostra che ogni elemento di $H$ è un $P_c$. Usa questo fatto senza dimostrazione, e trova $\operatorname{Hol}_p$ per una connessione metrica su un fibrato reale orientato di rango $2$.
:::

::: exercise exr:lcc-weyl {level=4 source=weyl1918}
Le connessioni di Weyl [@weyl1918]. Sia $\varphi$ una $1$-forma su $(M, g)$.

1. Dimostra che esiste un'unica connessione $\nabla^\varphi$ senza torsione tale che $\nabla^\varphi_X g = -2\varphi(X) \, g$. Calcola $\nabla^\varphi_X Y - \nabla_X Y$.
2. Dimostra che il trasporto parallelo per $\nabla^\varphi$ conserva gli angoli. Di quale fattore varia una lunghezza lungo una curva $c$? Viceversa, sia $\nabla'$ una connessione senza torsione il cui trasporto parallelo lungo ogni curva moltiplica $g$ per un fattore. Dimostra che $\nabla' = \nabla^\varphi$ per un unico $\varphi$.
3. Quale $1$-forma appartiene alla stessa connessione della metrica $e^{2u} g$? Dimostra che $d\varphi$ non cambia.
4. Dimostra che $d\varphi = 0$ esattamente quando $\nabla^\varphi$ è, in un intorno di ogni punto, la connessione di Levi-Civita di una metrica $e^{2u} g$.
:::

::: exercise exr:lcc-ellipsoid {level=2 compute=true}
Sull'ellissoide della @fig:lcc-transport prendi le curve chiuse $(p + 0.4 \cos t, \, 0.5 + 0.4 \sin t)$ per $p = 0.6, 0.8, \dots, 2.4$. Il pacchetto contiene `Ellipsoid`, `Circle`, `Transport`, `Angle` e `EllipsoidCurvature`.

1. Calcola l'angolo di rotazione di un vettore lungo ogni curva e confrontalo con l'integrale di $K$ sul disco.
2. Per quale delle dieci curve l'angolo è massimo? Spiega il motivo.
:::

::: exercise exr:lcc-lean {level=2 lean=true}
La differenza $A$ di due connessioni metriche senza torsione dà la forma trilineare $S(X, Y, Z) = \langle A(X, Y), Z \rangle$. È simmetrica in $X, Y$ e antisimmetrica in $Y, Z$. Dimostra in Lean che una forma di questo tipo è $0$.

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  sorry
```
:::
