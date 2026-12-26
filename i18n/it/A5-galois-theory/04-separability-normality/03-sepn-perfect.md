---
title: Campi perfetti
source: content/A5-galois-theory/04-separability-normality/03-sepn-perfect.md
source_hash: "24860c66"
translator: agent
reviewed_by: ""
---

Su $\mathbb{F}_p(t)$ un polinomio irriducibile può avere una radice multipla. I campi in cui ciò non accade mai sono quelli in cui la teoria di Galois funziona senza condizioni di separabilità.

::: definition def:sepn-perfect (Campo perfetto)
Un campo $K$ è un **campo perfetto** quando ogni polinomio irriducibile in $K[x]$ è separabile.
:::

::: lean def:sepn-perfect
:::

Per il @thm:sepn-char-zero ogni campo di caratteristica 0 è perfetto. In caratteristica $p$, l'@ex:sepn-xp-t ha costruito un polinomio inseparabile da un elemento $t$ che non ha radice $p$-esima. Questo è l'unico modo in cui un campo può non essere perfetto.

::: theorem thm:sepn-perfect-fields (Quali campi sono perfetti)
1. Ogni campo di caratteristica 0 è perfetto.
2. Un campo $K$ di caratteristica $p > 0$ è perfetto esattamente quando l'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ di $K$ è suriettiva, cioè quando ogni elemento di $K$ è una $p$-esima potenza.
3. Ogni campo finito è perfetto.
:::

::: proof
1. È il punto 2 del @thm:sepn-char-zero.

2. Supponiamo che $\operatorname{Fr}$ sia suriettiva e sia $f \in K[x]$ irriducibile e inseparabile. Per la @prop:sepn-inseparable-form, $f = \sum_k b_kx^{kp}$. Scegliamo $c_k \in K$ con $c_k^p = b_k$. L'elevamento alla $p$-esima potenza su $K[x]$ è un omomorfismo di anelli (@prop:idom-frobenius-hom), quindi
$$ f = \sum_k c_k^p(x^k)^p = \Bigl(\sum_k c_kx^k\Bigr)^p . $$
Allora $f$ è una $p$-esima potenza con $p \geq 2$ e non è irriducibile, una contraddizione. Dunque $K$ è perfetto.

Supponiamo ora che qualche $a \in K$ non sia una $p$-esima potenza. Il ragionamento dell'@ex:sepn-xp-t, con $a$ al posto di $t$, mostra che $x^p - a$ è irriducibile. Un fattore monico di grado $k$ con $1 \leq k \leq p - 1$ porterebbe una radice $\beta$ di $x^p - a$ in $K$, e allora $a = \beta^p$. Poiché $x^p - a$ ha derivata 0, è inseparabile e $K$ non è perfetto.

3. Un campo finito ha come caratteristica un primo $p$. Per la @prop:idom-frobenius-hom, punto 3, la sua applicazione di Frobenius è suriettiva, e si applica il punto 2.
:::

::: lean thm:sepn-perfect-fields
:::

Quindi $\mathbb{F}_p$, $\mathbb{F}_4$, $\mathbb{F}_9$ e ogni altro campo finito sono perfetti, mentre $\mathbb{F}_p(t)$ non lo è, poiché $t$ non ha radice $p$-esima. A4 ha incontrato lo stesso fatto dall'altro lato nel @pit:idom-frobenius-not-onto: l'applicazione di Frobenius di $\mathbb{F}_p(t)$ non raggiunge $t$.

::: example ex:sepn-f3-cubic (Un polinomio di terzo grado su un campo finito)
Su $\mathbb{F}_3$, il polinomio $f = x^3 - x + 1$ ha derivata $3x^2 - 1 = -1$. Quindi $f$ è separabile indipendentemente dal fatto che sia irriducibile. Infatti non ha radici in $\mathbb{F}_3$, poiché $f(0) = f(1) = f(2) = 1$, ed è quindi irriducibile. Per il @thm:sepn-perfect-fields avremmo potuto sapere che le sue radici sono distinte senza calcolare $f'$.
:::

## Separabilità in una torre

Sia $K \subseteq E \subseteq L$ con $L/K$ algebrica. Passare da $K$ a $E$ può solo aiutare un elemento a essere separabile.

::: proposition prop:sepn-tower (Separabilità in una torre)
Siano $K \subseteq E \subseteq L$ campi con $L/K$ algebrica.

1. Se $\alpha \in L$ è separabile su $K$, allora $\alpha$ è separabile su $E$.
2. Se $L/K$ è separabile, allora $L/E$ ed $E/K$ sono separabili.
:::

::: proof
1. Il polinomio minimo $m_{\alpha, K}$ sta in $E[x]$ e ha $\alpha$ come radice, quindi $m_{\alpha, E}$ lo divide. Le radici di $m_{\alpha, E}$ in un campo di spezzamento di $m_{\alpha, K}$ sono tra le radici di $m_{\alpha, K}$. Un divisore di un polinomio con radici distinte ha radici distinte.

2. Ogni elemento di $L$ è separabile su $K$, quindi su $E$ per il punto 1. Ogni elemento di $E$ appartiene a $L$, quindi è separabile su $K$.
:::

::: lean prop:sepn-tower
:::

Vale anche il viceversa: se $L/E$ ed $E/K$ sono separabili, allora lo è anche $L/K$. Il punto 1 non lo dà, poiché il polinomio minimo su $K$ di un elemento di $L$ è più grande di quello su $E$. Il @cor:sepn-separable-tower lo dimostra nella @sec:sepn-embeddings con un conteggio di immersioni.

::: pitfall pit:sepn-perfect-not-all (Perfetto è una proprietà del campo base)
Il fatto che $\mathbb{F}_p(t)$ non sia perfetto non rende ogni sua estensione inseparabile. L'estensione $\mathbb{F}_p(t)(\sqrt{t})$ per $p$ dispari è separabile, poiché $x^2 - t$ ha derivata $2x$ ed è coprimo con essa. La separabilità è una proprietà di ogni elemento, e solo i campi perfetti la garantiscono per tutte le estensioni algebriche.
:::

::: check chk:sepn-perfect
1. $\mathbb{F}_2(t^2)$ è perfetto? Trova un polinomio irriducibile e inseparabile su di esso.
2. Dimostra che $x^{p^n} - x$ su $\mathbb{F}_p$ e $x^4 + x + 1$ su $\mathbb{F}_2$ sono separabili.
3. Sia $\alpha = \sqrt[3]{2}$ ed $E = \mathbb{Q}(\sqrt[3]{2})$. Confronta $m_{\alpha, \mathbb{Q}}$ e $m_{\alpha, E}$.
:::
