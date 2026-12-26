---
title: Soluzioni
source: content/A5-galois-theory/08-radicals/solutions.md
source_hash: "04210d12"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kumm-radicals
1. Qui $p = 6$ e $q = -20$, quindi $q^2/4 + p^3/27 = 100 + 8 = 108$ e $d = \sqrt{108} = 6\sqrt 3$. Poiché $(1 + \sqrt 3)^3 = 1 + 3\sqrt 3 + 9 + 3\sqrt 3 = 10 + 6\sqrt 3$, possiamo prendere $u = 1 + \sqrt 3$. Allora $v = -2/(1 + \sqrt 3) = 1 - \sqrt 3$ e la prima radice è $u + v = 2$. Le altre due sono $\omega u + \omega^2 v = (\omega + \omega^2) + \sqrt 3(\omega - \omega^2) = -1 + 3i$ e la sua coniugata $-1 - 3i$. Infatti $x^3 + 6x - 20 = (x - 2)(x^2 + 2x + 10)$.
2. Prendiamo $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5, \gamma)$ con $\gamma = \sqrt[3]{1 + \sqrt 5}$. Gli esponenti sono 2, 2 e 3, poiché $\gamma^3 = 1 + \sqrt 5$ appartiene al campo precedente. Il campo superiore contiene $\sqrt 2 + \gamma$.
3. È radicale, per la torre $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 3)$ con esponenti 2 e 2. È normale, poiché è il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$.
:::

::: answer chk:kumm-pure
1. Il polinomio $x^3 - 5$ è irriducibile su $\mathbb{Q}(\omega)$: una radice lì avrebbe grado al più 2 su $\mathbb{Q}$, ma $\sqrt[3]{5}$ ha grado 3. Quindi il gruppo è ciclico di ordine 3, generato da $\sqrt[3]{5} \mapsto \omega\sqrt[3]{5}$. Il polinomio $x^3 - 8$ ha le radici $2$, $2\omega$ e $2\omega^2$, tutte in $\mathbb{Q}(\omega)$, quindi $d = 1$ e il gruppo è banale.
2. Poiché $(1 + i)^2 = 2i$, si ottiene $(1 + i)^4 = -4$, quindi $\alpha = 1 + i$ è una radice di $x^4 + 4$. Questa radice appartiene a $\mathbb{Q}(i)$, quindi $d = 1$ e $\alpha^1 \in \mathbb{Q}(i)$. Le quattro radici sono $\pm 1 \pm i$.
3. Sia $f(k) = 2k + 1$ e $g(k) = 3k$. Allora $f(g(k)) = 6k + 1 = k + 1$ e $g(f(k)) = 6k + 3 = k + 3$ in $\mathbb{Z}/5$. Le due composizioni differiscono, quindi $F_{20}$ non è abeliano. Entrambe sono traslazioni, in accordo col fatto che $F_{20}/T$ è abeliano.
:::

::: answer chk:kumm-cyclic
1. Qui $n = 2$, $\zeta = -1$ e $\sigma$ fissa $\sqrt 2$. Quindi $(-1, \sqrt 2 + \sqrt 3) = (\sqrt 2 + \sqrt 3) - (\sqrt 2 - \sqrt 3) = 2\sqrt 3$, e il suo quadrato è $12 \in K$. Quindi $L = K(\sqrt{12})$.
2. $(1, \theta) = \theta + \sigma(\theta) + \dots + \sigma^{n-1}(\theta) = \operatorname{Tr}_{L/K}(\theta)$, che appartiene a $K$. Genera quindi solo $K$. La dimostrazione del @thm:kumm-cyclic richiede che $\zeta$ sia primitiva, affinché $\sigma$ sposti la risolvente.
3. Per il calcolo dopo la @def:kumm-resolvent, $\sigma(r_1) = \omega^{-1}r_1 = \omega^2 r_1$ e $\sigma(r_2) = \omega^{-2}r_2 = \omega r_2$. Direttamente, $\sigma(r_1) = a_2 + \omega a_4 + \omega^2 a_1 = \omega^2(a_1 + \omega a_2 + \omega^2 a_4)$.
:::

::: answer chk:kumm-hilbert90
1. $N(3 + 2\sqrt 2) = (3 + 2\sqrt 2)(3 - 2\sqrt 2) = 9 - 8 = 1$. Con $\gamma = 2 + \sqrt 2$,
$$ \frac{\gamma}{\sigma(\gamma)} = \frac{2 + \sqrt 2}{2 - \sqrt 2} = \frac{(2 + \sqrt 2)^2}{2} = \frac{6 + 4\sqrt 2}{2} = 3 + 2\sqrt 2 . $$
2. Abbiamo bisogno di $m^2 - n^2 = 7$ e $2mn = 24$. La coppia $(m, n) = (4, 3)$ dà $16 - 9 = 7$, $24$ e $16 + 9 = 25$.
3. I suoi valori in $0, 1, 2$ sono $-1$, $-1$ e $5 = 2$ in $\mathbb{F}_3$. Un polinomio di terzo grado senza radici è irriducibile. È $x^p - x - a$ con $p = 3$ e $a = 1$. Quindi per la @prop:kumm-artin-schreier il suo campo di spezzamento $\mathbb{F}_3(\beta) = \mathbb{F}_{27}$ è ciclico di grado 3 su $\mathbb{F}_3$, con generatore $\beta \mapsto \beta + 1$. Poiché $\beta^3 = \beta + 1$, questo generatore è l'automorfismo di Frobenius.
:::

::: answer chk:kumm-criterion
1. La torre $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt[3]{2})$ ha $\alpha_1 = \sqrt[3]{2}$, $n_1 = 3$ e $m_1 = x^3 - 2$. Con $n = 3$ nella dimostrazione $M$ è il campo di spezzamento di $(x^3 - 1)(x^3 - 2)$, che è $\mathbb{Q}(\omega, \sqrt[3]{2})$ di grado 6. La torre $\mathbb{Q} \subseteq \mathbb{Q}(\omega) \subseteq \mathbb{Q}(\omega, \sqrt[3]{2})$ è radicale, e gli altri coniugati $\omega\sqrt[3]{2}$ e $\omega^2\sqrt[3]{2}$ aggiungono passi di grado 1.
2. Sia $L = \mathbb{Q}(\sqrt[4]{2}, i)$ e sia $\sigma$ l'elemento con $\sigma(\sqrt[4]{2}) = i\sqrt[4]{2}$ e $\sigma(i) = i$, di ordine 4. Prendiamo $D_4 \supset \langle\sigma\rangle \supset \langle\sigma^2\rangle \supset 1$. Allora $\sigma^2(\sqrt[4]{2}) = -\sqrt[4]{2}$, quindi $\sigma^2$ fissa $\sqrt 2$ e $i$. I campi fissi sono $\mathbb{Q} \subset \mathbb{Q}(i) \subset \mathbb{Q}(i, \sqrt 2) \subset L$, di gradi 1, 2, 4 e 8. Ogni passo aggiunge una radice quadrata: di $-1$, di $2$ e di $\sqrt 2$.
3. Ogni passo $E_i/E_{i-1}$ è ciclico di ordine primo $p_i$, e per il @thm:kumm-cyclic serve una radice primitiva $p_i$-esima dell'unità in $E_{i-1}$. Il campo $K(\zeta)$ fornisce $\zeta^{n/p_i}$ solo quando $p_i$ divide $n$. Poiché $p_i$ divide $\lvert H\rvert$, basta che $\lvert H\rvert$ divida $n$.
:::

::: answer chk:kumm-cubic-quartic
1. Con $p = -3$ e $q = 1$, $\delta^2 = -4p^3 - 27q^2 = 108 - 27 = 81 = 9^2$. Quindi $\delta \in \mathbb{Q}$ e ogni elemento del gruppo fissa $\delta$, dunque il gruppo è contenuto in $A_3$. Il polinomio di terzo grado è irriducibile, quindi il gruppo è $A_3 \cong \mathbb{Z}/3$, come nell'@ex:kumm-cyclic-cubic.
2. Qui $p = 4$, $q = 0$ e $r = 2$, quindi $R(z) = z^3 - 8z^2 + 8z = z(z^2 - 8z + 8)$, con radici $0$ e $4 \pm 2\sqrt 2$. Per verificare, le radici soddisfano $x^2 = -2 \pm \sqrt 2$. Per due radici con $x_2 = -x_1$, $\theta = 0$. Per $x_1^2 = -2 + \sqrt 2$ e $x_3^2 = -2 - \sqrt 2$, $x_1x_3 = \pm\sqrt 2$ e $(x_1 + x_3)^2 = -4 \pm 2\sqrt 2$, quindi $\theta = 4 \mp 2\sqrt 2$.
3. Una permutazione $\pi$ fissa $x_1 + x_2$ quando $\pi$ manda $\{1, 2\}$ in sé stesso. Sono $e$, $(1\,2)$, $(3\,4)$ e $(1\,2)(3\,4)$. Solo $e$ e $(1\,2)(3\,4)$ appartengono a $V_4$.
:::

## Esercizi

::: solution exr:kumm-cardano-example
Qui $p = -6$ e $q = -9$, quindi $q^2/4 + p^3/27 = 81/4 - 8 = 49/4$ e $d = 7/2$. Inoltre $-q/2 + d = 9/2 + 7/2 = 8$, dunque $u = 2$ e $v = 6/6 = 1$. Le radici sono $u + v = 3$ e
$$ \omega u + \omega^2 v = 2\omega + \omega^2 = \omega - 1 = \frac{-3 + i\sqrt 3}{2}, \qquad \omega^2 u + \omega v = \frac{-3 - i\sqrt 3}{2} , $$
usando $\omega + \omega^2 = -1$. Le radici di $x^2 + 3x + 3$ sono $(-3 \pm \sqrt{9 - 12})/2 = (-3 \pm i\sqrt 3)/2$, che coincidono.
:::

::: solution exr:kumm-pure-degree
Poniamo $\zeta = -\omega^2$ e $n = 6$. Per $x^6 - 8$, poniamo $\alpha = \sqrt 2$, poiché $(\sqrt 2)^6 = 8$. Il campo $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$ non contiene $\sqrt 2$, quindi $d = [K(\sqrt 2) : K] = 2$, il gruppo è $\mathbb{Z}/2$ e $\alpha^2 = 2 \in K$. Su $\mathbb{Q}$, $x^6 - 8 = (x^2 - 2)(x^4 + 2x^2 + 4)$.

Per $x^6 - 9$, prendiamo $\alpha = \sqrt[3]{3}$, poiché $\alpha^6 = 9$. Il grado $[K(\alpha) : \mathbb{Q}]$ è divisibile per 2 e per 3, e $[K(\alpha) : K] \leq 3$. Quindi $d = 3$, il gruppo è $\mathbb{Z}/3$ e $\alpha^3 = 3 \in K$. Su $\mathbb{Q}$, $x^6 - 9 = (x^3 - 3)(x^3 + 3)$.
:::

::: solution exr:kumm-ferrari-exercise
Qui $p = -4$, $q = 8$ e $r = -4$. Allora
$$ R(z) = z^3 + 8z^2 + 32z + 64 = (z + 4)(z^2 + 4z + 16) , $$
con radici $-4$ e $-2 \pm 2i\sqrt 3$. Il polinomio di terzo grado in $m$ è $m^3 - 4m^2 + 8m - 8 = (m - 2)(m^2 - 2m + 4)$. Prendiamo $m = -\theta/2 = 2$ per $\theta = -4$. Allora $s = \sqrt 4 = 2$ e $t = q/(2s) = 2$. I due fattori di secondo grado sono
$$ x^2 - 2x + (-2 + 2 + 2) = x^2 - 2x + 2, \qquad x^2 + 2x + (-2 + 2 - 2) = x^2 + 2x - 2 . $$
Il loro prodotto è $x^4 - 4x^2 + 8x - 4$, e le radici sono $1 \pm i$ e $-1 \pm \sqrt 3$. La coppia $1 \pm i$ ha somma $s = 2$, come deve essere.
:::

::: solution exr:kumm-norm-examples
1. $N(17 + 12\sqrt 2) = 289 - 288 = 1$. Poniamo $\gamma = 3 + 2\sqrt 2$, il cui coniugato $3 - 2\sqrt 2$ è il suo inverso. Allora $\gamma/\sigma(\gamma) = \gamma^2 = 9 + 12\sqrt 2 + 8 = 17 + 12\sqrt 2$.
2. $N((-7 + 24i)/25) = (49 + 576)/625 = 1$. Come nella @prop:kumm-pythagorean, abbiamo bisogno di $m^2 - n^2 = -7$ e $2mn = 24$, quindi $(m, n) = (3, 4)$. Con $\gamma = 3 + 4i$,
$$ \frac{\gamma}{\bar\gamma} = \frac{(3 + 4i)^2}{25} = \frac{-7 + 24i}{25} . $$
:::

::: solution exr:kumm-cyclic-quartic
Poiché $\beta^2 = 2 + \sqrt 2$, la torre $\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \beta)$ è radicale e $\sqrt 2 = \beta^2 - 2$ appartiene a $L$, quindi la sua cima è $L$. L'elemento $\beta$ è una radice di $(x^2 - 2)^2 - 2 = x^4 - 4x^2 + 2$, che è irriducibile per il criterio di Eisenstein con $p = 2$. Dunque $[L : \mathbb{Q}] = 4$.

Sia $\beta' = \sqrt{2 - \sqrt 2}$. Allora $\beta\beta' = \sqrt{4 - 2} = \sqrt 2$, quindi $\beta' = \sqrt 2/\beta \in L$. Le quattro radici di $x^4 - 4x^2 + 2$ sono $\pm\beta$ e $\pm\beta'$, tutte in $L$. Dunque $L$ è un campo di spezzamento e $L/\mathbb{Q}$ è di Galois di grado 4. Sia $\sigma$ l'elemento tale che $\sigma(\beta) = \beta'$. Allora $\sigma(\sqrt 2) = \beta'^2 - 2 = -\sqrt 2$, e
$$ \sigma^2(\beta) = \sigma(\sqrt 2/\beta) = -\sqrt 2/\beta' = -\beta . $$
Quindi $\sigma^2 \neq 1$ e $\sigma$ ha ordine 4. Il gruppo è ciclico.

Il @thm:kumm-cyclic richiede una radice primitiva quarta dell'unità nel campo di base, e $i \notin \mathbb{Q}$. Infatti $L \neq \mathbb{Q}(\alpha)$ per ogni $\alpha$ con $\alpha^4 \in \mathbb{Q}$. Altrimenti il polinomio minimo di $\alpha$ sarebbe $x^4 - \alpha^4$, e poiché $L$ è normale conterrebbe $i\alpha$. Ma $L \subseteq \mathbb{R}$, e $i\alpha$ non è reale.
:::

::: solution exr:kumm-x6-minus-2
Sia $\alpha = \sqrt[6]{2}$ reale e $\zeta = \zeta_6 = (1 + i\sqrt 3)/2$. Il campo di spezzamento è $L = \mathbb{Q}(\alpha, \zeta)$. Per il criterio di Eisenstein $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 6$. Poiché $\mathbb{Q}(\alpha) \subseteq \mathbb{R}$ e $\zeta$ non è reale, $[L : \mathbb{Q}(\alpha)] = 2$ e $[L : \mathbb{Q}] = 12$.

Come per $x^5 - 2$, ogni $\sigma$ ha $\sigma(\zeta) = \zeta^a$ con $a \in (\mathbb{Z}/6)^\times = \{1, 5\}$ e $\sigma(\alpha) = \zeta^b\alpha$, e allora $\sigma(\zeta^k\alpha) = \zeta^{ak + b}\alpha$. L'applicazione dal gruppo alle applicazioni $k \mapsto ak + b$ è iniettiva. Entrambi i gruppi hanno $2 \cdot 6 = 12$ elementi, quindi è anche suriettiva. Una catena con quozienti abeliani è $G \supset T \supset 1$, dove $T$ è il gruppo ciclico delle traslazioni $k \mapsto k + b$, con campo fisso $\mathbb{Q}(\zeta)$, e $G/T \cong (\mathbb{Z}/6)^\times$ ha ordine 2. Il test `TestDerivedSeries` verifica che le applicazioni $k \mapsto ak + b$ formino un gruppo di ordine 12.
:::

::: solution exr:kumm-x7-minus-3
Sia $\alpha = \sqrt[7]{3}$ e $\zeta = \zeta_7$. Per il criterio di Eisenstein con $p = 3$, $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 7$ e $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 6$. Entrambi dividono $[L : \mathbb{Q}]$, che è al più $6 \cdot 7 = 42$. Quindi l'ordine è 42 e, come nella @prop:kumm-x5-minus-2, il gruppo è quello delle applicazioni $k \mapsto ak + b$ su $\mathbb{Z}/7$ con $a \neq 0$.

Il suo quoziente per le traslazioni $T$ è $(\mathbb{Z}/7)^\times$, abeliano, quindi il sottogruppo dei commutatori è contenuto in $T$. Il commutatore di $k \mapsto 3k$ e $k \mapsto k + 1$ è una traslazione diversa dall'identità, e $T$ ha ordine primo 7, quindi il sottogruppo dei commutatori è $T$. Allora $T' = 1$. La serie derivata è $G \supset T \supset 1$, di ordini 42, 7, 1, come verifica `TestDerivedSeries`. Le traslazioni fissano $\zeta$, e $\lvert T\rvert = 7 = [L : \mathbb{Q}(\zeta)]$, quindi $T$ ha campo fisso $\mathbb{Q}(\zeta)$. Le applicazioni $k \mapsto ak$ fissano $\alpha_0 = \alpha$, e ce ne sono $6 = [L : \mathbb{Q}(\alpha)]$, quindi formano il sottogruppo con campo fisso $\mathbb{Q}(\alpha)$.
:::

::: solution exr:kumm-pythagorean-triples
1. $(m, n) = (3, 2)$ dà $(5, 12, 13)$. Poi $(4, 1)$ dà $(15, 8, 17)$ e $(5, 2)$ dà $(21, 20, 29)$. In questi due casi il cateto pari $2mn$ viene al secondo posto, quindi i cateti sono scambiati.
2. Sia $\ell$ un primo che divide $m^2 + n^2$ e $2mn$. Poiché $m - n$ è dispari, uno tra $m$ e $n$ è pari e l'altro dispari, quindi $m^2 + n^2$ è dispari e $\ell \neq 2$. Allora $\ell$ divide $mn$, diciamo $\ell \mid m$. Da $\ell \mid m^2 + n^2$ segue $\ell \mid n^2$, quindi $\ell \mid n$, in contraddizione con $\gcd(m, n) = 1$. Dunque già $2mn$ e $m^2 + n^2$ non hanno nessun fattore primo comune.
:::

::: solution exr:kumm-casus-x3-3x-1
Qui $p = -3$ e $q = 1$, quindi $q^2/4 + p^3/27 = 1/4 - 1 = -3/4$ e $d = i\sqrt 3/2$. Allora $u^3 = -1/2 + i\sqrt 3/2 = \omega$. Prendiamo $u = \zeta = e^{2\pi i/9}$, così $\zeta^3 = \omega$. Allora $v = 1/u = \zeta^{-1}$ e con $\omega = \zeta^3$ le radici sono
$$ \zeta + \zeta^{-1} = 2\cos\tfrac{2\pi}{9}, \qquad \zeta^4 + \zeta^{-4} = 2\cos\tfrac{8\pi}{9}, \qquad \zeta^7 + \zeta^{-7} = 2\cos\tfrac{4\pi}{9} . $$
Queste sono $a_1$, $a_4$ e $a_2$ dell'@ex:kumm-cyclic-cubic. Lì $r_1 = 3\zeta$, quindi $u = r_1/3$, come osservato dopo il @thm:kumm-cubic. La radice cubica $u$ è una radice nona dell'unità: il radicale della formula è proprio $\zeta_9$.
:::

::: solution exr:kumm-norm-f9
Il gruppo di $\mathbb{F}_9/\mathbb{F}_3$ è $\{1, \sigma\}$ con $\sigma(\beta) = \beta^3$. Per la @prop:kumm-norm-product, $N(\beta) = \beta\beta^3 = \beta^4$. Gli elementi di norma 1 sono le radici di $x^4 - 1$, cioè $1, -1, i, -i$. Per $\gamma \neq 0$, $\gamma/\sigma(\gamma) = \gamma^{-2}$. Quindi:

- $\gamma = 1$ dà 1, e $\gamma = i$ dà $i^{-2} = -1$;
- $\gamma = 1 + i$ ha $(1 + i)^2 = 2i$, quindi dà $(2i)^{-1} = 2 \cdot (-i) = i$;
- $\gamma = 1 - i$ ha $(1 - i)^2 = -2i = i$, quindi dà $i^{-1} = -i$.
:::

::: solution exr:kumm-artin-schreier-fp
Ogni $c \in \mathbb{F}_p$ soddisfa $c^p - c = 0 \neq a$, quindi il polinomio non ha radici in $\mathbb{F}_p$. Per la @prop:kumm-artin-schreier è irriducibile, e il suo campo di spezzamento $\mathbb{F}_p(\beta)$ ha grado $p$ su $\mathbb{F}_p$, quindi è $\mathbb{F}_{p^p}$. L'automorfismo di Frobenius manda $\beta$ in $\beta^p = \beta + a$, quindi la sua $k$-esima potenza manda $\beta$ in $\beta + ka$. Questo vale $\beta + 1$ quando $ka = 1$ in $\mathbb{F}_p$. Perciò $\beta \mapsto \beta + 1$ è $\operatorname{Fr}^k$ con $k \equiv a^{-1} \pmod p$.
:::

::: solution exr:kumm-compute-formulas
I polinomi di terzo grado sono `Cubic(1, -2, 5)` e `Cubic(-3, 0, 7)`, e i polinomi di quarto grado sono `Ferrari(1, 1, 1, 1)` e `Ferrari(0, 5, 0, 4)`. Il test `TestAgainstNewton` esegue questi quattro e verifica che ogni elenco coincida con `NewtonRoots` a $10^{-7}$, a meno dell'ordine. Il polinomio di quarto grado $x^4 + 5x^2 + 4 = (x^2 + 1)(x^2 + 4)$ ha le radici $\pm i$ e $\pm 2i$. Per il primo dei due, $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$, quindi le sue radici sono $e^{2\pi ik/5}$ per $k = 1, 2, 3, 4$. Il test `TestFifthRoots` verifica che le radici da `Ferrari` abbiano quinta potenza 1 e siano diverse da 1.
:::

::: solution exr:kumm-lean-x5-minus-2
Il lemma riceve $n$ e $a$ come argomenti espliciti.

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  exact gal_X_pow_sub_C_isSolvable 5 2
```

La sua dimostrazione in Mathlib segue la @sec:kumm-pure. Il campo di spezzamento contiene il campo di spezzamento di $x^n - 1$, il cui gruppo è abeliano, e su di esso il gruppo di $x^n - a$ è anch'esso abeliano.
:::

::: solution exr:kumm-xp-minus-a
Se $a = 0$, allora 0 è una radice. Sia $a \neq 0$ e sia $\alpha$ una radice in un campo di spezzamento $E$. Le $p$ radici di $x^p - a$ in $E$ sono distinte, poiché la derivata $px^{p-1}$ si annulla solo in 0. I loro quozienti con $\alpha$ sono radici $p$-esime dell'unità, quindi le radici sono $\eta\alpha$ con $\eta^p = 1$. Supponiamo che $x^p - a = gh$ con $g$ monico di grado $d$, $0 < d < p$. Il termine noto di $g$ è $\pm$ il prodotto di $d$ radici, quindi è $\pm\eta\alpha^d$ per un certo $\eta$ con $\eta^p = 1$. Allora $b = \eta\alpha^d$ appartiene a $K$, e $b^p = \alpha^{dp} = a^d$. Poiché $p$ è primo e $0 < d < p$, esistono interi $u, v$ tali che $ud + vp = 1$. Allora $c = b^ua^v \in K$, e
$$ c^p = a^{du}a^{vp} = a , $$
quindi $c$ è una radice di $x^p - a$ in $K$.
:::

::: solution exr:kumm-same-field
Per l'@exr:kumm-xp-minus-a, $x^p - a$ e $x^p - b$ sono irriducibili, poiché una radice in $K$ renderebbe $a$ o $b$ una potenza $p$-esima. Quindi $K(\alpha)$ e $K(\beta)$ hanno grado $p$ su $K$ e per il @thm:kumm-pure entrambi sono di Galois e ciclici.

Supponiamo $b = a^kc^p$. Allora $(\alpha^kc)^p = b$, quindi $\alpha^kc$ è una radice di $x^p - b$. Le altre radici sono $\eta\alpha^kc$ per le radici $p$-esime dell'unità $\eta \in K$. Quindi $\beta \in K(\alpha)$, e $K(\beta) = K(\alpha)$, poiché entrambi hanno grado $p$.

Viceversa, supponiamo $K(\alpha) = K(\beta)$ e sia $\sigma$ un generatore del suo gruppo, con $\sigma(\alpha) = \zeta\alpha$ per una radice primitiva $p$-esima dell'unità $\zeta$. L'elemento $\sigma(\beta)$ è una radice di $x^p - b$, quindi $\sigma(\beta) = \zeta^k\beta$ per un certo $k$ con $0 \leq k < p$. Qui $k \neq 0$, poiché $\beta \notin K$ e $\sigma$ genera il gruppo. Allora
$$ \sigma(\beta/\alpha^k) = \zeta^k\beta/(\zeta^k\alpha^k) = \beta/\alpha^k , $$
quindi $c = \beta/\alpha^k$ è fissato dal gruppo e appartiene a $K$. Dunque $b = \beta^p = c^p\alpha^{kp} = a^kc^p$.
:::

::: solution exr:kumm-casus
Siano $x_1, x_2, x_3$ le radici reali e sia $\delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$, un numero reale con $\delta^2 \in K$. Supponiamo che una radice appartenga a $R \subseteq \mathbb{R}$ con $R/K$ radicale. Allora $R(\delta) \subseteq \mathbb{R}$ ed è radicale su $K' = K(\delta)$. Il polinomio di terzo grado resta irriducibile su $K'$: una radice in $K'$ avrebbe grado al più 2 su $K$, non 3. Quindi possiamo sostituire $K$ con $K'$ e supporre $\delta \in K$.

Prendiamo una torre radicale $K = K_0 \subseteq \dots \subseteq K_r \subseteq \mathbb{R}$ con esponenti primi la cui cima contiene una radice, come nella @sec:kumm-radicals. Sia $i$ il più piccolo indice tale che $f$ abbia una radice in $K_i$. Allora $i \geq 1$ e $f$ è irriducibile su $K_{i-1}$, poiché un polinomio di terzo grado riducibile ha una radice. Scriviamo $K_i = K_{i-1}(\alpha)$ con $\alpha^p \in K_{i-1}$ e $p$ primo, e $\alpha \notin K_{i-1}$.

Il polinomio $x^p - \alpha^p$ è irriducibile su $K_{i-1}$. Altrimenti avrebbe una radice in $K_{i-1} \subseteq \mathbb{R}$ per l'@exr:kumm-xp-minus-a. Le sue radici reali sono $\alpha$ per $p$ dispari e $\pm\alpha$ per $p = 2$, e nessuna appartiene a $K_{i-1}$. Quindi $[K_i : K_{i-1}] = p$. Una radice $x_1 \in K_i$ ha grado 3 su $K_{i-1}$, dunque 3 divide $p$, e $p = 3$. Perciò $K_i = K_{i-1}(x_1)$.

Le altre radici appartengono anch'esse a $K_i$. Infatti $x_2 + x_3$ è $-x_1$ meno il coefficiente di $x^2$ nel polinomio monico $f$, e $x_2 - x_3 = \delta/((x_1 - x_2)(x_1 - x_3)) = \delta/f'(x_1)$, con $\delta \in K_{i-1}$. Quindi $K_i$ è un campo di spezzamento di $f$ su $K_{i-1}$, ed è normale. Contiene la radice $\alpha$ del polinomio irriducibile $x^3 - \alpha^3$, quindi contiene $\omega\alpha$. Ma $\omega\alpha$ non è reale, mentre $K_i \subseteq \mathbb{R}$. Questa contraddizione dimostra l'enunciato.
:::

::: solution exr:kumm-prime-degree
Sia $c$ un $p$-ciclo e $\tau = (a\ b)$ una trasposizione in $S_p$. Una qualche potenza $c^k$ manda $a$ in $b$. Poiché $p$ è primo e $c^k \neq e$, anche $c^k$ è un $p$-ciclo. Numeriamo i punti in modo che $c^k = (1\ 2\ \cdots\ p)$ e $\tau = (1\ 2)$. Coniugando $\tau$ per le potenze di $c^k$ si ottiene $(i\ i{+}1)$ per ogni $i < p$. Queste generano ogni trasposizione, poiché $(i\ j{+}1) = (j\ j{+}1)(i\ j)(j\ j{+}1)$, e le trasposizioni generano $S_p$ (per la @prop:alt-transpositions-generate).

Il gruppo di Galois $G$ permuta fedelmente le $p$ radici, quindi $G \subseteq S_p$. Poiché $f$ è irriducibile, $p$ divide $\lvert G\rvert$ (punto 3 della @prop:ftgt-transitive), quindi per il teorema di Cauchy $G$ contiene un elemento di ordine $p$, che è un $p$-ciclo. Il coniugio complesso manda il campo di spezzamento in sé stesso e fornisce un elemento di $G$. Questo elemento fissa le $p - 2$ radici reali e scambia le altre due, quindi è una trasposizione. Dunque $G = S_p$. Per $p \geq 5$ il gruppo $S_p$ non è risolubile (@thm:solv-sn), quindi per il @thm:kumm-criterion $f$ non è risolubile per radicali.

Per $x^5 - 6x + 3$, il criterio di Eisenstein con $p = 3$ dà l'irriducibilità. La derivata $5x^4 - 6$ si annulla in $\pm(6/5)^{1/4} \approx \pm 1.0466$, dove $f$ assume i valori circa $8{,}02$ e $-2{,}02$. Quindi $f$ ha tre radici reali, vicino a $-1.6709$, $0.5055$ e $1.4016$, e il suo gruppo è $S_5$.
:::

::: solution exr:kumm-ars-magna
1. Siano $a$, $x$, $c$ le parti con $a/x = x/c$ e $ax = 6$. Allora $a = 6/x$ e $c = x^2/a = x^3/6$. La condizione $6/x + x + x^3/6 = 10$, moltiplicata per $6x$, dà $36 + 6x^2 + x^4 = 60x$.
2. Qui $f = x^4 + 6x^2 - 60x + 36$, quindi $p = 6$, $q = -60$ e $r = 36$. L'equazione di terzo grado dell'@alg:kumm-ferrari è
$$ m^3 + 6m^2 + \frac{36 - 144}{4}m - \frac{3600}{8} = m^3 + 6m^2 - 27m - 450 . $$
La sostituzione $m = y - 2$ la trasforma in $y^3 - 39y - 380$ e la formula di Cardano dà la radice reale $y = \sqrt[3]{190 + \sqrt{33903}} + \sqrt[3]{190 - \sqrt{33903}}$. Quindi $m \approx 7.0098$. Allora $s = \sqrt{2m} \approx 3.7443$ e $t = q/(2s) \approx -8.0122$. Il primo fattore è $x^2 - sx + (3 + m + t) \approx x^2 - 3.7443x + 1.9976$, con le radici $x \approx 3.0999$ e $x \approx 0.6444$. Il secondo fattore non ha radici reali. Entrambe le soluzioni funzionano: per $x \approx 3.0999$ le parti sono circa $1.9356$, $3.0999$ e $4.9646$.
:::

::: solution exr:kumm-lagrange-quartic
1. $p - \theta_1 = e_2 - (x_1 + x_2)(x_3 + x_4)$, dove $e_2$ è la somma di tutti e sei i prodotti $x_ix_j$. Il prodotto $(x_1 + x_2)(x_3 + x_4)$ è la somma dei quattro prodotti $x_ix_j$ con $i \in \{1, 2\}$ e $j \in \{3, 4\}$. Ciò che resta è $x_1x_2 + x_3x_4 = \varphi_1$. Gli altri due sono analoghi.
2. Le $\theta_i$ sono le radici di $R$, quindi le $\varphi_i = p - \theta_i$ sono le radici di $-R(p - z)$. Sviluppando,
$$ -R(p - z) = z^3 - pz^2 - 4rz + 4pr - q^2 . $$
3. $\varphi_1$ dipende solo dalla partizione $\{\{1, 2\}, \{3, 4\}\}$, e una permutazione fissa $\varphi_1$ esattamente quando manda questa partizione in sé stessa. Per il punto 4 del @thm:kumm-quartic, queste permutazioni formano l'immagine inversa di un sottogruppo di ordine 2 di $S_3$. Questa immagine inversa ha $4 \cdot 2 = 8$ elementi: $V_4$, $(1\,2)$, $(3\,4)$, $(1\,3\,2\,4)$ e $(1\,4\,2\,3)$. È il gruppo del quadrato con i vertici $1, 3, 2, 4$ in ordine, un gruppo diedrale di ordine 8.
:::
