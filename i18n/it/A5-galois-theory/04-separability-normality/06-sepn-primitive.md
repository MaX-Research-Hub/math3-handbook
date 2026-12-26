---
title: Il teorema dell'elemento primitivo
source: content/A5-galois-theory/04-separability-normality/06-sepn-primitive.md
source_hash: "cccff2b7"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha mostrato che $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$ (@prop:fext-sqrt2-sqrt3). Un campo generato da due elementi si è rivelato generato da uno solo. Questa sezione mostra che ciò accade sempre per le estensioni finite separabili. Le estensioni semplici sono le più facili da trattare, poiché $K(\gamma) \cong K[x]/(m_\gamma)$ (@thm:fext-simple-structure).

Sia $L/K$ un'estensione. Un elemento $\gamma \in L$ con $L = K(\gamma)$ è un **elemento primitivo** di $L/K$.

## Il teorema

::: theorem thm:sepn-primitive-element (Teorema dell'elemento primitivo)
Ogni estensione finita separabile $L/K$ ammette un elemento primitivo. Più precisamente, sia $L = K(\alpha, \beta)$ finita con $\beta$ separabile su $K$ e sia $K$ infinito. Allora $L = K(\alpha + c\beta)$ per tutti tranne un numero finito di $c \in K$.
:::

::: lean thm:sepn-primitive-element
:::

Questo è il **teorema dell'elemento primitivo**. Nella seconda parte solo $\beta$ deve essere separabile; $\alpha$ può essere un qualsiasi elemento algebrico.

::: proof
Sia $K$ finito. Allora $L$ è finito e il suo gruppo $L^\times$ degli elementi non nulli è ciclico per la @prop:fab-field-cyclic. Un generatore $\gamma$ di $L^\times$ dà $L = K(\gamma)$, poiché ogni elemento non nullo di $L$ è una potenza di $\gamma$.

Sia ora $K$ infinito e $L = K(\alpha, \beta)$ con $\beta$ separabile. Sia $f = m_\alpha$ e $g = m_\beta$ su $K$ e sia $M$ un'estensione di $L$ in cui $f$ e $g$ si spezzano. Siano $\alpha = \alpha_1, \dots, \alpha_r$ le radici di $f$ in $M$ e $\beta = \beta_1, \dots, \beta_s$ quelle di $g$. Sono distinte, poiché $g$ è separabile. Per $j \neq 1$ e ogni $i$, l'equazione $\alpha_i + c\beta_j = \alpha + c\beta$ ha al più una soluzione $c$, cioè
$$ c = \frac{\alpha_i - \alpha}{\beta - \beta_j} . $$
Quindi al più $r(s - 1)$ elementi $c \in K$ vanno esclusi. Poiché $K$ è infinito, possiamo scegliere $c \in K$ che li eviti tutti.

Poniamo $\gamma = \alpha + c\beta$ ed $E = K(\gamma)$, così $E \subseteq L$. Il polinomio $h(x) = f(\gamma - cx)$ ha coefficienti in $E$. Ha per radice $\beta$, poiché $h(\beta) = f(\alpha) = 0$. Per $j \neq 1$, il numero $\gamma - c\beta_j$ non è nessuno degli $\alpha_i$, per la scelta di $c$, quindi $h(\beta_j) \neq 0$. Dunque $\beta$ è l'unica radice comune di $h$ e $g$ in $M$. Poiché $g$ ha radici distinte, $\gcd(h, g) = x - \beta$ in $M[x]$.

Sia $h$ sia $g$ appartengono a $E[x]$ e, per il @thm:sepn-multiple-root, punto 2, il loro massimo comune divisore è lo stesso in $E[x]$ e in $M[x]$. Quindi $x - \beta \in E[x]$ e $\beta \in E$. Allora $\alpha = \gamma - c\beta \in E$ e $L = K(\alpha, \beta) \subseteq E$. Dunque $L = K(\gamma)$.

Infine sia $L/K$ finita e separabile con $K$ infinito. Scriviamo $L = K(\alpha_1, \dots, \alpha_n)$ con ogni $\alpha_i$ separabile. Usando la seconda parte $n - 1$ volte: $K(\alpha_1, \alpha_2) = K(\gamma_2)$, poi $K(\gamma_2, \alpha_3) = K(\gamma_3)$, e così via fino a $L = K(\gamma_n)$.
:::

La dimostrazione è costruttiva. I valori di $c$ da escludere sono quelli per cui due dei numeri $\alpha_i + c\beta_j$ coincidono. La @fig:sepn-primitive disegna questi numeri per $\sqrt 2$ e $\sqrt 3$ come rette in $c$.

::: figure fig:sepn-primitive {fig=a5-sepn-primitive width=0.95}
I quattro valori $\pm\sqrt 2 \pm c\sqrt 3$ come rette in $c$, disegnate con altezza ridotta. Le rette con lo stesso segno di $\sqrt 3$ sono parallele. Si intersecano in $c = 0$ e in $c = \pm\sqrt{2/3} \approx \pm 0.816$. Per $c = 1$ i quattro valori sono distinti, quindi $\sqrt 2 + \sqrt 3$ ha quattro coniugati e grado 4.
:::

::: example ex:sepn-sqrt23-primitive (Un elemento primitivo di Q(√2, √3))
Siano $\alpha = \sqrt 2$ e $\beta = \sqrt 3$. I valori da escludere risolvono $\alpha_i + c\beta_j = \sqrt 2 + c\sqrt 3$ con $\beta_j = -\sqrt 3$. Sono $c = 0$, per $\alpha_i = \sqrt 2$, e $c = -\sqrt 2/\sqrt 3$, per $\alpha_i = -\sqrt 2$. Il secondo è irrazionale. Quindi ogni $c \in \mathbb{Q}$ non nullo funziona e $\gamma = \sqrt 2 + \sqrt 3$ è un elemento primitivo. Il suo polinomio minimo è $x^4 - 10x^2 + 1$ (@ex:fext-minpoly-sqrt23).

La dimostrazione ci dice anche come ricavare $\sqrt 2$ e $\sqrt 3$ da $\gamma$. Qui $\gamma^3 = 11\sqrt 2 + 9\sqrt 3$, quindi
$$ \sqrt 2 = \tfrac12(\gamma^3 - 9\gamma) , \qquad \sqrt 3 = \tfrac12(11\gamma - \gamma^3) . $$
:::

Un elemento primitivo «vede» ogni campo intermedio. Se $K \subseteq E \subseteq K(\gamma)$, allora il polinomio minimo $m_{\gamma, E}$ divide $m_{\gamma, K}$ e l'@exr:sepn-artin mostra che $E$ è generato su $K$ dai suoi coefficienti. La @fig:sepn-primitive-lattice etichetta il reticolo di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ in questo modo. Poiché $m_{\gamma, K}$ ha un numero finito di divisori monici, un'estensione semplice ha un numero finito di campi intermedi.

::: figure fig:sepn-primitive-lattice {fig=a5-sepn-primitive-lattice width=0.95}
I campi intermedi di $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, ciascuno etichettato con il polinomio minimo di $\gamma = \sqrt 2 + \sqrt 3$ su di esso. Ogni polinomio divide $x^4 - 10x^2 + 1$ su $L$ e i suoi coefficienti generano il campo: $\sqrt 2$ per $x^2 - 2\sqrt 2x - 1$, $\sqrt 3$ per $x^2 - 2\sqrt 3x + 1$ e $\sqrt 6$ per $x^2 - (5 + 2\sqrt 6)$.
:::

::: example ex:sepn-cbrt2-omega-primitive (Un elemento primitivo di Q(∛2, ω))
Sia $\theta = \sqrt[3]{2}$ e $L = \mathbb{Q}(\theta, \omega)$, di grado 6. Proviamo con $\gamma = \theta + \omega$, cioè con $c = 1$. I sei automorfismi di $L$ (@prop:splf-cbrt2-s3) mandano $\gamma$ in $\omega^a\theta + \omega^b$ con $a \in \{0, 1, 2\}$ e $b \in \{1, 2\}$. Questi sei valori sono distinti. Se $\omega^a\theta + \omega^b = \omega^{a'}\theta + \omega^{b'}$ con $a \neq a'$, allora $\theta \in \mathbb{Q}(\omega)$, il che è impossibile poiché $3 \nmid 2$. Quindi $a = a'$ e allora $b = b'$. Ogni valore è una radice di $m_\gamma$ (@prop:splf-roots-permuted), quindi $m_\gamma$ ha grado 6 e $L = \mathbb{Q}(\gamma)$.

Per trovare $m_\gamma$, osserviamo che $(\gamma - \omega)^3 = 2$. Moltiplichiamo $(x - \omega)^3 - 2$ per il suo coniugato $(x - \omega^2)^3 - 2$. Con $(x - \omega)(x - \omega^2) = x^2 + x + 1$ e $(x - \omega)^3 + (x - \omega^2)^3 = 2x^3 + 3x^2 - 3x - 2$, si ottiene
$$ m_\gamma = (x^2 + x + 1)^3 - 2(2x^3 + 3x^2 - 3x - 2) + 4 = x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9 . $$
:::

## La ricerca di c

Su $\mathbb{Q}$ la dimostrazione fornisce un metodo di ricerca: prova $c = 1, 2, 3, \dots$ e fermati quando $\alpha + c\beta$ ha grado $[L : \mathbb{Q}]$. Il pacchetto calcola il polinomio minimo con `numfield` del Capitolo 1, tramite la prima dipendenza lineare tra le potenze di $\gamma$.

::: algorithm alg:sepn-primitive-search (Ricerca di un elemento primitivo)
1. per $c = 1, 2, \dots$:
2. | $\gamma \gets \alpha + c\beta$ in $\mathbb{Q}[x, y]/(f(x), g(y))$
3. | $m \gets$ il polinomio minimo di $\gamma$
4. | se $\deg m = \deg f \cdot \deg g$: restituisci $c$ e $m$
:::

```go file=examples/A5/separable/separable.go region=primitive
m, n, err := SumMinPoly(f, g, c)
if err != nil {
    return 0, nil, err
}
if m.Degree() == n { // [Q(gamma) : Q] = [Q(alpha, beta) : Q]
    return c, m, nil
}
```

L'algoritmo suppone che $[L : \mathbb{Q}] = \deg f \cdot \deg g$, il che vale quando i gradi sono coprimi, come negli esempi di questa sezione. Per $\sqrt 2$ e $\sqrt 3$, e per $\sqrt[3]{2}$ e $\omega$, si ferma a $c = 1$ con i polinomi trovati sopra. La teoria dice che al più $r(s - 1)$ valori di $c$ falliscono, quindi la ricerca termina dopo al più $r(s - 1) + 1$ tentativi.

## Senza separabilità

Il teorema non vale per le estensioni inseparabili. L'esempio più piccolo richiede due variabili.

::: proposition prop:sepn-no-primitive (Un'estensione senza elemento primitivo) {lean="none: the statement is about the field of rational functions in two variables over F_p, and the degree computation in Lean is long and left to a later pass"}
Sia $L = \mathbb{F}_p(s, t)$ il campo delle funzioni razionali in due variabili su $\mathbb{F}_p$ e $K = \mathbb{F}_p(s^p, t^p)$. Allora $[L : K] = p^2$ e $L \neq K(\gamma)$ per ogni $\gamma \in L$.
:::

::: proof
Ogni $\gamma \in L$ soddisfa $\gamma^p \in K$. Infatti $\gamma = a/b$ con $a, b \in \mathbb{F}_p[s, t]$ e $\gamma^p = a^p/b^p$. L'elevamento alla $p$-esima potenza è un omomorfismo di anelli (@prop:idom-frobenius-hom) e fissa $\mathbb{F}_p$. Quindi $a^p$ e $b^p$ sono polinomi in $s^p$ e $t^p$. Così $\gamma$ è una radice di $x^p - \gamma^p \in K[x]$ e $[K(\gamma) : K] \leq p$.

Inoltre $[L : K] = p^2$. Il campo $L = K(s, t)$ è generato su $K$ dai $p^2$ monomi $s^it^j$ con $0 \leq i, j < p$, poiché $s^p, t^p \in K$. Essi sono linearmente indipendenti. Supponiamo che $\sum c_{ij}s^it^j = 0$ con $c_{ij} \in K$, non tutti nulli. Moltiplicando per un denominatore comune, possiamo supporre che ogni $c_{ij} \in \mathbb{F}_p[s^p, t^p]$. Ogni monomio $s^at^b$ in $c_{ij}s^it^j$ ha $a \equiv i$ e $b \equiv j$ modulo $p$. Quindi i termini relativi a coppie $(i, j)$ diverse non possono annullarsi, e ogni $c_{ij}s^it^j$ è nullo: una contraddizione.

Dunque ogni $K(\gamma)$ ha grado al più $p < p^2 = [L : K]$ e nessun $\gamma$ è un elemento primitivo.
:::

Qui $s$ è una radice di $x^p - s^p = (x - s)^p$, quindi $L/K$ non è separabile e il teorema non si applica. Steinitz dimostrò che un'estensione finita ammette un elemento primitivo esattamente quando ha un numero finito di campi intermedi (@exr:sepn-steinitz). L'estensione della proposizione ne ha infiniti, i campi $K(s + ct)$ per $c \in K$ (@exr:sepn-infinitely-many). Mathlib enuncia il teorema come `Field.exists_primitive_element`.

::: check chk:sepn-primitive
1. Per $\alpha = \sqrt 2$ e $\beta = \sqrt 5$, quali $c \in \mathbb{Q}$ non danno un elemento primitivo $\alpha + c\beta$?
2. Dimostra che $\sqrt 2 \in \mathbb{Q}(\sqrt 2 + \sqrt 3)$ calcolando $\gamma^3$ per $\gamma = \sqrt 2 + \sqrt 3$.
3. Nella @prop:sepn-no-primitive con $p = 2$, qual è il polinomio minimo di $s + t$ su $K$?
:::
