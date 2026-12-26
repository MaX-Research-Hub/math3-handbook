---
title: La forma complessa e i polinomi trigonometrici
source: content/N3-real-analysis/14-stone-weierstrass/05-sw-complex.md
source_hash: "f5c8e255"
translator: agent
reviewed_by: ""
---

Sia $C(K, \mathbb{C})$ lo spazio delle funzioni continue da $K$ a $\mathbb{C}$, con la norma $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$. Una sottoalgebra complessa di $C(K, \mathbb{C})$ è un sottospazio vettoriale complesso chiuso per prodotto. «Separare i punti» e «non annullarsi in alcun punto» hanno lo stesso significato della @def:sw-separates-points. Per le algebre complesse queste due condizioni non bastano.

## Un'algebra complessa che non è densa

Sia $K = \{ z \in \mathbb{C} : |z| = 1 \}$ la circonferenza unitaria, e sia $A$ l'algebra dei polinomi $p(z) = \sum_{k=0}^{n} c_k z^k$ a coefficienti complessi, come funzioni su $K$. Contiene $1$, e $z$ separa i punti. Su $K$ si ha $\bar z = 1/z$. Affermiamo che $\bar z$ non è limite uniforme di polinomi in $z$.

Scriviamo $z = e^{i\theta}$. Per $k \ge 0$ la funzione $z^k \cdot z = e^{i(k + 1)\theta} = \cos (k + 1)\theta + i \sin (k + 1)\theta$ ha parte reale e parte immaginaria con integrale $0$ su $[0, 2\pi]$. Quindi la parte reale di $p(z) z$ ha integrale $0$ per ogni polinomio $p$. Ma $\bar z z = 1$ ha integrale $2\pi$. Se $\lVert \bar z - p \rVert_\infty < \varepsilon$, allora la parte reale di $(\bar z - p(z)) z$ è al più $\varepsilon$ in ogni punto, e
$$ 2\pi = \int_0^{2\pi} \operatorname{Re}\big( (\bar z - p(z)) z \big) \, d\theta \le 2\pi \varepsilon . $$
Quindi $\lVert \bar z - p \rVert_\infty \ge 1$ per ogni polinomio $p$. La dimostrazione reale del @thm:sw-stone-weierstrass non funziona qui perché $|f|$ per una funzione complessa $f$ è $\sqrt{f \bar f}$, e $\bar f$ può non appartenere ad $A$.

## Il teorema complesso

::: theorem thm:sw-complex (Teorema di Stone-Weierstrass complesso)
Sia $K$ uno spazio metrico compatto, e sia $A$ una sottoalgebra complessa di $C(K, \mathbb{C})$ che separa i punti e non si annulla in alcun punto. Se $\bar f \in A$ per ogni $f \in A$, allora $A$ è densa in $C(K, \mathbb{C})$.
:::

::: proof
Sia $A_{\mathbb{R}}$ l'insieme delle funzioni a valori reali in $A$. È una sottoalgebra reale di $C(K)$. Per $f \in A$ la parte reale e la parte immaginaria
$$ \operatorname{Re} f = \frac{f + \bar f}{2} , \qquad \operatorname{Im} f = \frac{f - \bar f}{2i} $$
appartengono ad $A_{\mathbb{R}}$, poiché $A$ è chiusa per coniugazione. Se $f(x) \ne f(y)$, allora $\operatorname{Re} f$ oppure $\operatorname{Im} f$ assume valori diversi in $x$ e in $y$, quindi $A_{\mathbb{R}}$ separa i punti. Allo stesso modo non si annulla in alcun punto. Per il @thm:sw-stone-weierstrass, $A_{\mathbb{R}}$ è densa in $C(K)$.

Sia $h = u + iv \in C(K, \mathbb{C})$ con $u$ e $v$ reali, e sia $\varepsilon > 0$. Scegliamo $a, b \in A_{\mathbb{R}}$ con $\lVert u - a \rVert_\infty < \varepsilon/2$ e $\lVert v - b \rVert_\infty < \varepsilon/2$. Allora $a + ib \in A$, e $\lVert h - (a + ib) \rVert_\infty \le \lVert u - a \rVert_\infty + \lVert v - b \rVert_\infty < \varepsilon$.
:::

::: lean thm:sw-complex
:::

## Polinomi trigonometrici

::: definition def:sw-trigonometric-polynomial (Polinomio trigonometrico)
Un **polinomio trigonometrico** di grado al più $n$ è una funzione
$$ P(\theta) = \sum_{k=-n}^{n} c_k e^{ik\theta} \qquad (\theta \in \mathbb{R}) $$
con coefficienti complessi $c_k$. Ponendo $e^{ik\theta} = \cos k\theta + i \sin k\theta$, si ottiene anche la forma $a_0 + \sum_{k=1}^{n} (a_k \cos k\theta + b_k \sin k\theta)$, e $P$ è reale esattamente quando gli $a_k$ e i $b_k$ sono reali.
:::

::: lean def:sw-trigonometric-polynomial
:::

Ogni polinomio trigonometrico ha periodo $2\pi$. Una funzione $f \colon \mathbb{R} \to \mathbb{C}$ di periodo $2\pi$ definisce una funzione $F$ sulla circonferenza ponendo $F(e^{i\theta}) = f(\theta)$. Se $f$ è continua, anche $F$ lo è. Per vederlo, sia $C$ un insieme chiuso di $\mathbb{C}$. L'insieme $F^{-1}(C)$ è l'immagine del compatto $\{ \theta \in [0, 2\pi] : f(\theta) \in C \}$ tramite l'applicazione continua $\theta \mapsto e^{i\theta}$. Quindi è compatto per il @thm:mcont-compact-image, dunque chiuso, e $F$ è continua.

::: corollary cor:sw-trigonometric (I polinomi trigonometrici sono densi)
Sia $f \colon \mathbb{R} \to \mathbb{C}$ continua di periodo $2\pi$. Per ogni $\varepsilon > 0$ esiste un polinomio trigonometrico $P$ tale che $|f(\theta) - P(\theta)| < \varepsilon$ per ogni $\theta \in \mathbb{R}$. Se $f$ è reale, si può scegliere $P$ reale.
:::

::: proof
Sulla circonferenza unitaria $K$, sia $A$ l'insieme delle funzioni $\sum_{k=-n}^{n} c_k z^k$. È un'algebra complessa, poiché $z^j z^k = z^{j + k}$. Contiene $1$, la funzione $z$ separa i punti, e $\overline{z^k} = z^{-k}$ su $K$, quindi $A$ è chiusa per coniugazione. Per il @thm:sw-complex, esiste un $Q \in A$ tale che $\lVert F - Q \rVert_\infty < \varepsilon$. Allora $P(\theta) = Q(e^{i\theta})$ è un polinomio trigonometrico con $|f(\theta) - P(\theta)| < \varepsilon$. Se $f$ è reale, allora $\operatorname{Re} P$ è un polinomio trigonometrico reale, e $|f - \operatorname{Re} P| = |\operatorname{Re}(f - P)| < \varepsilon$.
:::

La @fig:sw-trigonometric mostra polinomi trigonometrici vicini all'onda triangolare, la funzione di periodo $2\pi$ che vale $|\theta|$ su $[-\pi, \pi]$.

::: figure fig:sw-trigonometric {fig=n3-sw-trigonometric width=0.85}
L'onda triangolare, uguale a $|\theta|$ su $[-\pi, \pi]$ (in grigio), con i polinomi trigonometrici $S_1(\theta) = \frac\pi2 - \frac4\pi \cos \theta$ e $S_5(\theta) = \frac\pi2 - \frac4\pi \big( \cos \theta + \frac19 \cos 3\theta + \frac1{25} \cos 5\theta \big)$. Gli errori massimi sono $0.2976$ e $0.1052$, nei punti angolosi $\theta = 0$ e $\theta = \pm\pi$.
:::

I polinomi della @fig:sw-trigonometric provengono dalla serie di Fourier dell'onda triangolare, che converge uniformemente. Per una funzione continua generica $f$ la serie di Fourier può divergere in alcuni punti (@cor:baire-fourier-divergence), quindi le sue somme parziali non sono i polinomi del @cor:sw-trigonometric. Le medie delle somme parziali convergono invece uniformemente, per un teorema di Lipót Fejér che N8 dimostra.

::: check chk:sw-complex
1. Scrivi $\cos^3 \theta$ come polinomio trigonometrico di grado $3$.
2. L'insieme dei polinomi trigonometrici $\sum_{k=0}^{n} a_k \cos k\theta$ con $a_k$ reali è un'algebra? Su quale intervallo separa i punti?
3. Dimostra che un limite uniforme di polinomi trigonometrici ha periodo $2\pi$.
:::
