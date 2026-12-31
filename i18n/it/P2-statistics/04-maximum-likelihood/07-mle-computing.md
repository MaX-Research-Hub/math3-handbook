---
title: Calcolo dello stimatore
source: content/P2-statistics/04-maximum-likelihood/07-mle-computing.md
source_hash: "b83a9ba9"
translator: agent
reviewed_by: ""
---

Nei modelli finora visti, l'equazione di verosimiglianza aveva una soluzione in forma chiusa. Nella maggior parte dei modelli non è così. La forma di una legge gamma, la posizione di una legge di Cauchy e i pesi di una miscela richiedono tutti un metodo numerico. Questa sezione usa il [[newton-method|metodo di Newton]] da N1 (@def:newton-iteration) sul punteggio, e una variante statistica di esso.

## Metodo di Newton e scoring di Fisher

Per risolvere $S_n(\theta) = 0$, il metodo di Newton sostituisce $S_n$ vicino al punto corrente $\theta_k$ con la sua retta tangente, e si sposta alla radice della retta:
$$ \theta_{k+1} = \theta_k - \frac{S_n(\theta_k)}{S_n'(\theta_k)} = \theta_k + \frac{S_n(\theta_k)}{-\ell_n''(\theta_k)} . $$
Vicino a una radice con $\ell_n'' < 0$, la convergenza è quadratica (@thm:newton-quadratic). Lungi da essa, il passo può andare nella direzione sbagliata o essere troppo grande. Due modifiche rendono il metodo più sicuro. La prima è compiere un passo solo se non abbassa $\ell_n$, e dimezzarlo finché non lo fa. La seconda sostituisce la curvatura casuale $-\ell_n''(\theta_k)$ con la sua media $I_n(\theta_k)$, che è positiva.

::: algorithm alg:mle-newton (Metodo di Newton e scoring di Fisher per l'MLE)
In ingresso: la log-verosimiglianza $\ell_n$ con le sue derivate prima e seconda, un punto iniziale $\theta_0$, una tolleranza $\tau$, e opzionalmente l'informazione $I_n$. In uscita: un punto dove il punteggio è vicino a 0.

1. Poni $k = 0$.
2. Calcola $\ell_n(\theta_k)$, $S_n(\theta_k)$ e $\ell_n''(\theta_k)$.
3. Se $I_n$ è data, poni $d = \frac{S_n(\theta_k)}{I_n(\theta_k)}$ (scoring). Altrimenti, se $\ell_n''(\theta_k) < 0$, poni $d = -\frac{S_n(\theta_k)}{\ell_n''(\theta_k)}$ (Newton). Altrimenti porre $d = S_n(\theta_k)$, un passo in salita.
4. Finché $\ell_n(\theta_k + d) < \ell_n(\theta_k)$, dimezza $d$, al massimo 40 volte.
5. Poni $\theta_{k+1} = \theta_k + d$. Se $|d| < \tau$, fermati e restituisci $\theta_{k+1}$. Altrimenti aumenta $k$ di 1 e torna al passo 2.
:::

Il passo $\theta_{k+1} = \theta_k + \frac{S_n(\theta_k)}{I_n(\theta_k)}$ è lo **scoring di Fisher**. Poiché $I_n > 0$, il passo sale sempre lungo il punteggio. Il pacchetto `examples/P2/mle` implementa tutti e due i metodi in un unico ciclo:

```go file=examples/P2/mle/mle.go region=newton
p := Path{Theta: []float64{theta0}}
theta := theta0
for range maxIter {
    l, s, h := f(theta)
    var d float64
    switch {
    case info != nil:
        d = s / info(theta) // Fisher scoring
    case h < 0:
        d = -s / h // Newton
    default:
        d = s // no curvature to use: go uphill
    }
    for k := 0; k < 40; k++ { // halve the step until l does not fall
        if l2, _, _ := f(theta + d); l2 >= l {
            break
        }
        d /= 2
    }
    theta += d
    p.Theta = append(p.Theta, theta)
    if math.Abs(d) < tol {
        p.Converged = true
        break
    }
}
return p
```

La funzione `f` restituisce $\ell_n$, $S_n$ e $\ell_n''$ in un punto, e `info` è la funzione di informazione o `nil`. In una famiglia esponenziale i due metodi coincidono.

::: proposition prop:mle-fisher-scoring (Lo scoring coincide con Newton in una famiglia esponenziale)
In una famiglia esponenziale a un parametro in forma naturale, $-\ell_n''(\eta) = I_n(\eta)$ per ogni campione e ogni $\eta$. Quindi lo scoring di Fisher e il metodo di Newton compiono gli stessi passi.
:::

::: proof
A meno di una costante, $\ell_n(\eta) = \eta \sum_i T(x_i) - nA(\eta)$, quindi $-\ell_n''(\eta) = nA''(\eta)$, che non dipende dai dati. La sua media è se stessa, e $I_n(\eta) = -E_\eta \ell_n''(\eta) = nA''(\eta)$ per il @thm:mle-information-identity.
:::

::: lean prop:mle-fisher-scoring
:::

## La forma di una legge gamma

::: example ex:mle-gamma-shape
Siano $x_1, \dots, x_n$ un campione dalla legge gamma con la forma $a$ e il tasso $b$ (@def:gamma-law), con densità $\frac{b^a}{\Gamma(a)} x^{a-1} e^{-bx}$. Poni $m = \bar x$ e $\bar g = \frac1n \sum_i \ln x_i$. Allora
$$ \frac1n \ell_n(a, b) = a \ln b - \ln\Gamma(a) + (a - 1)\bar g - b m . $$
Per $a$ fissato questa è massima in $b = \frac am$. Sostituendo e dividendo per $n$, si ottiene una funzione della forma $a$:
$$ p(a) = a \ln\frac am - \ln\Gamma(a) + (a - 1)\bar g - a , \qquad p'(a) = \ln a - \psi(a) - c , $$
con $c = \ln m - \bar g$ e la funzione digamma $\psi = \frac{\Gamma'}{\Gamma}$. Poiché $p''(a) = \frac1a - \psi'(a) < 0$, l'equazione $p'(a) = 0$ ha al massimo una radice, e nessuna formula la dà. La costante $c$ è positiva per la disuguaglianza di Jensen, a meno che gli $x_i$ non siano tutti uguali.
:::

La @fig:mle-newton esegue il metodo di Newton su $p'$ per $c = 0.2$. Le iterazioni salgono alla radice da un lato, con l'errore che circa si eleva al quadrato a ogni passo verso la fine: dopo 2.507 vengono 2.6461, 2.65482 e 2.654851. Un buon punto iniziale risparmia passi. Il [[method-of-moments|metodo dei momenti]] dà $\frac{m^2}{v}$, dove $v$ è la varianza con divisore $n$, e questo è di solito vicino.

::: figure fig:mle-newton {fig=p2-mle-newton width=1}
Metodo di Newton per la forma gamma: $g(a) = \ln a - \psi(a) - 0.2$. Ogni passo segue la retta tangente fino all'asse. Da $a_0 = 0.5$ le iterazioni sono 0.865, 1.406, 2.042, 2.507, e salgono alla radice $\hat a = 2.655$ senza superarla, perché $g$ è convessa e decrescente.
:::

Il pacchetto calcola $\psi$ e $\psi'$ con le ricorrenze $\psi(x) = \psi(x+1) - \frac1x$ e $\psi'(x) = \psi'(x+1) + \frac{1}{x^2}$ fino a $x \ge 10$, e poi con le loro serie asintotiche. `GammaFit` parte dalla stima dei momenti. Su 500 valori simulati con la forma 2.5 e il tasso 1.5, servono 4 passi di Newton e restituisce $\hat a = 2.623$ e $\hat b = \frac{\hat a}{m} = 1.605$. Qui $p''$ dipende solo da $a$ e non dai dati, come nella @prop:mle-fisher-scoring, e i test verificano che lo scoring segue lo stesso percorso.

## Diversimi massimi locali

::: example ex:mle-cauchy
Ana ha sei misure da una [[cauchy-distribution|legge di Cauchy]] (@def:cauchy-law) con il centro incognito $\theta$ e la scala 1: $-5.1$, $-4.3$, $0.2$, $0.9$, $6.4$ e $7.0$. La log-verosimiglianza, a meno di una costante, è
$$ \ell(\theta) = -\sum_{i=1}^6 \ln\big(1 + (x_i - \theta)^2\big) . $$
La @fig:mle-cauchy mostra tre massimi locali, vicino a $-4.21$, $0.509$ e $6.343$, uno vicino a ogni coppia. Quello centrale è il massimo globale, con $\ell = -14.24$. Il metodo di Newton, partendo da $\theta_0 = 9$, si ferma a $6.343$, dove $\ell = -17.06$. Lo stesso accade con lo scoring di Fisher con $I_6 = 6 \cdot \frac12 = 3$. Partendo dalla mediana campionaria $0.55$, tutti e due raggiungono $0.509$.
:::

::: figure fig:mle-cauchy {fig=p2-mle-cauchy width=1}
La log-verosimiglianza del centro di una legge di Cauchy per sei osservazioni in tre coppie. Ha tre massimi locali, in $-4.21$, $0.51$ e $6.34$; solo quello centrale è l'MLE.
:::

Tutti e due i metodi individuano un punto in cui il punteggio è 0 e $\ell$ è localmente massima. Nessuno dei due può stabilire se quel punto sia il massimo globale. Per il modello di posizione di Cauchy, il problema non scompare aumentando i dati. James Reeds dimostrò nel 1985 che il numero di massimi locali che non sono globali ha, per $n \to \infty$, circa la legge di Poisson con media $\frac1\pi$ [@reeds1985]. Così in circa il $1 - e^{-1/\pi} \approx 27\%$ dei campioni grandi esiste da qualche parte un falso picco.

::: pitfall pit:mle-local-maximum (Una radice del punteggio non è necessariamente l'MLE)
Un programma che risolve $S_n(\theta) = 0$ restituisce un punto critico, che può essere un massimo locale, un minimo locale o un massimo globale. Parti da uno stimatore consistente, come la mediana per un modello di posizione o lo stimatore dei momenti, e la teoria della @sec:mle-asymptotic si applica alla radice vicina ad esso. Parti da più punti quando il punto iniziale è incerto, e confronta i valori di $\ell_n$ nelle radici.
:::

## Un primo sguardo all'algoritmo EM

Alcune verosimiglianze sono difficili perché una parte dei dati è mancante. In una miscela, ogni osservazione proviene da uno di diversi gruppi, e il gruppo non è registrato. Prendi due leggi normali con centri noti $\mu_1$ e $\mu_2$ e varianza 1, e il peso ignoto $w$ della prima, in modo che $f(x; w) = w \, \varphi(x - \mu_1) + (1 - w) \, \varphi(x - \mu_2)$, dove $\varphi$ è la densità normale standard. Se i gruppi fossero noti, l'MLE di $w$ sarebbe la frazione di osservazioni nel gruppo 1. L'algoritmo EM sostituisce ogni etichetta di gruppo sconosciuta con la sua probabilità condizionata data la stima corrente $w_k$:
$$ r_i = \frac{w_k \, \varphi(x_i - \mu_1)}{w_k \, \varphi(x_i - \mu_1) + (1 - w_k) \, \varphi(x_i - \mu_2)} , \qquad w_{k+1} = \frac1n \sum_{i=1}^n r_i . $$
Il primo passo calcola il valore atteso delle etichette mancanti (E), e il secondo massimizza la verosimiglianza dei dati completati (M). Arthur Dempster, Nan Laird e Donald Rubin diedero la forma generale del metodo nel 1977, e dimostrarono che ogni passo non diminuisce la verosimiglianza [@dempster1977]. EM è più lento del metodo di Newton vicino al massimo, ma ogni passo è semplice, e mantiene $w$ dentro $[0, 1]$ senza nessuna regola in più.

::: check chk:mle-computing
1. Per i conteggi di Poisson con la somma $T$, scrivi un passo di Newton e un passo di scoring da $\lambda_0$. Dove arrivano?
2. Per il modello di Cauchy, perché il metodo di Newton può allontanarsi da un massimo mentre lo scoring di Fisher sale sempre?
3. Nel passo EM per il peso, quanto vale $w_{k+1}$ quando ogni $x_i$ è molto più vicino a $\mu_1$ che a $\mu_2$?
:::
