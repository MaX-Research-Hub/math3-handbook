---
title: Funzioni su una superficie di Riemann
source: content/G6-riemann-surfaces/01-riemann-surfaces/04-rsurf-functions.md
source_hash: "e798a091"
translator: agent
reviewed_by: ""
---

Una carta trasforma una funzione su un pezzo di superficie di Riemann in una funzione su un insieme aperto di $\mathbb{C}$. Una proprietà che le applicazioni di transizione olomorfe conservano può quindi essere letta in qualsiasi carta. Questa sezione estende le funzioni olomorfe e meromorfe, il teorema d'identità e il principio del massimo, e determina tutte le funzioni meromorfe su $\mathbb{P}^1$ e su un toro.

## Funzioni olomorfe e meromorfe

::: definition def:rsurf-meromorphic (Funzioni olomorfe e meromorfe)
Sia $X$ una superficie di Riemann e $W \subseteq X$ un insieme aperto. Una funzione $f \colon W \to \mathbb{C}$ è *olomorfa* se $f \circ \varphi^{-1}$ è olomorfa su $\varphi(U \cap W)$ per ogni carta $\varphi \colon U \to V$ di $X$. Sia $P \subseteq X$ un insieme privo di punti di accumulazione in $X$. Una **funzione meromorfa su una superficie di Riemann** $X$ è una funzione olomorfa $f$ su $X \setminus P$ tale che $f \circ \varphi^{-1}$ abbia un polo in $\varphi(p)$ per ogni $p \in P$ e per ogni carta $\varphi$ in $p$. I punti di $P$ sono i poli di $f$.
:::

::: lean def:rsurf-meromorphic
:::

Basta verificare le carte di un solo atlante. Se $\psi$ è un'altra carta, allora $f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$ vicino a ogni punto, e l'applicazione di transizione è olomorfa. Per lo stesso motivo, un polo in una carta è un polo in ogni carta. Una funzione $f$ è meromorfa esattamente quando ogni punto ha una carta in cui $f$ è una [[meromorphic-function|funzione meromorfa]] nel senso di N5 (@def:laur-meromorphic). Un polo è un punto dove $|f(x)| \to \infty$ per $x \to p$, per il @thm:laur-pole-order.

Sia $f$ meromorfa vicino a $p$ e sia $z$ una carta centrata in $p$. Allora $f$ ha una serie di Laurent $f = \sum_{n \ge m} c_n z^n$ vicino a $p$, con $c_m \neq 0$ a meno che $f$ non sia identicamente $0$ vicino a $p$. L'ordine di $f$ in $p$ è
$$ \operatorname{ord}_p f = m , $$ {#eq:rsurf-order}
con $\operatorname{ord}_p 0 = \infty$. Se $m > 0$, allora $f$ ha uno zero di ordine $m$ in $p$ (@def:cif-order-of-zero). Se $m < 0$, ha un polo di ordine $-m$ (@def:laur-order). L'ordine non dipende dalla carta. Sia $w$ una seconda carta centrata in $p$, con $z = h(w)$ vicino a $p$. Allora $h(0) = 0$ e $h'(0) \neq 0$, quindi $h(w) = w k(w)$ con $k(0) \neq 0$. Scrivi $f = z^m g(z)$ con $g(0) \neq 0$. Nella carta $w$ si ha $f = w^m k(w)^m g(h(w))$ e gli ultimi due fattori non si annullano in $0$. Quindi anche nella carta $w$ l'ordine è $m$. Per due funzioni vale $\operatorname{ord}_p (fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$, poiché i termini dominanti si moltiplicano.

## Il teorema d'identità e il principio del massimo

::: proposition prop:rsurf-identity (Teorema d'identità)
Sia $X$ una superficie di Riemann e siano $f$ e $g$ olomorfe su $X$. Se $f = g$ su un insieme $E \subseteq X$ che ha un punto di accumulazione in $X$, allora $f = g$ su $X$.
:::

::: proof
Sia $A$ l'insieme dei punti $x \in X$ tali che $f = g$ su un intorno di $x$. È aperto per definizione. Sia $a$ un punto di accumulazione di $E$ e prendi una carta $\varphi \colon U \to D$ in $a$ su un disco. Le funzioni $f \circ \varphi^{-1}$ e $g \circ \varphi^{-1}$ coincidono su $\varphi(E \cap U)$, che ha il punto di accumulazione $\varphi(a)$. Quindi coincidono su $D$ per il @thm:cif-identity, e $a \in A$. Sia $x$ un punto di chiusura di $A$ e prendi una carta $\psi \colon U' \to D'$ in $x$ su un disco. L'insieme $A \cap U'$ è aperto e non vuoto, quindi le due funzioni coincidono su un insieme aperto di $D'$, e su tutto $D'$ per il @thm:cif-identity. Quindi $x \in A$ e $A$ è chiuso. Poiché $X$ è connessa e $A$ non è vuoto, $A = X$.
:::

::: lean prop:rsurf-identity
:::

Quindi gli zeri di una funzione olomorfa non identicamente $0$ non hanno punti di accumulazione in $X$. Lo stesso vale per una funzione meromorfa, applicata a $X$ privato dei suoi poli, che è connesso perché i poli sono isolati. Quindi se $f$ è meromorfa e non identicamente $0$, allora $1/f$ è meromorfa, con poli negli zeri di $f$. Le funzioni meromorfe su $X$ formano un campo, che contiene le funzioni olomorfe.

::: theorem thm:rsurf-compact-constant (Funzioni olomorfe su una superficie compatta)
Sia $X$ una superficie di Riemann compatta. Ogni funzione olomorfa su $X$ è costante.
:::

::: proof
Sia $f$ olomorfa su $X$. La funzione continua $|f|$ ha un massimo sullo spazio compatto $X$, in un punto $p$. Prendi una carta $\varphi \colon U \to D$ in $p$ su un disco. Allora $|f \circ \varphi^{-1}|$ ha un massimo in $\varphi(p)$, quindi $f \circ \varphi^{-1}$ è costante su $D$ per il [[maximum-modulus-principle|principio del massimo modulo]] (@thm:cif-maximum-modulus). Quindi $f = f(p)$ sull'aperto $U$, e $f = f(p)$ su $X$ per la @prop:rsurf-identity.
:::

::: lean thm:rsurf-compact-constant
:::

Una funzione meromorfa su una superficie compatta $X$ ha un numero finito di poli, poiché un insieme privo di punti di accumulazione in uno spazio compatto è finito. Per il @thm:rsurf-compact-constant, una funzione meromorfa priva di poli è costante. Quindi due funzioni meromorfe con gli stessi poli e le stesse parti principali in alcune carte differiscono per una costante. Se una superficie compatta abbia funzioni meromorfe non costanti è una domanda difficile. La Parte II risponde.

## La sfera e i tori

::: proposition prop:rsurf-sphere-functions (Funzioni meromorfe sulla sfera) {lean="none: Mathlib does not make the Riemann sphere a complex manifold"}
Le funzioni meromorfe su $\mathbb{P}^1$ sono le funzioni razionali. Se $f = p/q$ con polinomi $p \ne 0$ e $q$ privi di zeri comuni, allora
$$ \operatorname{ord}_\infty f = \deg q - \deg p , \qquad \sum_{x \in \mathbb{P}^1} \operatorname{ord}_x f = 0 . $$ {#eq:rsurf-sphere-orders}
:::

::: proof
Sia $f$ meromorfa su $\mathbb{P}^1$. I suoi poli sono in numero finito, quindi $f$ è olomorfa per $|z| > R$ per un certo $R$. Nella carta $w = 1/z$ in $\infty$, la funzione è $f(1/w)$, che ha una singolarità eliminabile o un polo in $0$. Quindi $f$ è meromorfa sul piano esteso nel senso di N5, ed è razionale per il @thm:laur-rational. Viceversa, una funzione razionale è meromorfa su $\mathbb{C}$, e $f(1/w)$ è una funzione razionale di $w$. Per $f = p/q$,
$$ f(1/w) = \frac{p(1/w)}{q(1/w)} = w^{\deg q - \deg p} \, \frac{w^{\deg p} p(1/w)}{w^{\deg q} q(1/w)} , $$
e l'ultimo quoziente vale $a/b \ne 0$ in $w = 0$, con $a$ e $b$ i coefficienti dominanti di $p$ e $q$ rispettivamente. Questo dà $\operatorname{ord}_\infty f$. In $\mathbb{C}$ gli zeri di $p$ hanno ordini la cui somma è $\deg p$, e i poli di $f$, cioè gli zeri di $q$, hanno ordini la cui somma è $\deg q$. Quindi gli ordini in $\mathbb{C}$ hanno somma $\deg p - \deg q$, e la somma su $\mathbb{P}^1$ è $0$.
:::

Per esempio, $f(z) = z^2/(z - 1)$ ha uno zero doppio in $0$, un polo semplice in $1$ e un polo semplice in $\infty$. La somma degli ordini è $2 - 1 - 1 = 0$.

Su un toro $X = \mathbb{C}/\Lambda$ l'applicazione quoziente $\pi$ è l'inversa di una carta su ogni disco $D(a, \varepsilon)$ dell'@ex:rsurf-torus. Quindi l'applicazione $f \mapsto f \circ \pi$ manda le funzioni meromorfe su $X$ nelle funzioni meromorfe $g$ su $\mathbb{C}$ tali che $g(z + \omega) = g(z)$ per ogni $\omega \in \Lambda$. Queste sono le [[elliptic-function|funzioni ellittiche]] della @def:ell-elliptic-function. Viceversa, una funzione ellittica $g$ dà la funzione $f([z]) = g(z)$ su $X$, che è $g$ stessa in ogni carta $\varphi_a$. Per esempio, la funzione di Weierstrass $\wp$ di N5 dà una funzione meromorfa su $X$ con un polo, di ordine $2$, nel punto $[0]$. Una funzione ellittica olomorfa è costante, per il @thm:rsurf-compact-constant, che è il primo teorema di Liouville sulle funzioni ellittiche.

::: check chk:rsurf-functions
1. Trova gli ordini di $f(z) = (z^2 + 1)/z$ in ogni punto di $\mathbb{P}^1$ e verifica l'@eq:rsurf-sphere-orders.
2. Sia $f$ olomorfa su $\mathbb{C}/\Lambda$ privata di un punto $p$, con un polo di ordine $1$ in $p$. Integra $f \circ \pi$ lungo un parallelogramma di $\Lambda$ i cui lati evitano i poli e dimostra che nessuna tale $f$ esiste.
3. Dimostra che una funzione olomorfa sul disco unitario non è necessariamente costante, e indica quale ipotesi del @thm:rsurf-compact-constant non è soddisfatta.
:::
