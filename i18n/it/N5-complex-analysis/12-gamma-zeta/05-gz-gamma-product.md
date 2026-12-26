---
title: I prodotti e la formula di riflessione
source: content/N5-complex-analysis/12-gamma-zeta/05-gz-gamma-product.md
source_hash: "1b4c59da"
translator: agent
reviewed_by: ""
---

L'integrale di Eulero è una descrizione di $\Gamma$. Questa sezione ne dà una seconda, come limite di funzioni razionali, valida su tutto il dominio. Ne seguono le identità principali di $\Gamma$.

## Il limite di Gauss e il prodotto di Weierstrass

::: theorem thm:gz-gamma-product (Limite di Gauss e prodotto di Weierstrass)
Per ogni $z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$,
$$ \Gamma(z) = \lim_{n \to \infty} \frac{n! \, n^z}{z (z + 1) \cdots (z + n)} . $$ {#eq:gz-gauss}
La funzione $\frac{1}{\Gamma}$ si estende a una funzione intera e, con la costante di Eulero $\gamma$,
$$ \frac{1}{\Gamma(z)} = z e^{\gamma z} \prod_{k = 1}^{\infty} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} , $$ {#eq:gz-weierstrass}
dove i prodotti parziali convergono localmente uniformemente su $\mathbb{C}$.
:::

::: proof
Sia $G_n(z)$ la frazione nell'@eq:gz-gauss. Supponiamo dapprima $\operatorname{Re} z = x > 0$. Con la sostituzione $t = nu$ e $n$ integrazioni per parti si ottiene
$$ \int_0^n t^{z - 1} \Big( 1 - \frac{t}{n} \Big)^n \, dt = n^z \int_0^1 u^{z - 1} (1 - u)^n \, du = G_n(z) . $$
Per $0 \le t \le n$ vale $0 \le e^{-t} - (1 - \frac{t}{n})^n \le \frac{t^2}{n} e^{-t}$. Quindi $|\Gamma(z) - G_n(z)|$ è al più $\frac{\Gamma(x + 2)}{n} + \int_n^\infty t^{x - 1} e^{-t} \, dt$, che tende a $0$. Questo dimostra l'@eq:gz-gauss per $\operatorname{Re} z > 0$.

Ora scriviamo $n^{-z} = e^{-z \ln n}$ e $H_n = \sum_{k \le n} \frac1k$. Allora
$$ \frac{1}{G_n(z)} = z \, e^{z (H_n - \ln n)} \prod_{k = 1}^{n} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} . $$
Fissiamo $R > 0$. Per $k \ge 2R$ e $|z| \le R$, il fattore $(1 + \frac{z}{k}) e^{-z/k}$ è $e^{h_k(z)}$ con il logaritmo principale $h_k(z) = \operatorname{Log}(1 + \frac zk) - \frac zk$, e $|h_k(z)| \le \frac{|z|^2}{k^2}$. Per il criterio di Weierstrass (@prop:nsp-m-test) la somma degli $h_k$ converge uniformemente per $|z| \le R$, quindi il prodotto dei fattori con $k \ge 2R$ converge uniformemente. Gli altri fattori, in numero finito, sono polinomi moltiplicati per esponenziali. Poiché $H_n - \ln n \to \gamma$ (@cor:euler-constant), $\frac{1}{G_n}$ converge localmente uniformemente su $\mathbb{C}$ al secondo membro $E(z)$ dell'@eq:gz-weierstrass. Per il @thm:cif-weierstrass, $E$ è intera. Per $\operatorname{Re} z > 0$ si ha $E \Gamma = 1$, quindi per il teorema d'identità $E \Gamma = 1$ su tutto il dominio di $\Gamma$. Questo dà l'@eq:gz-weierstrass, e l'@eq:gz-gauss segue per ogni $z$.
:::

::: lean thm:gz-gamma-product
:::

::: corollary cor:gz-gamma-no-zeros (La funzione gamma non ha zeri)
Si ha $\Gamma(z) \ne 0$ per ogni $z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$. Quindi $\frac{1}{\Gamma}$ è una [[entire-function|funzione intera]] i cui zeri sono gli zeri semplici $0, -1, -2, \dots$.
:::

::: proof
Si ha $E \Gamma = 1$ sul dominio di $\Gamma$, quindi qui $\Gamma$ non ha zeri. Gli zeri di $E$ sono gli zeri $-k$ dei fattori, e ciascuno è semplice.
:::

::: lean cor:gz-gamma-no-zeros
:::

## La formula di riflessione

::: theorem thm:gz-reflection (Formula di riflessione)
Per ogni $z \in \mathbb{C} \setminus \mathbb{Z}$,
$$ \Gamma(z) \, \Gamma(1 - z) = \frac{\pi}{\sin \pi z} . $$ {#eq:gz-reflection}
:::

::: proof
Entrambi i membri sono olomorfi nella regione $\mathbb{C} \setminus \mathbb{Z}$, quindi per il teorema d'identità basta dimostrare l'@eq:gz-reflection per $0 < z = a < 1$. Per il teorema di Fubini e con la sostituzione $s = tx$ nell'integrale interno,
$$ \Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty t^{-a} s^{a - 1} e^{-s - t} \, ds \, dt = \int_0^\infty x^{a - 1} \int_0^\infty e^{-t(1 + x)} \, dt \, dx = \int_0^\infty \frac{x^{a - 1}}{1 + x} \, dx . $$
L'ultimo integrale vale $\frac{\pi}{\sin \pi a}$, per la curva a buco di serratura della @prop:res-keyhole.
:::

::: lean thm:gz-reflection
:::

La @fig:gz-reflection confronta i due membri sulla retta reale. Per $z = \frac12$ la formula dà di nuovo $\Gamma(\frac12)^2 = \pi$. Con la formula di riflessione, $\Gamma$ per $\operatorname{Re} z < \frac12$ è nota a partire dai suoi valori per $\operatorname{Re} z > \frac12$. Il programma che segue usa questo fatto.

::: figure fig:gz-reflection {fig=n5-gz-reflection width=0.5}
La funzione $\frac{\pi}{\sin \pi x}$ per $-1.5 < x < 2.5$ (evidenziata), troncata a $|y| = 8$, e i prodotti $\Gamma(x) \Gamma(1 - x)$ nei punti $x = \frac{k}{10}$ non interi (punti). I punti stanno sulla curva. Per $x = \frac12$ entrambi valgono $\pi$.
:::

In Mathlib l'@eq:gz-reflection è `Complex.Gamma_mul_Gamma_one_sub`, e l'@exr:gz-lean la usa.

## La formula di duplicazione

::: theorem thm:gz-duplication (Formula di duplicazione di Legendre)
Per ogni $z$ con $2z \notin \{0, -1, -2, \dots\}$,
$$ \Gamma(z) \, \Gamma\big( z + \tfrac12 \big) = 2^{1 - 2z} \sqrt\pi \, \Gamma(2z) . $$
:::

::: proof
Applichiamo l'@eq:gz-gauss a $z$ e a $z + \frac12$ con indice $n$, e a $2z$ con indice $2n + 1$. I denominatori sono legati da
$$ \prod_{k = 0}^{n} (z + k) \prod_{k = 0}^{n} \big( z + \tfrac12 + k \big) = 2^{-2n - 2} \prod_{k = 0}^{2n + 1} (2z + k) . $$
Quindi i denominatori si cancellano nel quoziente, e
$$ \frac{\Gamma(z) \Gamma(z + \frac12)}{\Gamma(2z)} = \lim_{n \to \infty} \frac{(n!)^2 \, 2^{2n + 2} \, n^{1/2}}{(2n + 1)!} \Big( \frac{n}{2n + 1} \Big)^{2z} = 2^{-2z} C , $$
dove $C$ è il limite della prima frazione, che non dipende da $z$. Per $z = \frac12$ il primo membro è $\Gamma(\frac12) = \sqrt\pi$, quindi $C = 2\sqrt\pi$.
:::

::: lean thm:gz-duplication
:::

## La funzione beta

::: definition def:gz-beta (Funzione beta)
Per $\operatorname{Re} a > 0$ e $\operatorname{Re} b > 0$ la **funzione beta** è
$$ B(a, b) = \int_0^1 t^{a - 1} (1 - t)^{b - 1} \, dt . $$
:::

::: lean def:gz-beta
:::

::: proposition prop:gz-beta-gamma (Beta e gamma)
Per $\operatorname{Re} a > 0$ e $\operatorname{Re} b > 0$,
$$ B(a, b) = \frac{\Gamma(a) \, \Gamma(b)}{\Gamma(a + b)} . $$
:::

::: proof
Scriviamo $\Gamma(a) \Gamma(b)$ come integrale doppio su $(0, \infty)^2$ e sostituiamo $s = uv$, $t = u(1 - v)$, con $u > 0$, $0 < v < 1$ e jacobiano $u$. L'integrale si spezza in $\int_0^\infty u^{a + b - 1} e^{-u} \, du = \Gamma(a + b)$ moltiplicato per $B(a, b)$. L'@exr:gz-beta chiede i dettagli.
:::

::: lean prop:gz-beta-gamma
:::

Per $a = b = \frac12$ la proposizione dà $\int_0^1 \frac{dt}{\sqrt{t(1 - t)}} = \Gamma(\frac12)^2 = \pi$.

## La formula di Stirling e il calcolo della funzione gamma

La formula di Stirling (@thm:stirling) si estende ad argomenti complessi. Per ogni $\delta > 0$, uniformemente per $|\arg z| \le \pi - \delta$,
$$ \operatorname{Log} \Gamma(z) = \Big( z - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln(2\pi) + O\Big( \frac{1}{|z|} \Big) , $$
dove $\operatorname{Log} \Gamma$ è il logaritmo di $\Gamma$ su $\mathbb{C} \setminus (-\infty, 0]$ che è reale sull'asse positivo. Enunciamo il risultato senza dimostrazione. Ne segue che $|\Gamma(x + iy)|$ decresce come $\sqrt{2\pi} \, |y|^{x - 1/2} e^{-\pi |y|/2}$ per $|y| \to \infty$.

Lanczos ha trovato una serie che calcola $\Gamma$ con la piena precisione del punto mobile in tutto il semipiano $\operatorname{Re} z \ge \frac12$ [@lanczos1964]. Con $g = 7$ e nove numeri $p_0, \dots, p_8$, è
$$ \Gamma(z + 1) \approx \sqrt{2\pi} \, (z + g + \tfrac12)^{z + 1/2} e^{-(z + g + 1/2)} \Big( p_0 + \sum_{k = 1}^{8} \frac{p_k}{z + k} \Big) . $$

::: algorithm alg:gz-lanczos (La funzione gamma di Lanczos e la riflessione)
1. dato $z$, non un intero $n \le 0$
2. se $\operatorname{Re} z < \frac12$
3. | restituisci $\pi / (\sin(\pi z) \, \Gamma(1 - z))$, con il passo 5 per $\Gamma(1 - z)$
4. poni $w = z - 1$, $x = p_0 + \sum_{k = 1}^{8} p_k / (w + k)$ e $t = w + g + \frac12$
5. restituisci $\sqrt{2\pi} \, t^{w + 1/2} e^{-t} x$
:::

I passi 4 e 5 sono la serie.

```go file=examples/N5/zeta/zeta.go region=lanczos
z -= 1
x := complex(lanczos[0], 0)
for i := 1; i < len(lanczos); i++ {
    x += complex(lanczos[i], 0) / (z + complex(float64(i), 0))
}
t := z + complex(lanczosG+0.5, 0)
return complex(math.Sqrt(2*math.Pi), 0) * cmplx.Pow(t, z+0.5) * cmplx.Exp(-t) * x
```

I test del pacchetto verificano $\Gamma(n) = (n - 1)!$ per $n \le 15$ e $\Gamma(\frac12) = \sqrt\pi$ con un errore relativo di $10^{-13}$, la formula di riflessione in alcuni punti, $\Gamma(z + 1) = z \Gamma(z)$ fuori dall'asse reale, e l'identità $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$ dell'@exr:gz-gamma-critical.

::: check chk:gz-gamma-product
1. Usa l'@eq:gz-gauss per $z = 1$ per verificare che il limite è $\Gamma(1) = 1$.
2. Usa la formula di riflessione per calcolare $\Gamma(\frac14) \Gamma(\frac34)$.
3. Usa la @prop:gz-beta-gamma per calcolare $\int_0^1 t^2 (1 - t)^3 \, dt$.
:::
