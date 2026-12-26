---
title: Soluzioni
source: content/A5-galois-theory/01-field-extensions/solutions.md
source_hash: "47e98eb2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fext-examples
1. Moltiplica per $1 + \sqrt 2$: $1/(1 - \sqrt 2) = (1 + \sqrt 2)/(1 - 2) = -1 - \sqrt 2$.
2. $(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$, e $(\sqrt 2 + \sqrt 6)\sqrt 3 = \sqrt 6 + \sqrt{18} = 3\sqrt 2 + \sqrt 6$.
3. $(1 + \theta)^3 = 1 + 3\theta + 3\theta^2 + \theta^3 = 3 + 3\theta + 3\theta^2$.
4. $(\alpha + 1)^2 = \alpha^2 + 1 = \alpha$, poiché $1 + 1 = 0$ e $\alpha^2 = \alpha + 1$. Inoltre $\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$, quindi $\alpha^{-1} = \alpha + 1$.
:::

::: answer chk:fext-extensions
1. No, poiché $i$ non è reale. Sì: è un sottoinsieme di $\mathbb{C}$ chiuso rispetto alle operazioni del campo.
2. Entrambi valgono 1, con base $1$.
3. $\mathbb{F}_4/\mathbb{F}_2$.
4. L'intersezione $E$ è un campo compreso tra $\mathbb{Q}$ e $\mathbb{Q}(\sqrt 2)$, quindi è un sottospazio di dimensione 1 o 2 di $\mathbb{Q}(\sqrt 2)$. La dimensione 2 darebbe $E = \mathbb{Q}(\sqrt 2)$ e $\sqrt 2 \in \mathbb{Q}(\sqrt 3)$, cosa che l'@exr:fext-sqrt6-sqrt3 esclude. Quindi $E$ ha dimensione 1, e $E = \mathbb{Q}$.
:::

::: answer chk:fext-adjoin
1. $\sqrt 6 = \sqrt 2 \cdot \sqrt 3$ appartiene al membro di sinistra, e $\sqrt 3 = \sqrt 6/\sqrt 2$ appartiene al membro di destra. Quindi ogni campo contiene i generatori dell'altro.
2. Sì. La dimostrazione della @prop:fext-sqrt2-sqrt3 funziona con $-\sqrt 3$ al posto di $\sqrt 3$, poiché $\mathbb{Q}(\sqrt 2, -\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$.
3. $\mathbb{R}(i) = \mathbb{C}$, poiché ogni $a + bi$ è costruito a partire da $a$, $b$ e $i$.
:::

::: answer chk:fext-algebraic
1. Su $\mathbb{Q}$ è $x^2 - 5$, che non ha radici razionali. Su $\mathbb{Q}(\sqrt 5)$ è $x - \sqrt 5$.
2. 5, poiché $x^5 - 3$ è irriducibile per il criterio di Eisenstein con $p = 3$.
3. Sì: $\sqrt 2$ è radice di $x^2 - 2$. Sì: $\pi$ è radice di $x^2 - \pi^2$, un polinomio a coefficienti in $\mathbb{Q}(\pi^2)$.
4. $x^4 - 2$ è irriducibile per il criterio di Eisenstein con $p = 2$, quindi il grado è 4, con base $1$, $\sqrt[4]{2}$, $\sqrt 2$, $\sqrt[4]{8}$.
:::

::: answer chk:fext-compute
1. $(1 + \theta)^2 = 1 + 2\theta + \theta^2$, e $\theta^4 = \theta \cdot \theta^3 = 2\theta$.
2. $N(\theta^2) = N(\theta)^2 = 4$. Nella base $1, \theta, \theta^2$ le immagini per $\theta^2$ sono $\theta^2$, $2$ e $2\theta$, quindi la diagonale della matrice è nulla e $\operatorname{Tr}(\theta^2) = 0$. Inoltre $\theta^2$ ha polinomio minimo $x^3 - 4$.
3. $N(3 + 4i) = 9 + 16 = 25$. L'elemento $\beta = 2 + i$ soddisfa $\beta^2 = 4 + 4i - 1 = 3 + 4i$, e $N(\beta)^2 = 5^2 = 25$.
:::

::: answer chk:fext-tower
1. No. Il suo grado divide 6 per il @cor:fext-degree-divides, e 4 non divide 6.
2. $\mathbb{Q}(\sqrt[4]{2})$ ha grado 4 ed è reale, quindi $i \notin \mathbb{Q}(\sqrt[4]{2})$ e $x^2 + 1$ è irriducibile su di esso. Il grado è $4 \cdot 2 = 8$.
3. $\sqrt 8 = 2\sqrt 2$, quindi $\mathbb{Q}(\sqrt 8) = \mathbb{Q}(\sqrt 2)$, e il composto è $\mathbb{Q}(\sqrt 2)$, di grado 2.
:::

::: answer chk:fext-finite-algebraic
1. I gradi di $\sqrt 3$ e $\sqrt[4]{5}$ sono 2 e 4, quindi il grado è al più 8 per il @thm:fext-algebraic-subfield.
2. Sì. Se $\alpha^3 = 2 + \sqrt 5$, allora $(\alpha^3 - 2)^2 = 5$, quindi $\alpha$ è radice di $x^6 - 4x^3 - 1$.
3. Sì: è $\overline{\mathbb{Q}} \cap \mathbb{R}$, intersezione di due sottocampi di $\mathbb{C}$. Non è finito su $\mathbb{Q}$, poiché contiene $\sqrt[n]{2}$ di grado $n$ per ogni $n$, come nel @pit:fext-algebraic-not-finite.
:::

## Esercizi

::: solution exr:fext-sqrt5-i
$\mathbb{Q}(\sqrt 5)$ ha grado 2 ed è reale, quindi $i \notin \mathbb{Q}(\sqrt 5)$ e $x^2 + 1$ è irriducibile su di esso. La legge della torre dà grado 4, con base $1, \sqrt 5, i, i\sqrt 5$. Tre campi intermedi di grado 2 sono $\mathbb{Q}(\sqrt 5)$, $\mathbb{Q}(i)$ e $\mathbb{Q}(i\sqrt 5) = \mathbb{Q}(\sqrt{-5})$.
:::

::: solution exr:fext-minpoly-1-sqrt3
Con $\alpha = 1 + \sqrt 3$, $(\alpha - 1)^2 = 3$ dà $\alpha^2 - 2\alpha - 2 = 0$. Il polinomio $x^2 - 2x - 2$ non ha radici razionali, poiché $\alpha$ è irrazionale, quindi è il polinomio minimo. Con $\beta = (1 + \sqrt 3)/2$, $(2\beta - 1)^2 = 3$ dà $\beta^2 - \beta - \tfrac12 = 0$, quindi $m_\beta = x^2 - x - \tfrac12$. Su $\mathbb{Q}(\sqrt 3)$, l'elemento $1 + \sqrt 3$ appartiene al campo, quindi il suo polinomio minimo è $x - 1 - \sqrt 3$.
:::

::: solution exr:fext-inverse-2-sqrt3
$1/(2 + \sqrt 3) = (2 - \sqrt 3)/(4 - 3) = 2 - \sqrt 3$, e $1/(1 - 2\sqrt 3) = (1 + 2\sqrt 3)/(1 - 12) = -\tfrac{1}{11} - \tfrac{2}{11}\sqrt 3$. I denominatori $1$ e $-11$ sono le norme $N(2 + \sqrt 3) = 4 - 3$ e $N(1 - 2\sqrt 3) = 1 - 12$.
:::

::: solution exr:fext-sqrt6-sqrt3
Supponi che $(a + b\sqrt 6)^2 = 2$ con $a$ e $b$ razionali. Allora $a^2 + 6b^2 + 2ab\sqrt 6 = 2$, quindi $ab = 0$, poiché $\sqrt 6$ è irrazionale. Se $b = 0$, allora $a^2 = 2$; se $a = 0$, allora $6b^2 = 2$ e $(3b)^2 = 3$. Entrambi sono impossibili. Lo stesso calcolo con $\sqrt 3$ dà $a^2 = 2$ oppure $3b^2 = 2$, cioè $(3b)^2 = 6$, di nuovo impossibile. Quindi $\mathbb{Q}(\sqrt 2)$ differisce dagli altri due. Se $\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 6)$, allora $\sqrt 2 = \sqrt 6/\sqrt 3$ vi apparterrebbe, cosa esclusa dal primo passaggio.
:::

::: solution exr:fext-pi-ring
Supponi che $1/\pi = f(\pi)$. Allora $\pi f(\pi) - 1 = 0$, quindi $\pi$ è radice di $xf(x) - 1$. Questo polinomio non è nullo, poiché il suo termine noto è $-1$. Ciò contraddice la trascendenza di $\pi$. Quindi $1/\pi \in \mathbb{Q}(\pi)$ non appartiene a $\mathbb{Q}[\pi]$.
:::

::: solution exr:fext-sqrt23-minpoly
1. Per la @prop:fext-sqrt2-sqrt3, $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$, che ha grado 4. Per il @thm:fext-degree-minpoly il polinomio minimo ha grado 4. Il polinomio monico $x^4 - 10x^2 + 1$ ha radice $\sqrt 2 + \sqrt 3$ e grado 4, quindi è il polinomio minimo.
2. Una radice razionale sarebbe un intero che divide 1, e $f(\pm 1) = -8 \neq 0$. Supponi che $f = (x^2 + ax + b)(x^2 + cx + d)$ in $\mathbb{Z}[x]$. Il coefficiente di $x^3$ dà $c = -a$, e $bd = 1$ dà $b = d = \pm 1$. Il coefficiente di $x$ è $a(d - b) = 0$, e quello di $x^2$ è $b + d - a^2 = -10$. Quindi $a^2 = 10 \pm 2$, cioè 12 o 8, e nessuno dei due è un quadrato.

Su $\mathbb{Q}(\sqrt 2)$, $f = (x^2 - 1)^2 - 8x^2 = (x^2 - 2\sqrt 2x - 1)(x^2 + 2\sqrt 2x - 1)$.
:::

::: solution exr:fext-sqrt2-sqrt3-not-iso
Un omomorfismo di anelli $\varphi$ fissa $1$, quindi fissa ogni numero razionale. Allora $\varphi(\sqrt 2)^2 = \varphi(2) = 2$, quindi $\varphi(\sqrt 2)$ è una radice quadrata di 2 in $\mathbb{Q}(\sqrt 3)$. Per l'@exr:fext-sqrt6-sqrt3 non esiste nessuna.
:::

::: solution exr:fext-cbrt2-sqrt2
Il campo contiene $\mathbb{Q}(\sqrt[3]{2})$ e $\mathbb{Q}(\sqrt 2)$, di gradi 3 e 2, quindi il suo grado è 6 per la @prop:fext-compositum-degree. Sia $\rho = \sqrt[6]{2}$. Allora $\rho^2 = \sqrt[3]{2}$ e $\rho^3 = \sqrt 2$, e viceversa $\rho = \sqrt 2/\sqrt[3]{2}$. Quindi i due campi sono uguali. Il polinomio minimo di $\rho$ è $x^6 - 2$, irriducibile per il criterio di Eisenstein con $p = 2$, come conferma il suo grado 6.
:::

::: solution exr:fext-norm-cubic
Le immagini sono $\beta \cdot 1 = a + b\theta + c\theta^2$, $\beta\theta = 2c + a\theta + b\theta^2$ e $\beta\theta^2 = 2b + 2c\theta + a\theta^2$. Quindi
$$ \mu_\beta = \begin{pmatrix} a & 2c & 2b \\ b & a & 2c \\ c & b & a \end{pmatrix}, $$
con traccia $3a$. Sviluppando lungo la prima riga si ottiene
$$ a(a^2 - 2bc) - 2c(ab - 2c^2) + 2b(b^2 - ac) = a^3 + 2b^3 + 4c^3 - 6abc . $$
Per $1 + \theta$ si ha $1 + 2 = 3$, e per $1 + \theta + \theta^2$ si ha $1 + 2 + 4 - 6 = 1$. Per l'@eq:fext-cbrt-inverse, $(1 + \theta + \theta^2)(\theta - 1) = 1$, quindi le due norme moltiplicate danno $N(1) = 1$; inoltre $N(\theta - 1) = -1 + 2 = 1$.
:::

::: solution exr:fext-norm-conjugates
1. Accoppia i fattori: $(x - \sqrt 2 - \sqrt 3)(x + \sqrt 2 + \sqrt 3) = x^2 - 5 - 2\sqrt 6$, e $(x - \sqrt 2 + \sqrt 3)(x + \sqrt 2 - \sqrt 3) = x^2 - 5 + 2\sqrt 6$. Il loro prodotto è $(x^2 - 5)^2 - 24 = x^4 - 10x^2 + 1$.
2. Su $\mathbb{C}$, $m_\alpha = \prod (x - \alpha_i)$. Il suo termine noto è $(-1)^n\alpha_1 \cdots \alpha_n$, e il suo coefficiente di $x^{n-1}$ è $-(\alpha_1 + \dots + \alpha_n)$. La regola 4 della @prop:fext-norm-multiplicative dà entrambe le formule.
3. L'elemento $1 + \theta$ con $\theta = \sqrt 2 + \sqrt 3$ genera $\mathbb{Q}(\sqrt 2, \sqrt 3)$, e il suo polinomio minimo è $m_\theta(x - 1)$, con radici $1 \pm \sqrt 2 \pm \sqrt 3$. Per il punto 2 la sua norma è il loro prodotto, e tale prodotto è $m_\theta(-1) = 1 - 10 + 1 = -8$.
:::

::: solution exr:fext-sqrt2-cbrt3-minpoly
Scrivi $r = \sqrt 2$ e $c = \sqrt[3]{3}$, quindi $r^2 = 2$ e $c^3 = 3$. Nella base $1, c, c^2, r, rc, rc^2$ le potenze di $\gamma = r + c$ sono

| potenza | $1$ | $c$ | $c^2$ | $r$ | $rc$ | $rc^2$ |
|---|---|---|---|---|---|---|
| $\gamma^0$ | 1 | 0 | 0 | 0 | 0 | 0 |
| $\gamma^1$ | 0 | 1 | 0 | 1 | 0 | 0 |
| $\gamma^2$ | 2 | 0 | 1 | 0 | 2 | 0 |
| $\gamma^3$ | 3 | 6 | 0 | 2 | 0 | 3 |
| $\gamma^4$ | 4 | 3 | 12 | 12 | 8 | 0 |
| $\gamma^5$ | 60 | 20 | 3 | 4 | 15 | 20 |
| $\gamma^6$ | 17 | 90 | 60 | 120 | 24 | 18 |

Le prime sei righe sono indipendenti, poiché $\gamma$ ha grado 6 (@ex:fext-sqrt2-cbrt3). L'ultima riga è $6\gamma^4 + 6\gamma^3 - 12\gamma^2 + 36\gamma - 1$: nella prima colonna, $24 + 18 - 24 - 1 = 17$, e le altre colonne si verificano nello stesso modo. Quindi $m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1$. Allora $N(\gamma) = m_\gamma(0) = 1$, e $\operatorname{Tr}(\gamma) = 0$, poiché $m_\gamma$ non ha termine in $x^5$. Il test `TestSqrt2PlusCbrt3` del pacchetto verifica il polinomio.
:::

::: solution exr:fext-lean-tower
Riscrivi l'obiettivo con la legge della torre, letta da destra a sinistra, e poi con le due ipotesi:

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  rw [← Module.finrank_mul_finrank F K L, h1, h2]
```

L'obiettivo diventa `2 * 3 = 6`, che `rw` chiude con un calcolo. L'enunciato copre l'@ex:fext-sqrt2-cbrt3, con $K = \mathbb{Q}(\sqrt 2)$, e la torre attraverso $\mathbb{Q}(\omega)$ dell'@ex:fext-cbrt2-omega. In Mathlib, `finrank` è 0 per uno spazio di dimensione infinita, quindi le ipotesi dicono anche che i passaggi sono finiti.
:::

::: solution exr:fext-simple-structure-direct
1. Ogni $f(\alpha)$ è uguale a $r(\alpha)$, dove $r$ è il resto della divisione di $f$ per $m$, di grado minore di $n$. Quindi gli $\alpha^i$ con $i < n$ generano $K[\alpha]$. Una dipendenza $\sum_{i<n} c_i\alpha^i = 0$ è un polinomio di grado minore di $n$ con radice $\alpha$, quindi è nullo per la minimalità di $m$.
2. Sia $f(\alpha) \neq 0$. Allora $m \nmid f$, e poiché $m$ è irriducibile, $\gcd(m, f) = 1$. Quindi $sm + tf = 1$ per certi $s, t \in K[x]$, e $t(\alpha)f(\alpha) = 1$.
3. Per il punto 2, $K[\alpha]$ è un campo che contiene $K$ e $\alpha$, quindi $K(\alpha) \subseteq K[\alpha]$. L'altra inclusione vale perché un campo che contiene $K$ e $\alpha$ contiene ogni $f(\alpha)$. Per il punto 1, $[K(\alpha) : K] = n$.
:::

::: solution exr:fext-sum-module
1. $\alpha \cdot \alpha^i\beta^j = \alpha^{i+1}\beta^j$. Per $i + 1 < d$ è un prodotto dell'elenco. Per $i + 1 = d$, scrivi $\alpha^d$ come combinazione di $1, \dots, \alpha^{d-1}$ tramite $m_\alpha(\alpha) = 0$. Lo stesso vale per $\beta$.
2. $\gamma V = (\alpha + \beta)V \subseteq \alpha V + \beta V \subseteq V$. Quindi $v \mapsto \gamma v$ è un'applicazione lineare di $V$, che ha dimensione al più $de$.
3. Per Cayley-Hamilton, $\chi(\mu_\gamma) = 0$ su $V$. Ora $\chi(\mu_\gamma) = \mu_{\chi(\gamma)}$, e applicato a $1 \in V$ dà $\chi(\gamma) = 0$. Il polinomio $\chi$ è monico, quindi non è nullo.
4. Qui $V = \mathbb{Q}(\sqrt 2, \sqrt 3)$ con base $1, \sqrt 2, \sqrt 3, \sqrt 6$. Per la @prop:fext-operator-minpoly, $\chi$ è il polinomio caratteristico di $\mu_\gamma$ su $\mathbb{Q}(\gamma)$, che è $m_\gamma = x^4 - 10x^2 + 1$.
:::

::: solution exr:fext-prime-degree
1. Se $E$ è intermedio, allora $[E : K]$ divide $p$, quindi è 1 oppure $p$. Nel primo caso $E = K$. Nel secondo, $[L : E] = 1$ e $E = L$.
2. $K(\alpha)$ è intermedio e diverso da $K$, quindi è $L$.
3. Una radice $\alpha$ di $x^3 - 2$ in $E$ avrebbe grado 3 su $\mathbb{Q}$, poiché $x^3 - 2$ è irriducibile. Allora 3 dividerebbe $[E : \mathbb{Q}] = 2$.
:::

::: solution exr:fext-norm-tower
1. Ordina la base come $e_1\ell_1, \dots, e_s\ell_1, e_1\ell_2, \dots, e_s\ell_r$. Se $\beta e_i = \sum_k a_{ki}e_k$ con $a_{ki} \in K$, allora $\beta e_i\ell_j = \sum_k a_{ki}e_k\ell_j$. Quindi i vettori del blocco $j$ vanno in combinazioni dello stesso blocco, con la matrice $A = (a_{ki})$ di $\beta$ su $E$.
2. La matrice è a blocchi diagonali con $r$ copie di $A$. Il suo determinante è $(\det A)^r$ e la sua traccia è $r\operatorname{tr} A$.
3. $N_{\mathbb{Q}(\sqrt 2)/\mathbb{Q}}(\sqrt 2) = 0^2 - 2 \cdot 1^2 = -2$, e per il punto 2 con $r = 2$, $N_{\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}}(\sqrt 2) = (-2)^2 = 4$. Da $\mathbb{Q}(\sqrt 2)$ a sé stesso, la matrice di $\sqrt 2$ è la matrice $1 \times 1$ $(\sqrt 2)$.
:::

::: solution exr:fext-quadratic
1. Prendi $\beta \in L \setminus K$. Allora $L = K(\beta)$, e $m_\beta = x^2 + bx + c$. Poni $\alpha = \beta + b/2$, il che richiede $2 \neq 0$. Allora $\alpha^2 = b^2/4 - c = d \in K$, e $L = K(\alpha)$. Se $d = e^2$ con $e \in K$, allora $\alpha = \pm e \in K$, il che è falso.
2. Se $d/d' = e^2$, allora $\sqrt d = \pm e\sqrt{d'}$, e i campi coincidono. Viceversa, sia $\sqrt d = u + v\sqrt{d'}$. Elevando al quadrato si ha $d = u^2 + v^2d' + 2uv\sqrt{d'}$, quindi $uv = 0$. Se $v = 0$, allora $d = u^2$ è un quadrato, il che è falso. Quindi $u = 0$ e $d/d' = v^2$.
3. In un campo di caratteristica 2, $(a + b)^2 = a^2 + b^2$, quindi $x \mapsto x^2$ è iniettiva su $\mathbb{F}_4$. I quadrati di $0$ e $1$ sono $0$ e $1$, quindi nessun elemento di $\mathbb{F}_4 \setminus \mathbb{F}_2$ ha il quadrato in $\mathbb{F}_2$.
:::

::: solution exr:fext-kronecker
1. Per il @thm:fext-simple-structure, $\mathbb{Q}[x]/(x^3 - 2) \cong \mathbb{Q}(\rho)$ per ogni radice $\rho$ di $x^3 - 2$, tramite l'applicazione $t \mapsto \rho$. Un omomorfismo $L_0 \to \mathbb{C}$ fissa $\mathbb{Q}$, quindi è determinato dall'immagine di $t$, e tale immagine è una radice di $x^3 - 2$. Le radici sono tre.
2. Ogni campo $\mathbb{Q}(\omega^k\sqrt[3]{2})$ è l'immagine di una delle applicazioni del punto 1, quindi è isomorfo a $L_0$. Solo $\sqrt[3]{2}$ è reale, e $\mathbb{Q}(\omega\sqrt[3]{2})$ non è in $\mathbb{R}$.
3. Una radice in $L_0$ genererebbe un campo di grado 2 dentro $L_0$, e 2 non divide 3. Quindi $x^2 + x + 1$ è irriducibile su $L_0$, e $L_0[y]/(y^2 + y + 1)$ è un campo di grado 2 su $L_0$, quindi di grado 6 su $\mathbb{Q}$. In esso, indicando con $s$ la classe di $y$, le tre classi $t$, $st$ e $s^2t$ sono radici di $x^3 - 2$.
:::

::: solution exr:fext-steinitz
1. $K$ è infinito e ci sono solo un numero finito di campi intermedi, quindi $K(\alpha + c\beta) = K(\alpha + c'\beta) = E$ per certi $c \neq c'$. Allora $E$ contiene $(\alpha + c\beta) - (\alpha + c'\beta) = (c - c')\beta$, quindi $\beta$, e poi $\alpha = (\alpha + c\beta) - c\beta$. Dunque $E = L$.
2. Un'estensione finita $L/K$ è $K(\alpha_1, \dots, \alpha_r)$ con una base. Ogni $K(\alpha_1, \dots, \alpha_i)$ è intermedio, quindi ha a sua volta un numero finito di campi intermedi. Per induzione $K(\alpha_1, \dots, \alpha_{r-1}) = K(\theta')$, e il punto 1 applicato a $K(\theta', \alpha_r)$ dà $\theta$.
3. $c = 1$ funziona. Il test `TestOmega` del pacchetto rileva che $\sqrt[3]{2} + \omega$ ha polinomio minimo di grado 6, quindi $\mathbb{Q}(\sqrt[3]{2} + \omega)$ ha grado 6 ed è l'intero campo.
:::
