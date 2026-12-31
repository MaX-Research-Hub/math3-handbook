---
title: Esercizi
source: content/G8-riemannian-geometry/05-jacobi-fields/exercises.md
source_hash: "b2c22979"
translator: agent
reviewed_by: ""
---

::: exercise exr:jac-euclidean {level=1}
Trova tutti i campi di Jacobi lungo una retta di $\mathbb{R}^n$ e una famiglia di rette per ognuno.
:::

::: exercise exr:jac-equator {level=1}
Trova il primo punto coniugato lungo l'equatore dello sferoide con semiassi $1, 1, 2$. Per quali valori di $c$ compare dopo mezzo giro sullo sferoide $1, 1, c$?
:::

::: exercise exr:jac-tangential {level=1}
Dimostra che $f(t)\gamma'(t)$ è un campo di Jacobi esattamente quando $f$ è lineare. Quali di questi campi si annullano in due punti?
:::

::: exercise exr:jac-product-conjugate {level=1}
Trova tutti i punti coniugati lungo le geodetiche di velocità unitaria di $S^2 \times \mathbb{R}$, con le loro molteplicità.
:::

::: exercise exr:jac-wronskian {level=2}
Dimostra il @lem:jac-wronskian. Che cosa afferma se $J$ e $V$ si annullano nello stesso punto?
:::

::: exercise exr:jac-two-zeros {level=2}
Dimostra che un campo di Jacobi che si annulla in due punti di $\gamma$ è ortogonale a $\gamma'$ in ogni punto.
:::

::: exercise exr:jac-sphere-determinant {level=2}
Calcola il determinante di $d(\exp_p)_v$ su $S^n$ in basi ortonormali. Dov'è $0$?
:::

::: exercise exr:jac-conjugate-symmetric {level=2}
Sia $q$ coniugato a $p$ lungo $\gamma$. Dimostra che $p$ è coniugato a $q$ lungo la geodetica inversa, con la stessa molteplicità.
:::

::: exercise exr:jac-revolution {level=2}
Sia $\gamma$ una geodetica di velocità unitaria della metrica $dr^2 + f(r)^2 d\theta^2$, con l'angolo $\psi$ da $\partial_r$ a $\gamma'$.

1. Scomponi il campo di Jacobi $\partial_\theta$ lungo $\gamma$ nelle sue parti lungo $\gamma'$ e ortogonale a $\gamma'$.
2. Sia $r'(t_1) = r'(t_2) = 0$ con $t_1 < t_2$ e supponi che $\gamma$ non sia una circonferenza $r = \text{cost}$. Dimostra che $\gamma(t_1)$ e $\gamma(t_2)$ sono coniugati.
:::

::: exercise exr:jac-boundary-values {level=3}
Sia $\gamma \colon [0, b] \to M$ una geodetica i cui estremi non sono coniugati. Dimostra che per $u \in T_{\gamma(0)}M$ e $w \in T_{\gamma(b)}M$ esiste esattamente un campo di Jacobi con $J(0) = u$ e $J(b) = w$. Che cosa non funziona su una circonferenza massima con $b = \pi$?
:::

::: exercise exr:jac-cpn-ball {level=3}
Dimostra che una palla di raggio $r \le \frac{\pi}{2}$ in $\mathbb{C}P^n$ ha volume $\frac{\pi^n}{n!} \sin^{2n} r$. Confronta con l'@ex:rmet-cpn-volume per $r = \frac{\pi}{2}$.
:::

::: exercise exr:jac-linear-growth {level=3}
Trova una superficie con $K \le 0$ che non è piatta in nessun punto di una geodetica $\gamma$, ma sulla quale tutti i campi di Jacobi lungo $\gamma$ con $J(0) = 0$ soddisfano $|J(t)| = t \, |J'(0)|$. (Prova con $dx^2 + f(x)^2 dy^2$.)
:::

::: exercise exr:jac-biinvariant {level=3}
Sia $G$ un gruppo di Lie compatto con una metrica biinvariante, e $\gamma(t) = \exp(tX)$ con un campo invariante a sinistra $X$ di lunghezza $1$.

1. Dimostra che $R_\gamma = -\frac{1}{4} (\operatorname{ad} X)^2$ in un riferimento invariante a sinistra, e che questa matrice è costante anche in un riferimento parallelo.
2. Trova i punti coniugati di $e$ lungo $\gamma$ dagli autovalori di $\operatorname{ad} X$. Quali molteplicità possono verificarsi?
3. Verifica il risultato su $S^3$.
:::

::: exercise exr:jac-hypersurface-focal {level=3}
Sia $S \subset \mathbb{R}^n$ un'ipersuperficie con normale unitaria $\nu$ in $p$, e sia $\kappa$ il massimo autovalore di $S_\nu$.

1. Dimostra che il primo punto focale su $p + t\nu$, $t > 0$, sta in $t = \frac{1}{\kappa}$ se $\kappa > 0$, e che non ce ne sono se $\kappa \le 0$.
2. Sia $\kappa > 0$ e $q = p + t\nu$ con $t > 0$. Dimostra che $p$ è un minimo locale stretto della distanza da $q$ su $S$ per $t < \frac{1}{\kappa}$, e non è un minimo locale per $t > \frac{1}{\kappa}$.
:::

::: exercise exr:jac-four-cusps {level=4 source=itohkiyohara2004}
Sia $E$ un ellissoide con tre semiassi diversi e $p \in E$ un punto che non è ombelico. Allora il luogo coniugato di $p$ ha esattamente quattro cuspidi [@itohkiyohara2004]. Qui $\rho(\alpha)$ è la lunghezza dell'@eq:jac-envelope.

1. Sia $p$ l'estremo di un asse. Usa le riflessioni di $E$ per trovare quattro direzioni con $\rho' = 0$.
2. Conta le cuspidi con il programma per tre assi e per altri cinque punti di ellissoidi.
3. Che cosa succede a $\rho$ quando $p$ tende a un punto ombelico?
:::

::: exercise exr:jac-analytic {level=4 source=ambrose1956}
Siano $M$ e $M'$ varietà riemanniane analitiche reali connesse della stessa dimensione, sulle quali tutte le geodetiche sono definite per tutti i tempi. Sia $\varphi$ un'isometria da un aperto connesso $U \subseteq M$ a un aperto di $M'$. Puoi usare il fatto che l'$\exp$ di una metrica analitica è analitica.

1. Sia $M$ semplicemente connessa. Dimostra che $\varphi$ si estende a un'isometria locale $\Phi \colon M \to M'$. (Prosegui lungo una curva, con le applicazioni dell'@eq:jac-cartan-map su palle di raggio fissato.)
2. Sia semplicemente connessa anche $M'$. Dimostra che $\Phi$ è un'isometria. È vero senza la condizione su $M'$?
3. Dimostra che la parte 1 è falsa per metriche lisce. Che cosa suppone Ambrose al posto dell'analiticità [@ambrose1956]?
:::

::: exercise exr:jac-hundred {level=2 compute=true}
Sull'ellissoide con semiassi $1$, $1.2$ e $1.5$ scegli $100$ punti e una direzione in ognuno. Calcola la lunghezza fino al primo punto coniugato con `First`. Riporta la lunghezza minima, massima e media, e confrontale con $\pi/\sqrt{K}$ per i valori estremi di $K$.
:::

::: exercise exr:jac-lean {level=2 lean=true}
Dimostra in Lean che la derivata di $f'g - fg'$ è $0$ se $f'' = -kf$ e $g'' = -kg$. Questo è il @lem:jac-wronskian su una superficie.

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t := by
  sorry
```
:::
