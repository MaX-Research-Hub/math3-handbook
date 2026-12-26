---
title: Linearizzazione di Koenigs in una dimensione
source: content/N10-dynamical-systems/02-hartman-grobman/07-hgr-koenigs.md
source_hash: "4b4015a6"
translator: agent
reviewed_by: ""
---

In una dimensione non c'è risonanza in un punto fisso attrattivo, e la coniugazione alla parte lineare ha una formula. Koenigs la trovò nel 1884 [@koenigs1884]: segui l'orbita di $x$ verso il punto fisso e riscalala con le potenze del moltiplicatore.

::: theorem thm:hgr-koenigs (Linearizzazione di Koenigs)
Sia $f$ un'applicazione di classe $C^2$ in un intorno di $0$ in $\mathbb{R}$ con $f(0) = 0$ e $f'(0) = \lambda$, dove $0 < |\lambda| < 1$. Allora su un opportuno intervallo $[-r, r]$ il limite
$$ \varphi(x) = \lim_{n \to \infty} \frac{f^n(x)}{\lambda^n} $$ {#eq:hgr-koenigs}
esiste uniformemente, $\varphi$ è un diffeomorfismo di classe $C^1$ sulla sua immagine con $\varphi(0) = 0$ e $\varphi'(0) = 1$, e
$$ \varphi(f(x)) = \lambda \, \varphi(x) . $$ {#eq:hgr-schroeder}
Se $\psi$ è un'applicazione di classe $C^1$ in un intorno di $0$ con $\psi(0) = 0$, $\psi'(0) = 1$ e $\psi \circ f = \lambda \psi$ vicino a $0$, allora $\psi = \varphi$ vicino a $0$.
:::

L'applicazione $\varphi$ è la **linearizzazione di Koenigs** di $f$ in $0$, detta anche funzione di Koenigs, e l'@eq:hgr-schroeder è l'equazione di Schröder.

::: proof
Sia $M$ un maggiorante di $\frac12 |f''|$ vicino a $0$. Il teorema di Taylor dà $|f(x) - \lambda x| \le M x^2$ e $|f'(x) - \lambda| \le 2M|x|$. Scegli $r > 0$ così piccolo che $\kappa = |\lambda| + Mr$ soddisfi $\kappa^2 < |\lambda|$. Allora $|f(x)| \le (|\lambda| + M|x|)|x| \le \kappa |x|$ per $|x| \le r$, quindi i punti $x_j = f^j(x)$ soddisfano $|x_j| \le \kappa^j |x|$.

*Convergenza.* Sia $\varphi_n(x) = x_n / \lambda^n$. Allora
$$ |\varphi_{n+1}(x) - \varphi_n(x)| = \frac{|f(x_n) - \lambda x_n|}{|\lambda|^{n+1}} \le \frac{M \kappa^{2n} x^2}{|\lambda|^{n+1}} = \frac{M x^2}{|\lambda|} \Big( \frac{\kappa^2}{|\lambda|} \Big)^n . $$
Il secondo membro è una serie geometrica convergente, quindi $\varphi_n$ converge uniformemente su $[-r, r]$, e $\varphi(0) = 0$. Poiché $\varphi_n(f(x)) = x_{n+1}/\lambda^n = \lambda \varphi_{n+1}(x)$, il limite soddisfa l'@eq:hgr-schroeder.

*Derivata.* Per la regola della catena, $\varphi_n'(x) = \prod_{j=0}^{n-1} f'(x_j)/\lambda = \prod_{j=0}^{n-1} (1 + a_j)$ con $|a_j| \le 2M \kappa^j r / |\lambda|$. La somma di queste maggiorazioni è finita, quindi i prodotti convergono uniformemente a una funzione continua, che non si annulla se $r$ è così piccolo che ogni $|a_j| < 1$. Per il teorema sul limite uniforme delle derivate, $\varphi$ è di classe $C^1$ con $\varphi'(x) = \prod_{j \ge 0} f'(x_j)/\lambda$, e $\varphi'(0) = 1$. Una funzione di classe $C^1$ con derivata di segno costante è un diffeomorfismo sulla sua immagine.

*Unicità.* Sia $g = \psi \circ \varphi^{-1}$ vicino a $0$. È di classe $C^1$ con $g(0) = 0$ e $g'(0) = 1$, e l'@eq:hgr-schroeder per $\psi$ e $\varphi$ dà $g(\lambda y) = \lambda g(y)$. Quindi $g(y) = g(\lambda^n y)/\lambda^n$ per ogni $n$, e il secondo membro tende a $g'(0) y = y$.
:::

La formula dell'@eq:hgr-koenigs è un algoritmo. La dimostrazione maggiora il suo errore con una costante moltiplicata per $(\kappa^2/|\lambda|)^n$, che tende a $0$ rapidamente per punti vicini a $0$, dove $\kappa$ è vicino a $|\lambda|$.

::: algorithm alg:hgr-koenigs (Funzione di Koenigs)
1. In ingresso: un'applicazione $f$ con un punto fisso attrattivo in $0$ e moltiplicatore $\lambda$, un punto $x$ nel suo bacino, un numero $n$ di passi.
2. Poni $y \leftarrow x$, $p \leftarrow 1$.
3. Ripeti $n$ volte: $y \leftarrow f(y)$, $p \leftarrow \lambda p$.
4. In uscita: $y / p$.
:::

```go file=examples/N10/linearize/linearize.go region=koenigs
y, p := x, 1.0
for k := 0; k < n; k++ {
    y = f(y)
    p *= lambda
}
return y / p
```

## Un esempio

Sia $f(x) = x/2 + x^2$, con $\lambda = \frac12$. I suoi punti fissi sono $0$, che è attrattivo, e $\frac12$, che è repulsivo. Una serie di potenze $\varphi(x) = x + a x^2 + b x^3 + \cdots$ soddisfa l'@eq:hgr-schroeder quando
$$ \frac{x}{2} + \Big( 1 + \frac a4 \Big) x^2 + \Big( a + \frac b8 \Big) x^3 + \cdots = \frac x2 + \frac a2 x^2 + \frac b2 x^3 + \cdots , $$
quindi $a = 4$ e $b = \frac{32}{3}$. Ogni coefficiente si ricava da un'equazione lineare il cui fattore principale è $\lambda^m - \lambda$, con $\lambda^m$ da $\varphi(f(x))$ e $\lambda$ da $\lambda \varphi(x)$. Questo fattore non è mai $0$, poiché non c'è risonanza. Con $n = 60$ l'@alg:hgr-koenigs dà $\varphi(0.1) = 0.154233$, $\varphi(0.2) = 0.526459$ e $\varphi(0.3) = 1.638603$, e il pacchetto `linearize` verifica l'@eq:hgr-schroeder con precisione $10^{-12}$.

La funzione $\varphi$ si prolunga oltre l'intervallo del teorema. La formula $\varphi(x) = \lambda^{-k} \varphi(f^k(x))$, con $k$ così grande che $f^k(x)$ è vicino a $0$, definisce $\varphi$ su tutto il bacino di $0$, che è l'intervallo $(-1, \frac12)$. Su $(-\frac14, \frac12)$ l'applicazione $f$ è crescente, $\varphi$ è un diffeomorfismo su $(\varphi(-\frac14), \infty)$, e $\varphi(-\frac14) = -0.098227$. Al crescere di $x$ verso il punto repulsivo $\frac12$, l'orbita di $x$ resta a lungo vicino a $\frac12$, e $\varphi(x)$ tende a $\infty$. Nel punto critico $-\frac14$ la derivata $\varphi'$ si annulla, poiché $f'(-\frac14) = 0$ è un fattore del prodotto nella dimostrazione. La @fig:hgr-koenigs disegna $\varphi$ e la coniugazione.

::: figure fig:hgr-koenigs {fig=n10-hgr-koenigs panels=2 width=1.0}
Funzione di Koenigs di $f(x) = x/2 + x^2$. (a) Il grafico di $\varphi$ sul bacino $(-1, \frac12)$, tagliato all'altezza $4$, con la sua approssimazione cubica $x + 4x^2 + \frac{32}{3} x^3$ vicino a $0$ (tratteggiata). Poiché $f(-\frac12 - x) = f(x)$, il grafico è simmetrico rispetto al punto critico $-\frac14$ e cresce senza limite alle due estremità. (b) L'orbita di $f$ da $x_0 = 0.4$ (in nero) e la sua immagine $\varphi(x_n) = \varphi(x_0)/2^n$ (in colore) in funzione di $n$, su scala logaritmica. L'immagine sta su una retta, e l'orbita le si avvicina al crescere di $x_n$ verso $0$.
:::

Il teorema di Koenigs vale anche per applicazioni olomorfe del piano complesso con $0 < |\lambda| < 1$, con la stessa dimostrazione, e allora $\varphi$ è olomorfa. È il punto di partenza della teoria locale della dinamica complessa, dove il caso $|\lambda| = 1$ porta a questioni di teoria dei numeri, su cioè a quanto bene le frazioni approssimano il numero $\theta$ in $\lambda = e^{2\pi i \theta}$.

::: check chk:hgr-koenigs
1. Trova la funzione di Koenigs di $f(x) = \lambda x / (1 + x)$ per $0 < \lambda < 1$. (Suggerimento: considera $1/f(x)$.)
2. Per $f(x) = x/2 + x^2$, calcola il coefficiente di $x^4$ in $\varphi$.
3. Perché la dimostrazione richiede $\lambda \ne 0$?
:::
