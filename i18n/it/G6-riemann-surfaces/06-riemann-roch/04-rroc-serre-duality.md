---
title: Dualità di Serre e il teorema
source: content/G6-riemann-surfaces/06-riemann-roch/04-rroc-serre-duality.md
source_hash: "43c529d6"
translator: agent
reviewed_by: ""
---

Per $D = 0$ gli ostacoli sono i differenziali olomorfi. Per divisori diversi da zero sono i differenziali con zeri e poli prescritti da $D$.

## L'accoppiamento dei residui

Per un divisore $D$ su $X$ sia
$$ \Omega(D) = \{ \omega : \omega \text{ è un differenziale meromorfo non nullo su } X \text{ con } \operatorname{div} \omega \geq D \} \cup \{ 0 \} . $$ {#eq:rroc-omega-space}
Allora $\Omega(0) = \Omega(X)$. Un numero positivo $D(p)$ impone uno zero, e uno negativo ammette un polo. È l'opposto della regola per $L(D)$. Sia $K = \operatorname{div} \omega_0$. Ogni differenziale meromorfo è $f \omega_0$ con una funzione meromorfa $f$ (@prop:sdf-quotient), e $\operatorname{div}(f \omega_0) \geq D$ significa che $\operatorname{div} f + K - D \geq 0$. Quindi $f \mapsto f \omega_0$ è un isomorfismo $L(K - D) \to \Omega(D)$, e
$$ \dim \Omega(D) = l(K - D) . $$ {#eq:rroc-omega-dimension}

::: definition def:rroc-residue-pairing (Accoppiamento dei residui)
Per $r \in \mathcal{R}$ e un differenziale meromorfo $\omega$ su $X$ sia
$$ \langle r, \omega \rangle = \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) . $$ {#eq:rroc-residue-pairing}
L'*accoppiamento dei residui* di $H^1(D)$ e $\Omega(D)$ è l'applicazione bilineare che manda la classe di $r$ e $\omega \in \Omega(D)$ in $\langle r, \omega \rangle$.
:::

::: lean def:rroc-residue-pairing
:::

La somma è finita, poiché sia $r_p$ sia $\omega$ sono olomorfi tranne che in un numero finito di punti. L'accoppiamento è ben definito sulle classi. Sia $\omega \in \Omega(D)$. Se $r \in \mathcal{R}(D)$, allora $r_p \omega$ ha ordine almeno $- D(p) + D(p) = 0$ in $p$, quindi non ha residuo. Se $r = f \in \mathcal{M}(X)$, allora $\langle f, \omega \rangle$ è la somma di tutti i residui del differenziale meromorfo $f \omega$, che è $0$ per il @thm:sdf-residue-theorem.

Useremo più volte una famiglia. Sia $\omega \neq 0$, sia $k = \operatorname{ord}_p \omega$, e sia $z$ una carta centrata in $p$. La *famiglia test* di $\omega$ in $p$ ha il germe $z^{-k - 1}$ in $p$ e $0$ altrove. Poiché $\omega = (a z^k + \cdots) \, dz$ con $a \neq 0$, il suo accoppiamento con $\omega$ è $a \neq 0$.

::: example ex:rroc-pairing (L'accoppiamento all'infinito in genere 2)
Su $y^2 = x^5 - 1$ usa la carta $v$ all'infinito con $x = 1/u$, $y = v/u^3$ e $v^2 = u - u^6$. Allora $u = v^2 + O(v^{12})$, e
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - 2 v^2 \big( 1 + O(v^{10}) \big) \, dv , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - 2 \big( 1 + O(v^{10}) \big) \, dv . $$
La @fig:rroc-pairing mostra gli accoppiamenti con le famiglie che hanno il germe $v^{-n}$ all'infinito e $0$ altrove, per $n = 1, \dots, 5$. Solo due famiglie hanno accoppiamenti diversi da $0$. Quindi $v^{-1}$ e $v^{-3}$ rappresentano una base di $H^1(0)$. Le classi di $v^{-2}$, $v^{-4}$ e $v^{-5}$ sono $0$, e infatti $x$, $x^2$ e $y$ hanno queste parti principali all'infinito.
:::

::: figure fig:rroc-pairing {fig=g6-rroc-pairing width=0.8}
I numeri $\operatorname{Res}_\infty(v^{-n} \omega)$ su $y^2 = x^5 - 1$ per $D = 0$. Le righe sono la base $dx/y$, $x \, dx/y$ di $\Omega(X)$, e le colonne sono le code $v^{-n}$. L'ultima riga indica una funzione con questa parte principale, quando esiste.
:::

## Dualità di Serre

::: theorem thm:rroc-serre-duality (Dualità di Serre) {lean="none: the proof needs the residue theorem on a compact surface for the residue pairing, which Mathlib does not have"}
Sia $D$ un divisore su una superficie di Riemann compatta $X$. L'accoppiamento dei residui induce un isomorfismo da $\Omega(D)$ allo spazio duale di $H^1(D)$. In particolare
$$ h^1(D) = l(K - D) . $$ {#eq:rroc-serre-dimension}
:::

Questa è la **dualità di Serre** per i divisori su una superficie di Riemann compatta. Per la dimostrazione consideriamo una funzione lineare su $H^1(D)$ come un'applicazione lineare $\varphi \colon \mathcal{R} \to \mathbb{C}$ che è $0$ su $\mathcal{R}(D)$ e su $\mathcal{M}(X)$. Per $f \in \mathcal{M}(X)$ e una $\varphi$ di questo tipo poni
$$ (f \varphi)(r) = \varphi(f r) , \qquad r \in \mathcal{R} . $$
Se $f \in L(A)$ e $r \in \mathcal{R}(D - A)$, allora $f r \in \mathcal{R}(D)$, poiché $-A(p) - (D(p) - A(p)) = -D(p)$. Quindi $f \varphi$ è $0$ su $\mathcal{R}(D - A)$ e su $\mathcal{M}(X)$: è una funzione lineare su $H^1(D - A)$. Per la funzione lineare $\varphi_\omega(r) = \langle r, \omega \rangle$ associata a un differenziale, $f \varphi_\omega = \varphi_{f \omega}$.

::: lemma lem:rroc-functionals (Due funzioni lineari differiscono per un fattore) {lean="none: the proof uses the first form of the Riemann-Roch theorem, which Mathlib does not have"}
Siano $\varphi_1$ e $\varphi_2$ funzioni lineari non nulle su $H^1(D)$. Esistono $f_1, f_2 \in \mathcal{M}(X)$ non nulli tali che $f_1 \varphi_1 = f_2 \varphi_2$.
:::

::: proof
Sia $p \in X$ e $A = n p$ con un intero $n > \max(0, \deg D)$. L'applicazione
$$ L(A) \times L(A) \to H^1(D - A)^* , \qquad (f_1, f_2) \mapsto f_1 \varphi_1 - f_2 \varphi_2 , $$
nello spazio duale di $H^1(D - A)$, è lineare. Per la disuguaglianza di Riemann per il divisore effettivo $A$, lo spazio a sinistra ha dimensione almeno $2(n + 1 - g)$. Poiché $\deg(D - A) < 0$, si ha $l(D - A) = 0$, e il @thm:rroc-first-form dà la dimensione dello spazio a destra:
$$ h^1(D - A) = - (\deg D - n + 1 - g) = n - \deg D - 1 + g . $$
La prima dimensione cresce come $2n$ e la seconda come $n$. Per $n > 3g - 3 - \deg D$ la prima è maggiore, quindi esiste $(f_1, f_2) \neq (0, 0)$ con $f_1 \varphi_1 = f_2 \varphi_2$. Supponi che $f_1 = 0$. Allora $f_2 \neq 0$ e $\varphi_2(f_2 r) = 0$ per ogni $r \in \mathcal{R}$. Ogni $s \in \mathcal{R}$ è della forma $f_2 r$ con $r = s/f_2$, quindi $\varphi_2 = 0$, contro l'ipotesi. Quindi $f_1 \neq 0$, e nello stesso modo $f_2 \neq 0$.
:::

::: proof (Dimostrazione del @thm:rroc-serre-duality)
*Passo 1. L'applicazione è iniettiva.* Sia $\omega \in \Omega(D)$ non nullo. L'accoppiamento di $\omega$ con la sua famiglia test in un punto qualsiasi non è $0$. Quindi $\varphi_\omega \neq 0$.

*Passo 2. Un confronto con un differenziale.* Sia $\varphi \neq 0$ una funzione lineare su $H^1(D)$. Sia $\omega_0$ un qualsiasi differenziale meromorfo non nullo su $X$ e $K_0 = \operatorname{div} \omega_0$. Sia $D_0$ il divisore con $D_0(p) = \min(D(p), K_0(p))$. Allora $D_0 \leq D$ e $D_0 \leq K_0$, quindi sia $\varphi$ sia $\varphi_{\omega_0}$ sono $0$ su $\mathcal{R}(D_0)$ e su $\mathcal{M}(X)$. Per il Passo 1, per il divisore $K_0$ si ha $\varphi_{\omega_0} \neq 0$. Per il @lem:rroc-functionals applicato a $D_0$ esistono $f_1, f_2 \in \mathcal{M}(X)$ non nulli con $f_1 \varphi = f_2 \varphi_{\omega_0}$.

*Passo 3. Il differenziale di $\varphi$.* Sia $\omega = (f_2/f_1) \, \omega_0$. Per $s \in \mathcal{R}$
$$ \varphi(s) = (f_1 \varphi)(s/f_1) = (f_2 \varphi_{\omega_0})(s/f_1) = \varphi_{\omega_0}(f_2 s/f_1) = \langle s, \omega \rangle . $$ {#eq:rroc-representation}

*Passo 4. Il divisore di $\omega$ è almeno $D$.* Supponi che $k = \operatorname{ord}_p \omega < D(p)$ per qualche $p$. La famiglia test $s$ di $\omega$ in $p$ ha ordine $-k - 1 \geq - D(p)$ in $p$, quindi $s \in \mathcal{R}(D)$ e $\varphi(s) = 0$. Ma $\langle s, \omega \rangle \neq 0$, contro l'@eq:rroc-representation. Quindi $\omega \in \Omega(D)$ e $\varphi = \varphi_\omega$.

Quindi l'applicazione da $\Omega(D)$ allo spazio duale di $H^1(D)$ è un isomorfismo. Per il @thm:rroc-first-form, $H^1(D)$ ha dimensione finita, quindi il suo spazio duale ha la stessa dimensione. Con l'@eq:rroc-omega-dimension questo dà l'@eq:rroc-serre-dimension.
:::

Il Passo 1 è la metà facile. Dà $l(K - D) \leq h^1(D)$. L'altra metà afferma che nulla oltre ai differenziali può essere un ostacolo a una funzione, e ha bisogno del conteggio per $n$ grande.

## Il teorema

::: theorem thm:rroc-riemann-roch (Teorema di Riemann-Roch) {lean="none: Mathlib has no Riemann-Roch theorem for compact Riemann surfaces"}
Sia $D$ un divisore e $K$ un divisore canonico su una superficie di Riemann compatta $X$ di genere $g$. Allora
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:rroc-riemann-roch}
:::

::: proof
Sostituisci $h^1(D) = l(K - D)$ del @thm:rroc-serre-duality nel @thm:rroc-first-form.
:::

Questo è il **teorema di Riemann-Roch**. Il primo membro riguarda le funzioni e i differenziali, e il secondo dipende solo dal grado di $D$ e dalla topologia di $X$. In generale nessuno dei due termini a sinistra è una funzione del grado, ma la loro differenza lo è. A parole, $l(K - D)$ è la dimensione dello spazio dei differenziali che si annullano su $D$, quando $D$ è effettivo.

Due casi particolari sono una verifica della formula. Per $D = 0$ afferma che $1 - l(K) = 1 - g$, quindi $l(K) = g$. Per $D = K$ afferma che $g - 1 = \deg K + 1 - g$, quindi $\deg K = 2g - 2$. È il @thm:sdf-degree, che conoscevamo già. La formula è simmetrica: se si sostituisce $D$ con $K - D$, tutti e due i membri cambiano segno.

::: example ex:rroc-check-genus-two (Tutti i termini in genere 2)
Su $y^2 = x^5 - 1$ prendi $K = 2 \infty$. Per $D = Q_0 + \infty$ dell'@ex:rroc-degree-two il teorema dà $l(K - D) = l(D) - 1 = 0$. Quindi nessun differenziale olomorfo a parte $0$ si annulla sia in $Q_0$ sia in $\infty$. Infatti $(a + b x) \, dx/y$ si annulla in $\infty$ solo per $b = 0$, e $dx/y$ non ha zeri tranne $\infty$. Per $D = 2 \infty$ ottieni $l(K - D) = l(0) = 1$, ed è proprio $dx/y$.
:::

::: check chk:rroc-serre-duality
1. Sia $p \in X$. Trova $h^1(-p)$ dalla prima forma, e deduci $l(K + p) = g$. Cosa ci dice questo sui differenziali con un singolo polo semplice?
2. Sia $\deg D = 2g - 2$. Dimostra che $l(D) = g$ se $D \sim K$, e $l(D) = g - 1$ altrimenti.
3. Verifica l'@eq:rroc-riemann-roch su un toro per $D = [a] - [b]$ con $a \neq b$.
:::
