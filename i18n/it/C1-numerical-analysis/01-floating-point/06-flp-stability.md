---
title: Errore in avanti e errore all'indietro
source: content/C1-numerical-analysis/01-floating-point/06-flp-stability.md
source_hash: "f9bdce40"
translator: agent
reviewed_by: ""
---

Gli integrali
$$ I_n = \int_0^1 x^{n} e^{x - 1} \, dx , \qquad n = 0, 1, 2, \ldots $$ {#eq:flp-integrals}
soddisfano $I_0 = 1 - 1/e$ e $I_n = 1 - n I_{n - 1}$. Se esegui questa ricorrenza, che è esatta, in doppia precisione, ottieni $I_{20} = -30.19$, benché ogni $I_n$ sia positivo e $I_{20} < 1/21$. Ogni passo ha un errore relativo vicino a $u$. Per trovare la causa servono due modi di misurare un errore.

## Due misure dell'errore

Sia un algoritmo che calcola $\hat{y}$ come approssimazione di $y = f(x)$, con $x \ne 0$ e $y \ne 0$.

::: definition def:flp-forward-backward (Errore in avanti e errore all'indietro)
L'**errore relativo in avanti** di $\hat{y}$ è $\lvert \hat{y} - y \rvert / \lvert y \rvert$. L'**errore relativo all'indietro** di $\hat{y}$ è
$$ \eta(\hat{y}) = \inf \Bigl\{ \frac{\lvert \Delta x \rvert}{\lvert x \rvert} : f(x + \Delta x) = \hat{y} \Bigr\} , $$ {#eq:flp-backward-error}
la più piccola variazione relativa dei dati per cui $\hat{y}$ è il risultato esatto. È $+\infty$ se una variazione simile non esiste. Per dati e risultati in $\mathbb{R}^n$ e $\mathbb{R}^m$ i valori assoluti diventano norme.
:::

::: lean def:flp-forward-backward
:::

L'errore in avanti chiede di quanto è sbagliata la risposta; l'errore all'indietro chiede per quale problema è esatta. Un algoritmo che per tutti i dati ha un errore all'indietro non superiore a un piccolo multiplo di $u$ ha la [[backward-stability|stabilità all'indietro]] di A2 (@def:nla-backward-stable).

::: example ex:flp-backward-sum (L'errore all'indietro di una somma)
Per il @thm:flp-recursive-sum la somma calcolata è la somma esatta dei dati $x_i (1 + \theta_i)$ con $\lvert \theta_i \rvert \le \gamma_{n - 1}$. Nella norma $\max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$ l'errore all'indietro è al più $\gamma_{n - 1}$, quindi la somma ricorsiva è stabile all'indietro. Una singola operazione ha errore all'indietro al più $u$ (@exr:flp-backward-subtraction).
:::

Un caso contrario: il valore $0.77$ di $(1 - \cos x)/x^2$ nella @sec:flp-cancellation ha un errore all'indietro infinito, poiché $1 - \cos t \le t^2/2$ per ogni reale $t$. Quella formula non è stabile all'indietro. La @fig:flp-error-model mostra i due errori in un'unica figura.

::: figure fig:flp-error-model {fig=c1-flp-error-model width=0.9}
Il dato $x$ nello spazio dei dati (a sinistra) e il risultato $f(x)$ nello spazio dei risultati (a destra). L'algoritmo restituisce $\hat{y}$ al posto di $f(x)$ (freccia tratteggiata $\hat{f}$). L'errore in avanti è la distanza da $f(x)$ a $\hat{y}$. L'errore all'indietro è la distanza da $x$ al dato $\hat{x}$ con $f(\hat{x}) = \hat{y}$. Il numero di condizionamento di $f$ limita quanto si sposta il punto a destra quando si sposta quello a sinistra.
:::

## La regola empirica

L'immagine suggerisce che l'errore in avanti non supera il prodotto del numero di condizionamento per l'errore all'indietro. Questo vale al primo ordine.

::: theorem thm:flp-forward-backward (Errore in avanti dall'errore all'indietro)
Sia $f$ derivabile due volte con derivata seconda continua in un intorno di $x \ne 0$, con $f(x) \ne 0$, e sia $\hat{y} = f(x + \Delta x)$ con $\lvert \Delta x \rvert \le \eta \lvert x \rvert$. Allora esiste una costante $C$, dipendente da $f$ e $x$, tale che per ogni $\eta$ abbastanza piccolo
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \kappa_f(x) \, \eta + C \eta^2 . $$ {#eq:flp-rule}
:::

::: proof
Sia $\lvert f'' \rvert \le M$ su un intervallo $[x - \eta_0 \lvert x \rvert, x + \eta_0 \lvert x \rvert]$ contenuto nell'intorno, e sia $\eta \le \eta_0$. Per il teorema di Taylor con il resto di Lagrange,
$$ f(x + \Delta x) - f(x) = f'(x) \Delta x + \tfrac{1}{2} f''(\xi) \Delta x^2 $$
per un opportuno $\xi$ compreso tra $x$ e $x + \Delta x$. Dividi per $\lvert f(x) \rvert$ e usa $\lvert \Delta x \rvert \le \eta \lvert x \rvert$:
$$ \frac{\lvert \hat{y} - y \rvert}{\lvert y \rvert} \le \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert \eta + \frac{M x^2}{2 \lvert f(x) \rvert} \eta^2 . $$
Il primo fattore è $\kappa_f(x)$ per la @prop:flp-kappa-derivative, e $C = M x^2 / (2 \lvert f(x) \rvert)$.
:::

::: lean thm:flp-forward-backward
:::

Quindi un algoritmo stabile all'indietro produce un errore in avanti di circa $\kappa_f(x) \, u$, e nessun algoritmo può promettere meno, poiché i dati vengono comunque arrotondati. Un errore in avanti grande deriva da un problema mal condizionato o da un errore all'indietro grande, e il teorema separa le due cause. Per una somma si ritrova l'@eq:flp-sum-forward (@exr:flp-condition-examples). È la regola dell'@eq:nla-rule di A2, in una variabile.

## Una ricorrenza instabile

Torniamo agli integrali dell'@eq:flp-integrals. La funzione Go esegue la ricorrenza in avanti.

```go file=examples/C1/floating/cancel.go region=recurrence
in := make([]float64, n+1)
in[0] = 1 - math.Exp(-1)
for k := 1; k <= n; k++ {
    in[k] = 1 - float64(float64(k)*in[k-1]) // multiplies the error by k
}
return in
```

::: proposition prop:flp-recurrence-unstable (La ricorrenza percorsa in avanti e all'indietro)
Gli integrali dell'@eq:flp-integrals soddisfano $I_n = 1 - n I_{n - 1}$ e $1/(n + 2) < I_n < 1/(n + 1)$ per $n \ge 1$. Se la ricorrenza viene eseguita in aritmetica esatta a partire da $I_0 + \varepsilon$, essa produce $I_n + (-1)^{n} n! \, \varepsilon$. Se la ricorrenza $I_{k - 1} = (1 - I_k)/k$ viene eseguita da $I_m + \varepsilon$ fino a $n < m$, essa produce $I_n + (-1)^{m - n} \varepsilon \, n!/m!$.
:::

::: proof
L'integrazione per parti dà
$$ I_n = \Bigl[ x^{n} e^{x - 1} \Bigr]_0^1 - n \int_0^1 x^{n - 1} e^{x - 1} \, dx = 1 - n I_{n - 1} , $$
e $I_0 = 1 - e^{-1}$. Per $0 < x < 1$ si ha $x < e^{x - 1} < 1$; moltiplica per $x^{n}$ e integra per ottenere le disuguaglianze. Gli errori $\varepsilon_n$ della ricorrenza in avanti soddisfano $\varepsilon_n = -n \varepsilon_{n - 1}$, quindi $\varepsilon_n = (-1)^{n} n! \, \varepsilon_0$. All'indietro soddisfano $\varepsilon_{k - 1} = -\varepsilon_k / k$, quindi $\varepsilon_n = (-1)^{m - n} \varepsilon_m \, n!/m!$.
:::

::: lean prop:flp-recurrence-unstable
:::

Il valore memorizzato di $I_0$ è troppo piccolo di $1.24 \cdot 10^{-17}$, e $20!$ volte questa quantità dà $30.24$, che coincide con l'errore di $I_{20}$ in tutte e quattro le cifre. La ricorrenza in avanti è instabile: l'applicazione $I_0 \mapsto I_{20}$ ha un numero di condizionamento superiore a $10^{19}$. All'indietro il fattore è $n!/m!$, quindi va bene perfino partire da $I_m = 0$:

```go file=examples/C1/floating/cancel.go region=backward
in := make([]float64, m+1)
in[m] = 0 // wrong by less than 1/(m+1)
for k := m; k >= 1; k-- {
    in[k-1] = (1 - in[k]) / float64(k)
}
return in[:n+1]
```

Con $m = 60$ l'errore in $n = 25$ è al più $25!/(61 \cdot 60!) \approx 2 \cdot 10^{-59}$. L'esempio Go stampa i valori in avanti e all'indietro, e la @fig:flp-recurrence li disegna:

```text
 0    6.321206e-01  0.6321205588285577
 5    1.455329e-01  0.1455329405730786
10    8.387707e-02  0.0838770701033942
15    5.903379e-02  0.0590175408792978
17    5.719187e-02  0.0527711191689948
18   -2.945367e-02  0.0501198549580943
19    1.559620e+00  0.0477227557962091
20   -3.019239e+01  0.0455448840758181
25    1.927850e+08  0.0370862144237392
```

::: figure fig:flp-recurrence {fig=c1-flp-recurrence width=0.9}
I valori $\lvert I_n \rvert$ per $n = 0, \dots, 25$, calcolati in avanti da $I_0$ (punti) e all'indietro a partire dalla scelta $I_{60} = 0$ (in colore), entrambi in doppia precisione. I valori all'indietro sono corretti fino a $2u$. Quelli in avanti li seguono fino a circa $n = 10$ e poi seguono la linea tratteggiata $1.24 \cdot 10^{-17} \, n!$, cioè l'errore dell'$I_0$ memorizzato moltiplicato per $n!$.
:::

Questo schema ritorna in tutto il volume: una ricorrenza, un'iterazione o un metodo per equazioni differenziali è stabile quando smorza gli errori precedenti. Il Capitolo 11 ne fa un teorema per i metodi a più passi.

::: pitfall pit:flp-small-residual
Non leggere un errore all'indietro piccolo come un errore in avanti piccolo. Per un problema mal condizionato, una risposta esatta per dati vicini può essere lontana da quella vera (@thm:flp-forward-backward).
:::

::: check chk:flp-stability
1. Dimostra che il prodotto calcolato $\operatorname{fl}(xy)$ ha errore all'indietro al più $u$, con solo $x$ modificato.
2. La somma calcolata di $1$ e $-1 + 2^{-52}$ in doppia precisione è esatta. Quali sono i suoi errori in avanti e all'indietro?
3. Con $m = 30$, quanto è piccolo l'errore della ricorrenza all'indietro in $n = 10$?
:::
