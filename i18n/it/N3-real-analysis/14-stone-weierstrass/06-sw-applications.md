---
title: Applicazioni
source: content/N3-real-analysis/14-stone-weierstrass/06-sw-applications.md
source_hash: "2bacf549"
translator: agent
reviewed_by: ""
---

Il teorema di Stone-Weierstrass trasforma una questione di densità in due questioni sui punti. Questa sezione ne dà quattro applicazioni.

## Più variabili

::: corollary cor:sw-several-variables (Polinomi in più variabili)
Sia $K$ un sottoinsieme compatto di $\mathbb{R}^n$. Ogni $f \in C(K)$ è limite uniforme su $K$ di polinomi in $x_1, \dots, x_n$.
:::

::: proof
I polinomi in $n$ variabili formano un'algebra che contiene $1$. Se $x \ne y$ in $K$, allora $x_j \ne y_j$ per qualche $j$, e la funzione coordinata $x_j$ separa $x$ da $y$. Applichiamo il @thm:sw-stone-weierstrass.
:::

Lo stesso ragionamento funziona su un prodotto di due spazi metrici compatti $K$ e $L$, che è compatto per la @prop:cpt-product-two. Le somme
$$ \sum_{j=1}^{m} f_j(x) g_j(y) \qquad (f_j \in C(K), \ g_j \in C(L)) $$
formano un'algebra in $C(K \times L)$ che contiene $1$. Per $(x, y) \ne (x', y')$, oppure $x \ne x'$ e il prodotto $(s, t) \mapsto d(s, x) \cdot 1$ separa i due punti, oppure $y \ne y'$ e li separa $(s, t) \mapsto 1 \cdot d(t, y)$. Quindi ogni funzione continua di due variabili è limite uniforme di somme di questo tipo. L'@exr:sw-products usa questo fatto per cambiare l'ordine di integrazione.

## Lo spazio $C(K)$ è separabile

::: corollary cor:sw-separable (Lo spazio $C(K)$ è separabile)
Per ogni spazio metrico compatto $K$, lo spazio $C(K)$ è separabile.
:::

::: proof
Per la @prop:cpt-separable lo spazio $K$ ha un insieme numerabile denso $\{a_1, a_2, \dots\}$. Sia $\varphi_k(x) = d(x, a_k)$. Sia $A$ l'algebra dei polinomi in un numero finito delle $\varphi_k$, con termine costante. Contiene $1$. Per $x \ne y$, poniamo $r = d(x, y)$ e scegliamo $a_k$ con $d(x, a_k) < r/2$. Allora $d(y, a_k) \ge r - d(x, a_k) > r/2$, quindi $\varphi_k(x) < \varphi_k(y)$. Per il @thm:sw-stone-weierstrass, $A$ è densa in $C(K)$.

Sia $A_{\mathbb{Q}}$ l'insieme dei polinomi nelle $\varphi_k$ a coefficienti razionali. È numerabile, come unione numerabile di insiemi numerabili. Ciascun elemento di $A$ è limite uniforme di elementi di $A_{\mathbb{Q}}$, poiché si può modificare di poco un coefficiente alla volta, e ogni $\varphi_k$ è limitata su $K$. Dunque $A_{\mathbb{Q}}$ è denso in $C(K)$.
:::

::: lean cor:sw-separable
:::

Lo spazio $\ell^\infty$ delle successioni limitate è lo spazio $C_b(\mathbb{N})$ delle funzioni limitate continue su $\mathbb{N}$, e non è separabile (@thm:mtop-linf-not-separable). L'insieme $\mathbb{N}$ non è compatto, quindi ciò è coerente con il @cor:sw-separable. Per $C[a, b]$ esiste una dimostrazione più breve: i polinomi a coefficienti razionali sono densi (@ex:mtop-separable-spaces).

## Momenti

I numeri $\int_a^b g(x) x^k \, dx$ per $k = 0, 1, 2, \dots$ sono i momenti di $g$.

::: proposition prop:sw-moments (Una funzione continua è determinata dai suoi momenti)
Sia $g \in C[a, b]$ con $\int_a^b g(x) x^k \, dx = 0$ per ogni $k \ge 0$. Allora $g = 0$.
:::

::: proof
Per linearità, $\int_a^b g p = 0$ per ogni polinomio $p$. Scegliamo polinomi $p_n$ con $\lVert g - p_n \rVert_\infty \to 0$. Allora
$$ \int_a^b g^2 = \int_a^b g (g - p_n) \le (b - a) \lVert g \rVert_\infty \lVert g - p_n \rVert_\infty \to 0 . $$
Quindi $\int_a^b g^2 = 0$. Se $g(x_0) \ne 0$ per qualche $x_0$, la funzione continua $g^2$ è positiva in $x_0$, e il suo integrale è positivo per la @prop:ri-positive-integral. Quindi $g = 0$.
:::

## Somme esponenziali

Sia $C[0, \infty]$ lo spazio delle funzioni continue $f$ su $[0, \infty)$ che hanno un limite finito $f(\infty)$ all'infinito, con la norma $\lVert f \rVert_\infty = \sup_{x \ge 0} |f(x)|$. La sostituzione $t = e^{-x}$ manda $[0, \infty)$ su $(0, 1]$. Per $f \in C[0, \infty]$, poniamo $g(t) = f(-\ln t)$ per $0 < t \le 1$ e $g(0) = f(\infty)$. Allora $g \in C[0, 1]$, e $\lVert g \rVert_\infty = \lVert f \rVert_\infty$. I polinomi in $t$ corrispondono alle somme esponenziali
$$ \sum_{k=0}^{n} c_k e^{-kx} . $$
Per il teorema di Weierstrass applicato a $g$, ogni $f \in C[0, \infty]$ è limite uniforme su $[0, \infty)$ di somme esponenziali. L'@exr:sw-exponentials usa questo fatto per gli integrali $\int_0^\infty f(x) e^{-sx} \, dx$.

::: check chk:sw-applications
1. Dimostra che $\{ (x, y) : x^2 + y^2 \le 1 \}$ è compatto, e indica un'algebra densa nello spazio delle funzioni continue su questo insieme.
2. Sia $g \in C[0, 1]$ con $\int_0^1 g(x) x^{2k} \, dx = 0$ per ogni $k \ge 0$. Dimostra che $g = 0$.
3. Quale funzione di $C[0, \infty]$ corrisponde a $g(t) = t^2$ nella sostituzione $t = e^{-x}$?
:::
