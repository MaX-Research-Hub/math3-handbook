---
title: Energia
source: content/N8-fourier-analysis/03-l2-theory/01-ltwo-examples.md
source_hash: "46907c57"
translator: agent
reviewed_by: ""
---

L'energia di un'onda $f$ sulla circonferenza è $\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta$, la media di $|f|^2$. Con il prodotto scalare $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta$ di N7, il coefficiente della @def:fser-fourier-coefficient è $\hat f(n) = \langle e_n, f \rangle$. Per un polinomio trigonometrico $P = \sum_{|n| \le N} c_n e_n$, le relazioni di ortogonalità @eq:fser-orthogonality danno
$$ \lVert P \rVert_2^2 = \sum_{|n| \le N} |c_n|^2 . $$
L'energia della somma è la somma delle energie $|c_n|^2$ delle armoniche, come per vettori ortogonali nel piano. N7 ha dimostrato che lo stesso vale per ogni $f \in L^2(\mathbb{T})$:
$$ \lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2 . $$ {#eq:ltwo-parseval}
Questa è l'identità di Parseval (@thm:hilb-parseval) per il sistema trigonometrico, che è completo per il @thm:hilb-trig-complete. Quella dimostrazione di completezza usava il teorema di Stone-Weierstrass, con il @cor:sw-trigonometric.

::: example ex:ltwo-triangle (L'energia dell'onda triangolare)
L'onda triangolare $f(\theta) = |\theta|$ ha $\lVert f \rVert_2^2 = \frac{\pi^2}{3} \approx 3.2899$ (@chk:fser-circle). I suoi coefficienti sono $\hat f(0) = \frac{\pi}{2}$, $\hat f(n) = -\frac{2}{\pi n^2}$ per $n$ dispari e $0$ per gli altri $n$ (@ex:fser-three-waves). La media porta $\frac{\pi^2}{4} \approx 2.4674$ dell'energia, e la coppia $n = \pm 1$ porta $\frac{8}{\pi^2} \approx 0.8106$. Tutte le altre armoniche insieme portano $0.0119$. Metti queste quote nell'@eq:ltwo-parseval e ottieni $\sum_{k \text{ dispari}} k^{-4} = \frac{\pi^4}{96}$, come chiede la parte 3 dell'@exr:fser-odd-fourth.
:::

La pendenza dell'onda triangolare dà di nuovo la somma di $1/k^2$. L'onda triangolare è continua e di classe $C^1$ a tratti, e la sua derivata è l'onda quadra, che ha energia $1$. Per la @prop:fser-derivative i coefficienti di $f'$ sono $i n \hat f(n)$, quindi l'@eq:ltwo-parseval per $f'$ diventa
$$ 1 = \sum_{n \in \mathbb{Z}} n^2 |\hat f(n)|^2 = \frac{8}{\pi^2} \sum_{k \text{ dispari}, \, k > 0} \frac{1}{k^2} . $$ {#eq:ltwo-slope}
Quindi i reciproci dei quadrati dei numeri dispari hanno somma $\frac{\pi^2}{8} \approx 1.2337$. Il @cor:fser-odd-squares ha trovato questo valore dalla convergenza della serie in $0$. I termini pari $\frac{1}{(2m)^2}$ danno insieme un quarto di $\zeta(2) = \sum_{n \ge 1} \frac{1}{n^2}$. Quindi $\frac34 \zeta(2) = \frac{\pi^2}{8}$ e $\zeta(2) = \frac{\pi^2}{6}$, il valore che N7 ha trovato dall'onda a dente di sega (@prop:hilb-basel).

## Energia dai campioni

Con $M$ campioni $f(\theta_j)$, $\theta_j = 2\pi j / M$, l'energia è vicina alla media di $|f(\theta_j)|^2$, per la formula dei trapezi. I coefficienti $c_n$ dell'@eq:fser-trapezoid sono la trasformata discreta di Fourier dei campioni divisa per $M$. La trasformata è $\sqrt{M}$ volte un'applicazione unitaria (@prop:cip-dft-unitary), quindi la media degli $|f(\theta_j)|^2$ è esattamente $\sum_{n=0}^{M-1} |c_n|^2$. Questa è l'identità di Parseval per $M$ punti.

::: algorithm alg:ltwo-energy (Energia dai campioni)
1. in ingresso una funzione $f$ su $\mathbb{T}$, il numero $M$ di campioni
2. $e \leftarrow \frac{1}{M} \sum_{j=0}^{M-1} |f(\theta_j)|^2$, dove $\theta_j = 2\pi j / M$
3. $c_0, \dots, c_{M-1} \leftarrow$ i coefficienti @eq:fser-trapezoid dei campioni
4. restituisci $e$ e $\sum_{n=0}^{M-1} |c_n|^2$, che sono uguali
:::

```go file=examples/N8/parseval/parseval.go region=energy
e := 0.0
for j := 0; j < M; j++ {
    v := f(2 * math.Pi * float64(j) / float64(M))
    e += v * v
}
return e / float64(M)
```

Per l'onda triangolare e $M = 1025$, i due numeri coincidono a meno di $10^{-9}$, ed entrambi sono entro $10^{-4}$ da $\frac{\pi^2}{3}$.

Ecco come prosegue il capitolo. La Sezione 3.2 dimostra di nuovo la completezza, dal teorema di Fejér. La Sezione 3.3 mostra che ogni successione a quadrato sommabile è una successione di coefficienti. Le Sezioni 3.4 e 3.5 leggono la regolarità e la convergenza assoluta dai coefficienti. La Sezione 3.6 definisce i coefficienti di una misura, e la Sezione 3.7 calcola $\zeta(2k)$.

::: check chk:ltwo-examples
1. Qual è l'energia di $e_3 + 2 e_{-1}$?
2. Nell'@ex:ltwo-triangle, perché la coppia $n = \pm 1$ porta $\frac{8}{\pi^2}$ e non $\frac{4}{\pi^2}$?
3. L'onda quadra ha coefficienti $\frac{2}{\pi i n}$ per $n$ dispari. Perché non le si può applicare l'@eq:ltwo-slope, con la sua derivata al posto di $f'$?
:::
