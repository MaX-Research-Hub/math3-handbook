---
title: La formula di inversione
source: content/N8-fourier-analysis/05-fourier-transform/06-ftr-inversion.md
source_hash: "f52fd5f9"
translator: agent
reviewed_by: ""
---

La somma di Riemann nell'@eq:ftr-riemann-sum suggeriva che $f$ si ricostruisce da $\hat f$ con lo stesso integrale ma con il segno opposto. Ora diamo un nome a quell'integrale, dimostriamo una formula che sposta il cappello da un fattore all'altro e poi dimostriamo l'inversione.

::: definition def:ftr-inverse (Trasformata inversa)
Sia $g \in L^1(\mathbb{R}^n)$. La sua trasformata inversa è la funzione
$$ \check g(x) = \int_{\mathbb{R}^n} g(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi , \qquad x \in \mathbb{R}^n . $$
:::

::: lean def:ftr-inverse
:::

Quindi $\check g(x) = \hat g(-x)$, e tutto quello che abbiamo dimostrato per $\hat g$ vale anche per $\check g$.

::: theorem thm:ftr-multiplication (Formula di moltiplicazione)
Siano $f, g \in L^1(\mathbb{R}^n)$. Allora
$$ \int_{\mathbb{R}^n} \hat f(y) \, g(y) \, dy = \int_{\mathbb{R}^n} f(x) \, \hat g(x) \, dx . $$ {#eq:ftr-multiplication}
:::

::: proof
Entrambi gli integrali convergono, poiché $\hat f$ e $\hat g$ sono limitate. La funzione $f(x) g(y) e^{-2\pi i x \cdot y}$ è integrabile su $\mathbb{R}^n \times \mathbb{R}^n$, con integrale del modulo uguale a $\lVert f \rVert_1 \lVert g \rVert_1$. Integrando prima in $x$ si ottiene il primo membro, e integrando prima in $y$ ottieni il secondo, per il @thm:fub-fubini.
:::

::: lean thm:ftr-multiplication
:::

Questa identità è la **formula di moltiplicazione**. Il Capitolo 6 la usa per dimostrare il teorema di Plancherel su $\mathcal{S}(\mathbb{R}^n)$. Il Capitolo 8 la usa per definire la trasformata di una distribuzione temperata $T$ come $\hat T(\varphi) = T(\hat \varphi)$.

Per l'inversione serve qualcosa che sostituisca l'unità della convoluzione, che non esiste (Sezione 5.3). Sulla circonferenza, il Capitolo 2 usava i buoni nuclei: funzioni positive di media $1$ la cui massa si concentra in $0$ (@def:fejr-good-kernel). Su $\mathbb{R}^n$ questo ruolo spetta alle gaussiane. Per $\delta > 0$ sia
$$ G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta} , \qquad \hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2} , $$ {#eq:ftr-gauss-kernel}
dove la trasformata viene dalla parte 2 del @thm:ftr-gaussian con $\frac{1}{\delta}$ al posto di $\delta$. Allora $G_\delta > 0$ e $\int G_\delta = \hat G_\delta(0) = 1$. La sostituzione $x = \sqrt{\delta} \, y$ dà $\int_{|x| > \eta} G_\delta = \int_{|y| > \eta / \sqrt{\delta}} e^{-\pi |y|^2} \, dy$, che tende a $0$ per $\delta \to 0$ per ogni $\eta > 0$.

Queste sono le proprietà da 1 a 3 della @def:fejr-good-kernel, con $\mathbb{R}^n$ al posto della circonferenza e $\delta \to 0$ al posto di $n \to \infty$. La dimostrazione delle parti 2 e 3 del @thm:fejr-good-kernel funziona senza modifiche. Spezza l'integrale $\int G_\delta(y) (f(x - y) - f(x)) \, dy$ in $|y| = \eta$. Se $f$ è limitata e uniformemente continua, allora $G_\delta * f \to f$ uniformemente. Se $f \in L^1(\mathbb{R}^n)$, allora $\lVert G_\delta * f - f \rVert_1 \to 0$, per la continuità della traslazione (@prop:lsp-translation).

::: theorem thm:ftr-inversion (Inversione di Fourier)
1. Sia $f \in \mathcal{S}(\mathbb{R}^n)$. Allora $f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$ per ogni $x$. La trasformata di Fourier è una biiezione di $\mathcal{S}(\mathbb{R}^n)$ su se stessa, con inversa $g \mapsto \check g$, ed entrambe le applicazioni sono continue.
2. Sia $f \in L^1(\mathbb{R}^n)$ con $\hat f \in L^1(\mathbb{R}^n)$. Allora $f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$ per quasi ogni $x$, e per ogni $x$ in cui $f$ è continua.
:::

::: lean thm:ftr-inversion
:::

La formula $f = (\hat f)^\vee$ è la **formula di inversione di Fourier**. Dice che $f$ è una sovrapposizione delle onde $e^{2\pi i x \cdot \xi}$ con ampiezze $\hat f(\xi)$.

::: proof
Il piano prevede tre passi.

1. La formula di moltiplicazione scrive $G_\delta * f$ come integrale di $\hat f$ rispetto a un fattore gaussiano.
2. Per $\delta \to 0$, quell'integrale tende a $\check{\hat f}$ per convergenza dominata.
3. La proprietà del nucleo dà $G_\delta * f \to f$, uniformemente o in $L^1$.

Passo 1. Fissa $x$ e poni $g(\xi) = e^{2\pi i x \cdot \xi} e^{-\pi \delta |\xi|^2}$. Per la parte 2 del @thm:ftr-gaussian e la parte 2 della @prop:ftr-rules, $\hat g(y) = G_\delta(y - x)$. Poiché $G_\delta$ è pari, il @thm:ftr-multiplication dà
$$ \int_{\mathbb{R}^n} \hat f(\xi) \, e^{-\pi \delta |\xi|^2} e^{2\pi i x \cdot \xi} \, d\xi = \int_{\mathbb{R}^n} f(y) \, G_\delta(x - y) \, dy = (G_\delta * f)(x) . $$ {#eq:ftr-gauss-means}

Passo 2. In entrambe le parti $\hat f \in L^1$: nella parte 1 per il @thm:ftr-schwartz-invariant. La funzione integranda del primo membro è maggiorata in modulo da $|\hat f|$ e tende a $\hat f(\xi) e^{2\pi i x \cdot \xi}$. Per il @thm:mct-dominated il primo membro tende a $\check{\hat f}(x)$ per ogni $x$ per $\delta \to 0$.

Passo 3. Nella parte 1, $f$ è limitata e uniformemente continua, quindi $G_\delta * f(x) \to f(x)$ per ogni $x$. Questo dà $f = \check{\hat f}$. L'applicazione $g \mapsto \check g$ manda $\mathcal{S}(\mathbb{R}^n)$ in se stesso in modo continuo, perché $\check g(x) = \hat g(-x)$. Applicata a $f(-x)$, la formula dà $(\check f)^\wedge = f$. Quindi le due applicazioni sono inverse l'una dell'altra.

Nella parte 2, $G_\delta * f \to f$ in $L^1$. Per il @thm:lsp-riesz-fischer una successione $\delta_k \to 0$ dà $G_{\delta_k} * f \to f$ quasi ovunque. Quindi $f = \check{\hat f}$ quasi ovunque. La funzione $\check{\hat f}$ è continua per il @thm:ftr-riemann-lebesgue. Se $f$ è continua in $x$, allora ogni intorno di $x$ contiene punti in cui le due funzioni coincidono, quindi $f(x) = \check{\hat f}(x)$.
:::

La parte 1 dà anche $\hat{\hat f}(x) = f(-x)$ su $\mathcal{S}(\mathbb{R}^n)$, quindi applicando la trasformata quattro volte ottieni l'identità. Il Capitolo 6 trova gli autovalori $1$, $-i$, $-1$ e $i$, gli unici possibili. L'ipotesi $\hat f \in L^1$ della parte 2 non vale per l'indicatrice di un intervallo. La Sezione 5.7 inverte quella trasformata come integrale improprio.

::: corollary cor:ftr-injective (Unicità) {lean="none: Mathlib has Fourier inversion for continuous functions with integrable transform but no uniqueness for all of L1"}
Siano $f, g \in L^1(\mathbb{R}^n)$ con $\hat f = \hat g$. Allora $f = g$ quasi ovunque.
:::

::: proof
La trasformata di $f - g$ è $0$, che è integrabile. Per la parte 2 del @thm:ftr-inversion, $f - g$ è $0$ quasi ovunque.
:::

L'integrale di inversione si può calcolare su $[-R, R]$ al posto della retta.

::: algorithm alg:ftr-inverse (Trasformata inversa con la formula dei trapezi)
1. in ingresso $g$, un punto $x$, una semiampiezza $R$ e un numero di passi $M$
2. poni $h = 2R / M$ e $\xi_j = -R + jh$ per $j = 0, \dots, M$
3. restituisci $h \sum_{j=0}^{M} w_j g(\xi_j) e^{2\pi i x \xi_j}$, con $w_0 = w_M = \frac12$ e gli altri $w_j = 1$
:::

```go file=examples/N8/ftrans/ftrans.go region=inverse
h := 2 * R / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    xi := -R + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*g(xi), 0) * cmplx.Exp(complex(0, 2*math.Pi*x*xi))
}
return s
```

Per $g(\xi) = \frac{2}{1 + 4\pi^2 \xi^2}$ l'integrale su $[-R, R]$ in $x = 0$ è $\frac{2}{\pi} \arctan(2\pi R)$. L'@alg:ftr-inverse restituisce $0.8995$ per $R = 1$ e $0.9747$ per $R = 4$. Il limite è $e^{0} = 1$, e il valore gli si avvicina come $1 - \frac{1}{\pi^2 R}$. La @fig:ftr-inversion mostra gli integrali troncati come funzioni di $x$. Sono lisce e arrotondano il punto angoloso di $e^{-|x|}$.

::: figure fig:ftr-inversion {fig=n8-ftr-inversion width=0.85}
Gli integrali $\int_{-R}^{R} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi$ per $R = 1$ (linea punteggiata) e $R = 4$ (linea tratteggiata), e il loro limite $e^{-|x|}$ (linea continua), su $[-2, 2]$. In $x = 0$ valgono $0.8995$ e $0.9747$. Lontano da $0$ le curve sono vicine a $e^{-|x|}$, con piccole increspature.
:::

::: check chk:ftr-inversion
1. Usa il @thm:ftr-multiplication con $f = g = e^{-\pi x^2}$ e controlla la formula in questo caso.
2. Calcola $\check g$ per $g(\xi) = e^{-\pi \xi^2} e^{2\pi i \xi}$.
3. Sia $f \in L^1(\mathbb{R})$ con $\hat f(\xi) = e^{-2\pi |\xi|}$. Quanto vale $f$ e perché è unica?
:::
