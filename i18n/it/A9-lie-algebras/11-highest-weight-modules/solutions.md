---
title: Soluzioni
source: content/A9-lie-algebras/11-highest-weight-modules/solutions.md
source_hash: "6dfa5c1e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hwm-opening
1. Il vettore $e_i \otimes e_j^*$ ha peso $\varepsilon_i - \varepsilon_j$. Quindi i pesi sono le sei radici con molteplicità $1$ e $0$ con molteplicità $3$. Il modulo aggiunto ha molteplicità $2$ in $0$. Gli altri punti coincidono.
2. Il prodotto $e_1^ie_2^je_3^k$ con $i + j + k = 3$ ha peso $i\varepsilon_1 + j\varepsilon_2 + k\varepsilon_3$. I dieci pesi sono i vertici $3\varepsilon_i$ di un triangolo, due punti su ogni lato, e $0$ al centro, dato da $e_1e_2e_3$. Tutte le molteplicità sono $1$. Il vettore è $e_1^3$.
3. Sia $v = \sum_{i \leq j} c_{ij}e_ie_j$. Allora $E_{12}v = c_{12}e_1^2 + 2c_{22}e_1e_2 + c_{23}e_1e_3$, quindi $c_{12} = c_{22} = c_{23} = 0$. Ora $E_{23}v = c_{13}e_1e_2 + 2c_{33}e_2e_3$, quindi $c_{13} = c_{33} = 0$. Resta $v = c_{11}e_1^2$.
:::

::: answer chk:hwm-weights
1. $\varepsilon_1 = \omega_1$, $\varepsilon_2 = -\omega_1 + \omega_2$ e $\varepsilon_3 = -\omega_2$. Solo $\varepsilon_1$ è dominante.
2. Per $A_2$ abbiamo $-\omega_1 = (-1, 0)$, quindi $s_1$ dà $(1, -1)$ e $s_2$ dà $(0, 1)$, per cui la risposta è $\omega_2$. Per $B_2$ e $G_2$ l'elemento $-1 = w_0$ appartiene a $W$, quindi la risposta è $\omega_1$.
3. Per $\mathfrak{sl}_2$ sì: $\langle\tfrac12\alpha_1, \alpha_1\rangle = 1$ ed è il peso massimo di $V(1)$. Per $\mathfrak{sl}_3$ no, perché $\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$ non è un numero intero.
:::

::: answer chk:hwm-highest
1. $E_{1n}$ è uno: per $i < j$ la parentesi $[E_{ij}, E_{1n}]$ è $0$, poiché $j \neq 1$ e $i \neq n$. Il suo peso è $\varepsilon_1 - \varepsilon_n = \alpha_1 + \dots + \alpha_{n-1}$.
2. No. Supponiamo che $(v, v')$ sia un vettore di peso massimo di peso $\nu$ che genera $V \oplus V'$. Allora $v$ genera $V$ e $v'$ genera $V'$. Quindi nessuno dei due è $0$, ed entrambi sono vettori di peso massimo di peso $\nu$. Il peso massimo di un modulo è unico, quindi entrambi i pesi massimi sono $\nu$. Ma sono diversi.
:::

::: answer chk:hwm-verma
1. $\min(4, 2) + 1 = 3$. Per $\gamma = \alpha_1 + \alpha_2$ i monomi sono $E_{21}E_{32}v_\lambda$ e $E_{31}v_\lambda$.
2. Il modulo banale $\mathbb{C}$ è un modulo irriducibile a peso massimo di peso massimo $0$. Quindi è $L(0)$. I pesi di $N(0)$ sono tutti $-\gamma$ con $\gamma \in Q^+$ e $\gamma \neq 0$, con le molteplicità $p(\gamma)$.
:::

::: answer chk:hwm-sl2
1. A causa dello scalare di $c$, $M(\lambda)$ può trovarsi solo in $M(\lambda)$ e in $M(-\lambda - 2)$. Per la @prop:hwm-sl2-verma il secondo caso si verifica quando $m = -\lambda - 2$ è un intero $\geq 0$. Quindi la risposta è: gli interi $\lambda \leq -2$.
2. $e$ manda ogni $v_i$ in $(\lambda - i + 1)v_{i-1}$. Quindi il nucleo è generato da $v_0$ e dai $v_i$ con $i \geq 1$ e $i = \lambda + 1$. La sua dimensione è $2$ se $\lambda$ è un intero $\geq 0$, e $1$ altrimenti.
3. $\lambda(h_{\alpha_1}) = 2$ e $\lambda(h_{\alpha_2}) = 0$. I vettori sono $E_{21}^3v_\lambda$ con peso $2\varepsilon_1 - 3\alpha_1 = -\varepsilon_1 + 3\varepsilon_2$, e $E_{32}v_\lambda$ con peso $2\varepsilon_1 - \varepsilon_2 + \varepsilon_3$.
:::

::: answer chk:hwm-finite
1. Solo per $\lambda = 0$. Un modulo di dimensione $1$ è uno spazio di peso, quindi $W$ fissa $\lambda$, e $s_i\lambda = \lambda$ dà $\langle\lambda, \alpha_i\rangle = 0$ per ogni $i$. Il modulo $L(0)$ è il modulo banale.
2. Solo $f_2$. Qui $\langle\lambda, \alpha_2\rangle = 0$, quindi $f_2v = 0$ come nella dimostrazione del @thm:hwm-dominant-finite. Se una potenza di $f_1$ annullasse $v$, allora $U(S_1)v$ avrebbe dimensione finita, e $\tfrac12$ sarebbe un intero per il @thm:sltw-classification.
3. I pesi dominanti $\leq (2, 0)$ sono $(2, 0)$ e $(0, 1)$. Le orbite sono $(2, 0), (-2, 2), (0, -2)$ e $(0, 1), (1, -1), (-1, 0)$. Questi sono i sei punti del quadrato simmetrico.
:::

::: answer chk:hwm-examples
1. È $L(\omega_2)$, con $\omega_2 = \varepsilon_1 + \varepsilon_2$. Il suo duale è $L(\omega_{4-2})$, quindi è isomorfo al suo duale.
2. È $L(0, 2)$, con i pesi $-2\varepsilon_i$ e $-\varepsilon_i - \varepsilon_j$ per $i < j$.
3. Il modulo aggiunto è un $L(\theta)$ irriducibile. La forma di Killing fornisce un isomorfismo di $\mathfrak{g}$ con $\mathfrak{g}^*$. Quindi $L(\theta) \cong L(-w_0\theta)$ e $-w_0\theta = \theta$.
:::

::: answer chk:hwm-limits
1. La condizione è che $(\lambda + \rho)(h) = \lambda + 1$ sia un intero $\geq 1$. Quindi $\lambda$ è un intero $m \geq 0$, e il passo dà $-m - 2$. Questi sono i moduli riducibili $M(m)$ e i loro sottomoduli.
2. $(\lambda + \rho)(h_{\alpha_i}) = \tfrac12$ non è un intero per $i = 1, 2$. Per $\beta = \alpha_1 + \alpha_2$ si ha $h_\beta = h_{\alpha_1} + h_{\alpha_2}$ e $(\lambda + \rho)(h_\beta) = 1$. Quindi il passo per $\beta$ porta a $\lambda - \alpha_1 - \alpha_2$. Nessuna radice semplice dà un passo qui.
:::

## Esercizi

::: solution exr:hwm-fundamental-a2
1. Per $\omega_1 = x\alpha_1 + y\alpha_2$ le equazioni sono $2x - y = 1$ e $-x + 2y = 0$. Quindi $x = 2y$, $3y = 1$ e $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$. Scambiando le due radici si ottiene $\omega_2$.
2. Quando $(\alpha_i, \alpha_i) = 2$ si ha $\langle\lambda, \alpha_i\rangle = (\lambda, \alpha_i)$. Quindi $(\omega_1, \omega_1) = \tfrac13(2 \cdot 1 + 0) = \tfrac23$, e anche $(\omega_2, \omega_2) = \tfrac23$, mentre $(\omega_1, \omega_2) = \tfrac13(2 \cdot 0 + 1) = \tfrac13$. La lunghezza è $\sqrt{2/3}$. Il coseno dell'angolo è $\tfrac12$, quindi l'angolo è $60^\circ$.
:::

::: solution exr:hwm-index-a2
1. Per l'@exr:hwm-fundamental-a2, $a\omega_1 + b\omega_2 = \tfrac13(2a + b)\alpha_1 + \tfrac13(a + 2b)\alpha_2$. Poiché $2a + b = 3a - (a - b)$ e $a + 2b = 3b + (a - b)$, entrambi i coefficienti sono numeri interi esattamente quando $3$ divide $a - b$.
2. L'applicazione $\Lambda \to \mathbb{Z}/3$, $a\omega_1 + b\omega_2 \mapsto a - b$ è un omomorfismo suriettivo con nucleo $Q$. Manda $0$, $\omega_1$, $\omega_2$ in $0$, $1$, $-1$.
:::

::: solution exr:hwm-triangles
1. $\varepsilon_1$, $\varepsilon_2 = \varepsilon_1 - \alpha_1$ e $\varepsilon_3 = \varepsilon_1 - \alpha_1 - \alpha_2$. Per il duale: $-\varepsilon_3$, $-\varepsilon_2 = -\varepsilon_3 - \alpha_2$ e $-\varepsilon_1 = -\varepsilon_3 - \alpha_1 - \alpha_2$.
2. $h_{\alpha_1} = \operatorname{diag}(1, -1, 0)$ e $h_{\alpha_2} = \operatorname{diag}(0, 1, -1)$. Quindi $\varepsilon_1, \varepsilon_2, \varepsilon_3$ danno $(1, 0)$, $(-1, 1)$ e $(0, -1)$. I pesi $-\varepsilon_3, -\varepsilon_2, -\varepsilon_1$ danno $(0, 1)$, $(1, -1)$ e $(-1, 0)$.
:::

::: solution exr:hwm-partition
1. La radice $\alpha_1 + \alpha_2$ compare $c$ volte, e $\alpha_1$ e $\alpha_2$ compaiono ciascuna $2 - c$ volte, per $c = 0, 1, 2$.
2. Ce ne sono tre: $\alpha_1 + 2\alpha_2$ una volta; $\alpha_1 + \alpha_2$ e $\alpha_2$ una volta ciascuna; $\alpha_1$ una volta e $\alpha_2$ due volte.
3. Le radici semplici sono radici positive. Quindi i coefficienti di $\gamma$ danno una famiglia per $\gamma$, e $p(\gamma) \geq 1$. In una famiglia per $k\alpha_i$ non può comparire nessuna radice positiva che abbia un coefficiente positivo in un'altra radice semplice. L'unica radice positiva priva di un coefficiente di questo tipo è $\alpha_i$, perché nessun altro multiplo positivo di $\alpha_i$ è una radice. Quindi $\alpha_i$ compare $k$ volte, ed è l'unica famiglia.
:::

::: solution exr:hwm-index-rank-two
1. Per $B_2$ abbiamo $\omega_1 = \alpha_1 + \alpha_2$ e $\omega_2 = \tfrac12(\alpha_1 + 2\alpha_2)$. Quindi $a\omega_1 + b\omega_2 = (a + \tfrac b2)\alpha_1 + (a + b)\alpha_2$, che sta in $Q$ esattamente per $b$ pari. Il quoziente ha ordine $2$. Per $G_2$ poniamo $\omega = 2\alpha_1 + \alpha_2$. Allora $\langle\omega, \alpha_1\rangle = 4 - 3 = 1$ e $\langle\omega, \alpha_2\rangle = -2 + 2 = 0$, quindi $\omega = \omega_1$. Allo stesso modo $\langle 3\alpha_1 + 2\alpha_2, \alpha_1\rangle = 6 - 6 = 0$ e $\langle 3\alpha_1 + 2\alpha_2, \alpha_2\rangle = -3 + 4 = 1$. Quindi $\Lambda = Q$.
2. Ogni elemento di $\Lambda$ è la restrizione a $H$ di qualche $\sum c_i\varepsilon_i$ con $c_i$ interi, perché $\omega_k = \varepsilon_1 + \dots + \varepsilon_k$. Gli interi sono unici a meno di aggiungere un intero a tutti. Quindi $\sum c_i$ è ben definito modulo $n$, e otteniamo un omomorfismo $\Lambda \to \mathbb{Z}/n$ con $\omega_1 \mapsto 1$. È suriettivo. Se $\sum c_i = nc$, sottraiamo $c$ da ogni $c_i$ e possiamo supporre che $\sum c_i = 0$. Allora $\sum c_i\varepsilon_i = \sum_k (c_1 + \dots + c_k)\alpha_k \in Q$. Viceversa le radici vanno in $0$. Quindi il nucleo è $Q$, e $\Lambda/Q \cong \mathbb{Z}/n$ è generato dalla classe di $\omega_1$.
:::

::: solution exr:hwm-finite-dominant
1. Per $\beta = \sum k_i\alpha_i \in \Phi^+$ si ha $(\lambda + \beta)(h) = \lambda(h) + \sum k_i$ con $\sum k_i \geq 1$. Quindi $\lambda + \beta$ non è un peso, e $L_\beta v \subseteq V_{\lambda + \beta} = 0$.
2. Il vettore $v$ genera $V$, quindi $V$ è un modulo di peso massimo di peso massimo $\lambda$. Per il @thm:hwm-structure ogni altro peso è $\mu = \sum k_i\alpha_i$ con interi $k_i \geq 0$, non tutti nulli. Quindi $\lambda(h) - \mu(h) = \sum k_i \geq 1$.
3. Per la @prop:hwm-weights-integral, $\lambda \in \Lambda$, e $s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$ è un peso. Quindi $\lambda(h) - (s_i\lambda)(h) = \langle\lambda, \alpha_i\rangle$ è $0$ o almeno $1$ per il punto 2. Dunque $\lambda$ è dominante, e $V \cong L(\lambda)$ per il @thm:hwm-classification. L'unicità di $\lambda$ segue dal punto 2: il numero $\lambda(h)$ è il massimo tra tutti i pesi per un solo peso.
:::

::: solution exr:hwm-sl-n-fundamental
1. Sia $w = \sum c_Se_S$ annullato da tutti gli $E_{i,i+1}$ e sia $S \neq \{1, \dots, k\}$. Allora esiste $i$ tale che $i + 1 \in S$ e $i \notin S$. Il vettore $E_{i,i+1}w$ è la somma dei $\pm c_Te_{T'}$ su tutti i $T$ con $i + 1 \in T$, $i \notin T$, dove $T'$ è $T$ con $i$ al posto di $i + 1$. Gli insiemi $T'$ sono distinti, quindi $c_S = 0$. Perciò $w$ è un multiplo di $e_1 \wedge \dots \wedge e_k$. Per il teorema di Weyl il modulo è una somma diretta di moduli irriducibili. Ognuno di essi ha un vettore di peso massimo (@prop:hwm-finite-dominant) e questi sono linearmente indipendenti. Dunque c'è un solo addendo.
2. Sia $u_k = e_1 \wedge \dots \wedge e_k$ e prendiamo $p_k$ fattori $\Lambda^k\mathbb{C}^n$ per ogni $k$. Sia $u$ il prodotto tensoriale dei vettori $u_k$, ciascuno preso $p_k$ volte. Non è $0$. Un elemento $x \in \mathfrak{g}$ agisce su un prodotto tensoriale come la somma delle sue azioni sui fattori. Quindi $\mathfrak{n}^+u = 0$ e $u$ ha peso $\sum p_k\omega_k$. Quando tutti i $p_k$ sono $0$, prendiamo il modulo banale.
3. Il sottomodulo $U(\mathfrak{g})u$ è un modulo di peso massimo di dimensione finita con peso massimo $\lambda = \sum p_k\omega_k$. Per il @cor:hwm-irreducible è irriducibile, quindi è $L(\lambda)$. Per la @prop:hwm-lattice-basis ogni peso dominante ha questa forma.
:::

::: solution exr:hwm-verma-free
1. Sia $h_i' = h_i - \lambda(h_i)$. Per $a$ e $c$ fissati, i prodotti $y^ah_1^{b_1} \cdots h_\ell^{b_\ell}x^c$ e $y^a(h_1')^{b_1} \cdots (h_\ell')^{b_\ell}x^c$ generano lo stesso spazio, perché gli $h_i$ commutano. Uno sviluppo del secondo prodotto ha il primo come suo termine di grado più alto. Quindi per il teorema PBW i prodotti $y^a(h')^bx^c$ sono anch'essi una base di $U(\mathfrak{g})$. Sia $J$ il sottospazio generato da quelli con $(b, c) \neq (0, 0)$. Gli altri sono i $y^a$, una base di $U(\mathfrak{n}^-)$. Quindi $U(\mathfrak{g}) = U(\mathfrak{n}^-) \oplus J$, e dobbiamo dimostrare che $J = I_\lambda$.

Se $(b, c) \neq (0, 0)$, allora l'ultimo fattore di $y^a(h')^bx^c$ è qualche $x_j$ oppure $h_i'$. Quindi $J \subseteq I_\lambda$. Per il viceversa, sia $\chi : U(\mathfrak{b}) \to \mathbb{C}$ l'omomorfismo di algebre tale che $\chi(h) = \lambda(h)$ e $\chi(\mathfrak{n}^+) = 0$. Esiste perché $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$. È nullo sugli elementi della base $(h')^bx^c$ con $(b, c) \neq (0, 0)$ e vale $1$ su $1$. Quindi il sottospazio $K$ generato da questi elementi è il nucleo di $\chi$, e $K$ è un ideale di $U(\mathfrak{b})$. Ora $U(\mathfrak{g}) = U(\mathfrak{n}^-)U(\mathfrak{b})$ e $J = U(\mathfrak{n}^-)K$. I generatori di $I_\lambda$ appartengono a $K$, dunque
$$ I_\lambda \subseteq U(\mathfrak{g})K = U(\mathfrak{n}^-)U(\mathfrak{b})K = U(\mathfrak{n}^-)K = J . $$

2. Per il punto 1 le classi degli $y^a$ formano una base. Sia $\overline{1}$ la classe di $1$. Non è $0$ e genera il quoziente. Per $h \in H$, $h\overline{1} = \lambda(h)\overline{1}$, poiché $h - \lambda(h) \in I_\lambda$. Inoltre $x\overline{1} = 0$ per ogni $x \in \mathfrak{n}^+$.

3. Per la proprietà universale esiste un omomorfismo $\varphi : M(\lambda) \to U(\mathfrak{g})/I_\lambda$ tale che $\varphi(v_\lambda) = \overline{1}$. Gli elementi $u \otimes 1$ generano $M(\lambda)$, e ogni $u$ è una somma di prodotti $y^aw$ con $w \in U(\mathfrak{b})$. Poiché $y^aw \otimes 1 = \chi(w)y^a \otimes 1$, i vettori $y^av_\lambda$ generano $M(\lambda)$. Ora $\varphi$ li manda sulla base del punto 2. Quindi sono linearmente indipendenti e $\varphi$ è biiettiva.
:::

::: solution exr:hwm-sl2-verma
1. I numeri $\lambda - 2i$ sono distinti, quindi ogni spazio di peso è una retta $\mathbb{C}v_i$. Per il @lem:hwm-weights, $W$ è la somma di alcune di queste rette, e $i$ esiste. Se $i \geq 1$, allora $ev_i \in W$ è un multiplo di $v_{i-1}$, che non sta in $W$. Quindi $ev_i = 0$. Anche per $i = 0$ si ha $ev_0 = 0$.
2. Il vettore $v_i$ è un vettore di peso massimo di peso $\mu = \lambda - 2i$. Come per $v_0$, $cv_i = \tfrac12\mu(\mu + 2)v_i$. Quindi
$$ 0 = (\lambda - \mu)(\lambda + \mu + 2) = 4i(\lambda - i + 1) . $$
Quindi $i = 0$ oppure $i = \lambda + 1$. Nel secondo caso $\lambda = i - 1$ è un intero $\geq 0$. I vettori $f^kv_i$ sono multipli non nulli di $v_{i+k}$, quindi $W$ contiene tutti i $v_j$ con $j \geq i$, e nessun altro. Quindi i sottomoduli sono $0$ e $M(\lambda)$, e per un intero $\lambda \geq 0$ anche il sottospazio generato da $v_{\lambda+1}, v_{\lambda+2}, \dots$. Questo sottospazio è un sottomodulo, perché $ev_{\lambda+1} = 0$.
3. Gli omomorfismi $M(\mu) \to M(\lambda)$ corrispondono ai vettori $w$ di peso $\mu$ in $M(\lambda)$ con $ew = 0$. Lo spazio di peso è una retta oppure $0$. Quindi la dimensione è $1$ se $\mu = \lambda$, oppure se $\lambda$ è un intero $\geq 0$ e $\mu = -\lambda - 2$. È $0$ in tutti gli altri casi.
:::

::: solution exr:hwm-endomorphisms
1. Sia $v$ un generatore di $V$ e sia $\varphi : V \to V$ un omomorfismo. Allora $\varphi(v)$ ha peso $\lambda$, e $V_\lambda = \mathbb{C}v$. Dunque $\varphi(v) = sv$ per un numero $s$. Per $u \in U(\mathfrak{g})$, si ha $\varphi(uv) = u\varphi(v) = suv$. Quindi $\varphi = s$ su $V = U(\mathfrak{g})v$.
2. Sia $z$ nel centro. L'applicazione $w \mapsto zw$ commuta con $U(\mathfrak{g})$, quindi è un omomorfismo $V \to V$. Per il punto 1 è un numero. Supponiamo che $z$ agisca su $M(\lambda)$ come il numero $s$. Allora agisce come $s$ su ogni quoziente di $M(\lambda)$, e $V$ è uno di essi.
:::

::: solution exr:hwm-depth
1. Alla profondità $k$ i valori per $(a, b) = (k, 0), (k - 1, 1), \dots, (0, k)$ sono $1$; $1, 1$; $1, 2, 1$; $1, 2, 2, 1$; $1, 2, 3, 2, 1$. Quindi $d_0, \dots, d_4 = 1, 2, 4, 6, 9$. Il valore in $(1, 1)$ è $2$ e quello in $(2, 2)$ è $3$.
2. Nello stesso ordine i valori sono $1$; $1, 1$; $1, 2, 1$; $1, 2, 3, 1$; $1, 2, 4, 3, 1$. Le somme sono $1, 2, 4, 7, 11$.
3. Una famiglia che usa $\alpha_1 + \alpha_2$ esattamente $c$ volte ha profondità $k$ se $\alpha_1$ e $\alpha_2$ compaiono in tutto $k - 2c$ volte. Questo dà $k - 2c + 1$ famiglie. Quindi $d_k = \sum_{0 \leq c \leq k/2} (k - 2c + 1)$. Per $k = 2r$ questa è la somma dei numeri dispari da $1$ a $2r + 1$, che è $(r + 1)^2 = (k + 2)^2/4$. Per $k = 2r + 1$ è la somma dei numeri pari da $2$ a $2r + 2$, che è $(r + 1)(r + 2) = ((k + 2)^2 - 1)/4$. In entrambi i casi si ottiene $\lfloor (k + 2)^2/4 \rfloor$.
:::

::: solution exr:hwm-lean
```lean
import Mathlib

example (L M : Type*) [LieRing L] [LieAlgebra ℂ L] [LieRing.IsNilpotent L]
    [AddCommGroup M] [Module ℂ M] [LieRingModule L M] [LieModule ℂ L M]
    (χ ψ : L → ℂ) (h : χ ≠ ψ) :
    Disjoint (LieModule.genWeightSpace M χ) (LieModule.genWeightSpace M ψ) := by
  exact (LieModule.iSupIndep_genWeightSpace ℂ L M).pairwiseDisjoint h
```

Il teorema afferma che ogni spazio ha intersezione $0$ con la somma di tutti gli altri. Il lemma `iSupIndep.pairwiseDisjoint` prende uno degli altri.
:::

::: solution exr:hwm-structure
1. Sia $w \in V'$ e $u' \in U(\mathfrak{g})$. Allora $\xi(uu'w) = 0$ per ogni $u$, quindi $u'w \in V'$. Dunque $V'$ è un sottomodulo. Poiché $\xi(1 \cdot v) = 1$, si ha $v \notin V'$ e quindi $V' \neq V$. Siano $W \neq V$ un sottomodulo e $w \in W$. Se $\xi(w) \neq 0$, allora la componente di $w$ in $V_\lambda = \mathbb{C}v$ è un multiplo non nullo di $v$. Per il @lem:hwm-weights essa appartiene a $W$, e allora $W = V$, una contraddizione. Quindi $\xi = 0$ su $W$. Per $w \in W$ e $u \in U(\mathfrak{g})$ si ha $uw \in W$ e $\xi(uw) = 0$. Dunque $W \subseteq V'$.
2. Sia $w \in V$ con $\xi(uw) = 0$ per ogni $u \in U(\mathfrak{n}^+)$. Per il teorema PBW, $U(\mathfrak{g})$ è generato dai prodotti $y^ah^bx^c$, dove $h^b$ è un monomio in $h_1, \dots, h_\ell$. Se $a \neq 0$, allora $y^ah^bx^cw$ sta nella somma degli spazi $L_{-\beta}V_\mu \subseteq V_{\mu - \beta}$. Tutti i $\mu$ sono $\leq \lambda$, quindi $\mu - \beta \neq \lambda$, e $\xi$ è $0$ su di esso. Se $a = 0$, allora $h^b$ moltiplica la componente di peso $\lambda$ per un numero $s$, e $\xi(h^bx^cw) = s\xi(x^cw) = 0$.
3. Scriviamo $e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$, $f_2 = E_{32}$. Usiamo $[e_i, f_i] = h_{\alpha_i}$ e $[e_1, f_2] = [e_2, f_1] = 0$. Il peso di $f_2v$ vale $b - 2$ su $h_{\alpha_2}$ e $a + 1$ su $h_{\alpha_1}$. Quindi $e_1f_1f_2v = (a + 1)f_2v$ e $e_2f_1f_2v = bf_1v$. Allo stesso modo $e_1f_2f_1v = af_2v$ e $e_2f_2f_1v = (b + 1)f_1v$. Questo dà la tabella.

| | $f_1f_2v$ | $f_2f_1v$ |
|---|---|---|
| $e_2e_1$ | $(a + 1)b\,v$ | $ab\,v$ |
| $e_1e_2$ | $ab\,v$ | $a(b + 1)\,v$ |

I vettori $f_1f_2v$ e $f_2f_1v$ formano una base dello spazio di peso $\lambda - \alpha_1 - \alpha_2$, poiché $[f_1, f_2] = -E_{31}$. I prodotti $e_2e_1$ ed $e_1e_2$ generano la parte di $U(\mathfrak{n}^+)$ che solleva questo peso a $\lambda$. Quindi per il punto 2 lo spazio $N(\lambda)$ a questo peso è il nucleo della matrice, e $\dim L(\lambda)_{\lambda - \alpha_1 - \alpha_2}$ è il suo rango. Il determinante è
$$ ab\bigl((a + 1)(b + 1) - ab\bigr) = ab(a + b + 1) . $$
Il rango è $2$ se $ab(a + b + 1) \neq 0$. È $0$ se $a = b = 0$. In tutti gli altri casi qualche elemento non è $0$, e il rango è $1$.

Il modulo aggiunto ha $a = b = 1$. Il rango è $2$, la molteplicità al centro dell'esagono. Per $\mathbb{C}^3$ con $(1, 0)$, il suo duale con $(0, 1)$ e $S^2\mathbb{C}^3$ con $(2, 0)$ il rango è $1$, come nelle figure.
:::

::: solution exr:hwm-dominant-finite
1. Per il @lem:hwm-simple-step ogni $f_i^{m_i+1}v$ è un vettore di peso massimo di peso $\lambda - (m_i + 1)\alpha_i$. I pesi del sottomodulo che genera sono $\leq \lambda - (m_i + 1)\alpha_i < \lambda$. Quindi $N'_\lambda = 0$ e l'immagine $\bar v$ di $v$ in $V = M(\lambda)/N'$ non è $0$.
2. In $V$ si ha $f_i^{m_i+1}\bar v = 0$ per definizione di $N'$. L'irriducibilità di $L(\lambda)$ è stata usata solo per questo primo passo. L'insieme dei vettori annullati da una potenza di $f_i$ è un sottomodulo per l'@eq:hwm-leibniz, e contiene $\bar v$, che genera $V$. I pesi di $V$ sono $\leq \lambda$, quindi le potenze di $e_i$ annullano ogni vettore. Gli ultimi due passi usano solo questo, il @thm:hwm-structure e la @prop:sltw-symmetric. Quindi $W$ permuta i pesi di $V$, che sono in numero finito, e $\dim V$ è finita.
3. $V$ è un modulo di peso massimo di dimensione finita, quindi è irriducibile (@cor:hwm-irreducible). Dunque $N'$ è un sottomodulo massimale, ed è $N(\lambda)$, l'unico (@thm:hwm-structure).
4. Qui $m_1 = 1$ e $m_2 = 0$, quindi le relazioni sono $f_1^2v = 0$ e $f_2v = 0$. Lo spazio di peso $\lambda - \alpha_1 - \alpha_2$ è generato da $f_1f_2v = 0$ e $f_2f_1v$. I pesi di $N'$ generato da $f_1^2v$ sono $\leq \lambda - 2\alpha_1$, quindi non contengono questo peso. Nel sottomodulo generato da $f_2v$ solo i multipli di $f_1f_2v$ hanno questo peso. Lo spazio ha dimensione $2$ in $M(\lambda)$, quindi la dimensione è $2 - 1 = 1$. È il peso $\varepsilon_3$ di $\mathbb{C}^3$.
:::

::: solution exr:hwm-dual
1. Per il @thm:hwm-dominant-finite, $\dim V_{w_0\lambda} = \dim V_\lambda = 1$. Se $w_0\lambda - \alpha_i$ fosse un peso, lo sarebbe anche $w_0^{-1}(w_0\lambda - \alpha_i) = \lambda - w_0^{-1}\alpha_i$. Poiché $w_0^{-1}\alpha_i$ è una radice negativa, questo peso è $> \lambda$, una contraddizione. Quindi $f_iu = 0$.
2. Per $h \in H$, $(h\xi)(x) = -\xi(hx)$ è $-(w_0\lambda)(h)\xi(x)$ per $x$ in ogni spazio di peso. Quindi $\xi$ ha il peso $-w_0\lambda$. Il vettore $e_i\xi$ è $x \mapsto -\xi(e_ix)$. Può essere non nullo solo su $V_{w_0\lambda - \alpha_i} = 0$, quindi $e_i\xi = 0$. Per il @lem:hwm-generators, $\xi$ è un vettore di peso massimo. Il sottomodulo $N = U(\mathfrak{g})\xi$ ha dimensione finita, quindi $N \cong L(-w_0\lambda)$ per il @cor:hwm-irreducible. I vettori di $V$ su cui tutto $N$ è $0$ formano un sottomodulo che non contiene $u$, quindi è $0$. Dunque $N = V^*$.
3. L'applicazione $v \otimes w \mapsto v \wedge w$ commuta con $\mathfrak{g}$, perché $x$ agisce su un prodotto esterno come la somma delle sue azioni sui fattori. Un $x \in \mathfrak{sl}_n$ agisce su $e_1 \wedge \dots \wedge e_n$ come la sua traccia, che è $0$. Quindi $v \mapsto (w \mapsto v \wedge w)$ è un omomorfismo $\Lambda^k\mathbb{C}^n \to (\Lambda^{n-k}\mathbb{C}^n)^*$. Non è $0$, poiché $e_S \wedge e_{S'} \neq 0$ per il complementare $S'$ di $S$. Entrambi i moduli sono irriducibili, quindi è un isomorfismo. Resta da scambiare $k$ e $n - k$.
4. $L(a, b)^* \cong L(b, a)$, quindi la condizione è $a = b$.
:::

::: solution exr:hwm-small-modules
1. I pesi in coordinate $(p_1, p_2)$ sono $(0, 1)$, poi $(0, 1) - (-1, 2) = (1, -1)$, poi $(1, -1) - (2, -2) = (-1, 1)$ e infine $(-1, 1) - (-1, 2) = (0, -1)$. Questi sono tutti diversi. Siano $v_1 = v$, $v_2 = f_2v_1$, $v_3 = f_1v_2$ e $v_4 = f_2v_3$. Per l'@ex:hwm-b2 tutti i pesi hanno molteplicità $1$. Quindi ogni $f_i$ o $e_i$ che non è elencato produce un peso che non compare, ed è $0$. Per $S_2$ il vettore $v_1$ è primitivo di peso $1$, quindi $v_2 \neq 0$ e $e_2v_2 = v_1$. Per $S_1$ il vettore $v_2$ è primitivo di peso $1$, quindi $v_3 \neq 0$ e $e_1v_3 = v_2$. Per $S_2$ il vettore $v_3$ è primitivo di peso $1$, quindi $v_4 \neq 0$ e $e_2v_4 = v_3$. Dunque i valori non nulli sono $f_2v_1 = v_2$, $f_1v_2 = v_3$, $f_2v_3 = v_4$, $e_2v_2 = v_1$, $e_1v_3 = v_2$ e $e_2v_4 = v_3$.
2. I pesi sono le somme di due dei quattro punti $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$. Si ottengono $\pm\varepsilon_1 \pm \varepsilon_2$ una volta ciascuno, $\pm\varepsilon_1$ e $\pm\varepsilon_2$ due volte ciascuno e $0$ quattro volte: $4 + 8 + 4 = 16$. Il peso massimo è $2\omega_2$ e $L(0, 2)$ è un addendo diretto. È il modulo aggiunto, con le otto radici una volta ciascuna e $0$ due volte. Restano $\pm\varepsilon_1$, $\pm\varepsilon_2$ una volta e $0$ due volte. Il più alto fra questi è $\omega_1$, che dà $L(1, 0)$ con $0$ una volta. L'ultimo peso $0$ dà $L(0, 0)$. Quindi il modulo è $L(0, 2) \oplus L(1, 0) \oplus L(0, 0)$, con dimensioni $10 + 5 + 1$.
3. Se $x \neq 0$ ha peso $\mu$ con $e_ix = 0$ e $m = \langle\mu, \alpha_i\rangle > 0$, allora $f_i^kx \neq 0$ per $k \leq m$ (@thm:sltw-classification). Si parte da $\omega_1 = 2\alpha_1 + \alpha_2$, dove $\langle\omega_1, \alpha_1\rangle = 1$. I pesi lungo il cammino sono $2\alpha_1 + \alpha_2$, $\alpha_1 + \alpha_2$, $\alpha_1$, $0$, $-\alpha_1$, $-\alpha_1 - \alpha_2$, $-2\alpha_1 - \alpha_2$. I numeri che servono sono $\langle\alpha_1 + \alpha_2, \alpha_2\rangle = 1$, $\langle\alpha_1, \alpha_1\rangle = 2$, $\langle-\alpha_1, \alpha_2\rangle = 1$ e $\langle-\alpha_1 - \alpha_2, \alpha_1\rangle = 1$. All'inizio di ciascuna di queste catene $e_i$ dà $0$. I pesi $\alpha_1 + 2\alpha_2$, $2\alpha_1$, $-\alpha_1 + \alpha_2$ e $-\alpha_2$ non sono radici corte né $0$, quindi non sono pesi. Perciò tutti e sette i vettori sono non nulli.
4. I pesi sono le somme di due elementi distinti dell'elenco delle sei radici corte e di $0$. Una radice lunga è la somma di due radici corte con angolo $60^\circ$, in un solo modo. Una radice corta $\beta$ è $\beta + 0$ e anche la somma delle sue due vicine nell'esagono, quindi ha molteplicità $2$. Il peso $0$ è $\beta + (-\beta)$ in $3$ modi. La somma è $6 + 12 + 3 = 21$. Il peso massimo è $\omega_2$, quindi $L(0, 1)$ è un addendo diretto, con tutte le radici una volta e $0$ due volte. Restano le radici corte una volta e $0$ una volta, che sono i pesi di $L(1, 0)$. Per il @cor:hwm-finite-classification il resto è una somma diretta di moduli $L(\mu)$, e il suo peso massimo $\omega_1$ dà l'addendo $L(1, 0)$ di dimensione $7$.
:::

::: solution exr:hwm-verma-maps
Scriviamo $e_1 = E_{12}$ e $e_2 = E_{23}$. Poiché $E_{13} = [e_1, e_2]$, un vettore di peso che viene annullato da $e_1$ e $e_2$ è un vettore di peso massimo oppure $0$. Abbiamo $\lambda(h_{\alpha_1}) = A - 1$ e $\lambda(h_{\alpha_2}) = B - 1$. In $U(\mathfrak{n}^-)$ sia $f_3 = [f_1, f_2] = -E_{31}$. Commuta con $f_1$ e $f_2$, perché $2\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$ non sono radici.

1. Sia $w = (c_1f_1f_2 + c_2f_2f_1)v_\lambda$. Le regole di commutazione danno
$$ e_1w = (c_1A + c_2(A - 1))f_2v_\lambda, \qquad e_2w = (c_1(B - 1) + c_2B)f_1v_\lambda . $$
Con $B = 1 - A$ il secondo coefficiente è $-(c_1A + c_2(A - 1))$. Quindi $c_1 = A - 1$, $c_2 = -A$ è una soluzione, e i due numeri non sono entrambi $0$. I vettori $f_1f_2v_\lambda$ e $f_2f_1v_\lambda$ sono linearmente indipendenti, dunque $w \neq 0$.

2. L'operatore $\operatorname{ad} f_1$ è una derivazione di $U(\mathfrak{n}^-)$ con $f_2 \mapsto f_3 \mapsto 0$. Quindi
$$ (\operatorname{ad} f_1)^k(f_2^n) = n(n - 1) \cdots (n - k + 1)\, f_2^{n-k}f_3^k , $$
e questa è $0$ per $k > n$. Nella base PBW $f_1^if_2^jf_3^k$ l'elemento $F(A)$ è una combinazione dei diversi monomi $f_1^{n-k}f_2^{n-k}f_3^k$. Il coefficiente per $k = 0$ è $1$. Quindi $F(A) \neq 0$.

Siano $l$ e $r$ le moltiplicazioni a sinistra e a destra per $f_1$. Commutano, e $r = l - \operatorname{ad} f_1$. Quindi per un intero $A \geq n$
$$ f_2^nf_1^A = r^A(f_2^n) = \sum_{k=0}^{A} (-1)^k \binom{A}{k} f_1^{A-k}(\operatorname{ad} f_1)^k(f_2^n) = f_1^{A-n}F(A) , $$
perché i termini con $k > n$ sono uguali a $0$.

3. Poiché $\lambda(h_{\alpha_1}) = A - 1 \geq 0$ è un intero, $f_1^Av_\lambda$ è un vettore di peso massimo di peso $\lambda - A\alpha_1$ (@lem:hwm-simple-step). Il valore di questo peso in $h_{\alpha_2}$ è $B - 1 + A = n - 1 \geq 0$. Quindi per lo stesso lemma $f_2^nf_1^Av_\lambda$ è $0$ oppure un vettore di peso massimo. Sia $z = F(A)v_\lambda$ e $q = A - n \geq 0$. Per il punto 2, $e_1$ e $e_2$ annullano $f_1^qz$.

Per il @cor:pbw-domain e la @prop:hwm-verma-free, $f_1$ è iniettiva su $M(\lambda)$. Poiché $e_2$ commuta con $f_1$, si ha $f_1^qe_2z = e_2f_1^qz = 0$. Dunque $e_2z = 0$. Il peso di $z$ è $\lambda - n\beta$ e il suo valore in $h_{\alpha_1}$ è $A - 1 - n = q - 1$. Se $q = 0$, allora già $e_1z = 0$. Se $q \geq 1$, per l'@eq:sltw-commutation
$$ 0 = e_1f_1^qz = f_1^qe_1z + qf_1^{q-1}(h_{\alpha_1} - q + 1)z = f_1^qe_1z , $$
si ha $e_1z = 0$. Per il punto 2, $z \neq 0$. Quindi $z$ è un vettore di peso massimo.

4. Fissiamo $n$ e facciamo variare $A$, con $B = n - A$. I coefficienti di $F(A)$ nella base PBW sono polinomi in $A$. Per $u$ in questa base, $e_iuv_\lambda$ è una combinazione di vettori di base i cui coefficienti sono polinomi in $\lambda(h_{\alpha_1}) = A - 1$ e $\lambda(h_{\alpha_2}) = n - A - 1$. Quindi i coefficienti di $e_iF(A)v_\lambda$ sono polinomi in $A$. Per il punto 3 essi sono $0$ per tutti i numeri interi $A \geq n$. Un polinomio con infiniti zeri è $0$. Quindi $e_1$ e $e_2$ annullano $F(A)v_\lambda$ per ogni $A \in \mathbb{C}$, e questo vettore non è $0$ per il punto 2.

Quindi un passo per la radice $\beta$ dà un omomorfismo non nullo $M(\lambda - n\beta) \to M(\lambda)$. Per le radici semplici il @lem:hwm-simple-step ne dà uno. Tutte queste applicazioni sono iniettive (@prop:hwm-verma-injective). Quindi la composizione delle applicazioni lungo una catena non è $0$.
:::

::: solution exr:hwm-harish-chandra
1. Per il teorema PBW i prodotti $y^ah^bx^c$ formano una base di $U(\mathfrak{g})$, dove $h^b$ è un monomio in $h_1, \dots, h_\ell$. Quelli con $a = 0$ e $c = 0$ formano una base di $U(H)$. Dimostriamo che gli altri generano $R = \mathfrak{n}^-U(\mathfrak{g}) + U(\mathfrak{g})\mathfrak{n}^+$. Ognuno di essi inizia con qualche $y_j$ o termina con qualche $x_j$, quindi appartiene a $R$. Viceversa, sia $y \in \mathfrak{n}^-$. Il prodotto $y\,y^ah^bx^c$ è una somma di termini $y^{a'}h^bx^c$. Qui $yy^a$ sta in $\mathfrak{n}^-U(\mathfrak{n}^-)$, quindi occorrono solo termini con $a' \neq 0$: l'omomorfismo di algebre $U(\mathfrak{n}^-) \to \mathbb{C}$ che manda $\mathfrak{n}^-$ in $0$ porta $yy^a$ in $0$ e isola il coefficiente di $1$. Allo stesso modo $y^ah^bx^cx$ con $x \in \mathfrak{n}^+$ è una somma di termini con $c' \neq 0$.

2. Se $u \in U(H)$, allora $\pi(uh) = uh$ e $\psi(uh) = \psi(u)\lambda(h)$. Se $u \in \mathfrak{n}^-U(\mathfrak{g})$, allora anche $uh$ vi appartiene ed entrambi i membri sono $0$. Se $u = u'x$ con $x \in \mathfrak{n}^+$, allora $uh = u'hx + u'[x, h]$. Questo appartiene a $U(\mathfrak{g})\mathfrak{n}^+$ ed entrambi i membri sono $0$. Grazie al punto 1 questi tre casi bastano. La seconda equazione vale perché $ux \in U(\mathfrak{g})\mathfrak{n}^+$ e $\pi(ux) = 0$.

3. Sia $u \in J_\lambda$ e $u'' \in U(\mathfrak{g})$. Allora $\psi(u'u''u) = 0$ per ogni $u'$, quindi $u''u \in J_\lambda$. Dunque $J_\lambda$ è un ideale sinistro. Poiché $\psi(1 \cdot 1) = 1$, si ha $1 \notin J_\lambda$. Per il punto 2, $\psi(u'x) = 0$ e $\psi(u'(h - \lambda(h))) = 0$ per ogni $u'$. Quindi $J_\lambda$ contiene questi elementi.

4. Sia $K \neq U(\mathfrak{g})$ un ideale sinistro che contiene $\mathfrak{n}^+$ e tutti gli $h - \lambda(h)$. Il modulo $V = U(\mathfrak{g})/K$ è generato dalla classe $\overline{1} \neq 0$. Questa classe ha peso $\lambda$ e $\mathfrak{n}^+$ la annulla. Quindi $V$ è un modulo di peso massimo, e $V_\lambda = \mathbb{C}\overline{1}$ (@thm:hwm-structure).

Sia $u \in U(\mathfrak{g})$. Per il punto 1 possiamo scrivere $u = \pi(u) + u_1 + u_2$ con $u_1 \in \mathfrak{n}^-U(\mathfrak{g})$ e $u_2 \in U(\mathfrak{g})\mathfrak{n}^+$. Allora $\pi(u)\overline{1} = \psi(u)\overline{1}$ e $u_2\overline{1} = 0$. Il vettore $u_1\overline{1}$ appartiene alla somma degli spazi $V_\mu$ con $\mu \neq \lambda$, perché $\mathfrak{n}^-$ abbassa i pesi. Quindi $\psi(u)$ è il coefficiente di $\overline{1}$ in $u\overline{1}$. Se $u \in K$, allora $u\overline{1} = 0$, dunque $\psi(u) = 0$. Per $u \in K$ e $u' \in U(\mathfrak{g})$ si ha $u'u \in K$, e $\psi(u'u) = 0$. Quindi $K \subseteq J_\lambda$.

Dunque $J_\lambda$ contiene ogni $K$ di questo tipo. Un ideale sinistro diverso da $U(\mathfrak{g})$ che contiene $J_\lambda$ è anch'esso un $K$ di questo tipo, quindi $J_\lambda$ è massimale. È il solo ideale massimale che contiene questi elementi. Il quoziente $U(\mathfrak{g})/J_\lambda$ è irriducibile ed è un modulo di peso massimo con peso massimo $\lambda$. Per il @thm:hwm-classification è isomorfo a $L(\lambda)$.
:::
