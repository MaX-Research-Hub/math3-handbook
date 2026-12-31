---
title: Soluzioni
source: content/G5-algebraic-topology/02-fundamental-group/solutions.md
source_hash: "91e5da38"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fgrp-examples
1. $\omega_3(s) = e^{6\pi i s} = \omega_1(s)^3$. Il laccio $\omega_{-2}$ è in $(-1, 0)$ quando $-4\pi s$ è un multiplo dispari di $\pi$, cioè in $s = \tfrac14$ e $s = \tfrac34$: due volte.
2. No. $H(1, t) = f(1 - t)$, che è $x_0$ solo quando $f(1 - t) = x_0$. L'estremo si muove indietro lungo $f$.
3. La diagonale $s \mapsto q(s, s)$ è il laccio $(\omega_1, \omega_1)$, con $m = n = 1$.
:::

::: answer chk:fgrp-path-homotopy
1. Sì: $\mathbb{R}^2$ è convesso. L'omotopia rettilinea per $t = \tfrac12$ è $s \mapsto (\cos \pi s, 0)$, che passa per $0$ a $s = \tfrac12$. Quindi esce da $\mathbb{R}^2 \setminus \{ 0 \}$.
2. No. A $s = \tfrac12$ il cammino $(f \cdot g) \cdot h$ si trova in $g(1) = z$, mentre $f \cdot (g \cdot h)$ si trova in $f(1) = y$. Differiscono per velocità, non per classe.
3. $\psi(s) = \min(2s, 1)$. Su $[0, \tfrac12]$, $f(\psi(s)) = f(2s)$, e su $[\tfrac12, 1]$, $f(\psi(s)) = f(1) = y = c_y(2s - 1)$.
:::

::: answer chk:fgrp-group
1. Per un punto, l'unico laccio è quello costante, quindi il gruppo è banale. Il piano privato di una semiretta è stellato rispetto a $(1, 0)$. Il segmento da $(1, 0)$ a un punto $x$ del piano privato è formato dai punti $(1 - t, 0) + t x$, la cui seconda coordinata è $t x_2$. Se $x_2 \ne 0$, il segmento incontra l'asse $x$ solo in $(1, 0)$. Se $x_2 = 0$, allora $x_1 > 0$ e l'intero segmento sta sul semiasse positivo $x$. In tutti e due i casi evita la semiretta rimossa, quindi il gruppo è banale per l'@exr:fgrp-star-shaped.
2. $\beta_h[f] = [c_{x_0} \cdot f \cdot c_{x_0}] = [f]$, quindi $\beta_h$ è l'identità.
3. $X$ non è connesso per archi, quindi non è semplicemente connesso. Ma un laccio in $x_0$ ha immagine connessa, che sta nel disco contenente $x_0$. Quel disco è convesso, quindi $\pi_1(X, x_0)$ è banale in ogni punto.
:::

::: answer chk:fgrp-functor
1. $f \circ \gamma$ è il laccio costante, quindi $f_*$ è l'omomorfismo banale.
2. $i_*$ porta al gruppo banale $\pi_1(\mathbb{R}^2)$, quindi è banale. Su $\pi_1(S^1)$ non segue niente: un omomorfismo banale può partire da qualsiasi gruppo. Solo una retrazione forzerebbe $i_*$ a essere iniettivo, ma $S^1$ non è un retratto di $\mathbb{R}^2$.
3. $h(t) = e^{2\pi i t}$ è il laccio $\omega_1$. La parte 1 dà $\mathrm{id} = \beta_{\omega_1} \circ \mathrm{id}$, quindi $\beta_{\omega_1}$ è l'identità. Questo è coerente con la formula $\beta_{\omega_1}[f] = [\omega_1]^{-1} [f] [\omega_1]$, poiché $\pi_1(S^1) \cong \mathbb{Z}$ è abeliano.
:::

::: answer chk:fgrp-circle
1. $\tilde{f}(s) = 3 + s^2$. Quindi $\deg f = 4 - 3 = 1$.
2. Un sollevamento $\tilde{f}$ manda $I$ in $p^{-1}(U_+)$, unione degli intervalli aperti disgiunti $(k - \tfrac12, k + \tfrac12)$. Poiché $I$ è connesso, $\tilde{f}(I)$ sta in uno di essi. Quindi $\tilde{f}(1) - \tilde{f}(0)$ è un intero di modulo minore di $1$, cioè $0$.
3. $(1, 0) + (0, 1) - (1, 0) = (0, 1)$, la classe di $b$.
4. I passi sono $\sigma((1, 0), (0, 1)) = \tfrac{\pi}{2}$, $\sigma((0, 1), (-1, -1)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$ e $\sigma((-1, -1), (1, 0)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$. La somma è $2\pi$, quindi il grado è $1$.
5. Il vertice $(1, 0)$ sta sull'asse positivo e tutti e due i lati che ci arrivano lì toccano l'asse. Con la regola, il lato da $(0, -1)$ a $(1, 0)$ attraversa verso l'alto, poiché $-1 < 0 \le 0$, mentre il lato da $(1, 0)$ a $(0, 1)$ non attraversa. Il conteggio è $1$, il grado. Se si contassero tutti e due i lati, il conteggio sarebbe $2$; se non se ne contasse nessuno, $0$.
:::

::: answer chk:fgrp-applications
1. No. L'applicazione $x \mapsto -x$ manda la corona circolare in se stessa e lì non ha punti fissi.
2. Qui $c_1 = 0$ e $c_0 = 1$, quindi ogni $R > 1$ funziona, per esempio $R = 2$.
3. Tutti e due gli spazi forati, $\mathbb{R}^3 \setminus \{ y \} \simeq S^2$ e $\mathbb{R}^4 \setminus \{ y \} \simeq S^3$, sono semplicemente connessi. I loro gruppi coincidono, quindi la dimostrazione non produce contraddizione.
:::

::: answer chk:fgrp-link-n2
1. Per la proposizione della Sezione 2.7, $w(\boldsymbol{\gamma}, \mathbf{p})$ è il grado di $\hat{\gamma}$. Il segmento da $(\tfrac12, 0)$ a $0$ non incontra la circonferenza, quindi per il paragrafo successivo a tale proposizione i due punti danno lo stesso valore. Per $\mathbf{p} = 0$ il laccio $\hat{\gamma}$ percorre due volte la circonferenza unitaria, quindi $w = 2$. Per $\mathbf{p} = (2, 0)$ la prima coordinata di $\hat{\gamma}$ è al più $1 - 2 < 0$, quindi $\hat{\gamma}$ sta nel semipiano sinistro e il suo grado è $0$ come nella soluzione dell'@exr:fgrp-punctured-plane.
2. $f \circ \gamma = \omega_3$ ha grado $3$. Il principio dell'argomento dice che $f$ ha $3$ zeri dentro la circonferenza, contati con ordine: lo zero di ordine $3$ in $0$.
:::

## Esercizi

::: solution exr:fgrp-star-shaped
Sia $f$ un laccio in $a$. Poni $H(s, t) = (1 - t) f(s) + t a$. Il punto $H(s, t)$ sta sul segmento da $a$ a $f(s)$, quindi appartiene ad $A$. Vale $H(0, t) = H(1, t) = a$, quindi $H$ è un'omotopia di cammini da $f$ a $c_a$, e $\pi_1(A, a)$ è banale. $A$ è connesso per archi, poiché i segmenti da $a$ collegano $a$ a ogni punto. Per un altro punto $x_0$, il gruppo $\pi_1(A, x_0)$ è isomorfo a $\pi_1(A, a)$ per il @thm:fgrp-basepoint.
:::

::: solution exr:fgrp-power-degree
Il prodotto $\omega_1 \cdot \omega_1 \cdots \omega_1$, con le parentesi a destra, è un laccio di grado $n$, poiché il grado è un omomorfismo. Per il @thm:fgrp-circle, due lacci in $(1, 0)$ con lo stesso grado sono omotopi come cammini, quindi è omotopo come cammino a $\omega_n$. In notazione complessa $g(\omega_1(s)) = e^{2\pi i n s} = \omega_n(s)$. Per un laccio $f$ di grado $k$, $[f] = [\omega_1]^k$, quindi $g_*[f] = [\omega_n]^k$, che ha grado $n k$. Quindi $g_*$ è la moltiplicazione per $n$, un isomorfismo di $\mathbb{Z}$ esattamente per $n = \pm 1$.
:::

::: solution exr:fgrp-torus-meridian
Per il @cor:fgrp-torus, $(\omega_m, \omega_n) \simeq_p a$ esattamente quando $(m, n) = (1, 0)$. La seconda coordinata del laccio $s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$ ha il sollevamento $2s(1 - s)$, che inizia e finisce in $0$, quindi ha grado $0$. La prima coordinata ha grado $1$, quindi il laccio è omotopo come cammino a $a$. La classe di $a \cdot b \cdot \bar{b}$ è $(1, 0) + (0, 1) - (0, 1) = (1, 0)$.
:::

::: solution exr:fgrp-punctured-plane
L'omotopia lineare dall'ellisse alla circonferenza unitaria, $(1 - t)\gamma(s) + t \omega_1(s) = ((3 - 2t) \cos 2\pi s, \sin 2\pi s)$, non passa mai per $0$. Per il @lem:fgrp-degree-homotopy, applicato ai lacci normalizzati, l'ellisse ha grado $1$. Il laccio $\gamma - (5, 0)$ ha prima coordinata $3 \cos 2\pi s - 5 \le -2$, quindi sta nel semipiano sinistro, dove l'angolo ha un ramo continuo con valori in $(\tfrac{\pi}{2}, \tfrac{3\pi}{2})$. Un sollevamento resta in un intervallo di lunghezza $\tfrac12$, perciò il grado è $0$. Per l'ultima affermazione, la retrazione radiale $r(x) = x / |x|$ induce un isomorfismo $\pi_1(\mathbb{R}^2 \setminus \{ 0 \}, (1, 0)) \to \pi_1(S^1, (1, 0))$, per la @prop:htpy-punctured-space e il @thm:fgrp-homotopy-invariance. Il grado attorno a $0$ è $\deg \circ \, r_*$, un isomorfismo verso $\mathbb{Z}$ per il @thm:fgrp-circle. Quindi due lacci hanno la stessa classe esattamente quando hanno lo stesso grado.
:::

::: solution exr:fgrp-lean-circle
Mathlib dimostra il teorema come `AddCircle.windingNumberIso`, per ogni circonferenza `AddCircle p` con `p > 0`. La condizione `0 < p` viene passata come istanza di `Fact`, che noi forniamo. L'isomorfismo è una funzione, non una dimostrazione, quindi l'enunciato lo racchiude in `Nonempty`.

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  have : Fact ((0 : ℝ) < 1) := ⟨one_pos⟩
  exact ⟨AddCircle.windingNumberIso x⟩
```

Il numero di avvolgimento di Mathlib è `AddCircle.windingNumber`, e `AddCircle.windingNumber_zsmulLoop` dice che il laccio che compie $n$ giri ha numero di avvolgimento $n$, poiché $\deg \omega_n = n$.
:::

::: solution exr:fgrp-basepoint-iso
Per un laccio $f$ in $x_0$, $\beta_{h \cdot k}[f] = [\overline{h \cdot k} \cdot f \cdot h \cdot k]$. L'inverso di $h \cdot k$ è $\bar{k} \cdot \bar{h}$, come mostra una verifica diretta delle formule. Quindi $\beta_{h \cdot k}[f] = [\bar{k} \cdot (\bar{h} \cdot f \cdot h) \cdot k] = \beta_k \beta_h [f]$, dove le parentesi sono spostate grazie alla parte 1 della @prop:fgrp-path-laws, che è un'omotopia di cammini data da una riparametrizzazione. Se $h$ è un laccio con $h \simeq_p c_{x_0}$, allora per il @lem:fgrp-product-classes ottieni $\bar{h} \cdot f \cdot h \simeq_p c_{x_0} \cdot f \cdot c_{x_0}$, e per la parte 2 della @prop:fgrp-path-laws questo è $\simeq_p f$. Ora $h \cdot \bar{h} \simeq_p c_{x_0}$ per la parte 3, quindi $\beta_{\bar{h}} \beta_h = \beta_{h \cdot \bar{h}} = \mathrm{id}$, e similmente $\beta_h \beta_{\bar{h}} = \beta_{\bar{h} \cdot h} = \mathrm{id}$.
:::

::: solution exr:fgrp-product-group
L'applicazione è ben definita: un'omotopia di cammini $F$ da $\gamma$ a $\gamma'$ dà le omotopie di cammini $\mathrm{pr}_X \circ F$ e $\mathrm{pr}_Y \circ F$. È un omomorfismo, poiché $\mathrm{pr}_X \circ (\gamma \cdot \delta) = (\mathrm{pr}_X \circ \gamma) \cdot (\mathrm{pr}_X \circ \delta)$ come applicazioni, per l'@eq:fgrp-product, e lo stesso vale per $\mathrm{pr}_Y$. Per i lacci $\alpha$ in $x_0$ e $\beta$ in $y_0$, il laccio $s \mapsto (\alpha(s), \beta(s))$ è continuo per il @thm:spq-product-universal, e va in $([\alpha], [\beta])$. Quindi l'applicazione è suriettiva. Sia $\gamma = (\alpha, \beta)$ che va in $(1, 1)$, con omotopie di cammini $H$ da $\alpha$ a $c_{x_0}$ e $G$ da $\beta$ a $c_{y_0}$. Allora $(s, t) \mapsto (H(s, t), G(s, t))$ è continuo per il @thm:spq-product-universal. È $\gamma$ a $t = 0$ ed è costante a $t = 1$, ed è $(x_0, y_0)$ a $s = 0$ e $s = 1$. Quindi $[\gamma] = 1$, e il nucleo è banale. Per induzione, $\pi_1((S^1)^n) \cong \mathbb{Z}^n$. Inoltre, $\pi_1(S^1 \times S^2) \cong \mathbb{Z} \times \{ 1 \} \cong \mathbb{Z}$ per la @prop:fgrp-sphere, e $\pi_1(S^1 \times D^2) \cong \mathbb{Z}$ e $\pi_1(S^1 \times I) \cong \mathbb{Z}$, poiché $D^2$ e $I$ sono convessi. Nessuno di questi spazi è semplicemente connesso.
:::

::: solution exr:fgrp-abelian-basepoint
Dalla formula dopo il @thm:fgrp-basepoint, $\beta_{h'}[f] = \gamma^{-1} \beta_h[f] \gamma$ con $\gamma = [\bar{h} \cdot h'] \in \pi_1(X, x_1)$. Se il gruppo è abeliano, allora $\beta_{h'} = \beta_h$, poiché anche $\pi_1(X, x_1) \cong \pi_1(X, x_0)$ è abeliano. Viceversa, poni $x_1 = x_0$, $h = c_{x_0}$ e $h'$ un laccio qualsiasi in $x_0$. Allora $\beta_h$ è l'identità e $\beta_{h'}$ è la coniugazione per $[h']$. Se coincidono per ogni $h'$, allora ogni elemento commuta con ogni $[h']$, quindi il gruppo è abeliano.
:::

::: solution exr:fgrp-topological-group
Il prodotto $f \ast g$ è continuo, essendo la moltiplicazione $G \times G \to G$ composta con $(f, g)$. Se $F$ e $G'$ sono omotopie di cammini da $f$ a $f_1$ e da $g$ a $g_1$, allora $F \ast G'$ è un'omotopia di cammini da $f \ast g$ a $f_1 \ast g_1$, poiché $e e = e$. Ora $(f \cdot c_e) \ast (c_e \cdot g)$ vale $f(2s) e = f(2s)$ su $[0, \tfrac12]$ e $e \, g(2s - 1)$ su $[\tfrac12, 1]$, cioè $f \cdot g$. Poiché $f \cdot c_e \simeq_p f$ e $c_e \cdot g \simeq_p g$, ottieni $f \cdot g \simeq_p f \ast g$. Allo stesso modo $(c_e \cdot f) \ast (g \cdot c_e) = g \cdot f$, quindi anche $g \cdot f \simeq_p f \ast g$. Così $[f][g] = [g][f]$. Per $S^1 \subseteq \mathbb{C}$ questo coincide con $\pi_1(S^1) \cong \mathbb{Z}$ e per il toro $S^1 \times S^1$, gruppo topologico rispetto al prodotto in ogni fattore, con $\mathbb{Z}^2$.
:::

::: solution exr:fgrp-simply-connected-paths
Sia $X$ semplicemente connesso e siano $f$ e $g$ cammini da $x_0$ a $x_1$. Allora $f \cdot \bar{g}$ è un laccio in $x_0$, quindi $f \cdot \bar{g} \simeq_p c_{x_0}$. Per la @prop:fgrp-path-laws, $f \simeq_p f \cdot \bar{g} \cdot g \simeq_p c_{x_0} \cdot g \simeq_p g$. Viceversa, se due cammini qualsiasi con gli stessi estremi sono omotopi come cammini, allora ogni laccio in $x_0$ è omotopo come cammino a $c_{x_0}$ e $X$ è connesso per archi per ipotesi.
:::

::: solution exr:fgrp-mobius-boundary
Nel modello dell'@ex:htpy-mobius, il lato $y = 1$ va da $(0, 1)$ a $(1, 1)$, che è incollato a $(0, -1)$. Il lato $y = -1$ va da $(0, -1)$ a $(1, -1)$, che è incollato a $(0, 1)$. Poni $g(s, 1) = e^{\pi i s}$ e $g(s, -1) = -e^{\pi i s}$. Questo rispetta l'incollaggio, poiché $g(0, 1) = 1 = g(1, -1)$ e $g(0, -1) = -1 = g(1, 1)$. Quindi fornisce una biiezione continua $E \to S^1$ (per il @thm:spq-quotient-universal), da uno spazio compatto a uno di Hausdorff, e $E \cong S^1$ per il @thm:tcpt-homeomorphism. Sia $e$ il cammino che percorre il lato $y = 1$ e poi il lato $y = -1$: $e(s) = (2s, 1)$ su $[0, \tfrac12]$ e $e(s) = (2s - 1, -1)$ su $[\tfrac12, 1]$. Allora $g \circ e = \omega_1$, quindi $[e]$ genera $\pi_1(E) \cong \mathbb{Z}$.

L'omotopia $H$ dell'@ex:htpy-mobius fa scorrere $e$ lungo i lacci $H_t \circ e$, che percorrono le altezze $1 - t$ e $-(1 - t)$. Per $t = 1$ il laccio percorre $C$ due volte, nella stessa direzione. Per la parte 1 del @thm:fgrp-homotopy-invariance, la classe di $e$ in $\pi_1(M)$ è un coniugato della classe di questo laccio. Poiché $\pi_1(M) \cong \pi_1(C) \cong \mathbb{Z}$ è abeliano, il coniugato coincide con la classe stessa, che è $2$ volte un generatore. Quindi l'inclusione $i \colon E \to M$ induce la moltiplicazione per $\pm 2$. Una retrazione $\rho \colon M \to E$ darebbe $\rho_* i_* = \mathrm{id}$ su $\mathbb{Z}$, quindi $2 \rho_*(1) = \pm 1$, che non ha soluzione in $\mathbb{Z}$.
:::

::: solution exr:fgrp-compute-polygons
I test del pacchetto danno questi risultati.

| poligono | grado | somma degli angoli | in su | in giù |
| --- | --- | --- | --- | --- |
| il quadrato, in senso orario | $-1$ | $-2\pi$ | $0$ | $1$ |
| il pentagramma | $2$ | $4\pi$ | $2$ | $0$ |
| il pentagramma con un vertice in $(1, 0)$ | $2$ | $4\pi$ | $2$ | $0$ |
| $\omega_3$, $12$ vertici | $3$ | $6\pi$ | $3$ | $0$ |
| $\omega_{-2}$, $9$ vertici | $-2$ | $-4\pi$ | $0$ | $2$ |
| il quadrato a destra di $0$ | $0$ | $0$ | $1$ | $1$ |

Il poligono di $\omega_n$ ha i vertici negli angoli $2\pi k n / m$. Ogni passo è l'angolo $2\pi n / m$ ridotto in $(-\pi, \pi]$. Se $m > 2|n|$, allora $|2\pi n / m| < \pi$, non avviene alcuna riduzione e la somma è $2\pi n$. Se $m = 2|n|$, il passo è $\pi$ e ogni lato passa per $0$; il pacchetto segnala questo caso per $\omega_2$ con $4$ vertici. Se $m < 2|n|$, il passo è $2\pi n / m - 2\pi j$ con $j \ne 0$, e il grado è $n - j m \ne n$. Per $\omega_2$ con $3$ vertici il pacchetto trova il grado $-1$.
:::

::: solution exr:fgrp-homotopy-lifting
Il quadrato è compatto, quindi $F$ è uniformemente continua e $\delta$ esiste. Per $z \in I \times I$ i punti $z_k$ stanno sul segmento da $(0, 0)$ a $z$, nel quadrato convesso, e $|z_{k+1} - z_k| = |z| / N \le \sqrt{2} / N < \delta$. Quindi $|F(z_{k+1}) - F(z_k)| < 2$ e $F(z_{k+1}) \ne -F(z_k)$. La funzione $\sigma(u, v)$ è continua dove $v \ne -u$, poiché $\operatorname{atan2}$ è continua esclusa la semiretta $\{ (x, 0) : x \le 0 \}$. Così ogni termine, e $\tilde{F}$, è continuo in $z$. Il versore $F(z_{k+1})$ è $F(z_k)$ ruotato dell'angolo $\sigma(F(z_k), F(z_{k+1}))$. Quindi $F(z)$ è $F(0, 0) = p(\tilde{x}_0)$ ruotato della somma degli angoli, che è $p(\tilde{F}(z))$. Infine $\tilde{F}(0, 0) = \tilde{x}_0$, poiché tutti i $z_k$ sono allora $(0, 0)$ e ogni $\sigma$ vale $0$.
:::

::: solution exr:fgrp-borsuk-ulam
1. Sia $\tilde{f}$ un sollevamento di $h \circ \omega_1$. Per $s \in [0, \frac12]$, $p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = h(\omega_1(s)) = p(\tilde{f}(s))$. Quindi $\tilde{f}(s + \frac12) - \tilde{f}(s)$ è una funzione continua a valori interi su $[0, \frac12]$, una costante $k$, come nella dimostrazione del @lem:fgrp-unique-lift. Allora $\deg h = (\tilde{f}(1) - \tilde{f}(\frac12)) + (\tilde{f}(\frac12) - \tilde{f}(0)) = 2k$. L'applicazione $z \mapsto z^2$ in notazione complessa è pari e il suo grado è $2$ (@exr:fgrp-power-degree).
2. La proiezione $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ è una biiezione continua dall'emisfero superiore chiuso a $D^2$, con inversa continua $(x_1, x_2) \mapsto (x_1, x_2, \sqrt{1 - x_1^2 - x_2^2})$. Quindi $g$ composta con questa inversa è un'applicazione $D^2 \to S^1$ che coincide con $h$ su $S^1$. Così $h$ si estende a $D^2$ ed è nullomotopa per la @prop:htpy-nullhomotopic-extends. Un'omotopia $H$ da $h$ a una costante dà l'applicazione $(s, t) \mapsto H(\omega_1(s), t)$, che soddisfa il @lem:fgrp-degree-homotopy. Quindi $\deg h = 0$, che è pari.
3. La distanza $d(x, F)$ richiede $F \ne \emptyset$. Se $F_1$ e $F_2$ sono tutti e due vuoti, allora $F_3 = S^2$ e contiene ogni coppia $x$, $-x$. Se uno di essi è vuoto, sostituiscilo con l'altro. I tre insiemi coprono ancora $S^2$ e una coppia antipodale in uno dei nuovi insiemi appartiene a uno dei vecchi. Quindi siano $F_1$ e $F_2$ non vuoti e sia $f(x) = (d(x, F_1), d(x, F_2))$, un'applicazione continua $S^2 \to \mathbb{R}^2$. Per il @thm:fgrp-borsuk-ulam-two esiste $x$ tale che $f(x) = f(-x)$. Se $d(x, F_1) = 0$, allora $x \in F_1$, poiché $F_1$ è chiuso, e $d(-x, F_1) = 0$, quindi $-x \in F_1$. Lo stesso vale per $F_2$. Altrimenti né $x$ né $-x$ appartiene a $F_1 \cup F_2$, quindi tutti e due appartengono a $F_3$.
:::

::: solution exr:fgrp-sphere
Per $n \ge 1$, $\mathbb{R}^{n+1} \setminus \{ 0 \}$ è connesso per archi: unisci $x$ e $y$ con il segmento se non passa per $0$, altrimenti attraverso un punto fuori dalla retta per $x$ e $y$, come nell'@ex:mcon-line-plane. L'applicazione $x \mapsto x / |x|$ la manda su $S^n$, quindi $S^n$ è connesso per archi.

Sia $f$ un laccio in $x_0$. Gli emisferi aperti $U_v = \{ x \in S^n : x \cdot v > 0 \}$, $v \in S^n$, ricoprono $S^n$. Per il @thm:cpt-lebesgue-number esistono $0 = s_0 < s_1 < \dots < s_m = 1$ tali che ogni $f([s_{j-1}, s_j])$ sia contenuto in un emisfero $U_{v_j}$. La proiezione centrale $c(x) = x / (x \cdot v_j)$ è continua su $U_{v_j}$, con valori nel piano $L = \{ y : y \cdot v_j = 1 \}$. La sua inversa è $y \mapsto y / |y|$, quindi è un omeomorfismo su $L$. Manda l'arco di una circonferenza massima contenuto in $U_{v_j}$, cioè l'intersezione di $U_{v_j}$ con un piano passante per $0$, in un segmento di $L$. Sia $g_j$ l'arco da $f(s_{j-1})$ a $f(s_j)$; la sua immagine con $c$ è il segmento tra le immagini degli estremi. La restrizione di $f$ a $[s_{j-1}, s_j]$, percorsa su $I$, è omotopa come cammini a $g_j$ in $U_{v_j}$, poiché $c$ riporta in $U_{v_j}$ l'omotopia rettilinea nell'insieme convesso $L$. Quindi $f \simeq_p g_1 \cdot g_2 \cdots g_m$, a meno di una riparametrizzazione (@lem:fgrp-reparametrize).

Ogni circonferenza massima è $S^n \cap V$ per un piano $V$ di dimensione $2$. Per $n \ge 2$, $V \ne \mathbb{R}^{n+1}$, quindi $S^n \cap V$ è chiuso con interno vuoto in $S^n$: Ogni punto di $V$ ha punti di $S^n$ fuori da $V$ vicini. Un'unione finita di insiemi chiusi con interno vuoto ha interno vuoto, quindi non è tutto $S^n$. Sia $N$ un punto fuori dal nuovo laccio. Allora il laccio è contenuto in $S^n \setminus \{ N \}$, che è omeomorfo a $\mathbb{R}^n$ con la proiezione stereografica da $N$ (la dimostrazione della @prop:tcpt-sphere, dopo una rotazione che porta $N$ al polo nord). Per l'@ex:fgrp-convex il laccio è omotopo come cammino a $c_{x_0}$ lì, e quindi anche in $S^n$.
:::

::: solution exr:fgrp-no-fixed-point
Poni $H(z, t) = ((1 - t) g(z) - t z) / |(1 - t) g(z) - t z|$. Il denominatore non è mai $0$. Se $(1 - t) g(z) = t z$, prendendo le lunghezze ottieni $1 - t = t$, quindi $t = \tfrac12$ e $g(z) = z$, il che è escluso. Quindi $H$ è un'omotopia da $g$ all'applicazione $z \mapsto -z$, e sposta $g(z)$ lungo l'arco più breve da $g(z)$ a $-z$, che evita $z$. L'applicazione antipodale è $\omega_1(s + \tfrac12)$ su $I$, con il sollevamento $s + \tfrac12$, quindi il suo grado è $1$. Per il @lem:fgrp-degree-homotopy, $\deg g = 1$. Quindi un'applicazione di grado diverso da $1$ deve avere un punto fisso.
:::

::: solution exr:fgrp-poincare
Sia $\gamma$ un laccio in $1$ in $\mathbb{C} \setminus \{ 0 \}$, e scrivi $\gamma = |\gamma| e^{2\pi i \tilde{u}}$, dove $\tilde{u}$ è il sollevamento di $\gamma / |\gamma|$ con $\tilde{u}(0) = 0$. La funzione $L(s) = \log|\gamma(s)| + 2\pi i \tilde{u}(s)$ è continua, ha $e^{L(s)} = \gamma(s)$ e parte da $0$. Quindi è il prolungamento di $\log z$ lungo $\gamma$, e termina in $L(1) = 2\pi i \tilde{u}(1) = 2\pi i \deg \gamma$. Analogamente $\sqrt{\gamma(s)}$ si prolunga come $e^{L(s)/2}$, che termina in $e^{\pi i \deg \gamma} = (-1)^{\deg \gamma}$. Le applicazioni $[\gamma] \mapsto \deg \gamma$ e $[\gamma] \mapsto (-1)^{\deg \gamma}$ sono omomorfismi su $\mathbb{Z}$ e $\{ \pm 1 \}$. In generale, un'omotopia di cammini può essere suddivisa in piccoli quadrati come nella @fig:fgrp-lifting-square, e su ogni piccolo quadrato i valori prolungati non cambiano. Quindi la variazione dei valori dipende solo dalla classe del laccio, e rispetta i prodotti. Ciò fornisce un omomorfismo da $\pi_1$ sul gruppo di monodromia di Poincaré, che è quindi un quoziente di $\pi_1$.
:::

::: solution exr:fgrp-borsuk-antipodes
Un tetraedro regolare centrato in $0$ ha i suoi vertici all'angolo $\arccos(-\tfrac13)$ l'uno dall'altro, visti da $0$. Ogni faccia, vista da $0$, sta entro l'angolo $\arccos(\tfrac13) < \tfrac{\pi}{2}$ dal centro $v$ della faccia. Quindi la sua proiezione sta nell'emisfero aperto $\{ x : x \cdot v > 0 \}$, che non contiene due punti antipodali. Le quattro facce proiettate sono chiuse e coprono $S^2$, quindi quattro insiemi chiusi non bastano a garantire una coppia antipodale. Per l'ultima affermazione, il @thm:fgrp-borsuk-ulam-two fornisce $x$ tale che $f(x) = f(-x) = -f(x)$, quindi $f(x) = 0$.
:::
