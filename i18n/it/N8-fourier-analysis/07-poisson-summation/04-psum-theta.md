---
title: La funzione theta
source: content/N8-fourier-analysis/07-poisson-summation/04-psum-theta.md
source_hash: "bbbb8be1"
translator: agent
reviewed_by: ""
---

N5, *Analisi complessa*, usa la [[theta-function|funzione theta]] $\theta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$ (@def:gz-theta) per prolungare la funzione zeta, e lascia a un esercizio la sua legge di trasformazione (@prop:gz-theta). In questo volume $\theta$ è un angolo, quindi indichiamo la stessa funzione con un'altra forma della lettera:
$$ \vartheta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t} = 1 + 2 \sum_{n=1}^{\infty} e^{-\pi n^2 t} \qquad (t > 0) . $$ {#eq:psum-theta-def}

::: theorem thm:psum-theta (Legge di trasformazione della funzione theta)
Per ogni $t > 0$,
$$ \vartheta\Big( \frac1t \Big) = \sqrt t \; \vartheta(t) . $$ {#eq:psum-theta}
:::

::: proof
Sia $f(x) = e^{-\pi x^2/t}$, una funzione di Schwartz. Per il @thm:ftr-gaussian con $\delta = \frac1t$, si ha $\hat f(\xi) = \sqrt t \, e^{-\pi t \xi^2}$. L'@eq:psum-poisson-zero dice che $\sum_n e^{-\pi n^2/t} = \sqrt t \, \sum_k e^{-\pi t k^2}$.
:::

::: lean thm:psum-theta
:::

Questo dimostra la @prop:gz-theta. La dimostrazione nell'@exr:gz-theta-proof è questo ragionamento per una sola funzione.

Per $t \to \infty$, $\vartheta(t) \to 1$ con convergenza esponenziale. Per $t$ piccolo la legge dà $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$, quindi $\vartheta(t) - t^{-1/2}$ è circa $2 t^{-1/2} e^{-\pi/t}$. Per $t = 0.1$ questa differenza è $1.4 \cdot 10^{-13}$. La @fig:psum-theta mostra entrambi gli estremi.

::: figure fig:psum-theta {fig=n8-psum-theta width=0.85}
La funzione theta $\vartheta(t)$ (linea continua) e $\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$ (linea tratteggiata) per $0 < t \le 4$. Si incontrano nel punto fisso $t = 1$, all'altezza $\vartheta(1) = 1.0864$. Per $t < \frac12$ la curva continua è vicina a $t^{-1/2}$, e per $t > 2$ è vicina a $1$.
:::

Nel punto fisso $t = 1$ la legge non dice niente sul valore, ma fissa la pendenza: $\vartheta'(1) = -\frac14 \vartheta(1)$ (@exr:psum-theta-hermite). Il valore stesso è noto in forma chiusa:
$$ \vartheta(1) = \frac{\pi^{1/4}}{\Gamma(3/4)} = 1.0864348\ldots $$ {#eq:psum-theta-one}
Questo risultato è enunciato senza dimostrazione. Segue dalla formula $\vartheta(1)^2 = \frac{2K}{\pi}$ di Jacobi, dove $K = \int_0^{\pi/2} (1 - \frac12 \sin^2 \varphi)^{-1/2} d\varphi$ è un integrale ellittico il cui valore è noto con la funzione gamma [@jacobi1829; @olver2026, Capitoli 19 e 20].

## Calcolo della theta

La legge riporta ogni $t > 0$ a un numero maggiore o uguale a $1$. Lì i termini con $|n| \ge 4$ aggiungono meno di $3 \cdot 10^{-22}$.

::: algorithm alg:psum-theta (La funzione theta con la somma più rapida)
1. in ingresso un numero $t > 0$.
2. Se $t < 1$, calcola $\vartheta(\frac1t)$ con i passi seguenti e restituisci $t^{-1/2} \vartheta(\frac1t)$.
3. Poni $s = 0$ e per $n = 1, 2, \dots$ calcola $a = e^{-\pi n^2 t}$. Fermati quando $a < 10^{-17}$; altrimenti aggiungi $a$ a $s$.
4. Restituisci $1 + 2s$.
:::

```go file=examples/N8/poisson/poisson.go region=theta
if t < 1 {
    return Theta(1/t) / math.Sqrt(t)
}
s := 0.0
for n := 1.0; ; n++ {
    a := math.Exp(-math.Pi * n * n * t)
    if a < 1e-17 {
        return 1 + 2*s
    }
    s += a
}
```

Per $t = 0.01$ il programma calcola $10 \, \vartheta(100)$. Qui $e^{-100\pi}$ è inferiore a $10^{-136}$, quindi la risposta è $10.0000000$ dal termine $n = 0$. La serie della definizione richiede $|n| \le 26$, cioè $53$ termini, per dieci cifre (@exr:psum-theta-compute).

## La funzione theta di Jacobi in due variabili

L'@eq:psum-poisson con $x$ qualsiasi dà di più, e nella gaussiana puoi mettere parametri complessi. Per $x \in \mathbb{C}$ e $\operatorname{Re} z > 0$ sia
$$ \vartheta(x, z) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 z} e^{2\pi i n x} . $$ {#eq:psum-theta-two}
Quindi $\vartheta(0, t) = \vartheta(t)$, e scriviamo anche $\vartheta(z) = \vartheta(0, z)$ per $z$ complesso. Il nucleo del calore è $H_t(\theta) = \vartheta(\frac{\theta}{2\pi}, \frac t\pi)$. Per $|x| \le R$ e $\operatorname{Re} z \ge \sigma > 0$ i termini sono al più $e^{-\pi\sigma n^2 + 2\pi R|n|}$, e la loro somma è finita. Quindi $\vartheta(x, z)$ è continua e olomorfa in ogni variabile. La radice quadrata $\sqrt z$ è quella con parte reale positiva, olomorfa su $\operatorname{Re} z > 0$.

::: proposition prop:psum-theta-two (Trasformazione in due variabili)
Sia $x \in \mathbb{C}$ e $\operatorname{Re} z > 0$. Allora
$$ \sum_{n \in \mathbb{Z}} e^{-\pi z (x + n)^2} = \frac{1}{\sqrt z} \sum_{k \in \mathbb{Z}} e^{-\pi k^2/z} e^{2\pi i k x} , $$ {#eq:psum-theta-shift}
cioè $\vartheta(x, \frac1z) = \sqrt z \; e^{-\pi z x^2} \, \vartheta(izx, z)$. In particolare $\vartheta(\frac1z) = \sqrt z \, \vartheta(z)$.
:::

::: proof
Per $z > 0$ e $x$ reale questa è l'@eq:psum-poisson per la funzione $e^{-\pi z x^2}$, con trasformata $z^{-1/2} e^{-\pi\xi^2/z}$.

Fissa un $x$ reale. Entrambi i membri sono olomorfi in $z$ sul semipiano $\operatorname{Re} z > 0$: lì $\operatorname{Re} \frac1z = \frac{\operatorname{Re} z}{|z|^2} > 0$, ed entrambe le serie convergono uniformemente sugli insiemi compatti. Coincidono sull'asse reale positivo, quindi per il teorema d'identità (@thm:cif-identity) coincidono sul semipiano.

Ora fissa $z$. Entrambi i membri sono funzioni intere di $x$, e coincidono per $x$ reale. Per il teorema d'identità coincidono per ogni $x \in \mathbb{C}$.

Il secondo membro dell'@eq:psum-theta-shift è $z^{-1/2} \vartheta(x, \frac1z)$. A sinistra, $(x + n)^2 = x^2 + 2nx + n^2$, e $-2\pi z n x = 2\pi i n (izx)$. Quindi il primo membro è $e^{-\pi z x^2} \vartheta(izx, z)$.
:::

::: lean prop:psum-theta-two
:::

Per $x$ reale e $z = \frac{\pi}{t}$, l'@eq:psum-theta-shift è di nuovo l'@eq:psum-heat. La funzione $\vartheta(x, z)$ ha periodo $1$ in $x$. Una traslazione di $iz$ dà $\vartheta(x + iz, z) = e^{\pi z - 2\pi i x} \vartheta(x, z)$, poiché $-\pi n^2 z - 2\pi n z = -\pi (n + 1)^2 z + \pi z$. Jacobi costruì le funzioni ellittiche di N5 a partire da queste funzioni.

::: check chk:psum-theta
1. Calcola $\vartheta(4)$ con sei decimali, e deduci $\vartheta(\frac14)$.
2. Quale $f$ e quale $x$ nell'@eq:psum-poisson danno $\sum_n (-1)^n e^{-\pi n^2 t} = t^{-1/2} \sum_k e^{-\pi (k + 1/2)^2/t}$?
3. Dimostra che $\vartheta(z + 2i) = \vartheta(z)$ per $\operatorname{Re} z > 0$.
:::
