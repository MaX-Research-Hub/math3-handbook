---
title: Estrazione di campioni
source: content/P1-probability/06-continuous-distributions/06-cl-sampling.md
source_hash: "3606a9bb"
translator: agent
reviewed_by: ""
---

Con quale frequenza un servizio di assistenza è sovraccarico? Un programma può simulare più volte il servizio. Per farlo, ha bisogno di campioni delle distribuzioni di questo capitolo. Un computer produce numeri che si comportano come campioni indipendenti di $\operatorname{Unif}(0, 1)$, e il Capitolo 13 studia come lo fa. Qui ci poniamo una domanda più semplice: come si trasformano numeri uniformi in campioni di una data distribuzione?

## Inversione

La trasformazione quantile del Capitolo 3 risponde alla domanda per ogni distribuzione. Se $F$ è una funzione di ripartizione e $U \sim \operatorname{Unif}(0, 1)$, allora $F^{-1}(U)$ ha funzione di ripartizione $F$ (@thm:quantile-transform). Quando $F$ è continua e strettamente crescente su un intervallo $(c, d)$, con $F = 0$ a sinistra e $F = 1$ a destra, la funzione quantile $F^{-1}$ su $(0, 1)$ è la [[inverse-function|funzione inversa]] ordinaria di $F$ su $(c, d)$. Quindi una distribuzione è facile da campionare quando l'equazione $F(x) = u$ si risolve con una formula.

| distribuzione | $F(x)$ | campione $F^{-1}(U)$ |
|---|---|---|
| $\operatorname{Unif}(a, b)$ | $(x - a)/(b - a)$ | $a + (b - a) U$ |
| $\operatorname{Exp}(\lambda)$ | $1 - e^{-\lambda x}$ | $-\ln(1 - U)/\lambda$ |
| $\operatorname{Cauchy}(x_0, \gamma)$ | $\frac12 + \frac1\pi \arctan\big( (x - x_0)/\gamma \big)$ | $x_0 + \gamma \tan\big( \pi (U - \frac12) \big)$ |
| $\operatorname{Beta}(\alpha, 1)$ | $x^\alpha$ | $U^{1/\alpha}$ |
| $\mathcal{N}(0, 1)$ | $\Phi(x)$ | $\Phi^{-1}(U)$, con un programma |

Il campione della distribuzione esponenziale si può scrivere anche come $-\ln(U)/\lambda$, perché $1 - U$ ha la stessa distribuzione di $U$ (@prop:cl-uniform-facts). Questa è la forma dell'@ex:rv-exponential-from-uniform. Il campione di Cauchy è il faro della @prop:cl-cauchy-tangent, con l'angolo $\pi(U - \frac12)$.

::: example ex:cl-sample-exponential (Un esempio svolto: tre attese)
Un programma estrae i numeri uniformi $0.12$, $0.65$ e $0.97$. Trasformali in campioni di $\operatorname{Exp}(2)$ e della distribuzione di Cauchy standard.

Con $-\ln(1 - u)/2$ ottieni $-\ln(0.88)/2 \approx 0.064$, $-\ln(0.35)/2 \approx 0.525$ e $-\ln(0.03)/2 \approx 1.753$. Con $\tan(\pi(u - \frac12))$ ottieni $\tan(-0.38\pi) \approx -2.53$, $\tan(0.15\pi) \approx 0.51$ e $\tan(0.47\pi) \approx 10.58$. La funzione $F^{-1}$ è crescente, quindi l'ordine dei campioni coincide con l'ordine dei numeri uniformi.
:::

## La distribuzione normale per inversione

Per la distribuzione normale non esiste una formula per $\Phi^{-1}$, ma un programma può risolvere numericamente $\Phi(x) = u$. Poiché $\Phi$ è continua e strettamente crescente, il metodo di bisezione funziona. Si parte da un intervallo $[\ell, r]$ con $\Phi(\ell) < u < \Phi(r)$. Si guarda il punto medio $m$, si mantiene la metà dove avviene il cambio di segno e si ripete. La funzione `Quantile` del pacchetto `examples/P1/normalcdf` lo fa usando il valore di riferimento dell'@eq:cl-phi-erf.

```go file=examples/P1/normalcdf/normalcdf.go region=quantile
lo, hi := -40.0, 40.0 // PhiErf(lo) < p < PhiErf(hi)
for i := 0; i < 100; i++ {
    mid := (lo + hi) / 2
    if PhiErf(mid) < p {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

Dopo 100 dimezzamenti l'intervallo ha lunghezza $80 / 2^{100}$, ben al di sotto della precisione di un `float64`, quindi il risultato è limitato solo dalla precisione di `PhiErf`. Per esempio, `Quantile(0.975)` restituisce $1.959963984540054$, il ben noto $1.96$ della @sec:cl-normal. La funzione `Normal` del pacchetto applica `Quantile` a un numero uniforme. Ogni distribuzione normale si ottiene da quella standard: $\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$ per il @thm:normal-affine.

La bisezione è lenta, perché ogni campione richiede 100 valutazioni della funzione errore. Le librerie reali usano metodi più veloci. Nel 1958 George Box e Mervin Muller trovarono un modo di trasformare due numeri uniformi indipendenti $U_1$ e $U_2$ in due numeri normali standard indipendenti [@box1958]:
$$ Z_1 = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Z_2 = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
L'idea è il tiro al bersaglio dell'@ex:cl-dart, letto al contrario. Il quadrato della distanza $R^2 = Z_1^2 + Z_2^2$ deve essere $\operatorname{Exp}(\frac12)$, e $-2 \ln U_1$ è un campione di questa distribuzione. L'angolo del punto deve essere uniforme, e $2\pi U_2$ è uniforme. La dimostrazione che $Z_1$ e $Z_2$ sono indipendenti e normali richiede il cambio di variabile per densità congiunte del Capitolo 7. La dà il Capitolo 13.

## Somme e altre trasformazioni

Alcune distribuzioni sono facili da campionare grazie ai loro legami con altre distribuzioni.

- $\operatorname{Gamma}(r, \lambda)$ per un intero $r$: la somma di $r$ campioni indipendenti $\operatorname{Exp}(\lambda)$, cioè $-\ln(U_1 U_2 \cdots U_r)/\lambda$ (il Capitolo 7 dimostra la legge della somma).
- $\chi^2(k)$: la somma dei quadrati di $k$ campioni normali standard indipendenti, come nella @fig:cl-chi-squared.
- La distribuzione log-normale: $e^{\mu + \sigma Z}$ per un campione normale standard $Z$.
- $\operatorname{Beta}(k, n + 1 - k)$: il $k$-esimo più piccolo di $n$ campioni uniformi indipendenti (@exr:cl-beta-order-statistics).

Per altre distribuzioni, il metodo del rifiuto estrae punti sotto una densità semplice che sta sopra quella voluta, e conserva i punti sotto la densità voluta. Luc Devroye (1986) raccoglie questi metodi per centinaia di distribuzioni [@devroye1986], e il Capitolo 13 dimostra che il metodo del rifiuto è corretto.

Un controesempio: una densità nota solo a meno di una costante moltiplicativa è difficile da campionare con questi metodi. Il Capitolo 13 tratta queste distribuzioni con catene di Markov.

::: pitfall pit:cl-log-zero (Il logaritmo di zero)
Molti generatori restituiscono numeri in $[0, 1)$, quindi può accadere che $U = 0$, con una probabilità piccola. Allora $-\ln(U)/\lambda$ è $+\infty$, e il programma fallisce o restituisce un valore errato. Usa $-\ln(1 - U)/\lambda$, che è sicuro su $[0, 1)$, oppure estrai di nuovo quando $U = 0$, come fa la funzione `Normal`.
:::

::: check chk:cl-sampling
1. Dai una formula che trasformi un numero uniforme $U$ in un campione di $\operatorname{Unif}(-1, 3)$, e una che lo trasformi in un campione di $\operatorname{Exp}(\frac12)$.
2. La densità $2x$ su $[0, 1]$ è $\operatorname{Beta}(2, 1)$. Trova una formula per un campione di questa distribuzione, e il campione per $U = 0.25$.
3. Spiega come campionare $\mathcal{N}(10, 9)$ a partire dalla funzione `Normal`.
:::
