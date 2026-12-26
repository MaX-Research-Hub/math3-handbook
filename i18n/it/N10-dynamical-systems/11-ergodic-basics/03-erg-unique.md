---
title: Unica ergodicità
source: content/N10-dynamical-systems/11-ergodic-basics/03-erg-unique.md
source_hash: "b27e7ff6"
translator: agent
reviewed_by: ""
---

Le medie della rotazione aurea nella @fig:erg-opening tendono a $\int_0^1 \cos 2\pi x \, dx$ da ogni punto iniziale, e l'@eq:erg-rotation-sum dà per l'errore la maggiorazione $1.0729/n$, la stessa per ogni punto iniziale. L'applicazione di raddoppio ha un punto fisso e un $2$-ciclo, quindi ha due integrali invarianti con valori diversi su $\cos 2\pi x$, e le sue medie dipendono dal punto iniziale. La differenza sta nel numero di integrali invarianti.

::: definition def:erg-uniquely-ergodic (Applicazione unicamente ergodica)
Un'applicazione continua $f$ di uno spazio metrico compatto è **unicamente ergodica** quando ha uno e un solo integrale invariante.
:::

Per il @thm:erg-krylov-bogolyubov ne ha sempre almeno uno. Un'applicazione con due orbite periodiche non è mai unicamente ergodica, per la @prop:erg-periodic-integral. Quindi l'applicazione di raddoppio, $L$ e $S$ non lo sono.

::: theorem thm:erg-unique-uniform (Convergenza uniforme delle medie)
Sia $f$ unicamente ergodica con integrale invariante $J$. Allora per ogni $\varphi \in C(X)$
$$ \max_{x \in X} \bigl| A_n \varphi(x) - J(\varphi) \bigr| \to 0 \qquad (n \to \infty) . $$
Viceversa, se per ogni $\varphi \in C(X)$ le medie $A_n \varphi$ convergono uniformemente a una costante, allora $f$ è unicamente ergodica.
:::

::: proof
Supponi che per qualche $\varphi$ la convergenza non valga. Allora esistono $\varepsilon > 0$, punti $x_i$ e $n_i \to \infty$ tali che $|A_{n_i} \varphi(x_i) - J(\varphi)| \ge \varepsilon$ per ogni $i$. Per il @thm:erg-krylov-bogolyubov una sottosuccessione dei funzionali $\psi \mapsto A_{n_i} \psi(x_i)$ converge a un integrale invariante $J'$, e $|J'(\varphi) - J(\varphi)| \ge \varepsilon$. Quindi $J' \ne J$, contro l'ipotesi.

Per il viceversa, supponi che $A_n \varphi$ tenda uniformemente alla costante $c(\varphi)$, e sia $J$ un integrale invariante. Per la linearità e l'invarianza $J(A_n \varphi) = \frac1n \sum_{k<n} J(\varphi \circ f^k) = J(\varphi)$. E $|J(A_n \varphi) - c(\varphi)| \le \|A_n \varphi - c(\varphi)\| \to 0$. Quindi $J(\varphi) = c(\varphi)$ per ogni $\varphi$, e $J$ è uno solo.
:::

La convergenza uniforme è la parte forte. Le medie convergono in ogni punto, senza punti iniziali eccezionali, e il tasso non dipende dal punto iniziale.

::: theorem thm:erg-rotation (Le rotazioni irrazionali sono unicamente ergodiche)
Sia $\alpha$ irrazionale. La rotazione $R_\alpha$ di $\mathbb{S}$ è unicamente ergodica, con integrale invariante $\varphi \mapsto \int_0^1 \varphi(x) \, dx$. Quindi $A_n \varphi \to \int_0^1 \varphi \, dx$ uniformemente, per ogni $\varphi \in C(\mathbb{S})$.
:::

::: proof
L'integrale è invariante, come abbiamo visto dopo la @def:erg-invariant-integral. Sia $J$ un integrale invariante, esteso alle funzioni complesse con $J(u + iv) = J(u) + i J(v)$. Per $k \ne 0$, $e_k \circ R_\alpha = e^{2\pi i k \alpha} e_k$, quindi l'invarianza dà $J(e_k) = e^{2\pi i k \alpha} J(e_k)$. Poiché $k\alpha$ non è un intero, $e^{2\pi i k \alpha} \ne 1$ e $J(e_k) = 0$. E $J(e_0) = J(1) = 1$. Quindi $J(P) = \int_0^1 P \, dx$ per ogni polinomio trigonometrico $P = \sum_{|k| \le m} c_k e_k$.

Una funzione reale $\varphi \in C(\mathbb{S})$ è una funzione continua di periodo $1$. Per il @cor:sw-trigonometric, usato per $\varphi(t/2\pi)$, per ogni $\varepsilon > 0$ esiste un polinomio trigonometrico reale $P$ tale che $\|\varphi - P\| < \varepsilon$. Allora
$$ \Bigl| J(\varphi) - \int_0^1 \varphi \, dx \Bigr| \le \bigl| J(\varphi - P) \bigr| + \Bigl| \int_0^1 (P - \varphi) \, dx \Bigr| \le 2\varepsilon . $$
Quindi $J$ è l'integrale. Il resto segue dal @thm:erg-unique-uniform.
:::

Per un polinomio trigonometrico l'errore ha la maggiorazione esplicita $\sum_{k \ne 0} |c_k| / (n |\sin \pi k \alpha|)$ dall'@eq:erg-rotation-sum. È piccola quando $k\alpha$ resta lontano dagli interi per i valori di $k$ che compaiono. Per un $\varphi$ generale il teorema non dà un tasso.

Quando $\alpha = p/q$ ogni punto è periodico di periodo $q$, e ogni orbita dà il suo integrale invariante. La rotazione $R_{1/4}$ del @chk:erg-averages ha limite $0$ da $x = 0$, ma $\varphi(x) = \cos 8\pi x$ ha limite $1$ lì e integrale $0$.

::: pitfall pit:erg-continuous
Il @thm:erg-rotation riguarda le funzioni continue. Sia $\varphi$ uguale a $1$ sull'insieme numerabile $\{k\alpha \bmod 1 : k \ge 0\}$ e a $0$ altrove. Lungo l'orbita di $0$ ogni media vale $1$, mentre l'integrale di Riemann di $\varphi$, se esistesse, sarebbe $0$. Questa $\varphi$ non è integrabile secondo Riemann, e nessun integrale invariante la vede. Le funzioni indicatrici degli intervalli si comportano meglio, e la @sec:erg-weyl li tratta.
:::

L'unica ergodicità non chiede orbite dense. L'applicazione $x \mapsto x/2$ di $[0, 1]$ ha tutte le orbite che tendono a $0$, e il suo unico integrale invariante è $\varphi \mapsto \varphi(0)$ (@exr:erg-unique-not-minimal).

::: check chk:erg-unique
1. L'applicazione identità di uno spazio con un punto è unicamente ergodica? Di uno spazio con due punti?
2. Per quali $\alpha$ l'applicazione $\varphi \mapsto \varphi(0)$ è un integrale invariante di $R_\alpha$?
3. Sia $f$ unicamente ergodica con integrale $J$, e sia $\varphi \ge 0$ con $J(\varphi) = 0$. Dimostra che $A_n \varphi \to 0$ uniformemente.
:::
