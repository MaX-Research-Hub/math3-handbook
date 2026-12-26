---
title: Soluzioni
source: content/A5-galois-theory/04-separability-normality/solutions.md
source_hash: "5299665d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sepn-derivative
1. Su $\mathbb{F}_7$: $7x^6 + 9x^2 + 1 = 2x^2 + 1$. Su $\mathbb{F}_3$ il termine $3x^3$ è 0, quindi il polinomio è $x^7 + x$, con derivata $7x^6 + 1 = x^6 + 1$.
2. $f = x^3 - 3x - 2$ e $f' = 3x^2 - 3$. La divisione dà $f = \frac{x}{3}f' - 2x - 2$, e $-2x - 2$ divide $f'$. Quindi $\gcd(f, f') = x + 1$, e $-1$ è una radice multipla. Infatti $f = (x + 1)^2(x - 2)$.
3. La derivata è $2x = 0$. Quindi $f'(1) = 0$, e il punto 1 dice che 1 è una radice multipla, come mostra $(x + 1)^2$.
:::

::: answer chk:sepn-separable
1. $x^4 + 1$ e $4x^3$ hanno massimo comune divisore 1, poiché l'unica radice di $4x^3$ è 0, e 0 non è radice di $x^4 + 1$. Quindi $x^4 + 1$ è separabile. Inoltre, $x^4 + x^2 + 1 = (x^2 + x + 1)(x^2 - x + 1)$ non è irriducibile. È comunque separabile: le sue radici sono le radici cubiche e seste primitive dell'unità, quattro numeri distinti.
2. $(x^3 - t)' = 3x^2 = 0$ e $(x^6 - t)' = 6x^5 = 0$, mentre $(x^3 - x - t)' = -1$.
3. Qui $\beta = t$ appartiene a $K$, e $x^p - t^p = (x - t)^p$ non è irriducibile. L'ultimo passo del ragionamento, che $t$ non è una $p$-esima potenza, qui viene a mancare: il termine noto $t^p$ è una $p$-esima potenza.
:::

::: answer chk:sepn-perfect
1. No. Scrivi $u = t^2$; allora $\mathbb{F}_2(t^2) = \mathbb{F}_2(u)$, e $u$ non è un quadrato in esso per il ragionamento sui gradi dell'@ex:sepn-xp-t. Quindi $x^2 - u = x^2 + t^2$ è irriducibile su $\mathbb{F}_2(t^2)$, e la sua derivata è 0.
2. La derivata di $x^{p^n} - x$ è $p^nx^{p^n - 1} - 1 = -1$, e la derivata di $x^4 + x + 1$ su $\mathbb{F}_2$ è $4x^3 + 1 = 1$. Un polinomio con derivata una costante non nulla è coprimo con essa, quindi entrambi sono separabili.
3. $m_{\alpha, \mathbb{Q}} = x^3 - 2$ e $m_{\alpha, E} = x - \sqrt[3]{2}$. Il secondo divide il primo in $E[x]$, come nella dimostrazione della @prop:sepn-tower.
:::

::: answer chk:sepn-normal
1. Sì, in entrambi i casi. $\mathbb{Q}(\sqrt[4]{2}, i)$ è il campo di spezzamento di $x^4 - 2$ su $\mathbb{Q}(i)$, poiché le sue radici $\pm\sqrt[4]{2}$, $\pm i\sqrt[4]{2}$ lo generano su $\mathbb{Q}(i)$. E $\mathbb{Q}(i)/\mathbb{Q}$ ha grado 2.
2. Sì. $\omega$ e $\omega^2 = \bar\omega$ sono le radici di $x^2 + x + 1$, quindi $\mathbb{Q}(\omega)$ è il suo campo di spezzamento.
3. $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ è già normale, quindi è la propria chiusura normale.
:::

::: answer chk:sepn-embeddings
1. Quattro immersioni, una per ciascuna radice $\pm\sqrt[4]{2}$, $\pm i\sqrt[4]{2}$ del polinomio irriducibile $x^4 - 2$. Solo le radici reali appartengono a $\mathbb{Q}(\sqrt[4]{2})$, quindi ci sono due automorfismi: l'identità e $\sqrt[4]{2} \mapsto -\sqrt[4]{2}$.
2. $[L : K]_s = 4 = [L : K]$, poiché $L/\mathbb{Q}$ è separabile. Le quattro immersioni cambiano i segni di $\sqrt 2$ e $\sqrt 3$.
3. Sì. Un automorfismo manda $\beta$ in una radice di $x^p - t = (x - \beta)^p$, quindi in $\beta$.
:::

::: answer chk:sepn-primitive
1. Solo $c = 0$. I valori problematici sono $0$ e $-\sqrt 2/\sqrt 5$, e il secondo è irrazionale.
2. $\gamma^2 = 5 + 2\sqrt 6$ e $\gamma^3 = (5 + 2\sqrt 6)(\sqrt 2 + \sqrt 3) = 5\sqrt 2 + 5\sqrt 3 + 4\sqrt 3 + 6\sqrt 2 = 11\sqrt 2 + 9\sqrt 3$. Quindi $\gamma^3 - 9\gamma = 2\sqrt 2$, e $\sqrt 2 = \frac12(\gamma^3 - 9\gamma)$.
3. $(s + t)^2 = s^2 + t^2 \in K$, e $s + t \notin K$: altrimenti $t \in K(s)$, e $L = K(s)$ avrebbe grado al più 2, non 4. Quindi il polinomio minimo è $x^2 + s^2 + t^2$, che in caratteristica 2 è uguale a $(x + s + t)^2$.
:::

## Esercizi

::: solution exr:sepn-multiple-roots
$f' = 4x^3 - 6x^2 + 2 = 2(x - 1)^2(2x + 1)$. Il massimo comune divisore è $(x - 1)^2$, poiché $f(-\frac12) = \frac{1}{16} + \frac14 - 1 - 1 \neq 0$. Quindi l'unica radice multipla è 1, e per il punto 4 del @thm:sepn-multiple-root ha molteplicità 3. Dividendo, $f = (x - 1)^3(x + 1)$. La radice $-1$ è semplice.
:::

::: solution exr:sepn-f3-cubic
$f' = 3x^2 + 1 = 1$, quindi $f$ è separabile. Poiché $f(1) = 3 = 0$, $f$ ha la radice 1 e non è irriducibile. La divisione dà $f = (x - 1)(x^2 + x + 2)$. Il polinomio di secondo grado non ha radici in $\mathbb{F}_3$: i suoi valori in 0, 1, 2 sono 2, 1, 2. Quindi la scomposizione in irriducibili è $(x - 1)(x^2 + x + 2)$.
:::

::: solution exr:sepn-sqrt23-normal
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ è il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$, quindi è normale per il @thm:sepn-normal-splitting, e separabile per il @thm:sepn-char-zero. Un'immersione in $\mathbb{C}$ manda $\sqrt 2$ in $\pm\sqrt 2$ e $\sqrt 3$ in $\pm\sqrt 3$, e tutte e quattro le scelte si realizzano per il @thm:sepn-embeddings, poiché $[L : \mathbb{Q}] = 4$. Tutte e quattro le immagini sono $L$, quindi $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4 = [L : \mathbb{Q}]$, come prevede la @prop:sepn-aut-equality.
:::

::: solution exr:sepn-derivatives
Su $\mathbb{F}_5$, $(x^{10} + x^5 + 1)' = 10x^9 + 5x^4 = 0$. Quindi $\gcd(f, f') = f$, e $f$ non è separabile; infatti $f = (x^2 + x + 1)^5$. Su $\mathbb{F}_3$, $(x^6 + x^3 + x)' = 6x^5 + 3x^2 + 1 = 1$, quindi il polinomio è separabile. Su $\mathbb{F}_2$, $(x^4 + x^2)' = 4x^3 + 2x = 0$, e $x^4 + x^2 = x^2(x + 1)^2$ non è separabile.
:::

::: solution exr:sepn-artin-schreier
$f' = px^{p-1} - 1 = -1$, quindi $\gcd(f, f') = 1$ e $f$ è separabile. Se $f(\alpha) = 0$, allora per la @prop:idom-frobenius-hom
$$ (\alpha + 1)^p - (\alpha + 1) - 1 = \alpha^p + 1 - \alpha - 1 - 1 = f(\alpha) = 0 . $$
Per induzione $\alpha + k$ è una radice per $k = 0, 1, \dots, p - 1$. Questi $p$ elementi sono distinti, e $f$ ha grado $p$, quindi sono tutte le radici.
:::

::: solution exr:sepn-primitive-i-fourth-root
$x^4 - 2$ è irriducibile per il criterio di Eisenstein, quindi $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$. Poiché $\mathbb{Q}(\alpha) \subset \mathbb{R}$, $i \notin \mathbb{Q}(\alpha)$, e $[L : \mathbb{Q}(\alpha)] = 2$. Quindi $[L : \mathbb{Q}] = 8$.

$L$ è il campo di spezzamento di $x^4 - 2$, quindi ha 8 automorfismi per la @prop:sepn-aut-equality. Ciascuno manda $\alpha$ in un qualche $i^a\alpha$ e $i$ in $\pm i$, e ci sono 8 coppie di questo tipo, quindi tutte si realizzano. Le immagini di $\gamma = \alpha + i$ sono gli otto numeri $i^a\alpha \pm i$. Se $i^a\alpha + \varepsilon i = i^{a'}\alpha + \varepsilon' i$ con $a \neq a'$, allora $\alpha = (\varepsilon' - \varepsilon)i/(i^a - i^{a'}) \in \mathbb{Q}(i)$, il che è falso poiché $\alpha$ ha grado 4. Quindi $a = a'$ e $\varepsilon = \varepsilon'$. Gli otto valori sono radici distinte di $m_\gamma$, quindi $[\mathbb{Q}(\gamma) : \mathbb{Q}] = 8$ e $L = \mathbb{Q}(\gamma)$. Il pacchetto trova $m_\gamma = x^8 + 4x^6 + 2x^4 + 28x^2 + 1$.
:::

::: solution exr:sepn-degree-two
La normalità è il punto 4 dell'@ex:sepn-normal-examples. Sia la caratteristica diversa da 2, e $m_\alpha = x^2 + bx + c$. La sua derivata $2x + b$ non è 0, quindi $m_\alpha$ è separabile per il @thm:sepn-char-zero. Ogni elemento di $L = K(\alpha)$ appartiene a un campo generato da un elemento separabile, quindi $L/K$ è separabile per il @cor:sepn-separable-tower. Completando il quadrato, $\delta = \alpha + \frac b2$ ha $\delta^2 = \frac{b^2}{4} - c = d \in K$, e $L = K(\delta) = K(\sqrt d)$. In caratteristica 2, sia $K = \mathbb{F}_2(t)$ e $L = K(\beta)$ con $\beta^2 = t$. Per l'@ex:sepn-xp-t con $p = 2$, $x^2 - t$ è irriducibile e inseparabile, quindi $L/K$ ha grado 2 e non è separabile.
:::

::: solution exr:sepn-normal-closure-fourth-root
Sia $\alpha = \sqrt[4]{2}$. Il polinomio minimo è $x^4 - 2$, quindi la costruzione dopo la @def:sepn-normal-closure dà $M = \mathbb{Q}(\alpha, i\alpha, -\alpha, -i\alpha) = \mathbb{Q}(\alpha, i)$. Per l'@exr:sepn-primitive-i-fourth-root ha grado 8. Ci sono 4 immersioni di $\mathbb{Q}(\alpha)$ in $M$, una per ciascuna radice di $x^4 - 2$, e 2 automorfismi di $\mathbb{Q}(\alpha)$, per le radici $\pm\alpha$ che vi appartengono.
:::

::: solution exr:sepn-squarefree-compute
Il test `TestExerciseSquareFree` verifica entrambe le risposte. Su $\mathbb{Q}$ l'elenco è $x - 2$, $x + 1$, $x - 1$:
$$ x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2 = (x - 2)(x + 1)^2(x - 1)^3 . $$
Su $\mathbb{F}_3$ il polinomio ha derivata 0, quindi il ciclo non trova nulla, e la radice $p$-esima è $h = x^3 + x^2 + 2x + 2 = (x + 1)(x^2 - 1) = (x + 1)^2(x + 2)$. Allora
$$ x^9 + x^6 + 2x^3 + 2 = h^3 = (x + 1)^6(x + 2)^3 , $$
e l'applicazione restituita è $\{3 \mapsto x + 2,\ 6 \mapsto x + 1\}$.
:::

::: solution exr:sepn-lean-separable
```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  exact Polynomial.separable_X_pow_sub_C (2 : ℚ) (by norm_num) (by norm_num)
```
Il primo `norm_num` dimostra $(3 : \mathbb{Q}) \neq 0$ e il secondo $(2 : \mathbb{Q}) \neq 0$. In caratteristica 3 il primo fatto non vale, e così pure la conclusione del lemma: lì $x^3 - 2 = (x + 1)^3$.
:::

::: solution exr:sepn-higher-multiplicity
Scrivi $f = (x - \alpha)^mg$ con $g(\alpha) \neq 0$. Come nel @thm:sepn-multiple-root,
$$ f' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
Quindi la molteplicità è almeno $m - 1$. Se $p \nmid m$, il secondo fattore è $m\,g(\alpha) \neq 0$ in $\alpha$, e la molteplicità è esattamente $m - 1$. Se $p \mid m$, allora $mg = 0$ e $f' = (x - \alpha)^mg'$, quindi la molteplicità è almeno $m$. Come esempio, prendi $f = x^p + x^{2p+1}$ su $\mathbb{F}_p$. La radice 0 ha molteplicità $p$, e $f' = (2p + 1)x^{2p} = x^{2p}$ ha la radice 0 con molteplicità $2p > p$.
:::

::: solution exr:sepn-normal-embeddings
Ogni polinomio minimo $m_\alpha$ con $\alpha \in L$ ha la radice $\alpha$ in $M$, quindi si spezza su $M$, e $M$ è un campo come nella @sec:sepn-embeddings.

Supponiamo che $L/K$ sia normale e sia $\sigma$ una $K$-immersione. Per $\alpha \in L$, $\sigma(\alpha)$ è una radice di $m_\alpha$ e queste radici appartengono a $L$. Quindi $\sigma(L) \subseteq L$ ed entrambi i campi hanno grado $[L : K]$, dunque $\sigma(L) = L$.

Supponiamo che ogni $\sigma$ abbia $\sigma(L) = L$. Sia $\alpha \in L$ e sia $\beta \in M$ una radice di $m_\alpha$. Per il @thm:splf-extension esiste una $K$-immersione $K(\alpha) \to M$ con $\alpha \mapsto \beta$. Essa si estende a qualche $\sigma \colon L \to M$, poiché nella dimostrazione del @thm:sepn-embeddings ogni passo ammette almeno un'estensione. Allora $\beta = \sigma(\alpha) \in \sigma(L) = L$. Dunque $m_\alpha$ si spezza su $L$ e $L/K$ è normale.
:::

::: solution exr:sepn-bad-c
Supponiamo $\omega^a\theta + c\omega^b = \omega^{a'}\theta + c\omega^{b'}$ con $(a, b) \neq (a', b')$. Se $b = b'$, allora $a \neq a'$ e $\theta(\omega^a - \omega^{a'}) = 0$, impossibile. Quindi $b \neq b'$, e $\omega^b - \omega^{b'} = \pm(\omega - \omega^2) = \pm i\sqrt 3$. Allora
$$ c = \theta\,\frac{\omega^{a'} - \omega^a}{\omega^b - \omega^{b'}} . $$
Per $a = a'$ si ha $c = 0$. Per $a \neq a'$, il numeratore è uno tra $\pm(1 - \omega)$, $\pm(1 - \omega^2)$, $\pm(\omega - \omega^2)$, ciascuno di valore assoluto $\sqrt 3$. I quozienti sono le sei radici seste dell'unità; per esempio $(1 - \omega)/(i\sqrt 3) = \omega^2$. Quindi i valori problematici sono $c = 0$ e $c = \zeta\theta$ con $\zeta^6 = 1$, sette in totale. Se $\zeta\theta$ fosse razionale, allora $\theta \in \mathbb{Q}(\omega)$, che ha grado 2, mentre $\theta$ ha grado 3. Quindi $c = 0$ è l'unico valore problematico razionale, e per $c \in \mathbb{Q}$ non nullo i sei coniugati di $\theta + c\omega$ sono distinti. Come nell'@ex:sepn-cbrt2-omega-primitive, $\theta + c\omega$ è allora un elemento primitivo.
:::

::: solution exr:sepn-infinitely-many
Sia $c \neq c'$ in $K$ e supponiamo $F = K(s + ct) = K(s + c't)$. Allora $(c - c')t = (s + ct) - (s + c't) \in F$, quindi $t \in F$, e allora $s \in F$. Quindi $F = L$. Ma $[F : K] \leq p$ per la dimostrazione della @prop:sepn-no-primitive, mentre $[L : K] = p^2$. Questa contraddizione mostra che i campi $K(s + ct)$ sono distinti a coppie. Il campo $K$ è infinito, poiché contiene $\mathbb{F}_p[s^p]$, quindi ce ne sono infiniti, tutti compresi tra $K$ e $L$.
:::

::: solution exr:sepn-perfect-extension
Per $\alpha \in L$, $m_\alpha$ è irriducibile sul campo perfetto $K$, quindi è separabile, e $\alpha$ è separabile.

Sia $L/K$ finita. In caratteristica 0, $L$ è perfetto per il @thm:sepn-perfect-fields. In caratteristica $p$, sia $L^p = \{a^p : a \in L\}$. È un sottocampo di $L$, l'immagine dell'applicazione di Frobenius, e contiene $K^p = K$. L'applicazione di Frobenius è un isomorfismo $L \to L^p$ che manda $K$ su $K^p = K$. Quindi una base di $L$ su $K$ viene mandata in una base di $L^p$ su $K$, e $[L^p : K] = [L : K]$. Poiché $K \subseteq L^p \subseteq L$, la legge della torre dà $L^p = L$. Quindi l'applicazione di Frobenius di $L$ è suriettiva, e $L$ è perfetto per il @thm:sepn-perfect-fields.
:::

::: solution exr:sepn-steinitz
Se $L = K(\gamma)$, allora per l'@exr:sepn-artin ogni campo intermedio è generato dai coefficienti di un divisore monico di $m_{\gamma, K}$ in $L[x]$. I divisori di questo tipo sono in numero finito, quindi lo sono anche i campi intermedi.

Supponiamo che $L/K$ abbia un numero finito di campi intermedi. Se $K$ è finito, lo è anche $L$, e $L^\times$ è ciclico (@prop:fab-field-cyclic), quindi $L$ è semplice. Sia $K$ infinito. Un'estensione finita è $K(\alpha_1, \dots, \alpha_n)$, quindi per induzione basta mostrare che $K(\alpha, \beta)$ è semplice. I campi $K(\alpha + c\beta)$ per $c \in K$ sono campi intermedi, finiti in numero, mentre $K$ è infinito. Quindi $K(\alpha + c\beta) = K(\alpha + c'\beta) = F$ per un qualche $c \neq c'$. Allora $(c - c')\beta \in F$, quindi $\beta \in F$ e $\alpha \in F$. Così $K(\alpha, \beta) = F = K(\alpha + c\beta)$. È un risultato di Steinitz [@steinitz1910].
:::

::: solution exr:sepn-artin
I coefficienti di $g$ appartengono a $E$, quindi $E_0 \subseteq E$. Il polinomio $g$ appartiene a $E_0[x]$, ha la radice $\gamma$, ed è irriducibile su $E$, quindi è irriducibile sul campo più piccolo $E_0$. Quindi $g = m_{\gamma, E_0}$. Poiché $L = E_0(\gamma) = E(\gamma)$, il @thm:fext-degree-minpoly dà $[L : E_0] = \deg g = [L : E]$. Per la legge della torre $[E : E_0] = 1$, e $E = E_0$.

Quindi $E \mapsto m_{\gamma, E}$ è iniettiva sui campi intermedi, poiché $E$ si ricava dai coefficienti. Ciascun $m_{\gamma, E}$ divide $m_{\gamma, K}$ in $E[x]$, quindi è un divisore monico di $m_{\gamma, K}$ in $L[x]$. Su un campo di spezzamento di $m_{\gamma, K}$ questi sono prodotti di alcuni dei fattori lineari, finiti in numero. Artin [@artin1944] usa questo conteggio, con il viceversa di Steinitz, per dimostrare il teorema dell'elemento primitivo.
:::
