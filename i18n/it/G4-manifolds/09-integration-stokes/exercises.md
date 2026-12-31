---
title: Esercizi
source: content/G4-manifolds/09-integration-stokes/exercises.md
source_hash: "afd6fcb4"
translator: agent
reviewed_by: ""
---

::: exercise exr:stk-circle-xdy {level=1}
Calcola $\int_{S^1} x \, dy$ per la circonferenza unitaria in senso antiorario in tre modi: con la carta $c(t) = (\cos t, \sin t)$, con la carta $t \mapsto (\cos 2t, \sin 2t)$ su $(0, \pi)$, e con la @prop:stk-green.
:::

::: exercise exr:stk-annulus {level=1}
Sia $A = \{1 \le |x| \le 2\}$ in $\mathbb{R}^2$ con l'orientamento standard.

1. Trova la tangente unitaria positivo di $\partial A$ in $(2, 0)$ e in $(1, 0)$, con la @def:stk-boundary-orientation.
2. Verifica il @thm:stk-stokes per $\omega = x \, dy$ su $A$.
:::

::: exercise exr:stk-rp1 {level=1}
Dimostra che $\mathbb{R}P^1$ è orientabile in due modi: con la @prop:stk-projective, e con il diffeomorfismo $\mathbb{R}P^1 \to S^1$ dato da $[\cos t, \sin t] \mapsto (\cos 2t, \sin 2t)$.
:::

::: exercise exr:stk-preserving {level=1}
Decidi quali di queste applicazioni conservano l'orientamento: l'applicazione antipodale di $S^1$; la riflessione $(x, y, z) \mapsto (x, y, -z)$ di $S^2$ con l'orientamento esterno; l'applicazione $(\theta, \varphi) \mapsto (\varphi, \theta)$ di $T^2$; l'applicazione $(\theta, \varphi) \mapsto (\theta + \varphi, \varphi)$ di $T^2$.
:::

::: exercise exr:stk-rp2-mobius {level=2}
Dai una seconda dimostrazione del fatto che $\mathbb{R}P^2$ non è orientabile.

1. Sia $C = \{[x, y, z] : z^2 \ge 1/2\}$ in $\mathbb{R}P^2$, l'immagine di due calotte polari di $S^2$. Dimostra che $\mathbb{R}P^2 \setminus C$ è l'immagine della fascia $|z| < 1/\sqrt{2}$ di $S^2$, con i punti antipodali identificati.
2. Dimostra che questo insieme aperto è diffeomorfo al nastro di Möbius aperto $E_1$ dell'@ex:vbd-mobius-band.
3. Concludi con la @prop:stk-mobius.
:::

::: exercise exr:stk-sphere-radius {level=2}
Sia $S_r$ la sfera di raggio $r$ in $\mathbb{R}^3$ con l'orientamento esterno.

1. Dimostra che $\frac{1}{r}\Phi = \frac{1}{r}(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$ ristretta a $S_r$ è la sua forma d'area.
2. Calcola l'area di $S_r$ dalla parte 1 con la @prop:stk-gauss, e poi di nuovo nella carta sferica.
3. Calcola $\int_{S_r} \Phi / r^3$ e spiega perché non dipende da $r$ per il @thm:stk-stokes sulla regione $r_1 \le |x| \le r_2$.
:::

::: exercise exr:stk-torus-angles {level=2}
Sul toro della @prop:stk-torus-area, le forme angolari $du$ e $dv$ sono $1$-forme chiuse.

1. Dimostra che $\int_{T} du \wedge dv = 4\pi^2$ per l'orientamento esterno, con il @lem:stk-null-sets.
2. Esprimi la forma d'area $\mu$ come $f \, du \wedge dv$, e calcola $\int_T z^2 \mu$.
3. Dimostra che $du \wedge dv$ non è esatta.
:::

::: exercise exr:stk-green-area {level=2}
Per la @prop:stk-green, l'area di un dominio compatto $D$ con bordo liscio è $\frac{1}{2} \int_{\partial D} (x \, dy - y \, dx)$.

1. Trova l'area dell'ellisse $x^2/a^2 + y^2/b^2 \le 1$.
2. Trova l'area dentro la cardioide $r = 1 + \cos t$, il cui bordo è liscio tranne che nell'origine. Spiega perché la formula vale comunque.
:::

::: exercise exr:stk-s3-volume {level=2}
L'applicazione $\psi(\eta, a, b) = (\cos\eta \cos a, \cos\eta \sin a, \sin\eta \cos b, \sin\eta \sin b)$ su $(0, \pi/2) \times (0, 2\pi)^2$ è una carta di $S^3$ che tralascia un insieme di misura nulla.

1. Dimostra che $\psi_\eta$, $\psi_a$ e $\psi_b$ sono ortogonali, e calcola $\sqrt{\det g}$ per la metrica indotta.
2. Dimostra che $\operatorname{Vol}(S^3) = 2\pi^2$.
:::

::: exercise exr:stk-green-sphere {level=2}
Sulla sfera unitaria sia $z$ l'altezza, con $\Delta z = -2z$ (@ex:stk-cap).

1. Calcola $\int_{S^2} z^2 \, dA$ nella carta sferica.
2. Usa la @prop:stk-green-identities per trovare $\int_{S^2} |\operatorname{grad} z|^2 \, dA$, e verifica con la lunghezza $\sqrt{1 - z^2}$ di $\operatorname{grad} z$.
:::

::: exercise exr:stk-square-corners {level=3}
Il quadrato $Q = [0, 1]^2$ è una varietà con angoli. Sia $\omega = P \, dx + R \, dy$ una $1$-forma liscia vicino a $Q$.

1. Scrivi $\partial Q$ come le quattro facce, ognuna con l'orientamento della @def:stk-boundary-orientation nei suoi punti interni.
2. Dimostra $\int_Q d\omega = \int_{\partial Q} \omega$ con il teorema di Fubini e il teorema fondamentale del calcolo integrale, come nella parte 1 della dimostrazione del @thm:stk-stokes.
3. Estendi la dimostrazione al cubo $[0, 1]^n$.
:::

::: exercise exr:stk-lie-orientable {level=3}
Sia $G$ un gruppo di Lie di dimensione $n$, e siano $E_1, \dots, E_n$ campi vettoriali lisci con $E_i(gh) = d(L_g)_h E_i(h)$ per le traslazioni a sinistra $L_g$, che formano una base nell'identità.

1. Dimostra che $E_1(g), \dots, E_n(g)$ è una base di $T_gG$ per ogni $g$.
2. Usa il riferimento duale per costruire una forma di volume, e concludi che $G$ è orientabile.
3. Deduci di nuovo che $SO(3)$ è orientabile, e confronta con il @thm:smf-so3.
:::

::: exercise exr:stk-klein-cover {level=3}
Sia $K$ la bottiglia di Klein, il quoziente di $\mathbb{R}^2$ per il gruppo generato da $a(t, v) = (t + 2\pi, -v)$ e $b(t, v) = (t, v + 2\pi)$.

1. Dimostra che le applicazioni del gruppo con $\det = 1$ formano un sottogruppo di indice $2$, generato da $a^2$ e $b$.
2. Dimostra che il quoziente di $\mathbb{R}^2$ per questo sottogruppo è un toro, e che è il rivestimento doppio degli orientamenti di $K$ (@def:stk-orientation-cover).
3. Il rivestimento doppio degli orientamenti di una varietà connessa non orientabile è sempre connesso? Dimostra la tua risposta.
:::

::: exercise exr:stk-outward-normal {level=3}
Dai una seconda dimostrazione del @thm:stk-compact-hypersurface per $M$ connessa a partire dal @thm:stk-jordan-brouwer, senza la parte 3 del @lem:stk-crossing. Supponi il teorema di separazione, e sia $N(p)$ la normale unitaria in $p$ tale che $p + tN(p)$ sta nella componente non limitata per $t > 0$ sufficientemente piccolo.

1. Dimostra che $N$ è ben definita.
2. Dimostra che $N$ è continua, con i cilindri della dimostrazione del @lem:stk-crossing.
3. Spiega perché questa dimostrazione è circolare in questo capitolo, e quale parte del ragionamento potrebbe spezzare il cerchio.
:::

::: exercise exr:stk-katz1979 {level=4 source=katz1979}
Katz ripercorre la storia del teorema di Stokes da Green e Ostrogradsky a Cartan [@katz1979].

1. Stokes propose il teorema come domanda 8 dell'esame per lo Smith's Prize del febbraio 1854 [@stokes1905]. Scrivi l'enunciato della domanda nel linguaggio della @prop:stk-classical-stokes.
2. Il teorema apparve per la prima volta in una lettera di Thomson a Stokes nel 1850. Quali ipotesi sulla superficie e sul suo bordo le formulazioni classiche lasciavano implicite, e quali di esse il @thm:stk-stokes rende esplicite?
3. Ostrogradsky presentò il teorema della divergenza a Parigi nel 1826 e 1827, e lo pubblicò nel 1831 in un articolo sul flusso di calore [@ostrogradsky1831]. Scrivi la sua formula nel dizionario del @lem:stk-dictionary.
:::

::: exercise exr:stk-samelson1969 {level=4 source=samelson1969}
La nota di Samelson dimostra che ogni ipersuperficie di $\mathbb{R}^n$ che è un insieme chiuso è orientabile [@samelson1969]. Il capitolo dimostra il caso compatto con la sua idea.

1. Quale passo della dimostrazione del @thm:stk-compact-hypersurface usa la compattezza? Per un'ipersuperficie che è un insieme chiuso di $\mathbb{R}^n$ ma non compatta, mostra come una funzione continua positiva $s_0(p)$ possa sostituire la costante $s_0$ in quel passo.
2. Dimostra che il nastro di Möbius aperto di N2, che è un'ipersuperficie di $\mathbb{R}^3$, non è un insieme chiuso di $\mathbb{R}^3$.
3. Dimostra che nessun insieme chiuso di $\mathbb{R}^3$ è diffeomorfo a $\mathbb{R}P^2$ ed è una sottovarietà regolare.
:::

::: exercise exr:stk-compute {level=2 compute=true}
Il pacchetto `examples/G4/integrate` integra forme in carte (@alg:stk-integrate, @alg:stk-stokes-check).

1. Usa `SphereIntegral` per calcolare $\int_{S^2} \Phi_{\mathbf{F}}$ con $\mathbf{F} = (x^3, 0, 0)$, e confronta con la @prop:stk-gauss.
2. Usa `HemisphereStokes` sull'emisfero superiore con $20$ campi casuali da `RandomField`, e riporta la massima differenza tra i due membri.
3. Usa `PuncturedTorusStokes` sul toro con $R = 2$, $r = 3/4$ e un disco di raggio $1$ rimosso dalla carta angolare. Spiega il segno dell'integrale sul bordo.
4. Usa `SO3Volume` per verificare $\operatorname{Vol}(SO(3)) = 16\sqrt{2}\pi^2$ dell'@ex:stk-so3-volume, e riporta come l'errore diminuisce al crescere del numero di nodi.
:::

::: exercise exr:stk-lean {level=2 lean=true}
In dimensione $1$, il teorema di Stokes è il teorema fondamentale del calcolo integrale. In Mathlib è `intervalIntegral.integral_eq_sub_of_hasDerivAt`. Dimostra l'enunciato seguente con esso.

```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  sorry
```
:::

::: lean exr:stk-lean
:::
