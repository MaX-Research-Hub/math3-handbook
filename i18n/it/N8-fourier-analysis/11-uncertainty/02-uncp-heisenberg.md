---
title: La disuguaglianza di Heisenberg
source: content/N8-fourier-analysis/11-uncertainty/02-uncp-heisenberg.md
source_hash: "d22aa868"
translator: agent
reviewed_by: ""
---

Per $f \in L^2(\mathbb{R})$, $f \ne 0$, la funzione $\frac{|f|^2}{\lVert f \rVert^2}$ è una densità di probabilità. La sua media dice dove si trova $f$, e la sua deviazione standard dice quanto $f$ si allarga da lì.

::: definition def:uncp-spread (Media e dispersione)
Sia $f \in L^2(\mathbb{R})$ con $f \ne 0$ e $xf \in L^2(\mathbb{R})$. La media e la dispersione di $f$ sono
$$ \mu(f) = \frac{1}{\lVert f \rVert^2} \int_{\mathbb{R}} x \, |f(x)|^2 \, dx , \qquad \Delta(f) = \frac{\lVert (x - \mu(f)) f \rVert}{\lVert f \rVert} . $$ {#eq:uncp-spread}
Se $xf \notin L^2(\mathbb{R})$, poni $\Delta(f) = \infty$.
:::

::: lean def:uncp-spread
:::

Il primo integrale converge per la disuguaglianza di Cauchy-Schwarz. Una traslazione di $f$ cambia $\mu(f)$ ma non $\Delta(f)$, e un fattore $e^{2\pi i \eta x}$ non cambia nessuno dei due.

## La disuguaglianza per le funzioni di Schwartz

Sia $f \in \mathcal{S}(\mathbb{R})$. La derivata di $|f|^2 = \overline f f$ è $2 \operatorname{Re}(\overline f f')$. L'integrazione per parti dà
$$ \lVert f \rVert^2 = \int_{\mathbb{R}} |f(x)|^2 \, dx = -2 \operatorname{Re} \int_{\mathbb{R}} x \, \overline{f(x)} \, f'(x) \, dx \le 2 \, \lVert xf \rVert \, \lVert f' \rVert . $$ {#eq:uncp-parts}
La trasformata di $f'$ è $2\pi i \xi \hat f$ (@prop:ftr-derivative), quindi $\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$ per il teorema di Plancherel. Quindi $\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$. Per estendere questo risultato a $L^2(\mathbb{R})$, serve una derivata di $f$ con la sola ipotesi $\xi \hat f \in L^2(\mathbb{R})$.

::: lemma lem:uncp-derivative (La derivata in L²) {lean="none: Mathlib has no weak derivative in L2 by the transform"}
Sia $f \in L^2(\mathbb{R})$ con $\xi \hat f \in L^2(\mathbb{R})$. Sia $g \in L^2(\mathbb{R})$ la funzione tale che $\hat g = 2\pi i \xi \hat f$. Allora, a meno di un insieme di misura nulla, $f$ è continua, e $f(b) - f(a) = \int_a^b g(x) \, dx$ per ogni $a < b$.
:::

::: proof
Per la disuguaglianza di Cauchy-Schwarz applicata a $\frac{1}{1 + |\xi|}$ e $(1 + |\xi|) |\hat f|$, $\hat f$ è integrabile. Quindi, per le due parti del @thm:plch-plancherel, $f$ è quasi ovunque la trasformata inversa di $\hat f$, data dall'integrale, che è continua. Poni $f$ uguale a questa funzione. Poiché $e^{2\pi i b \xi} - e^{2\pi i a \xi} = 2\pi i \xi \int_a^b e^{2\pi i x \xi} \, dx$, e l'ultimo integrale è il coniugato della trasformata di $\mathbf{1}_{[a, b]}$,
$$ f(b) - f(a) = \int_{\mathbb{R}} \overline{\widehat{\mathbf{1}_{[a, b]}}(\xi)} \; 2\pi i \xi \hat f(\xi) \, d\xi = \langle \widehat{\mathbf{1}_{[a, b]}}, \hat g \rangle = \langle \mathbf{1}_{[a, b]}, g \rangle = \int_a^b g(x) \, dx , $$
per la parte 1 del @thm:plch-plancherel.
:::

Quindi su ogni intervallo limitato $f$ è l'integrale di $g$, e la sua parte reale e la sua parte immaginaria sono assolutamente continue (@thm:ldiff-ftc).

::: theorem thm:uncp-heisenberg (Disuguaglianza di Heisenberg) {lean="none: Mathlib has no Heisenberg uncertainty inequality"}
Sia $f \in L^2(\mathbb{R})$ con $f \ne 0$. Allora
$$ \lVert f \rVert^2 \le 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert , $$ {#eq:uncp-heisenberg}
dove un fattore nel secondo membro è $\infty$ se la funzione corrispondente non appartiene a $L^2(\mathbb{R})$. Inoltre
$$ \Delta(f) \, \Delta(\hat f) \ge \frac{1}{4\pi} . $$ {#eq:uncp-heisenberg-spread}
:::

::: proof
Integriamo per parti su $[-R, R]$, mostriamo che i termini al bordo tendono a $0$, e poi trasliamo e moduliamo per ottenere la seconda forma.

Nessuno dei due fattori nell'@eq:uncp-heisenberg è $0$, poiché $xf = 0$ quasi ovunque solo per $f = 0$, e $\hat f \ne 0$ per il @thm:plch-plancherel. Quindi la disuguaglianza vale se un fattore è $\infty$. Supponi entrambi finiti e prendi $f$ e $g$ come nel @lem:uncp-derivative. Un prodotto di funzioni assolutamente continue su $[-R, R]$ è assolutamente continuo. Quindi $x|f|^2$ è l'integrale della sua derivata $|f|^2 + 2x \operatorname{Re}(\overline f g)$ (per il @thm:ldiff-ftc), e
$$ R \big( |f(R)|^2 + |f(-R)|^2 \big) = \int_{-R}^{R} |f|^2 \, dx + 2 \operatorname{Re} \int_{-R}^R x \, \overline{f} \, g \, dx . $$ {#eq:uncp-boundary}
Le funzioni $|f|^2$ e $x \overline f g$ sono integrabili, poiché $f$, $xf$ e $g$ appartengono a $L^2(\mathbb{R})$. Quindi il secondo membro ha un limite $L$ per $R \to \infty$, e $L \ge 0$ perché il primo membro non è mai negativo. Se $L > 0$, allora $|f(R)|^2 + |f(-R)|^2 \ge \frac{L}{2R}$ per ogni $R$ abbastanza grande. Questo contraddice l'integrabilità di $|f|^2$. Quindi $L = 0$, e
$$ \lVert f \rVert^2 = -2 \operatorname{Re} \langle xf, g \rangle \le 2 \, \lVert xf \rVert \, \lVert g \rVert = 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert . $$ {#eq:uncp-cs}

Per la seconda forma possiamo supporre che entrambe le dispersioni siano finite. Poni $h = \mu(f)$, $\eta = \mu(\hat f)$ e $k(x) = e^{-2\pi i \eta x} f(x + h)$. Per la @prop:ftr-rules, estesa a $L^2(\mathbb{R})$ per continuità, $|\hat k(\xi)| = |\hat f(\xi + \eta)|$. Quindi $\lVert k \rVert = \lVert f \rVert$, $\lVert xk \rVert = \Delta(f) \lVert f \rVert$ e $\lVert \xi \hat k \rVert = \Delta(\hat f) \lVert f \rVert$. Applica ora l'@eq:uncp-heisenberg a $k$.
:::

L'@eq:uncp-heisenberg-spread è il **principio di indeterminazione di Heisenberg**. In meccanica quantistica $|f|^2$ è la densità della posizione di una particella, e $|\hat f|^2$ dà quella della sua quantità di moto $p = h\xi$, dove $h$ è la costante di Planck. Lì il principio dice che il prodotto delle deviazioni standard di posizione e quantità di moto è almeno $\frac{h}{4\pi}$.

::: proposition prop:uncp-equality (Il caso di uguaglianza) {lean="none: Mathlib has no Heisenberg inequality and no case of equality"}
Sia $f \in L^2(\mathbb{R})$ con $f \ne 0$.

1. L'uguaglianza vale nell'@eq:uncp-heisenberg se e solo se $f(x) = c \, e^{-\pi a x^2}$ quasi ovunque, con $a > 0$ e $c \ne 0$.
2. L'uguaglianza vale nell'@eq:uncp-heisenberg-spread se e solo se $f(x) = c \, e^{2\pi i \eta x} e^{-\pi a (x - h)^2}$ quasi ovunque, con $a > 0$, $h, \eta \in \mathbb{R}$ e $c \ne 0$.
:::

::: proof
Supponi che valga l'uguaglianza nell'@eq:uncp-heisenberg. Entrambi i fattori sono finiti, e l'@eq:uncp-cs è un'uguaglianza. Quindi la disuguaglianza di Cauchy-Schwarz è un'uguaglianza con un prodotto scalare negativo, e $g = -\lambda x f$ per una costante $\lambda > 0$. Allora $g$ è continua. Per il @lem:uncp-derivative, $f$ è derivabile con $f' = -\lambda x f$, quindi $(f e^{\lambda x^2 / 2})' = 0$. Quindi $f = c \, e^{-\lambda x^2/2}$, e $a = \frac{\lambda}{2\pi}$.

Viceversa, sia $f(x) = e^{-\pi a x^2}$. Allora $|f|^2 = e^{-2\pi a x^2}$ è un multiplo della densità normale di varianza $\frac{1}{4\pi a}$, quindi $\lVert xf \rVert^2 = \frac{1}{4\pi a} \lVert f \rVert^2$. La trasformata è un multiplo di $e^{-\pi \xi^2 / a}$, quindi $\lVert \xi \hat f \rVert^2 = \frac{a}{4\pi} \lVert f \rVert^2$. Il prodotto delle radici è $\frac{1}{4\pi} \lVert f \rVert^2$.

La parte 2 segue dalla parte 1 per la funzione $k$ nella dimostrazione del @thm:uncp-heisenberg. Per il viceversa, osserva che la gaussiana spostata ha medie $h$ e $\eta$, quindi la sua $k$ è un multiplo di $e^{-\pi a x^2}$.
:::

Quindi una gaussiana spostata dà l'uguaglianza nella seconda forma, ma non nella prima.

## Esempi e calcolo

::: example ex:uncp-exponential (L'esponenziale bilatero)
Sia $f(x) = e^{-|x|}$. Allora $\lVert f \rVert^2 = 1$ e $\lVert xf \rVert^2 = 2 \int_0^\infty x^2 e^{-2x} \, dx = \frac12$. Per l'@ex:ftr-four, $\xi \hat f(\xi) = \frac{2\xi}{1 + 4\pi^2\xi^2}$ appartiene a $L^2(\mathbb{R})$. Quindi si applica il @lem:uncp-derivative, con $g(x) = -\operatorname{sgn}(x) e^{-|x|}$, e $2\pi \lVert \xi \hat f \rVert = \lVert g \rVert = 1$. Entrambe le medie sono $0$, e
$$ \Delta(f) \, \Delta(\hat f) = \frac{1}{\sqrt2} \cdot \frac{1}{2\pi} = \frac{\sqrt2}{4\pi} = 0.1125395 . $$
Questo prodotto è $\sqrt2$ volte il minimo $\frac{1}{4\pi} = 0.0795775$. La @fig:uncp-heisenberg mostra le dispersioni come rettangoli nel piano di $x$ e $\xi$.
:::

::: figure fig:uncp-heisenberg {fig=n8-uncp-heisenberg width=0.9}
I rettangoli $[-\Delta(f), \Delta(f)] \times [-\Delta(\hat f), \Delta(\hat f)]$. A sinistra: per $e^{-\pi x^2}$ (linea continua) e $e^{-\pi x^2/4}$ (linea tratteggiata), entrambi di area minima $\frac1\pi = 0.3183$. A destra: per $e^{-|x|}$, di area $\frac{\sqrt2}{\pi} = 0.4502$, con la curva su cui stanno i vertici dei rettangoli di area minima.
:::

Per il rettangolo $\mathbf{1}_{[-1/2, 1/2]}$ vale $\Delta(f) = \frac{1}{\sqrt{12}}$. Ma $|\xi \hat f(\xi)| = \frac{|\sin \pi \xi|}{\pi}$ non è a quadrato integrabile, quindi $\Delta(\hat f) = \infty$. Un salto comporta una dispersione infinita delle frequenze.

L'integrale per $\lVert \xi \hat f \rVert$ converge lentamente quando $f$ ha un punto angoloso. L'algoritmo usa invece $\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$ e i rapporti incrementali.

::: algorithm alg:uncp-spreads (Le due dispersioni con una formula di quadratura)
1. in ingresso $f$ con entrambe le medie $0$ e piccola fuori da $[-R, R]$, e un numero $N$
2. Poni $h = \frac{2R}{N}$, $x_j = -R + jh$ e $y_j = f(x_j)$ per $j = 0, \dots, N$
3. Poni $n_0 = h \sum_j |y_j|^2$ e $n_1 = h \sum_j x_j^2 |y_j|^2$
4. Poni $n_2 = \frac1h \sum_{j < N} |y_{j+1} - y_j|^2$
5. Restituisci $\sqrt{n_1 / n_0}$ e $\frac{1}{2\pi} \sqrt{n_2 / n_0}$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=spreads
h := 2 * r / float64(n)
var n0, n1, n2 float64
for j := 0; j <= n; j++ {
    x := -r + float64(j)*h
    y := f(x)
    n0 += h * y * y
    n1 += h * x * x * y * y
    if j < n {
        d := f(x+h) - y
        n2 += d * d / h
    }
}
return math.Sqrt(n1 / n0), math.Sqrt(n2/n0) / (2 * math.Pi)
```

Con $R = 20$ e $N = 100000$ i prodotti sono $0.0795775$ per la gaussiana e $0.1125395$ per $e^{-|x|}$. Per il rettangolo il secondo risultato cresce senza limite: è $2.2508$ per $h = 10^{-2}$ e $22.508$ per $h = 10^{-4}$.

::: check chk:uncp-heisenberg
1. Come cambiano $\Delta(f)$ e $\Delta(\hat f)$ quando si sostituisce $f(x)$ con $f(2x)$?
2. Calcola $\Delta(f)$ e $\Delta(\hat f)$ per $f(x) = e^{-\pi x^2}$.
3. Perché non esiste $f \ne 0$ tale che $\lVert xf \rVert \le \frac{1}{10} \lVert f \rVert$ e $\lVert \xi \hat f \rVert \le \frac12 \lVert f \rVert$?
:::
