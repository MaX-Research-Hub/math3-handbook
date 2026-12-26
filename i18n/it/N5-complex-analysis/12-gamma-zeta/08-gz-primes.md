---
title: Gli zeri e i numeri primi
source: content/N5-complex-analysis/12-gamma-zeta/08-gz-primes.md
source_hash: "63d8bf4f"
translator: agent
reviewed_by: ""
---

La memoria di Riemann collegò gli zeri di $\zeta$ nella striscia critica ai numeri primi. Sia $\pi(x)$ il numero dei primi $p \le x$. Per $x$ grande, $\pi(x)$ è vicino a $x / \ln x$. Questa sezione dimostra il fatto sugli zeri che dà questa legge, ed enuncia la legge e l'ipotesi di Riemann.

## Nessuno zero sulla retta Re s = 1

Il semipiano $\operatorname{Re} s > 1$ è semplicemente connesso e $\zeta$ non vi ha zeri, quindi $\zeta$ ha un logaritmo (@cor:cint-log-simply-connected). Il prodotto di Eulero @eq:gz-euler-product e la serie $-\ln(1 - w) = \sum_{k \ge 1} w^k / k$ ne danno uno:
$$ \log \zeta(s) = \sum_p \sum_{k = 1}^{\infty} \frac{1}{k \, p^{ks}} . $$ {#eq:gz-log-zeta}
La sua parte reale è $\ln |\zeta(s)|$. Con $s = \sigma + it$, la parte reale di $p^{-kit}$ è $\cos(kt \ln p)$.

::: theorem thm:gz-no-zeros-line (Nessuno zero sulla retta Re s = 1)
Per ogni $t \ne 0$ reale, $\zeta(1 + it) \ne 0$.
:::

::: proof
Per ogni $\phi$ reale,
$$ 3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2 \ge 0 . $$
Sia $\sigma > 1$. Prendi la parte reale dell'@eq:gz-log-zeta in $\sigma$, in $\sigma + it$ e in $\sigma + 2it$, con i pesi $3$, $4$ e $1$:
$$ \ln \big| \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it) \big| = \sum_p \sum_{k \ge 1} \frac{3 + 4 \cos \phi_{p,k} + \cos 2\phi_{p,k}}{k \, p^{k\sigma}} \ge 0 , $$
dove $\phi_{p,k} = kt \ln p$. Quindi il prodotto $P(\sigma) = \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it)$ soddisfa $|P(\sigma)| \ge 1$.

Supponi che $\zeta(1 + it) = 0$. Allora $\zeta$ ha uno zero di un ordine $m \ge 1$ in $1 + it$, e $|\zeta(\sigma + it)| \le C (\sigma - 1)$ per $\sigma$ vicino a $1$. Per il @thm:gz-zeta-continuation, $|\zeta(\sigma)| \le \frac{2}{\sigma - 1}$ vicino a $1$. Poiché $2t \ne 0$, $\zeta$ è olomorfa in $1 + 2it$ e $\zeta(\sigma + 2it)$ resta limitata. Quindi
$$ |P(\sigma)| \le \frac{8}{(\sigma - 1)^3} \cdot C^4 (\sigma - 1)^4 \cdot C' = 8 C^4 C' (\sigma - 1) , $$
che tende a $0$ per $\sigma \to 1^+$. Questo contraddice $|P(\sigma)| \ge 1$.
:::

::: lean thm:gz-no-zeros-line
:::

## Il teorema dei numeri primi

::: theorem thm:gz-prime-number (Teorema dei numeri primi)
Per $x \to \infty$,
$$ \pi(x) \sim \frac{x}{\ln x} , \quad \text{cioè} \quad \lim_{x \to \infty} \frac{\pi(x) \ln x}{x} = 1 . $$
:::

::: lean thm:gz-prime-number
:::

Hadamard [@hadamard1896] e de la Vallée Poussin [@vallee1896] lo dimostrarono nel 1896, indipendentemente. Entrambe le dimostrazioni si basano sul @thm:gz-no-zeros-line, insieme a stime per $\zeta$ vicino alla retta $\operatorname{Re} s = 1$ e a un integrale lungo una curva di $\zeta'(s)/\zeta(s)$. Il volume sulla teoria analitica dei numeri dà una dimostrazione completa. Per $x = 10^6$, $\pi(x) = 78498$ e $x / \ln x \approx 72382$, quindi il rapporto è $1.08$. Tende a $1$ lentamente.

## L'ipotesi di Riemann

Riemann calcolò i primi zeri nella striscia e scrisse che è probabile che tutti stiano sulla retta critica [@riemann1859]. Questa è l'**ipotesi di Riemann**: ogni zero di $\zeta$ nella striscia critica $0 < \operatorname{Re} s < 1$ ha parte reale $\frac12$. Nessuno l'ha dimostrata o confutata. Si sa che infiniti zeri stanno sulla retta, e i calcoli l'hanno verificato per più di $10^{12}$ zeri, i primi della striscia.

Sulla retta critica l'equazione funzionale dà una funzione reale. Sia $s = \frac12 + it$ con $t$ reale. Per l'@eq:gz-functional-equation, $\Lambda(\frac12 + it) = \Lambda(\frac12 - it) = \overline{\Lambda(\frac12 + it)}$, quindi $\Lambda(\frac12 + it)$ è reale. Dividi per il modulo del fattore gamma. La funzione di Hardy
$$ Z(t) = \frac{\pi^{1/4} \, \Lambda(\frac12 + it)}{|\Gamma(\frac14 + \frac{it}{2})|} = e^{i\vartheta(t)} \, \zeta\Big( \frac12 + it \Big) , \quad e^{i\vartheta(t)} = \frac{\pi^{-it/2} \, \Gamma(\frac14 + \frac{it}{2})}{|\Gamma(\frac14 + \frac{it}{2})|} , $$ {#eq:gz-hardy-z}
è reale e continua, e $|Z(t)| = |\zeta(\frac12 + it)|$. Ogni cambio di segno di $Z$ su un intervallo contiene uno zero di $\zeta$ sulla retta critica. La figura iniziale di questo capitolo mostra $|Z(t)|$ per $0 \le t \le 40$, con i sei zeri $14.1347$, $21.0220$, $25.0109$, $30.4249$, $32.9351$ e $37.5862$.

## Calcolo della funzione zeta

La serie alternata @eq:gz-eta converge per $\operatorname{Re} s > 0$, ma lentamente. Borwein [@borwein2000] diede dei pesi che la fanno convergere rapidamente. Per un intero $n \ge 1$ sia
$$ d_k = n \sum_{i = 0}^{k} \frac{(n + i - 1)! \, 4^i}{(n - i)! \, (2i)!} \quad (0 \le k \le n) . $$
Allora per $\operatorname{Re} s \ge \frac12$ la somma alternata è
$$ \sum_{m = 1}^{\infty} \frac{(-1)^{m + 1}}{m^s} = \frac{1}{d_n} \sum_{k = 0}^{n - 1} \frac{(-1)^k (d_n - d_k)}{(k + 1)^s} + e_n(s) , $$
e l'errore in $\zeta(s)$ è al più $\frac{2}{(3 + \sqrt8)^n} \cdot \frac{1}{|\Gamma(s)| \, |1 - 2^{1 - s}|}$. Poiché $1/|\Gamma(\frac12 + it)| = \sqrt{\cosh(\pi t)/\pi}$ (@exr:gz-gamma-critical), $n$ deve crescere in proporzione a $|t|$.

::: algorithm alg:gz-zeta (La funzione zeta con i pesi di Borwein)
1. dato $s \ne 1$ e il numero $n$
2. se $\operatorname{Re} s < \frac12$
3. | restituisci $2^s \pi^{s - 1} \sin(\frac{\pi s}{2}) \, \Gamma(1 - s) \, \zeta(1 - s)$, con $\Gamma$ calcolata tramite l'@alg:gz-lanczos
4. calcola $d_0, \dots, d_n$, ogni termine della somma a partire dal precedente
5. poni $\eta = \sum_{k = 0}^{n - 1} (-1)^k \frac{d_n - d_k}{d_n} (k + 1)^{-s}$
6. restituisci $\eta / (1 - 2^{1 - s})$
:::

Il passo 3 è l'@eq:gz-asymmetric con $s$ e $1 - s$ scambiati. Il passo 5 è la somma.

```go file=examples/N5/zeta/zeta.go region=eta
d := weights(n)
var sum complex128
for k := 0; k < n; k++ {
    e := complex((d[n]-d[k])/d[n], 0)
    if k%2 == 1 {
        e = -e
    }
    sum += e * cmplx.Pow(complex(float64(k+1), 0), -s)
}
return sum
```

I test verificano $\zeta(2) = \frac{\pi^2}{6}$, $\zeta(4)$, $\zeta(0) = -\frac12$, $\zeta(-1) = -\frac1{12}$ e $\zeta(-3) = \frac1{120}$, e i sei zeri sulla retta critica per $0 < t < 40$. Con $n = 60$ i cambi di segno di $Z$ sono vicino a $14.13$, $21.02$ e $25.01$, e il metodo di bisezione li trova con precisione $10^{-9}$. L'@exr:gz-hardy-zeros chiede questo calcolo.

::: check chk:gz-primes
1. Verifica l'identità $3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2$.
2. Perché la dimostrazione del @thm:gz-no-zeros-line non funziona per $t = 0$?
3. La funzione di Hardy cambia segno vicino a $14.13$. Perché questo dà uno zero di $\zeta$ sulla retta critica e non solo vicino alla retta?
:::
