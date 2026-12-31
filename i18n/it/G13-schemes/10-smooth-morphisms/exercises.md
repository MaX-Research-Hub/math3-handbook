---
title: Esercizi
source: content/G13-schemes/10-smooth-morphisms/exercises.md
source_hash: "fb83c8d8"
translator: agent
reviewed_by: ""
---

::: exercise exr:smo-seven {level=1}
Calcola $f(a + \varepsilon)$ per $f = x^7$ e per $f = x^7 - x$, per ogni $a \in \mathbb{F}_7$. In quali punti di $\mathbb{A}^1$ su $\mathbb{F}_7$ i due morfismi $x \mapsto f(x)$ sono étale?
:::

::: exercise exr:smo-double-point {level=1}
Sia $B = k[x]/(x^2)$. Trova $\Omega_{B/k}$ e la sua dimensione su $k$ se $k$ ha caratteristica $2$, e se ha caratteristica $3$. Per quali caratteristiche $\Omega_{B/k}$ è un $B$-modulo libero?
:::

::: exercise exr:smo-nodal-five {level=1}
Sia $X$ la curva $y^2 = x^3 + x^2$ su $\mathbb{F}_5$. Trova tutti i punti di $X$ su $\overline{\mathbb{F}}_5$ in cui $X$ non è liscia. Trova i vettori tangenti in $(0, 0)$ e in $(-1, 0)$.
:::

::: exercise exr:smo-cubic-quintic {level=1}
1. Trova i fasci canonici di una curva cubica liscia e di una curva quintica liscia in $\mathbb{P}^2_k$.
2. Per quali primi $p$ la curva $x_0^5 + x_1^5 + x_2^5 = 0$ è liscia su $\mathbb{F}_p$?
:::

::: exercise exr:smo-quadratic-rings {level=2}
Sia $d$ un intero non quadrato perfetto e sia $B = \mathbb{Z}[\sqrt{d}]$.

1. Trova $\Omega_{B/\mathbb{Z}}$, il numero dei suoi elementi e la sua lunghezza come gruppo abeliano.
2. Sopra quali primi $\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$ è étale?
3. Ripeti per $\mathbb{Z}[\frac{1 + \sqrt{5}}{2}]$ e confronta con $\mathbb{Z}[\sqrt{5}]$.
:::

::: exercise exr:smo-conic-three {level=2}
Sia $X \subset \mathbb{P}^2_{\mathbb{Z}}$ la conica $x^2 + y^2 = 3z^2$. Trova i primi cattivi di $X$ e della sua parte affine $z \neq 0$, cioè i primi $p$ la cui fibra non è liscia di dimensione relativa $1$. Trova anche tutti i punti in cui $X \to \operatorname{Spec}\mathbb{Z}$ non è liscio.
:::

::: exercise exr:smo-etale-field {level=2}
Sia $k$ un campo e sia $X \to \operatorname{Spec} k$ un morfismo di tipo finito. Dimostra che è étale esattamente quando $X$ è un'unione disgiunta di un numero finito di schemi $\operatorname{Spec} K_i$, dove i $K_i$ sono estensioni separabili finite di $k$.
:::

::: exercise exr:smo-composition {level=2}
Dimostra la parte 2 della @prop:smo-permanence.
:::

::: exercise exr:smo-product-map {level=2}
Sia $k$ un campo e sia $m : \mathbb{A}^2_k \to \mathbb{A}^1_k$ il morfismo $(x, y) \mapsto xy$. Dimostra che $m$ è liscio di dimensione relativa $1$ fuori dall'origine, e non è liscio nell'origine. Poi trova i punti in cui $(x, y) \mapsto x^2y$ è liscio.
:::

::: exercise exr:smo-products {level=2}
Siano $X$ e $Y$ schemi su $S$, e siano $p$ e $q$ le proiezioni di $X \times_S Y$.

1. Dimostra che $\Omega_{X \times_S Y/S} \cong p^\ast\Omega_{X/S} \oplus q^\ast\Omega_{Y/S}$.
2. Siano $X$ e $Y$ lisci su un campo $k$, di dimensioni relative $a$ e $b$. Dimostra che $\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$. Che cos'è $\omega$ per $\mathbb{P}^1_k \times \mathbb{P}^1_k$?
:::

::: exercise exr:smo-lean {level=2 lean=true}
Enuncia e dimostra in Lean che il modulo dei differenziali di un anello di polinomi $R[x_i : i \in I]$ su $R$ è libero.
:::

::: lean exr:smo-lean
:::

::: exercise exr:smo-fifty {level=2 compute=true}
1. Trova i primi cattivi delle $50$ curve $y^2 + y = x^3 + ax + b$ con $-2 \le a \le 2$ e $0 \le b \le 9$. Per quante di esse $3$ è cattivo? Quante ne hanno uno solo?
2. Dimostra che $p$ è cattivo esattamente quando $p$ divide $64a^3 + 27(4b + 1)^2$.
:::

::: exercise exr:smo-open-diagonal {level=3}
1. Sia $f : X \to S$ localmente di tipo finito. Dimostra che $f$ è non ramificato esattamente quando la diagonale $\Delta : X \to X \times_S X$ è un'immersione aperta.
2. Sia $i : Y \to X$ un'immersione chiusa che è étale. Dimostra che $i$ è anche un'immersione aperta.
:::

::: exercise exr:smo-etale-maps {level=3}
Siano $X$ e $Y$ étale su $S$. Dimostra che ogni $S$-morfismo $h : X \to Y$ è étale. Quale parte dell'ipotesi su $Y$ si usa nella dimostrazione?
:::

::: exercise exr:smo-not-reduced {level=3}
Sia $k = \mathbb{F}_p(t)$, sia $X = \operatorname{Spec} k[x, y]/(x^p - ty^p)$ e sia $U \subset X$ l'aperto $y \neq 0$.

1. Trova gli anelli locali di $U$ e dimostra che $U$ è regolare di dimensione $1$. Lo schema $X$ è regolare nell'origine?
2. Sia $k' = k(t^{1/p})$. Dimostra che $U \times_k \operatorname{Spec} k'$ non è ridotto, e che $X$ non è liscio su $k$ in nessun punto.
3. Ora sia $k = \mathbb{F}_p(s, t)$. Dimostra che la curva proiettiva $x^p + sy^p + tz^p = 0$ in $\mathbb{P}^2_k$ è regolare e non liscia in nessun punto.
:::

::: exercise exr:smo-section {level=3}
Sia $X \to S$ liscio di dimensione relativa $d$, sia $\sigma : S \to X$ una sezione e sia $x = \sigma(s)$. Dimostra che esistono un intorno aperto $U$ di $x$ e coordinate étale $g_1, \dots, g_d$ su $U$ tali che $\sigma(S) \cap U$ sia il sottoschema chiuso $g_1 = \dots = g_d = 0$ di $U$.
:::

::: exercise exr:smo-dense {level=3}
1. Sia $k$ un campo perfetto e sia $X$ uno schema ridotto localmente di tipo finito su $k$. Dimostra che i punti in cui $X$ è liscio su $k$ formano un aperto denso.
2. Dai un esempio di uno schema ridotto di dimensione $1$ su $\mathbb{F}_p(t)$ per cui questo insieme è vuoto.
:::

::: exercise exr:smo-minkowski {level=4 source=minkowski1891}
Sia $X$ uno schema connesso e non vuoto, e sia $f : X \to \operatorname{Spec}\mathbb{Z}$ un morfismo finito étale.

1. Sia $x \in X$ un punto chiuso sopra il primo $p$. Dimostra che $\mathcal{O}_{X,x}$ è un anello di valutazione discreta con ideale massimale $(p)$. Scrivi $X$ vicino a $x$ mediante $n$ equazioni in $n$ variabili, e usa l'anello regolare $\mathbb{Z}[x_1, \dots, x_n]$.
2. Dimostra che $X = \operatorname{Spec}\mathcal{O}_K$ per un campo di numeri $K$, e che nessun primo è ramificato in $K$.
3. Usa un teorema della teoria dei numeri per dimostrare che $f$ è un isomorfismo. Quindi $\operatorname{Spec}\mathbb{Z}$ non ha alcun rivestimento étale finito connesso di grado maggiore di $1$.
:::

## Approfondimento

1. «Regolare è una proprietà di uno spazio, liscio è una proprietà di una famiglia.» Spiega questo a un amico con $\operatorname{Spec}\mathbb{Z}[i]$ e con $x^p = t$.
2. La derivata di $x^p$ è $0$ in caratteristica $p$, ma $x^p$ non è costante. Quali enunciati di analisi falliscono per questo motivo? Quali enunciati di questo capitolo richiedono un campo perfetto?
3. Un topologo chiama un'applicazione un rivestimento se è localmente un prodotto con uno spazio discreto. Che cosa conserva «étale» di questa nozione, e a che cosa rinuncia?

Progetto: scegli una curva $y^2 = x^3 + ax + b$ con $a$ e $b$ interi, e trova i suoi primi cattivi con il programma. In ogni punto singolare trova i vettori tangenti e la forma di grado $2$ nell'equazione in quel punto. È un prodotto di due forme lineari su $\mathbb{F}_p$, su $\mathbb{F}_{p^2}$, oppure è un quadrato? Fai una tabella per dieci curve.
