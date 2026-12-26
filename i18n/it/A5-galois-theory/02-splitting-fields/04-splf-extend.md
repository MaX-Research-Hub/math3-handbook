---
title: Estensione di isomorfismi
source: content/A5-galois-theory/02-splitting-fields/04-splf-extend.md
source_hash: "b35f6c40"
translator: agent
reviewed_by: ""
---

Nella @sec:splf-roots abbiamo trovato un isomorfismo $\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$ che manda $\theta = \sqrt[3]{2}$ in $\omega\theta$. Fissa $\mathbb{Q}$ e sposta una radice di $x^3 - 2$ in un'altra. Questa sezione rende generale la costruzione. Si parte da un isomorfismo $\sigma \colon K \to K'$ dei campi di base, che non deve essere l'identità.

## Polinomi e isomorfismi

Sia $\sigma \colon K \to K'$ un isomorfismo di campi. Per $f = \sum a_i x^i \in K[x]$ poniamo
$$ f^\sigma = \sum \sigma(a_i)\, x^i \in K'[x] . $$
L'applicazione $f \mapsto f^\sigma$ è l'omomorfismo di anelli $K[x] \to K'[x]$ che estende $\sigma$ e manda $x$ in $x$ (@prop:pring-universal). La sua inversa è $g \mapsto g^{\sigma^{-1}}$, quindi è un isomorfismo di anelli. Conserva i gradi e i coefficienti direttori, e manda polinomi irriducibili in polinomi irriducibili, poiché da una scomposizione di $f^\sigma$ se ne ricava una di $f$. Se $\sigma$ è l'identità, $f^\sigma = f$.

::: theorem thm:splf-extension (Estensione di un isomorfismo a un'estensione semplice)
Sia $\sigma \colon K \to K'$ un isomorfismo di campi. Sia $\alpha$ algebrico su $K$ con polinomio minimo $m$, e sia $\alpha'$ una radice di $m^\sigma$ in un'estensione di $K'$. Esiste allora un unico isomorfismo
$$ \tau \colon K(\alpha) \to K'(\alpha') $$
tale che $\tau(c) = \sigma(c)$ per $c \in K$ e $\tau(\alpha) = \alpha'$. Inoltre, sia $M$ un'estensione di $K'$. Gli omomorfismi $K(\alpha) \to M$ che coincidono con $\sigma$ su $K$ corrispondono biunivocamente alle radici distinte di $m^\sigma$ in $M$. Quindi ce ne sono al più $\deg m = [K(\alpha) : K]$.
:::

::: proof
Il polinomio $m^\sigma$ è monico e irriducibile, e ha la radice $\alpha'$. Quindi è il polinomio minimo di $\alpha'$ su $K'$ (@prop:fext-minpoly-unique). Ora componiamo tre isomorfismi:
$$ K(\alpha) \longrightarrow K[x]/(m) \longrightarrow K'[x]/(m^\sigma) \longrightarrow K'(\alpha') . $$
Il primo è l'inverso di $f + (m) \mapsto f(\alpha)$, e il terzo è $g + (m^\sigma) \mapsto g(\alpha')$ (@thm:fext-simple-structure). Quello centrale è $f + (m) \mapsto f^\sigma + (m^\sigma)$. È ben definito e biettivo perché $f \mapsto f^\sigma$ è un isomorfismo di anelli che manda l'ideale $(m)$ sull'ideale $(m^\sigma)$. La composizione $\tau$ manda $c \in K$ in $\sigma(c)$ e $\alpha$ in $\alpha'$.

Ogni elemento di $K(\alpha)$ è della forma $\sum_{i<n} c_i\alpha^i$ con $c_i \in K$. Un omomorfismo $\rho$ che coincide con $\sigma$ su $K$ lo manda in $\sum \sigma(c_i)\rho(\alpha)^i$. Quindi il valore $\rho(\alpha)$ determina $\rho$, e questo dimostra che $\tau$ è unico. Tale valore è una radice di $m^\sigma$, poiché $0 = \rho(m(\alpha)) = m^\sigma(\rho(\alpha))$. Viceversa, ogni radice $\alpha'$ di $m^\sigma$ in $M$ dà un omomorfismo di questo tipo, per la prima parte. Quindi gli omomorfismi corrispondono alle radici distinte di $m^\sigma$ in $M$, e queste sono al più $\deg m^\sigma = \deg m$.
:::

::: lean thm:splf-extension
:::

La @fig:splf-extend rappresenta il teorema come un quadrato. Le linee verticali sono le inclusioni, e le frecce orizzontali sono $\sigma$ in basso e la sua estensione $\tau$ in alto.

::: figure fig:splf-extend {fig=a5-splf-extend width=0.8}
Estensione di $\sigma \colon K \to K'$ a $\tau \colon K(\alpha) \to K'(\alpha')$. Il polinomio minimo $m$ di $\alpha$ va in $m^\sigma$, e $\alpha$ può andare in qualsiasi radice $\alpha'$ di $m^\sigma$. Ogni scelta di $\alpha'$ dà esattamente un $\tau$.
:::

::: example ex:splf-cbrt2-embeddings (Tre applicazioni da Q(∛2))
Sia $K = K' = \mathbb{Q}$, $\sigma$ l'identità, $\alpha = \theta = \sqrt[3]{2}$ e $M = \mathbb{C}$. Il polinomio $m^\sigma = x^3 - 2$ ha tre radici distinte in $\mathbb{C}$, quindi esistono esattamente tre omomorfismi $\mathbb{Q}(\theta) \to \mathbb{C}$. Mandano $\theta$ in $\theta$, $\omega\theta$ e $\omega^2\theta$. Solo il primo ha immagine in $\mathbb{R}$. Con $M = \mathbb{R}$ c'è un solo omomorfismo, poiché $x^3 - 2$ ha una sola radice reale.
:::

::: example ex:splf-sqrt2-sqrt3-extend (Estensione di un coniugio)
Sia $K = K' = \mathbb{Q}(\sqrt 2)$ e sia $\sigma$ il coniugio $a + b\sqrt 2 \mapsto a - b\sqrt 2$. È un isomorfismo, poiché $\sqrt 2$ e $-\sqrt 2$ sono entrambi radici di $x^2 - 2$ (@thm:splf-extension su $\mathbb{Q}$). Il polinomio minimo di $\sqrt 3$ su $K$ è $x^2 - 3$, poiché $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$, e $(x^2 - 3)^\sigma = x^2 - 3$. Le sue radici $\pm\sqrt 3$ danno due estensioni di $\sigma$ a $\mathbb{Q}(\sqrt 2, \sqrt 3)$:
$$ \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto \sqrt 3 \qquad\text{e}\qquad \sqrt 2 \mapsto -\sqrt 2, \ \sqrt 3 \mapsto -\sqrt 3 . $$
Con le due estensioni dell'identità di $K$, si ottengono quattro applicazioni $\mathbb{Q}(\sqrt 2, \sqrt 3) \to \mathbb{Q}(\sqrt 2, \sqrt 3)$ che fissano $\mathbb{Q}$. La @sec:splf-automorphisms mostra che non ce ne sono altre.
:::

::: pitfall pit:splf-root-of-image (L'immagine deve essere una radice del polinomio immagine)
L'elemento $\alpha'$ deve essere una radice di $m^\sigma$, non di $m$. Sia $K = \mathbb{Q}(\sqrt 2)$, $\sigma$ il coniugio e $\alpha$ una radice di $m = x^2 - \sqrt 2$. Allora $m^\sigma = x^2 + \sqrt 2$. Un'estensione di $\sigma$ deve mandare $\alpha$ in una radice quadrata di $-\sqrt 2$, non in $\pm\alpha$. Mandare $\alpha \mapsto \alpha$ darebbe $\sigma(\sqrt 2) = \sigma(\alpha^2) = \alpha^2 = \sqrt 2$, una contraddizione.
:::

::: check chk:splf-extend
1. Quanti omomorfismi $\mathbb{Q}(\sqrt[4]{2}) \to \mathbb{C}$ esistono? Quanti hanno immagine in $\mathbb{R}$?
2. Sia $\sigma$ il coniugio complesso su $\mathbb{C}$ e $f = x^2 - ix - 1$. Calcola $f^\sigma$.
3. Quanti omomorfismi $\mathbb{F}_4 \to \mathbb{F}_4$ fissano $\mathbb{F}_2$?
:::
